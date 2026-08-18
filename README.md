# Symmetric Cryptography Tool

A modern, secure, and user-friendly desktop application for symmetric key encryption and decryption built with Python, PyCryptodome, and Tkinter.

The application utilizes **AES-GCM** (Galois/Counter Mode) to ensure both confidentiality and authenticity (authenticated encryption) for both plain text messages and files. It includes a user authentication system, flexible key management (raw hex or PBKDF2 passphrase derivation), a dark-mode GUI, real-time activity logging, and an interactive cryptographic workflow diagram.

---

## 📌 Features

- **Authenticated Encryption (AES-GCM)**: Supports 128-bit, 192-bit, and 256-bit symmetric encryption with 12-byte random nonces and 16-byte authentication tags.
- **Dual Key Management Options**:
  - **Hex Key**: Input custom hexadecimal keys or generate cryptographically secure random keys with a single click.
  - **Password Derivation (PBKDF2)**: Derive encryption keys from passphrases using PBKDF2 with SHA-256, custom/random salts, and configurable iterations (default: 100,000).
- **Text & File Encryption**:
  - **Message Mode**: Encrypt text into Base64 strings or decrypt Base64 ciphertexts with one-click clipboard copying.
  - **File Mode**: Securely encrypt and decrypt files of any format (documents, images, archives) directly on disk.
- **User Authentication & Database**: Built-in registration and login interface backed by SQLite (`users.db`) with SHA-256 password hashing.
- **Interactive Visual Workflow**: Embedded GUI Canvas diagram visually mapping out the symmetric encryption and decryption flow in real time.
- **Real-Time Activity Log**: Live execution logging with timestamped status updates.
- **Dark Mode UI**: Sleek, modern dark-themed interface built using Tkinter and `ttk`.

---

## 🧠 How It Works

### Cryptographic Workflow
Symmetric encryption uses the **same key** for both encryption and decryption.

```
+-----------------+      Encrypt      +-----------------+      Decrypt      +-----------------+
|  Original Text  | ----------------> |   Cipher Text   | ----------------> |  Original Text  |
+-----------------+                   +-----------------+                   +-----------------+
         ^                                     ^                                     ^
         |                                     |                                     |
         +--------------- [ Symmetric Key ] ---+-------------------------------------+
```

1. **Key Generation / Derivation**:
   - **Direct Hex**: A 128-bit (16B), 192-bit (24B), or 256-bit (32B) key is supplied directly or generated randomly via `Crypto.Random.get_random_bytes`.
   - **PBKDF2**: A passphrase is stretched into a key using PBKDF2-HMAC-SHA256 with a 16-byte salt and configurable iterations.
2. **Encryption Process**:
   - AES-GCM mode generates a unique 12-byte `nonce`.
   - The plaintext is encrypted and signed, producing the ciphertext and a 16-byte authentication `tag`.
   - The output format is `nonce (12B) + ciphertext + tag (16B)`, base64-encoded for text messages or written directly to output files.
3. **Decryption Process**:
   - The combined data is split back into `nonce`, `ciphertext`, and `tag`.
   - AES-GCM verifies the authentication tag against the key. If valid, the original data is recovered. If tampered with, decryption fails.

---

## 🛠️ Prerequisites & Installation

### Requirements
- **Python 3.8+**
- **PyCryptodome** (`pip install pycryptodome`)
- **Tkinter** (included with standard Python installations; on Ubuntu/Debian: `sudo apt install python3-tk`)

### Installation Steps

1. **Clone or Download the Repository**:
   ```bash
   git clone https://github.com/your-username/Symmetric-Cryptography-Tool.git
   cd Symmetric-Cryptography-Tool
   ```

2. **Install Dependencies**:
   ```bash
   pip install pycryptodome
   ```

3. **Run the Application**:
   ```bash
   python semmitic.py
   ```

---

## 🚀 How to Use

### 1. User Registration & Login
- Launch the application to display the initial **Login / Register** window.
- Click **Register**, enter your username and password, then submit.
- Switch to **Login**, enter your credentials, and click **Login** to access the main workspace.

### 2. Configure Key Settings
- **Key Mode**: Select either **Hex Key** or **Password (PBKDF2)**.
- **Key Size**: Select **128 bits**, **192 bits**, or **256 bits** (default: 256 bits).
- **Hex Key Mode**:
  - Click **Generate** to create a secure key, or type a hex string matching the key size.
- **Password Mode**:
  - Enter a passphrase.
  - Click **Gen Salt** to generate a 16-byte salt (hex).
  - Specify iterations (default: `100000`).

### 3. Encrypt & Decrypt Text
1. Open the **Message** tab.
2. Type or paste your plain text into **Input Text**.
3. Click **🔒 Encrypt**. The Base64 ciphertext appears in **Output Text**.
4. To decrypt: paste Base64 ciphertext into **Input Text** and click **🔓 Decrypt**.
5. Use **Copy Output** to easily copy the result.

### 4. Encrypt & Decrypt Files
1. Open the **File** tab.
2. Click **Browse** to select the **Input File**.
3. Click **Save As** to choose the location and filename for the **Output File**.
4. Click **🔒 Encrypt File** to encrypt or **🔓 Decrypt File** to restore the original file.

---

## 📂 Project Structure

```
.
├── semmitic.py         # Main GUI application code (Tkinter + PyCryptodome)
├── users.db            # SQLite database for storing registered users & password hashes
├── crypto_log.txt      # Activity log output file
├── README.md           # Project documentation
└── LICENSE             # Software license
```

---

## ⚠️ Security Notes & Best Practices

- **Never Share Private Keys or Passphrases**: The security of AES depends entirely on key secrecy.
- **Save Your Salt**: When using Password (PBKDF2) mode, you must keep the salt to reproduce the same key for decryption.
- **Authenticated Encryption**: AES-GCM protects against unauthorized modifications; corrupted or modified ciphertexts will automatically fail verification upon decryption.
