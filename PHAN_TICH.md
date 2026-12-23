# Phân tích lỗi: báo cáo số phép so sánh

## 1. Chạy tay merge_dem hiện tại

Chạy tay trên left = [10, 14, 29] và right = [13, 37]:

| Vòng | Cặp so sánh | Nhánh | dem sau vòng |
|---|---|---|---|
| 1 | left[0] = 10 và right[0] = 13 | if (10 <= 13) | 1 |
| 2 | left[1] = 14 và right[0] = 13 | else (14 > 13) | 1 (bỏ sót không đếm) |
| 3 | left[1] = 14 và right[1] = 37 | if (14 <= 37) | 2 |
| 4 | left[2] = 29 và right[1] = 37 | if (29 <= 37) | 3 |

Sau vòng 4, i = 3 nên vòng while dừng, nối đuôi right[1:] = [37] không tính thêm.
- Hàm hiện tại trả về: ([10, 13, 14, 29, 37], 3).
- Thực tế có 4 phép so sánh.

## 2. Lỗi đặt bộ đếm

- Dòng làm số đếm thiếu là dòng `dem += 1` (dòng 9) nằm bên trong nhánh `if left[i] <= right[j]:`.
- Mọi phép so sánh mà `left[i] > right[j]` (chạy vào nhánh `else`, tức lấy phần tử từ `right`) đều bị bỏ sót không đếm.
- Cách sửa chỉ cần một dòng: chuyển `dem += 1` lên ngay trước câu lệnh `if` (trong vòng `while i < len(left) and j < len(right):`) để mỗi vòng lặp đều đếm đúng 1 phép so sánh dù sau đó lấy bên nào.

## 3. Cây chia 5 chuyến và các lần trộn bị bỏ sót

```text
[290, 250, 310, 250, 275]   -> merge([250, 290], [250, 275, 310]) : 4 phép so sánh
├── Trái: [290, 250]        -> merge([290], [250])                : 1 phép so sánh
│   ├── [290]               -> cơ sở: 0
│   └── [250]               -> cơ sở: 0
└── Phải: [310, 250, 275]   -> merge([310], [250, 275])           : 2 phép so sánh [BỊ BỎ SÓT]
    ├── [310]               -> cơ sở: 0
    └── [250, 275]          -> merge([250], [275])                : 1 phép so sánh [BỊ BỎ SÓT]
        ├── [250]           -> cơ sở: 0
        └── [275]           -> cơ sở: 0