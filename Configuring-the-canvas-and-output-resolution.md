The canvas is where all video sources are painted, and defines the rendering resolution for for the video composition, the higher the resolution, the higher the rendering quality, but a higher resolution implies that you need a powerful GPU, and the frame rate my drop drastically with a not capable GPU. This is the resolution used for taking photos. You can access this options from **Main menu > Preferences > Composition**.

You can configure the orientation of the canvas, either in **Landscape** (horizontal) or **Portrait** (vertical) orientation, in **PC** the canvas is always configured in **Landscape** orientation by default, in **Android** its configured in **Portrait** orientation by default.

You can also define the output resolution, which is usually the same or lower than the canvas resolution, this resolution is used when recording videos, streaming, and in the network and virtual camera, when doing any of these tasks, frame rate may drop in a significant way if your GPU is not powerful enough, so you perceive a frame rate drop when recording, try with a lower output resolution.  

The canvas color is also configurable, but is set as transparent by default.

![Canvas configs](img/canvas_config/canvas_configs.png)

The advanced options let you define the canvas resolution and expected frame rate (it may be lower in practical depending on your GPU), and the output buffers.  

Using or increasing the output buffers, may increase the rendering frame rate but may decrease the output frame rate, so use this option carefully.

![Advanced options](img/canvas_config/advanced_options.png)