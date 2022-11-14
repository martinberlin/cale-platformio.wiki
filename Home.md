Welcome to the cale-platformio wiki!

![CalEPD logo](https://raw.githubusercontent.com/martinberlin/CalEPD/master/assets/CalEPD-logo.svg)

The aim of this repository is to make your life easier if you want to build epaper related Firmware using Platformio and our [component CalEPD](https://github.com/martinberlin/CalEPD)

### However there are still a few gotchas

Since I personally do not use VSCODE/ Platformio to build, but rather as IDE and I build in the command line with **idf.py** tools, there are a few issues to resolve when building it this way. Here my list, that is quite easy to resolve, and you should correct in order to build this and flash it using Platformio:

**ERROR 1**

    .pio/libdeps/esp32dev/adafruit-gfx-library-esp-idf/glcdfont.c:9:28: error: 'font' defined but not used [-Werror=unused-const-variable=]
     static const unsigned char font[] = {
                               ^~~~


Just remove static from line 9, leaving it as: 

```C
// Standard ASCII 5x7 font
const unsigned char font[] = {
```

However since font is only used internally it should be static. I don't really get why building it with Platformio returns this as an error that stops all the build. It should be simply a warning in my humble opinion. UPDATE: Know what and it will be solved soon!

**ERROR 2**

Parallel needs another component to interact with CapEPD, when you get this error:

    [.pio/build/esp32dev/lib934/calepd/models/parallel/ED060SC4.o] Error 1

Either add as an additional [component epdiy](https://github.com/vroland/epdiy) or simply delete the parallel folder completely. Removing this from CMakeLists seems to have no effect at all, if it's there it will try to build it, failing since it won't find this required header file.
UPDATE: I know what to do here, will just create a define in build_flags to prevent building parallel or will just add EPDiy as a component (but that will make a bigger download)

If you have any idea about improving the experience of building this repository please write a detailed issue about it, or even better, a pull-request that will be reviewed by our team to give you feedback. Thanks for using our repository and enjoy building your firmware!
