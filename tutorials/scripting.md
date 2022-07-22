# The Graphite programs module

Graphite has an embedded scripting language, based on LUA. It can also be scripted in
Python using the `gompy` plugin.

[[text_editor.gif]]

Graphite has a `</> Programs` module. It is a text editor that can be used to write
simple programs. It is a bit basic as an editor, but the big advantage is that it
is completely aware of what Graphite can do, so it has automatic completion (using
the `<tab>` key) and help bubbles: if you hover a function with the mouse it will
display what the function does and what are its arguments, if you do that twice
it will write the default arguments, and if you hover an object it will list all
the functions supported by this object. As shown in the
small video above, it makes it very easy to quickly write programs, by pushing
`<tab>` and hovering the code.

*Note* Completion and help bubble works for objets that are already constructed, hence
you may want to run your code (`<F5>`) often to be able to use autocompletion. Sometimes
it will be useful to only execute a part of your program (for instance, just the new line
or block you just typed). If there is a text selection, `<F5>` only runs the selected text
(to create a text selection, use the mouse, or use `<shift><right arrow>`).

# Scripting the Graphite scene-graph in LUA

By default, Graphite scripting language is LUA. Refer to
[https://www.lua.org/docs.html](LUA documentation) for general information
about the LUA language. The remainder of this tutorial will focus on Graphite
specific functions.

The main object in Graphite is `scene_graph`.
To see its list of functions, type `scene_graph` somewhere in the editor, and hover it
with the mouse.

Now it us create an object, so type `scene_graph.create_object(` (or use the completion,
type `sc` then `<tab>` then `.cr` the <tab>), then hover it with the mouse to see the
online help, then press `<tab>` again to generate a function call with the default
arguments. You will see that the list of arguments is between both parentheses and
curly braces, this is because sometimes we find it easier to have the names of the
arguments in the call, hence all Graphite functions can take either a list of (unnamed)
arguments, or a list of name-value pairs (the curly braces are there to construct
a dictionary, because named arguments are not natively supported by LUA, unlike Python).

Now for `classname`, write `'OGF::MeshGrob'` (do not forget the quotes), and for
`name` write `'S'`.

Press `<F5>`, you see that a new object appears in the Scene (top left).

Now you want to have a LUA variable that corresponds to the created object. Now type:
```
   S = scene_graph.objects.S
```

If you want to see what it does, select the line, push `<F5>`, and hover the left-hand `S`


Let us see now how to apply commands on this object. If you want to create a sphere, you can invoke
`Surface/Shapes/create sphere` from the menu. In LUA, all the menus attached with an object are
callable from `interfaces` attached to the object. To see the interfaces available for our object
`S`, type `S.I.` then hover it and press `<tab>`. There is a `Shapes` interface that corresponds
to the `Surface/Shapes` menu. Now press `create_sph` then `<tab>` twice, and you will obtain:
```
   S.I.Shapes.create_sphere({precision=4,radius=1,center='0 0 0'})
```

Select the line and press `<F5>`. Normally you will see the sphere appear.

*Note* you can start your script with `scene_graph.clear()`, then you can call it using `<F5>` without
needing to select the new line and without fearing creating multiple objects.

Your script should look like that now:

```
-- Lua (keep this comment, it is an indication for editor's 'run' command)
scene_graph.clear()
scene_graph.create_object({classname='OGF::MeshGrob',name='S'})
S = scene_graph.objects.S
S.I.Shapes.create_sphere({precision=4,radius=1,center='0 0 0'})
```

In Graphite, *everything* you can do interactively can be scripted in LUA. Let us see
how to change graphic attributes.

Now in the editor, write `S.shader` and hover it with the mouse. It says that `S.shader`
is an `OGF::MeshGrobShader` and gives the names and values of all its attributes.
We see for instance that `S.shader.mesh_style` is equal to `'false; 0 0 0 1; 1'`, which
means mesh display disabled (`false`), color black (`0 0 0 1`, the `1` is for transparency,
means opaque here), and the last one is mesh width. Let us display the mesh in blue with
width 2:

```
S.shader.mesh_style = 'true; 0 0 1 1; 2'
```

The programs module has an `Examples...` menu, with some scripts in different languages.
the example `Examples.../Lua/useful_tips.lua` shows more examples for scripting the
scene-graph.

