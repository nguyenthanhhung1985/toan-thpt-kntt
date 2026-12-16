# 🔹 Bài 2 (Lớp 12) – Dạng 02: GTLN – GTNN trên khoảng $(a; b)$ & Hàm căn thức, lượng giác, mũ – lôgarit

> **Mục tiêu:** Biết cách lập **bảng biến thiên** để kiểm tra sự tồn tại GTLN – GTNN trên khoảng mở $(a; b)$ hoặc $(0; +\infty)$ (`Bài 1.11` SGK), đồng thời giải gọn các hàm chứa căn (`Bài 1.13`), lượng giác và hàm mũ – lôgarit (`Bài 1.12`).

---

## 1. Bảng quy tắc chuẩn trên Khoảng mở & Các hàm đặc biệt

| Loại bài toán | Phương pháp chuẩn | Lưu ý bắt buộc |
|---|---|---|
| **Trên khoảng mở $(a; b)$, $(0; +\infty)$** | **BẮT BUỘC lập bảng biến thiên (BBT).** Không thay thẳng hai đầu mút $a, b$! | • Nếu hàm tăng/giảm một chiều trên $(a; b)$ $\Rightarrow$ **KHÔNG có** GTLN và GTNN.<br>• Nếu có $1$ cực tiểu duy nhất trên $(a; b)$ $\Rightarrow$ cực tiểu chính là **GTNN** (tương tự cực đại là **GTLN**). |
| **Hàm chứa căn:** $y = x + \sqrt{R^2 - x^2}$ | Tìm TXĐ $[-R; R]$ trước, giải $y' = 0 \Leftrightarrow \sqrt{R^2 - x^2} = x$. | Điều kiện bình phương: **$x \ge 0$** (loại nghiệm âm!). |
| **Hàm lượng giác / Mũ – Lôgarit** | Đặt ẩn phụ $t = \sin x \in [-1; 1]$ (hoặc $[0; 1]$ trên $[0; \pi]$), $t = e^x$ ($t > 0$) để đưa về đa thức trên đoạn mới! | Nhớ đổi đúng **đoạn giá trị mới của $t$** trước khi khảo sát! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Hàm đồng biến trên khoảng mở $(0; 4)$ lại lấy $f(4)$ làm GTLN:** Vì $x = 4$ không thuộc khoảng mở $(0; 4)$ nên hàm tiến gần tới $f(4)$ chứ không bao giờ đạt được $f(4)$ $\rightarrow$ **Không có GTLN**!
2. **Giải $\sqrt{8 - x^2} = x$ bình phương hai vế quên đặt $x \ge 0$:** Nhận nhầm $x = -2$, dẫn đến tính sai GTLN.
3. **Ở hàm lượng giác trên $[0; \pi]$:** Quên rằng $\sin x$ trên $[0; \pi]$ chỉ nhận giá trị trong **$[0; 1]$** (chứ không phải $[-1; 1]$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Kiểm tra sự tồn tại GTNN trên khoảng mở — Bài 1.11 SGK)
Xét $4$ hàm số và khoảng xác định tương ứng sau đây:
(1) $y = x^2 - 4x + 5$ trên khoảng $(0; 4)$.
(2) $y = x^3 - 3x$ trên khoảng $(0; 2)$.
(3) $y = x + \dfrac{4}{x}$ trên khoảng $(0; +\infty)$.
(4) $y = \dfrac{x - 1}{x + 1}$ trên khoảng $(-1; +\infty)$.
Hỏi có bao nhiêu hàm số **tồn tại giá trị nhỏ nhất (GTNN)** trên khoảng đang xét?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Lập BBT kiểm tra từng hàm trên khoảng mở:
  + (1) $y' = 2x - 4 = 0 \Leftrightarrow x = 2 \in (0; 4)$; trên $(0; 2)$: $y' < 0$, trên $(2; 4)$: $y' > 0$ $\Rightarrow$ **Có GTNN** bằng $y(2) = 1$.
  + (2) $y' = 3x^2 - 3 = 0 \Leftrightarrow x = 1 \in (0; 2)$ (loại $x = -1$); trên $(0; 1)$: $y' < 0$, trên $(1; 2)$: $y' > 0$ $\Rightarrow$ **Có GTNN** bằng $y(1) = -2$.
  + (3) $y' = 1 - \dfrac{4}{x^2} = 0 \Leftrightarrow x = 2 \in (0; +\infty)$; trên $(0; 2)$: $y' < 0$, trên $(2; +\infty)$: $y' > 0$ $\Rightarrow$ **Có GTNN** bằng $y(2) = 4$.
  + (4) $y' = \dfrac{2}{(x + 1)^2} > 0,\; \forall x \in (-1; +\infty)$ (đồng biến trên khoảng mở và $\lim_{x\to -1^+} y = -\infty$) $\Rightarrow$ **Không có GTNN** (cũng không có GTLN).
