For installing Webcamoid in MacOs, open terminal and change to the Downloads directory where you have downloaded the [Webcamoid makeself installer](https://github.com/webcamoid/WebcamoidPrivate/releases/download/daily-build/webcamoid-installer-mac-daily-master.run), with:

```cd ~/Downloads```

Remove the quarantine attribute of the pkg

```xattr -d com.apple.quarantine webcamoid-installer-mac-*.run```

Give execution permissions with

```chmod +x ./webcamoid-installer-mac-*.run```

Now install [Homebrew](https://brew.sh), and then install Webcamoid with

```./webcamoid-installer-mac-*.run```

Webcamoid is installed in your /Applications folder, it may take some minutes until Webcamoid compiles. You can then run Webcamoid as:

```/Applications/Webcamoid/Webcamoid.app/Contents/MacOS/Webcamoid```
