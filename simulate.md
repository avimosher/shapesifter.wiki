The **simulate** program parses a scene file and performs a simulation.  The scene file is passed in through the standard input; the syntax is as follows:

```
./simulate.sh < scene.json
```

Several options can be passed when running **simulate**.

**log**

Passing the "-log" option causes **simulate** to output detailed information about the simulation.  This includes information about errors in the scene file that was passed in.

```
./simulate.sh -log < scene.json
```

**restart**

A simulation may be restarted from later than the first frame (each time step of output is referred to as a frame).  If you wished to restart a simulation from the 65th frame, the syntax would be

```
./simulate.sh -restart 65 < scene.json
```

The scene file must still be passed to it.