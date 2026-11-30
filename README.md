# 🚀 Job Portal - Nền Tảng Tuyển Dụng Việc Làm Trực Tuyến Hiện Đại

Website Tìm việc làm (Job Portal) hoàn chỉnh, responsive, chuyên nghiệp bao gồm cả 3 giao diện: **Ứng viên (Candidate)**, **Nhà tuyển dụng (Employer)** & **Quản trị viên (Admin)**.

---

## 🛠 Công Nghệ Sử Dụng (Tech Stack)

### **Frontend**
- **Framework**: React 18 + Vite + TypeScript (Strict mode)
- **Styling**: Tailwind CSS (Tự thiết kế 100% component, không dùng Bootstrap/MUI)
- **Routing**: React Router DOM v6
- **Icons**: Lucide React
- **Charts & Visualization**: Recharts
- **State Management**: Zustand
- **HTTP Client**: Axios với Interceptors & JWT Header
- **Notifications**: React Hot Toast
- **Theme**: Light / Dark mode linh hoạt

### **Backend**
- **Framework**: Node.js + Express + TypeScript
- **Database**: MongoDB Atlas (Mongoose); dữ liệu SQLite cũ có thể được chuyển bằng lệnh `npm run migrate:sqlite`.
- **Authentication**: JWT (JSON Web Token) phân quyền Role-based:
  - `candidate`: Người tìm việc
  - `employer`: Nhà tuyển dụng
  - `admin`: Quản trị viên hệ thống
- **Security**: Mã hóa mật khẩu Bcrypt (10 rounds), Token Header Bearer, Middleware Role Guards
- **File Upload**: Multer (xử lý tải file CV PDF/DOCX, ảnh đại diện, logo công ty)

---

## 👥 Tài Khoản Trải Nghiệm Mẫu (Seed Data)

Hệ thống đã được khởi tạo sẵn dữ liệu mẫu thực tế tại Việt Nam (FPT Software, VNG Corporation, Viettel Telecom...):

| Vai trò | Email đăng nhập | Mật khẩu | Mô tả |
| :--- | :--- | :--- | :--- |
| 🛡 **Admin** | `admin@jobportal.com` | `admin123` | Quản trị toàn hệ thống, duyệt tin, khóa/mở tài khoản |
| 🏢 **Nhà tuyển dụng** | `fpt@jobportal.com` | `123456` | Đại diện FPT Software |
| 🏢 **Nhà tuyển dụng** | `vng@jobportal.com` | `123456` | Đại diện VNG Corporation |
| 🏢 **Nhà tuyển dụng** | `viettel@jobportal.com` | `123456` | Đại diện Viettel Telecom |
| 👨‍💻 **Ứng viên** | `an.nguyen@email.com` | `123456` | Frontend React Developer |
| 🎨 **Ứng viên** | `binh.tran@email.com` | `123456` | UI/UX Designer |
| ⚙️ **Ứng viên** | `nam.le@email.com` | `123456` | Backend Node.js Engineer |

*(Giao diện Đăng nhập có sẵn tính năng **1-Click Demo Login** giúp đăng nhập thử nghiệm ngay lập tức mà không cần gõ phím).*

---

## 🧭 Cấu Trúc Các Trang & Định Tuyến (Pages & Routes)

### 1. Ứng viên (Candidates)
- `/`: Trang chủ (Hero tìm kiếm nhanh, Ngành nghề nổi bật, Việc làm mới nhất, Công ty hàng đầu)
- `/jobs`: Danh sách việc làm + Bộ lọc đa chiều (Từ khóa, Địa điểm, Ngành nghề, Hình thức, Cấp bậc, Sắp xếp)
- `/jobs/:id`: Chi tiết công việc, quyền lợi, yêu cầu, thông tin công ty, nút **"Ứng tuyển ngay"** kèm đính kèm CV
- `/companies`: Danh sách công ty tuyển dụng hàng đầu
- `/companies/:id`: Chi tiết công ty và danh sách việc làm đang tuyển của công ty đó
- `/profile`: Quản lý hồ sơ cá nhân (Họ tên, SĐT, Kỹ năng, Kinh nghiệm làm việc, Upload file CV PDF/DOCX)
- `/applied-jobs`: Danh sách theo dõi tiến độ các việc làm đã nộp hồ sơ

### 2. Nhà tuyển dụng (Employers)
- `/employer/dashboard`: Tổng quan thống kê tin tuyển dụng, số lượng hồ sơ ứng tuyển nhận được
- `/employer/post-job`: Form tạo tin tuyển dụng mới với validation đầy đủ
- `/employer/jobs`: Quản lý danh sách tin: Ẩn/Hiện tin, Xem chi tiết, Xóa tin tuyển dụng
- `/employer/candidates`: Quản lý hồ sơ ứng viên: Xem CV, Đọc thư giới thiệu, Chuyển trạng thái tuyển dụng (*Đã nhận -> Đang xem xét -> Mời phỏng vấn -> Trúng tuyển / Từ chối*)

### 3. Quản trị viên (Admin Panel)
- `/admin/dashboard`: Thống kê tổng quan sàn việc làm
- `/admin/users`: Quản lý người dùng (Ứng viên, Doanh nghiệp, Khóa / Mở khóa tài khoản)
- `/admin/job-categories`: Quản lý danh mục ngành nghề, cấp bậc, biểu tượng
- `/admin/pending-jobs`: Kiểm duyệt tin tuyển dụng mới trước khi công khai lên trang chủ
- `/admin/analytics`: Báo cáo biểu đồ tăng trưởng (Recharts) theo tháng và cơ cấu ngành nghề

---

## 🚀 Hướng Dẫn Cài Đặt & Khởi Chạy

### 1. Khởi chạy Backend Server:
```bash
cd server
npm install
npm run seed     # Khởi tạo cơ sở dữ liệu mẫu
npm run dev      # Server chạy tại http://localhost:5000
```

### 2. Khởi chạy Frontend:
```bash
cd client
npm install
npm run dev      # Mở trình duyệt tại http://localhost:5173
```



## MongoDB Atlas

Xem hướng dẫn cấu hình, nhập dữ liệu SQLite cũ và chạy backend trong `MONGODB_MIGRATION.md`. Tạo `server/.env` từ `server/.env.example` trước khi chạy.
