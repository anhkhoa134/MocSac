# Lưu trữ: Tranh sơn dầu (04/12/2026)

Từ 04/12/2026 website Mộc & Sắc chỉ tập trung vào **đồ handmade** (túi len, búp bê vải, móc khóa, ví mèo).
Toàn bộ phần tranh sơn dầu được gỡ khỏi giao diện và cất ở đây, không xóa hẳn.

## Đã cất những gì

| Nội dung | Ở đâu |
| --- | --- |
| Dữ liệu 28 tranh (mã `NAG-…`, giá, mô tả VI/EN) | `archive/oil-paintings/oil-paintings-data.js` (website **không** tải file này) |
| Bản website đầy đủ ngay trước khi gỡ (có tranh, menu tranh, phòng ướm thử tranh) | git tag `archive/oil-paintings-2026-12-04` |
| Tài liệu gốc: bảng giá 38 tranh, catalogue PDF 22 trang, kế hoạch bán tranh | Google Drive: `Saigon Cozy Corner - Grok Bot/99 Lưu trữ/05 Tranh sơn dầu` |
| Giá 28 tranh | Google Sheet "Saigon Cozy Corner – Bảng giá chính thức theo mã sản phẩm", cột "Trên web" = `Lưu trữ` |

## Còn để nguyên trong code (không hiện ra, để dễ khôi phục)

- Modal "Phòng Thử Tranh Ảo" (`#roomPreviewModal`) trong 3 trang HTML và các hàm `openRoomPreviewModal`, `populateRoomSelector`, `setRoomLight`… trong `js/main.js`. Không còn nút nào mở modal này.
- Bộ vẽ minh họa tranh (`renderArtworkToDataURL`) trong `js/products-data.js`.

## Khôi phục

Cách nhanh nhất là xem lại bản cũ:

```bash
git checkout archive/oil-paintings-2026-12-04 -- index.html catalog.html custom-order.html js/
```

Hoặc chỉ đưa dữ liệu tranh trở lại: chép các object trong `oil-paintings-data.js` vào cuối mảng `products` trong `js/products-data.js`, rồi thêm lại tab "Tranh Sơn Dầu", nút "Ướm Thử Tranh" và các link `catalog.html?tab=oilpainting`.
