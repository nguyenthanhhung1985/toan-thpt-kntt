# 🔹 Bài 03 (Lớp 11) – Dạng 02: GTLN – GTNN & Ứng dụng Thủy triều / Sóng

> **Mục tiêu:** Tìm chính xác GTLN ($\max$) và GTNN ($\min$) của hàm số lượng giác bằng phép chặn $[-1; 1]$, đặt ẩn phụ trên $[-1; 1]$, điều kiện có nghiệm $A^2 + B^2 \ge C^2$ và giải thành thạo bài toán mực nước thủy triều thực tế.

---

## 1. Quy trình giải chuẩn cho $3$ nhóm GTLN / GTNN
- **Nhóm 1 — Dạng cơ bản $y = a\sin(ux + v) + b$ (hoặc $\cos$):**
  + Sử dụng trực tiếp $-1 \le \sin(ux + v) \le 1$, nhân với $a$ (nhớ **đổi chiều bất đẳng thức nếu $a < 0$!**) rồi cộng $b$.
- **Nhóm 2 — Dạng bậc hai $y = a\sin^2 x + b\sin x + c$ (hoặc $\cos x$):**
  + Đặt $t = \sin x$ với điều kiện chặt **$t \in [-1; 1]$**.
  + Khảo sát hàm bậc hai $f(t) = at^2 + bt + c$ trên đoạn **$[-1; 1]$** (chỉ lấy $f(t_I)$ nếu hoành độ đỉnh $t_I \in [-1; 1]$, không thì chỉ so sánh $f(-1)$ và $f(1)$!).
- **Nhóm 3 — Dạng phân thức $y = \dfrac{a_1\sin x + b_1\cos x + c_1}{a_2\sin x + b_2\cos x + c_2}$:**
  + Nhân chéo đưa về dạng **$A\sin x + B\cos x = C$** (trong đó $A, B, C$ phụ thuộc $y$).
  + Phương trình có nghiệm khi và chỉ khi **$A^2 + B^2 \ge C^2$** $\longrightarrow$ giải bất phương trình bậc hai theo $y$ để chặn ra $[\min y;\; \max y]$!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy luôn tung độ đỉnh parabol mà quên kiểm tra $t_I \in [-1; 1]$:** Ví dụ với $f(t) = t^2 - 4t + 5$ trên $[-1; 1]$, đỉnh $t_I = 2 \notin [-1; 1]$ nên $\min f(t)$ bằng $f(1) = 2$ chứ không phải $f(2) = 1$!
2. **Quên đổi chiều khi nhân với hệ số âm trước $\sin x, \cos x$:** Khi gặp $4 - 3\cos u$, giá trị lớn nhất ứng với $\cos u = -1$ ($4 + 3 = 7$), không phải $\cos u = 1$.
3. **Giải thiếu khoảng trong bài toán thủy triều thực tế:** Khi bất phương trình $\cos\left(\dfrac{\pi}{6}t - \dfrac{\pi}{3}\right) \ge \dfrac{1}{2}$ xét trên đoạn $[0; 12]$, phải kiểm tra chính xác cả hai đầu biên $t = 0$ và $t = 12$ xem đâu là khoảng thời gian liên tục và đâu chỉ là một điểm biên tức thời!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = 4 - 3\cos\left(2x + \dfrac{\pi}{3}\right)$ trên $\mathbb{R}$. Tính hiệu $M - m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Với mọi $x \in \mathbb{R}$, ta có $-1 \le \cos\left(2x + \dfrac{\pi}{3}\right) \le 1$.
- Nhân các vế với $-3 < 0$ (đổi chiều bất đẳng thức):
  $$-3 \le -3\cos\left(2x + \frac{\pi}{3}\right) \le 3$$
- Cộng thêm $4$ vào các vế: $1 \le y \le 7$.
- Suy ra $M = 7$ (đạt khi $\cos = -1$) và $m = 1$ (đạt khi $\cos = 1$). Vậy $M - m = 7 - 1 = 6$.
- **Đáp số:** `6`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đỉnh nằm ngoài $[-1; 1]$)
Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = \sin^2 x - 4\sin x + 5$ trên $\mathbb{R}$. Tính tổng $M + m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Đặt $t = \sin x$. Vì $x \in \mathbb{R}$ nên $t \in [-1; 1]$. Hàm số trở thành $f(t) = t^2 - 4t + 5$ trên đoạn $[-1; 1]$.
- Hoành độ đỉnh parabol là $t_I = -\dfrac{-4}{2\cdot 1} = 2 \notin [-1; 1]$, nên ta **không lấy** giá trị tại đỉnh $f(2) = 1$.
- Tính giá trị tại hai đầu mút đoạn $[-1; 1]$:
  + $f(-1) = (-1)^2 - 4(-1) + 5 = 10$
  + $f(1) = 1^2 - 4\cdot 1 + 5 = 2$
