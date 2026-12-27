<div align="center">

# 📱 Teacher App — Quản lý Khóa RSA & Ký duyệt Chứng chỉ

**Ứng dụng di động dành cho giảng viên trong hệ thống xác thực chứng chỉ môn học bằng Blockchain**

*Thành phần Mobile App của Đồ án tốt nghiệp — Trường Đại học Bình Dương (06/2024)*

[![React Native](https://img.shields.io/badge/React_Native-0.74.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-~51.0-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![Axios](https://img.shields.io/badge/Axios-1.7.2-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT_Bearer-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![YouTube](https://img.shields.io/badge/Demo-YouTube_Playlist-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>
  <strong>Tiếng Việt</strong> | <a href="./README.en.md">English</a>
</p>

</div>

---

## 🔗 Hệ sinh thái dự án (3 Repositories)

| Repository | Vai trò |
| --- | --- |
| **[`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system)** | Cổng Web quản lý chứng chỉ, phân quyền Admin/Giảng viên/Sinh viên, xác minh QR & Merkle Proof *(chứa tiểu luận `Tl_DATN_PhamVanMinh_19050026.docx` & slide)* |
| **[`educhain`](https://github.com/phamvanminh7531/educhain)** | Blockchain Data Node chạy trong mạng ngang hàng (P2P), lưu trữ sổ cái JSON, xác thực giao dịch/block, băm Merkle Tree & khai thác Proof of Work (PoW) |
| **[`teacher-app`](https://github.com/phamvanminh7531/teacher-app)** *(repo hiện tại)* | Ứng dụng di động dành cho giảng viên để tải & bảo quản khóa riêng RSA (`private_key`) trên thiết bị cá nhân, quét QR ký duyệt hàng loạt chứng chỉ môn học |

---

## 🎬 Video Demo

> 📺 **Playlist tổng hợp:** [E-Certificate Verification System Based on Blockchain Technology](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

[![Demo hệ thống quản lý chứng chỉ môn học sử dụng công nghệ Blockchain](https://img.youtube.com/vi/EFrTvl-E9Jk/hqdefault.jpg)](https://www.youtube.com/watch?v=EFrTvl-E9Jk)

**[▶ Xem video demo hệ thống hoàn chỉnh (8:54) trên YouTube](https://www.youtube.com/watch?v=EFrTvl-E9Jk)**

---

## 📖 Giới thiệu & Vai trò

Trong kiến trúc xác thực chứng chỉ bằng chữ ký số RSA, việc giữ khóa riêng (`private_key`) an toàn là yếu tố then chốt. **Teacher App** được phát triển nhằm tách quyền quản lý khóa ký số ra khỏi máy chủ Web:

1. **Đăng nhập JWT** bằng mã giảng viên (`user_code`) và mật khẩu được cấp.
2. **Tải khóa riêng về điện thoại (1 lần duy nhất):** Sau khi tải `private_key.pem` về lưu trữ cục bộ (`AsyncStorage`), ứng dụng tự động gọi API **xóa bản sao khóa riêng trên máy chủ**.
3. **Quét mã QR ký duyệt hàng loạt:** Giảng viên mở giao diện chi tiết danh sách chứng chỉ trên Web ([`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system)), sau đó dùng camera của ứng dụng quét mã QR chứa `cert_header_id` để gửi yêu cầu ký số RSA toàn bộ chứng chỉ chưa ký và ghi nhận giao dịch vào mạng [`educhain`](https://github.com/phamvanminh7531/educhain).

<div align="center">
  <img src="docs/images/overall-model.png" alt="Mô hình tổng quát đề tài" width="85%" />
  <p><em>Mô hình tổng quát luồng ký số và xác thực chứng chỉ của toàn hệ thống</em></p>
</div>

---

## 🔄 Luồng hoạt động chi tiết

```mermaid
sequenceDiagram
    actor GV as Giảng viên
    participant App as Teacher App (Expo)
    participant Web as e-cert-management-system
    participant BC as EduChain Node (PoW)

    GV->>App: Nhập user_code & password
    App->>Web: POST /api/token/
    Web-->>App: JWT access_token
    GV->>App: Nhấn "Tải mã khóa về điện thoại"
    App->>Web: GET /api/get-private-key/ (Bearer JWT)
    Web-->>App: private_key.pem
    App->>App: Lưu private_key vào AsyncStorage
    App->>Web: DELETE /api/delete-private-key/ (Bearer JWT)
    Web-->>App: Đã xóa khóa riêng trên server
    GV->>App: Nhấn "Ký duyệt chứng chỉ" & quét mã QR môn học
    App->>Web: POST /api/sign-cert/{cert_header_id} (privateKey + JWT)
    Web->>Web: Ký số RSA (PKCS#1 v1.5 + SHA-256)
    Web->>BC: POST /node/transaction/
    BC-->>Web: 200 OK (lưu vào mempool, chờ mine block)
    Web-->>App: Ký chứng chỉ thành công
```

### Giao diện Web liên kết khi giảng viên ký duyệt

<div align="center">
  <img src="docs/images/ui-teacher-sign.png" alt="Trang giảng viên ký duyệt chứng chỉ" width="80%" />
  <p><em>Danh sách chứng chỉ sau khi giảng viên ký duyệt thành công trên hệ thống</em></p>
</div>

---

## 🔌 API Tích hợp (`e-cert-management-system`)

Các endpoint được gọi từ `screens/LoginScreen.js` và `screens/HomeScreen.js` dựa trên `API_BASE_URL` trong [`config.js`](./config.js):

| Phương thức | Endpoint | Auth | Mục đích |
| :-: | --- | :-: | --- |
| `POST` | `/api/token/` | Public | Xác thực giảng viên và lấy JWT `access` token |
| `GET` | `/api/get-private-key/` | Bearer JWT | Tải khóa riêng RSA (`.pem`) về thiết bị |
| `DELETE` | `/api/delete-private-key/` | Bearer JWT | Xóa file khóa riêng trên máy chủ sau khi đã tải về máy |
| `POST` | `/api/sign-cert/<cert_id>` | Bearer JWT | Gửi yêu cầu ký số toàn bộ chứng chỉ chưa ký trong đợt `cert_id` (timeout 60s) |

---

## 🛠️ Công nghệ & Cấu trúc thư mục

### Công nghệ chính
- **Framework:** React Native `0.74.2`, Expo `~51.0.14`, React `18.2.0`
- **Điều hướng:** `@react-navigation/native`, `@react-navigation/stack`
- **Quét mã QR & Camera:** `expo-barcode-scanner`, `expo-camera`, `react-native-permissions`
- **Lưu trữ & Mạng:** `@react-native-async-storage/async-storage`, `axios`

### Cấu trúc thư mục

```text
teacher-app/
├── App.js                         # Cấu hình Stack Navigator (Login → Home)
├── config.js                      # Khai báo API_BASE_URL kết nối backend
├── app.json                       # Cấu hình Expo & quyền truy cập camera
├── index.js                       # Entry point
├── hooks/
│   └── useCameraPermissions.js    # Hook xin quyền camera/quét mã vạch
├── screens/
│   ├── LoginScreen.js             # Màn hình đăng nhập bằng user_code / mật khẩu
│   └── HomeScreen.js              # Tải/xóa private key, quét QR & ký duyệt chứng chỉ
├── docs/images/                   # Sơ đồ & ảnh minh họa từ tiểu luận tốt nghiệp
├── android/ & ios/                # Cấu hình native project
└── package.json
```

---

## 🚀 Hướng dẫn cài đặt & chạy Local

### 1. Yêu cầu
- Node.js (LTS), Yarn hoặc npm.
- Điện thoại có cài **Expo Go** hoặc trình giả lập Android Studio / Xcode.
- Backend [`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system) đang chạy cùng mạng LAN (hoặc đã triển khai trên server/cloud).

### 2. Cài đặt dependencies

```bash
git clone https://github.com/phamvanminh7531/teacher-app.git
cd teacher-app

yarn install
# hoặc: npm install
```

### 3. Cấu hình địa chỉ API
Mở [`config.js`](./config.js) và cập nhật `API_BASE_URL` trỏ đến backend của bạn (thay IP LAN khi chạy trên điện thoại thật):

```javascript
export const API_BASE_URL = 'http://<IP_LAN_HOAC_DOMAIN>:8000/api';
```

### 4. Khởi chạy ứng dụng

```bash
# Chạy với Expo Dev Client (theo script package.json)
npm start

# Hoặc build chạy trực tiếp trên thiết bị/máy ảo
npm run android
npm run ios
npm run web
```

---

## ⚠️ Lưu ý bảo mật & Hướng phát triển

- Ở bản demo đồ án, `private_key` đang lưu trong `AsyncStorage` và được hiển thị ra màn hình để minh họa quá trình hoạt động; khi đưa vào môi trường thực tế nên chuyển sang **`expo-secure-store`** (Keychain/Keystore), ẩn nội dung private key trên UI và thực hiện ký số trực tiếp tại thiết bị (client-side signing) thay vì gửi private key lên API backend.
- Có thể nâng cấp xác thực sinh trắc học (FaceID/TouchID) trước khi mở khóa thao tác ký duyệt.

---

<div align="center">
  Made with ❤️ by <strong>Phạm Văn Minh</strong> — Trường Đại học Bình Dương (2024)
</div>
