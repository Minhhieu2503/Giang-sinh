# 🎄 Magic Christmas - Giáng Sinh An Lành

Dự án web tương tác Giáng Sinh sử dụng Three.js và MediaPipe Hand Tracking để tạo hiệu ứng 3D đẹp mắt.

## ✨ Tính năng

- 🌲 Cây thông Noel 3D với hiệu ứng particles
- 💖 Hiệu ứng trái tim khi làm dấu tay hình trái tim
- 🎁 Hiệu ứng nổ với ảnh quay quanh
- 📸 Xem ảnh khi chụm ngón tay
- 🎵 Nhạc nền Giáng Sinh

## 🎮 Cách sử dụng

1. **Mở tay (Open hand)**: Tạo cây thông Noel
2. **Trái tim (Heart gesture)**: Tạo hiệu ứng trái tim
3. **Nắm tay (Fist)**: Tạo hiệu ứng nổ với ảnh
4. **Chụm ngón tay (Pinch)**: Xem ảnh to

## 🚀 Cách deploy lên GitHub Pages

### Bước 1: Tạo repository trên GitHub

1. Đăng nhập vào [GitHub](https://github.com)
2. Click nút **"New"** hoặc **"+"** → **"New repository"**
3. Đặt tên repository (ví dụ: `magic-christmas`)
4. Chọn **Public** (cần thiết cho GitHub Pages miễn phí)
5. **KHÔNG** tích vào "Initialize with README" (vì bạn đã có file)
6. Click **"Create repository"**

### Bước 2: Upload code lên GitHub

#### Cách 1: Sử dụng GitHub Desktop (Dễ nhất)

1. Tải [GitHub Desktop](https://desktop.github.com/)
2. Cài đặt và đăng nhập
3. File → Add Local Repository
4. Chọn thư mục `Giang sinh an lanh`
5. Commit với message: "Initial commit"
6. Publish repository lên GitHub

#### Cách 2: Sử dụng Git Command Line

Mở PowerShell hoặc Terminal trong thư mục `Giang sinh an lanh` và chạy:

```bash
# Khởi tạo git repository
git init

# Thêm tất cả file
git add .

# Commit
git commit -m "Initial commit - Magic Christmas project"

# Thêm remote repository (thay YOUR_USERNAME và YOUR_REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push lên GitHub
git branch -M main
git push -u origin main
```

### Bước 3: Bật GitHub Pages

1. Vào repository trên GitHub
2. Click tab **"Settings"** (ở trên cùng)
3. Scroll xuống phần **"Pages"** (bên trái)
4. Ở phần **"Source"**, chọn branch **"main"** và folder **"/ (root)"**
5. Click **"Save"**
6. Đợi vài phút, GitHub sẽ tạo link: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

## 📁 Cấu trúc file

```
Giang sinh an lanh/
├── index.html          # File HTML chính
├── audio.mp3          # Nhạc nền
├── image1.jpeg        # Ảnh 1
├── image2.jpeg        # Ảnh 2
├── image3.jpeg        # Ảnh 3
├── image4.jpeg        # Ảnh 4
├── image5.jpeg        # Ảnh 5
└── README.md          # File hướng dẫn này
```

## ⚠️ Lưu ý

- Cần camera để sử dụng tính năng hand tracking
- Cho phép quyền truy cập camera khi trình duyệt yêu cầu
- Sử dụng trình duyệt hiện đại (Chrome, Edge, Firefox mới nhất)
- File `index.html` phải ở thư mục gốc để GitHub Pages hoạt động

## 🛠️ Công nghệ sử dụng

- **Three.js**: Thư viện 3D graphics
- **MediaPipe Hands**: Hand tracking từ Google
- **HTML5 Canvas**: Rendering
- **Web Audio API**: Phát nhạc

## 📝 License

© by vandiep

---

**Chúc bạn Giáng Sinh An Lành! 🎄🎅**


