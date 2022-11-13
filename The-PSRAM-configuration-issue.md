Configuring external SPI RAM in ESP-IDF is a breeze since once you open menuconfig, it basically chooses most right defines for you.
But is not straight-forward when building IDF Firmware in Platformio IDE.

For that reason we loosed one hour testing configuration in order to leave a working version. We are using as a test MCU the Lolin 32 PRO that seems to have 8 MB PSRAM.

This are the build_flags that worked to enable the external RAM. As a warning, this might change once the IDF version is upgraded to 4.4 or 5 and it will need to be refactored. The best way to do it will be to check what defines use the right version in the command line and then define a new environment called IDF_VER_X which contains the right flags.

```
; platformio.ini

build_flags =
; Has your MCU PSRAM? Is External RAM used in the epaper class?
; Then this define should be set. If does not, just comment it:
; Older versions of IDF ver<=4.3
  -D BOARD_HAS_PSRAM
; Newer versions of IDF ver>=4.4
  -D CONFIG_SPIRAM
; This is what is working for current IDF version in Platformio: 4.3.1
; MUST be adjusted if you use another version
; PSRAM Config - Check ESP-IDF documentation for this parameters
; IMPORTANT: Check your ESP32 type for the right IO, just set this as per default
	-mfix-esp32-psram-cache-issue
	-D CONFIG_SPIRAM_CACHE_WORKAROUND=1
	-D CONFIG_SPIRAM_SUPPORT=1
	-D CONFIG_SPIRAM_BOOT_INIT=1
	-D CONFIG_SPIRAM_TYPE_AUTO=1
	-D CONFIG_SPIRAM_SIZE=-1
	-D CONFIG_SPIRAM_MEMTEST=1
	-D CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=32768
	-D CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL=16384
	-D CONFIG_SPIRAM_USE_MALLOC=1
	-D CONFIG_SUPPORT_STATIC_ALLOCATION=1
  -D CONFIG_D0WD_PSRAM_CLK_IO=17
  -D CONFIG_D0WD_PSRAM_CS_IO=16
  -D CONFIG_D2WD_PSRAM_CLK_IO=9
  -D CONFIG_D2WD_PSRAM_CS_IO=10
  -D CONFIG_PICO_PSRAM_CS_IO=10
; PSRAM SPEED:
  -D CONFIG_SPIRAM_SPEED_40M
```