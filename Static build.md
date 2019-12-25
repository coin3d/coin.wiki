You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Coin3D/Mac FAQ](Coin3D%20on%20Mac%20FAQ) → [Building, Installation, Deployment](Building_%20Installation_Deployment) → Static build

# How can I build Coin as a static library?

The default way of using Coin on Mac OS X is the framework installation.
However, it is perfectly possible to do "Unix-style" static linking. To
do this, you have to disable framework builds, enable static linking,
and turn off runtime lookup of simage. For convenience, here are the
options you need to build static versions of simage, Coin, and SoQt:

    simage/configure --enable-static --disable-shared

    Coin/configure --enable-static --disable-shared --without-framework --disable-dl-simage

    SoQt/configure --enable-static --disable-shared --without-framework
