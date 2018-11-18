# NOT COMPLETE - STILL EARLY DRAFT
GhGL consists of two components:
1. **GL Shader** - a general purpose OpenGL shader component
1. **GL Mesh Shader** - an OpenGL shader component with a mesh input to make it easier to work with meshes

This lesson will focus on the general purpose **GL Shader** component

### 1 - Drag a GL Shader component on to the canvas
<img src="https://github.com/mcneel/ghgl/blob/master/docs/lesson1/glshader.png" width="350">

By default, the component has two inputs labeled **vertex** and **vcolor**. Customizing the inputs will be covered in another lesson, so let's just leave everything as it is for now.
### 2 - Wire up the component inputs
<img src="https://github.com/mcneel/ghgl/blob/master/docs/lesson1/inputs.png" width="350">

Create a point component and a color component and wire them to the **vertex** and **vcolor** inputs. For the point component, set the data in the component to **three points** and set the color component to any color. Disable the preview for the point component so the points don't interfere with what the GL Shader component draws. If everything worked, you should see three dots on the screen where the point locations were specified (if you squint hard enough you can see three points in the above image.)
### 3 - Adjust how the input is interpreted
<img src="https://github.com/mcneel/ghgl/blob/master/docs/lesson1/drawmodes.PNG" width="400">

Bring up the right click context menu for the component. "SHOW IMAGE"