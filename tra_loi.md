# Trả lời N3

## Quy tắc 1: tiêu đề

- **Bộ chọn:** `h1, h2`
- **Số phần tử khớp:** 4 (1 `h1`, 3 `h2`).
- **Vì sao không rộng hơn:** `*` hay `header` sẽ đổi cả danh sách, liên kết, đoạn văn; đề chỉ muốn đổi tiêu đề.

## Quy tắc 2: mốc giờ

- **Bộ chọn:** `.schedule > li`
- **Số phần tử khớp:** 4.
- **Vì sao không rộng hơn:** `li` sẽ đổi cả giải thưởng và lưu ý, còn `.schedule li` khớp luôn 4 trận; chỉ `>` lấy đúng mục cấp 1.

## Quy tắc 3: các trận

- **Bộ chọn:** `.schedule li li`
- **Số phần tử khớp:** 4.
- **Vì sao không rộng hơn:** `li li` không có `.schedule` dễ khớp nhầm danh sách lồng nhau nơi khác; quy tắc này cũng đặt lại chữ về 400 và `#3d3d3d` vì các trận kế thừa đậm từ mốc giờ.
