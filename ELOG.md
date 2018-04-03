“VPPinfra event logger”. The VPPinfra event logger provides **very lightweight (sub-100ns)**, precisely time-stamped event-logging services. It allows to define a customizable data structure:

* it supports max **20 bytes** of data
* it can memorize max **131k** events (otherwise it will be overwritten)

## Code
Requirements:
```c
#include <vppinfra/elog.h>  
#include "generic/rte_cycles.h" //for rdtsc()
```
Then, you can define a personal elog-structure. A typical event definition and a related log entry creation sequence looks like this:
```c
  clk = rte_rdtsc();

/*Log event*/
  ELOG_TYPE_DECLARE (e) = {
    .format = "Vector size: %d Clock cycles = %ld",
    .format_args = "i4i8",
  };
  struct {u32 vector_size; u64 clock_cycles;} *ed;
  ed = ELOG_DATA (&vm->elog_main, e);

/* if a worker is defined:
  ed = ELOG_DATA (&vlib_global_main.elog_main, e);
*/

  ed->vector_size = n_rx_packets;
  ed->clock_cycles = clk;

/*End of Log event*/
```

**ELOG_TYPE_DECLARE**: 

* format describes how data should be formatted **(offline, not at runtime)**

* format_args describes variables (e.g. i4i8: 32bits integer value; 64bits integer value)

if you don't have vm (vlib_main_t) in your function, you can add this line:
```c
vlib_main_t *vm = &vlib_global_main;
```

## Print Elog
```
    _______    _        _   _____  ___ 
 __/ __/ _ \  (_)__    | | / / _ \/ _ \
 _/ _// // / / / _ \   | |/ / ___/ ___/
 /_/ /____(_)_/\___/   |___/_/  /_/   

vpp123# show event-logger
9790 of 131072 events in buffer, logger running
      43.867726804: Vector size: 3 Clock cycles = 740847498821632
      43.868266283: Vector size: 60 Clock cycles = 5357662464114688
      43.868864061: Vector size: 63 Clock cycles = 6478752007585792

```
```
show event-logger [all] [<nnn>] # display the event log
                                # by default, the last 250 entries
```
```
    _______    _        _   _____  ___ 
 __/ __/ _ \  (_)__    | | / / _ \/ _ \
 _/ _// // / / / _ \   | |/ / ___/ ___/
 /_/ /____(_)_/\___/   |___/_/  /_/   

vpp2653# event-logger ?
  event-logger clear                       Clear the event log
  event-logger resize                      event-logger resize <nnn>
  event-logger restart                     Restart the event-logger
  event-logger save                        event-logger save <filename> (saves log in /tmp/<filename>)
  event-logger stop                        Stop the event-logger
```

### Save in a file

```
    _______    _        _   _____  ___ 
 __/ __/ _ \  (_)__    | | / / _ \/ _ \
 _/ _// // / / / _ \   | |/ / ___/ ___/
 /_/ /____(_)_/\___/   |___/_/  /_/   

vpp123# event-logger save xc
```
you can find the elog_file in: `/tmp/xc`
you need to parse it! (a simple python example)
```python
import io
import binascii
import os
import mmap
import itertools
import struct
import sys

def convert_int( bytarr):
    #return int(binascii.hexlify(b), 16)
    return(int.from_bytes(bytarr, byteorder='big', signed=False)  ) #For python3



def parse_data(itr, size):
    int_str = []
    for i in range(0,size):
        int_str.append( next(itr) )

    d = b"".join(int_str)
    return(int.from_bytes(d, byteorder='big', signed=False)  ) #For python3

def parse_double(itr, size):
    int_str = []
    for i in range(0,size):
        int_str.append( next(itr) )

    d = b"".join(int_str)
    return(struct.unpack('d', d )) #For python3 and double conversion



if __name__ == '__main__':

    infil = "/tmp/res1"

    if  (len(sys.argv)>1):
        infil =(sys.argv[1])

    with open(infil, 'rb') as f:
        # memory-map the file, size 0 means whole file
        mm = mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ)

        itr = iter(mm)
        for b in itr:

            if (b == b'@'):
                try:
                    e= parse_data(itr, 3)   # Binary file dependent
####################
                    f= parse_data(itr, 4)   # First data
                    d1= parse_data(itr, 8)   # Drop data
                    #d2= parse_data(itr, 4)   # Drop data
                    #d3= parse_data(itr, 4)   # Drop data
# MATCH HERE YOUR DATA!
####################
                    h= parse_double(itr, 8)   # Timestamp

                    #print ("Id:",e,"Vector:",f,"Clock:",g,"TS:",h)
                    #print ("Id:",e,"Vector:",f,"Clock:",g)
                    print ("Vector: ", f, " Clocks: ", d1 )
                except:
                    print ("")

        mm.close()
```
[Reference](https://wiki.fd.io/view/VPP/elog)