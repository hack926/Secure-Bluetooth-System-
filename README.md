# Secure Bluetooth Chat
### End-to-End Encrypted Peer-to-Peer Messaging over Bluetooth Low Energy

Secure Bluetooth Chat is a cross-platform messaging project built for the **Network Security – BSCY 5, Fall 2026** semester project. It provides private, peer-to-peer chat and file transfer between nearby devices over Bluetooth—without Wi-Fi, mobile data, a central server, or an internet connection.

The project includes a **Python desktop application** for Windows/Linux and a **Kotlin Android companion application**. The applications use a shared secure-communication protocol and can connect across supported desktop/mobile combinations.

> **Security note:** This is an academic project and has not been independently audited. Use it for demonstration and learning, not as a replacement for a professionally audited secure messaging product.

---

## Highlights

- **Offline, direct communication:** Device-to-device Bluetooth connection; no cloud or relay server.
- **End-to-end encryption:** AES-256-GCM authenticated encryption for application messages and file-transfer data.
- **Ephemeral key exchange:** X25519 key agreement with HKDF-SHA256 key derivation.
- **Peer verification:** Users compare a six-digit safety code to help detect man-in-the-middle attacks.
- **Replay and tamper detection:** Counters, GCM authentication tags, and fail-closed session handling.
- **Secure file transfer:** Explicit receiver approval, file-name sanitization, transfer size limits, and SHA-256 integrity verification.
- **Security Inspector:** Session/handshake visibility, packet metadata, logs, and exportable reports.
- **Desktop + Android:** Python desktop implementation and Android APK companion.
- **Privacy-conscious logging:** Protocol events and metadata are logged; chat contents and cryptographic keys are not intended to be logged.

---

## Project Components

| Component | Technology | Purpose |
|---|---|---|
| Desktop application | Python, CustomTkinter / Tkinter, PySide6 components as documented in project report | Desktop chat, connection management, monitoring and reports |
| Bluetooth transport | Bleak, BlueZ/BLE GATT, Windows WinRT GATT host; Linux host support via `bless` | BLE discovery, hosting and joining |
| Cryptographic layer | `cryptography`; X25519, HKDF-SHA256, AES-256-GCM, HMAC-SHA256, scrypt | Secure session establishment and encrypted records |
| Android companion | Kotlin, Jetpack Compose, BouncyCastle, Android BLE APIs | Android host/join, chat, file transfer and Security Inspector |
| File transfer | SHA-256, temporary/partial files, validation | Encrypted chunk transfer and integrity checking |
| Tests | Python `unittest` | Protocol, crypto, framing, chat and transfer test coverage |

The Android application is distributed separately as an APK in this project package. The Android source code is **not included** in the desktop source ZIP.

---

## Architecture Overview

```text
        Desktop app (Python)                     Android app (Kotlin)
  ┌────────────────────────────┐           ┌────────────────────────────┐
  │ GUI / Chat / Inspector    │           │ Compose UI / Chat /       │
  │                          │           │ Security Inspector         │
  ├────────────────────────────┤           ├────────────────────────────┤
  │ Session + Message Layer   │           │ Session + File Layer      │
  ├────────────────────────────┤           ├────────────────────────────┤
  │ Crypto + Frame Validation │           │ Crypto + Frame Validation  │
  ├────────────────────────────┤           ├────────────────────────────┤
  │ BLE GATT Client / Host   │           │ BLE GATT Client / Host    │
  └──────────────┬─────────────┘           └──────────────┬─────────────┘
                 └──────── Bluetooth Low Energy ───────────┘
```

One device hosts a BLE GATT service; the other discovers and joins it. The host accepts a single chat partner. The communication protocol is shared across the desktop and Android implementations.

### BLE GATT service

The desktop project defines a custom 128-bit BLE service with two characteristics:

| Characteristic | Direction | Purpose |
|---|---|---|
| RX | Joiner → Host | Write incoming protocol frames |
| TX | Host → Joiner | Read/notify outgoing frames |

Protocol data is framed and split into BLE-sized chunks for transmission and reassembled by the receiver.

---

## Security Design

The Bluetooth radio is treated as an untrusted transport. The application security layer protects chat and file-transfer data independently of Bluetooth pairing.

