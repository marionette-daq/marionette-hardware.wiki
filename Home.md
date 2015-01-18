Welcome to the marionette-hardware wiki!
========

### Marionette Chip selection: ###
A query of available STM32F4 chips from www.digikey.com was performed.  After restricting the list of devices to those that had the peripherals desired; we were able to narrow the selection down to 3 devices in the STM32F407Ixxx chip set.

The data set can be found [here](https://github.com/jalcok1/capstone/blob/master/STM32matrix.xlsx?raw=true)

Device (STM32F407Ixxx) | Cost      | Availability | Memory  | Package  | Total | 
----                   | ----      | ----         | ----    | ----     | ----  |
GH6                    | 2         | 3            | 3       | 1        | 9     |
GT6                    | 2         | 2            | 3       | 3        | 10    | 
ET6                    | 3         | 2            | 2       | 3        | 10    | 
* Higher value indicates desired quality                                       |

Ultimately the GT6 was selected because it had more memory than the ET6. The cost savings of the ET6 was not enough to justify its lower memory size.