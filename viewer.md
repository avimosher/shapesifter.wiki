The results of simulations can be viewed using the **viewer** program (in the bin directory).  The syntax for **viewer** is the same as that for **simulate**:

```
./viewer.sh < scene.json
```

It takes as input the same scene file that was used to generate a simulation.  The viewer can be rotated by clicking and dragging with the mouse.  The scene can be dragged with the middle mouse button.  It can be zoomed by right-clicking and dragging.

The following keys function as viewer commands:

**+**

Pressing "+" steps one frame forward.

**-**

Pressing "-" steps one frame backwards.

**g**

Pressing "g" triggers a popup allowing you to go to a designated frame.

**r**

"r" resets the viewer to the first simulation frame.

**p**

"p" plays (animates) the viewer, stepping forward at a constant rate.

**escape**

"escape" exits the viewer.

**w**

"w" toggles write-mode.  If write-mode is active, each new frame loaded by the viewer is written as a .png file in the output directory set by the scene file with the name "screenshot.FRAME.png" (where FRAME is the frame number, padded with zeroes to five-digit length).