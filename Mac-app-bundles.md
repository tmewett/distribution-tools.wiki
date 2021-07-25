A "bundle" is Apple's system of packaging applications. To users, bundles look like single files, but they are actually collections of all the program code and resources the app needs to run. Often, Mac developers use Xcode, Apple's own IDE, which handles bundles itself.

(Apple reference: https://developer.apple.com/library/archive/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html)

Fortunately for us, an app bundle is basically just a directory ending in _.app_ with some special contents. It has this basic structure:

    MyApp.app/
        Contents/
            MacOS/
                MyApp
            Resources/
                MyApp.icns
            Info.plist

Your app's executable goes in _Contents/MacOS_, an Apple "iconset" (see below) goes in _Contents/Resources_, and the metadata file _Info.plist_ goes in _Contents_.

### Info.plist

(Apple reference: https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Introduction/Introduction.html)

The bundle metadata is stored in _Contents/Info.plist_. Here's a example file containing all required and recommended keys, to be filled in:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleInfoDictionaryVersion</key>
    <string>6.0</string>
    <key>CFBundlePackageType</key>
    <string>APPL</string>
    <key>CFBundleSignature</key>
    <string>????</string>

    <key>CFBundleDevelopmentRegion</key>
    <string>en</string>
    <key>CFBundleIdentifier</key>
    <string></string>
    <key>CFBundleExecutable</key>
    <string></string>
    <key>CFBundleIconFile</key>
    <string></string>
    <key>CFBundleDisplayName</key>
    <string></string>
    <key>CFBundleName</key>
    <string></string>
    <key>CFBundleVersion</key>
    <string></string>
    <key>CFBundleShortVersionString</key>
    <string></string>
    <key>NSHumanReadableCopyright</key>
    <string></string>
</dict>
</plist>
```

*   **CFBundleDevelopmentRegion** should be a language ID, e.g. _en_, _en-GB_, _fr-FR_, etc.
*   **CFBundleIdentifier** is an ID containing only alphanumeric (A-Z,a-z,0-9), hyphen (-), and period (.) characters. Ideally it should be "reverse DNS" style, so if your domain is example.com and your app is called MyApp, you could use _com.example.MyApp_.
*   **CFBundleExecutable** is the name of the executable file placed in _Contents/MacOS_ which is run when the user runs the app.
*   **CFBundleIconFile** is the name of an _.icns_ iconset file in _Contents/Resources_. See below for more info on how to make an iconset.
*   **CFBundleDisplayName** is your app's human-readable name. It is worth noting that, if this string is different to the name of the _.app_ bundle directory, the directory name will be shown instead. This may make this key seem useless, but if you provide localised versions of the display name (see Apple docs), they will be used as appropriate instead of this key.
*   **CFBundleName** is also a name, but apparently "should be less than 16 characters long." I don't know what it does exactly, but best to be the same as the display name if possible. (Possibly not required?)
*   **CFBundleVersion** is a version number, with quite a lot of constraints:

    > It should be a string comprised of three non-negative, period-separated
    > integers with the first integer being greater than zero—for example, 3.1.2.
    > The string should only contain numeric (0-9) and period (.) characters.
    > Leading zeros are truncated from each integer and will be ignored (that is,
    > 1.02.3 is equivalent to 1.2.3). The meaning of each element is as follows:
    >
    > *   The first number represents the most recent major release and is limited to
    >     a maximum length of four digits.
    > *   The second number represents the most recent significant revision and is
    >     limited to a maximum length of two digits.
    > *   The third number represents the most recent minor bug fix and is limited to
    >     a maximum length of two digits.
    >
    > If the value of the third number is 0, you can omit it and the second period.
    >
    > While developing a new version of your app, you can include a suffix after the
    > number that is being updated; for example 3.1.3a1. The character in the suffix
    > represents the stage of development for the new version. For example, you can
    > represent development, alpha, beta, and final candidate, by d, a, b, and fc. The
    > final number in the suffix is the build version, which cannot be 0 and cannot
    > exceed 255. When you release the new version of your app, remove the suffix.

*   **CFBundleShortVersionString** is a release version number, which must be "a string composed of three period-separated integers. The first integer represents major revision to the app, such as a revision that implements new features or major changes. The second integer denotes a revision that implements less prominent features. The third integer represents a maintenance release revision." In other words, it's just like **CFBundleVersion**, except without the suffix and has to have all three numbers.
*   **NSHumanReadableCopyright** is a string with the copyright notice for the bundle; for example, _© 2020, My Company_.
*   **CFBundleSignature** is apparently a legacy key, but is initialised to ???? in Xcode by default, so I've included it just to be safe.

There are a few other keys which may be useful:

```xml
    <key>LSApplicationCategoryType</key>
    <string></string>
```

The category for your app; see the [LSApplicationCategoryType reference][categories] for possible values.

```xml
    <key>NSHighResolutionCapable</key>
    <true/>
```

For when you need to create DPI-aware windows, e.g. with SDL_WINDOW_ALLOW_HIGHDPI in SDL2.

### Creating an iconset (.icns)

Fortunately it's very easy to convert to Apple's icon file format with portable tools. If you install [libicns], you get a program called _png2icns_ which converts a series of PNGs into an iconset. Here's [a short guide by Jens Reimann](https://dentrassi.de/2014/02/25/creating-mac-os-x-icons-icns-on-linux/).

### Accessing the Resources directory

As well as the iconset, _Contents/Resources_ is intended to hold resources and data files for your application. But how do you get its path?

In my searching I couldn't find a macOS C API for this; you have to use their Objective-C API, something I didn't want to attempt without a Mac to hand. However, it is possible to write a small wrapper which can be called from C. In fact, SDL2 has a function [SDL_GetBasePath] which on macOS returns a path to the Resources directory.

### Bundling libraries

The macOS linker doesn't support dynamically changing the search path. However, you can change the link path of individual executables and libraries after compilation, so they can be loaded from within the bundle. See <https://github.com/auriamg/macdylibbundler>.


[categories]: https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/TP40009250-SW8
[libicns]: https://icns.sourceforge.io/
[SDL_GetBasePath]: https://wiki.libsdl.org/SDL_GetBasePath
