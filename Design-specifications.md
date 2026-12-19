This is the public design summary for the pre-beta project. It captures what the product must do and how to judge the result. The detailed engineering specifications and decision records are planned for the source release. [The roadmap](https://github.com/r52-ai/protostar/wiki/Roadmap) distinguishes working features from targets.

## 1. Product scope

The primary user is a solo artist who needs to finish a colour-managed 2D shot. The same tools should help a beginner understand the shot, an instructor explain it and a technical artist automate it.

The three reference workflows are a green-screen composite, a CG element over a plate and a finishing look. Together they exercise keying, edge treatment, layer selection, light matching, grading and output. ProtoStar focuses on individual shots. Editorial timelines, sound editing, 3D scene assembly and a collaboration server are outside the initial scope.

**Test of the design.** An artist can identify what changed, see the graph responsible and revise the result without starting over.

## 2. Composition and data model

The composition is an editable graph. Nodes have stable IDs, versioned types, named ports, parameter values and optional animation. The graph and Layers present the same data. The composition carries format, time range, frame rate and colour settings. Panel layout belongs to the user.

**Test of the design.** Save a comp, reopen it, rename a node and switch workspaces. Connections and animation should survive. Compare the same frame with the original.

## 3. Commands and automation

Every client uses a shared vocabulary for queries, changes and session operations. Commands validate inputs before changing the model. Related edits can form one undoable operation. An assistant can stage a proposal for review.

**Test of the design.** Make an equivalent change manually and through an authorized client. Inspect the same graph and compare the rendered output. Discarding a staged edit must leave the original unchanged.

## 4. Nodes and image processing

A node defines its inputs, outputs, parameters, useful controls, documentation and behavior. A new processing node needs a CPU reference, the appropriate rendering implementation, tests and a teaching guide. The proposed beta review includes image comparisons across render paths, color spaces, image boundaries and keyframes.

**Test of the design.** Explain one node using an example frame. Show its behavior at the image edge, at a neutral setting and at an extreme setting.

See the [32 compositing nodes and graph utilities](https://github.com/r52-ai/protostar/wiki/Node-catalogue).

## 5. Recipe format

A recipe packages a graph, input slots, public controls, stages and outputs. It can supply first-pass settings, checks, a guide and reference examples. The graph remains available for inspection. A recipe describes a reusable production setup. A lesson describes a task for a learner.

**Test of the design.** Substitute a new plate, change an exposed control and follow the effect down to the underlying node. Explain any failed check in terms the artist can act on.

See [the three reference shots](https://github.com/r52-ai/protostar/wiki/Recipes-and-examples).

## 6. Interface and interaction

Flow emphasizes graph construction, Focus emphasizes the picture, and Motion emphasizes timing. The viewer, properties, selection, proposals and history follow the composition across layouts. Straight wires and named ports make image flow readable. The Learn panel stays beside the picture so the learner can inspect the area being assessed.

**Test of the design.** Pin a control, change workspaces and verify that the same selection, frame and pending proposal remain available. Repeat at a laptop window size and with display scaling.

See [the workspace guide](https://github.com/r52-ai/protostar/wiki/Workspaces).

## 7. Learning plan

The teaching system has four complementary forms. A node guide explains a tool. A topic lesson asks the learner to solve a small problem. A recipe guide explains a shot stage by stage. A proposed guided shot combines several skills on unfamiliar material.

**Test of the design.** After completing a lesson, a beginner can predict a change, identify the relevant node and repeat the technique on another shot. This is a proposed learning outcome, not a completed user study.

See [the fundamentals curriculum](https://github.com/r52-ai/protostar/wiki/Lessons).

## 8. Portable lesson library

Authors need to capture a starting graph, demonstrate a solution, define checks and share one file. The library holds a specific edition open so a correction cannot silently move the goalposts during a lesson. Reading and testing must work offline. The first format restricts graph types, solution steps and rendering costs.

**Test of the design.** Have two users exchange a lesson while both apps are running. Test the initial and solved pictures, update the file, reopen the previous edition and remove the package without losing the learner's saved work.

See [lesson authoring and distribution](https://github.com/r52-ai/protostar/wiki/Creating-and-sharing-lessons).

## How design changes are recorded

An architecture decision record (ADR) explains the problem, decision, trade-offs and alternatives. A proposed decision can have a working prototype. Acceptance and public release are separate milestones. The [architecture overview](https://github.com/r52-ai/protostar/wiki/Architecture) groups the decisions by subsystem.
