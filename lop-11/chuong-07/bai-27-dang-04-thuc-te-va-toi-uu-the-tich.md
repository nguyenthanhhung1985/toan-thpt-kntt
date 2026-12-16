# 🔹 Bài 27 (Lớp 11) – Dạng 04: Bài toán thực tế & Tối ưu thể tích (Bài 7.32 SGK)

> **Mục tiêu:** Vận dụng các công thức thể tích để giải quyết trọn vẹn bài toán thực tế trong SGK Kết nối tri thức (chọn công suất điều hòa theo thể tích phòng, tính dung tích thùng chứa hình chóp cụt đều, cắt tôn gò hộp không nắp `Bài 7.32` và tìm kích thước cắt để thể tích đạt cực đại).

---

## 1. Bảng chuyển hóa mô hình thực tế Bài 27 SGK

| Bài toán thực tế (SGK KNTT) | Mô hình hình học | Công thức & Lưu ý đơn vị |
|---|---|---|
| **Chọn công suất máy điều hòa** *(Hoạt động mở đầu tr. 61)* | Phòng học hình hộp chữ nhật $a \times b \times c$ | $V = a\cdot b\cdot c\ (\text{m}^3)$; Công suất $= V \times 200\text{ (BTU)}$ *(hoặc tra theo quy chuẩn đề bài)*. |
| **Thùng/xô chứa nước hình chóp cụt đều** | Chóp cụt tứ giác đều đáy $a, b$, cao $h$ | $V = \dfrac{1}{3}h(a^2 + ab + b^2)$; nhớ đổi **$1\text{ dm}^3 = 1\text{ lít}$** ($1\text{ m}^3 = 1000\text{ lít}$). |
| **Cắt $4$ góc tấm tôn vuông cạnh $L$ gò thành hộp không nắp** (`Bài 7.32`) | Cắt $4$ hình vuông cạnh $x$ ở $4$ góc ($0 < x < \dfrac{L}{2}$) | Đáy hộp là hình vuông cạnh **$L - 2x$**, chiều cao **$x$** $\Rightarrow V(x) = x(L - 2x)^2$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở bài toán cắt tôn gò hộp (`Bài 7.32`), trừ nhầm cạnh đáy thành $L - x$:** Vì cắt bỏ cả **hai góc ở hai đầu mỗi cạnh**, nên cạnh đáy còn lại của hộp phải là **$L - 2x$**!
2. **Quên đổi đơn vị thể tích sang lít:** $1\text{ m}^3 = 1000\text{ dm}^3 = 1000\text{ lít}$, còn $1\text{ lít} = 1\text{ dm}^3 = 1000\text{ cm}^3$.
3. **Ở bài toán tìm $x$ để $V(x) = x(L - 2x)^2$ lớn nhất:** Không cân bằng hệ số khi dùng bất đẳng thức Cô-si ($x$ và $L - 2x$ chưa triệt tiêu $x$ khi cộng lại; phải nhân thêm $4$ để tạo $4x + (L - 2x) + (L - 2x) = 2L$ không đổi!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Tính công suất điều hòa cho phòng học — SGK tr. 61)
Một phòng học có dạng hình hộp chữ nhật với chiều dài $8\text{ m}$, chiều rộng $6\text{ m}$ và chiều cao $3{,}5\text{ m}$. Theo hướng dẫn kỹ thuật, mỗi mét khối của căn phòng cần công suất điều hòa khoảng $200\text{ BTU}$. Tính tổng công suất điều hòa cần thiết cho phòng học đó (đơn vị BTU).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Thể tích phòng học hình hộp chữ nhật là:
  $$V = 8 \cdot 6 \cdot 3{,}5 = 168\text{ (m}^3)$$
- Tổng công suất điều hòa cần thiết:
  $$\text{Công suất} = 168 \cdot 200 = 33\,600\text{ (BTU)}$$
