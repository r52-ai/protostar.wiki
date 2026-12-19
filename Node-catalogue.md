The pre-beta implementation has **32 compositing nodes** with individual teaching guides, plus **four graph utilities**. Each entry below suggests a first experiment. The smaller set allowed in shared lesson files is listed in [the lesson format guide](https://github.com/r52-ai/protostar/wiki/Creating-and-sharing-lessons).

## Read, generate and deliver

| Node | What it does | Try this first |
| --- | --- | --- |
| **Read** | Loads an image, sequence or supported movie | Check the detected input colour space before grading |
| **Write** | Renders the connected image to disk | Render one test frame and inspect the result |
| **Constant** | Fills the frame with a colour | Put black and then white behind a cutout to reveal edge problems |
| **Ramp** | Generates a linear or radial gradient | Build a sky from two colours |
| **Noise** | Generates a procedural texture | Change Size to distinguish fine detail from broad variation |
| **Shape** | Draws a rectangle or ellipse | Soften the edge to make a pool of light |
| **Text** | Creates lettering with alpha | Merge the title over a plate and check readability |

## Composite, extract and route channels

| Node | What it does | Try this first |
| --- | --- | --- |
| **Merge** | Combines images using a selected operation | Use Over for an opaque subject and Plus for light |
| **LightWrap** | Brings background light onto foreground edges | Raise Amount slightly and watch the silhouette |
| **Shuffle** | Moves channels or layers into other channels | Isolate a lighting pass from a layered EXR |
| **CopyMatte** | Copies a matte into alpha with optional premultiplication | Inspect alpha before judging the cutout |
| **Premult** | Multiplies or divides colour by alpha | Compare a semi-transparent edge before and after |
| **Cryptomatte** | Selects named objects from a compatible render | Pick one object and inspect its matte |

## Colour and levels

| Node | What it does | Try this first |
| --- | --- | --- |
| **ColourSpace** | Converts between colour spaces through OpenColorIO | Check the source and destination on a known plate |
| **Grade** | Adjusts levels and colour balance | Match the darkest useful area before adjusting highlights |
| **Multiply** | Performs a simple numerical operation on a layer | Double linear RGB to raise exposure by one stop |
| **Saturation** | Adjusts colour intensity | Reduce saturation to inspect the brightness match |
| **Despill** | Reduces unwanted screen colour on a subject | Inspect hair and reflective edges |

## Mattes and keys

| Node | What it does | Try this first |
| --- | --- | --- |
| **Keyer** | Extracts a matte from a green or blue screen | Inspect the foreground core and fine edges separately |
| **Roto** | Draws and animates matte shapes | Isolate a small region and check another frame |
| **MatteOp** | Combines or inverts mattes | Subtract an unwanted region |
| **Erode** | Moves a matte boundary | A small positive size shrinks a bright fringe |
| **EdgeBlur** | Softens the edge of a matte | Compare fine detail with the unsoftened edge |

## Filter and integrate

| Node | What it does | Try this first |
| --- | --- | --- |
| **Blur** | Averages neighbouring pixels | Match a cutout's sharpness to the background |
| **Defocus** | Simulates out-of-focus highlights | Compare a small bright point with Blur |
| **Glow** | Spreads light from bright areas | Set Threshold, then adjust Size and Gain |
| **Grain** | Adds fine texture that varies over time | Compare foreground and background at full resolution |

## Position, scale and time

| Node | What it does | Try this first |
| --- | --- | --- |
| **Transform** | Translates, rotates, scales and skews an image | Set the pivot before rotating |
| **Reformat** | Changes the frame dimensions | Check a square graphic inside a widescreen frame |
| **CornerPin** | Maps the four image corners to a quadrilateral | Fit artwork to a photographed screen |
| **TimeOffset** | Shifts the source in time | Line up the start of an effect with an action |
| **FrameHold** | Holds a chosen source frame | Freeze a clean plate and scrub the timeline |

## Graph utilities

**Group** collects a subgraph. **Input** and **Output** define its boundary ports. **Dot** passes an image through unchanged so wires can turn or branch. These four are registered as structural tools separately from the 32 node guides.

**Next** · [See how nodes combine into shots](https://github.com/r52-ai/protostar/wiki/Recipes-and-examples) · [See proposed node additions](https://github.com/r52-ai/protostar/wiki/Roadmap)
