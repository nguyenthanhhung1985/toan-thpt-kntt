# 🔹 Bài 14 – Dạng 02: Phương sai, Độ lệch chuẩn & So sánh độ ổn định

> **Mục tiêu:** Tính chính xác phương sai $s^2$ và độ lệch chuẩn $s$ (luôn chia cho $n$, không chia cho $n - 1$), biết dùng máy tính bỏ túi đọc đúng ký hiệu $\sigma_x$ và vận dụng tính chất biến đổi tuyến tính $y_i = ax_i + b$.

---

## 1. Công thức chuẩn SGK Toán 10 KNTT & Quy trình tính
- **Phương sai ($s^2$) của mẫu số liệu cỡ $n$:**
  + Dạng liệt kê $x_1, x_2, \dots, x_n$:
    $$s^2 = \frac{1}{n}\left[(x_1 - \overline{x})^2 + (x_2 - \overline{x})^2 + \dots + (x_n - \overline{x})^2\right] = \frac{1}{n}\left(x_1^2 + \dots + x_n^2\right) - \overline{x}^2$$
  + Dạng bảng tần số (giá trị $x_i$ với tần số $n_i$, $n = \sum n_i$):
    $$s^2 = \frac{1}{n}\sum_{i=1}^k n_i(x_i - \overline{x})^2 = \left(\frac{1}{n}\sum_{i=1}^k n_i x_i^2\right) - \overline{x}^2$$
- **Độ lệch chuẩn ($s$):** $s = \sqrt{s^2}$.
- **Ý nghĩa so sánh:** Hai mẫu có cùng (hoặc xấp xỉ) số trung bình $\overline{x}$, mẫu nào có $s^2$ và $s$ **nhỏ hơn** thì số liệu **ổn định hơn, đồng đều hơn**.
- **Tính chất biến đổi tuyến tính ($y_i = ax_i + b$):**
  $$\overline{y} = a\overline{x} + b; \qquad s_y^2 = a^2 s_x^2; \qquad s_y = |a|\,s_x$$
  *(Cộng thêm hằng số $b$ chỉ làm dịch chuyển toàn mẫu, **không** làm thay đổi phương sai và độ lệch chuẩn).*

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Chia cho $n - 1$ thay vì chia cho $n$ (hoặc đọc nhầm màn hình Casio):** Công thức chuẩn Toán 10 KNTT chia cho **$n$**. Khi dùng máy tính cầm tay (Casio `fx-580VN X`, `fx-880BTG`), phải đọc **`σ²x` / `σx`**, **TUYỆT ĐỐI KHÔNG** đọc `s²x` / `sx` (vì máy tính dùng ký hiệu `s` cho công thức chia $n - 1$)!
2. **Chia cho số cột của bảng tần số thay vì tổng tần số $n$:** Ví dụ bảng có $4$ cột điểm nhưng tổng số học sinh là $n = 10$ thì phải nhân mỗi bình phương với tần số $n_i$ rồi chia cho **$10$** (không chia cho $4$).
3. **Nhầm lẫn giữa phương sai $s^2$ và độ lệch chuẩn $s$:** Đề cho $s_x = 3$ nhưng khi tính $s_y^2 = a^2 s_x^2$ lại quên bình phương $3^2 = 9$, hoặc tính nhầm $s_y^2 = a s_x^2 + b$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Mẫu liệt kê)
Tính phương sai $s^2$ của mẫu số liệu gồm $5$ số sau: $2;\; 4;\; 6;\; 8;\; 10$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Số trung bình cộng: $\overline{x} = \dfrac{2 + 4 + 6 + 8 + 10}{5} = 6$.
- Áp dụng công thức phương sai (chia cho $n = 5$):
  $$s^2 = \frac{(2 - 6)^2 + (4 - 6)^2 + (6 - 6)^2 + (8 - 6)^2 + (10 - 6)^2}{5} = \frac{16 + 4 + 0 + 4 + 16}{5} = \frac{40}{5} = 8$$
- **Đáp số:** `8` *(Bẫy: chia nhầm cho $n - 1 = 4$ sẽ ra sai thành `10`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy bảng tần số)
Điểm kiểm tra của $10$ học sinh một tổ được thống kê trong bảng tần số sau:

| Điểm ($x_i$) | $6$ | $7$ | $9$ | $10$ |
|---|---|---|---|---|
| Số học sinh ($n_i$) | $2$ | $3$ | $3$ | $2$ |

