# 🔐 SecureIoT — Cryptography-Based Secure Communication for IoT

<p align="center">
  <strong>Demonstrating secure data exchange and cryptographic protection in Internet of Things (IoT) environments.</strong>
</p>

<p align="center">
  <a href="https://nscsecureiot.vercel.app/">🌐 Live Demo</a> •
  <a href="https://github.com/nidhee21/Secure-IoT">📂 GitHub Repository</a>
</p>

---

## 📌 Overview

**SecureIoT** is a cryptography-focused IoT security demonstration project that illustrates how sensitive sensor data can be protected while moving from an IoT device to an authorized receiver.

IoT devices continuously generate environmental information such as temperature, humidity, and light intensity. If this information is transmitted without appropriate security mechanisms, it may be exposed to interception, modification, or unauthorized access.

SecureIoT demonstrates a hybrid cryptographic communication workflow combining the concepts of **asymmetric cryptography (RSA/ECC)** and **symmetric encryption (AES-256-GCM)**.

The project provides an interactive web-based environment where users can explore sensor-data collection, encryption, decryption, communication stages, common attack scenarios, and security monitoring.

## 🎯 Problem Statement

IoT devices often operate in distributed and resource-constrained environments, making secure communication an important requirement.

Unprotected IoT communication can be exposed to several security threats:

- **Eavesdropping:** Unauthorized parties intercept sensitive information.
- **Message Tampering:** Data is modified while being transmitted.
- **Unauthorized Device Access:** Untrusted devices attempt to communicate with the system.
- **Replay Attacks:** Previously captured messages are retransmitted to mislead the receiver.

SecureIoT explores how cryptographic techniques and security concepts can help address these challenges.

## 🎯 Project Objectives

1. Demonstrate the importance of secure communication in IoT environments.
2. Explore AES-256-GCM for encrypting and decrypting sensor data.
3. Understand the role of RSA/ECC in device authentication and secure key establishment.
4. Visualize the flow of information between an IoT device and a receiver.
5. Demonstrate common IoT communication attack scenarios.
6. Present security-related information through an interactive dashboard.

## ✨ Features

| Feature | Description |
|---|---|
| **Live Sensor Simulation** | Enter temperature, humidity, and light readings to simulate IoT sensor data collection. |
| **AES-256-GCM Encryption** | Uses the browser Web Crypto API to encrypt sensor payloads with AES-256-GCM. |
| **Data Decryption** | Demonstrates recovering the original sensor readings using the corresponding encryption key. |
| **Integrity Verification** | Demonstrates AES-GCM authentication-tag verification during decryption. |
| **Attack Simulation Lab** | Presents eavesdropping, message tampering, unauthorized-device, and replay-attack scenarios. |
| **Receiver / Decryption Interface** | Displays the encrypted packet and the recovered sensor information. |
| **System Architecture** | Provides an interactive walkthrough of the conceptual IoT communication architecture. |
| **Security Dashboard** | Displays simulation status, packet counters, and attack-related indicators. |
| **Interactive Event Logs** | Shows the stages and events occurring during the demonstration. |

## 🔐 Security Concepts

SecureIoT introduces the following cryptographic concepts:

| Technology / Concept | Purpose |
|---|---|
| **AES-256-GCM** | Symmetric authenticated encryption used to protect sensor payload confidentiality and integrity. |
| **RSA** | Asymmetric cryptography concept used in the proposed device authentication and key-establishment workflow. |
| **ECC** | Elliptic Curve Cryptography concept for public-key-based authentication and key establishment. |
| **Session Key** | A symmetric key used for encrypting and decrypting communication data. |
| **Initialization Vector (IV)** | A unique nonce-like value used by AES-GCM for an encryption operation. |
| **Authentication Tag** | Allows AES-GCM to detect modifications to encrypted data during decryption. |

### Hybrid Cryptographic Workflow

The project illustrates a hybrid security model:

1. Device identity verification is represented using RSA/ECC concepts.
2. A symmetric session-key establishment stage is demonstrated.
3. Sensor information is encrypted using AES-256-GCM.
4. The encrypted payload is represented as a packet travelling through an untrusted network.
5. The receiver decrypts the payload and checks the AES-GCM authentication tag.
6. The recovered sensor information is displayed on the dashboard.

**Implementation note:** AES-256-GCM encryption and decryption are implemented in the current browser-based demonstration. RSA/ECC authentication and key establishment, as well as the network and server stages, are currently represented through the simulation workflow rather than real cryptographic handshakes or network communication.

