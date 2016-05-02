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
JSON syntax is built on pairs of quoted parameter names and values, separated by a colon.  At the top level, there is a list of parameter names and their associated values.  One parameter is then the "root" that contains all of the optional parameters that define everything else in the scene (objects, forces, etc).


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


**Minimal scene examples**

Following is a very simple minimal scene example:

```json
{
     "output_directory": "minimal",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1,1,1],
           "radius": 1,
           "name": "object"
          },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "TRUST_REGION"}
     ]
}
```

The first three parameters are self-explanatory.  Within "root" it gets a little more interesting.  The "DATA" block defines general physical parameters; in this case, we are specifying the coefficient of dynamic viscosity eta.
With "RIGID_STRUCTURE" we are creating a single object of type "RIGID_STRUCTURE" with position [1,1,1] (this is the syntax for defining vectors), radius 1 and name "object" (each object must have a name).  By default, objects are spherical; they can also be extended to have a capsule shape, which is the set of all points equidistant from a line segment.
"BROWNIAN_FORCE" indicates that brownian impulses should be applied to the object, based on its size and shape, the viscosity, and the temperature.
"TRUST_REGION" specifies that at each time step we should advance the system using the trust region method to solve the nonlinear equations that define how the system evolves in a high-viscosity regime.  By default, this should be the evolution step that you use.

*Adding analysis*

```json
{
     "output_directory": "minimal",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1,1,1],
           "radius": 1,
           "name": "object"
          },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "TRUST_REGION",
           "name": "evolution"},
          {"type": "ANALYTE",
           "prerequisites": ["evolution"],
           "predicate": {
                    "type": "rigid_structure_position",
                    "name": "object",
                    "offset": [0,0,0]},
           "aggregator": {"type": "average"}
          }
     ]
}
```
Two changes have been made.  First, we added "name": "evolution" to the TRUST_REGION block to make it identifiable.  Second, we added an ANALYTE block.  ANALYTEs are executed every time step (in fact, both TRUST_REGION and ANALYTE are simulation steps under the hood) and can record information about the system.  They have four fields.  The first, "prerequisites", specifies that they must be executed after all of the other named simulation steps have been updated (so, after the evolution has occurred for the step in this case).  "predicate" is the actual value that is observed.  There are many possible predicates (see below); in this case, we are observing a vector quantity, the position of a point within a rigid structure (in this case, the center of mass).  "aggregator" determines what we do with the observed value.  In this case, we are tracking the average of the predicate value over all time steps.  Finally, there is an optional argument "condition", not shown, which can take a predicate and causes the step to be recorded if and only if the predicate value is non-zero.

```json
{
     "output_directory": "minimal_analysis_conditional",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1, 1, 1],
           "radius": 1,
           "name": "object" },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "TRUST_REGION",
           "name": "evolution"},
          {"type": "ANALYTE",
           "prerequisites": ["evolution"],
           "predicate": {"type": "dt"},
           "aggregator": {"type": "sum"},
           "condition": {"type": "less_than",
                                "a": {"type": "distance",
                                        "first": {"type": "rigid_structure_position",
                                                    "name": "object",
                                                    "offset": [0,0,0]},
                                        "second": {"type": "vector",
                                                          "vector": [1,1,1]}},
                                "b": {"type": "scalar",
                                        "scalar": 0.5}}
          }
     ]
}
```
There are several differences in the ANALYTE here.  The purpose is to record the total amount of time where the object’s center of mass is less than 0.5 away from its initial point.  In order to do so we set the predicate to "dt", the aggregator to "sum", and the condition to check whether the center of mass is less than a distance of 0.5 away from its initial position.

*Adding constraint between objects*

