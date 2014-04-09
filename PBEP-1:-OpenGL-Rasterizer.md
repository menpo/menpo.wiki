```
Author: James Booth <jabooth@gmail.com>
Status: Draft
Created: 2012-05-13
Updated: 2013-12-27
Updated by: Patrick Snape <patricksnape@gmail.com>
```

Abstract
========

3DMM fitting algorithms to images require a projection of the 3D model into the image. Right now we rely on a c++ software rasterizer, that, while sufficient, is slow, and somewhat limited. Moving to an OpenGL rasterizer would mean that we can

* use hardware for rasterization for a big speed improvement
* build arbitrarily complex shaders for more advanced lighting modelling
* base our rasterizer on an extremely well tested graphics pipeline rather than reinventing the wheel

The following is a discussion of which approach we should take to enable an OpenGL rasterizer.

Cython + C/C++ OpenGL
=====================

In this approach, we make a C/C++ mini engine for rasterization. In the C/C++ code we would do all our interfacing with OpenGL - a simple Cython wrapper would then expose this to Python. 

Advantages
----------

* Work in the native environment for OpenGL (C) rather than dealing with the complications of PyOpenGL etc
* Gives room for a lot of flexibility - could extend the abilities of the rasterizer easily and without limit
* C++ code is already written from my MSc Project (where incidentally, the OpenGL approach worked extremely well in the model creation pipeline).
* Leaves opens open for improvement to a client/server model for maximal speed.

Disadvantages
-------------

* Low level coding with C/C++ is much more difficult, will take longer to add features/debug

Recommendation: As much of the code is already written and this gives us the greatest flexibilty in the long run, I think this is the way to go. 


PyOpenGL
========

PyOpenGL exposes at the Python level a wrapped version of the C OpenGL API. 

Advantages
----------

* Adds nice Python error handling to make it easier to develop OpenGL code.

Disadvantages
-------------

* No code is currently written in PyOpenGL
* Would need to learn PyOpenGL before getting started (minimal)
* Could cut off options (client/server renderer, fully offscreen) down the road

Recommendation: If we were starting fresh this may be the way to go. As it is, it would take time to learn and might be limited.

Cython + Existing Rendering Library
===================================
In this approach we take an existing 3D rendering library/engine and use it to rasterize the image. We then grab the rasterized pixels and return them as a numpy array. This is similar to the pure OpenGL approach, but we avoid re-inventing the wheel (in terms of the OpenGL plumbing).

There are two major types of library:

1. Lower level OpenGL wrappers
2. Full-blown rendering engines

The advantage of the OpenGL wrappers is we can write our own shaders. However, this is also a disadvantage when it comes to getting things up and running quickly.

Full-blown rendering engines are easy to setup but are not particularly portable. For example, OpenSceneGraph has around 20 shared libraries that are required to get something rendering.

Possible Libraries
------------------

* [OpenSceneGraph](http://www.openscenegraph.org) - A full rendering engine including model loading and a scene manager.
  - Easy to install on Unix.
  - Contains quite a lot of shared libraries.
  - Easy to link against Gallium (OSMesa).
  - Contains a built in viewer module that makes it easy to create a basic renderer. Tal Hassner has already done some work [towards this](http://www.openu.ac.il/home/hassner/projects/poses).
* [Horde3D](https://github.com/horde3d/Horde3D) - A lightweight rendering library that focuses on a 'C' like API. 
  - Compiles down to a single static library on Windows and Unix
  - Seems to be a bit of a pain to create dynamic geometries
  - Unknown how to link with Gallium
* [bgfx](https://github.com/bkaradzic/bgfx) - Cross-platform wrapper around rendering engines, including DirectX and OpenGL. Still very low level, but makes loading shaders etc easy (especially on Windows).
  - Very low level
  - Unknown how to do offscreen rendering (windowless context/software rendering)
  - Compiles down to single static library

Advantages
----------

* One of the faster options
* Less boiler plate code
* Could be more portable if the library ports easily to windows

Disadvantages
----------

* More complex to get a simple example working
* Will require building of complex external libraries
* Possibly needs linking to software rasterizer manually.

Existing High Level Rendering Engine (VTK)
=============================================
This would entail using an existing complex package that 'makes rendering easy' e.g. VTK. At the moment, the only viable option is to use VTK. For example, Mayavi has a tutorial on 'headless' rendering [here](http://docs.enthought.com/mayavi/mayavi/tips.html).

Advantages
----------

* Very fast setup
* We already have a dependency on VTK
* Mayavi already has provisions for headless rendering

Disadvantages
----------

* VTK is a very complex dependency
* VTK has to be completely rebuilt to link against Gallium
* Unknown how to do more complex rendering, such as pre-filling a texture buffer with a background (think morphable models).
