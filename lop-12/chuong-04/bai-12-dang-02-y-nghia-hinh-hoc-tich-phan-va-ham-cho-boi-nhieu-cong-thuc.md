# 🔹 Bài 12 (Lớp 12) – Dạng 02: Ý nghĩa hình học & Tích phân hàm trị tuyệt đối, hàm nhiều nhánh

> **Mục tiêu:** Vận dụng ý nghĩa hình học để tính nhanh các tích phân gắn với **nửa đường tròn, hình thang, tam giác** (`Bài 4.8` SGK); tách khoảng chuẩn xác để tính tích phân hàm **trị tuyệt đối** (`Bài 4.11`), hàm nhiều nhánh và hàm có tính đối xứng trên $[-a; a]$.

---

## 1. Bảng kỹ năng xử lý Hình học & Tách cận tích phân

| Dạng bài | Cách giải chuẩn | Ví dụ / Công thức nhớ nhanh |
|---|---|---|
| **Ý nghĩa hình học:** $\displaystyle\int_a^b f(x)\,dx$ *(với $f(x) \ge 0$)* | Bằng **diện tích hình thang cong** giới hạn bởi $y = f(x)$, $Ox$, $x = a$, $x = b$. | $\displaystyle\int_{-R}^R \sqrt{R^2 - x^2}\,dx = \mathbf{\frac{1}{2}\pi R^2}$ *(diện tích nửa hình tròn bán kính $R$!)*. |
| **Hàm trị tuyệt đối:** $\displaystyle\int_a^b |f(x)|\,dx$ | 1. Giải $f(x) = 0$ tìm nghiệm $x_i \in (a; b)$.<br>2. Xét dấu và tách cận phá trị tuyệt đối từng đoạn. | Hoặc trên từng đoạn không đổi dấu, có thể lấy $\left|\int_{x_i}^{x_{i+1}} f(x)\,dx\right|$ rồi cộng lại! |
| **Hàm cho bởi $2$ công thức** | Chèn mốc chia nhánh $c \in (a; b)$ vào tích phân: $\int_a^b = \int_a^c + \int_c^b$ | Nhánh $x < c$ dùng công thức dưới; nhánh $x \ge c$ dùng công thức trên. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $\int_{-2}^2 \sqrt{4 - x^2}\,dx = \pi R^2$ (cả hình tròn):** Đường $y = +\sqrt{4 - x^2} \ge 0$ chỉ là **nửa trên** của hình tròn, nên diện tích là **$\dfrac{1}{2}\pi R^2 = 2\pi$**!
2. **Quên phá trị tuyệt đối khi tính $\int_0^2 |3x^2 - 3|\,dx$:** Lấy thẳng tích phân không có trị tuyệt đối sẽ làm phần âm và phần dương triệt tiêu nhau!
3. **Khi thay cận vào hàm $2$ nhánh:** Thay nhầm công thức của nhánh này vào cận của nhánh kia.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Ý nghĩa hình học nửa đường tròn — Bài 4.8 SGK)
Dựa vào ý nghĩa hình học của tích phân, khi tính $I = \displaystyle\int_{-2}^2 \left(3 + \sqrt{4 - x^2}\right)\,dx$, kết quả viết được dưới dạng $a + b\pi$ (với $a, b$ là các số nguyên). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tách tích phân thành hai phần có ý nghĩa hình học rõ ràng trên $[-2; 2]$:
  $$I = \int_{-2}^2 3\,dx + \int_{-2}^2 \sqrt{4 - x^2}\,dx$$
- Phần 1: $\displaystyle\int_{-2}^2 3\,dx = 3\big(2 - (-2)\big) = 12$ (diện tích hình chữ nhật đáy $4$, cao $3$).
- Phần 2: Đồ thị $y = \sqrt{4 - x^2}$ trên $[-2; 2]$ là **nửa trên hình tròn** tâm $O$, bán kính $R = 2$, nên tích phân bằng diện tích nửa hình tròn:
  $$\int_{-2}^2 \sqrt{4 - x^2}\,dx = \frac{1}{2} \pi R^2 = \frac{1}{2}\pi \cdot 2^2 = 2\pi$$
