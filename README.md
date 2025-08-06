# Hệ Thống Quản Lý Mượn Sách

Hệ thống quản lý mượn sách được xây dựng theo mô hình MVC sử dụng:
- **Backend**: Node.js, Express.js, MongoDB
- **Frontend**: Vue.js 3, Bootstrap 5
- **Database**: MongoDB

## Cấu Trúc Dự Án

```
library-management-system/
├── backend/                 # Backend Node.js
│   ├── config/             # Cấu hình database
│   ├── controllers/        # Controllers (MVC)
│   ├── middleware/         # Middleware xác thực
│   ├── models/            # Models MongoDB
│   ├── routes/            # Routes API
│   └── server.js          # Server chính
├── frontend/              # Frontend Vue.js
│   ├── public/
│   ├── src/
│   │   ├── components/    # Vue components
│   │   ├── views/         # Vue pages
│   │   ├── router/        # Vue router
│   │   ├── store/         # Vuex store
│   │   ├── App.vue        # Main component
│   │   └── main.js        # Entry point
│   └── package.json
└── package.json           # Package chính
```

## Cài Đặt

### Yêu Cầu Hệ Thống
- Node.js (v14 trở lên)
- MongoDB (v4.4 trở lên)
- npm hoặc yarn

### Bước 1: Clone dự án
```bash
git clone <repository-url>
cd library-management-system
```

### Bước 2: Cài đặt dependencies
```bash
# Cài đặt tất cả dependencies
npm run install-all
```

### Bước 3: Cấu hình MongoDB
1. Đảm bảo MongoDB đang chạy
2. Tạo file `.env` trong thư mục `backend/`:
```env
MONGODB_URI=mongodb://localhost:27017/library_system
JWT_SECRET=your_jwt_secret_key_here
PORT=5000
```

### Bước 4: Chạy ứng dụng
```bash
# Chạy cả frontend và backend
npm run dev

# Hoặc chạy riêng lẻ
npm run server    # Backend trên port 5000
npm run client    # Frontend trên port 8080
```

## Cấu Trúc Database

### 1. NHAXUATBAN (Publisher)
- `MANXB`: Mã nhà xuất bản (Primary Key)
- `TENNXB`: Tên nhà xuất bản
- `DIACHI`: Địa chỉ

### 2. SACH (Book)
- `MASACH`: Mã sách (Primary Key)
- `TENSACH`: Tên sách
- `DONGIA`: Đơn giá
- `SOQUYEN`: Số quyển
- `NAMXUATBAN`: Năm xuất bản
- `MANXB`: Mã nhà xuất bản (Foreign Key)
- `TACGIA`: Tác giả

### 3. DOCGIA (Reader)
- `MADOCGIA`: Mã độc giả (Primary Key)
- `HOLOT`: Họ lót
- `TEN`: Tên
- `NGAYSINH`: Ngày sinh
- `PHAI`: Phái (Nam/Nữ)
- `DIACHI`: Địa chỉ
- `DIENTHOAI`: Điện thoại
- `Password`: Mật khẩu (tùy chọn)

### 4. NhanVien (Employee)
- `MSNV`: Mã số nhân viên (Primary Key)
- `HoTenNV`: Họ tên nhân viên
- `Password`: Mật khẩu
- `ChucVu`: Chức vụ (admin/librarian/staff)
- `DiaChi`: Địa chỉ
- `SoDienThoai`: Số điện thoại

### 5. THEODOIMUONSACH (BorrowTracking)
- `MADOCGIA`: Mã độc giả (Foreign Key)
- `MASACH`: Mã sách (Foreign Key)
- `NGAYMUON`: Ngày mượn
- `NGAYTRA`: Ngày trả
- `MSNV`: Mã số nhân viên xử lý
- `status`: Trạng thái (pending/borrowed/returned/overdue/rejected)

## API Endpoints

### Authentication (Nhân viên)
- `POST /api/auth/login` - Đăng nhập nhân viên
- `GET /api/auth/me` - Lấy thông tin nhân viên hiện tại

### Authentication (Độc giả)
- `POST /api/readers/register` - Đăng ký độc giả mới
- `POST /api/readers/login` - Đăng nhập độc giả

### Books
- `GET /api/books` - Lấy danh sách sách
- `GET /api/books/:id` - Lấy thông tin sách
- `POST /api/books` - Tạo sách mới (Admin/Librarian)
- `PUT /api/books/:id` - Cập nhật sách (Admin/Librarian)
- `DELETE /api/books/:id` - Xóa sách (Admin)
- `GET /api/books/publishers` - Lấy danh sách nhà xuất bản

### Readers
- `GET /api/readers` - Lấy danh sách độc giả (Admin/Librarian)
- `GET /api/readers/:id` - Lấy thông tin độc giả
- `PUT /api/readers/:id` - Cập nhật độc giả
- `DELETE /api/readers/:id` - Xóa độc giả (Admin)

