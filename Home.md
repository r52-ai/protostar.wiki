# ProtoStar

**Learn compositing by building a shot.** ProtoStar is a node-based 2D compositor for artists, students and instructors. Its graph shows how an image was made. You can inspect any step, change it, and see what happened to the picture.

**Pre-beta · Windows first** — This wiki documents a development build. The [public repository](https://github.com/r52-ai/protostar) will host the source and first beta when the core workflows are ready. There is no public build to install yet.

![ProtoStar in Flow with the first lesson beside the node graph and a sunset in the viewer](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/lesson-flow.png)

*In the first lesson, a balloon exists in the graph but is missing from the sunset. One connection puts it in the shot.*

## Where to start

| I want to… | Start here |
| --- | --- |
| Understand a composite without installing anything | [Put a balloon over a sunset](https://github.com/r52-ai/protostar/wiki/First-composite) |
| Find a tool or learn the interface | [Flow, Focus and Motion](https://github.com/r52-ai/protostar/wiki/Workspaces) · [Node catalogue](https://github.com/r52-ai/protostar/wiki/Node-catalogue) |
| Learn a skill or plan a class | [14 lessons](https://github.com/r52-ai/protostar/wiki/Lessons) · [Create and share a lesson](https://github.com/r52-ai/protostar/wiki/Creating-and-sharing-lessons) |
| Try a complete shot | [Examples and recipes](https://github.com/r52-ai/protostar/wiki/Recipes-and-examples) |
| Understand how an assistant can help | [AI, scripts and artist approval](https://github.com/r52-ai/protostar/wiki/AI-and-automation) |
| Review the engineering decisions | [Design specifications](https://github.com/r52-ai/protostar/wiki/Design-specifications) · [Architecture](https://github.com/r52-ai/protostar/wiki/Architecture) |
| See what is ready and what comes next | [Feature roadmap and beta criteria](https://github.com/r52-ai/protostar/wiki/Roadmap) |

## How the pieces fit

A **composition**, or **comp**, describes a shot. A **node** does one job, such as loading a plate, softening an edge or combining images. A wire carries the output of one node into another. The viewer shows the image at the point you choose.

A **lesson** gives you a starting comp, a task and feedback. A **recipe** gives you a reusable setup for your own footage. You can work by hand, ask an optional assistant for a change or use a script. The graph remains editable.

The core workflow is designed for offline use. The optional hosted assistant requires a connection and can incur charges. The community marketplace is a proposal.

## Project and licence

The planned source release uses **MIT OR Apache-2.0**. Original ProtoStar documentation, lessons and teaching illustrations are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit ProtoStar contributors and identify any adaptations. Third-party material retains its own terms.
