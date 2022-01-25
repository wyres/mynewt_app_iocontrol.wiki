# Welcome to the iocontrol project wiki!

This project lets you use a Wyres hardware card using LoRa to create a connected object (yah IOT) that can give you information about its environment and control it via GPIOs in a simple and reliable manner.

The project can be built to use one of 3 wyres cards: the original w_proto card, and the 2 versions of the production w_basev2 card (revB, revC). see the 'hardware' section for more info about the cards.

The firmware uses the [Apache MyNewt embedded OS](https://mynewt.apache.org/) as its kernel on the STM32L151 MCU. It is recommended that you have a read through the mynewt docs, in particular to understand the structure of a mynewt application like this one and the operation of the 'newt' build tool (replacement for make)
 
# Hardware

## W_BASEV2 PCB:

Core functionalities
 - STM32L151CC
 - radio Lora SX1272 + PCB antenna for nominal 868Mhz operation (EU/RU/IN ISM bands)
 - accelerometer ST LIS2DE12
 - altimeter (temperature+ air pressure) ST LPS22HB
 - microphone I2S
 - photoresistor (light level)
 - 2 LEDs (nominally 1 red, 1 green)
 - slide power switch (revB only)
 - hall effect MCU reset (rev C only)

 Connectors:
 - 1x 2 pin header for battery (no LDO, direct 2.4-3.6V DC)
 - 1x 3 pin header Vcc/Gnd/GPIO with MOSFET drive output PWM for speaker
 - 1x 3 pin header Gnd/led1/led2 duplicating the IOs used for the 2 LEDs
 - 2x 3 pin header Vcc/Gnd/GPIO input/output
 - connecteur 4x2mm (type Grove) for serial port (Vcc control by GPIO/MOSFET)
 - connecteur 4x2mm (type Grove) for I2C (Vcc control by GPIO/MOSFET)

## Case
- Holds card + 1x AA 3.3V Lithium  with cable/header
- space to allow daughtercard (on top of main card)
- watertight (IP65 in theory) due to integrated silicon o-ring
- comes with 4x screws
- clip-on wall support

## Power

The cards must be powered with a nominal 3.3V DC input capable of up to 60mA (peak). In practise anything between 2.4V and 3.6V is good.

Recommended Battery (to fit the case):
 - AA sized lithium LiSOCl2 2400mAh with 10cm cable+connector JST female

## tindie store
[Here you can buy the wyres w_baseV2 cards as well as the case, support and battery.](https://wwww.tindie.com)

## schemas

The board schemas and BOM can be found in the ['hardware' project here on github.](https://github.com/wyres/hardware). 

- [w_proto schema](https://github.com/wyres/hardware/blob/main/w_proto/revA/TAG_BEACON_REVA_SCHEMA.pdf)
- [wbasev2 revB schema](https://github.com/wyres/hardware/blob/main/w_basev2/revB/W_BASE_V2.0_REVB_Schema.pdf)
- [wbasev2 revC schema](https://github.com/wyres/hardware/blob/main/w_basev2/revC/W_BASE_V2.0_REVC.pdf)

## Mynewt firmware
- [MyNewt kernel fork (for low power sleeping)](https://github.com/brianwyld/mynewt-core)
- [BSP w_proto](https://github.com/wyres/mynewt-wproto-bsp)
- [BSP w_basev2](https://github.com/wyres/mynewt-wbasev2-bsp)
- [generic tools and driver library for mynewt/wyres hw](https://github.com/wyres/mynewt-generic-base)
- [generic application base library](https://github.com/wyres/mynewt-generic-app)
- [io controller application](https://github.com/wyres/mynewt_app_iocontrol)

## Connecting the cards to ST-Link or other flash/debug tool

The w_proto card has directly a 20 pin thru-hole header which can directly take the ribbon cable connector. Either solder in a 20 pin header, or just hold it in while flashing...

The w_basev2 cards have a 5 position 0.1" spaced pad layout labelled as CN1 on the back of the card for the essential SWD connections (as there is no space for a 20 pin header!). 2 options:
 - solder a 5 pin straight header to these pads to connect jumper wires
 - use a 5 way push-pin clip such as [this one](https://www.aliexpress.com/item/1005001409579446.html?spm=a2g0o.productlist.0.0.752a2117lgZPP1&algo_pvid=cb71e462-d967-4dfa-a387-f3c9e0dd6892&algo_exp_id=cb71e462-d967-4dfa-a387-f3c9e0dd6892-16&pdp_ext_f=%7B%22sku_id%22%3A%2212000021128795876%22%7D&pdp_pi=-1%3B11.5%3B-1%3B-1%40salePrice%3BUSD%3Bsearch-mainSearch) to clip to the card temporarily

Pad connections (looking at read of board, attenna to the top, CN1 is at the left, from pin 1 (top pad) going down to pin 5 (bottom pad)
- SWDIO
- SWDCLK
- Vcc in (3.3V)
- Gnd
- Reset

If the board is already powered by its power in connector, do not connect power to Vcc. The Reset pin is optional.

(photo of w_basev2 with clip)

## Backend server

- [ttnmsgproc project to receive, decode, historise and display time series data](https://github.com/brianwyld/ttn-msg-proc)
- [AWS IOT server project based on JS lambdas](https://github.com/brianwyld/iot-msg-stack)
- [web page to generate and send DL config/actions]()

## Getting started
### hw
- connect up your st-link or whatever, and check st-util.exe can connect to the STM32 target

### build firmware
- building basic iocontrol target firmware (on PC or in the docker image)
See the readme in this project; but essentially:
```
> hex_maker.bat wbasev2_io_eu868_none_dev
```
The target name references a directory in ./targets which contains the config files that set specific config for this target. By convention we name the target as <card type>_<app type>_<lora frequency band>_<daughter card type>_<dev or prod build> but this is just a convention - the config files in the ./target/<targetname> directory are what defines the contents of the build!

Note that if you add a target, then you must also add it to the ./mfgs directory for newt to be able to build it. See the MyNewt doc for details...

### flashing card

Using st_util.exe, load the ./built/current.hex, and program it to the target. After programming, disconnect and the LEDs will flash.

First time, not much more will happen as the configuration is empty and the code goes into 'stock' mode.

### config (lora) and connecting to TTN example

Generate a config hex file using the tool with minimally a lora devEUI. Again, use st-util to flash this hex (which actually goes into the EEPROM memory space) to setup an initial valid config. 

If you don't set the appKey with the config tool, then it will default to 001122...EEFF

If you use a revB W_basev2 card, make sure to pass the config parameter -c 0402 01 so that the lora code operates the RF switch correctly.

### using iocontrol to add IO (button+relay heating control example)

See the readme in the iocontrol modio module about how to create a config to define the use and operation of the GPIO lines.

### going further 
- building your own app-generic module
- adding a sensor driver


