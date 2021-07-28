## Binary compatibility

Non-Mac specific code, like portable C, should run fine on newer and older versions of macOS than it was compiled on.

Mac-specifics, like the Objective-C OS APIs, are only backwards-compatible, i.e. newer binaries won't run on older OS versions. Fortunately, you can select an older "deployment target" when compiling by using an environment variable: for example, `export MACOSX_DEPLOYMENT_TARGET=10.3` to target >=10.3.

(Apple reference: [Configuring a Project for SDK-Based Development](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/cross_development/Configuring/configuring.html))

## Homebrew

[Homebrew](https://brew.sh/) is a package manager with a simple declarative build format. It's a good way of obtaining dependencies and build tools.

Pre-compiled Homebrew bottles are built without setting the deployment target, so some libraries will require modification. You can take the formula file from [homebrew-core](https://github.com/Homebrew/homebrew-core) and add `ENV['MACOSX_DEPLOYMENT_TARGET'] = '10.3'` to the top of the _install_ method. Then run `brew install --build-from-source ./my-formula.rb`.

As discussed, not every library needs this to be compatible; for example, SDL2 does, but SDL2_image doesn't, nor do any of the image codec libraries it depends on.

## Distribution

* [[Mac app bundles]]
* Homebrew formulae