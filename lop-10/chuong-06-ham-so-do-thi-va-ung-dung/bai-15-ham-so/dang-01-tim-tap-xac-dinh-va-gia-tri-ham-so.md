# 🔹 Bài 15 – Dạng 01: Tìm tập xác định & Tính giá trị hàm số

> **Mục tiêu:** Đặt đúng mọi điều kiện xác định (mẫu thức, căn thức, căn nằm dưới mẫu), xử lý thành thạo hàm số cho bởi nhiều công thức (bài toán bậc thang thực tế) và giải đúng bài toán tham số để hàm xác định trên tập cho trước.

---

## 1. Quy trình tìm tập xác định chuẩn (3 bước)
Cho hàm số $y = f(x)$:
- **Bước 1 (Đặt đủ điều kiện cho mọi biểu thức có nghĩa):**
  + Phân thức $\dfrac{A(x)}{B(x)}$ $\longrightarrow B(x) \ne 0$.
  + Căn bậc chẵn trên tử $\sqrt{A(x)}$ $\longrightarrow A(x) \ge 0$.
  + Căn bậc chẵn nằm ở mẫu $\dfrac{1}{\sqrt{A(x)}}$ $\longrightarrow A(x) > 0$ *(chú ý dấu `>` chặt!)*.
- **Bước 2 (Giải và giao các điều kiện trên trục số):** Tập xác định $D$ là giao của tất cả các điều kiện tìm được.
- **Bước 3 (Với bài toán tìm $m$ để hàm số xác định trên tập $K$):** Biến đổi điều kiện tương đương về bao hàm tập hợp **$K \subset D$**, chú ý kiểm tra thật kỹ dấu `=` tại các điểm đầu mút ngoặc tròn/ngoặc vuông.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm điều kiện căn ở tử ($\ge 0$) với căn ở mẫu ($> 0$):** Ví dụ $\dfrac{1}{\sqrt{2 - x}}$ phải đặt $2 - x > 0 \Leftrightarrow x < 2$ (lấy $2 - x \ge 0$ sẽ dính chia cho $0$).
2. **Tính trùng bậc đầu tiên trong bài toán hàm bậc thang (tiền điện, tiền taxi):** Nếu km đầu tiên tính giá mở cửa, thì từ km $1$ đến km $20$ chỉ còn **$19\text{ km}$** (không phải $20\text{ km}$!).
3. **Sai dấu `=` ở đầu mút khi giải $[2; 5] \subset [m - 1; 2m + 3)$:** Đầu phải của $D$ lấy ngoặc tròn (không chứa điểm biên), còn $[2; 5]$ lấy ngoặc vuông (có chứa $5$), nên bắt buộc phải có $2m + 3 > 5$ (cấm dấu `=`).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Tìm số giá trị nguyên của $x$ thuộc đoạn $[-5; 5]$ nằm trong tập xác định của hàm số:
$$y = \frac{\sqrt{x + 3}}{x^2 - 4}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Điều kiện xác định của hàm số là:
  $$\begin{cases} x + 3 \ge 0 \\ x^2 - 4 \ne 0 \end{cases} \Leftrightarrow \begin{cases} x \ge -3 \\ x \ne 2,\; x \ne -2 \end{cases}$$
- Các giá trị nguyên $x \in [-5; 5]$ thỏa mãn điều kiện trên là: $x \in \{-3; -1; 0; 1; 3; 4; 5\}$.
- **Đáp số:** `7` *(Bẫy: đặt $x + 3 > 0$ sẽ bỏ mất $x = -3$, hoặc quên loại $x = -2$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy căn ở mẫu)
Tính tổng tất cả các số nguyên thuộc tập xác định của hàm số:
$$y = \frac{\sqrt{x + 4}}{\sqrt{2 - x}} + \frac{1}{x^2 - 1}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đặt điều kiện xác định (chú ý $\sqrt{2 - x}$ nằm dưới mẫu nên phải lớn hơn hẳn $0$):
  $$\begin{cases} x + 4 \ge 0 \\ 2 - x > 0 \\ x^2 - 1 \ne 0 \end{cases} \Leftrightarrow \begin{cases} x \ge -4 \\ x < 2 \\ x \ne 1,\; x \ne -1 \end{cases}$$
