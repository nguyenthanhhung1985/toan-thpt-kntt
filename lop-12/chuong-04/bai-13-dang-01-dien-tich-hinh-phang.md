# 🔹 Bài 13 (Lớp 12) – Dạng 01: Diện tích hình phẳng giới hạn bởi $1$ đường hoặc $2$ đường cong

> **Mục tiêu:** Viết chuẩn công thức tính diện tích hình phẳng $S = \displaystyle\int_a^b |f(x) - g(x)|\,dx$, biết giải phương trình hoành độ giao điểm tìm cận khi đề chưa cho sẵn cận, và luôn tách khoảng phá dấu trị tuyệt đối để diện tích không bị triệt tiêu âm – dương.

---

## 1. Bảng công thức chuẩn Diện tích hình phẳng

| Hình phẳng giới hạn bởi | Công thức chuẩn | Cách tính không bao giờ sai dấu |
|---|---|---|
| **$y = f(x)$, trục $Ox$ ($y = 0$), $x = a,\; x = b$** | $$S = \int_a^b |f(x)|\,dx$$ | Giải $f(x) = 0$ tìm nghiệm $x_i \in (a; b)$, tách cận rồi lấy **trị tuyệt đối từng phần tích phân con**! |
| **$y = f(x)$, $y = g(x)$, $x = a,\; x = b$** | $$S = \int_a^b |f(x) - g(x)|\,dx$$ | Giải $f(x) - g(x) = 0$ trên $(a; b)$ để tách cận. |
| **Chỉ bởi $y = f(x)$ và $y = g(x)$** *(không cho sẵn $a, b$)* | Giải $f(x) = g(x)$ tìm nghiệm nhỏ nhất $a$ và lớn nhất $b$. | Trên từng đoạn giữa hai nghiệm liên tiếp, hàm $f(x) - g(x)$ không đổi dấu nên có thể đưa $|...|$ ra ngoài từng tích phân con! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu giá trị tuyệt đối $|f(x)|$ hoặc $|f(x) - g(x)|$:** Khi đồ thị cắt trục $Ox$ (hoặc hai đồ thị cắt nhau tại $3$ điểm như Câu 1, Câu 3), phần trên dương và phần dưới âm sẽ tự triệt tiêu về $0$ nếu bỏ trị tuyệt đối!
2. **Khi $3$ đường cùng khép kín hình phẳng (như $y = 3\sqrt{x}$, $y = 3x - 6$ và $Ox$ ở Câu 4):** Lấy thẳng tích phân $\int_0^4 \big(3\sqrt{x} - (3x - 6)\big)dx$ là **SAI** vì trên $[0; 2]$, hình phẳng giới hạn bởi $y = 3\sqrt{x}$ và **trục $Ox$** chứ không phải $y = 3x - 6$!
3. **Thay nhầm dấu khi tính hiệu $f(x) - g(x)$** dẫn đến sai nghiệm hoành độ giao điểm.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Parabol và trục $Ox$ — Bài 4.14 SGK)
Tính diện tích hình phẳng giới hạn bởi đồ thị hàm số $y = 3x^2 - 6x$, trục hoành $Ox$ và hai đường thẳng $x = 0,\; x = 3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Công thức diện tích: $S = \displaystyle\int_0^3 |3x^2 - 6x|\,dx$.
- Giải $3x^2 - 6x = 0 \Leftrightarrow x = 0$ hoặc $x = 2 \in (0; 3)$.
- Tách cận tại $x = 2$ (trên $[0; 2]$ biểu thức $\le 0$, trên $[2; 3]$ biểu thức $\ge 0$):
  $$S = \int_0^2 (6x - 3x^2)\,dx + \int_2^3 (3x^2 - 6x)\,dx = \Big.(3x^2 - x^3)\Big|_0^2 + \Big.(x^3 - 3x^2)\Big|_2^3$$
  $$= (12 - 8) + \big[0 - (8 - 12)\big] = 4 + 4 = 8$$
