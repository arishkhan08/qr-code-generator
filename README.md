# 🔗 QR Code Generator

A minimal Python script that converts any URL into a downloadable QR code image with just 2 inputs from the user.

---

## 🔍 Project Overview

Enter a URL and a filename — the script generates and saves a QR code as a `.png` image instantly. Clean, simple, and functional.

---

## 📁 Project Structure

```
QR-Code-Generator/
├── QR.py      # Main script
└── ml.png     # Sample QR code output
```

---

## ▶️ How to Run

### 1. Install dependencies
```bash
pip install qrcode[pil]
```

### 2. Run the script
```bash
python QR.py
```

### 3. Input prompts
```
Enter your url: https://github.com
Filename you want to save it as: github_qr
```

Output saved as: `github_qr.png`

> **Note:** If you don't type `.png` at the end, the script adds it automatically.

---

## 🛠️ Libraries Used

| Library | Purpose |
|--------|---------|
| `qrcode` | Generate QR code from URL |
| `Pillow (PIL)` | Save QR image as PNG (used internally by qrcode) |

---

## 🖼️ Sample Output

![Sample QR Code](ml.png)

---

## 💡 What I Learned

- Using third-party Python libraries (`qrcode`, `Pillow`)
- Handling user input and basic file extension validation
- Saving generated image objects to disk with `.save()`
