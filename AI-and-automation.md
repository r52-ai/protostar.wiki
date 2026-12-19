You can learn and composite entirely by hand. When you want help, ProtoStar separates three experiences.

| Experience | What it does | What you decide |
| --- | --- | --- |
| **Show me** in a lesson | Stages the exercise's worked answer | Compare it with your attempt, then apply or discard |
| **Teach me** in Properties | Tries a change to the selected control locally | Judge the effect on the same frame. This local comparison needs no model key |
| **Assistant** | Uses a hosted model to reason about the graph and suggest work | Review the request, cost and proposed edits |

## Ask for an outcome you can check

In *Working with an agent*, a title nearly disappears against a pale sky. A useful request gives the assistant both a goal and a constraint.

> Make the title easier to read. Keep the rest of the sky bright. Explain which node you would change and show me the difference.

| Starting title | With a local shade |
| --- | --- |
| ![The words The Long Tide nearly disappear in the bright sky](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/title-before.jpg) | ![The title becomes readable while the rest of the sky stays bright](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/title-after.jpg) |

The supplied graph already contains a soft shape behind the words. Changing its alpha darkens the area immediately around the title. Compare the letters, then compare a patch of sky away from them. Did the proposed change satisfy both parts of the request?

These are teaching frames from the built-in exercise. You can produce this result yourself without contacting a model.

## What leaves the computer

The integrated assistant in the development build uses **Claude through Anthropic**. A paid request can include your message, the graph and frames the assistant inspects. Review what may be sent and the cost prompt before allowing a call. Approval can cover a bounded sequence of follow-up calls for one message. Applying an edit is a separate decision.

If your project or client restricts sharing, use the offline lessons and local comparisons. A third-party tool connected to ProtoStar may have its own data handling and billing policies.

**OpenAI** is a possible additional provider. The project has no announced native OpenAI integration or delivery date. An external agent speaking MCP and a built-in provider are separate integrations.

## For people automating a shot

The desktop app, command-line interface, Python client and Model Context Protocol (MCP) server use the same command model. An agent can inspect node types, read a guide, build a graph and examine a rendered result. The artist can open that graph and continue editing.

- **Attached to the desktop**, an agent can propose changes for review. A proposal can become a single undo step.
- **Headless**, the session runs without a desktop window. The caller must choose the permissions appropriate to the job. Editing, writing files and managing the lesson library have separate controls.
- **In a lesson**, the image check evaluates the result. A model's confidence is never a passing grade.

See [the command and rendering architecture](https://github.com/r52-ai/protostar/wiki/Architecture) and [planned evaluation work](https://github.com/r52-ai/protostar/wiki/Roadmap).
