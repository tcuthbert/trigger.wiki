# Performance Benchmarking Results

## Trigger Core (1.5.3)

### Code

```python
#!/usr/bin/env python

import collections
import random
import time

from trigger.netdevices import NetDevices
from trigger.cmds import Commando


nd = NetDevices()


def select_devices():
    nexus = nd.match(vendor='cisco', deviceType='switch')
    devices = set()

    # Randomly select up to 500 devices.
    for _ in range(500):
        devices.add(random.choice(nexus))

    return list(devices)


class Benchmark(Commando):
    commands = ['show version', 'show running-config']


if __name__ == '__main__':
    devices = select_devices()
    bencher = Benchmark(devices=devices, verbose=True)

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

Results:

```python
Elapsed time: 1296.82537889 sec

Error stats:
<class 'twisted.internet.error.TimeoutError'> 5
<class 'trigger.exceptions.CommandTimeout'> 43
<class 'twisted.internet.error.ConnectionRefusedError'> 230

In [1]: 1296.82537889/60
Out[1]: 21.61375631483333

In [2]: len(bencher.results)
Out[2]: 158

In [3]: len(bencher.errors)
Out[3]: 278

In [4]: len(devices)
Out[4]: 436

In [5]: 158 + 278
Out[5]: 436
```