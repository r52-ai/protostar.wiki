**Pre-beta · 19 December 2026** — ProtoStar is being developed on Windows. The first public source release is planned alongside a usable core beta. Dates, scope and ordering beyond that milestone are provisional.

**How to read this page.** *In development* describes work present in the development build or actively being integrated. *Beta target* describes the proposed release checks. *Exploration* describes possible future directions with no release commitment.

## Feature roadmap

| Area | In development | Beta target | Later possibilities |
| --- | --- | --- | --- |
| **Compositing** | [32 nodes](https://github.com/r52-ai/protostar/wiki/Node-catalogue) plus Group, Input, Output and Dot | Verify representative graphs, edge cases and CPU/GPU image agreement | Colour Curves, retiming, clone paint |
| **Workspace** | Flow, Focus, Motion, pinned Properties, Grade wheels, keyframes and comparison | Preserve selections, keys and pending edits across layouts, window sizes and display scaling | Refine layouts and navigation using artist feedback |
| **Learning** | [14 fundamentals lessons](https://github.com/r52-ai/protostar/wiki/Lessons), picture checks, hints, offline book and local worked answers | A first-time learner completes a lesson, explains the result and repeats the technique on another shot | Guided shots and instructor-built sequences |
| **Lesson creators** | Runtime installation and validation, local drafts and progress. Visual authoring and exchange are being integrated | Export a tested lesson and complete it in another offline profile without a rebuild or restart | Course collections, translation and shared classroom libraries |
| **Discovery** | Local library, search, built-in and installed collections | Make import, version review and removal dependable without an account | Curated free marketplace, verified creators, moderation and optional paid distribution |
| **AI and automation** | Optional Claude assistant, Teach me comparisons, command line, Python and MCP | Check approval, cost disclosure, cancellation, undo and headless behavior | Evaluate additional providers including OpenAI and a possible ComfyUI bridge |
| **Production workflows** | Three examples and three [recipes](https://github.com/r52-ai/protostar/wiki/Recipes-and-examples) covering keying, CG integration and finishing | Reproduce a complete shot, save versions, reopen and render a deliverable | More recipes and guided production exercises |
| **Media and colour** | EXR, PNG, JPEG, sequences, OpenColorIO and optional movie I/O through FFmpeg | Check tagged media, alpha, frame ranges and output colour on representative files | Broader format and hardware coverage based on real shots |
| **Performance and delivery** | Tiled rendering, background work, cached playback and Windows packaging | Measure and publish performance on named hardware. Verify an install, upgrade and removal on a clean machine | Further optimization and platform evaluation |

## Proposed beta checklist

These are review criteria. They are not a list of tests already passed.

- [ ] **Finish a shot.** Start from an example or a plate, combine layers, adjust colour, animate a setting and render a frame range. Reopen the saved project and compare the output.
- [ ] **Protect work.** Exercise undo, redo, autosave, unsaved recovery, interrupted writes and a missing media file.
- [ ] **Trust the image.** Test alpha, edge pixels, EXR layers, colour transforms and CPU/GPU comparisons. Record known differences and hardware limits.
- [ ] **Learn offline.** Run all fourteen lessons without a model key. Check the thirteen measured exercises and manually complete the project-versioning task.
- [ ] **Share a lesson.** Install a fifteenth lesson in a second profile, pass it, update it during an open attempt, restore an older edition and remove it without losing saved work.
- [ ] **Review assistant behavior.** Test a proposed change, a declined request, a failed request and an undo. Confirm that the local learning workflow remains usable without an AI provider.
- [ ] **Prepare the public release.** Verify the Windows package, release notes, known issues, build instructions, licences, attributions and redistribution rights. Publish the application source when the core beta is ready.

## What could come next

### Nodes and shot work

A colour **Curves** node would let artists reshape tone and individual channels. This is distinct from the animation curves that already describe how a setting changes over time. A **Retime** node would go beyond the current FrameHold and TimeOffset. Tracking, paint, AI-assisted rotoscoping and keying require dedicated design and testing. Deep images, 3D and OpenFX hosting are longer-term explorations.

Each proposed node should have a clear shot use case, a reference image, documented controls, reproducible tests and a small lesson.

### Teaching and distribution

A candidate guided-shot sequence progresses from placing a logo, to matching a grade, integrating a keyed foreground, matching grain and compositing a CG object. The objective is to transfer a skill to a new image.

The proposed marketplace starts with free, reviewed releases. Verified publishers, compatibility checks, attribution, reports and withdrawals would come before any paid distribution. Local lesson exchange should remain independent of the service.

## How to give useful feedback

Share the goal, what you tried, the smallest example that shows the issue and what you expected to see. For a visual issue, include the frame, display view and a picture you have permission to share. For a lesson, tell us which step was unclear and what you understood after the hint.

[Open project issues](https://github.com/r52-ai/protostar/issues) · [Design specifications](https://github.com/r52-ai/protostar/wiki/Design-specifications) · [Project overview](https://github.com/r52-ai/protostar/wiki/Home)
