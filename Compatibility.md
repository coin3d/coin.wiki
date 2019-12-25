You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Coin3D/Mac FAQ](Coin3D%20on%20Mac%20FAQ) → [General questions](General%20questions) → Compatibility

# What versions of Coin are compatible? Which one shall I use to build my application?

You can run an application linked against Coin-2.0.x with any Coin-2.x
installation, but you can not run an application linked against
Coin-2.1.x (or a later version) with Coin-2.0.x. If you link against
e.g. Coin-2.1.x and the user of your application has only Coin-2.0.x
installed, your application will not launch.

Unless you need features introduced in a higher minor version, you
should link your application against Coin-2.0.x (not Coin-2.1.x or
higher). If your application requires features that are not present in
Coin-2.0.x, you should ship Coin-2.1.x as application-specific framework
as part of your application bundle.
