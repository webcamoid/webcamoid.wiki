For installing Webcamoid in MacOs, open terminal and change to the Downloads directory where you have the Webcamoid installer pkg, with:

```cd ~/Downloads```

Then install the XCode command lines tools.

```xcode-select --install```

Remove the quarantine attribute of the pkg

```xattr -d com.apple.quarantine webcamoid-installer-mac-*.pkg```

then install Webcamoid with

```sudo installer -pkg webcamoid-installer-mac-*.pkg -target /```

Webcamoid is installed in your /Applications folder. You can then run Webcamoid as:

```/Applications/Webcamoid/Webcamoid.app/Contents/MacOS/Webcamoid```
