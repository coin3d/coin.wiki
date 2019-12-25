You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Coin3D/Mac FAQ](Coin3D%20on%20Mac%20FAQ) → [Building, Installation, Deployment](Building_%20Installation_Deployment) → Simage

# Do I have to install the simage library separately?

No. Since Coin-2.0.1, the simage library is discovered and loaded at
run-time. This means that you no longer need to install simage to be
able to use textures. Coin comes with the latest version of the simage
library as part of the Inventor.framework, which uses the Mac native
QuickTime framework for image loading.