## 🏗️ System Architecture

The conceptual communication workflow is:

```text
        IoT Sensor
            |
            v
      IoT Device
            |
            v
   Device Authentication
       (RSA / ECC)
            |
            v
    Session Key Concept
            |
            v
    AES-256-GCM Encryption
            |
            v
     Encrypted Payload
            |
            v
      Communication
         Network
            |
            v
     Receiver / Server
            |
            v
   AES-GCM Decryption
            |
            v
    Integrity Verification
            |
            v
      Security Dashboard
```

The current implementation demonstrates this workflow inside a browser-based simulation. It does not yet connect to a physical ESP32 device or a separate backend server.

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| **HTML5** | Structures the web application and its interface. |
| **CSS3** | Provides styling, layouts, responsive design, and visual components. |
| **JavaScript** | Handles application logic, simulations, navigation, and dashboard updates. |
| **Web Crypto API** | Performs AES-256-GCM key generation, encryption, and decryption in the browser. |
| **Git & GitHub** | Source-code management and version control. |
| **Vercel** | Hosts the deployed web demonstration. |

## 📂 Project Structure

The current project uses a single-file implementation:

```text
Secure-IoT/
│
├── secureiot.html    # Complete web application
│                     # HTML structure
│                     # CSS styling
│                     # JavaScript functionality
│
└── README.md         # Project documentation
```

The HTML file contains the complete application, including its styling and JavaScript logic.

## 🚀 Getting Started

You can run the project locally without installing Node.js or additional packages.

### Prerequisites

- A modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
- Git (optional, for cloning the repository).

### 1. Clone the Repository

```bash
git clone https://github.com/nidhee21/Secure-IoT.git
```

### 2. Navigate to the Project Directory

```bash
cd Secure-IoT
```

### 3. Run the Application

Open `secureiot.html` directly in your web browser.

Alternatively, open the project folder in Visual Studio Code and use the Live Server extension.

**Note:** Web Crypto API functionality requires a secure context. Localhost and HTTPS are supported in modern browsers.

## 🧪 Exploring the Application

| Section | What You Can Explore |
|---|---|
| **Home** | Project introduction and communication workflow. |
| **Live Simulation** | Turn on the simulated IoT device and enter sensor readings. |
| **Attack Simulation** | Explore four illustrative IoT security attack scenarios. |
| **Receiver / Decryption** | View the encrypted payload and recover the original readings. |
| **Architecture** | Understand the components of the proposed secure communication system. |
| **Dashboard** | Monitor simulation events, packet counts, and security indicators. |

## 🔭 Future Enhancements

The following improvements are planned to move the demonstration towards a more complete IoT security implementation:

- Integrate a physical **ESP32 microcontroller**.
- Connect a **DHT temperature and humidity sensor** for real-time data acquisition.
- Implement actual RSA/ECC-based device authentication and secure session-key establishment.
- Establish real device-to-server communication over a network.
- Develop a backend receiver for secure packet processing.
- Implement robust replay protection using nonce tracking and persistent state.
- Introduce additional security monitoring and logging mechanisms.
- Expand the system with real-world IoT security testing.

## ⚠️ Current Scope and Limitations

SecureIoT is currently an educational, browser-based demonstration.

- Sensor readings are entered manually; physical sensor integration is not yet included.
- AES-256-GCM encryption and decryption operate within the browser simulation.
- RSA/ECC authentication and session-key establishment are represented as conceptual simulation stages.
- Packet transmission and receiver processing are simulated within the same browser application.
- Attack scenarios demonstrate security concepts; they are not real network penetration tests.
- The project should not be used as a production IoT security solution without a complete implementation, independent security review, and appropriate testing.

## 👥 Project Team

| Team Member | Contribution |
|---|---|
| **Nidhee Jadhav** | Project team Leader |
| **Manas Kolhe** | Project team member |
| **Bhagyesh Joshi** | Project team member |
| **Krish Patil** | Project team member |

## 🌐 Project Links

| Resource | Link |
|---|---|
| **Live Website** | https://nscsecureiot.vercel.app/ |
| **GitHub Repository** | https://github.com/nidhee21/Secure-IoT |

---

<p align="center">
  <strong>SecureIoT — Exploring Cryptography and Security in the Internet of Things.</strong>
</p>
