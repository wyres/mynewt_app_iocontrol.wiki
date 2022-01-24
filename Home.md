# Welcome to the iocontrol project wiki!

This project lets you use a Wyres hardware card using LoRa to create a connected object (yah IOT) that can give you information about its environment and control it via GPIOs in a simple and reliable manner.

The project can be built to use one of 3 wyres cards: the original w_proto card, and the 2 versions of the production w_basev2 card (revB, revC). see the 'hardware' section for more info about the cards.

The firmware uses the Apache MyNewt embedded OS as its kernel on the STM32L151 MCU.
 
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

## Backend server

- [ttnmsgproc project to receive, decode, historise and display time series data](https://github.com/brianwyld/ttn-msg-proc)
- [AWS IOT server project based on JS lambdas](https://github.com/brianwyld/iot-msg-stack)
- [web page to generate and send DL config/actions]()

## Getting started
- hw
- building iocontrol targets firmware (on PC or in the docker image)
- flashing card
- config (lora) and connecting to TTN example
- using iocontrol to add IO (button+relay heating control example)
- going further 
	- building your own app-generic module
	- adding a sensor driver


