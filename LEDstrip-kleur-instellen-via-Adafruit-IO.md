# Het instellen van de LEDstrip kleur via een colorpicker via Adafruit IO.

Last updated 9 October 2021
M.b.v. [Adafruit IO v3](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit) 

## Introduction
Mijn stappenproces bij het uitvoeren van deze ToDo.

## Vereiste hardwarecomponenten
  - 1x Arduino Board 
  - 1x Ledstrip

![Image of requirements](https://github.com/Ralphvandodewaard/manualiot/blob/master/requirements.png)

## Step 1: Hardware aansluiten op je laptop
Sluit je bordje aan op je laptop. Met vervolgens de leestrip aan je bordje. Zorg dat je de led op deze manier verbindt:

Eerste pin **5v** naar **3v3** <br>
Tweede pin **Din** naar **D5** <br>
Derde pin **GND** naar **GND** <br>

![Image of schematic](https://github.com/Ralphvandodewaard/manualiot/blob/master/schematic1.png)

## Step 2: Installing the required libraries in Arduino IDE
For the DHT11 Sensor to properly function, we will first need to install the required libraries in the [Arduino IDE](https://www.arduino.cc/en/main/software). We can do this by going to the 'Sketch' dropdown menu, selecting 'Include Library' and then clicking on 'Manage Libraries'.<br>

In the Library Manager, we first want to search for 'Adafruit Unified Sensor'. Scroll down to the correct library, made by Adafruit, and press 'Install'. If done correctly, the library will now say 'Installed'.<br>
![Image of library manager2](https://github.com/Ralphvandodewaard/manualiot/blob/master/library2.png)

We now want to install one more library, called the 'DHT sensor library' by Adafruit. Search for the correct library in the Library Manager and again press 'Install'. If done correctly, the library will now say 'Installed'.<br>
![Image of library manager3](https://github.com/Ralphvandodewaard/manualiot/blob/master/library3.png)

## Step 3: Uploading the required code for the DHT11 Sensor to the Ardui