# saigon-cozy-corner

Website tĩnh của **Saigon Cozy Corner** – đồ len móc, búp bê vải và thêu tay handmade.

- Website: https://anhkhoa134.github.io/saigon-cozy-corner/ (GitHub Pages, build tự động từ nhánh `main`, thư mục gốc)
- Chạy thử trên máy: `python3 -m http.server 8765` rồi mở http://localhost:8765

## Cấu trúc

| Đường dẫn | Nội dung |
| --- | --- |
| `index.html` | Trang chủ: hero, mục "Búp Bê Vải Khâu Tay" (sản phẩm chủ đạo), Tác Phẩm Tiêu Biểu, Góc Xưởng, section "Xưởng Đồ Len" (bàn phối màu ngay trên trang), form đặt làm riêng |
| `catalog.html` | Bộ sưu tập 12 sản phẩm handmade, tìm kiếm & lọc kiểu dáng |
| `js/products-data.js` | Danh sách sản phẩm (`products`). Trường `photo` trỏ tới ảnh thật trong `img/products/` |
| `js/main.js` | Giỏ hàng, song ngữ VI/EN, modal sản phẩm, modal "Đặt Làm Riêng" (`openCustomOrderModal`, link `#dat-lam-rieng`), xưởng phối màu 3D (`craftPhotoBases`; chỉ bật cho các mẫu signature trong `craftSignatureIds`) |
| `img/products/` | Ảnh sản phẩm: `xxx.jpg` = ảnh vuông 800×800 cho thẻ sản phẩm, `full_xxx.jpg` = ảnh gốc dọc |
| `img/masks/`, `tools/` | Mặt nạ vùng màu cho xưởng phối màu và công cụ tạo mặt nạ |
| `archive/` | Phần đã ngừng hiển thị (tranh sơn dầu) – xem `archive/oil-paintings/README.md` |

## Nguồn dữ liệu

- **Ảnh sản phẩm:** Google Drive `Saigon Cozy Corner - Grok Bot/04 Sản phẩm & Hình ảnh`. Mã ảnh (LEN-xx, BV-xx…) theo tên file.
  Thư mục `05 Ảnh tham khảo (không đăng bán)` là ảnh của shop khác – **không** đưa lên website.
- **Giá:** Google Sheet "Saigon Cozy Corner – Bảng giá chính thức theo mã sản phẩm" là nguồn giá duy nhất.
  Cột "Mã SP (web)" khớp với `id` trong `js/products-data.js`. Giá đang ở trạng thái "Chờ chốt"; khi chốt giá mới, cập nhật `priceVND` tương ứng.

## Sản phẩm trên web (12)

| id | Mã ảnh | Giá (đ) |
| --- | --- | --- |
| HM-DOLL-ROSE-01 | LEN-18 | 480.000 |
| HM-BAG-OCEAN-02 | LEN-15 | 1.250.000 |
| HM-BAG-SUNFLOWER-03 | LEN-11 | 1.180.000 |
| HM-BAG-SAKURA-04 | LEN-12 | 1.450.000 |
| HM-BAG-FUCHSIA-05 | LEN-13 | 1.090.000 |
| HM-POUCH-CAT-06 | LEN-08 | 590.000 |
| HM-SET-YELLOW-07 | LEN-02 | 1.550.000 |
| HM-DOLL-CURLY-SET-08 | BV-45 | 980.000 (đề xuất) |
| HM-DOLL-CHARM-09 | BV-44 | 320.000 (đề xuất) |
| HM-DOLL-PIG-10 | BV-42 | 690.000 (đề xuất) |
| HM-CHARM-FROG-11 | BV-43 | 150.000 (đề xuất) |
| HM-DOLL-PRINCESS-12 | LEN-05 | 1.350.000 (đề xuất) |

Giá "đề xuất" do Claude đặt ngày 04/12/2026 để bày bán thử, chưa dùng thực tế.
