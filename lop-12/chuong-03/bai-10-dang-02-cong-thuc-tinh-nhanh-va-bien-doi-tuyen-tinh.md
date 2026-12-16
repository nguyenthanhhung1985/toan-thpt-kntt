# 🔹 Bài 10 (Lớp 12) – Dạng 02: Công thức tính nhanh, Biến đổi tuyến tính ($y = ax + b$) & Tìm ngược tần số

> **Mục tiêu:** Thành thạo công thức tính nhanh phương sai $S^2 = \dfrac{1}{n}\sum m_i c_i^2 - \bar{x}^2$, nắm vững quy luật thay đổi phương sai – độ lệch chuẩn khi **nhân/cộng toàn bộ số liệu** ($y_i = a x_i + b$) và giải bài toán tìm tần số bị ẩn.

---

## 1. Bảng công thức Tính nhanh & Biến đổi tuyến tính

| Công thức / Tính chất | Biểu thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Công thức tính nhanh Phương sai** | **$S^2 = \left(\dfrac{1}{n}\sum_{i=1}^k m_i c_i^2\right) - \bar{x}^2$** | Giúp tránh bình phương số lẻ $(c_i - \bar{x})^2$ khi $\bar{x}$ là phân số! |
| **Biến đổi tuyến tính** $y_i = a x_i + b$ | • Số trung bình: $\bar{y} = a\bar{x} + b$<br>• **Phương sai:** **$S_y^2 = a^2 \cdot S_x^2$**<br>• **Độ lệch chuẩn:** **$S_y = |a| \cdot S_x$** | **Hằng số cộng thêm $b$ hoàn toàn KHÔNG làm thay đổi $S^2$ hay $S$!** (Chỉ tịnh tiến cả mẫu sang phải/trái!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cộng thêm $b$ vào phương sai hoặc độ lệch chuẩn khi biến đổi $y = ax + b$:** Khi tăng mọi số liệu lên $10$ đơn vị, độ phân tán không đổi nên **$S$ và $S^2$ giữ nguyên**!
2. **Quên bình phương hệ số $a$ khi biến đổi phương sai:** Nếu nhân đôi mọi số liệu ($a = 2$), độ lệch chuẩn tăng gấp $2$ ($S_y = 2S_x$), còn **phương sai tăng gấp $2^2 = 4$ lần** ($S_y^2 = 4S_x^2$)!
3. **Ở công thức tính nhanh, quên bình phương $\bar{x}$:** Phải trừ đi $\bar{x}^2$, chứ không phải trừ $\bar{x}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Công thức tính nhanh phương sai)
Một mẫu số liệu ghép nhóm có cỡ mẫu $n = 20$ thỏa mãn $\sum_{i=1}^k m_i c_i = 600$ và $\sum_{i=1}^k m_i c_i^2 = 19\,200$ (với $c_i, m_i$ là giá trị đại diện và tần số nhóm $i$). Tính phương sai $S^2$ của mẫu số liệu đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính số trung bình cộng: $\bar{x} = \dfrac{1}{n}\sum m_i c_i = \dfrac{600}{20} = 30$.
- Áp dụng công thức tính nhanh phương sai:
  $$S^2 = \frac{1}{n}\sum m_i c_i^2 - \bar{x}^2 = \frac{19\,200}{20} - 30^2 = 960 - 900 = 60$$
- **Đáp số:** `60`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy biến đổi tuyến tính $y = ax + b$ cho độ lệch chuẩn)
Một mẫu số liệu ghép nhóm có phương sai bằng $S_x^2 = 16$. Nếu ta thực hiện phép biến đổi nhân mỗi giá trị trong mẫu với $3$ rồi cộng thêm $5$ (tức $y = 3x + 5$), thì **độ lệch chuẩn mới** $S_y$ của mẫu số liệu thu được bằng bao nhiêu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Từ phương sai ban đầu $S_x^2 = 16 \Rightarrow$ độ lệch chuẩn ban đầu là $S_x = \sqrt{16} = 4$.
- Khi biến đổi tuyến tính $y = 3x + 5$:
  + Hằng số $+5$ chỉ dịch chuyển toàn bộ dữ liệu lên $5$ đơn vị, **không ảnh hưởng** tới độ phân tán.
  + Hệ số nhân $3$ làm độ lệch chuẩn nhân theo $|3| = 3$:
    $$S_y = |3| \cdot S_x = 3 \cdot 4 = 12$$
  *(Hoặc tính phương sai mới $S_y^2 = 3^2 \cdot 16 = 144 \Rightarrow S_y = \sqrt{144} = 12$).*
