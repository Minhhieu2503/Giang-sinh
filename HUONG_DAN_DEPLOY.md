# 🚀 Hướng Dẫn Deploy Lên GitHub Pages

## Cách 1: Sử dụng GitHub Desktop (Khuyên dùng - Dễ nhất)

### Bước 1: Cài đặt GitHub Desktop
1. Tải về: https://desktop.github.com/
2. Cài đặt và đăng nhập với tài khoản GitHub của bạn

### Bước 2: Tạo Repository trên GitHub
1. Vào https://github.com
2. Click nút **"+"** (góc trên bên phải) → **"New repository"**
3. Đặt tên (ví dụ: `magic-christmas`)
4. Chọn **Public**
5. **KHÔNG** tích "Initialize with README"
6. Click **"Create repository"**

### Bước 3: Upload code
1. Mở GitHub Desktop
2. **File** → **Add Local Repository**
3. Click **"Choose..."** và chọn thư mục `Giang sinh an lanh`
4. Nhập Summary: `Initial commit - Magic Christmas project`
5. Click **"Commit to main"**
6. Click **"Publish repository"** (nút ở trên cùng)
7. Chọn repository bạn vừa tạo
8. Click **"Publish repository"**

### Bước 4: Bật GitHub Pages
1. Vào repository trên GitHub (trong trình duyệt)
2. Click tab **"Settings"**
3. Scroll xuống phần **"Pages"** (bên menu trái)
4. Ở **"Source"**, chọn:
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **"Save"**
6. Đợi 1-2 phút, link sẽ xuất hiện: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

---

## Cách 2: Sử dụng Git Command Line

### Bước 1: Cài đặt Git
1. Tải Git: https://git-scm.com/download/win
2. Cài đặt với các tùy chọn mặc định

### Bước 2: Tạo Repository trên GitHub
1. Vào https://github.com
2. Tạo repository mới (giống như Cách 1, Bước 2)

### Bước 3: Mở PowerShell trong thư mục dự án
1. Mở File Explorer
2. Vào thư mục `Giang sinh an lanh`
3. Click vào thanh địa chỉ, gõ `powershell` và Enter

### Bước 4: Chạy các lệnh sau

```powershell
# Khởi tạo git
git init

# Thêm tất cả file
git add .

# Commit
git commit -m "Initial commit - Magic Christmas project"

# Thêm remote (THAY YOUR_USERNAME và YOUR_REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Đổi tên branch thành main
git branch -M main

# Push lên GitHub
git push -u origin main
```

**Lưu ý:** Lần đầu push, GitHub sẽ yêu cầu đăng nhập. Bạn có thể:
- Sử dụng Personal Access Token (khuyến nghị)
- Hoặc sử dụng GitHub Desktop để xác thực

### Bước 5: Bật GitHub Pages
Làm giống như Cách 1, Bước 4

---

## Cách 3: Upload trực tiếp qua Web (Nhanh nhất)

### Bước 1: Tạo Repository
1. Tạo repository mới trên GitHub (giống như trên)

### Bước 2: Upload file
1. Vào repository vừa tạo
2. Click **"uploading an existing file"**
3. Kéo thả TẤT CẢ file trong thư mục `Giang sinh an lanh` vào
4. Scroll xuống, nhập commit message: `Initial commit`
5. Click **"Commit changes"**

### Bước 3: Bật GitHub Pages
Làm giống như Cách 1, Bước 4

---

## ✅ Kiểm tra

Sau khi bật GitHub Pages, đợi 1-2 phút rồi truy cập:
- `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

Nếu thấy trang web chạy được là thành công! 🎉

---

## 🔧 Troubleshooting

### Lỗi: "404 Not Found"
- Đảm bảo file tên là `index.html` (không phải `index ver1.1.html`)
- Đảm bảo đã chọn đúng branch và folder trong Settings → Pages
- Đợi thêm vài phút (có thể mất đến 10 phút)

### Lỗi: Camera không hoạt động
- GitHub Pages chỉ hỗ trợ HTTPS
- Một số trình duyệt yêu cầu HTTPS để truy cập camera
- Thử trên Chrome hoặc Edge mới nhất

### Lỗi: File không load được
- Kiểm tra đường dẫn file trong `index.html` (phải là `./audio.mp3`, `./image1.jpeg`, v.v.)
- Đảm bảo tất cả file đã được upload lên GitHub

---

## 📝 Lưu ý quan trọng

1. **File phải tên `index.html`** - GitHub Pages tự động tìm file này
2. **Repository phải là Public** - GitHub Pages miễn phí chỉ cho Public repo
3. **Tất cả file phải cùng thư mục** - Không tạo subfolder
4. **Đợi vài phút** - GitHub cần thời gian để build và deploy

---

Chúc bạn thành công! 🎄✨



