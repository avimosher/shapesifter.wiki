Scene files define simulations in the Mechanics framework.  They specify the bodies, forces, constraints, and global parameters that make up a simulation, and they also specify what is to be analyzed over the course of a simulation.  Scene files are written using the [JSON format](https://en.wikipedia.org/wiki/JSON), which is concise, easy to parse, and sufficiently expressive for our purposes.

Scene files specify
-what objects should exist, and what their properties should be
-what forces should be active in the system, both general (e.g., brownian) and specific (e.g., a constraint between two points on objects)
-the overall parameters of the simulation (e.g., total length, the length of each time step, output directory to save the frame files in)
-what to analyze (e.g., track the average distance between two objects’ centers of mass)

*Scene file syntax*

The overall syntax is
```
{
     "PARAMETER_NAME": VALUE,
     "root": [
          {"type": "DATA_TYPE"},
          {"type": "OBJECT_TYPE",
               ...
          },
          {"type": "FORCE_TYPE",
               ...
          },
          {"type": "STEP_TYPE",
               ...
          }
     ]
}
```
JSON syntax is built on pairs of quoted parameter names and values, separated by a colon.  At the top level, there is a list of parameter names and their associated values.  One parameter is then the "root" that contains all of the optional parameters that define everything else in the scene (objects, forces, etc).  See [[Tutorial]] for examples.


**Data**

At present, the only type of data handled by the system is that of rigid structures.  A rigid structure is an object which cannot be deformed.  For simplicity, I presently only allow spheres (the set of all points equidistant from a single point) and capsules (the set of all points equidistant from a line segment).  A rigid structure's initial position, name and radius must be specified.  Optionally, a "capsule_extent" parameter may be added; this causes the rigid structure to be a capsule with a line segment extending in the z direction.  A second optional parameter is the initial orientation of the object; by default this is set to the identity rotation.

```json
{"type": "RIGID_STRUCTURE",
 "position": [1,2,5],
 "radius": 1,
 "capsule_extent": 1.5,
 "orientation": {
   "axis": [0,1,0],
   "angle": 90},
 "name": "first_object"}
```

This defines an object named "first_object" whose center is initially placed at [1,2,5], whose initial orientation is a 90-degree rotation around the vector [0,1,0] (the positive y-axis), whose surface is defined by the set of all points a distance of 1 (the radius) away from a line segment of length 3 (1.5, the capsule extent, on each side of [1,2,5], the center of mass).

**Forces**

All effects on structures in the system are expressed as forces (including constraint equations).  Examples include:

*BROWNIAN_FORCE*

Applies a temperature-based force and torque to each object each time step.

```
{"type": "BROWNIAN_FORCE",
 "temperature": <the temperature in degrees Kelvin>
}
```

*RELATIVE_POSITION_CONSTRAINT*

Adds a requirement that two points, each embedded in the reference frame of a different object, must remain a fixed distance apart.  Also adds a force to the system to enforce this.

```
{"type": "RELATIVE_POSITION_CONSTRAINT",
 "constraints": [
     {
         "structure1": <the name of the first structure to constrain>,
         "offset1": <the offset within the first structure's frame of reference>,
         "structure2": <the name of the second structure to constrain>,
         "offset2": <the offset within the second structure's frame of reference>,
         "distance": <the distance to enforce between the constrained points>},
      <any number of constraints can be included, in the same format>
     ]
}
```

*ABSOLUTE_POSITION_CONSTRAINT*

Adds a requirement that at least one component of an object’s frame be fixed.  E.g., an object’s displacement along a direction can be constrained (that is, an object’s center of mass can be constrained to a plane).  Also, an object’s orientation can be fully constrained (partially constrained orientation is presently not supported).  Any number of linear and angular constraints can be defined in the "constraints" list.

```
{"type": "ABSOLUTE_POSITION_CONSTRAINT",
 "constraints": [
     {
         "type": "linear",
         "structure": <the name of the structure to be constrained>,
         "direction": <the direction along which to constrain the structure's center of mass>,
         "magnitude": <the value that the dot product of the structure center of mass position and the direction should take>
     },
     {
         "type": "angular",
         "structure": <the name of the structure to be constrained>,
         "orientation": {
             "axis": <the axis around which to define the structure's orientation>,
             "angle": <the angle around that axis, in degrees>}
     }
   ]
}
```

*Volume exclusion constraint*

Adds a requirement that no two bodies can interpenetrate by more than a small fixed amount.

If two bodies are intersecting by more than epsilon, a requirement is added that they not be, and a force is added to enforce this.  The linearization of this requirement is oriented along the distance between the underlying body centers (that is, if two capsules interpenetrate, the orientation of the force will be along the line connecting their line segments, not their surfaces, as the latter is unstable).  If the bodies are successfully pushed out of deep penetration the last remembered force becomes a penetration-dependent contribution that falls off as a bump function (maximum at the threshold of constraint activation, zero at zero penetration).  This is to prevent discontinuities that interfere with convergence.

```
{"type": "VOLUME_EXCLUSION_RESTRAINT"}
```


**Predicates**

This is a list of the predicates that are available.  A predicate is a function that when evaluated returns either a vector or scalar value, based on the current state of the simulation system.  Places that a predicate may be used include: within an ANALYTE as a "condition", as a "predicate", or within another predicate somewhere that a predicate may be used (see the definition of individual predicates, below).  For each predicate I describe what it does and give its syntax.  I use <description> notation to indicate what the predicate expects for a given term.

*distance*

The distance predicate returns the distance between two vectors.

```
{"type": "distance",
 "first": <predicate that returns a vector>,
 "second": <predicate that returns a vector>}
```

*rigid_structure_position*

The rigid_structure_position predicate returns the current position of an offset from a rigid structure’s center of mass within its frame of reference.  This is a vector value.

```
{"type": "rigid_structure_position",
 "name": <rigid structure name>,
 "offset": <a vector offset>}
```
Note: the state of a rigid structure’s center in mass is described by a vector-valued position (e.g., [1,4,5]) and a rotation.  The "offset" is affected by both the position and the rotation; that is, if the "offset" were [1,0,0], the structure’s current position were [1,4,5], and the structure’s current rotation was 90 degrees around the y-axis, the value returned by rigid_structure_position would be [1,4,5]+[0,0,1]=[1,4,6] (that is, the position plus the offset rotated by 90 degrees around the y-axis).

*less_than*

The less_than predicate takes two scalar predicates, a and b, as inputs.  It returns 1 if a is less than b, and otherwise returns 0.  1 is treated as true by "condition" and 0 is treated as "false".

```
{"type": "less_than",
 "a": <a predicate returning a scalar>,
 "b", <a predicate returning a scalar>}
```

*dt*

The dt predicate returns the size of the current time step in nanoseconds.  It takes no arguments.

```
{"type": "dt"}
```

*scalar*

The scalar predicate returns a constant scalar value.

```
{"type": "scalar",
 "scalar": <the scalar value to be returned.  E.g., 0.75>}
```

*vector*

The vector predicate returns a constant vector value.

```
{"type": "vector",
 "vector": <the vector value to be returned.  E.g., [1,0,0]>}
```


**Aggregators**

This describes the types of aggregators that may be used.  The predicate and aggregator that are used in an ANALYTE are a pair; the predicate is evaluated at each step of the simulation, and the result is passed to the aggregator, which does something with it, depending on the type of aggregator.

*sum*

The sum aggregator keeps a running sum of the predicate values.  The predicate may be of either vector or scalar type.

```
{"type": "sum"}
```

*average*

The average aggregator keeps a running average of the predicate values (it works by keeping both a sum and a count).  The predicate may be of either vector of scalar type.

```
{"type": "average"}
```

*histogram*

The histogram aggregator keeps a count of how many observed predicate values fall into each bin of a histogram.  The predicate values must be scalars.  At the end of the simulation the counts per bin are printed in order, on a single line, separated by tabs.

```
{"type": "histogram",
 "min": <the minimum expected observable value>,
 "max": <the maximum expected observable value>,
 "bins": <the number of bins in the histogram>
}
```

*record*

The record aggregator simply keeps a record of all observed predicate values.  The predicates may be either vector or scalar.  At the end of the simulation the values are printed out one per line.

```
{"type": "record"}
```