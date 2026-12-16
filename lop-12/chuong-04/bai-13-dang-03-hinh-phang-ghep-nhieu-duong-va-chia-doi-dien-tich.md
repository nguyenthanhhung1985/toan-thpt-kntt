# 🔹 Bài 13 (Lớp 12) – Dạng 03: Hình phẳng ghép nhiều đường (Tiếp tuyến – Parabol) & Tham số tỉ số diện tích

> **Mục tiêu:** Giải quyết nhóm bài toán phân loại trong đề thi: tìm tham số chia hình phẳng theo **tỉ số diện tích** cho trước, và tính diện tích hình phẳng giới hạn bởi **Parabol và các đường tiếp tuyến** của nó.

---

## 1. Bảng công thức chuẩn Diện tích Parabol & Tiếp tuyến

| Mô hình hình phẳng | Công thức / Kỹ thuật giải nhanh | Ghi nhớ kiểm chứng |
|---|---|---|
| **Parabol $y = a - x^2$ cắt bởi $y = m$** ($m < a$) | Giao điểm $x = \pm\sqrt{a - m}$ $\Rightarrow S_{\text{trên}} = \dfrac{4}{3}(a - m)^{\frac{3}{2}}$ | Dùng để thiết lập tỉ số diện tích với $S_{\text{toàn phần}} = \dfrac{4}{3} a^{\frac{3}{2}}$ cực nhanh! |
| **Hình phẳng giữa Parabol $y = ax^2 + bx + c$ và tiếp tuyến tại $M(x_0; y_0)$ với đường $x = \alpha$** | Hiệu hai hàm luôn gom thành bình phương đúng: **$a(x - x_0)^2$**! | $S = \left\|\displaystyle\int_{\alpha}^{x_0} a(x - x_0)^2\,dx\right\| = \dfrac{|a|\cdot |x_0 - \alpha|^3}{3}$. |
| **Giữa Parabol và $2$ tiếp tuyến tại $A(x_1; y_1),\; B(x_2; y_2)$** | Giao điểm $2$ tiếp tuyến luôn có hoành độ **$x_C = \dfrac{x_1 + x_2}{2}$**! | Tách tại $x_C$: $S = \displaystyle\int_{x_1}^{x_C} |a|(x - x_1)^2\,dx + \int_{x_C}^{x_2} |a|(x - x_2)^2\,dx$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở bài toán chia hình phẳng bởi $y = m$:** Tính nhầm cận tích phân theo $x$ mà lại lấy tích phân theo $x$ từ $-2$ đến $2$ (thay vì $-\sqrt{4 - m}$ đến $\sqrt{4 - m}$!).
2. **Viết sai phương trình tiếp tuyến của Parabol tại $M(x_0; y_0)$:** Công thức chuẩn là $y = y'(x_0)(x - x_0) + y_0$.
3. **Khi Parabol và hai tiếp tuyến khép kín ở Câu 4:** Quên tách tích phân tại hoành độ giao điểm $x_C = \dfrac{x_1 + x_2}{2}$ của hai tiếp tuyến!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tìm cận $k > 0$ biết diện tích)
Tìm số thực dương $k > 0$ sao cho diện tích hình phẳng giới hạn bởi parabol $y = 3x^2$, trục hoành $Ox$, trục tung $x = 0$ và đường thẳng $x = k$ bằng $27$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $3x^2 \ge 0$ trên $[0; k]$ nên:
  $$S = \int_0^k 3x^2\,dx = \Big.x^3\Big|_0^k = k^3$$
- Theo giả thiết $k^3 = 27 \Leftrightarrow k = 3$.
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Đường thẳng $y = m$ chia diện tích Parabol theo tỉ lệ $1 : 7$)
Cho hình phẳng $(H)$ giới hạn bởi parabol $y = 4 - x^2$ và trục hoành $Ox$. Đường thẳng $y = m$ ($0 < m < 4$) chia hình $(H)$ thành hai phần sao cho diện tích phần phía trên đường thẳng $y = m$ bằng $\dfrac{1}{8}$ diện tích hình $(H)$. Tìm giá trị của $m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Tính diện tích toàn phần $(H)$:** Giao với $Ox$ là $x = \pm 2$:
  $$S_{(H)} = \int_{-2}^2 (4 - x^2)\,dx = 2\left.\left(4x - \frac{x^3}{3}\right)\right|_0^2 = 2\left(8 - \frac{8}{3}\right) = \frac{32}{3}$$
