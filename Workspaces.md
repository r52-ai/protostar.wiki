One composition supports three ways of working. Switch from the header to change the arrangement of the panels. The selection, frame, viewer inputs, undo history and pending proposals stay with the shot.

| Workspace | Use it when… | What gets the most space |
| --- | --- | --- |
| **Flow** | You are building a composite or tracing an unexpected result | The graph, with Properties below the viewer |
| **Focus** | You are adjusting colour, comparing results or checking edges | The viewer, with Properties at the side |
| **Motion** | You are changing timing or matching keyframes across layers | A full-width timeline below the graph, viewer and Properties |

![Flow workspace with the tall graph on the left, viewer on the right and colour wheels underneath](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/flow.png)

*Flow is the starting layout in the development build. The selected Grade shows its Lift, Gamma and Gain controls.*

## Read the graph

Follow the main image downward. A Merge normally takes the background at **B** from above, the foreground at **A** from the left and a mask from the right. The arrow marks the receiving input. Insert a **Dot** when a wire needs a clearer path.

A short graph pane can show a horizontal overview. Switching to the overview does not move the nodes in the saved comp. Use the full graph to rearrange them. Narrow panes show fewer thumbnails so names stay visible.

## Compare a change

![Focus workspace with a vertical divider between the original and proposed grades](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/teach-focus.png)

Select a parameter and try **Teach me**. Drag the viewer divider to compare the original and proposed change at the same frame. Check the brightest and darkest parts of the shot. **Apply** accepts the proposal as one undo step. **Discard** leaves the original intact. **Esc** closes the comparison and keeps the proposal available.

Pin Properties to keep one node's controls visible while selecting a different node. A Grade wheel adjusts colour balance. Use the numerical fields for a precise setting.

## Animate a parameter

![Motion workspace showing layer tracks and keyframes across the lower panel](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/motion.png)

Select a node, touch the setting to animate, move to a frame and set a key. Move to another frame and change the value. Scrub across both keys to check the movement between them. The Layers view and the node graph refer to the same composition.

## Default shortcuts

The panel under the pointer matters. If a shortcut appears to do the wrong thing, check the pointer position and whether a text field is active.

| Key | Over the graph | Over the viewer |
| --- | --- | --- |
| R | Read | Red channel |
| G | Grade | Green channel |
| B | Blur | Blue channel |
| P | Roto | Play or pause |
| W | Write | Wipe comparison |

Over the graph, **M** adds Merge, **T** adds Transform, **Shift+X** swaps the first two inputs, and **.** adds a Dot. **Ctrl+click** on a wire inserts a Dot in place.

See [what each node does](https://github.com/r52-ai/protostar/wiki/Node-catalogue) or [how proposals work](https://github.com/r52-ai/protostar/wiki/AI-and-automation).
