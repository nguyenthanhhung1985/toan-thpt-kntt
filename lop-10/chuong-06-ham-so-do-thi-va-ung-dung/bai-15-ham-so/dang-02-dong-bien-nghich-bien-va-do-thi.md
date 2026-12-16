# 🔹 Bài 15 – Dạng 02: Tính đồng biến, nghịch biến & Đọc đồ thị hàm số

> **Mục tiêu:** Nhận biết chính xác khoảng đồng biến – nghịch biến trên đồ thị và bảng biến thiên, kiểm chứng tính đơn điệu bằng định nghĩa và xử lý bài toán tham số đơn điệu trên khoảng.

---

## 1. Quy trình xét tính đơn điệu & đọc đồ thị chuẩn
- **Nhận biết trên đồ thị / bảng biến thiên (tính từ TRÁI sang PHẢI theo chiều tăng của $x$):**
  + Đồ thị đi **lên** (mũi tên hướng lên `↗`): hàm số **đồng biến**.
  + Đồ thị đi **xuống** (mũi tên hướng xuống `↘`): hàm số **nghịch biến**.
- **Định nghĩa xét tính đơn điệu trên khoảng $K$:** Lấy $x_1, x_2 \in K$ bất kỳ với $x_1 < x_2$, lập tỉ số $T = \dfrac{f(x_2) - f(x_1)}{x_2 - x_1}$ (hoặc xét hiệu $f(x_2) - f(x_1)$):
  + $f(x_2) - f(x_1) > 0$ (hay $T > 0$) với mọi $x_1 < x_2 \in K$ $\Rightarrow$ **Đồng biến** trên $K$.
  + $f(x_2) - f(x_1) < 0$ (hay $T < 0$) với mọi $x_1 < x_2 \in K$ $\Rightarrow$ **Nghịch biến** trên $K$.
- **Với hàm số bậc nhất $y = ax + b$:**
  + Đồng biến trên $\mathbb{R} \Leftrightarrow a > 0$; $\quad$ Nghịch biến trên $\mathbb{R} \Leftrightarrow a < 0$ *(lưu ý: nếu $a = 0$ là hàm hằng, không đồng biến cũng không nghịch biến!)*.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Kết luận hàm số đồng biến/nghịch biến trên HỢP hai khoảng rời nhau:** Ví dụ hàm số $y = \dfrac{3}{x - 2}$ nghịch biến trên $(-\infty; 2)$ **và** nghịch biến trên $(2; +\infty)$, nhưng **SAI** nếu viết *"nghịch biến trên $(-\infty; 2) \cup (2; +\infty)$"* hoặc *"nghịch biến trên $\mathbb{R} \setminus \{2\}$"*!
2. **Đặt dấu `<= 0` hoặc `>= 0` cho hệ số $a$ của hàm bậc nhất $y = ax + b$:** Khi $a = 0$, hàm trở thành $y = b$ (hàm hằng), nên điều kiện đơn điệu trên $\mathbb{R}$ phải là dấu chặt `> 0` hoặc `< 0`.
3. **Quên dấu `=` tại biên khi tìm tham số để hàm $y = x^2 - 2mx + c$ đồng biến trên $(k; +\infty)$:** Đỉnh parabol nằm tại $x = m$; chỉ cần $m \le k$ (kể cả khi $m = k$) thì với mọi $x_1, x_2 \in (k; +\infty)$ ta luôn có $x_1 + x_2 > 2k \ge 2m$, nên hàm vẫn đồng biến trên $(k; +\infty)$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho hàm số bậc nhất $y = f(x) = (2m - 4)x + m + 1$. Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-5; 5]$ để hàm số đã cho **nghịch biến** trên $\mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hàm số $y = ax + b$ nghịch biến trên $\mathbb{R}$ khi và chỉ khi $a < 0$:
  $$2m - 4 < 0 \Leftrightarrow m < 2$$
