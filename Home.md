# Welcome to the platform_external_powertop wiki!

## Build
 * Add powertop to your Android source tree under the external directory
```
cd external
git clone https://github.com/danke-sra/platform_external_powertop.git powertop
```

 * Add dependencies into the external directory
```
git clone https://github.com/CyanogenMod/android_external_libncurses.git libncurses
git clone https://github.com/trevd/android_external_pciutils.git pciutils
```

 * Compile the android source tree as usual