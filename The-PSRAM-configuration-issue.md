Configuring external SPI RAM in ESP-IDF is a breeze since once you open menuconfig, it basically chooses most right defines for you.
And the same can be done in Platformio but inside a terminal window. Please note that PSRAM is only used in some classes like the big 12.48" or 7 color displays that have a buffer that is big enough to leave you very little DRAM available.
Then you will simply see the error **dram section does not fit** and you won't be able to compile. That's why in those cases is essential to place this big buffer in the external RAM. 

## How to know if the class uses PSRAM

Simply open the class header, and scroll down to the private section, as an example below in **color/gdey073d46.h**:

```C
    uint8_t* _buffer = (uint8_t*)heap_caps_malloc(GDEY073D46_BUFFER_SIZE, MALLOC_CAP_SPIRAM);
```

If the buffer is instantiated using MALLOC_CAP_SPIRAM then this will be placed directly in the SPIRAM. Just update it if you don't use PSRAM to this:

```C
    uint8_t _buffer[GDEY073D46_BUFFER_SIZE];
```

## Using menuconfig in Platformio

You don't need to specify PSRAM flags manually in the ini file. Just open a terminal inside Platformio and run:

    pio run -t menuconfig

My experimentation below was to have a platformio.ini setting that works with PSRAM without running menuconfig. But it's much safer to run menuconfig like specified above, just make sure to make enough space in the Platformio terminal since depending on MCU and IDF versions this defines might be different.

## Adjusting platformio.ini to boot with PSRAM

For that reason we loosed one hour testing configuration in order to leave a working version. We are using as a test MCU the Lolin 32 PRO that seems to have 8 MB PSRAM.

This are the build_flags that worked to enable the external RAM. As a warning, this might change once the IDF version is upgraded to 4.4 or 5 and it will need to be refactored. The best way to do it will be to check what defines use the right version in the command line and then define a new environment called IDF_VER_X which contains the right flags. This is just experimental to prove you could inject this configuration without menuconfig but please don’t use it, is not a safe way to setup your MCU build environment!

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

#### Related information

[platform-espressif32/issues/175 PSRAM configuration](https://github.com/platformio/platform-espressif32/issues/175)

Board used for testing: [Lolin D32-PRO](https://doc.riot-os.org/group__boards__esp32__wemos-lolin-d32-pro.html)
![d32_pro_v2 0 0_1_16x16](https://user-images.githubusercontent.com/2692928/201676159-80d4bb42-069d-44fb-a9ea-0a41f8186ffc.jpg)

