# Home Automation using Arduino, Bluetooth HC-05 and Relay Module

# Project Overview
This project is a Bluetooth-based Home Automation System** developed using Arduino Uno, HC-05 Bluetooth Module, and a Relay Module.

The system allows a user to control a bulb wirelessly through a mobile Bluetooth app.  
When the user presses the ON button in the app, the bulb turns ON, and when the OFF button is pressed, the bulb turns OFF.

This project demonstrates the basic concept of smart home automation and helps in understanding Bluetooth communication, Arduino programming, and relay interfacing.



# Objectives
- To build a simple home automation system using Arduino
- To control an electrical appliance wirelessly using Bluetooth
- To understand HC-05 Bluetooth module interfacing
- To learn how relay modules are used to control AC/DC loads
- To implement ON/OFF control using a mobile application



# Components Required
- Arduino Uno
- HC-05 Bluetooth Module
- 1 Channel Relay Module
- Bulb / Lamp
- Bulb Holder
- Mobile Phone with Bluetooth Control App
- Jumper Wires
- Breadboard (optional)
- Power Supply / USB Cable



# Software Required
- Arduino IDE
- Bluetooth Terminal App / Bluetooth Electronics App / Any Bluetooth Control App



# Arduino Code

```cpp
char data = 0;
int relayPin = 7;

void setup()
{
    Serial.begin(9600);
    pinMode(relayPin, OUTPUT);
    digitalWrite(relayPin, LOW);
}

void loop()
{
    if (Serial.available() > 0)
    {
        data = Serial.read();

        if (data == '1')
        {
            digitalWrite(relayPin, HIGH);
            Serial.println("Bulb ON");
        }
        else if (data == '0')
        {
            digitalWrite(relayPin, LOW);
            Serial.println("Bulb OFF");
        }
    }
}