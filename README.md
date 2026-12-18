# CSE447: Cryptography and Cryptanalysis — Lab Tasks

Lab work for **CSE447 (Cryptography and Cryptanalysis)** at BRAC University.
Each lab is a Jupyter notebook written for Google Colab. Click the "Open In Colab" badge at the top of any notebook to run it.

## Labs

| Lab | Topic | What's covered |
|-----|-------|----------------|
| [Lab 1](Lab_1_Caesar_Cipher__Substitution_Cipher.ipynb) | Caesar & Substitution Cipher | Shift cipher encryption/decryption, brute-force key search, letter-frequency analysis to break a monoalphabetic substitution cipher |
| [Lab 2](Lab_2_DES.ipynb) | DES | Padding, DES encryption/decryption in ECB mode, Double DES, pattern repetition in ECB ciphertext |
| [Lab 3](Lab_3_AES.ipynb) | AES & Modes of Operation | AES in ECB, CBC and OFB modes; encrypting a BMP image to compare ECB vs CBC; how a corrupted ciphertext byte affects each mode |
| [Lab 4](Lab_4_CBC_MAC_A5_1.ipynb) | CBC-MAC & A5/1 | CMAC with TripleDES and signature verification; A5/1 stream cipher (LFSRs with majority clocking) for keystream generation and encryption |
| [Lab 5](Lab_5_Hashing.ipynb) | Hashing | MD5, SHA-1, SHA-256 and SHA-512 digests; hashing a file; dictionary attack on password hashes |
| [Lab 6](Lab_6_RSA.ipynb) | RSA | 128-bit prime generation, computing n and φ(n), the private key d, then encryption and decryption |
| [Lab 8](Lab_8_ECC.ipynb) | Elliptic Curve Cryptography | Point addition and doubling, double-and-add scalar multiplication, ECC Diffie–Hellman key exchange on y² = x³ − 2x + 2 (mod 23) |

## Requirements

- Python 3
- [`pycryptodome`](https://pypi.org/project/pycryptodome/) for DES and AES
- [`cryptography`](https://pypi.org/project/cryptography/) for CMAC
- `sympy` for prime generation
- `matplotlib` for frequency charts
- `Pillow` for viewing images

```bash
pip install pycryptodome cryptography sympy matplotlib pillow
```

## Notes

- Some notebooks use Colab-only features such as `google.colab.files.upload()`, and paths like `/content/passlist.txt`. To run them locally, change these to local file paths.
- Lab 3 needs a `.bmp` image, and Lab 5 needs a `passlist.txt` wordlist. Neither file is in this repo.
- This code is for learning only and is not meant for real security use.
