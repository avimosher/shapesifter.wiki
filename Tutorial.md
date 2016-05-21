The two main components of Shapesifter are the simulator (run via the script "simulate.sh" in the main Shapesifter directory) and the viewer (run via the script "viewer.sh" in the same directory).  The scripts must be run from a terminal or console program.  The syntax is

```
./simulate.sh < path-to-scene-file
```
where path-to-scene-file is the appropriate relative or absolute path to a file specifying the conditions for a Shapesifter simulation (for example "scenes/minimal.json").

Once the simulation has finished the output can be viewed by running
```
./viewer.sh < path-to-scene-file
```
where path-to-scene-file is again the scene file that you used to run the simulation.  See [[viewer]] for interface instructions.

I suggest familiarizing yourself with the operator of Shapesifter by running through and viewing the simulation examples below.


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