- **Tính diện tích phần phía trên $y = m$:** Giao điểm $4 - x^2 = m \Leftrightarrow x = \pm\sqrt{4 - m}$.
  $$S_{\text{trên}} = 2\int_0^{\sqrt{4 - m}} (4 - m - x^2)\,dx = 2\left((4 - m)\sqrt{4 - m} - \frac{(4 - m)\sqrt{4 - m}}{3}\right) = \frac{4}{3}(4 - m)^{\frac{3}{2}}$$
- Theo giả thiết $S_{\text{trên}} = \dfrac{1}{8} S_{(H)}$:
  $$\frac{4}{3}(4 - m)^{\frac{3}{2}} = \frac{1}{8}\cdot \frac{32}{3} = \frac{4}{3} \Leftrightarrow (4 - m)^{\frac{3}{2}} = 1 \Leftrightarrow 4 - m = 1 \Leftrightarrow m = 3$$
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Diện tích giữa Parabol, Tiếp tuyến tại $M(3; 9)$ và trục tung $Oy$)
Cho parabol $(P): y = x^2$. Viết phương trình tiếp tuyến $d$ của $(P)$ tại điểm $M(3; 9)$. Tính diện tích hình phẳng giới hạn bởi parabol $(P)$, tiếp tuyến $d$ và trục tung $Oy$ ($x = 0$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đạo hàm $y' = 2x \Rightarrow$ hệ số góc tiếp tuyến tại $M(3; 9)$ là $y'(3) = 6$.
- Phương trình tiếp tuyến $d$: $y = 6(x - 3) + 9 \Leftrightarrow y = 6x - 9$.
- Diện tích hình phẳng giới hạn bởi $(P)$, $d$ ($x$ từ $0$ đến hoành độ tiếp điểm $x = 3$) là:
  $$S = \int_0^3 \left|x^2 - (6x - 9)\right|\,dx = \int_0^3 (x - 3)^2\,dx = \left.\frac{(x - 3)^3}{3}\right|_0^3 = 0 - \frac{(-3)^3}{3} = 9$$
- **Đáp số:** `9`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hình phẳng giới hạn bởi Parabol và hai tiếp tuyến)
Cho parabol $(P): y = x^2$. Gọi $d_1$ và $d_2$ lần lượt là hai tiếp tuyến của $(P)$ tại gốc tọa độ $A(0; 0)$ và tại điểm $B(3; 9)$. Tính diện tích hình phẳng giới hạn bởi parabol $(P)$ và hai tiếp tuyến $d_1, d_2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Lập phương trình hai tiếp tuyến (với $y' = 2x$):
  + Tại $A(0; 0)$: $y'(0) = 0 \Rightarrow d_1: y = 0$ (chính là trục $Ox$).
  + Tại $B(3; 9)$: $y'(3) = 6 \Rightarrow d_2: y = 6(x - 3) + 9 = 6x - 9$.
- Giao điểm $C$ của hai tiếp tuyến $d_1$ và $d_2$: $6x - 9 = 0 \Leftrightarrow x = 1{,}5$ (nằm giữa $0$ và $3$).
- Tách hình phẳng theo hai đoạn $[0; 1{,}5]$ và $[1{,}5; 3]$:
  + Trên $[0; 1{,}5]$: nằm giữa $(P): y = x^2$ và $d_1: y = 0$:
    $$S_1 = \int_0^{1{,}5} x^2\,dx = \left.\frac{x^3}{3}\right|_0^{1{,}5} = \frac{3{,}375}{3} = 1{,}125$$
  + Trên $[1{,}5; 3]$: nằm giữa $(P): y = x^2$ và $d_2: y = 6x - 9$:
    $$S_2 = \int_{1{,}5}^3 (x - 3)^2\,dx = \left.\frac{(x - 3)^3}{3}\right|_{1{,}5}^3 = 0 - \frac{(-1{,}5)^3}{3} = 1{,}125$$
- Tổng diện tích: $S = S_1 + S_2 = 1{,}125 + 1{,}125 = 2{,}25$.
- **Đáp số:** `2,25`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 13 – Dạng 03: Hình phẳng nhiều đường & Chia tỉ số (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có tìm đúng cận ±√(4 - m) khi đường thẳng y = m cắt parabol không, và ở Câu 4 có tách tích phân tại giao điểm x = 1,5 của hai tiếp tuyến không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, kiểm chứng xem tổng diện tích nằm giữa parabol y = x² và hai tiếp tuyến có luôn bằng đúng 1/2 diện tích tạo bởi dây cung AB với parabol hay không?
```
