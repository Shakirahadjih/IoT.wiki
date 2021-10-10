Last updated 9 October 2021 <br>
M.b.v. [Adafruit IO v3](https://docs.google.com/document/d/14jhaxaJUhuu0p6_u_oNj8_50Y6PAmtrvcePtKc0HDGs/edit) 

## Introduction
Mijn stappenproces bij het uitvoeren van deze ToDo. De bedoeling is dus om via een Colorpicker de kleuren op de aangesloten LED te beheren.

## Vereiste hardwarecomponenten
  - 1x Arduino Board 
  - 1x Ledstrip

## Stap 1: Hardware aansluiten op je laptop
Sluit je bordje aan op je laptop. Met vervolgens de leestrip aan je bordje. Zorg dat je de led op deze manier verbindt:

Eerste pin **5v** naar **3v3** <br>
Tweede pin **Din** naar **D5** <br>
Derde pin **GND** naar **GND** <br>

![Image of schematic](https://github.com/Shakirahadjih/IoT/blob/main/styles/images/Hardware%20requirements.HEIC)

## Step 2: Installeer de Arduino IO libraries

Om de communicatie met Adafruit IO tot stand te kunnen brengen, moeten we wat extra libraries installeren met behulp van de Arduino. Dit is simpelweg het installeren van Adafruit IO Arduino. 

Hier ging het bij mij al meteen mis. Ik kreeg na het installeren namelijk de volgende foutmelding:

"Error compiling for board"

Ik miste iets waardoor ik deze foutmelding kreeg. Dit bleek achteraf te zijn omdat ik tijdens het installeren van Adafruit had gekozen voor "Install 'Adafruit IO Arduino' only". Het was namelijk ook zo beschreven in de manual, maar dit was dus niet correct. 

Om het weer op te lossen heb ik de library verwijderd en vervolgens opnieuw geïnstalleerd, maar dit keer dus ervoor gekozen om alles te installeren. 

## Stap 3: Adafruit IO Setup

Om gebruik te kunnen maken van Adafruit IO, moeten we eerst een account en een dashboard aanmaken.

Hier liep ik nergens tegenaan. Het is simpelweg een account aanmaken op [https://io.adafruit.com/ ](https://io.adafruit.com/ ) en vervolgens in je account je key en username te zoeken om deze later te gebruiken in je code.

## Stap 4: Adafruit IO Feed en Colorpicker aanmaken
In adafruit IO
Maak je eerst dashboard aan
Daarna maak je Block aan, kies hier Colorpicker
Create de feed name: color
Create een Block

![Adafruit Block](https://github.com/Shakirahadjih/IoT/blob/main/styles/images/Adafruit.png)

## Stap 5: Code uploaden en debuggen

In Arduino: File > Examples > Adafruit IO Arduino > Adafruitio_14_neopixel
Pas: #define PIXEL_PIN 5 aan naar #define PIXEL_PIN D5
In tab ‘config.h’: voor het wifi netwerk en wachtwoord in 
NodeMCU werkt niet op 5Ghz WiFi, 
Gebruik liefst de hotspot van je telefoon, dit gebruikt < 0.1 Mb data per uur, dus niet bang zijn
In tab ‘config.h’: plak je Adafruit IO username en Key in:
 #define IO_USERNAME "your_username"
#define IO_KEY "your_key"
Als alles gelukt is zie je in de serial monitor dat je verbonden bent
Verander nu in Adafruit IO de kleur, dat zie je terug in de Serial monitor
Is je ledstrip ook goed aangesloten, dan kun je met de colorpicker de LED kleur aanpassen. Je hebt dus zelf een Philips (Signify) HUE gemaakt!


Hier kwam ik als allereerst dus de foutmelding tegen zoals beschreven in stap 2. Gelukkig was deze makkelijk op te lossen.