- **Đáp số:** `8` *(Bẫy: bỏ trị tuyệt đối sẽ tính ra $27 - 27 = 0$!).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Diện tích giữa Parabol và Đường thẳng chưa cho cận)
Tính diện tích hình phẳng giới hạn bởi đồ thị hai hàm số $y = x^2 - 2x + 3$ và $y = x + 3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giải phương trình hoành độ giao điểm tìm hai cận:
  $$x^2 - 2x + 3 = x + 3 \Leftrightarrow x^2 - 3x = 0 \Leftrightarrow \left[\begin{array}{l} x = 0 \\ x = 3 \end{array}\right.$$
- Diện tích hình phẳng là:
  $$S = \int_0^3 \left|(x^2 - 2x + 3) - (x + 3)\right|\,dx = \int_0^3 (3x - x^2)\,dx$$
  $$= \left.\left(\frac{3}{2}x^2 - \frac{1}{3}x^3\right)\right|_0^3 = \frac{27}{2} - 9 = 4{,}5$$
- **Đáp số:** `4,5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hai đường cong cắt nhau tại $3$ điểm — Bài 4.15 SGK)
Tính diện tích hình phẳng giới hạn bởi đồ thị hai hàm số $y = x^3 - 4x + 2$ và $y = 5x + 2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giải phương trình hoành độ giao điểm:
  $$x^3 - 4x + 2 = 5x + 2 \Leftrightarrow x^3 - 9x = 0 \Leftrightarrow x(x^2 - 9) = 0 \Leftrightarrow x \in \{-3;\; 0;\; 3\}$$
- Tách tích phân trên $[-3; 0]$ và $[0; 3]$:
  $$S = \left|\int_{-3}^0 (x^3 - 9x)\,dx\right| + \left|\int_0^3 (x^3 - 9x)\,dx\right|$$
- Tính nguyên hàm $F(x) = \dfrac{x^4}{4} - \dfrac{9}{2}x^2$:
  + Trên $[-3; 0]$: $F(0) - F(-3) = 0 - \left(\dfrac{81}{4} - \dfrac{81}{2}\right) = \dfrac{81}{4} = 20{,}25$.
  + Trên $[0; 3]$: $\left|F(3) - F(0)\right| = \left|\dfrac{81}{4} - \dfrac{81}{2}\right| = \dfrac{81}{4} = 20{,}25$.
- Vậy $S = 20{,}25 + 20{,}25 = 40{,}5$.
- **Đáp số:** `40,5` *(Bẫy: không tách tại $x = 0$ sẽ ra $0$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hình phẳng giới hạn bởi $3$ đường không đồng nhất biên dưới)
Tính diện tích hình phẳng giới hạn bởi các đường $y = 3\sqrt{x}$, $y = 3x - 6$ và trục hoành $y = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm các giao điểm đôi một:
  + $y = 3\sqrt{x}$ và $y = 0 \Rightarrow x = 0$.
  + $y = 3x - 6$ và $y = 0 \Rightarrow x = 2$.
  + $y = 3\sqrt{x}$ và $y = 3x - 6$: $\sqrt{x} = x - 2 \Leftrightarrow \begin{cases} x \ge 2 \\ x = (x - 2)^2 \end{cases} \Leftrightarrow \begin{cases} x \ge 2 \\ x^2 - 5x + 4 = 0 \end{cases} \Leftrightarrow x = 4$.
- **Cách 1 (Tách $2$ miền theo $x$):**
  + Trên $[0; 2]$: giới hạn bởi $y = 3\sqrt{x}$ và $Ox$: $S_1 = \displaystyle\int_0^2 3\sqrt{x}\,dx = \Big.2x\sqrt{x}\Big|_0^2 = 4\sqrt{2}$.
  + Trên $[2; 4]$: giới hạn bởi $y = 3\sqrt{x}$ (trên) và $y = 3x - 6$ (dưới):
    $$S_2 = \int_2^4 \big[3\sqrt{x} - (3x - 6)\big]\,dx = \Big.2x\sqrt{x}\Big|_2^4 - \int_2^4 (3x - 6)\,dx = (16 - 4\sqrt{2}) - 6 = 10 - 4\sqrt{2}$$
  + Cộng lại: $S = S_1 + S_2 = 10$.
- **Cách 2 (Lấy miền dưới $y = 3\sqrt{x}$ trên $[0; 4]$ trừ đi tam giác vuông dưới $y = 3x - 6$ trên $[2; 4]$):**
  $$S = \int_0^4 3\sqrt{x}\,dx - \int_2^4 (3x - 6)\,dx = 16 - \frac{1}{2}\cdot 2\cdot 6 = 16 - 6 = 10$$
- **Đáp số:** `10` *(Bẫy: viết nhầm một tích phân $\int_0^4 (3\sqrt{x} - 3x + 6)\,dx$ ra kết quả sai).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 13 – Dạng 01: Diện tích hình phẳng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 3 tôi có giải phương trình hoành độ giao điểm để tách khoảng dấu trị tuyệt đối không, và ở Câu 4 có tách đúng ranh giới tại x = 2 (hoặc trừ hình tam giác) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu tính tích phân theo biến y (cận y từ 0 đến 6) thì biểu thức tích phân diện tích sẽ được viết như thế nào?
```