- Các số nguyên thỏa mãn $-4 \le x < 2$ và $x \ne \pm 1$ là: $x \in \{-4; -3; -2; 0\}$.
- Tổng các số nguyên đó bằng: $(-4) + (-3) + (-2) + 0 = -9$.
- **Đáp số:** `-9` *(Bẫy: đặt $2 - x \ge 0$ sẽ lấy thêm số $2$ và ra sai thành `-7`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hàm số nhiều công thức bậc thang)
Một hãng taxi quy định giá cước theo quãng đường $x$ (km, $x > 0$) như sau:
- Giá mở cửa cho $1\text{ km}$ đầu tiên ($0 < x \le 1$): $15$ nghìn đồng.
- Từ trên $1\text{ km}$ đến $20\text{ km}$ ($1 < x \le 20$): mỗi km tiếp theo tính $12$ nghìn đồng.
- Từ trên $20\text{ km}$ ($x > 20$): mỗi km tiếp theo tính $10$ nghìn đồng.

Một hành khách đi một chuyến xe dài $25\text{ km}$. Hỏi số tiền cước hành khách phải trả là bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hàm số tiền cước $T(x)$ theo từng chặng quãng đường là:
  + $1\text{ km}$ đầu tiên: $15$ nghìn đồng.
  + Quãng đường từ trên $1\text{ km}$ đến $20\text{ km}$ có độ dài $20 - 1 = 19\text{ (km)}$: $19 \cdot 12 = 228$ nghìn đồng.
  + Quãng đường trên $20\text{ km}$ có độ dài $25 - 20 = 5\text{ (km)}$: $5 \cdot 10 = 50$ nghìn đồng.
- Tổng số tiền cước phải trả là: $15 + 228 + 50 = 293$ (nghìn đồng).
- **Đáp số:** `293` *(Bẫy: nhân nhầm $20 \cdot 12$ ở bậc 2 sẽ ra sai thành `305`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $m$ chứa đoạn $[2; 5]$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để hàm số:
$$y = \sqrt{x - m + 1} + \frac{2x}{\sqrt{2m - x + 3}}$$
xác định trên đoạn $[2; 5]$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Điều kiện xác định của hàm số là:
  $$\begin{cases} x - m + 1 \ge 0 \\ 2m - x + 3 > 0 \end{cases} \Leftrightarrow \begin{cases} x \ge m - 1 \\ x < 2m + 3 \end{cases} \Leftrightarrow D = [m - 1;\; 2m + 3)$$
- Để hàm số xác định trên đoạn $[2; 5]$, điều kiện là $[2; 5] \subset [m - 1;\; 2m + 3)$:
  + Đầu trái: $m - 1 \le 2 \Leftrightarrow m \le 3$ *(cả hai đều ngoặc vuông nên được phép có dấu `=`)*.
  + Đầu phải: $2m + 3 > 5 \Leftrightarrow m > 1$ *(vì $5 \in [2; 5]$ nhưng $D$ ngoặc tròn ở $2m + 3$ nên bắt buộc `>`, không được `=`)*.
- Kết hợp hai điều kiện: $1 < m \le 3$. Vì $m \in \mathbb{Z}$ nên $m \in \{2; 3\}$.
- **Đáp số:** `2` *(Bẫy: viết nhầm $2m + 3 \ge 5$ sẽ lấy thêm $m = 1$, khi đó hàm không xác định tại $x = 5$!).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 15 – Dạng 01: Tìm tập xác định & Giá trị hàm số (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng căn ở tử (>= 0) với căn ở mẫu (> 0) không, có trừ đúng km mở cửa ở bài toán bậc thang không, hay ở Câu 4 có đặt đúng dấu ">" ở đầu mút ngoặc tròn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm tham số m để hàm số chứa căn xác định trên khoảng (a; b) hoặc nửa khoảng [a; b) để tôi luyện tiếp.
```
