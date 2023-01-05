All OSes can run simple, portable executables with no changes, as required by e.g. the C specification. However, if your application creates windows or otherwise uses the platform-specific API, you may have to do some setup.

If you're using any cross-platform windowing library (e.g. SDL, SFML) or GUI system (e.g. Qt, wxWidgets), then **this will all be done for you**.

See such libraries' source code or documentation for information on what setup they do or how to override it.

* [SDL_main.h in SDL2](https://github.com/libsdl-org/SDL/blob/SDL2/include/SDL_main.h)
* [NSApplication | Apple Developer Documentation](https://developer.apple.com/documentation/appkit/nsapplication)
* [windows - WINMAIN and main() in C++ (Extended) - Stack Overflow](https://stackoverflow.com/questions/13871617/winmain-and-main-in-c-extended)