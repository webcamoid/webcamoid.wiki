A virtual webcam is a program that create some interfaces that other programs can detect and interact as it were a real webcam hardware, creating fake devices nodes. Creating a virtual webcam may involve in most cases very low level system access, and that depends on how much the operating system allow software developers to have access to the lower level.  

## GNU/Linux ##

Webcamoid gives to option to use either [akvcam](https://github.com/webcamoid/akvcam) or [v4l2loopback](https://github.com/umlaeute/v4l2loopback) as the virtual camera driver, akvcam is the preferred driver which offers more options and compatibility and v4l2loopback is the driver most commonly available in most distros and works as a pass-through device.  

If webcam programs list the webcams from _/dev/video*_ and they are are not very picky about resolutions or formats, it will work well. If the programs detects the webcams by listing USB devices, the programs will be not able to detect the webcam, but it will be possible in a future.  

For akvcam you can check the compatibility table [here](https://github.com/webcamoid/akvcam/wiki/Support-status), for v4l2loopback you can check the compatibility table bellow:  

### v4l2loopback

:green_heart: Works  
:heart: Does not works

<table>
    <thead>
        <tr><th>Program</th><th>Works?</th><th>Notes</th></tr>
    </thead>
    <tbody>
        <tr><td>Camorama</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Cheese</td><td>:heart:</td><td></td></tr>
        <tr><td>ffmpeg</td><td>:green_heart:</td><td></td></tr>
        <tr><td>ffplay</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Firefox Adobe Flash Player</td><td>:heart:</td><td></td></tr>
        <tr><td>Firefox HTML5</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Google Chrome Adobe Flash Player</td><td>:heart:</td><td></td></tr>
        <tr><td>Google Chrome HTML5</td><td>:heart:</td><td></td></tr>
        <tr><td>GStreamer</td><td>:green_heart:</td><td></td></tr>
        <tr><td>guvcview</td><td>:green_heart:</td><td></td></tr>
        <tr><td>HasciiCam</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Kamerka</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Kamoso</td><td>:heart:</td><td></td></tr>
        <tr><td>mplayer</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Open Broadcaster Software (OBS)</td><td>:green_heart:</td><td></td></tr>
        <tr><td>OpenCV</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Opera Adobe Flash Player</td><td>:heart:</td><td></td></tr>
        <tr><td>Opera HTML5</td><td>:heart:</td><td></td></tr>
        <tr><td>QtCAM</td><td>:green_heart:</td><td></td></tr>
        <tr><td>qv4l2</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Skype</td><td>:green_heart:</td><td></td></tr>
        <tr><td>VirtualBox</td><td>:green_heart:</td><td></td></tr>
        <tr><td>VLC</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Wine native</td><td>:green_heart:</td><td></td></tr>
        <tr><td>Wine DirectShow</td><td>:green_heart:</td><td>Virtual camera for Windows works for other Windows apps in Wine, based on <b>Webcamoid 8.5.0</b> tests</td></tr>
        <tr><td>Zart</td><td>:green_heart:</td><td></td></tr>
    </tbody>
    <tfoot>
        <tr><th>Program</th><th>Works?</th><th>Notes</th></tr>
    </tfoot>
</table>  

## Mac ##

You can check the virtual camera compatibility table [here](https://github.com/webcamoid/akvirtualcamera/wiki/Support-status#mac).

## Windows ##

You can check the virtual camera compatibility table [here](https://github.com/webcamoid/akvirtualcamera/wiki/Support-status#windows).

## Other operating systems ##

Other operating system (like Android and FreeBSD) are not supported yet.
