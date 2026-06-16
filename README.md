# Explanation of I2C LCD Address Scanner Code

### Arduino Uno R3 + I2C LCD Module

**Made By: Sir Anwar Siraj**
**DS & AI Robotics (Electronics)** 🤖

---

## 1. What is the Purpose of This Code?

This program is called an **I2C Scanner**.

The purpose of this code is to find the **I2C address** of devices connected to the Arduino, especially:

* 16x2 I2C LCD
* 20x4 I2C LCD
* OLED Display
* RTC Module
* Sensors

Every I2C device has a unique address.
For example:

```
LCD Address = 0x27
LCD Address = 0x3F
```

We need this address in the LCD programming:

Example:

```cpp
LiquidCrystal_I2C lcd(0x27,16,2);
```

---

# 2. I2C LCD Connection with Arduino UNO R3

### I2C LCD Module Pins:

| LCD Pin | Meaning               | Arduino UNO Connection |
| ------- | --------------------- | ---------------------- |
| VCC     | Positive Power (+)    | 5V                     |
| GND     | Negative / Ground (-) | GND                    |
| SDA     | Data Line             | A4                     |
| SCL     | Clock Line            | A5                     |

---

## Power Connection (+ and -)

### VCC (Positive +)

```
LCD VCC  -------- Arduino 5V
```

* Provides +5 Volt supply
* Powers the LCD and I2C module

### GND (Negative -)

```
LCD GND -------- Arduino GND
```

* Common ground connection
* Completes the electrical circuit
* Without GND, LCD will not work

---

# 3. SDA and SCL Explanation

I2C communication uses only **two wires**:

## SDA (Serial Data)

Connection:

```
LCD SDA -------- Arduino A4
```

Function:

* Sends and receives data
* Carries information between Arduino and LCD

Example:

Arduino sends:

```
HELLO
```

Through SDA wire to LCD.

---

## SCL (Serial Clock)

Connection:

```
LCD SCL -------- Arduino A5
```

Function:

* Provides timing signal
* Controls the speed of communication

The Arduino creates clock pulses:

```
_|‾|_|‾|_|‾|_
```

These pulses tell the LCD when to read data.

---

# I2C Communication Working

```
              I2C BUS

 Arduino UNO                  LCD Module

    A4  ---------------- SDA
          Data Transfer

    A5  ---------------- SCL
          Clock Signal

    5V  ---------------- VCC
          Power (+)

   GND ---------------- GND
          Ground (-)
```

Only two communication wires are needed:

✅ SDA → Data
✅ SCL → Clock

This saves Arduino pins compared with normal LCD connection.

---

# 4. Code Explanation

## Include I2C Library

```cpp
#include <Wire.h>
```

This library allows Arduino to communicate using the I2C protocol.

---

# 5. Setup Function

```cpp
void setup()
{
 Wire.begin();
```

### Wire.begin()

Starts I2C communication.

Arduino activates:

```
A4 = SDA
A5 = SCL
```

---

## Start Serial Communication

```cpp
Serial.begin(9600);
```

This starts communication between:

```
Arduino UNO  <-------->  Computer
```

Speed:

```
9600 bits per second
```

---

# 6. What is Serial Monitor?

Serial Monitor is a window inside Arduino IDE where we can see information sent by Arduino.

Example:

Arduino sends:

```
I2C Device Found at Address: 0x27
```

Serial Monitor displays:

```
I2C Device Found at Address: 0x27
```

---

## How To Open Serial Monitor

After uploading code:

1. Open Arduino IDE
2. Click:

```
Tools → Serial Monitor
```

or press:

```
CTRL + SHIFT + M
```

3. Select baud rate:

```
9600
```

---

# 7. Scanning All I2C Addresses

```cpp
for(address = 1; address < 127; address++)
```

I2C addresses range:

```
1 to 127
```

Arduino checks every possible address.

Example:

```
Checking 0x01
Checking 0x02
Checking 0x03
...
Checking 0x27
```

---

# 8. Sending Address Request

```cpp
Wire.beginTransmission(address);
```

Arduino asks:

"Is any I2C device available at this address?"

Example:

```
Is device 0x27 available?
```

---

# 9. Checking Response

```cpp
error = Wire.endTransmission();
```

The device replies.

If response is:

```
error == 0
```

means:

✅ Device Found

Example:

```
I2C Device Found at Address: 0x27
```

---

# 10. If No Device Found

```cpp
if(nDevices == 0)
```

Output:

```
No I2C Devices Found!
```

Possible reasons:

* Wrong SDA/SCL connection
* Loose wires
* No power
* Wrong LCD module

---

# 11. Example Serial Monitor Output

When LCD is connected:

```
====================================
 How to Find I2C LCD Address
 Arduino Uno R3
====================================

I2C Scanner Started...

Scanning for I2C Devices...

I2C Device Found at Address: 0x27

Total I2C Devices Found: 1
```

Now we know:

```
LCD Address = 0x27
```

Use in LCD program:

```cpp
LiquidCrystal_I2C lcd(0x27,16,2);
```

---

# Summary For Students

| Component      | Connection | Purpose           |
| -------------- | ---------- | ----------------- |
| VCC            | 5V         | Positive Power    |
| GND            | GND        | Negative Ground   |
| SDA            | A4         | Data Transfer     |
| SCL            | A5         | Clock Signal      |
| Serial Monitor | USB Cable  | Shows LCD Address |

---

**Made By Sir Anwar Siraj**
**DS & AI Robotics (Electronics)** 🚀🤖
