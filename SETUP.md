# 📖 Hướng dẫn cài đặt chi tiết

## 🔧 Yêu cầu hệ thống

Trước khi bắt đầu, hãy đảm bảo máy tính của bạn đã cài đặt:

- **Node.js** phiên bản 14 trở lên ([Tải về](https://nodejs.org/))
- **MySQL** phiên bản 5.7 trở lên ([Tải về](https://dev.mysql.com/downloads/mysql/))
- **npm** hoặc **yarn** (đi kèm với Node.js)
- **Git** ([Tải về](https://git-scm.com/downloads))
- **Expo CLI** (cho mobile app): `npm install -g expo-cli`

---

## 📥 Bước 1: Clone dự án

```bash
git clone https://github.com/Damnga/QL_KTX.git
cd QL_KTX
```

---

## 🗄️ Bước 2: Cài đặt Database

### 2.1. Tạo Database

Mở MySQL Workbench hoặc command line và chạy lệnh:

```sql
CREATE DATABASE quanly_ktx CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2.2. Import dữ liệu mẫu (nếu có)

Nếu có file `database.sql`, import vào database:

```bash
mysql -u root -p quanly_ktx < database.sql
```

Hoặc sử dụng MySQL Workbench:
1. Mở MySQL Workbench
2. Chọn **Server** → **Data Import**
3. Chọn file SQL và import

### 2.3. Cấu hình kết nối Database

Mở file `server/config/database.js` và cập nhật thông tin:

```javascript
{
  host: "localhost",
  user: "root",
  password: "your_password", // Mật khẩu MySQL của bạn
  database: "quanly_ktx"
}
```

---

## 🔙 Bước 3: Cài đặt Backend (Server)

```bash
cd server
npm install
```

### 3.1. Cấu hình biến môi trường

Tạo file `.env` từ file mẫu:

```bash
cp .env.example .env
```

Sau đó mở file `.env` và cập nhật các giá trị:

```env
# Database
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=quanly_ktx

# Server
PORT=3000

# JWT
JWT_SECRET=your-random-secret-key-here

# Optional: OpenAI, Twilio, Email (nếu cần)
```

### 3.2. Chạy Server

```bash
npm start
```

Server sẽ chạy tại `http://localhost:3000`

---

## 💻 Bước 4: Cài đặt Frontend Web (Client)

Mở terminal mới:

```bash
cd client
npm install
```

### 4.1. Cấu hình API URL (nếu cần)

Kiểm tra file cấu hình API trong `src/` để đảm bảo URL backend đúng:

```javascript
const API_URL = "http://localhost:3000/api";
```

### 4.2. Chạy Web App

```bash
npm start
# hoặc
npm run dev
```

Web app sẽ chạy tại `http://localhost:5173`

---

## 📱 Bước 5: Cài đặt Mobile App

Mở terminal mới:

```bash
cd client_mobile
npm install
```

### 5.1. Cấu hình API URL

Cập nhật URL API trong file cấu hình mobile (thường ở `src/config/` hoặc `App.js`):

```javascript
const API_URL = "http://your-local-ip:3000/api"; // Thay your-local-ip bằng IP máy bạn
```

**Lưu ý**: Để test trên điện thoại thật, cần sử dụng IP local của máy (vd: `192.168.1.100`) thay vì `localhost`.

### 5.2. Chạy Mobile App

```bash
npx expo start
```

Sau đó:
- **Android**: Scan QR code bằng app Expo Go
- **iOS**: Scan QR code bằng Camera app (sẽ mở trong Expo Go)
- **Emulator**: Nhấn `a` cho Android hoặc `i` cho iOS

---

## 🧪 Bước 6: Đăng nhập hệ thống

### Tài khoản mẫu:

#### Admin (Web):
- Email: `admin@gmail.com`
- Mật khẩu: `1`

#### Sinh viên (Mobile):
- Email: `nga2@gmail.com`
- Mật khẩu: `1`

---

## ⚠️ Xử lý lỗi thường gặp

### Lỗi 1: "Cannot connect to MySQL"
**Giải pháp**: 
- Kiểm tra MySQL đã chạy chưa
- Kiểm tra username/password trong `config/database.js`
- Đảm bảo database `quanly_ktx` đã được tạo

### Lỗi 2: "Port 3000 already in use"
**Giải pháp**:
- Thay đổi port trong file `.env`: `PORT=3001`
- Hoặc kill process đang dùng port 3000:
  ```bash
  # Windows
  netstat -ano | findstr :3000
  taskkill /PID <PID> /F
  
  # Mac/Linux
  lsof -ti:3000 | xargs kill
  ```

### Lỗi 3: "Module not found"
**Giải pháp**:
```bash
# Xóa node_modules và cài lại
rm -rf node_modules package-lock.json
npm install
```

### Lỗi 4: Mobile app không kết nối được API
**Giải pháp**:
- Đảm bảo điện thoại và máy tính cùng mạng WiFi
- Sử dụng IP local thay vì localhost
- Kiểm tra firewall không block port 3000

---

## 📂 Cấu trúc dự án

```
QL_KTX/
├── server/              # Backend Node.js
│   ├── config/         # Cấu hình database, cron jobs
│   ├── controller/     # Controllers xử lý logic
│   ├── model/          # Models database
│   ├── route/          # API routes
│   ├── middleware/     # Middleware (auth, error handling)
│   ├── service/        # Services (email, SMS, AI)
│   ├── uploads/        # File uploads
│   └── index.js        # Entry point
│
├── client/             # Frontend Web (ReactJS)
│   ├── src/
│   │   ├── components/ # React components
│   │   ├── pages/      # Pages
│   │   ├── context/    # Context API
│   │   └── App.jsx     # Main app
│   └── package.json
│
├── client_mobile/      # Mobile App (React Native)
│   ├── src/
│   │   ├── screens/    # Screens
│   │   ├── components/ # Components
│   │   └── navigation/ # Navigation
│   ├── App.js
│   └── package.json
│
└── README.md
```

---

## 🚀 Chạy toàn bộ hệ thống

Để chạy cả 3 phần cùng lúc, mở 3 terminal:

**Terminal 1 - Backend:**
```bash
cd server
npm start
```

**Terminal 2 - Web:**
```bash
cd client
npm run dev
```

**Terminal 3 - Mobile:**
```bash
cd client_mobile
npx expo start
```

---

## 📞 Hỗ trợ

Nếu gặp vấn đề, vui lòng:
1. Kiểm tra lại từng bước cài đặt
2. Xem phần "Xử lý lỗi thường gặp"
3. Tạo issue trên GitHub với mô tả chi tiết lỗi
