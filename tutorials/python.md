# Scripting Graphite in Python and Jupyter notebook

Graphite can be scripted in Python, in two different ways (either _Python in Graphite_ or
_Graphite in Python_). Both ways rely on the `gompy` plugin, so the first thing to do
is to compile it (for now you need to do it, in the future there will be precompiled wheels)

Installing Python
-----------------
You need to install Python3.
- Under Linux, you can use the standard distribution package. You will need to install also
  the development package (`python3-xxx-dev`)
- Under Windows, I recommend the [Anaconda](https://www.anaconda.com/download) distribution

Compiling `gompy`
-----------------

1) Edit `GraphiteThree/plugins/OGF/plugins.txt`, add the following line:
```
   add_subdirectory(gompy)
```

2) Re-build Graphite. You will need to re-configure (`configure.sh` or `configure.bat`) then build with `CMake`
   (follow the instructions [here](https://github.com/BrunoLevy/GraphiteThree/wiki#installing))

Testing if `gompy` works
------------------------

[[programs_python.png]]

1) start Graphite, open the `Programs` module (left toolbar, see Figure)
2) in the `File` menu of the `Programs` module, select `New->Python`. _If the entry is not there in the menu, it means that `gompy` was not properly compiled or installed_
3) in the editor, type `print("hello from Python")` then run the program by pressing `<F5>`

An example: computing the difference between two spheres
--------------------------------------------------------

Let us now create a more interesting program. First thing, we will create two spheres, as follows:

```Python
#   Python
scene_graph.clear()
S1 = scene_graph.create_object(classname='OGF::MeshGrob',name='S1')
S1.I.Shapes.create_sphere(center='0 0 0')
S2 = scene_graph.create_object(classname='OGF::MeshGrob',name='S2')
S2.I.Shapes.create_sphere(center='0.5 0 0')
```

Everything that you can do in the Graphite interface, you can script it in Python. The `scene_graph` is the main Graphite object, that contains all the shapes that you will create. In the first line, we clear it (then when running the script multiple times, you will restart from a fresh scenegraph). Then we create a mesh. Objects are created in the scenegraph using the `create_object` function, that takes the classname of the object (it will be nearly always `OGF::MeshGrob`, but there are other Graphite object classes that you can use, for voxel objects for instance). Then it takes the name of the object, as it will appear in the left toolbar of Graphite.

Then we create a sphere. If you were doing that manually, you would use the menu `Surface->Shapes->create sphere`. Programatically, the menus correspond to `Interface`s. A Graphite object can have multiple `Interface`s, they are accessed through `object.I.xxx` where `xxx` is the interface name. Note that Graphite's programming editor has automatic completion, it helps a lot ! By hovering a word in the editor, you also obtain some documentation in a help bubble.

OK, so we do that a second time to create another sphere, shifted to the right. If you press `<F5>` now, you will see both spheres appearing.

Now we can compute the difference between both spheres and hide the initial spheres, as follows (press '<F5>' again to see the result):

```Python
S1.I.Surface.compute_difference(other='S2',result='difference')
S1.visible=False
S2.visible=False
```

Note that the command takes as argument the names of the objects, not the objects, this is a common source of errors. (It is so  because in the interface the user selects the name of the objects in a pulldown menu). 

_Graphite in Python_ mode
-------------------------

[[install_gompy.png]]

Let us see now how Graphite commands can be imported in an existing Python environment. Graphite has a built-in tool to do that, it is available from the `Programs` module, `Examples->Python` menu, `install_gompy.lua` entry, as shown in the Figure above. Run the script with `<F5>`, this will install `gompy` in the first writeable Python environment declared in `PYTHON_PATH` (_If you want to install `gompy` in a specific Python environment, make sure it appears first in `PYTHON_PATH` before starting Graphite_). This will copy Graphite and Geogram DLLs/shared objects to the Python environment, and generate a small Python initialization code.

Now you can use all Graphite commands in Python ! Start your Python interpreter and import Graphite's module (`gompy`). If everything goes well, you should see something like:

```
$ python3
Python 3.10.12 (main, Nov 20 2023, 15:14:05) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import gompy
o-[ModuleMgr   ] Loading module: luagrob
o-[ModuleMgr   ] Loading module: mesh
o-[ModuleMgr   ] Loading module: voxel
>>> 
```

Now you can write some Python scripts. Here is a small example program that computes the difference between two spheres and saves it to a file:

```Python
import gompy
scene_graph = gom.meta_types.OGF.SceneGraph.create(interpreter=gom)
S1 = scene_graph.create_object(classname='OGF::MeshGrob',name='S1')
S2 = scene_graph.create_object(classname='OGF::MeshGrob',name='S2')
S1.I.Shapes.create_sphere(center='0 0 0')
S2.I.Shapes.create_sphere(center='0 0 0.5')
S1.I.Surface.compute_difference(other='S2',result='R')
scene_graph.objects.R.save('difference.obj')
```

There is a small difference as compared to scripts written in _Python in Graphite_ mode: when you start, no Graphite object exists, so you need to create the scenegraph. It is created using the Graphite object model, projected into Python, accessed through `gom.meta_types`. Note that `OGF::SceneGraph`'s constructor needs the interpreter (`gom`) as an argument (_which may seem weird, but there can be several interpreters running, for instance when Graphite runs programs in Lua and in Python simultaneously_). Once the scenegraph is created, you can manipulate it just as we previously did in Graphite.

Jupyter notebooks
-----------------

WIP

Tips and tricks
---------------

WIP