Tính phương sai $s^2$ của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Cỡ mẫu: $n = 2 + 3 + 3 + 2 = 10$.
- Số trung bình cộng:
  $$\overline{x} = \frac{6\cdot 2 + 7\cdot 3 + 9\cdot 3 + 10\cdot 2}{10} = \frac{12 + 21 + 27 + 20}{10} = \frac{80}{10} = 8$$
- Phương sai của mẫu số liệu:
  $$s^2 = \frac{2(6 - 8)^2 + 3(7 - 8)^2 + 3(9 - 8)^2 + 2(10 - 8)^2}{10} = \frac{2\cdot 4 + 3\cdot 1 + 3\cdot 1 + 2\cdot 4}{10} = \frac{22}{10} = 2{,}2$$
- **Đáp số:** `2,2` *(Bẫy: quên nhân tần số $n_i$, chia cho số cột $4$, hoặc chia cho $n - 1 = 9$ đều dẫn tới đáp số sai).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / So sánh độ ổn định của hai vận động viên)
Để chọn một vận động viên bắn cung tham gia giải đấu, huấn luyện viên thống kê điểm số qua $5$ lượt bắn thử của An và Bình như sau:
- **An:** $8;\; 9;\; 9;\; 9;\; 10$
- **Bình:** $6;\; 8;\; 9;\; 11;\; 11$

Biết cả hai vận động viên có cùng điểm trung bình $\overline{x} = 9$. Tính hiệu phương sai $s_{\text{Bình}}^2 - s_{\text{An}}^2$ (số càng dương chứng tỏ An bắn ổn định hơn Bình nhiều hơn).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính phương sai của An ($\overline{x} = 9, n = 5$):
  $$s_{\text{An}}^2 = \frac{(8 - 9)^2 + 3(9 - 9)^2 + (10 - 9)^2}{5} = \frac{1 + 0 + 1}{5} = \frac{2}{5} = 0{,}4$$
- Tính phương sai của Bình ($\overline{x} = 9, n = 5$):
  $$s_{\text{Bình}}^2 = \frac{(6 - 9)^2 + (8 - 9)^2 + (9 - 9)^2 + 2(11 - 9)^2}{5} = \frac{9 + 1 + 0 + 8}{5} = \frac{18}{5} = 3{,}6$$
- Hiệu phương sai là: $s_{\text{Bình}}^2 - s_{\text{An}}^2 = 3{,}6 - 0{,}4 = 3{,}2$. *(An ổn định hơn hẳn dù hai người có cùng điểm trung bình `9`).*
- **Đáp số:** `3,2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Biến đổi tuyến tính $y_i = ax_i + b$)
Cho mẫu số liệu $x_1, x_2, \dots, x_n$ có số trung bình $\overline{x} = 5$ và độ lệch chuẩn $s_x = 3$. Tạo một mẫu số liệu mới bằng cách biến đổi từng giá trị theo công thức $y_i = 2x_i + 10$ ($i = 1, 2, \dots, n$). Tính tổng $\overline{y} + s_y^2$ của mẫu số liệu mới.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Áp dụng tính chất biến đổi tuyến tính $y_i = ax_i + b$ (với $a = 2,\; b = 10$):
  + Số trung bình mới bị tịnh tiến và nhân theo $a, b$:
    $$\overline{y} = 2\overline{x} + 10 = 2\cdot 5 + 10 = 20$$
  + Phương sai mới **không** bị ảnh hưởng bởi hằng số cộng $+10$, và nhân lên theo $a^2$:
    $$s_y^2 = a^2 s_x^2 = 2^2 \cdot 3^2 = 4 \cdot 9 = 36$$
    *(Kiểm chứng nhanh bằng định nghĩa: $y_i - \overline{y} = (2x_i + 10) - (2\overline{x} + 10) = 2(x_i - \overline{x}) \Rightarrow (y_i - \overline{y})^2 = 4(x_i - \overline{x})^2$).*
- Tổng cần tìm là $\overline{y} + s_y^2 = 20 + 36 = 56$.
- **Đáp số:** `56` *(Bẫy: cộng nhầm $+10$ vào phương sai, hoặc nhầm $s_y^2 = 2s_x$, hoặc quên bình phương $s_x = 3$ lên thành $s_x^2 = 9$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 14 – Dạng 02: Phương sai & Độ lệch chuẩn (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có chia đúng cho n (chứ không phải n - 1 hay số cột bảng) không, có phân biệt đúng giữa phương sai s^2 và độ lệch chuẩn s không, hay ở Câu 4 có nhớ rằng hằng số cộng b không làm đổi phương sai không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính độ lệch chuẩn từ bảng tần số hoặc bài toán tính tổng các bình phương x_i^2 từ s^2 và x̄ để tôi luyện tiếp.
```
