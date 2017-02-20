This is the OpenSpace Glossary, a catalogue of terms used in the OpenSpace software and/or documentation.  Some terms may be changing as we go along  (editors, please make a note of that when adding to the list).

- **Ghoul**:
  1. Our helper library that takes care of certain system abstractions and helper functionality, for example logging, filesystem access, Lua scripting, commandline parsing, and OpenGL handling

- **Kameleon**:
  1. A suite of space weather simulation readers provided by the Community Coordinated Modeling Center. [Kameleon web site](https://ccmc.gsfc.nasa.gov/Kameleon/Overview.html). 
  2. The high-level model-agnostic object for opening and interpolating CCMC-provided simulation results. 

- **Module**:  
  Right now "module' can mean two different things in OpenSpace (we are debating name changes to make this clearer). 
  1. a "scene module" is a part of a scene
  1. a "software module" is a component of executable code that can be loaded on demand while the program is running. 

- **Scale Graph**:

- **Scene**:

- **Scene Graph**:

- **Scene Radius**: a distance associated with a particular scene.  Everything within this distance should be associated with that scene, but if the (camera, object being viewed?) is within the scene radius of another scene, and is closer, then it should be rendered in that scene instead.  (This term could change)

- **SGCT**: The Simple Graphics Cluster Toolkit is a library developed at C-Research, Linköping University as a window management system for individual machines, as well as multi-platform environments such as powerwalls or planetarium domes.

- **SPICE**: A library released by NASA NAIF that enables us access to high precision location and orientation data for various spacecraft in the solar system

