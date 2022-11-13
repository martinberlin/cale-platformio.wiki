Welcome to the cale-platformio wiki!

![CalEPD logo](https://raw.githubusercontent.com/martinberlin/CalEPD/master/assets/CalEPD-logo.svg)

The aim of this repository is to make your life easier if you want to build epaper related Firmware using Platformio and our [component CalEPD](https://github.com/martinberlin/CalEPD)

### However there are still a few gotchas

Since I personally do not use VSCODE/ Platformio to build, but rather as IDE and I build in the command line with **idf.py** tools, there are a few issues to resolve when building it this way. Here my list, that is quite easy to resolve:

**ERROR 1**
.pio/libdeps/esp32dev/adafruit-gfx-library-esp-idf/glcdfont.c:9:28: error: 'font' defined but not used [-Werror=unused-const-variable=]
 static const unsigned char font[] = {
                            ^~~~
cc1: some warnings being treated as errors.
Just remove static from line 9, leaving it as: 

// Standard ASCII 5x7 font
const unsigned char font[] = {

**ERROR 2** 
Get rid of plastic logic classes since throw a bunch of errors like;
.pio/libdeps/esp32dev/calepd/models/plasticlogic011.cpp:259:6: error: no declaration matches 'void PlasticLogic011::_waitBusy(const char*)'
 void PlasticLogic011::_waitBusy(const char* message){

Maybe also get rid of accel since it's not implemented?
.pio/libdeps/esp32dev/calepd/models/plasticlogic011.cpp:349:10: error: no declaration matches 'void PlasticLogic011::accelBegin()'
     void PlasticLogic011::accelBegin() {