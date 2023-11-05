# Welcome to the stm32-lorawan wiki!

The project has been expanded from the previous [repository](https://github.com/piotrs112/stm32-lorawan/tree/main)

## Platform.IO installation on linux

Before installing Platform.IO, you need to install the Python interpreter, as the application will not install it for us automatically. Instructions on how to proceed can be found at the [link](https://github.com/platformio/platformio-core-installer/issues/1774).

## What's new 

### Master/Slave directives

The code has been cleaned up and divided into if endif directives for the slave and master modules. This treatment ensures that the master's code is not compiled on the slave and vice versa, which helps saves memory.

### Config.h

Added configuration file `config.h`, which allows to change parameters of MCU easier and faster.

### Led blinking

`TIM2` was configured to control the built-in led via interrupts. When sending and receiving messages, the led flashes 4 times at a frequency of 30Hz. This is to help debug data transmission.
```C
  // Create instance of TIM2
  HardwareTimer *MyTim = new HardwareTimer(TIM2);

  volatile int interruptLedCount = 0;

  void turnOffLed(void){
  digitalWrite(LED_GREEN, false);
}

void updateLedState(void)
{
  digitalWrite(LED_GREEN, !digitalRead(LED_GREEN)); // Change state of LED
  interruptLedCount++;
  if (interruptLedCount >= 8){ //After 8th change -> turn off timer
    MyTim->pause();
    interruptLedCount = 0;
    turnOffLed(); //In case of LED staying turned ON
  }
}
...
  MyTim->setOverflow(30, HERTZ_FORMAT); // set interrupt interval ~33ms
  MyTim->attachInterrupt(updateLedState);
```

### Soil moisture sensor [SEN0193](https://wiki.dfrobot.com/Capacitive_Soil_Moisture_Sensor_SKU_SEN0193)

To use the SEN0193 sensor, connect it to the `PC_2` pin, `VCC` to 3.3V and `GND`. Below is a photo showing the location of the `PC_2` pin. 

<img src="https://i.imgur.com/gthiMeg.png" alt="real" width="600" height="600" style="display: block; margin: 0 auto;">

The configuration of the ADC can be found in the ADC.cpp file.

```C
float mapADCValueToPercentage(int adcValue) {
    int minValue = 2900; //Record the sensor value when the probe is exposed to the air
    int maxValue = 1740;  //Record the sensor value when the probe is exposed to the water as

    if (adcValue > minValue) {
        return 0.00;
    } else if (adcValue < maxValue) {
        return 100.00;
    } else {
        float percentage = ((float)(adcValue - minValue) / (maxValue - minValue)) * 100;
        return percentage;
    }
}
```

The code above shows the conversion of the values received from the sensor into a percentage of soil moisture. 

## Transmission of soil moisture - _work in progress_

In our project, it was not possible to send a message that has more than 4 bytes of data at a time, despite the information in the library about the possibility of sending 64 bytes of data.

This problem has been temporarily solved by splitting the data into 2 packages:
* The first packet contains 4 bytes, of which the first 2 correspond to temperature and the other 2 to pressure,
* In the 2nd packet, 3 bytes are used, of which 1st and 2nd correspond to soil moisture data and 3rd contains `0x04`, which is the `EOT` from ASCII table.

```C
    loraRadio.write(message, 4);
    delay(2000);

    /*Sending 2nd packet of data*/
    loraRadio.write(message2, 4);
```

Master identified data due to the 3rd data byte. When it is a numeric value it means a packet from the `BME280` sensor and if it is EOT it is a data packet from the `SEN0193` sensor. 

In the future, the way data is sent should be improved so that the information sent does not have to be separated.