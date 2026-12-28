# Bài tập N4

## Bề rộng thẻ

- 390 px: 358 px (một cột).
- 768 px: 360 px (hai cột, cách nhau 1rem).
- 1024 px: 236 px (bốn cột, ba khoảng cách 1rem).
- 1280 px: 300 px (bốn cột, ba khoảng cách 1rem).

## Thử `flex-basis: 50%` ở khối 768 px

Mỗi dòng chỉ có một thẻ. Vùng nội dung rộng 736 px, nên mỗi thẻ có cơ sở 368 px. Hai thẻ cộng khoảng cách 1rem sẽ cần 752 px, lớn hơn vùng chứa; Flexbox chuyển thẻ thứ hai xuống dòng tiếp theo. Cơ sở `48%` để hệ số giãn 1 phân phối phần còn lại, tạo hai thẻ rộng bằng nhau và lấp kín dòng.
