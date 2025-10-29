# RGB-LEDs-Colour-Mixer

Create your own **RGB LED color mixer** and explore the world of light and color!
By combining **Red**, **Green**, and **Blue** light at varying intensities using **PWM (Pulse Width Modulation)**, you can generate a wide range of colors — from soft pastels to vivid shades.



##  Components Required

| Component                 | Quantity | Description                                |
| ------------------------- | -------- | ------------------------------------------ |
| Arduino Board (Uno/Nano)  | 1        | Main controller                            |
| Common Anode RGB LED      | 1        | Light-emitting diode with 3 color channels |
| 220Ω Resistors            | 3        | Current limiting resistors for RGB pins    |
| Breadboard                | 1        | For circuit assembly                       |
| Jumper Wires              | —        | For wiring                                 |
| Potentiometers (Optional) | 3        | For manual control of color intensity      |

---

##  Circuit Connections

### **RGB LED**

| RGB LED Pin  | Connection                       |
| ------------ | -------------------------------- |
| Common Anode | 5V (VCC)                         |
| Red Pin      | → 220Ω Resistor → PWM Pin **9**  |
| Green Pin    | → 220Ω Resistor → PWM Pin **10** |
| Blue Pin     | → 220Ω Resistor → PWM Pin **11** |

---

### **Optional: Potentiometers for Manual Control**

| Potentiometer Terminal | Connection                                      |
| ---------------------- | ----------------------------------------------- |
| One Outer Terminal     | 5V                                              |
| Other Outer Terminal   | GND                                             |
| Middle Terminal        | Analog Pins **A0**, **A1**, **A2** respectively |

---

## Setup Instructions

1. **Assemble the Circuit**
   Follow the wiring diagram above to connect the RGB LED and potentiometers.

2. **Upload the Code**
   Open the Arduino IDE, paste the provided code, and upload it to your board.

3. **Run the Project**
   Once uploaded, your RGB LED will respond to the potentiometer inputs — allowing you to blend red, green, and blue to form countless color combinations.


## How It Works

* The **RGB LED** combines three color channels (Red, Green, Blue).
* Using **PWM**, you control the intensity of each channel from 0–255.
* **Mixing** these intensities produces different colors.
* With potentiometers, you can manually adjust the mix to experiment with various hues.

---

## Debugging Tips

* Open the **Serial Monitor** at 9600 baud to view the real-time PWM values of each color channel.
* If one color doesn’t light up, check:

  * Resistor connections
  * PWM-capable pins (9, 10, 11)
  * LED orientation (common anode vs. cathode)

---

## Future Enhancements

* Add **push buttons** or a **joystick** for digital color control.
* Display RGB values on an **LCD screen**.
* Create a **color fading animation** using loops and delays.
