# Performance Benchmarking Results

## Trigger Core (1.5.5)

### Code

```python
#!/usr/bin/env python

import collections
import random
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

Results:

```python
Elapsed time: 18.356867075 sec

Error stats:

In [1]: len(devices)
Out[1]: 119
```