# Packages and Libraries

The following packages / libraries were used during the development of PiVersus:
* SFML
* wiringPi
* catch2

These provide functionality for the project in several areas such as media solutions, interfacing software and hardware components, and unit testing. A more detailed look is shown below:

---

![SFML_Logo svg](https://user-images.githubusercontent.com/68835732/115280502-e9a75000-a13f-11eb-809a-8047de6754ef.png)

## SFML
The Simple and Fast Media Library (SFML) is a portable API written in C++ that was used as a tool for game development. 

SFML is divided into five modules, of which three of them were used in PiVersus:
* System Module
* Graphics Module
* Window Module (required as a dependency for the Graphics Module)

SFML enabled the design and implementation of graphics for PiVersus' games.

[SFML Website](https://www.sfml-dev.org/ "Simple and Fast Media Library")

---

![wiringPi-logo](https://user-images.githubusercontent.com/68835732/115283457-4821fd80-a143-11eb-8892-e5decd9585ff.png)

## WiringPi

WiringPi is a PIN-based GPIO access library for the Raspberry Pi.

It enabled the setup for I2C communication with the FXOS8700 sensor module and the setup for the push button which is connected to the Raspberry Pi GPIO pin 23, as shown in the code snippet taken from driver.cpp below:

```cpp
Driver::Driver(){
    
    // set-up SPI on driver initialization
    printf("WiringPiSPISetup (MCP3008) RC=%d\n",wiringPiSPISetup(0,500000));
    mcp3004Setup(BASE,SPI_CHAN);


    // Setup I2C communication with FXOS8700Q
    this->fd = wiringPiI2CSetup(FXOS8700CQ_SLAVE_ADDR);
    if (fd == -1) {
        std::cout << "Failed to init I2C communication.\n";
    }
    std::cout << "I2C communication successfully setup.\n";
    // Switch device to measurement mode
    wiringPiI2CWriteReg8(fd, FXOS8700CQ_CTRL_REG1, 0000000001);

    //set-up for push button which is connected to GPIO pin 23
    wiringPiSetupGpio();
    pinMode(23,INPUT);

}
```
[Wiring Pi Website](http://wiringpi.com/ "Wiring Pi")

---

![catch2-logo-white-bg](https://user-images.githubusercontent.com/68835732/115283194-f5484600-a142-11eb-9867-2642ebf989cc.png)

## Catch2

Catch2 is a unit testing framework for C++. Units test were performed on tests.cpp for reviewing:

* Driver for the push button and joystick outputs
* States of the Thread Manager
* States for instruction selection
* Game screen acceleration values
* Countdown function used in the game

[Catch2 Website](https://github.com/catchorg/Catch2 "Catch2")

---