| Security control | Implementation |
|---|---|
| Key exchange | Fresh ephemeral X25519 key pairs per connection |
| Key derivation | HKDF-SHA256 bound to the handshake transcript |
| Data encryption | AES-256-GCM authenticated encryption |
| Nonces | 96-bit nonce constructed from a 64-bit packet counter |
| Directional keys | Separate keys for each traffic direction |
| Key confirmation | HMAC-SHA256 proofs exchanged before application data |
| Peer authentication aid | User-comparison six-digit safety code |
| Optional passphrase | scrypt-derived secret incorporated into session key derivation |
| Replay defense | Strictly increasing counters; stale/duplicate records rejected |
| Tamper detection | GCM tag verification; invalid records cause session failure |
| Frame validation | Type, length and protocol-state checks; malformed frames rejected |
| File protection | Receiver consent, sanitized filenames, size limit, SHA-256 verification |
| Privacy | No message-content or key logging; message storage disabled by default |
| Fail-closed behavior | Security/authentication failures close the session and discard session keys |

### Handshake at a glance

1. Both endpoints generate fresh ephemeral X25519 key pairs and exchange HELLO values.
2. The shared secret and handshake transcript are processed through HKDF-SHA256 (with optional passphrase material).
3. Each endpoint proves key possession with HMAC-SHA256 key-confirmation messages.
4. Both users compare the displayed six-digit safety code.
5. If the verification is successful, encrypted chat/file-transfer records can begin; a mismatch or authentication failure aborts the session.

### Protocol record types

The documented frame types include:

- `HELLO` — handshake initiation data
- `CONFIRM` — key-confirmation proof
- `ABORT` — handshake/session abort
- `DATA` — encrypted application data

Frames use a length/type/body structure. The project documentation specifies a **256 KB frame limit** and rejects malformed or out-of-state frames.

---

## File Transfer

Files are sent through the encrypted session, not as plaintext Bluetooth application payloads.

- The receiver must **Accept** or **Decline** an incoming file.
- The documented maximum file size is **200 MB**.
- Incoming file names are sanitized to prevent unsafe paths.
- Transfer data is processed as chunks.
- The receiver verifies the complete file using **SHA-256** before finalizing it.
- Partial files are removed when a transfer fails or is cancelled.

Desktop default download locations:

- **Windows:** `%USERPROFILE%\Downloads\SecureBluetoothChat\`
- **Linux:** `~/Downloads/SecureBluetoothChat/`

If a Downloads directory is unavailable, the app may use a fallback directory as described in the desktop README.

---

## Security Monitoring & Reports

The Security Inspector provides security-oriented observability without exposing chat content in logs.

Reported/monitored information includes:

- Handshake and session events
- Packet direction, type and counter
- Nonce and packet-size metadata
#NAME?
- GCM authentication result
- Accepted and rejected frame outcomes
#NAME?
- Session report and packet-log exports (CSV and PDF/HTML, as supported by the application)

Monitoring is intended to support troubleshooting, attack-test demonstrations and post-session review.

---

## Threat Model

The project considers attackers who may be within Bluetooth range and able to sniff, inject, tamper with, jam, replay, or relay radio traffic; attackers with brief physical access to an unlocked endpoint; and malicious chat partners.

| Threat | Principal control |
|---|---|
| Eavesdropping | End-to-end AES-256-GCM encryption |
| Man-in-the-middle / relay | Transcript-bound key derivation, key confirmation, safety-code comparison |
| Packet modification | Authenticated encryption and fail-closed handling |
| Replay / reordering | Strict counter validation |
| Fake devices | Service discovery plus cryptographic peer verification |
| Malicious file/path input | Receiver approval, name sanitization, size and hash checks |
| Passphrase guessing | Optional scrypt-based passphrase processing |
| Device theft / endpoint compromise | App privacy controls; residual endpoint risk remains |
| Denial of service / radio jamming | Detection and connection failure handling; cannot eliminate radio-layer DoS |
| Metadata leakage | Limited advertising and encrypted content; Bluetooth presence/timing can still be observed |

**Limitations:** Endpoint malware, screen capture, physical compromise, radio jamming, device tracking/presence, and future quantum threats are not fully solved by this application. Safety-code verification depends on users actually comparing the codes.

---

## Desktop Installation & Usage

### Requirements

- Windows 10/11 or a modern Linux distribution
- Python **3.10+**
- Bluetooth adapter with Bluetooth Low Energy support
- BLE peripheral/advertising capability for hosting
- Linux: BlueZ and Python Tk support; BLE hosting support depends on adapter and BlueZ

### Windows

```powershell
# From the SecureBluetoothChat project directory
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

### Linux (Debian / Ubuntu / Mint)

