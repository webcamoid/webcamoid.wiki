This is a list of what is considered more or less high priority in the project, and things that are in progress right now. The numbers of features in each release are intended to comply with short (or shortest as possible) development cycles.

## Webcamoid 9.1.0

- Upgrade to Qt6 ([issue #470](https://github.com/webcamoid/webcamoid/issues/470))
- Make Webcamoid work in Android. Android port was not released with 9.0.0 because it was still buggy. ([issue #169](https://github.com/webcamoid/webcamoid/issues/169)) :heavy_check_mark: 
- Upload Webcamoid to F-Droid.
- Stop the effect when it's too slow ([issue #488](https://github.com/webcamoid/webcamoid/issues/488))
- Still image as an input ([issue #438](https://github.com/webcamoid/webcamoid/issues/438)) :heavy_check_mark: 
- Stream only a Window, or special region from the screen. ([issue #381](https://github.com/webcamoid/webcamoid/issues/381))
- Virtual backgrounds ([issue #470](https://github.com/webcamoid/webcamoid/issues/250))
- Make UI accessible to screen readers ([issue #211](https://github.com/webcamoid/webcamoid/issues/211)) :heavy_check_mark: 
- Add Flatpak support ([issue #204](https://github.com/webcamoid/webcamoid/issues/204)) :heavy_check_mark: 
- Make Webcamoid work in single instance mode only. :heavy_check_mark: 

## Webcamoid 10.0.0

### WebApp UI

I don't promise anything, I'm just putting this option on the board. Thoughts?

### Add a new control area on top of frame

Allow plugins to put user controls (buttons, sliders, comboboxes, etc.) on top of the frame. This can be used to create draw plugins and plugins depending on visual cues relative to the frame.

### Scripted plugins (aka Add-ons)

Current plugin model is ok for high performance frame process and low level system access in case you want to add support for some hardware device, but is a pain in the ass if you want to distribute your own plugins outside Webcamoid's tree, and target multiple platforms. So, the best way to solve this issue is to allow developers to create platform independent plugins using an scripting language, in this case using Qml and JavaScript duo. It could be modeled after [WebExtensions](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) (but without the web, obviously).

### Plugin repository support

Once the developer has completed writing the their Add-ons, the next step is distributing it. One way will be distributing it through compressed packages, and it's ok and will be possible to do so, but this leads to a big problem: upstream syncing and security updates, that's why a plugin repository is needed. 
The repository will be designed to be decentralized, including repositories index, and using a VCS infrastructure, so developers will be able to create and distribute their Add-ons, create repositories and repositories index, through their Github, Gitlab, Bitbucket, other VCS instance, or their own VCS instance. The VCS infrastructure will be implemented in git first, other VCS systems could be added later. You have a good example of this design [here](https://github.com/Homebrew).
