---
title: "Blender: How to use Cad Sketcher"
author: Nimesh Chahare
layout: post
date: 2023-11-15
description: Installing CAD Sketcher in Blender and making a first part with it
tags: resources
---

I am trained as a mechanical engineer, and I was taught to use SolidWorks. But it is paid software, and the university doesn't have it in a way that I can conveniently install it on my own computer. There are other options, but once you have experienced SolidWorks, they don't feel the same.

I was talking to my cousin, and they mentioned Blender. Blender had a lot of appeal for me. It is open source, it integrates very well with Python, and many people doing creative work, like animation, games and movies, use it, and it's all 3D objects. So I thought it would be cool to learn. But Blender is made differently from CAD software. CAD software is built around processes, like extrusions and cuts, while Blender is more of a sculpting software, and the learning curve was kind of steep for me.

Blender has a lot of plugins that let you do cool things, so I wanted to see if anybody had made one for CAD. That's how I found [CAD Sketcher](https://makertales.gumroad.com/l/CADsketcher), a free and open-source add-on, and it works very well. It lets you draw 2D sketches with constraints and dimensions, like in SolidWorks, and then turn them into 3D objects. Here are my notes, mostly from two YouTube videos linked at the end.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/cadsketcher.jpg" title=" " class="img-fluid rounded z-depth-1" %}
</div>

**Installing CAD Sketcher**

1. **Download it:**
    - Go to the [Gumroad page](https://makertales.gumroad.com/l/CADsketcher). CAD Sketcher is free, but you can pay something if you want to support the project. If not, enter zero and click "I want this."
    - This downloads a zip file, which you will install in Blender.
2. **Install it:**
    - Open Blender and go to Edit > Preferences > Add-ons.
    - Click Install and choose the downloaded zip file.
    - Type "CAD" in the search bar. CAD Sketcher will be listed there. Tick it to enable the plugin.
    - Install the solver module: click "Install from pip" and wait for a moment. If something goes wrong, a warning will ask you to restart Blender.
    - Restart Blender anyway.
3. **Adjust the preferences (optional):**
    - In the same Add-ons section, check that CAD Sketcher is installed.
    - I changed the entity size (up to 3), the text size (up to 45), and the decimal and angle precision (to 1). You can also change the theme colours.
    - Save the preferences.

**Making a first part**

1. **Create a sketch:**
    - Press N to open the side menu, or click the little arrow on the right side.
    - Open the "Sketcher" tab.
    - Click "Add Sketch". The construction planes appear and ask where you want to start. Choose a plane.
2. **Inside the sketch:**
    - You will see a small point at the origin, which is a solved 2D point of the sketch.
    - If you want, move the 3D cursor somewhere else with Shift + right-click, so it's not in the way.
3. **Draw a shape (a block in this case):**
    - Use the rectangle tool, left-click and drag. Horizontal and vertical constraints appear automatically.
    - To centre the shape, draw a diagonal line with the line tool. Right-click cancels the current action.
    - Convert the line into a construction line.
    - The constraints are in the Sketcher sidebar, in the tools section. Press N to toggle the sidebar.
    - Add a midpoint constraint between the origin and the construction line to centre the shape.
4. **Add dimensions:**
    - Use the distance constraint to set dimensions between points, e.g. 5 millimetres.
    - You can delete constraints by clicking on them, or from the list in the sketch.
5. **Fully constrain the sketch:**
    - Keep adding constraints, e.g. make the sides equal, until the sketch is fully constrained.
    - Convert the sketch into a mesh or a bezier. I used mesh.
    - Click "Leave Sketch".
6. **Give it thickness:**
    - Select the new face.
    - Add a Solidify modifier with a thickness, e.g. 4 millimetres. Solidify works like an extrude tool.
7. **Edit the sketch later:**
    - Click the pen icon to go back into the sketch.
    - Change a dimension, e.g. from 5 to 2 millimetres, leave the sketch, and the mesh updates.
    - To draw on top of a surface, add a workplane on that face. Sketch and solidify.
8. **Join objects:**
    - Different sketches are different objects. To connect them, you have to join them.
    - Select one object, add a Boolean modifier, choose Union, and pick the other object.
    - Once you apply the modifier, you can delete the extra object.
9. **Cut:**
    - Use the same Boolean modifier, with the Difference option.
10. **Array:**
    - For repeated structures, make one object and add an Array modifier.
    - Choose the offset and the number of copies.
    - Combine it with a union or difference.
11. **Export as STL:**
    - Check that all the modifiers are applied.
    - Delete all the objects you don't use.
    - Check the Scene Collection in the right panel. Only the object you care about should be there.
    - Save the blend file.
    - Export it as STL.

It is definitely not like SolidWorks, but it works. And most importantly, it is free.

To install CAD Sketcher, you can follow [this video](https://www.youtube.com/watch?v=92QmjS-xDaI). To learn the shortcuts and how it really works, watch [this one](https://youtu.be/1jNDLUDL0gc?si=uuMff0eHfWGecrSa).
