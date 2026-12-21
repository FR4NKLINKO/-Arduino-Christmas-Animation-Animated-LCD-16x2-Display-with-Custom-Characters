🎄 Arduino Christmas LCD Animation

<p align="center">
<img src="https://img.shields.io/badge/Platform-Arduino_UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
<img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/Display-LCD_16x2-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/Theme-Christmas-red?style=for-the-badge" />
</p>

📌 About the project

This project is a Christmas-themed animation created using an Arduino UNO and an LCD 16x2 display.

The display features animated Christmas scenes, custom pixel graphics and festive visual effects. The animation uses the Arduino createChar() function to create unique characters that bring the LCD display to life.

Different scenes are displayed sequentially, creating a small Christmas animation that continuously repeats.

🎅 Features
🎄 Animated Christmas trees.
⭐ Blinking Christmas stars.
❄️ Animated snowfall effect.
🎅 Moving Santa character.
🎁 Custom Christmas graphics.
✨ Multiple animated scenes.
🔁 Continuous animation loop.
📟 Custom characters created using createChar().
💡 LCD backlight control.
🧰 Components
Component	Quantity
Arduino UNO R3	1
LCD 16x2 I2C	1
Connecting wires	As needed
🔧 Pin Configuration
Arduino UNO – LCD I2C
LCD Pin	Arduino Pin
GND	GND
VCC	5V
SDA	A4
SCL	A5
🎨 Custom Characters

The project uses the Arduino createChar() function to define custom 5x8 pixel characters.

Character	Description
🌲	Christmas tree
⭐	Christmas star
❄️	Snowflake
🎅	Santa Claus
🎁	Christmas present
🔴	Christmas ornament

Each character is stored as an 8-byte bitmap and assigned to a character slot in the LCD memory.

🎬 Animation Scenes

The animation consists of several different scenes:

1. 🌌 Christmas Night

A festive night scene with blinking stars.

2. 🎄 Growing Christmas Tree

A Christmas tree gradually appears on the LCD.

3. ✨ Christmas Decorations

The tree displays blinking decorations and stars.

4. ❄️ Snowfall

Snowflakes move across the entire LCD display.

5. 🎅 Santa Claus

A custom Santa character moves horizontally across the screen.

6. 🎁 Christmas Greeting

The animation finishes with a festive greeting:

text
* WESOLYCH SWIAT
      🎄 ⭐ 🎄


After the final scene, the animation starts again automatically.

💻 Software

The project is written in C++ using the Arduino IDE.

Libraries:

Adafruit_LiquidCrystal

Main functions:

Function	Purpose
createChar()	Creates custom LCD characters
setCursor()	Positions text and graphics
write()	Displays custom characters
print()	Displays text
clear()	Clears the LCD screen
delay()	Controls animation timing
loop()	Repeats all animation scenes
▶️ Getting Started
Connect the LCD display to the Arduino UNO using I2C.
Open the Arduino IDE or Tinkercad Circuits.
Install the required LCD library.
Upload the Arduino sketch.
Start the simulation and enjoy the Christmas animation!
🛠️ Technologies
Arduino UNO R3
C++
LCD 16x2
I2C Communication
Custom Character Generation
5x8 Pixel Graphics
Frame-Based Animation
🎯 Project Goal

The goal of this project is to explore custom LCD graphics and animation techniques using Arduino.

It demonstrates how a simple 16x2 character display can be used to create dynamic visual effects without requiring a graphical display or additional hardware.

👨‍💻 Author

Created as an Arduino programming and electronics project.

⭐ Merry Christmas and Happy Coding!

🎄 Thanks for checking out this project!
