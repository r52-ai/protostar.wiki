ProtoStar is a Rust desktop application with an **egui** interface, a **wgpu** rendering path and an editable composition model. The desktop, command-line interface, Python client and MCP server speak the same command language.

## Follow one change

Imagine raising Gain on a Glow node.

1. **Intent.** The property editor describes which setting changed. A script can ask for the same edit by name.
2. **Validation.** The session resolves the node, checks the parameter type and records an accepted edit. A proposed change can be held separately while the artist compares it.
3. **Evaluation.** The viewer requests an output, frame and region. Glow needs pixels beyond that region to spread light into it. The engine asks earlier nodes for that larger area.
4. **Rendering.** Processing runs forward through the graph. Previously computed tiles can be reused when their inputs and settings match. A newer request can supersede work on an older frame.
5. **Display.** The viewer applies the selected display transform. Changing viewer exposure helps inspect an image. It does not change the Grade or Glow settings written into the comp.
6. **Verification.** A lesson may measure two patches of the rendered result. The measurement is tied to the state that produced it. Editing the graph calls for a fresh check.

## Subsystems and decisions

The numbers below identify architecture decision records in the development project. Their summaries are included here so the design can be read before the source release.

| Area | Design choice | Relevant records |
| --- | --- | --- |
| Model and edit history | Stable object IDs, typed ports, animated parameters and transactions keep manual and automated edits consistent | 0004–0007, 0046 |
| Image bounds | A display window defines the format. A data window defines where pixels exist, including pixels outside the visible frame | 0008, 0019 |
| Processing | Request only needed regions, use 256 × 256 tiles by default, and allow multi-pass kernels and higher precision where needed | 0015, 0017–0021, 0041 |
| Colour | OpenColorIO manages input conversion, working space and display. ACEScg is the default working space | 0009, 0014, 0053 |
| Desktop and playback | Share the GPU with the viewer, run rendering off the interface thread, and read ahead during playback | 0037–0039, 0042–0045 |
| Animation | Parameters can be keyed. Expressions can refer to other controls, and references follow supported graph edits | 0006, 0049, 0052 |
| Recipes and groups | Expose inputs, outputs and useful controls on a reusable graph. A guide describes its stages | 0012, 0028–0033, 0050 |
| Assistant and scripting | Clients share the command schema. Sessions control access and proposals. Python runs outside the comp | 0034–0035, 0048, 0051, 0056 |
| Teaching | Each processing node has a guide. Topic lessons package text, a starting graph and a task | 0013, 0057, 0060 |
| Graph and layouts | Keyboard focus follows the pointer. Straight wires and Dots help organize the graph. Workspaces change pane arrangement | 0061–0062, 0064 |
| Portable lessons | Validate an external lesson against restricted types and keep the current edition pinned while a learner works | 0063 |

The earlier first-pass evaluator in 0031 was superseded by the expression design in 0049. The portable lesson and workspace decisions originated as proposals. Their implementation status is tracked on the [roadmap](https://github.com/r52-ai/protostar/wiki/Roadmap).

## Files, colour and recovery

- **Composition.** A `.comp` file holds the editable shot. Keep referenced footage available when moving between machines. A saved comp, a reusable recipe and a portable exercise serve different purposes.
- **Images.** Read and Write support EXR, PNG, JPEG and image sequences in the development build. EXR can carry multiple layers, such as separate lighting passes.
- **Movies.** Supported movie input and output use an external FFmpeg installation with FFprobe. The compositor handles picture frames. Movie audio is outside the current scope.
- **Colour.** With the built-in configurations, the viewer starts with the Un-tone-mapped view. Check input interpretation and the display view before adjusting the grade. Confirm the output transform on a test render.
- **Recovery.** The design combines saved versions, a journal and recovery for unnamed work. Release checks include interrupted saves and reopening unsaved sessions.

## Boundaries

Expressions use a limited language. There is no embedded Python interpreter in a composition. A portable lesson supports a narrower set of nodes and edits than a normal shot. The lesson reader must validate those restrictions before using the supplied graph, answer or illustration requests.

See [the product and interaction specifications](https://github.com/r52-ai/protostar/wiki/Design-specifications) for acceptance scenarios and [the assistant guide](https://github.com/r52-ai/protostar/wiki/AI-and-automation) for the user-facing approval model.
