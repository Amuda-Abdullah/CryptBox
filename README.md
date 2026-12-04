# CryptBox

CryptBox is a web-based file encryption and decryption application built with **Python, Flask, and the `cryptography` library**. It provides a browser interface for selecting files, encrypting them with AES-256, and decrypting them with the corresponding key.

The project was built by **Amuda Abdullah** as a practical cybersecurity and privacy-focused application.

> **Security notice:** This README describes the current implementation in this repository. The current version uses AES-256-CBC with PKCS7 padding. CBC does not authenticate ciphertext, so it cannot reliably detect all tampering. The application also sends file contents to the Flask backend for processing. Do not treat the current version as a production-ready tool for highly sensitive files. See [Security considerations](#security-considerations).

## Features

- Encrypt files using AES-256-CBC.
- Generate a fresh random 256-bit encryption key for each encryption operation.
- Generate a fresh 16-byte initialization vector (IV) for each encryption operation.
- Decrypt encrypted files using the original 64-character hexadecimal key.
- Select files using the browser file picker or drag and drop.
- Download encrypted and decrypted output from the browser.
- Return the encryption key and encrypted file data in a single JSON response.
- Process file contents in memory on the Flask backend; the application code does not intentionally save uploaded file contents to disk.

## Technology stack

- **Backend:** Python, Flask
- **Cryptography:** `cryptography` package
- **Encryption:** AES-256 in CBC mode with PKCS7 padding
- **Frontend:** HTML, JavaScript, Tailwind CSS CDN
- **Data transfer:** HTTP multipart form data and JSON responses

## How it works

### Encryption

1. Select a file in the browser.
2. Choose **Encrypt Mode** and start encryption.
3. The browser sends the selected file to `POST /api/encrypt`.
4. The Flask backend generates a random 32-byte key and a random 16-byte IV.
5. The backend encrypts the file contents using AES-256-CBC with PKCS7 padding.
6. The backend returns the key, output filename, and Base64-encoded encrypted data in one JSON response.
7. The browser displays the key and downloads the encrypted file with the `.encrypted` extension.

### Decryption

1. Select the `.encrypted` file.
2. Choose **Decrypt Mode**.
3. Enter the original 64-character hexadecimal key.
4. The browser sends the file and key to `POST /api/decrypt`.
5. The backend validates the key format, extracts the IV from the beginning of the encrypted data, and attempts decryption.
6. The browser downloads the decrypted file.

The encrypted file format is:

```text
16-byte IV || AES-CBC ciphertext
```

The IV is stored with the ciphertext because it is required for decryption. The key is not stored in the encrypted file; it is returned separately as a hexadecimal string.

## Project structure

```text
CryptBox/
├── app.py             # Flask application and encryption/decryption API
├── index.html         # Browser interface and client-side JavaScript
├── requirements.txt   # Python dependencies
├── lock.jpg           # Application icon
├── static/             # Static frontend assets
└── tailwind.config.js  # Tailwind configuration
```

## Getting started

### Prerequisites

- Python 3.9 or later
- pip

### 1. Clone the repository

```bash
git clone https://github.com/Amuda-Abdullah/CryptBox.git
cd CryptBox
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

The Flask development server runs at:

```text
http://localhost:5000
```

The current development entry point attempts to open the browser automatically. If it does not, open the local URL manually.

> The built-in Flask server and `debug=True` are for local development only. Use a properly configured production WSGI server and disable debug mode before any deployment.

## API reference

All endpoints are served by the Flask application.

### `POST /api/encrypt`

Encrypts an uploaded file.

**Request**

- Content type: `multipart/form-data`
- Form field: `file` — the file to encrypt

**Successful response — `200 OK`**

```json
{
  "status": "success",
  "key": "<64-character-hexadecimal-key>",
  "filename": "example.pdf.encrypted",
  "data": "<base64-encoded-encrypted-file>"
}
```

The `data` value contains the Base64 representation of the encrypted bytes, including the 16-byte IV prefix.

**Possible errors**

| Status | Meaning |
| --- | --- |
| `400` | No file was provided or the selected filename is empty |
| `500` | An unexpected server-side encryption error occurred |

### `POST /api/decrypt`

Decrypts an uploaded encrypted file.

**Request**

- Content type: `multipart/form-data`
- Form field: `file` — the encrypted file
- Form field: `key` — the 64-character hexadecimal encryption key

**Successful response — `200 OK`**

```json
{
  "status": "success",
  "filename": "example.pdf",
  "data": "<base64-encoded-decrypted-file>"
}
```

If the uploaded filename ends in `.encrypted`, that suffix is removed from the returned filename.

**Possible errors**

| Status | Meaning |
| --- | --- |
| `400` | Missing file or key, invalid key format/length, file too small, or decryption/padding failure |
| `500` | An unexpected server-side decryption error occurred |

## Key handling

The encryption key is generated using Python's `os.urandom(32)` and returned as a 64-character hexadecimal string.

**Keep the key safe.** Anyone with access to both the encrypted file and its key can attempt to recover the original file. Store the key separately from the encrypted file in a secure location. If the key is lost, the current application has no key-recovery mechanism.

## Security considerations

CryptBox is a learning and demonstration project. Review these limitations before using it with sensitive information:

1. **Files are sent to the backend.** The browser uploads file contents to the Flask server for encryption or decryption. The current implementation processes the contents in memory and does not intentionally persist them, but this is not the same as client-side-only encryption. Anyone operating or compromising the server may be able to access uploaded plaintext during processing.
2. **CBC does not provide authenticated encryption.** AES-CBC provides confidentiality but does not include an authentication tag to verify that encrypted data has not been modified. A future hardened version should use an authenticated-encryption construction such as AES-GCM, or correctly combine encryption with a message authentication code. See the [cryptography documentation on symmetric encryption](https://cryptography.io/en/stable/hazmat/primitives/symmetric-encryption/).
3. **Use HTTPS in deployment.** File contents and encryption keys are transferred between the browser and backend. Production deployments should use HTTPS.
4. **The development server is not for production.** The current entry point enables Flask debug mode. Disable it and use a production WSGI server before deployment.
5. **Add operational protections before production use.** A production version should enforce upload-size limits, apply rate limiting, avoid exposing internal exception details, and include security testing.

## Dependencies

The current pinned dependencies are:

```text
Flask==2.3.2
cryptography==41.0.2
```

Install them with:

```bash
pip install -r requirements.txt
```

## Future improvements

- Migrate the encryption format to AES-GCM for authenticated encryption.
- Move encryption and decryption to the browser if client-side-only processing is a product requirement.
- Add file-size limits and safer error handling.
- Add automated tests for encryption/decryption, invalid keys, corrupted files, and edge cases.
- Improve deployment configuration for production use.

## Author

**Amuda Abdullah**

- GitHub: [Amuda-Abdullah](https://github.com/Amuda-Abdullah)
- Portfolio: [my-portfolio-aa.vercel.app](https://my-portfolio-aa.vercel.app)

---

CryptBox is a personal software project focused on making file encryption easier to understand and use.
