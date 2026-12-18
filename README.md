<p align="center">
<img src="https://github.com/AospExtended/manifest/raw/7.1.1/aex_logo.png" width="320px" height="320px" > 
</p>

<h1>WIP</h1>

AospExtended Nougat
===========
AospExtended is just an extension to AOSP, through which we 
are trying to provide a stock AOSP experience along with some important 
customization features. We have cherry-picked the features from many 
other projects and hence we are very thankful to them.

Why Goulsan's manifest fork?
=============
MEDIATEK ONLY!!!
Some remotes are not working anymore. They are fixed here so you don't need to edit manifest manually.

Credits
-------
* [**JDCTeam (Base)**](https://github.com/AOSP-JF-MM)
* [**DirtyUnicorns**](https://github.com/DirtyUnicorns)
* [**AOSiP**](https://github.com/AOSIP)
* [**ZephyrOS**](https://github.com/Zephyr-OS)
* [**TurboROM**](https://github.com/TurboROM)
* [**TeamSubstratum (Theme Engine)**](https://github.com/Substratum)
* [**SlimRoms**](https://github.com/SlimRoms)
* [**BlissRoms**](https://github.com/BlissRoms)
* [**LineageOS/Cyanogenmod**](https://github.com/LineageOS)
* [**Nitrogen Project**](https://github.com/nitrogen-project)
* [**Pure Nexus**](https://github.com/PureNexusProject)
* [**GZR Community**](https://plus.google.com/communities/109330559573276360638)
* [**AOSiP**](https://github.com/AOSiP)
* [**OmniROM**](https://github.com/omnirom/)

How to Build?
-------------
To initialize your local repository using the AospExtended trees, use a 
command like this:
```bash
repo init -u https://github.com/Goulsan/manifest-aex-7.1.1 --depth=1
```
Then to sync up:
```bash
repo sync -c -j$(nproc) --no-tags --no-clone-bundle
```
Finally to build:
```bash
. build/envsetup.sh
lunch aosp_device_codename
mka bacon
```
