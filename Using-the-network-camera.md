The network camera allow you to watch the Webcamoid video stream in your web browser, or sharing it with any device connected in your local network, for example you can share the video stream from your Android phone to your PC and viceversa, since it uses the **ONVIF Profile S protocol**, it can also be detected by camera security applications that works with this protocol, like [Zoneminder](https://zoneminder.com) and [onvif-gui](https://github.com/sr99622/libonvif).

In Windows, the network camera works also as a virtual camera.

# Creating a network camera

For creating a network camera go to the **Main menu > Video > Outputs > Add output > Add network camera**.

[![Virtual cameras panel](img/netcam/network_cameras.png)](img/netcam/network_cameras.png)

Then the network camera will be added to the outputs list, the network camera will follow the [output resolution of the canvas](Configuring-the-canvas-and-output-resolution).

[![Virtual camera added](img/netcam/netcam_added.png)](img/netcam/netcam_added.png)

You can click on the network camera to change it's properties or remove it.

[![configuring the virtual camera](img/netcam/configuring_netcam.png)](img/netcam/configuring_netcam.png)

Here you can configure things like the connection HTTP and RTSP ports, configure the stream name, set some basic user-password authentication, and copy the streaming url for opening in the webbrowser.

[![Setting the default picture](img/netcam/netcam_browser.png)](img/netcam/netcam_browser.png)

# Changing the default picture

You can set a default frame,in case that the network camera is disabled or the playback is stopped, go to the **Advenced options** to change it.

[![Setting the default picture](img/netcam/default_picture.png)](img/netcam/default_picture.png)

# Using the network camera as virtual camera in Windows.

To use the network camera as a virtual camera in Windows, click on the **Use as virtual camera** button and follow the instuctions. It works on Windows 10 and newer.

[![Setting the default picture](img/netcam/netcam_windows.png)](img/netcam/netcam_windows.png)
