# Báo cáo kiểm tra — N3 (Cửa hàng đĩa than Vòng Quay)

## Bề rộng ô nhập (`.search-form input`)
- Ở 390 px: 209.900 px (kích thước hộp nội dung 209.900 × 19.200 px, padding 8 px, border 0.800 px)
- Ở 1280 px: 1099.500 px (kích thước hộp nội dung 1099.500 × 19.200 px, padding 8 px, border 0.800 px)

## Đối chiếu mép phải nút "Tìm"
- Ở 390 px: mép phải nút "Tìm" trùng với mép phải vùng nội dung của `.search-form`, cuối dòng không còn khoảng trống thừa; `.site-nav` xuống dòng dưới `.site-name`, không cuộn ngang.
- Ở 1280 px: mép phải nút "Tìm" trùng với mép phải vùng nội dung của `.search-form`, cuối dòng không còn khoảng trống thừa; `.site-header` nằm gọn một hàng.

## Tự kiểm
- `python kiem_tra.py`: đã chạy trong thư mục bài.
- W3C HTML & CSS Validator: 0 lỗi, 0 cảnh báo (HTML) / 0 lỗi (CSS).