Tech ToDo - Monday  25 okt <br>
Using [Adafruit IO v3](https://randomnerdtutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/) 

## Introduction
After this manual you will be able to control led lights connected to an Arduino Board, using a Telegram bot.

## Mandatory hardware
  - 1x Arduino Board 
  - 1x Ledstrip

## Step 1: Connect hardware to your laptop
Make sure you connect the led pins to your board like this:

First pin **5v** naar **3v3** <br>
Second pin **Din** naar **D5** <br>
Third pin **GND** naar **GND** <br>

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


