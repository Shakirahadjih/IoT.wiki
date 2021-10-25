Tech ToDo - Monday  25 okt <br>
Using [Adafruit IO v3](https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/) 

## Introduction
After this manual you will be able to control led lights connected to an Arduino Board, using a Telegram bot.

## Mandatory hardware
  - 1x Arduino Board 
  - 1x Ledstrip

## Step 1: Connect hardware to your laptop
Make sure you connect the led pins to your board like this:

First pin **5v** to **3v3** <br>
Second pin **Din** to **D5** <br>
Third pin **GND** to **GND** <br>

## Step 2: Create a bot in Telegram

After you have downloaded the Telegram on your phone it's time to create a bot. To create a bot you need to;
1. Find Bothfather. I couldn't find it so I used this link t.me/botfather.
2. Type /start
3. Type /newbot
  Follow the instructions and give the bot a name and username
4. The bot is successfully created. Save the token, because we will need it.

## Step 3: Get Your Telegram User ID

In your Telegram account, search for “IDBot” or open this link t.me/myidbot in your smartphone.

Start a conversation with that bot and type /getid. You will get a reply back with your user ID. Save that user ID, because you’ll need it later in this tutorial.

## Step 4: Get Arduino ready

In Arduino we need to install a few things.

### Universal Telegram Bot Library
To interact with the Telegram bot, we’ll use the Universal Telegram Bot Library created by Brian Lough that provides an easy interface for the Telegram Bot API.

Follow the next steps to install the latest release of the library.

1. Go to Sketch > Include Library > Add.ZIP Library...
2. Add the library you’ve just downloaded.

Important: don’t install the library through the Arduino Library Manager because it might install a deprecated version.

### ArduinoJson Library
You also have to install the ArduinoJson library. Follow the next steps to install the library.

Go to Skech > Include Library > Manage Libraries.
Search for “ArduinoJson”.
Install the library.
We’re using ArduinoJson library version 6.15.2.

## Step 5: Personalize code

Use the Bot Token & User Id from step 2 & 3 and fill them in within the code. 
Also turn on your 4g (and hotspot) and fill in the details of your wifi within the code.

## Step 6: Interact with the bot

After everything is settled its time test te bot.

Go to bothfather in your Telegram.
First type /start
and then /led_on and /led_off to control the lights

For me when I type /start, I got the same /start message as in the beginning. The both didn't understand the commands /led_on and /led_off. It looked like my bot wasn't connected to Arduino.

When I opened the Serial Monitor in Arduino I saw no mistakes and it showed me it was connected to the wifi.

en toen gaf ik op.

## Feedback
_- Bo Smit_

- Gebruik meer plaatjes
- Soms kan het wat uitgebreider, zorg dat ik er echt vloeiend en duidelijk door heen kan lezen. 