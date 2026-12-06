# File Encryption & Decryption Tool

A secure, privacy-focused web application for encrypting and decrypting files using **AES-256-GCM** authenticated encryption and **PBKDF2-HMAC-SHA256** key derivation.

## Features

- **AES-256-GCM Encryption** – Industry-standard authenticated encryption (confidentiality + integrity)
- **PBKDF2 Key Derivation** – 480,000 iterations with random salt
- **Modern Web UI** – Clean, responsive interface with drag-and-drop
- **Dashboard** – Track encryption/decryption activity
- **Local Processing** – Files processed securely; no permanent plaintext storage
- **Multiple File Types** – Images, documents, archives, media, and more
- **SQLite Logging** – Optional activity history (users, file_operations tables)

## Tech Stack

| Component              | Technology              |
|------------------------|-------------------------|
| Programming Language   | Python 3                |
| Frontend               | HTML, CSS, Bootstrap 5  |
| Backend                | Flask                   |
| Encryption Algorithm   | AES-256-GCM             |
| Key Derivation         | PBKDF2-HMAC-SHA256      |
| Cryptography Library   | Python `cryptography`   |
| Database               | SQLite                  |
| Database Integration   | Flask + sqlite3         |
| Development Environment| VS Code / any editor    |
| Version Control        | Git & GitHub            |

## Project Structure

```
file_encryption_tool/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── encryption_tool.db     # SQLite database (auto-created)
├── templates/
│   ├── index.html         # Main encrypt/decrypt UI
│   └── dashboard.html     # Activity dashboard
├── static/
│   ├── css/style.css      # Custom styles
│   └── js/app.js          # Frontend logic
├── uploads/               # Temporary uploads
├── encrypted/             # Encrypted output files
└── decrypted/             # Decrypted output files
```

## How to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the application
python app.py

# 3. Open in browser
# http://127.0.0.1:5000
# Dashboard: http://127.0.0.1:5000/dashboard
```

## Usage

### Encrypt a File
1. Select **Encrypt** mode
2. Drag & drop or browse for a file
3. Enter a strong password (min 8 characters)
4. Click **Encrypt File**
5. Download the `.enc` file

### Decrypt a File
1. Select **Decrypt** mode
2. Upload the encrypted `.enc` file
3. Enter the same password used during encryption
4. Click **Decrypt File**
5. Download the restored original file

## Security Details

- **AES-GCM** provides both confidentiality and authentication. Tampering with ciphertext is detected.
- **PBKDF2** converts the user password into a cryptographic key using a randomly generated 16-byte salt and 480,000 iterations.
- Encrypted file format: `salt (16 bytes) + nonce (12 bytes) + ciphertext + authentication tag`
- Wrong password or corrupted file → decryption fails safely with clear error.

## Database Schema

### users (optional multi-user support)
| Column         | Type         | Description          |
|----------------|--------------|----------------------|
| id             | INTEGER PK   | Primary key          |
| username       | VARCHAR(100) | Username             |
| email          | VARCHAR(150) | Email                |
| password_hash  | VARCHAR(255) | Hashed login password|
| created_at     | DATETIME     | Account creation     |

### file_operations
| Column            | Type         | Description                |
|-------------------|--------------|----------------------------|
| id                | INTEGER PK   | Primary key                |
| user_id           | INTEGER FK   | Reference to users         |
| original_filename | VARCHAR(255) | Original file name         |
| operation_type    | VARCHAR(20)  | encrypt / decrypt          |
| file_size         | INTEGER      | Size in bytes              |
| status            | VARCHAR(50)  | success / failed           |
| created_at        | DATETIME     | Timestamp                  |

## Objectives Covered

1. Understand fundamentals of cryptography
2. Implement AES-based file encryption
3. Derive secure keys from user passwords
4. Build a simple graphical / web-based interface
5. Maintain a log of encryption & decryption actions
6. Demonstrate separation of source file management

## License

Educational / Academic project use.
