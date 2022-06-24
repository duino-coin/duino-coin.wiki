# Introduction

## What is the Internet of Things (IoT)?

The Internet of Things describes the network of objects ("Things") that are embedded with sensors, software, and other technologies for the purpose of connecting and exchanging data with other devices and systems over the internet.

### So, What is Duino IoT ?

Duino IoT is our implementation of the Internet of Things, with Duino IoT you can mine with your device (AVR, ESP...) and check sensor data in our web wallet among other things.

## How to implement Duino IoT with a duco miner

In order to use Duino IoT, you need to have some sensor or data for send to the web wallet.
For example we can use an Ampmeter, Voltmeter, Humidity and Temperature sensor among other things.

In the miner JOB Request, we need to send our data following this way:

```c
JOB,Username,Difficulty,Miner_Key,head1:val1@head2:val2
```

Where "head" is our text to display and "val" is the value.


### Notes:
- There's a maximum of 48 characters (counting after the miner_key comma).
- If you want to send multiple values you need to separate it with "@".

For example, I will send the value "Test" with the header "Meter"

```c
JOB,LDarki,MEDIUM,Censored,temp:25@hum:50@Meter:Test
```

![Preview](https://user-images.githubusercontent.com/51938450/175639936-03a032a5-d64d-49ba-8ad0-a4674df661af.jpg)

# Implement a DHT Sensor on ESP

In order to implement a DHT Sensor on the esp miner you need to edit the following lines:

```c
// Uncomment the line below if you wish to use a DHT sensor (Duino IoT beta)
//#define USE_DHT
#ifdef USE_DHT
    // Install "DHT sensor library" if you get an error
    #include <DHT.h>
    // Change D3 to the pin you've connected your sensor to
    #define DHTPIN 3
    // Set DHT11 or DHT22 accordingly
    #define DHTTYPE DHT11
    DHT dht(DHTPIN, DHTTYPE);
#endif
```

After that, you need to connect the sensor following this schema:

```c
VCC/VIN -> 3.3v (On some sensors you can connect it to 5v too)
GND -> GND
SIG/NC -> Any gpio pin
```

![Example Connection](https://user-images.githubusercontent.com/51938450/175640220-b43bd889-3c7d-499f-b05a-adb552d06c64.jpg)