```bash
sudo apt update
sudo apt install python3 python3-venv python3-tk bluez
sudo systemctl enable --now bluetooth

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

For Linux BLE hosting, the project uses `bless`. Bluetooth host capability and permissions vary by distribution and adapter.

### Optional desktop launch modes

```bash
python main.py --demo
python main.py --theme dark
python main.py --debug
```

- `--demo` launches a simulated peer/demo mode (no physical Bluetooth connection required).
- `--theme dark` selects the dark theme; `light` and `system` are also documented options.
- `--debug` enables detailed diagnostic logging, without intentionally logging message contents.

### Connecting two devices

1. Launch the app on both endpoints and enable Bluetooth.
2. Choose **Host a chat** on one device and start hosting.
3. On the second device, choose **Join a chat** and scan for the project’s BLE chat service.
4. Select the correct host and connect.
5. Both users compare their displayed safety codes in person or through a trusted out-of-band channel.
6. Only continue with sensitive communication if the codes match.
7. Chat or transfer files. The receiver must approve file offers.

Bluetooth pairing is optional defense-in-depth; the application-level encryption is designed to remain active regardless of pairing.

---

## Android APK

An Android companion APK is provided separately:

**`SecureBluetoothChatAndroid.apk`**

To install for a project demo:

1. Transfer the APK to an Android phone.
2. Open the APK and allow installation from the source when Android prompts.
3. Install and launch the application.
4. Grant Bluetooth permissions requested by the app (and any relevant nearby-device permissions on the Android version).
5. Use Host or Join, connect to the desktop/phone peer, and verify the safety code.

> Android permission prompts and Bluetooth behavior vary by Android release and device manufacturer.

---

## Project Structure (Desktop Source)

```text
SecureBluetoothChat/
├── main.py
├── requirements.txt
├── bluetooth/
│   ├── discovery.py
│   ├── connection.py
│   ├── windows_host.py
│   └── security.py
├── chat/
│   ├── message_handler.py
│   └── file_transfer.py
├── gui/
│   ├── connection_screen.py
│   ├── chat_screen.py
│   └── styles.py
├── utils/
│   └── helpers.py
└── tests/
    ├── test_core.py
    └── test_windows_host.py
```

| File / directory | Responsibility |
|---|---|
| `main.py` | Application entry point, UI controller, demo mode and async/UI integration |
| `bluetooth/discovery.py` | Bluetooth discovery and device selection |
| `bluetooth/connection.py` | BLE transport, host/client handling and frame transport |
| `bluetooth/windows_host.py` | Windows native BLE GATT hosting |
| `bluetooth/security.py` | Handshake, key derivation, key confirmation and encrypted channel |
| `chat/message_handler.py` | Session orchestration, chat messages, receipts and heartbeat |
| `chat/file_transfer.py` | Secure file transfer workflow and integrity verification |
| `gui/` | Screens, UI components and visual styling |
| `utils/helpers.py` | Thread/async helpers, UI dispatch and utility functions |
| `tests/` | Automated protocol and transport-related tests |

---

## Running Tests

Run the desktop test suite from the project directory:

```bash
python -m unittest discover -s tests -v
```

Tests are designed to exercise core functionality without requiring a live Bluetooth link, including:

- Cryptographic handshake and safety-code agreement
#NAME?
- Optional passphrase matching/mismatch
- Packet tamper detection
- Replay rejection
- Padding behavior
- Frame chunking/reassembly
#NAME?
- Chat round-trip and delivery receipts
- File transfer and checksum validation
- File rejection/cancellation paths

The Windows-host test file is also included; platform-specific execution requirements may apply.

---

## Known Constraints & Security Considerations

- Bluetooth radio availability, range, driver behavior, BLE advertising/peripheral support, and operating-system permission policies affect connectivity.
- A host supports a single chat partner in the documented design.
- BLE performance depends on adapter, connection parameters, MTU, interference, and distance; BLE is best suited to smaller transfers.
- The safety code is a user-verification mechanism. **Users must compare it** to get its intended MITM-detection benefit.
- Application encryption cannot protect a compromised endpoint or prevent all traffic-analysis and denial-of-service attacks.
- The protocol and application have not been independently security audited.

---

## Project Report

This repository is associated with the **Secure Bluetooth Chat – Network Security Semester Project** report, covering network analysis, security requirements, architecture, risk assessment, implementation, testing/evaluation, incident response, recovery and demonstration planning.

---

## Team

**Network Security – BSCY 5, Fall 2026**

- **Hamza Tariq** — Network/security analysis, policy, protocol and transport implementation, GUI work, incident response and documentation
- **Faizan Mughal** — Threat/risk assessment, secure session and file-transfer features, Security Inspector, attack/interoperability and device testing

Course instructor: **Mr. Yawar Abbas**

---

## Disclaimer

This software is provided for academic and demonstration purposes. No guarantee is made that it is suitable for protecting sensitive, high-value, or mission-critical information. The cryptographic primitives are standard libraries, but the application protocol and implementation require independent review and security testing before real-world security reliance.
<img width="109" height="10151" alt="image" src="https://github.com/user-attachments/assets/4c1694eb-498b-4743-91c5-40935c532907" />
