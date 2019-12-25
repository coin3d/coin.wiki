You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Coin3D/Mac FAQ](Coin3D/Mac%20FAQ) → [Building, Installation, Deployment](Building,%20Installation,%20Deployment) → X11

# Is it possible to get Coin to use X11 instead of Quartz?

Yes. Just use the configure option --enable-darwin-x11. Note that you
will need to build all packages (Coin and SoQt/SoXt) using this flag -
using SoXt with the "standard" Coin won't work.

You might also want to disable frameworks and do a UNIX-style .dylib
install instead: --without-framework.

So e.g. if you want to build both Coin and SoXt, you would configure
them as

    Coin/configure --enable-darwin-x11 --without-framework
    SoXt/configure --enable-darwin-x11
