# Phân tích lỗi: báo cáo số phép so sánh

## 1. Chạy tay `merge_dem` hiện tại

Dữ liệu: `left = [10, 14, 29]`, `right = [13, 37]`.

| Vòng | Cặp so sánh | Nhánh | `dem` sau vòng |
|---|---|---|---|
| 1 | `10 <= 13` | `if` (lấy bên trái) | 1 |
| 2 | `14 <= 13` | `else` (lấy bên phải) | 1 |
| 3 | `14 <= 37` | `if` (lấy bên trái) | 2 |
| 4 | `29 <= 37` | `if` (lấy bên trái) | 3 |

Sau vòng 4: `i = 3` (bên trái hết), thoát `while`, nối đuôi `37`. Kết quả `([10, 13, 14, 29, 37], 3)`.

Hàm trả về **3**, nhưng thật ra có **4** phép so sánh. Vòng 2 (`14` với `13`) đi nhánh `else` nên không được đếm.

## 2. Lỗi đặt bộ đếm

- Dòng gây thiếu: `dem += 1` nằm **bên trong** nhánh `if left[i] <= right[j]:`.
- Phép so sánh bị bỏ sót: mọi lần `left[i] > right[j]` (nhánh `else`, lấy phần tử bên phải).
- Cách sửa: đưa `dem += 1` **ra ngay trước `if`**, đầu thân `while`. Chỉ cần một dòng đó là đếm cả hai nhánh:

```python
while i < len(left) and j < len(right):
    dem += 1
    if left[i] <= right[j]:
        ...
```

## 3. Cây chia 5 chuyến và các lần trộn bị bỏ sót

Input: `[290, 250, 310, 250, 275]`. Mỗi nút ghi `(kết quả sau trộn, số phép so sánh thật, số mã cũ đóng góp)`.

```text
[290, 250, 310, 250, 275]  -- trộn #4: 4 so sánh  (mã cũ đếm 2)
├─ trái: [290, 250]        -- trộn #1: 1 so sánh  (mã cũ đếm 0)  ✗ không cộng
│  ├─ [290] (0)
│  └─ [250] (0)
└─ phải: [310, 250, 275]   -- trộn #3: 2 so sánh  (mã cũ đếm 0)  ✗ không cộng
   ├─ [310] (0)
   └─ [250, 275]           -- trộn #2: 1 so sánh  (mã cũ đếm 1)  ✗ cả nhánh phải bị bỏ
      ├─ [250] (0)
      └─ [275] (0)
```

Tổng thật: 1 + 1 + 2 + 4 = **8**.

Chi tiết từng lần trộn:

- Trộn #1: `[290]` với `250` → 1 so sánh (lấy phải). Mã cũ: 0 (nhánh `else`).
- Trộn #2: `[250]` với `[275]` → 1 so sánh (lấy trái). Mã cũ đếm 1, nhưng đây là nửa phải nên bị `merge_sort_dem` bỏ.
- Trộn #3: `[310]` với `[250, 275]` → 2 so sánh (đều lấy phải). Mã cũ: 0.
- Trộn #4 (gốc): `[250, 290]` với `[250, 275, 310]` → 4 so sánh (`250<=250` trái, `290>250` phải, `290>275` phải, `290<=310` trái). Mã cũ đếm 2 (chỉ hai lần lấy trái).

Các lần trộn mã cũ **không cộng** vào tổng: #1, #2, #3 (và #4 chỉ được 2/4).

## 4. Lỗi cộng số đếm

- Dòng gây bỏ sót: `return merged, dem_left + dem_merge` — thiếu `dem_right`.
- Đúng phải là: `return merged, dem_left + dem_right + dem_merge`.
- Khi bỏ số của mọi nửa phải, mỗi nút chỉ cộng nửa trái của nó và lần trộn tại nút đó. Số còn lại là tổng dọc theo **gai trái** của cây (nút gốc, nửa trái của gốc, nửa trái của nửa trái, … rồi dừng).
- Với 5 chuyến, chỉ còn lần trộn gốc (#4, mã cũ đếm 2) và lần trộn #1 (0) — ra đúng 2 như Console.
- Vì sao cỡ `n`: mỗi nút trên gai trái có kích thước `n + n/2 + n/4 + … ≈ 2n`; mỗi lần trộn mã cũ chỉ đếm nhánh lấy trái, tức khoảng một nửa số phép so sánh thật (≈ kích thước nút / 2). Tổng ≈ `n/2 + n/4 + n/8 + … ≈ n`. Vì vậy n = 4000 ra 3.987 và khi n gấp đôi thì số đếm cũng gấp đôi (tỉ lệ 2,01) — trông như O(n).

## 5. Số đếm sau khi sửa

Sau khi sửa hai chỗ:

- `merge_dem([10, 14, 29], [13, 37])` → `([10, 13, 14, 29, 37], 4)`.
- 5 chuyến: `([250, 250, 275, 290, 310], 8)`.

Đối chiếu cây chia ở câu 3: 1 (#1) + 1 (#2) + 2 (#3) + 4 (#4) = 8. Khớp đúng.

## 6. Trần số tầng × n

Với n = 4.000, số lần chia đôi tới 1:

```text
4000 → 2000 → 1000 → 500 → 250 → 125 → 62 → 31 → 15 → 7 → 3 → 1
```

Đó là 11 lần chia đôi thực hiện, và cây có **12 tầng** lần trộn (tầng gốc kích thước 4000, tầng cuối trộn các đoạn cỡ 1–2), vì `ceil(log2 4000) = 12`.

- Trần: 12 × 4000 = **48.000** phép so sánh.
- Số đếm thật: **42.768**.
- Nằm dưới trần: 48.000 − 42.768 = **5.232** phép so sánh (bằng khoảng 10,9% trần; đạt khoảng 89,1% trần). Số đếm thật nhỏ hơn trần vì mỗi lần trộn tối đa là `m − 1` phép so sánh chứ không phải `m`, và ở tầng thấp các đoạn ngắn nên tiết kiệm nhiều hơn.

## 7. Vì sao không tính phần nối đuôi

Phần nối đuôi (`result.extend(left[i:])`, `result.extend(right[j:])`) chỉ **chép** các phần tử còn lại của một bên đã xếp sẵn. Ở đó không hề so sánh hai phần tử dữ liệu nào với nhau, nên theo quy ước của Lesson 03 thì không tính là phép so sánh. Nếu không có quy ước này, số đếm sẽ phụ thuộc vào việc chép bao nhiêu phần tử chứ không phản ánh công của thuật toán xếp.

Nếu vẫn tính mỗi phần tử nối đuôi là một phép so sánh, trên 5 chuyến: 4 phần tử nối đuôi (#1: `290`; #2: `275`; #3: `310`; #4: `310`) → 8 + 4 = **12**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Số đếm mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Một bên rỗng: `merge_dem([], [1, 2, 3])` | 0 | `([1, 2, 3], 0)` |
| Bên trái hết trước: `merge_dem([1, 2], [3, 4])` | 2 (`1<=3`, `2<=3`) | `([1, 2, 3, 4], 2)` |
| Bên phải hết trước: `merge_dem([5, 6], [1, 2, 3])` | 3 (`5>1`, `5>2`, `5>3`) | `([1, 2, 3, 5, 6], 3)` |
| Có phần tử bằng nhau: `merge_dem([1, 2, 2], [2, 2, 3])` | 3 (`1<=2`, `2<=2`, `2<=2`) | `([1, 2, 2, 2, 2, 3], 3)` |

Cả bốn bộ đều khớp số đếm mong đợi.
