**In development.** A teacher should be able to send a class **one `.pslesson` file**. Compatible lessons can join a running library without compiling or restarting ProtoStar. Local exchange comes first. An online marketplace is a separate proposal.

The runtime commands exist in the pre-beta implementation. The native editor, installation screens and end-to-end classroom workflow are being refined. These instructions describe the intended experience.

## Design an exercise around a visible result

Imagine a neon sign on a brick wall. The letters are bright enough, yet no light reaches the bricks. Ask the learner to make the sign feel luminous while keeping the top of the wall dark.

| Starting image | Worked result |
| --- | --- |
| ![Bright pink letters on a dark wall with no light spilling onto the bricks](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/neon-start.jpg) | ![A controlled pink glow spreading from the letters onto nearby bricks](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/neon-result.jpg) |

1. **Create a lesson.** Start from a template, a compatible comp or a remix you have permission to share. Give it a title, a learning goal, a time estimate, a creator name and licence information.
2. **Capture the start.** For this exercise use a Noise background, Text, Merge and Glow. Set the glow strength to zero. Preserve the original composition.
3. **Write the guide.** Ask the learner to look above the letters. A first hint points to the missing light. A later hint points to Gain on the Glow node.
4. **Record the answer.** Demonstrate a correction on a copy. Review the parameter changes that will be included in the file.
5. **Choose two checks.** Sample the strip just above the letters and a second strip near the top. Require enough light nearby and limit the light farther away. A single brightness check would let an overexposed wall pass.
6. **Test as a learner.** Confirm that the start fails at least one check, the answer passes all checks and each step in the answer contributes. Try another acceptable result.
7. **Export.** Review the guide, visible text, creator details, licence and credits. Share the exported file by your usual classroom or file-sharing channel.

## A check that teaches the wrong thing

![Lesson Creator warning that the starting picture already passes because the check box overlaps the bright lettering](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/creator-drawing.png)

*Development screenshot. Box 1 overlaps the bright lettering. Both the start and the answer satisfy the minimum brightness, so this check cannot tell whether the learner added glow. Move the box above the letters, then test again. Box 2 protects the upper wall from excessive spill.*

## Install an exercise

Choose **Import lesson** or drop a file into the library. Check the claimed author, licence, version, task and compatibility. A local file's author is self-declared. **Install** adds it to the library. **Open lesson** starts the exercise as a separate action.

An open exercise stays on the edition you started. Updates take effect on a later open. Progress belongs to a specific edition. Removing the lesson preserves saved compositions and progress. Forgetting progress is a separate choice.

## What a version 1 file can contain

| Part | Scope |
| --- | --- |
| Identity | Stable lesson ID, edition, creator, licence and credits |
| Teaching material | Markdown guide, task, hints, named references and reflection questions |
| Starter graph | Constant, Noise, Shape, Text, Merge, Grade, Blur and Glow with restricted settings |
| Feedback | Regions, frames, image comparisons or acceptable RGB ranges |
| Answer | Parameter changes to existing supported nodes |
| Illustrations | Locally generated views of the starting or solved comp |

The file is a readable JSON document. Its solution is visible to anyone inspecting the file. Keep private information and assessment secrets out of the package. The first format excludes arbitrary scripts, external font paths, plug-ins, footage loaders and output writers.

The current development limits are **1 MiB**, 64 nodes, 16 answer steps, 12 checks, 8 illustrations, a maximum 1920 × 1080 frame and a 240-frame range. Checks may sample up to eight distinct frames. Built-in lessons can use a wider range of operations.

## Where sharing could go next

A future catalogue could add search by skill and duration, verified publishers, attribution, moderation and release history. The same installer would validate the lesson after download. Accounts, payments, pricing and creator revenue arrangements are undecided. Private offline exchange remains a design goal.

See [the proposed delivery stages](https://github.com/r52-ai/protostar/wiki/Roadmap) and [the built-in track](https://github.com/r52-ai/protostar/wiki/Lessons).
