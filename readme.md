# 🎮 Mini Tetris Game (Arduino Nano + OLED)

A compact and interactive **Mini Tetris Game** built using an **Arduino Nano**, an **SSD1306 OLED display**, and **push buttons** for controls. This project recreates the classic Tetris gameplay in a small embedded system, making it a fun and educational electronics project.

---

## 📸 Preview

![Mini Tetris Game Preview](images/schematic_diagram.png)

---

## 📌 Features

- 🧱 Classic Tetris gameplay (falling blocks, line clearing)
- 🎮 Button-based controls (move, rotate, drop)
- 🖥️ OLED display output (128x64 SSD1306)
- ⚡ Lightweight and efficient for microcontrollers
- 🔁 Real-time updates and smooth gameplay

---

## 🛠️ Hardware Components

- Arduino Nano
- SSD1306 OLED Display (I2C, 128x64)
- 4 Push Buttons
- Jumper Wires
- Stripboard (copper strip PCB)
- Breadboard (optional)

---

## 🔌 Circuit Connections

### OLED Display (I2C)

| OLED Pin | Arduino Nano |
|----------|--------------|
| GND      | GND          |
| VCC      | VIN          |
| SCL      | A5           |
| SDA      | A4           |

### Push Buttons

| Function | Arduino Pin |
|----------|------------|
| Rotate           | D12 |
| Move Left        | D11 |
| Move Right       | D9  |
| Move Down        | D10 |

- All buttons are connected to **GND**
- Uses `INPUT_PULLUP` logic:
  - **Pressed = LOW**
  - **Released = HIGH**

---

## 🎮 Controls

| Button | Action |
|--------|--------|
| Up     | Rotate block |
| Left   | Move left |
| Right  | Move right |
| Down   | Move down faster |

---

## 📚 Libraries Included

✅ This repository already includes the required **Adafruit libraries**:

- Adafruit SSD1306  
- Adafruit GFX  

---

## 🚀 Getting Started (Super Easy Setup)

1. Build the circuit based on the diagram  
2. Download or clone this repository  
3. Open the project folder in **Arduino IDE**  
4. Make sure the included libraries are recognized  
5. Select **Arduino Nano** as the board  
6. Upload the code  

💡 That’s it! No extra library installation needed.

---

## 🧠 How It Works

- OLED displays the game grid
- Buttons control movement and rotation
- Arduino handles:
  - Block logic  
  - Collision detection  
  - Line clearing  
- Game speed increases over time

---

## ⚠️ Notes

- Default OLED I2C address: `0x3C`
- Ensure correct wiring
- Use `INPUT_PULLUP` for buttons

---

## 💡 Future Improvements

- Add scoring system 🏆  
- Game over screen  
- Sound effects (buzzer)  
- Better animations  
- Difficulty levels  

---

## 📄 License

Open-source for educational use

---

## 🙌 Acknowledgements

Inspired by the classic Tetris game and built for learning embedded systems.