- **Đáp số:** `33600`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Dung tích thùng chứa hình chóp cụt đều)
Một thùng đựng nước bằng nhựa đặt thẳng đứng có dạng hình chóp cụt tứ giác đều với cạnh đáy dưới bằng $2\text{ dm}$, cạnh đáy trên bằng $4\text{ dm}$ và chiều cao của thùng bằng $3\text{ dm}$. Khi đổ đầy nước vào thùng thì thùng chứa được tối đa bao nhiêu lít nước *(biết $1\text{ dm}^3 = 1\text{ lít}$)*?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Diện tích đáy trên và đáy dưới: $S = 4^2 = 16\text{ (dm}^2)$, $S' = 2^2 = 4\text{ (dm}^2)$.
- Thể tích của thùng (chóp cụt tứ giác đều):
  $$V = \frac{1}{3} \cdot 3 \cdot \left(16 + \sqrt{16 \cdot 4} + 4\right) = 16 + 8 + 4 = 28\text{ (dm}^3)$$
- Do $1\text{ dm}^3 = 1\text{ lít}$ nên thùng chứa được tối đa $28$ lít nước.
- **Đáp số:** `28`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Cắt tấm tôn gò hộp không nắp — Bài 7.32 SGK)
Từ một tấm tôn hình vuông có cạnh $8\text{ dm}$, bác Hùng cắt bỏ bốn hình vuông bằng nhau cạnh $x$ ($\text{dm}$, $0 < x < 4$) ở bốn góc, rồi gập lên thành một chiếc hộp hình hộp chữ nhật không nắp. Khi chọn $x = 1{,}5\text{ dm}$, tính thể tích của chiếc hộp gò được (đơn vị $\text{dm}^3$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Sau khi cắt bỏ $4$ hình vuông cạnh $x$ ở $4$ góc và gập mép lên, chiếc hộp tạo thành là hình hộp chữ nhật có:
  + Đáy là hình vuông cạnh: $8 - 2x = 8 - 2 \cdot 1{,}5 = 5\text{ (dm)}$.
  + Chiều cao của hộp là: $x = 1{,}5\text{ (dm)}$.
- Thể tích chiếc hộp là:
  $$V = 5^2 \cdot 1{,}5 = 25 \cdot 1{,}5 = 37{,}5\text{ (dm}^3)$$
- **Đáp số:** `37,5` *(Bẫy: trừ nhầm thành $8 - 1{,}5 = 6{,}5$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tối ưu thể tích chiếc hộp gò từ tấm tôn)
Từ một tấm tôn hình vuông có cạnh $12\text{ dm}$, bác Hùng cắt bỏ bốn hình vuông bằng nhau cạnh $x$ ($\text{dm}$, $0 < x < 6$) ở bốn góc rồi gập thành chiếc hộp hình hộp chữ nhật không nắp. Hỏi bác Hùng cần chọn $x$ bằng bao nhiêu $\text{dm}$ để thể tích chiếc hộp tạo thành là **lớn nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chiếc hộp có đáy là hình vuông cạnh $12 - 2x$ và chiều cao $x$, nên thể tích hộp theo $x$ là:
  $$V(x) = x(12 - 2x)^2\quad (0 < x < 6)$$
- Viết lại để cân bằng tổng cho $3$ số dương trong bất đẳng thức Cô-si (AM-GM):
  $$V(x) = \frac{1}{4} \cdot (4x) \cdot (12 - 2x) \cdot (12 - 2x)$$
- Áp dụng bất đẳng thức Cô-si cho $3$ số dương $4x,\; (12 - 2x),\; (12 - 2x)$:
  $$(4x)(12 - 2x)(12 - 2x) \le \left(\frac{4x + (12 - 2x) + (12 - 2x)}{3}\right)^3 = \left(\frac{24}{3}\right)^3 = 8^3 = 512$$
  Suy ra $V(x) \le \dfrac{512}{4} = 128\text{ (dm}^3)$.
- Dấu bằng xảy ra (thể tích đạt lớn nhất) khi và chỉ khi:
  $$4x = 12 - 2x \Leftrightarrow 6x = 12 \Leftrightarrow x = 2\text{ (dm)}$$
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 27 – Dạng 04: Thực tế & Tối ưu thể tích (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tính đúng cạnh đáy hộp là (8 - 2x) thay vì (8 - x) không; ở Câu 4 tôi có biết cách nhân thêm hệ số 4 để triệt tiêu x khi dùng bất đẳng thức Cô-si 3 số không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu áp dụng kết quả Câu 4 cho tấm tôn cạnh 8 dm ở Bài 7.32 SGK thì cắt góc x bằng bao nhiêu dm để thể tích hộp lớn nhất?
```
