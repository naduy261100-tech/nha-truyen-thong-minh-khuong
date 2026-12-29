# Nhà truyền thống số – Trường Tiểu học Minh Khương

Website tĩnh dành cho GitHub Pages.

## Không gian chính
- Trang giới thiệu Nhà truyền thống số.
- Tham quan 360° (tour-360.html).
- Thư viện số: tìm kiếm và mở PDF để đọc trực tuyến.
- Góc Nguyễn Anh Duy – Phát thanh măng non: danh sách và trình phát MP3.
- Kho hình ảnh, video: lọc nội dung và xem trong cửa sổ trình chiếu.
- Bảo tàng ký ức Minh Khương: định hướng lưu trữ tư liệu lịch sử.

## Cấu trúc
- index.html: trang chủ.
- tour-360.html: không gian tham quan 360°.
- content.js: danh mục sách, chương trình phát thanh, ảnh và video.
- assets/books/: PDF.
- assets/audio/: MP3/OGG/WAV.
- assets/photos/: JPG/PNG/WebP.
- assets/videos/: MP4/WebM.

## Cập nhật nội dung
Mở content.js, thêm đối tượng vào mảng books, radio hoặc media. Đặt tệp tương ứng vào thư mục assets. Xem HUONG-DAN-CAP-NHAT.md để biết ví dụ.

## GitHub Pages
Quy trình GitHub Actions trong .github/workflows/pages.yml tự triển khai nội dung ở nhánh main lên GitHub Pages.

## Lưu ý
- Chỉ đăng sách, âm thanh, hình ảnh và video được phép chia sẻ.
- Với ảnh/video có học sinh, cần tuân thủ quy định về quyền riêng tư, sự đồng ý và bảo vệ dữ liệu cá nhân.
- Không đưa số điện thoại, địa chỉ nhà, hồ sơ nhân sự hay dữ liệu nhạy cảm lên website công khai.
- Video dung lượng lớn nên đặt trên nền tảng lưu trữ/video phù hợp rồi nhúng liên kết, tránh làm repository quá nặng.
