# Install guide

1. Download the latest releases jar or build it (build guide below)
2. Also download [Mod Menu](https://modrinth.com/mod/modmenu/versions?c=release&l=fabric) and [Cloth Config](https://modrinth.com/mod/cloth-config/versions?l=fabric)
3. Put all 3 jars in `%APPDATA%/.minecraft/mods` on windows, or `~/.minecraft/mods` on linux/mac

If you use a different launcher (e.g. multimc), install all 3 mods the way you normally do.

# Build Guide

## Linux/Mac
```sh
git clone https://github.com/sfs1/2b2tadblock.git
cd 2b2tadblock
./gradlew build
cp build/libs/2b2t-adblock-(version).jar ~/.minecraft/mods
```
Replace (version) with the version of the mod, if you dont know it, it is in gradle.properties. Look for `mod_version=`

## Windows
1. Download the source zip, and unzip it
2. Open the extracted source in file explorer and copy the path (keep it open for later)
3. Open cmd, type `cd (CTRL+V)` 
4. Type `gradlew.bat build`
5. Output jar will be in build/libs/2b2t-adblock-(version).jar

Replace (version) with the version of the mod, if you dont know it, it is in gradle.properties. Look for `mod_version=`