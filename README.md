<div align="center">

# 🔐 LSB Image Steganography in C

**Hide and extract secret text files inside 24-bit BMP images using Least Significant Bit (LSB) manipulation in C.**

[![Language: C](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)]()
[![Build: Make](https://img.shields.io/badge/Build-Makefile-brightgreen.svg)]()
[![Format: BMP](https://img.shields.io/badge/Cover%20Media-24--bit%20BMP-orange.svg)]()

[Overview](#-overview) • [Features](#-features) • [How It Works](#-how-it-works) • [Project Structure](#-project-structure) • [Build & Compilation](#-build--compilation) • [Usage](#-usage)

</div>

---

## 📖 Overview

This project implements **Least Significant Bit (LSB) Steganography** in C to conceal a secret text file (`secret.txt`) inside an uncompressed 24-bit Bitmap image (`beautiful.bmp`), producing an identical-looking stego-image (`stego.bmp`), and accurately recovering the hidden payload back into `output.txt`.

Unlike encryption—which scrambles data to make it unreadable—steganography hides the very existence of the secret communication inside innocuous cover media.

---

## ✨ Features

- **🖼️ Lossless BMP Embedding:** Reads and preserves the 54-byte BMP header intact while modifying only raw RGB pixel bytes.
- **🔑 Magic String Verification:** Embeds a signature magic string (e.g., `#*`) to verify whether an image contains hidden data before decoding.
- **📦 File Extension & Size Metadata:** Encodes the secret file's extension (`.txt`) and exact byte size so the decoder reconstructs the output file cleanly without trailing garbage bytes.
- **📏 Capacity Validation:** Checks that the cover image has enough pixel bytes to store the magic string, extension, file size, and payload data before encoding.
- **⚡ Fast Native Execution:** Written in standard C with modular header separation (`encode.h`, `decode.h`, `common.h`, `types.h`) and automated compilation via `Makefile`.

---

## 🧠 How It Works

### Encoding (`-e`)
1. **Header Copy:** Copies the first **54 bytes** (BMP file & DIB header) directly from `beautiful.bmp` to `stego.bmp`.
2. **Capacity Check:** Verifies that `image_capacity >= (magic_string + ext_size + ext + file_size + secret_data) * 8`.
3. **Bit-Level Substitution:** Converts each byte of metadata and secret text into 8 individual bits and embeds 1 bit into the **Least Significant Bit (LSB)** of each consecutive RGB byte in the image data.
4. **Remaining Data Copy:** Copies all remaining unmodified pixel bytes from the source BMP to `stego.bmp`.

### Decoding (`-d`)
1. **Header Skip:** Seeks past the 54-byte BMP header in `stego.bmp`.
2. **Magic String Check:** Extracts the LSBs to reconstruct the magic string and confirms the file is a valid stego-image.
3. **Metadata Reconstruction:** Reads the secret file extension length, file extension (`.txt`), and exact payload size.
4. **Payload Extraction:** Extracts the exact number of payload bits, reassembles them into bytes, and writes the recovered message to `output.txt`.

---

## 📂 Project Structure

```text
Steganography2/
├── Makefile          # Build configuration to compile the `stego` binary
├── common.h          # Shared constants (e.g., MAGIC_STRING)
├── types.h           # Custom typedefs, enums (Status, OperationType), and constants
├── encode.h          # Structure definitions and function prototypes for encoding
├── encode.c          # Implementation of LSB encoding logic
├── decode.h          # Structure definitions and function prototypes for decoding
├── decode.c          # Implementation of LSB decoding logic
├── test_encode.c     # Main entry point & CLI argument parser (-e / -d)
├── beautiful.bmp     # Sample 24-bit cover BMP image (~2.35 MB)
├── secret.txt        # Sample secret text file to embed
├── stego.bmp         # Generated output image containing hidden data
└── output.txt        # Extracted secret text file produced after decoding
