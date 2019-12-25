You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Coin3D/Mac FAQ](Coin3D%20on%20Mac%20FAQ) → [Universal Binaries](Universal%20Binaries) → Building UBs

# How can I build the Universal Binary version of Coin?

To build the Universal Binary version of Coin (or SoQt, simage,
SmallChange) pass the --enable-universal flag to configure. This should
work both on PowerPC and Intel systems. (However, please note the issue
related to building on PPC below.)

Note that in order to be able to create Universal Binaries, all
libraries and frameworks that you link against must also be Universal.
So e.g. to be able to create a UB version of SoQt, you'll also need a UB
version of Coin and Qt.
