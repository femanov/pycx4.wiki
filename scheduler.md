CXv4 is a modular control system framework. In particular scheduler is a adapter-module which provides API for processing CX events in some main loop. Currently there are:

```cxsheduler``` - native CX main loop and scheduler library
```Qcxscheduler``` - scheduler for Qt main loop

Python module pycx4.sheduler wraps cxsheduler and extends it's functionality with high level tools which API close to Qt one in order to make the same code work with both supported main loops. While Qt is good for GUI applications CX native main loop few times faster in case of daemon or console application.


pycx4.sheduler content:


