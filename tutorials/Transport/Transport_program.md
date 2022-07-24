# How to program your own semi-discrete optimal transport at home

## Prerequisites

Before starting, if you do not have it already, you will need to install
the Graphite software (and its WarpDrive plugin, that is included
in the distribution):

- if you are under Windows, install pre-compiled package ([instructions here](https://github.com/BrunoLevy/GraphiteThree/wiki/installing_Windows))
- if you are under Linux or MacOS, install Graphite from sources ([instructions here)[https://github.com/BrunoLevy/GraphiteThree/wiki#installing])

## Programming with Graphite

In this tutorial, we will use the LUA programming language. LUA is a
scripting language similar to Python, if you know Python already you
will (nearly) find yourself at home. More information about LUA
[here](https://www.lua.org/docs.html).

_Why LUA rather than Python ?_

 - LUA is smaller/faster/more elegantly designed (in my own opinion). 
 It is directly included in Graphite (nothing to install).
 - If you really prefer Python (that is much more popular than LUA and that
 has many existing packages), there will be a Python version of
 this tutorial soon (Graphite also supports Python through the "gompy" plugin).

Now you can take a quick look at the [Scripting Graphite](scripting) tutorial
to see how the editor works (see in particular automatic completion and
help bubbles that can save you some time).

## Step 1: Laguerre diagrams

### Create a square
```lua
scene_graph.clear()
Omega = scene_graph.create_object('OGF::MeshGrob')
Omega.rename('Omega')
Omega.I.Shapes.create_square()
Omega.I.Surface.triangulate()
```

### Sample it with random points
```lua
N = 100 -- Number of points
Omega.I.Points.sample_surface(
   {nb_points=N,Lloyd_iter=0,Newton_iter=0}
)
points = scene_graph.objects.points
```

### Compute Laguerre diagram
```lua
RVD = scene_graph.create_object('OGF::MeshGrob','RVD')
weight   = NL.create_vector(N)
points.I.Transport.compute_Laguerre_diagram(
   Omega, weight, RVD, 'EULER_2D'
)
RVD.shader.painting='ATTRIBUTE'
RVD.shader.attribute='facets.chart'
RVD.shader.colormap = 'plasma;false;732;false;false;;'
RVD.shader.autorange() 
```
