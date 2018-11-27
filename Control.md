This document describes the files of the controller:

```
src
    |- controller.sh
    |- controller.py
    |- controller_socket.py
    |- filter.py
    |- param.py
```

The [`controller.sh`](../blob/master/src/controller.sh) file starts the NCSbench, how it is used is explained in a [step-by-step guide](Setup/Toolchain Installation).

The `controller.py` is explained in one of the [publications of NCSbench](https://mediatum.ub.tum.de/doc/1462178/995631282938.pdf).

The `controller_socket.py` handles the connection of the controller to the robot. A more [detailed description](Communication) of the protocol is available.

The two additional files `filter.py` and `param.py` are used by the control process running in `controller.py`.
