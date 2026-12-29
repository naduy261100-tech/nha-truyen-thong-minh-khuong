# Hướng dẫn cập nhật Nhà truyền thống số Minh Khương

## 1. Thêm sách vào Thư viện số
1. Đặt tệp PDF vào assets/books/.
2. Mở content.js, thêm một mục vào mảng books:
    {
      title: "Tên sách",
      author: "Tác giả",
      category: "Sách thiếu nhi",
      file: "assets/books/ten-sach.pdf",
      cover: "assets/photos/bia-sach.jpg",
      description: "Giới thiệu ngắn"
    }
3. Lưu thay đổi và commit lên nhánh main. Website sẽ cập nhật sau khi GitHub Pages triển khai xong.

## 2. Thêm chương trình Phát thanh măng non
1. Đặt tệp MP3 vào assets/audio/.
2. Thêm một mục vào mảng radio:
    {
      title: "Phát thanh măng non - Số 01",
      date: "2026-12-29",
      duration: "08:30",
      file: "assets/audio/phat-thanh-so-01.mp3",
      description: "Chủ đề chương trình"
    }

## 3. Thêm hình ảnh hoặc video
Ảnh: đặt vào assets/photos/, rồi thêm:
    {
      type: "image",
      title: "Hoạt động trải nghiệm",
      date: "2026-12-29",
      file: "assets/photos/hoat-dong.jpg",
      caption: "Mô tả ảnh"
    }

Video: đặt vào assets/videos/, rồi thêm:
    {
      type: "video",
      title: "Ngày hội STEM",
      date: "2026-12-29",
      file: "assets/videos/ngay-hoi-stem.mp4",
      caption: "Mô tả video"
    }

## 4. Quy tắc nội dung
- Chỉ công bố tư liệu có nguồn gốc rõ ràng và được phép chia sẻ.
- Ảnh/video học sinh phải được kiểm tra về quyền riêng tư và sự đồng ý trước khi công khai.
- Không tải lên thông tin cá nhân, hồ sơ nội bộ, số điện thoại hoặc tài liệu mật.
- Nén ảnh hợp lý; video dung lượng lớn nên dùng nền tảng lưu trữ video phù hợp thay vì commit trực tiếp vào GitHub.

## 5. GitHub Pages
Website được thiết lập triển khai tự động bằng GitHub Actions tại .github/workflows/pages.yml. Mỗi lần cập nhật nhánh main, hệ thống sẽ chạy quy trình xuất bản.
