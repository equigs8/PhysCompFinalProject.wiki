# ESP32-S3 Gaming Handheld Documentation

## Project Overview

The final project for MTEC 2280\_D10 Physical Computing. The primary goal is to create a functional gaming handheld device using an ESP32 board. The initial game implemented is Tic-Tac-Toe.

---

## Hardware and Components

The handheld is built around the **ESP32-S3-DevKitC-1** board and uses an **ILI9341** TFT display.

### Component List

* ESP32-s3-DevKitC-1
* Buttons x 6 (Up, Down, Left, Right, Select in the code/diagram)
* Screen
* Piezo
* Volume slider (software based)
* Battery (4 AA connected to G & 5V pins?)
* Power switch
* Power led
* PCB/protoboard
* Case

---

## Circuit and Pinout

The buttons are configured for **Active-LOW** input, utilizing internal pull-up resistors on the ESP32.

### ESP32-S3 GPIO Assignments

| Component | Function | ESP32-S3 GPIO Pin | Notes |
| :--- | :--- | :--- | :--- |
| **Display (ILI9341)** | Chip Select (**TFT\_CS**) | **GPIO 5** | |
| **Display (ILI9341)** | Data/Command (**TFT\_DC**) | **GPIO 4** | |
| **Display (ILI9341)** | Reset (**TFT\_RST**) | **-1** | Connected to ESP32's reset (or -1). |
| **Display (ILI9341)** | SCK | **GPIO 12/18** | Fixed SPI pins. `CLK`/`SCK` is connected to `18` in diagram, `SCK` connected to `12` in diagram. The code states fixed pins are GPIO18 and GPIO23. |
| **Display (ILI9341)** | MOSI (**SDA**) | **GPIO 11/23** | Fixed SPI pins. `MOSI` connected to `11` and `23` in diagram. |
| **Button** | UP (**PIN\_UP**) | **GPIO 37** | |
| **Button** | DOWN (**PIN\_DOWN**) | **GPIO 48** | |
| **Button** | LEFT (**PIN\_LEFT**) | **GPIO 39** | |
| **Button** | RIGHT (**PIN\_RIGHT**) | **GPIO 20** | |
| **Button** | SELECT (**PIN\_SELECT**) | **GPIO 21** | |

---

## Software and Game Details

The firmware (`main.cpp`) is an Arduino sketch implementing the main system OS containing the game Tic-Tac-Toe.

### Libraries Used
The project utilizes the following Arduino libraries for display and SPI communication:
* `Arduino.h`
* `SPI.h`
* `Adafruit_GFX.h`
* `Adafruit_ILI9341.h`

### Tic-Tac-Toe Game Logic

| Element | Detail | Value/Notes |
| :--- | :--- | :--- |
| **Board Size** | Fixed dimensions | `BOARD_SIZE = 3` |
| **Starting Player** | Player X starts | `currentPlayer = PLAYER_X` |
| **Player X Color** | Marker color | **Red** (`0xF800`) |
| **Player O Color** | Marker color | **Blue** (`0x001F`) |
| **Cursor Color** | Outline color | **Light green/cyan** (`0x69E0`) |
| **Restart Game** | Action | Pressing the SELECT button after the game is over will call `resetGame()`. |

---

## Documentation and Resources

### General
* [ESP32-S3-DevKitC-1 v1.1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html#getting-started)

### Graphics/Display
* [ArduinoGraphicsLibrary | Arduino Documentation](https://docs.arduino.cc/libraries/arduinographics/)
* [Adafruit GFX Library | Arduino Documentation](https://docs.arduino.cc/libraries/adafruit-gfx-library/#Compatibility)
* [Introduction — LVGL documentation](https://docs.lvgl.io/8.2/intro/index.html)

### Memory/Storage
* [ESP partition API](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/storage/partition.html)

### Battery
* [Battery management system (Adafruit Product #4712)](https://www.adafruit.com/product/4712)
* [Adafruit Li-ion and LiPoly Batteries Protection Circuitry](https://learn.adafruit.com/li-ion-and-lipoly-batteries/protection-circuitry)

### Audio
* [AT-1224-TWT-5V-2-R PUI Audio, Inc. | DigiKey](https://www.digikey.com/en/products/detail/pui-audio-inc/AT-1224-TWT-5V-2-R/5011404)

### PCB
* [Githhub| espressif Kicad library](https://github.com/espressif/kicad-libraries?tab=readme-ov-file)


## Hardware
### Display pins cable "ribbin"
Length = 80 mm

Color assignments
|Pin Name|Wire Color|
|--------|----------|
|SDD/MISO|No Pin |
|LED | RED|
|SCK | YELLOW |
|SDI/MOSI |WHITE|
|DC/RS |GREEN|
|Reset |BLACK|
|CS | BLUE |
|GND | BLACK|
|VCC| RED |