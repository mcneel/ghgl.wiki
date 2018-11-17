# NOT COMPLETE - STILL EARLY DRAFT
GhGL consists of two components:
1. **GL Shader** - a general purpose OpenGL shader component
1. **GL Mesh Shader** - an OpenGL shader component with a mesh input to make it easier to work with meshes

This lesson will focus on the general purpose **GL Shader** component

### 1 - Drag a GL Shader component on to the canvas
"SHOW IMAGE"
By default, the component has two inputs labeled **vertex** and **color**. Customizing the inputs will be covered in another lesson, so let's just leave everything as it is for now.
### 2 - Wire up the component inputs
"SHOW IMAGE"
Create a point component and a color component and wire them to the **vertex** and **color** inputs. For the point component, set the data in the component to **three points** and set the color component to any color. Set the preview for the point component to off so the points don't interfere with what the GL Shader component. If everything worked, you should see three dots on the screen where the point locations were specified.
### 3 - Adjust how the input is interpreted
Bring up the right click context menu for the component. "SHOW IMAGE"