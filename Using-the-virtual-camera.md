The virtual feature allow you to create a fake device that other programs can detect it as a camera, so for example any video effect applied to the camera, screen, or video from Webcamoid, can be seen in those other programs.

The virtual camera feature may not be available in all operating systems, and may not work with all programs. For example, **this feature is not available in Android and MacOs due to the operating system restrictions**, in Windows the virtual camera was reeplaced by the [network camera](Using-the-network-camera#using-the-network-camera-as-virtual-camera-in-windows) which gives the same feature but much better.

Webcamoid 10.0.0 and higher requires [akvcam 2.0.0](https://github.com/webcamoid/akvcam) or [v4l2loopback](https://github.com/v4l2loopback/v4l2loopback) for this feature to work.

# Creating a virtual camera

For creating a virtual camera go to the **Main menu > Video > Outputs > Add output > Add virtual camera**.

[![Virtual cameras panel](img/vcam/virtual_cameras.png)](img/vcam/virtual_cameras.png)

Now you can set the virtual camera name and the format, the virtual camera will follow the [output resolution of the canvas](Configuring-the-canvas-and-output-resolution).

[![Adding a virtual camera](img/vcam/adding_vcam.png)](img/vcam/adding_vcam.png)

Then the virtual camera will be added to the outputs list.

[![Virtual camera added](img/vcam/vcam_added.png)](img/vcam/vcam_added.png)

You can click on the virtual camera to change it's properties or remove it.

[![configuring the virtual camera](img/vcam/configuring_vcam.png)](img/vcam/configuring_vcam.png)

# Changing the default picture

You can set a default frame,in case that the virtual camera is disabled or the playback is stopped, press the **Set output picture** option to change it, only the BMP format is supported.

In GNU/Linux, this feature is supported with akvcam driver only, **v4l2loopbasck does not support this feature**.

[![Setting the default picture](img/vcam/default_picture.png)](img/vcam/default_picture.png)

# About the akvcam virtual camera

Different to **v4l2loopback**, **akvcam** is configured to work with [dynamic formats](https://github.com/webcamoid/akvcam/wiki/Configure-the-cameras#dynamic-formats), [elastic devices](https://github.com/webcamoid/akvcam/wiki/Configure-the-cameras#elastic-devices), and [direct mode](https://github.com/webcamoid/akvcam/wiki/Configure-the-cameras#enabling-direct-mode-pass-through) that means Webcamoid will create one output device, and will create the capture devices on fly when running, when a client application start capturing from a capture device, it will create a new one for another application to use it and so on, when an application stop using the device, it will be removed, also it allow to send the frames in any format without creating a new device. Direct mode, don't add any sort of frame processing in the middle, the video frames are send straight to the client applications.

**akvcam** is configured this way to push the video frames as fast as possible with minimum latency.
