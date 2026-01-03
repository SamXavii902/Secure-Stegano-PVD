# 🔐 Secure PVD Steganography Tool (Magic Matrix Edition)

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Cryptography](https://img.shields.io/badge/Security-ChaCha20-green.svg)
![Steganography](https://img.shields.io/badge/Method-PVD%20%2B%20Magic%20Matrix-purple.svg)
![Status](https://img.shields.io/badge/Status-Research_Prototype-orange.svg)

## 📖 Overview

**Secure-Stegano-PVD** is an advanced steganography tool designed to hide sensitive data inside digital images with high imperceptibility and military-grade security.

Unlike traditional LSB (Least Significant Bit) methods which are easily detected by statistical analysis, this tool utilizes **Pixel Value Differencing (PVD)** to adaptively embed data based on the image's texture. It hides more bits in "busy" edge areas where the human eye cannot detect changes, and fewer bits in smooth areas.

To prevent steganalysis, this system implements a novel **"Magic Matrix" Logic**—a cryptographically seeded random path generator that scatters the payload chaotically across the image pixels, making the data statistically indistinguishable from random noise.

---

## 🚀 Key Features

### 🛡️ 1. Magic Matrix Logic (Randomized Embedding)
Standard steganography fills pixels sequentially (left-to-right, top-to-bottom), leaving a predictable "trail" that steganalysis tools can detect.
* **Our Solution:** We generate a **pseudorandom coordinate matrix** seeded by a secure key.
* **Result:** The hidden message is scattered across the image in a chaotic pattern. Even if an attacker suspects hidden data, they cannot locate *where* the bits are without the specific seed.

### 🔒 2. Military-Grade Encryption
Before embedding, the payload undergoes a rigorous security pipeline:
* **Algorithm:** **ChaCha20** (a modern, high-speed stream cipher used by Google and Cloudflare).
* **Key Derivation:** **PBKDF2-HMAC-SHA256** with 100,000 iterations to prevent brute-force attacks.
* **Salt & Nonce:** Randomly generated for every session to ensure that encrypting the same message twice results in completely different ciphertexts.

### 🖼️ 3. Adaptive PVD Embedding
The tool analyzes the difference between pixel pairs ($d = |p_1 - p_2|$):
* **Smooth Areas (Low Difference):** Hides only 1-2 bits to preserve visual quality.
* **Edge Areas (High Difference):** Hides 3-5 bits where changes are invisible.
* **Result:** High embedding capacity with zero visual distortion.

### ⚡ 4. Smart Compression
* **LZ4 Compression:** The raw message is compressed before encryption, significantly increasing the amount of text that can be hidden inside a single image.

---

## 🛠️ Installation

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/SamXavii902/Secure-Stegano-PVD.git](https://github.com/SamXavii902/Secure-Stegano-PVD.git)
    cd Secure-Stegano-PVD
    ```

2.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

---

## 💻 Usage

### 1. Embedding a Secret Message
Open `Embed_Security.py` and configure your settings:
```python
IMAGE_PATH = "cover_image.png"
OUTPUT_PATH = "stego_image.png"
MESSAGE = "This is a top-secret message."
PASSWORD = "StrongPassword123"

```

Run the script:

```bash
python Embed_Security.py

```

*The tool will generate a `stego.png` file containing your encrypted, compressed, and scattered message.*

### 2. Extracting the Message

Open `Extract_security.py` and ensure the password matches:

```python
STEGO_IMAGE_PATH = "stego_image.png"
PASSWORD = "StrongPassword123"

```

Run the extraction:

```bash
python Extract_security.py

```

*The script will decrypt the "Magic Matrix" path, reassemble the bits, decrypt the payload, and display the original message.*

---

## ⚠️ Technical Constraints & Notes

1. **PNG Only:** This tool enforces `.png` output. **Do not convert the output to JPEG.** JPEG uses lossy compression which alters pixel values, destroying the delicate mathematical relationship needed to retrieve the hidden bits.
2. **Capacity:** The embedding capacity depends on the "texture" of the cover image. Busy images (cities, forests) can hold more data than smooth images (blue sky).

## 📄 License

This project is developed for **Educational and Research Purposes**.

```

```