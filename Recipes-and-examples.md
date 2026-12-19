Choose an **example** to inspect a finished idea, a **lesson** to practise a task, or a **recipe** to adapt a reusable setup to your own media.

## Three examples

The development build includes three compositions made from generated images. **File → Open an example** gives you a graph you can change. Compare viewer slots 1 and 2 to isolate what the example adds.

| Example | What to inspect | A useful experiment |
| --- | --- | --- |
| A title over a plate | A title against a sunset | Move it over the brightest part of the sky. Can you still read it? |
| Sitting in the light | A subject and its lighting | Compare the subject with the direction and colour of the surrounding light |
| A screen replacement | Artwork placed inside a screen | Move one corner and watch which edges stop lining up |

## Three recipes

A recipe brings a graph, media inputs, exposed controls, a guide and checks together. A first pass provides a starting point. Review the result on more than one frame before rendering the shot.

### Green or blue screen key

Start with the foreground plate and a replacement background. Inspect the matte, remove screen spill and integrate the edges. Pay close attention to hair and fine gaps. Compare the composite against light and dark backgrounds before matching grain.

**Useful nodes** include Keyer, Despill, MatteOp, Erode, EdgeBlur, CopyMatte, LightWrap, Merge and Grain.

### CG over a plate

Start with a rendered element and a plate. Check timing and lighting passes before grading. Isolate a named object where the render contains Cryptomatte data. Match focus, black levels and the contact shadow before adding grain.

**Useful nodes** include Shuffle, Cryptomatte, Defocus, Grade, Merge and Grain.

### Finishing look

Start with a completed composite. Balance the image, adjust the grade, then evaluate the glow at three scales. Compare the four supplied looks against the same source frame. Protect details in bright areas as you change the look.

**Useful nodes** include ColourSpace, Grade, Saturation and Glow.

## A sensible order for troubleshooting

Check the incoming media and frame first. Then check colour interpretation, placement, edges and the final look. A colour correction can hide an input mistake on one frame and make it obvious on the next.

Continue to the [node catalogue](https://github.com/r52-ai/protostar/wiki/Node-catalogue) or explore [how recipes are designed](https://github.com/r52-ai/protostar/wiki/Design-specifications).