```json
{
     "output_directory": "minimal_relative_position",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1, 1, 1],
           "radius": 1,
           "name": "object" },
          {"type": "RIGID_STRUCTURE",
           "position": [3, 1, 1],
           "radius": 1,
           "name": "object2" },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "RELATIVE_POSITION_CONSTRAINT",
           "constraints": [
             {"structure1": "object",
              "offset1": [0,0,1],
              "structure2": "object2",
              "offset2": [0,0,1],
              "distance": 5}
            ]
          },
          {"type": "TRUST_REGION",
           "name": "evolution"}
     ]
}
```

In this case we have created a second rigid structure and defined a relative position constraint between points embedded in the two objects ("offset1" and "offset2").

*Defining multi-link flexible linkers*

```json
{
     "output_directory": "minimal_flexible_linker",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1, 1, 1],
           "radius": 1,
           "name": "object" },
          {"type": "RIGID_STRUCTURE",
           "position": [3, 1, 1],
           "radius": 1,
           "name": "object2" },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "FLEXIBLE_LINKER",
            "structure1": "object",
            "offset1": [0,0,1],
            "structure2": "object2",
            "offset2": [0,0,1],
            "links": 4,
            "link_radius": 0.2,
            "link_offset": [1.2,0,0]
          },
          {"type": "TRUST_REGION",
           "name": "evolution"}
     ]
}
```

Rather than manually creating a number of small RIGID_STRUCTUREs and corresponding RELATIVE_POSITION_CONSTRAINTs, we use the higher-level construct FLEXIBLE_LINKER to automate this for us.  You will however notice that in the resulting simulation, the objects can pass through each other.  That brings us to...

*Preventing interpenetration*

```json
{
     "output_directory": "minimal_flexible_linker",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1, 1, 1],
           "radius": 1,
           "name": "object" },
          {"type": "RIGID_STRUCTURE",
           "position": [3, 1, 1],
           "radius": 1,
           "name": "object2" },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "FLEXIBLE_LINKER",
            "structure1": "object",
            "offset1": [0,0,1],
            "structure2": "object2",
            "offset2": [0,0,1],
            "links": 4,
            "link_radius": 0.2,
            "link_offset": [1.2,0,0]
          },
          {"type": "VOLUME_EXCLUSION_CONSTRAINT"},
          {"type": "TRUST_REGION",
           "name": "evolution"}
     ]
}
```

The VOLUME_EXCLUSION_CONSTRAINT prevents interpenetration between rigid structures.

*Measuring access to a target site*

```json
{
     "output_directory": "minimal_flexible_linker",
     "dt": 0.1,
     "last_time": 10,
     "root": [
          {"type": "DATA",
           "eta": 3.5},
          {"type": "RIGID_STRUCTURE",
           "position": [1, 1, 1],
           "radius": 1,
           "name": "object",
           "kinematic": true
          },
          {"type": "RIGID_STRUCTURE",
           "position": [3, 1, 1],
           "radius": 1,
           "name": "object2" },
          {"type": "BROWNIAN_FORCE",
           "temperature": 300},
          {"type": "FLEXIBLE_LINKER",
            "structure1": "object",
            "offset1": [0,0,1],
            "structure2": "object2",
            "offset2": [0,0,1],
            "links": 4,
            "link_radius": 0.2,
            "link_offset": [1.2,0,0]
          },
          {"type": "VOLUME_EXCLUSION_CONSTRAINT"},
          {"type": "TRUST_REGION",
           "name": "evolution"},
          {"type": "ANALYTE",                                                                                                                                                                               
           "predicate": {"type": "distance",                                                                                                                                                                
                         "first": {"type": "rigid_structure_position",                                                                                                                                      
                                   "name": "object2",                                                                                                                                                       
                                   "offset": [1,0,0]},                                                                                                                                                      
                         "second": {"type": "vector",                                                                                                                                                       
                                    "vector": [4,1,1]}},                                                                                                                                                    
           "aggregator": {"type": "average"}}
     ]
}
```

We have added '"kinematic": true' to the first object, which causes it not to move, and an analyte that records the average distance between a site embedded in object2 and the vector [4,1,1].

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