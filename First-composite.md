A composite combines several images into one. Here the **plate** is a sunset and the **foreground** is a red balloon. The pictures below are the actual teaching frames from *What compositing is*.

| Background plate | Foreground element | Composite |
| --- | --- | --- |
| ![Sunset over distant hills](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/plate.jpg) | ![Balloon and basket shown against black](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/element.jpg) | ![Balloon over the sunset](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/together.jpg) |

The black around the isolated balloon is how the transparent region appears here. The image's **alpha channel** describes which parts cover the plate. A value of zero reveals the plate. A value of one covers it. Intermediate values make a soft edge.

## Trace the image

1. The plate feeds **B** on a Merge node called **Comp**.
2. The **Balloon** node produces a foreground with its own alpha. At the start its output is disconnected, so you only see the plate.
3. Connect **Balloon** to **A** on **Comp**. With the Merge operation set to **Over**, the balloon appears in front of the hills.
4. View **Comp**. Viewing **Balloon** alone still shows just the element. The original images are unchanged.

**Predict first.** What happens if the opaque plate goes into A instead? It covers the balloon. When an element disappears, check the two input roles before changing colour or opacity.

## In the development build

Choose **Learn → What compositing is**. Follow **Try it**, make the connection and choose **Check it**. If the check fails, select the named nodes and inspect which input each wire reaches. Use **Hint** for a smaller clue or **Show me** to compare the worked change before applying it.

Save your work before opening another exercise. Each lesson opens its own starting comp.

## What changes when the foreground is light?

| Max | Plus |
| --- | --- |
| ![Two lights with an abrupt transition at the overlap](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/max.jpg) | ![The same lamps with their light added in the overlap](https://raw.githubusercontent.com/wiki/r52-ai/protostar/images/plus.jpg) |

**Max** keeps the larger value in each channel. **Plus** adds both lights. Look at the overlap first. The change in the centre tells you more about the operation than the unchanged outer edges.

Continue with **Pixels are light** in the [lesson track](https://github.com/r52-ai/protostar/wiki/Lessons), or find **Merge** in the [node catalogue](https://github.com/r52-ai/protostar/wiki/Node-catalogue).
