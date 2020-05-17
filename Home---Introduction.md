### Brief Introduction
In this program there are four types of entities: agents, walls, doors and exits.

**Exits**: Exits are a special types of doors which finally evacuate agents to the safety.  Thus they may be considered as safety areas, and computation of an agent stops when the agent reaches the exits.  Exits must be specified in .csv file.  In the program exits are only defined as rectangular areas.  

**Doors**: Doors are passageways that direct agents toward certian areas, and they may be placed over a wall so that agents can go through the wall by the door.  Doors can also be placed as a waypoint if not attached to any walls, and they can be considered as arrows or markers on the ground that guide agent movement.  In brief doors affact agent way-finding activities and they help agents to form a roadmap to exits.  In current program doors are only specified as rectangular areas.  

**Walls**: Walls are obstruction in a compartment geometry that confine agent movement, and they set up the boundary of a room or certain space.  Just like walls in normal buildings, walls may be labeled with arrows that direct agent to move toward certain directions.  In our program wall are either lines or rectangular areas.  If any users are interested, please feel free to extend the wall types to circular or polyangular areas.    

**Agents**: Finally and most importantly, agents are the core entity in computation.  They interact with each other to form collective behavior of crowd.  They also interact with above three types of entities to form egress motion toward exits.  The resulting program is essentially a multi-agent simulation of pedestrian crowd.  Each agent is modeled by extending traditional social force model.  The model is further advanced by integrating several features including pre-evacuation behavior, group behavior, way-finding behavior and so forth.  