- Suy ra $M = 10$ và $m = 2$. Vậy $M + m = 10 + 2 = 12$.
- **Đáp số:** `12` *(Bẫy: không kiểm tra $2 \notin [-1; 1]$ sẽ lấy nhầm $m = f(2) = 1$ và tính sai thành `11`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Độ sâu mực nước thủy triều)
Độ sâu $h$ (mét) của mực nước ở một cảng biển vào thời điểm $t$ giờ ($0 \le t \le 24$) trong một ngày được mô hình hóa bởi công thức:
$$h(t) = 12 + 3\cos\left(\frac{\pi}{6}t - \frac{\pi}{3}\right)$$
Một con tàu chỉ có thể ra vào cảng an toàn khi độ sâu mực nước **ít nhất bằng $13{,}5\text{ m}$**. Hỏi trong $12$ giờ đầu tiên của ngày (tức $0 \le t \le 12$), có tổng cộng bao nhiêu giờ tàu có thể ra vào cảng an toàn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Điều kiện an toàn $h(t) \ge 13{,}5$ tương đương với:
  $$12 + 3\cos\left(\frac{\pi}{6}t - \frac{\pi}{3}\right) \ge 13{,}5 \Leftrightarrow \cos\left(\frac{\pi}{6}t - \frac{\pi}{3}\right) \ge \frac{1}{2}$$
- Đặt $u = \dfrac{\pi}{6}t - \dfrac{\pi}{3}$. Khi $t \in [0; 12]$ thì $u$ chạy đúng một chu kỳ trên đoạn $\left[-\dfrac{\pi}{3};\; \dfrac{5\pi}{3}\right]$.
- Quan sát trên đường tròn lượng giác trong đoạn $\left[-\dfrac{\pi}{3};\; \dfrac{5\pi}{3}\right]$, giá trị $\cos u \ge \dfrac{1}{2}$ xảy ra khi:
  + Hoặc $-\dfrac{\pi}{3} \le u \le \dfrac{\pi}{3} \Leftrightarrow -\dfrac{\pi}{3} \le \dfrac{\pi}{6}t - \dfrac{\pi}{3} \le \dfrac{\pi}{3} \Leftrightarrow 0 \le \dfrac{\pi}{6}t \le \dfrac{2\pi}{3} \Leftrightarrow 0 \le t \le 4$.
  + Hoặc tại đúng điểm biên $u = \dfrac{5\pi}{3} \Leftrightarrow t = 12$ (đây chỉ là một thời điểm tức thời, có độ dài thời gian bằng $0$).
- Vậy trong $12$ giờ đầu tiên, tàu có thể ra vào cảng an toàn trong khoảng thời gian từ $0\text{ h}$ đến $4\text{ h}$, tức tổng cộng $4$ giờ.
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / GTLN hàm phân thức lượng giác)
Tìm giá trị lớn nhất của hàm số:
$$y = \frac{2\sin x - \cos x + 3}{\sin x + 2\cos x + 4}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Kiểm tra mẫu số: theo bất đẳng thức Cauchy–Schwarz (Bunhiacopxki), $|\sin x + 2\cos x| \le \sqrt{1^2 + 2^2}\sqrt{\sin^2 x + \cos^2 x} = \sqrt{5} < 4$, nên $\sin x + 2\cos x + 4 > 0$ với mọi $x \in \mathbb{R}$.
- Nhân chéo hai vế với mẫu số khác $0$:
  $$y(\sin x + 2\cos x + 4) = 2\sin x - \cos x + 3 \Leftrightarrow (y - 2)\sin x + (2y + 1)\cos x = 3 - 4y$$
- Áp dụng điều kiện có nghiệm của phương trình dạng $A\sin x + B\cos x = C$ là $A^2 + B^2 \ge C^2$:
  $$(y - 2)^2 + (2y + 1)^2 \ge (3 - 4y)^2$$
  $$\Leftrightarrow (y^2 - 4y + 4) + (4y^2 + 4y + 1) \ge 9 - 24y + 16y^2$$
  $$\Leftrightarrow 5y^2 + 5 \ge 16y^2 - 24y + 9 \Leftrightarrow 11y^2 - 24y + 4 \le 0 \Leftrightarrow \frac{2}{11} \le y \le 2$$
- Vậy giá trị lớn nhất của hàm số bằng $2$ *(đạt được khi $\sin x = 0,\; \cos x = -1$, tức $x = \pi + k2\pi$: $y = \dfrac{0 + 1 + 3}{0 - 2 + 4} = 2$)*.
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 03 – Dạng 02: GTLN-GTNN & Bài toán Thủy triều (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có kiểm tra hoành độ đỉnh t_I thuộc [-1; 1] khi đặt ẩn phụ t = sin x không, có giải đúng miền góc u trên đường tròn lượng giác ở bài thủy triều không, hay ở Câu 4 có áp dụng đúng điều kiện A^2 + B^2 >= C^2 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm GTNN và GTLN của y = 3 sin x - 4 cos x + 5 để tôi luyện tiếp.
```
