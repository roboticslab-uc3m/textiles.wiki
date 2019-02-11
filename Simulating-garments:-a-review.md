* Soft-body dynamics: https://en.wikipedia.org/wiki/Soft-body_dynamics
"many real-time cloth simulators (notably PhysX, Havok Cloth, and Maya nCloth) use position based dynamics (PBD)"

* Cloth simulation principles: https://graphics.stanford.edu/~mdfisher/cloth.html
* Cloth simulation in Blender Manual:  https://docs.blender.org/manual/de/dev/physics/cloth/introduction.html
* Untangling Cloth (Paper from Pixar about solving self-collisions in cloths): http://graphics.pixar.com/library/UntanglingCloth/paper.pdf

## Simulation engines

| Engine  |  License | Description |
|------------|-------------|-----------------|
| [Bullet](http://bulletphysics.org)  |  zlib license  | Provides c++ example of simple cloth simulation. Might be easy to integrate with existing (robotics) simulators. It says it is integrated in Maya and Blender. |
| [Carbon](http://numerion-software.com) | Propietary  | Nice results, but not free. |
| [CryEngine 3](http://mycryengine.com)  |  Free | It seems to be a full game engine. It's free, no fees or anything. CRYENGINE is supported on the Ubuntu 14 64bit Linux distribution. Uses VCloth 2.0 to simulate cloth. Difficult to integrate with simulators (other than the integrated one), oriented to render realistic-looking cloths. |
| [Digital Molecular Matter](http://pixelux.com)   | Propietary | Not  free, can be integrated in Maya as plugin.  |
| [Havok Cloth](http://havok.com)  | Non-free   | Not free. No information available.     |
| [Maya nCloth](http://autodesk.com/maya) |  Non-free  | $1,470.00 /year |
| [OpenCloth](https://github.com/mmmovania/opencloth) | open source | A collection of source codes implementing cloth simulation algorithms as well as soft body dynamics in OpenGL. Not intented to use in any simulation, only provides clues about implementation of cloth simulations. |
| [OpenTissue](http://opentissue.org)  |  zlib license  | Seens powerful, but lacks useful documentation. |
| [Physics Abstraction Layer](http://www.adrianboeing.com/pal/index.html) |  3-clause BSD license   | Wrapper for  multiple physics engines. Provides a unifier frontend to a physics simulator. |
| [PhysX](http://developer.nvidia.com/physx) | open source |very powerful simulator, fast as it uses GPU. Code available at Github (you have to register as NVIDIA developer first).  Also available as plugin for 3DS Max and   |
| [Phyz](http://phyz.ath.cx) |  Public Domain | Windows-only (requires also DirectX 9.0), 2.5D only  |
| [Simulation Open Framework Architecture](http://www.sofa-framework.org/) | LGPLv2.1+ | Oriented to medical simulation and research.  Docs are not clear enough. |
| [Step](http://edu.kde.org/step/) |  GPLv2 |Seems too simple, lacks information, no docs or download link.  |
| [SyFlex ](http://syflex.biz)  | Non-free | Not free, propietary software, lacks docs.  |
| [Unreal Engine](https://unrealengine.com) |  Propietary |  Unreal Engine 4 uses the PhysX 3.3 physics engine. Cloth articles can be created from meshes using the GUI of the SDK. |
| [Vega FEM](http://run.usc.edu/vega)  | 3-clause BSD license   | C/C++ library. Supports cloth but only doc in a user manual with 59 pages. Lacks examples.  |
| [Blender (software)](https://www.blender.org/) |  Free and Open Source |  Mainly though GUI, but Blender has Python API also. |

## Other engines
* https://www.marvelousdesigner.com/product/features