<div align="center">

# 📱 Teacher App — RSA Key Management & Certificate Signing

**Mobile App for Teachers in the Blockchain-Based Course Certificate Verification System**

*Mobile component of the Graduation Thesis — Binh Duong University (06/2024)*

[![React Native](https://img.shields.io/badge/React_Native-0.74.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-~51.0-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![Axios](https://img.shields.io/badge/Axios-1.7.2-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT_Bearer-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![YouTube](https://img.shields.io/badge/Demo-YouTube_Playlist-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>
  <a href="./README.md">Tiếng Việt</a> | <strong>English</strong>
</p>

</div>

---

## 🔗 Project Ecosystem (3 Repositories)

| Repository | Role |
| --- | --- |
| **[`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system)** | Web portal for certificate management, RBAC, QR & Merkle Proof verification *(contains the thesis `Tl_DATN_PhamVanMinh_19050026.docx` & slides)* |
| **[`educhain`](https://github.com/phamvanminh7531/educhain)** | P2P Blockchain Data Node storing the JSON ledger, validating transactions/blocks, computing Merkle Trees, and mining via Proof of Work (PoW) |
| **[`teacher-app`](https://github.com/phamvanminh7531/teacher-app)** *(this repo)* | Mobile app for teachers to download & hold their RSA `private_key` locally and scan batch QR codes to digitally sign certificates |

---

## 🎬 Video Demo

> 📺 **Full Playlist:** [E-Certificate Verification System Based on Blockchain Technology](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

[![E-Certificate Verification System Demo](https://img.youtube.com/vi/EFrTvl-E9Jk/hqdefault.jpg)](https://www.youtube.com/watch?v=EFrTvl-E9Jk)

**[▶ Watch the full system demo (8:54) on YouTube](https://www.youtube.com/watch?v=EFrTvl-E9Jk)**

---

## 📖 Overview & Role

Safeguarding the teacher's RSA signing key (`private_key`) is critical to preventing forged certificates. **Teacher App** separates key custody from the central web server:

1. **JWT Login** using the teacher's `user_code` and password.
2. **One-time Private Key Download:** After storing `private_key.pem` on the device (`AsyncStorage`), the app automatically calls the server API to **delete the server-side copy**.
3. **QR-Triggered Batch Signing:** The teacher opens a course certificate batch on [`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system) and scans its QR code (`cert_header_id`) to trigger RSA signing for every unsigned certificate and publish transactions to [`educhain`](https://github.com/phamvanminh7531/educhain).

<div align="center">
  <img src="docs/images/overall-model.png" alt="High-level system model" width="85%" />
  <p><em>End-to-end digital signing and verification workflow</em></p>
</div>

---

## 🔄 Sequence Flow

```mermaid
sequenceDiagram
    actor Teacher as Teacher
    participant App as Teacher App (Expo)
    participant Web as e-cert-management-system
    participant BC as EduChain Node (PoW)

    Teacher->>App: Enter user_code & password
    App->>Web: POST /api/token/
    Web-->>App: JWT access_token
    Teacher->>App: Tap "Tải mã khóa về điện thoại"
    App->>Web: GET /api/get-private-key/ (Bearer JWT)
    Web-->>App: private_key.pem
    App->>App: Save private_key in AsyncStorage
    App->>Web: DELETE /api/delete-private-key/ (Bearer JWT)
    Web-->>App: Server-side key deleted
    Teacher->>App: Tap "Ký duyệt chứng chỉ" & scan batch QR
    App->>Web: POST /api/sign-cert/{cert_header_id} (privateKey + JWT)
    Web->>Web: RSA sign (PKCS#1 v1.5 + SHA-256)
    Web->>BC: POST /node/transaction/
    BC-->>Web: 200 OK (stored in mempool for mining)
    Web-->>App: Signing succeeded
```

### Connected Web Signing View

<div align="center">
  <img src="docs/images/ui-teacher-sign.png" alt="Teacher batch signing view" width="80%" />
  <p><em>Course certificate batch after successful teacher digital signing</em></p>
</div>

---

## 🔌 Backend API Integration (`e-cert-management-system`)

Endpoints called by `screens/LoginScreen.js` and `screens/HomeScreen.js` via `API_BASE_URL` in [`config.js`](./config.js):

| Method | Endpoint | Auth | Purpose |
| :-: | --- | :-: | --- |
| `POST` | `/api/token/` | Public | Authenticate teacher and receive JWT `access` token |
| `GET` | `/api/get-private-key/` | Bearer JWT | Download the RSA `private_key.pem` to the device |
| `DELETE` | `/api/delete-private-key/` | Bearer JWT | Remove the server-side private key copy after download |
| `POST` | `/api/sign-cert/<cert_id>` | Bearer JWT | Trigger batch RSA signing for all unsigned certs in `cert_id` (60s timeout) |

---

## 🛠️ Tech Stack & Project Structure

### Tech Stack
- **Framework:** React Native `0.74.2`, Expo `~51.0.14`, React `18.2.0`
- **Navigation:** `@react-navigation/native`, `@react-navigation/stack`
- **Camera & QR:** `expo-barcode-scanner`, `expo-camera`, `react-native-permissions`
- **Storage & HTTP:** `@react-native-async-storage/async-storage`, `axios`

### Project Structure

```text
teacher-app/
├── App.js                         # Stack Navigator (Login → Home)
├── config.js                      # Backend API_BASE_URL configuration
├── app.json                       # Expo & camera permission settings
├── index.js                       # Entry point
├── hooks/
│   └── useCameraPermissions.js    # Camera / barcode permission hook
├── screens/
│   ├── LoginScreen.js             # JWT login screen (user_code / password)
│   └── HomeScreen.js              # Key download/deletion, QR scanner & batch signing
├── docs/images/                   # Architecture & UI references from the thesis
├── android/ & ios/                # Native project folders
└── package.json
```

---

## 🚀 Local Setup

### 1. Prerequisites
- Node.js (LTS), Yarn or npm.
- Physical device running **Expo Go** / Dev Client, or Android Studio / Xcode emulator.
- Running [`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system) backend reachable on the same LAN or cloud URL.

### 2. Install Dependencies

```bash
git clone https://github.com/phamvanminh7531/teacher-app.git
cd teacher-app

yarn install
# or: npm install
```

### 3. Configure the Backend URL
Edit [`config.js`](./config.js) to point `API_BASE_URL` at your backend server:

```javascript
export const API_BASE_URL = 'http://<YOUR_LAN_IP_OR_DOMAIN>:8000/api';
```

### 4. Run the App

```bash
# Start Expo Dev Client (matches package.json script)
npm start

# Or run directly on device / emulator
npm run android
npm run ios
npm run web
```

---

## ⚠️ Security Notes & Future Improvements

- For thesis demonstration purposes, `private_key` is stored in `AsyncStorage` and displayed on screen; in production, migrate to hardware-backed **`expo-secure-store`** (Keychain/Keystore), hide raw key material from the UI, and perform **client-side signing** on the device instead of transmitting the private key to the API.
- Adding biometric authentication (Face ID / Touch ID) before signing is recommended for production hardening.

---

<div align="center">
  Made with ❤️ by <strong>Pham Van Minh</strong> — Binh Duong University (2024)
</div>
