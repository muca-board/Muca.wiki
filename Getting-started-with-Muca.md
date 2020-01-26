# Getting started with Muca

1. [Hardware Setup](#hardware-setup)

2. [Software Setup](#software-setup)

------------------------------
------------------------------

# Hardware Setup

## What you need

* Muca breakout
* Arduino ( or other dev boards capable of i2c)
* USB cable
* Wires

## Wiring

Muca interface works with i2c. Any device capable of i2C communication can communicate with the board.


![Muca wiring](https://raw.githubusercontent.com/wiki/muca-board/Muca/Images/mucaconnect.png)

On Arduino, the default `SDA` pin is `A4`  and the default `SCL` pin is `A5`.
The cable connected to the interrupt pin is only needed if `useInterrupt` is set to `true`. 


### Connecting the electrodes

You probably already have connected 

The *RX* electrodes 


# Software Setup

If you bought a Muca board, then latest firmware is already flashed on the mcu. If you built it yourself, be sure to flash the firmware beforehand. 


## What you need

* [Processing](https://processing.org/download/)

Processing is a software used to visualized the values detected by Muca. 
The basic examples of Muca are working with processing but this software is not a requirement.

## Setup