- Kết hợp điều kiện $m \in \mathbb{Z} \cap [-5; 5]$, ta được $m \in \{-5; -4; -3; -2; -1; 0; 1\}$.
- **Đáp số:** `7` *(Bẫy: đặt nhầm $2m - 4 \le 0$ sẽ lấy thêm $m = 2$, lúc đó hàm là hàm hằng $y = 3$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hợp hai khoảng rời nhau)
Cho hàm số $y = f(x) = \dfrac{3}{x - 2}$. Xét $4$ khẳng định sau:
(1) Điểm $M(5; 1)$ thuộc đồ thị hàm số.
(2) Hàm số nghịch biến trên khoảng $(2; +\infty)$.
(3) Hàm số nghịch biến trên tập $\mathbb{R} \setminus \{2\}$.
(4) Tập giá trị của hàm số là $\mathbb{R} \setminus \{0\}$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Thay $x = 5$ vào công thức được $y = \dfrac{3}{5 - 2} = 1 = y_M$ $\rightarrow$ **Đúng**.
- (2) Với mọi $2 < x_1 < x_2$, ta có $0 < x_1 - 2 < x_2 - 2 \Rightarrow \dfrac{3}{x_1 - 2} > \dfrac{3}{x_2 - 2}$, tức $f(x_1) > f(x_2)$ $\rightarrow$ **Đúng**.
- (3) Chọn $x_1 = 1 < x_2 = 3$ (cùng thuộc $\mathbb{R} \setminus \{2\}$): $f(1) = -3$ còn $f(3) = 3$, suy ra $f(1) < f(3)$ nên hàm **không** nghịch biến trên $\mathbb{R} \setminus \{2\}$ $\rightarrow$ **Sai**.
- (4) Với mọi $y_0 \ne 0$, phương trình $\dfrac{3}{x - 2} = y_0$ luôn có nghiệm $x = 2 + \dfrac{3}{y_0} \ne 2$; và $\dfrac{3}{x - 2}$ không bao giờ bằng $0$ $\rightarrow$ **Đúng**.
- Có $3$ khẳng định đúng là (1), (2), (4).
- **Đáp số:** `3` *(Bẫy: tưởng hàm nghịch biến trên từng khoảng thì cũng nghịch biến trên hợp hai khoảng $\mathbb{R}\setminus\{2\}$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Mô hình hàm tuyến tính theo thời gian)
Một bình chứa ban đầu có $120\text{ lít}$ nước. Lúc $t = 0$, người ta mở vòi cho nước chảy ra đều đặn với tốc độ $8\text{ lít/phút}$ cho đến khi bình cạn. Lượng nước $V$ (lít) còn lại trong bình là một hàm số theo thời gian $t$ (phút) trên đoạn $[0; T]$ (với $T$ là thời điểm bình vừa cạn hết nước). Tính giá trị của $T + V(6)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Sau $t$ phút, lượng nước đã chảy ra là $8t$ lít, nên lượng nước còn lại trong bình là:
  $$V(t) = 120 - 8t \quad (0 \le t \le T)$$
- Bình vừa cạn nước khi $V(T) = 0 \Leftrightarrow 120 - 8T = 0 \Leftrightarrow T = 15$ (phút).
- Lượng nước còn lại sau $6$ phút là: $V(6) = 120 - 8 \cdot 6 = 72$ (lít).
- Vậy $T + V(6) = 15 + 72 = 87$.
- **Đáp số:** `87`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xét tính đồng biến bằng định nghĩa)
Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho hàm số $f(x) = x^2 - 2mx + 3$ **đồng biến** trên khoảng $(4; +\infty)$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Lấy hai giá trị bất kỳ $x_1, x_2 \in (4; +\infty)$ sao cho $x_1 < x_2$. Xét hiệu:
  $$f(x_2) - f(x_1) = (x_2^2 - 2mx_2 + 3) - (x_1^2 - 2mx_1 + 3) = (x_2 - x_1)(x_1 + x_2 - 2m)$$
- Vì $x_2 - x_1 > 0$ nên hàm số đồng biến trên $(4; +\infty)$ khi và chỉ khi:
  $$x_1 + x_2 - 2m > 0 \Leftrightarrow 2m < x_1 + x_2, \quad \forall x_1, x_2 \in (4; +\infty)$$
- Vì $x_1 > 4$ và $x_2 > 4$ nên $x_1 + x_2 > 8$ (có thể tiến sát tới $8$ nhưng luôn lớn hơn $8$). Do đó điều kiện cần và đủ là:
  $$2m \le 8 \Leftrightarrow m \le 4$$
  *(Kiểm tra tại $m = 4$: $x_1 + x_2 - 8 > 0$ vẫn luôn đúng với mọi $x_1, x_2 > 4$).*
- Kết hợp $m \in \mathbb{Z} \cap [-10; 10]$, ta có $m \in \{-10; -9; \dots; 4\}$, gồm $4 - (-10) + 1 = 15$ giá trị nguyên.
- **Đáp số:** `15` *(Bẫy: bỏ mất dấu `=` thành $m < 4$ sẽ đếm thiếu $m = 4$, ra sai thành `14`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 15 – Dạng 02: Đồng biến, Nghịch biến & Đồ thị hàm số (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhầm rằng hàm số nghịch biến trên R \ {x0} được không, có đặt dấu <= 0 cho hệ số a của hàm bậc nhất không, hay ở Câu 4 có quên dấu "=" tại m = 4 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán xét chiều biến thiên của hàm phân thức y = a/(x - b) hoặc hàm chứa tham số trên khoảng cho trước để tôi luyện tiếp.
```