- Có $3$ hàm số tồn tại GTNN là (1), (2), (3).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Hàm chứa căn thức — Bài 1.13 SGK)
Tìm giá trị lớn nhất của hàm số $y = x + \sqrt{8 - x^2}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tập xác định: $8 - x^2 \ge 0 \Leftrightarrow D = \left[-2\sqrt{2};\; 2\sqrt{2}\right]$.
- Với $x \in \left(-2\sqrt{2};\; 2\sqrt{2}\right)$, tính đạo hàm:
  $$y' = 1 - \frac{x}{\sqrt{8 - x^2}} = 0 \Leftrightarrow \sqrt{8 - x^2} = x \Leftrightarrow \begin{cases} x \ge 0 \\ 8 - x^2 = x^2 \end{cases} \Leftrightarrow x = 2$$
- Tính giá trị tại hai đầu mút và điểm dừng:
  + $y(-2\sqrt{2}) = -2\sqrt{2}$
  + $y(2) = 2 + \sqrt{8 - 4} = 4$
  + $y(2\sqrt{2}) = 2\sqrt{2} \approx 2{,}83$
- Vậy giá trị lớn nhất của hàm số bằng $4$ (tại $x = 2$).
- **Đáp số:** `4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hàm lượng giác trên đoạn $[0; \pi]$ — Bài 1.12 SGK biến thể)
Tìm giá trị lớn nhất của hàm số $y = 2\sin x + \cos 2x$ trên đoạn $[0; \pi]$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Dùng công thức nhân đôi $\cos 2x = 1 - 2\sin^2 x$, hàm số trở thành:
  $$y = -2\sin^2 x + 2\sin x + 1$$
- Đặt $t = \sin x$. Khi $x \in [0; \pi]$ thì $\sin x$ chạy trong đoạn **$[0; 1]$** ($t \in [0; 1]$).
- Xét hàm bậc hai $f(t) = -2t^2 + 2t + 1$ trên $[0; 1]$:
  + $f'(t) = -4t + 2 = 0 \Leftrightarrow t = \dfrac{1}{2} \in [0; 1]$.
  + Tính các giá trị: $f(0) = 1$;\quad $f\left(\dfrac{1}{2}\right) = -2\cdot \dfrac{1}{4} + 2\cdot \dfrac{1}{2} + 1 = 1{,}5$;\quad $f(1) = 1$.
- Vậy giá trị lớn nhất trên $[0; \pi]$ là $1{,}5$.
- **Đáp số:** `1,5`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hàm mũ trên đoạn $[0; \ln 5]$)
Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = e^{2x} - 4e^x + 5$ trên đoạn $[0; \ln 5]$. Tính hiệu $M - m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $t = e^x$. Vì $e^x$ là hàm đồng biến nên khi $x \in [0; \ln 5]$ thì $t$ chạy từ $e^0 = 1$ đến $e^{\ln 5} = 5$, tức $t \in [1; 5]$.
- Khi đó $y$ trở thành hàm bậc hai $f(t) = t^2 - 4t + 5$ xét trên đoạn $[1; 5]$.
- Đạo hàm: $f'(t) = 2t - 4 = 0 \Leftrightarrow t = 2 \in [1; 5]$.
- Tính các giá trị:
  + $f(1) = 1^2 - 4\cdot 1 + 5 = 2$
  + $f(2) = 2^2 - 4\cdot 2 + 5 = 1$
  + $f(5) = 5^2 - 4\cdot 5 + 5 = 10$
- Do đó $M = 10$ và $m = 1$, suy ra $M - m = 10 - 1 = 9$.
- **Đáp số:** `9`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 2 – Dạng 02: GTLN – GTNN trên khoảng & Hàm đặc biệt (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có lập bảng biến thiên cho khoảng mở thay vì thế đầu mút không, và ở Câu 3, 4 có đổi đúng đoạn giá trị của ẩn phụ t = sin x (∈ [0; 1]) và t = e^x (∈ [1; 5]) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, có hàm số nào trong 4 hàm số đó tồn tại GIÁ TRỊ LỚN NHẤT (GTLN) trên khoảng đang xét không?
```