### Borrow Tracking
- `POST /api/borrows` - Mượn sách trực tiếp
- `GET /api/borrows` - Lấy danh sách phiếu mượn
- `GET /api/borrows/:id` - Lấy thông tin phiếu mượn
- `PUT /api/borrows/:id/return` - Trả sách (Admin/Librarian)
- `GET /api/borrows/stats` - Thống kê mượn sách (Admin/Librarian)

### Approvals (Duyệt mượn sách)
- `POST /api/approvals/request` - Tạo yêu cầu mượn sách (Độc giả)
- `GET /api/approvals/pending` - Lấy danh sách yêu cầu chờ duyệt (Admin/Librarian)
- `PUT /api/approvals/:id/approve` - Duyệt yêu cầu mượn sách (Admin/Librarian)
- `PUT /api/approvals/:id/reject` - Từ chối yêu cầu mượn sách (Admin/Librarian)
- `GET /api/approvals/my-history` - Lịch sử mượn sách của độc giả

### Users (Admin only)
- `GET /api/users` - Lấy danh sách nhân viên
- `PUT /api/users/:id` - Cập nhật nhân viên
- `DELETE /api/users/:id` - Xóa nhân viên

## Tính Năng Frontend

### ✅ Đã hoàn thành:
- **Đăng nhập nhân viên**: Giao diện đăng nhập với Bootstrap
- **Dashboard**: Trang tổng quan với thống kê
- **Quản lý sách**: Danh sách, thêm, sửa, xóa sách
- **Quản lý mượn trả**: Xem danh sách và trả sách
- **Navigation**: Menu điều hướng responsive
- **Responsive Design**: Tương thích mobile

### 🚧 Đang phát triển:
- **Giao diện độc giả**: Đăng ký, đăng nhập, xem sách
- **Duyệt mượn sách**: Giao diện quản lý yêu cầu
- **Lịch sử mượn sách**: Cho độc giả
- **Quản lý độc giả**: CRUD độc giả
- **Quản lý nhà xuất bản**: CRUD nhà xuất bản
- **Quản lý nhân viên**: CRUD nhân viên
- **Thống kê chi tiết**: Báo cáo và biểu đồ

## Tính Năng Chính

### Cho Độc Giả
- **Đăng ký tài khoản**: Tạo tài khoản độc giả mới
- **Đăng nhập**: Truy cập vào hệ thống
- **Xem sách**: Duyệt danh sách sách có sẵn
- **Yêu cầu mượn sách**: Gửi yêu cầu mượn sách
- **Xem lịch sử**: Theo dõi lịch sử mượn/trả sách
- **Xem trạng thái**: Kiểm tra trạng thái yêu cầu

### Cho Nhân Viên
- **Đăng nhập hệ thống**: Truy cập quản lý
- **Quản lý sách**: Thêm, sửa, xóa, cập nhật sách
- **Quản lý độc giả**: Thêm, sửa, xóa độc giả
- **Duyệt yêu cầu**: Phê duyệt/từ chối yêu cầu mượn sách
- **Xử lý mượn/trả sách**: Quản lý phiếu mượn
- **Xem thống kê**: Báo cáo hoạt động thư viện

### Cho Admin
- **Quản lý nhân viên**: Thêm, sửa, xóa nhân viên
- **Quản lý nhà xuất bản**: CRUD nhà xuất bản
- **Phân quyền**: Cấp quyền cho nhân viên
- **Báo cáo tổng quan**: Thống kê toàn hệ thống

## Quy Trình Mượn Sách

### 1. Độc giả đăng ký/đăng nhập
### 2. Tìm kiếm và chọn sách
### 3. Gửi yêu cầu mượn sách
### 4. Nhân viên duyệt yêu cầu
### 5. Độc giả nhận sách
### 6. Trả sách và tính phí phạt (nếu có)

## Bảo Mật

- JWT Authentication cho cả nhân viên và độc giả
- Password hashing với bcrypt
- Role-based access control
- Input validation
- CORS protection

## Phát Triển

### Thêm tính năng mới
1. Tạo model trong `backend/models/`
2. Tạo controller trong `backend/controllers/`
3. Tạo routes trong `backend/routes/`
4. Cập nhật frontend components

### Database Migration
Khi thay đổi schema, cần:
1. Cập nhật model
2. Tạo migration script
3. Cập nhật API endpoints
4. Test kỹ lưỡng

## Troubleshooting

### Lỗi kết nối MongoDB
- Kiểm tra MongoDB service đang chạy
- Kiểm tra connection string trong .env
- Kiểm tra firewall settings

### Lỗi CORS
- Kiểm tra cấu hình CORS trong server.js
- Đảm bảo frontend và backend chạy đúng ports

### Lỗi JWT
- Kiểm tra JWT_SECRET trong .env
- Kiểm tra token trong request headers

### Lỗi Frontend
- Kiểm tra Node.js version (>= 14)
- Xóa node_modules và cài lại: `npm run install-all`
- Kiểm tra port 8080 có bị chiếm không

## Đóng Góp

1. Fork dự án
2. Tạo feature branch
3. Commit changes
4. Push to branch
5. Tạo Pull Request

## License

MIT License #   C T 4 4 9  
 