Welcome to the cale-platformio wiki!

![CalEPD logo](https://raw.githubusercontent.com/martinberlin/CalEPD/master/assets/CalEPD-logo.svg)

The aim of this repository is to make your life easier if you want to build epaper related Firmware using Platformio and our [component CalEPD](https://github.com/martinberlin/CalEPD)

### cale-platformio is ready to be tested

I will leave the "few gotchas" part as historical record but with latest updates this is ready to be tested and should give no errors.
Please check [platformio.ini](https://github.com/martinberlin/cale-platformio/blob/master/platformio.ini#L28) where is using a define injected in build_flags to exclude parallel classes so you don't need to add any additional components. We strive to make this a lightweight component that just makes it's job and gets out of the way!

### However there are still a few gotchas

Since I personally do not use VSCODE/ Platformio to build, but rather as IDE and I build in the command line with **idf.py** tools, there is one minimal issue to resolve when building it this way. Here my list, that is quite easy to resolve, and you should correct in order to build this and flash it using Platformio:

**ERROR 1**

Parallel needs another component to interact with CapEPD, when you get this error:

    [.pio/build/esp32dev/lib934/calepd/models/parallel/ED060SC4.o] Error 1

Either add as an additional [component epdiy](https://github.com/vroland/epdiy) or simply delete the **/parallel** folder completely. Removing this from CMakeLists seems to have no effect at all, if it's there it will try to build it, failing since it won't find this required header file.

UPDATE: I know what to do here, will just create a define in build_flags to prevent building parallel or will just add EPDiy as a component (but that will make a bigger download)  **CALEPD_EXCLUDE_PARALLEL** will exclude this epidy depending classes from the build

SOLVED!  

If you have any idea about improving the experience of building this repository please write a detailed issue about it, or even better, a pull-request that will be reviewed by our team to give you feedback. Thanks for using our repository and enjoy building your firmware!

**ERROR 2**

If you get this warning:  error: 'portTICK_RATE_MS' was not declared in this scope then try this: 

  pio run -t menuconfig

And then navigate to Components --> FreeRTOS ---> Enable BACKWARDS_COMPATIBILITY