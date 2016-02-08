# Performance Benchmarking Results

## Trigger Core (1.5.5)

### Code

```python
#!/usr/bin/env python

import collections
import time
from trigger.netdevices import NetDevices
from trigger.cmds import Commando


nd = NetDevices()


class Benchmark(Commando):
    commands = ['show version']


if __name__ == '__main__':
    devices = nd.match(model='3172TQ', site='sjc')
    bencher = Benchmark(devices=devices, verbose=True, max_conns=40)

    start_time = time.time()
    bencher.run()
    end_time = time.time()
    elapsed_time = end_time - start_time

    print 'Elapsed time: %s sec' % elapsed_time

    errors = collections.defaultdict(list)
    for device, err in bencher.errors.iteritems():
        msg = err.type
        errors[msg].append(device)

    print "Error stats:"
    for typ, errs in errors.items():
        print typ, len(errs)

```

### Results

```python
Elapsed time: 18.356867075 sec

Error stats:

In [1]: len(devices)
Out[1]: 119
```

## Trigger + NAPALM

### Code

```python
#!/usr/bin/env python

"""
Simple test of using Trigger + Twisted + NAPALM
"""


import time
from twisted.internet import task, defer, threads
from trigger.netdevices import NetDevices


NUM_JOBS = 40

nd = NetDevices()


@defer.inlineCallbacks
def execute_napalm(device, command, results):
    """Execute a command on a device using Napalm."""
    print '[%s] Open.' % device
    yield threads.deferToThread(device.open)
    result = yield threads.deferToThread(device.run_command, command)
    print '[%s] Close.' % device
    yield threads.deferToThread(device.close)

    defer.returnValue(result)


def store_result(result, results, device):
    print '[%s] Done.' % device
    results[device.nodeName] = result
    return result


def all_done(_, start_time):
    end_time = time.time()
    print 'Elapsed time: %f sec' % (end_time - start_time)


def main(reactor, devices, command, results):
    """Do stuff and return results."""
    start_time = time.time()
    deferreds = []
    sem = defer.DeferredSemaphore(NUM_JOBS)

    for device in devices:
        print 'Adding to pool: %s', device
        d = sem.run(execute_napalm, device, command, results)
        d.addCallback(store_result, results, device)
        deferreds.append(d)

    dl = defer.DeferredList(deferreds)
    dl.addCallback(all_done, start_time)

    return dl


if __name__ == '__main__':
    devices = nd.match(model='3172TQ', site='sjc')

    results = {}

    from twisted.internet import reactor
    reactor.suggestThreadPoolSize(NUM_JOBS)

    task.react(main, [devices, 'show version', results], reactor)
```

### Results

```python
Elapsed time: 56.624797 sec

In [1]: len(devices)
Out[1]: 119

In [2]: len(results)
Out[2]: 119
```