- **Đáp số:** `12` *(Bẫy: cộng thêm $5$ thành $17$, hoặc lấy $3 \cdot 16 = 48$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Biến đổi phương sai khi đổi đơn vị & dịch chuyển đồng loạt)
Một mẫu số liệu ghép nhóm đo chiều dài sản phẩm (tính bằng $\text{cm}$) có phương sai là $S^2 = 25$. Nếu giữ nguyên tần số các nhóm nhưng nhân tất cả các đầu mút của các nhóm với $2$ rồi tăng thêm $10$ đơn vị, thì **phương sai mới** của mẫu số liệu ghép nhóm thu được bằng bao nhiêu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khi các đầu mút của nhóm biến đổi theo quy luật $y = 2x + 10$ thì giá trị đại diện $c_i$ cũng biến đổi thành $c'_i = 2c_i + 10$.
- Áp dụng tính chất phương sai của biến đổi tuyến tính ($a = 2,\; b = 10$):
  $$S_y^2 = a^2 \cdot S_x^2 = 2^2 \cdot 25 = 4 \cdot 25 = 100$$
- **Đáp số:** `100` *(Bẫy: quên bình phương $a = 2$ nên ra `50`, hoặc cộng thêm $10$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tần số bị ẩn $a, b$ rồi tính phương sai)
Cho mẫu số liệu ghép nhóm có cỡ mẫu $n = 20$ và số trung bình cộng là $\bar{x} = 27$ như bảng dưới đây (trong đó $a, b$ là các số nguyên dương):

| Nhóm giá trị | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ |
|---|---|---|---|
| **Tần số** | $a$ | $10$ | $b$ |

Tính **phương sai** $S^2$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giá trị đại diện của $3$ nhóm lần lượt là $15;\; 25;\; 35$.
- Lập hệ phương trình từ cỡ mẫu $n = 20$ và số trung bình $\bar{x} = 27$:
  $$\begin{cases} a + 10 + b = 20 \\ \dfrac{15a + 25\cdot 10 + 35b}{20} = 27 \end{cases} \Leftrightarrow \begin{cases} a + b = 10 \\ 15a + 35b = 540 - 250 = 290 \end{cases}$$
- Thay $b = 10 - a$ vào phương trình dưới:
  $$15a + 35(10 - a) = 290 \Leftrightarrow -20a + 350 = 290 \Leftrightarrow 20a = 60 \Leftrightarrow a = 3 \Rightarrow b = 7$$
- Tính phương sai $S^2$ với các tần số $3;\; 10;\; 7$:
  $$S^2 = \frac{3(15 - 27)^2 + 10(25 - 27)^2 + 7(35 - 27)^2}{20} = \frac{3\cdot 144 + 10\cdot 4 + 7\cdot 64}{20} = \frac{432 + 40 + 448}{20} = \frac{920}{20} = 46$$
- **Đáp số:** `46`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 10 – Dạng 02: Công thức tính nhanh & Biến đổi tuyến tính (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2, 3 tôi có bỏ qua hằng số cộng thêm b khi tính S² và S không, và có phân biệt đúng hệ số nhân a² (với S²) vs |a| (với S) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu chuyển toàn bộ một mẫu số liệu từ đơn vị cm (phương sai S² = 100) sang đơn vị mét (chia cho 100) thì phương sai và độ lệch chuẩn mới lần lượt bằng bao nhiêu?
```
