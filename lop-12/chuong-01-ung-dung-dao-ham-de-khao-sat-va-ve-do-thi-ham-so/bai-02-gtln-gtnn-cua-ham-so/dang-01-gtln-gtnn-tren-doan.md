# 🔹 Bài 2 (Lớp 12) – Dạng 01: Tìm GTLN – GTNN của hàm đa thức, phân thức trên đoạn $[a; b]$

> **Mục tiêu:** Thực hiện chuẩn xác quy trình $3$ bước tìm $\max_{[a; b]} f(x)$ và $\min_{[a; b]} f(x)$ cho hàm số liên tục trên đoạn $[a; b]$, biết loại bỏ các nghiệm đạo hàm nằm **ngoài** đoạn $[a; b]$ và tính nhanh GTLN–GTNN của hàm phân thức $1/1$.

---

## 1. Quy trình 3 bước chuẩn tìm GTLN – GTNN trên đoạn $[a; b]$

*(Điều kiện: Hàm số $f(x)$ liên tục trên đoạn $[a; b]$ — tức mẫu thức không bằng $0$ tại bất kỳ điểm nào thuộc $[a; b]$)*

| Bước | Thao tác thực hiện | Lưu ý bắt buộc |
|---|---|---|
| **Bước 1** | Tính $f'(x)$, giải $f'(x) = 0$ (hoặc tìm điểm làm $f'(x)$ không xác định) | **CHỈ GIỮ LẠI** các điểm $x_1, x_2, \dots$ nằm **trong khoảng $(a; b)$**! |
| **Bước 2** | Tính giá trị tại hai đầu mút $f(a),\; f(b)$ và tại các điểm $f(x_i)$ giữ lại | **Đặc biệt với phân thức $\dfrac{ax+b}{cx+d}$:** Hàm luôn đơn điệu trên đoạn xác định $[a; b]$, nên chỉ cần tính **$f(a)$ và $f(b)$**! |
| **Bước 3** | So sánh các giá trị vừa tính | Số lớn nhất là $M = \max_{[a; b]} f(x)$, số nhỏ nhất là $m = \min_{[a; b]} f(x)$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng bừa bất đẳng thức Cô-si mà quên kiểm tra dấu bằng có thuộc $[a; b]$ không:** Ví dụ tìm $\min_{[4; 9]} \left(x + \dfrac{9}{x}\right)$, dấu bằng Cô-si tại $x = 3$ nằm **ngoài** đoạn $[4; 9]$, nên GTNN không phải là $6$!
2. **Quên kiểm tra điều kiện xác định trên $[a; b]$:** Nếu tiệm cận đứng (điểm làm mẫu bằng $0$) rơi vào trong đoạn $[a; b]$ thì hàm không liên tục trên đoạn đó.
3. **Nhầm $M, m$ (giá trị $y$) với điểm đạt $M, m$ (giá trị $x_0$):** Đọc kỹ đề hỏi *"Giá trị lớn nhất bằng bao nhiêu"* ($y$) hay *"Đạt GTLN tại $x$ bằng bao nhiêu"* ($x$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hàm bậc ba trên đoạn — Bài 1.10a SGK)
Gọi $M = \max_{[-1; 3]} (x^3 - 3x^2 + 2)$ và $m = \min_{[-1; 3]} (x^3 - 3x^2 + 2)$. Tính hiệu $M - m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Xét $f(x) = x^3 - 3x^2 + 2$ liên tục trên $[-1; 3]$.
- Đạo hàm: $f'(x) = 3x^2 - 6x = 0 \Leftrightarrow x = 0 \in [-1; 3]$ hoặc $x = 2 \in [-1; 3]$.
- Tính giá trị tại hai đầu mút và hai điểm dừng:
  + $f(-1) = (-1)^3 - 3(-1)^2 + 2 = -2$
  + $f(0) = 2$
  + $f(2) = 2^3 - 3\cdot 2^2 + 2 = -2$
  + $f(3) = 3^3 - 3\cdot 3^2 + 2 = 2$
- Suy ra $M = 2$ và $m = -2$. Vậy $M - m = 2 - (-2) = 4$.
- **Đáp số:** `4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nghiệm đạo hàm / dấu bằng Cô-si nằm NGOÀI đoạn)
Tìm giá trị nhỏ nhất của hàm số $y = x + \dfrac{9}{x}$ trên đoạn $[4; 9]$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hàm số liên tục trên $[4; 9]$ (vì $0 \notin [4; 9]$).
- Đạo hàm: $y' = 1 - \dfrac{9}{x^2} = 0 \Leftrightarrow x^2 = 9 \Leftrightarrow x = 3$ hoặc $x = -3$.
- **Kiểm tra đoạn $[4; 9]$:** Cả $x = 3$ và $x = -3$ đều **không thuộc** $[4; 9]$! Thực tế với mọi $x \in [4; 9]$, ta có $y' = 1 - \dfrac{9}{x^2} > 0$, nên hàm số đồng biến trên $[4; 9]$.
- Tính tại hai đầu mút:
  + $y(4) = 4 + \dfrac{9}{4} = 6{,}25$
  + $y(9) = 9 + \dfrac{9}{9} = 10$
- Vậy giá trị nhỏ nhất trên $[4; 9]$ bằng $6{,}25$ (tại $x = 4$).
- **Đáp số:** `6,25` *(Bẫy: dùng Cô-si $x + \dfrac{9}{x} \ge 2\sqrt{9} = 6$ mà quên kiểm tra $x = 3 \notin [4; 9]$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Hàm phân thức bậc $1$/bậc $1$ trên đoạn)
Cho hàm số $y = \dfrac{2x + 1}{x - 1}$. Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số trên đoạn $[2; 4]$. Tính tổng $M + m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tập xác định: $D = \mathbb{R} \setminus \{1\}$. Vì $1 \notin [2; 4]$ nên hàm số liên tục trên $[2; 4]$.
- Đạo hàm:
  $$y' = \frac{2(-1) - 1 \cdot 1}{(x - 1)^2} = \frac{-3}{(x - 1)^2} < 0,\quad \forall x \in [2; 4]$$
- Hàm số nghịch biến trên $[2; 4]$ nên chỉ cần tính hai đầu mút:
  + $M = y(2) = \dfrac{2\cdot 2 + 1}{2 - 1} = 5$
  + $m = y(4) = \dfrac{2\cdot 4 + 1}{4 - 1} = 3$
- Vậy $M + m = 5 + 3 = 8$.
- **Đáp số:** `8`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hàm bậc $4$ trên đoạn không đối xứng)
Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = x^4 - 8x^2 + 10$ trên đoạn $[-1; 3]$. Tính hiệu $M - m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Hàm số liên tục trên $[-1; 3]$. Đạo hàm:
  $$y' = 4x^3 - 16x = 4x(x^2 - 4) = 0 \Leftrightarrow \left[\begin{array}{l} x = 0 \in [-1; 3] \\ x = 2 \in [-1; 3] \\ x = -2 \notin [-1; 3]\text{ (loại!)} \end{array}\right.$$
- Tính giá trị tại các điểm thuộc $[-1; 3]$:
  + $y(-1) = (-1)^4 - 8(-1)^2 + 10 = 3$
  + $y(0) = 10$
  + $y(2) = 2^4 - 8\cdot 2^2 + 10 = 16 - 32 + 10 = -6$
  + $y(3) = 3^4 - 8\cdot 3^2 + 10 = 81 - 72 + 10 = 19$
- Suy ra $M = 19$ và $m = -6$. Vậy $M - m = 19 - (-6) = 25$.
- **Đáp số:** `25` *(Bẫy: nhận nhầm $x = -2$ hoặc dừng ở cực trị $10 - (-6) = 16$ mà quên đầu mút $y(3) = 19$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 2 – Dạng 01: GTLN – GTNN trên đoạn (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã loại các nghiệm của f'(x) = 0 nằm ngoài đoạn [a; b] chưa, và ở Câu 2 có mắc bẫy dùng Cô-si bỏ qua đoạn [4; 9] không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu ở Câu 3 đổi đoạn thành [0; 2] thì hàm số có tồn tại GTLN và GTNN trên đoạn đó không, vì sao?
```
