You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Coin3D/Mac FAQ](Coin3D%20on%20Mac%20FAQ) → [Potential Errors and Warnings](Potential%20Errors%20and%20Warnings) → MACOSX\_DEPLOYMENT\_TARGET warning

# I get a strange warning about MACOSX\_DEPLOYMENT\_TARGET - what's wrong?

*Relevant for Mac OS 10.2 users only.*

You might get the following warning when building your application:

    ld: warning dynamic shared library:
    /System/Library/Frameworks/AGL.framework/AGL not made a weak library
    in output with MACOSX_DEPLOYMENT_TARGET environment variable set to:
    10.1

This has nothing to do with Coin, it's an issue with the Mac OS X
"December 2002" developer tools. The warning is totally harmless. You
can ignore it, or you can set the environment variable
MACOSX\_DEPLOYMENT\_TARGET="10.2". (FYI, it essentially has to do with
how missing symbols at startup are handled. Please read the
relevant[TechNote](http://developer.apple.com/library/mac/#technotes/tn2064/_index.html)
if you are interested in background information.)
