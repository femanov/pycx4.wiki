**Inheritance chain:** cda_object -> cda_context

This class represents cda context.

Properies:  
`cda_context_t cid` - context id
`str defpfx` - default prefix

Methods:  
`__cinit__(self, defpfx="cx::")`
`__str__(self)`
`enable_serverCycle(self)` - enable serverCycle events

signals:  
`serverCycle(self)` - emitted once per server cycle for each server used by context.