- Vậy $I = 12 + 2\pi \Rightarrow a = 12,\; b = 2 \Rightarrow a + b = 12 + 2 = 14$.
- **Đáp số:** `14`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tích phân hàm chứa dấu giá trị tuyệt đối — Bài 4.11 SGK)
Tính giá trị của tích phân $I = \displaystyle\int_0^2 \left|3x^2 - 3\right|\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giải $3x^2 - 3 = 0 \Leftrightarrow x = 1 \in [0; 2]$ (loại $x = -1$).
- Xét dấu biểu thức $3x^2 - 3$ trên $[0; 2]$ để phá trị tuyệt đối:
  + Trên $[0; 1]$: $3x^2 - 3 \le 0 \Rightarrow |3x^2 - 3| = 3 - 3x^2$.
  + Trên $[1; 2]$: $3x^2 - 3 \ge 0 \Rightarrow |3x^2 - 3| = 3x^2 - 3$.
- Tách cận tại $x = 1$:
  $$I = \int_0^1 (3 - 3x^2)\,dx + \int_1^2 (3x^2 - 3)\,dx = \Big.(3x - x^3)\Big|_0^1 + \Big.(x^3 - 3x)\Big|_1^2$$
  $$= (3 - 1) + \big[(8 - 6) - (1 - 3)\big] = 2 + (2 - (-2)) = 2 + 4 = 6$$
- **Đáp số:** `6` *(Bẫy: quên phá trị tuyệt đối tính ra $8 - 6 = 2$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Tích phân hàm số cho bởi $2$ công thức)
Cho hàm số $f(x) = \begin{cases} 3x^2 + 1 & \text{khi } x \ge 1 \\ 4x & \text{khi } x < 1 \end{cases}$ (hàm số liên tục trên $\mathbb{R}$). Tính tích phân $I = \displaystyle\int_0^2 f(x)\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tách cận tích phân tại điểm chuyển nhánh $x = 1 \in (0; 2)$:
  $$I = \int_0^1 f(x)\,dx + \int_1^2 f(x)\,dx$$
- Trên $[0; 1]$ ($x < 1$) thay $f(x) = 4x$; trên $[1; 2]$ ($x \ge 1$) thay $f(x) = 3x^2 + 1$:
  $$I = \int_0^1 4x\,dx + \int_1^2 (3x^2 + 1)\,dx = \Big.2x^2\Big|_0^1 + \Big.(x^3 + x)\Big|_1^2$$
  $$= (2 - 0) + \big[(8 + 2) - (1 + 1)\big] = 2 + 8 = 10$$
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tính chất đối xứng cận $[-a; a]$)
Cho hàm số $y = f(x)$ liên tục trên $\mathbb{R}$ và thỏa mãn điều kiện $f(x) + f(-x) = 4x^2 + 2$ với mọi $x \in \mathbb{R}$. Tính tích phân $I = \displaystyle\int_{-3}^3 f(x)\,dx$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $I = \displaystyle\int_{-3}^3 f(x)\,dx$. Do tính chất đối xứng trên đoạn $[-3; 3]$, nếu đổi $x$ thành $-x$ (khi $x$ chạy từ $-3 \to 3$ thì $-x$ chạy từ $3 \to -3$ và diện tích hình thang cong không đổi) ta cũng có:
  $$I = \int_{-3}^3 f(-x)\,dx$$
  *(Có thể kiểm chứng bằng cách tách $\int_{-3}^3 f(-x)dx = \int_{-3}^0 f(-x)dx + \int_0^3 f(-x)dx = \int_0^3 f(t)dt + \int_{-3}^0 f(t)dt = \int_{-3}^3 f(t)dt$).*
- Cộng hai đẳng thức tích phân lại:
  $$2I = \int_{-3}^3 \big[f(x) + f(-x)\big]\,dx = \int_{-3}^3 (4x^2 + 2)\,dx = \left.\left(\frac{4}{3}x^3 + 2x\right)\right|_{-3}^3$$
  $$= (36 + 6) - (-36 - 6) = 42 - (-42) = 84$$
- Suy ra $I = \dfrac{84}{2} = 42$.
- **Đáp số:** `42`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 12 – Dạng 02: Ý nghĩa hình học & Hàm trị tuyệt đối (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có nhớ diện tích của √(4 - x²) là NỬA hình tròn chứ không phải cả hình tròn không, và ở Câu 2 có tách đúng cận tại nghiệm x = 1 để đổi dấu biểu thức trong |...| không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: dựa vào ý nghĩa hình học, giá trị của tích phân ∫₀³ (2x + 1)dx bằng diện tích của hình thang nào và có kích thước hai đáy, chiều cao bằng bao nhiêu?
```
