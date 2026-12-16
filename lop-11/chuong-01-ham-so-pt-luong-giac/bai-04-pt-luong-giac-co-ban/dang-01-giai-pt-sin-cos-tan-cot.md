# 🔹 Bài 04 (Lớp 11) – Dạng 01: Giải phương trình $\sin, \cos, \tan, \cot$ & Đếm nghiệm trên đoạn

> **Mục tiêu:** Viết chuẩn công thức nghiệm tổng quát của $4$ phương trình lượng giác cơ bản (đồng nhất đơn vị Radian hoặc Độ), tìm đúng nghiệm trên khoảng/đoạn $[\alpha; \beta]$, xác định thời điểm vật qua vị trí lần thứ $n$ và biện luận số nghiệm trên đường tròn lượng giác.

---

## 1. Bảng công thức nghiệm chuẩn ($k \in \mathbb{Z}$)
- **$\sin x = \sin\alpha$:** $\quad x = \alpha + k2\pi \quad$ hoặc $\quad x = \pi - \alpha + k2\pi$. *(Điều kiện có nghiệm của $\sin x = m$ là $|m| \le 1$)*.
  + Đặc biệt: $\sin x = 0 \Leftrightarrow x = k\pi$; $\quad \sin x = 1 \Leftrightarrow x = \dfrac{\pi}{2} + k2\pi$; $\quad \sin x = -1 \Leftrightarrow x = -\dfrac{\pi}{2} + k2\pi$.
- **$\cos x = \cos\alpha$:** $\quad x = \alpha + k2\pi \quad$ hoặc $\quad x = -\alpha + k2\pi$. *(Điều kiện có nghiệm của $\cos x = m$ là $|m| \le 1$)*.
  + Đặc biệt: $\cos x = 0 \Leftrightarrow x = \dfrac{\pi}{2} + k\pi$; $\quad \cos x = 1 \Leftrightarrow x = k2\pi$; $\quad \cos x = -1 \Leftrightarrow x = \pi + k2\pi$.
- **$\tan x = \tan\alpha$:** $\quad x = \alpha + k\pi$ *(luôn có nghiệm với mọi $m \in \mathbb{R}$, nhớ điều kiện $\cos x \ne 0$)*.
- **$\cot x = \cot\alpha$:** $\quad x = \alpha + k\pi$ *(luôn có nghiệm với mọi $m \in \mathbb{R}$, nhớ điều kiện $\sin x \ne 0$)*.

**Quy trình tìm nghiệm thuộc đoạn $[\alpha; \beta]$ (hoặc tìm thời điểm lần thứ $n$):**
1. Giải tất cả các họ nghiệm theo $k \in \mathbb{Z}$ (nhớ chia hệ số trước $x$ cho **cả đuôi chu kỳ $+ k2\pi$ hoặc $+ k\pi$**!).
2. Cho từng họ nghiệm nằm trong $[\alpha; \beta]$ để chặn tìm các số nguyên $k \in \mathbb{Z}$, hoặc liệt kê các giá trị không âm nhỏ nhất của **cả hai họ nghiệm** rồi sắp xếp tăng dần.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia đuôi $+ k2\pi$ (hoặc $+ k\pi$) cho hệ số trước $x$:** Ví dụ từ $3x = k\pi$ phải chia $3$ để ra $x = \dfrac{k\pi}{3}$ (nếu giữ nguyên $+ k\pi$ sẽ bị mất rất nhiều nghiệm trên đoạn!).
2. **Viết lẫn lộn đơn vị Độ và Radian trong cùng một họ nghiệm:** Tuyệt đối **KHÔNG** viết $30^\circ + k2\pi$; phải viết thống nhất $\dfrac{\pi}{6} + k2\pi$ hoặc $30^\circ + k360^\circ$.
3. **Chỉ thay $k = 0$ vào $1$ họ nghiệm khi tìm "nghiệm dương nhỏ nhất" hoặc "lần thứ hai":** Phải kiểm tra các giá trị $k$ nguyên ở **cả hai họ nghiệm** để không bỏ sót thời điểm xuất hiện sớm hơn của họ kia!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Biết tổng tất cả các nghiệm thuộc đoạn $[0; 2\pi]$ của phương trình $2\cos x - 1 = 0$ bằng $k\pi$. Tìm giá trị của $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giải phương trình cơ bản:
  $$2\cos x - 1 = 0 \Leftrightarrow \cos x = \frac{1}{2} = \cos\frac{\pi}{3} \Leftrightarrow x = \frac{\pi}{3} + k2\pi \text{ hoặc } x = -\frac{\pi}{3} + k2\pi \quad (k \in \mathbb{Z})$$
- Tìm các nghiệm thuộc đoạn $[0; 2\pi]$:
  + Họ $x = \dfrac{\pi}{3} + k2\pi \in [0; 2\pi] \Leftrightarrow -\dfrac{1}{6} \le k \le \dfrac{5}{6} \Rightarrow k = 0 \Rightarrow x = \dfrac{\pi}{3}$.
  + Họ $x = -\dfrac{\pi}{3} + k2\pi \in [0; 2\pi] \Leftrightarrow \dfrac{1}{6} \le k \le \dfrac{7}{6} \Rightarrow k = 1 \Rightarrow x = \dfrac{5\pi}{3}$.
- Tổng các nghiệm là $\dfrac{\pi}{3} + \dfrac{5\pi}{3} = 2\pi$, suy ra $k = 2$.
- **Đáp số:** `2`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chia hệ số chu kỳ & ngoặc tròn ở biên)
Hỏi trên nửa khoảng $[0; \pi)$, phương trình $\tan\left(3x - \dfrac{\pi}{4}\right) = -1$ có tất cả bao nhiêu nghiệm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giải phương trình $\tan$:
  $$\tan\left(3x - \frac{\pi}{4}\right) = -1 = \tan\left(-\frac{\pi}{4}\right) \Leftrightarrow 3x - \frac{\pi}{4} = -\frac{\pi}{4} + k\pi \Leftrightarrow 3x = k\pi \Leftrightarrow x = \frac{k\pi}{3} \quad (k \in \mathbb{Z})$$
- Để nghiệm $x$ thuộc nửa khoảng $[0; \pi)$:
  $$0 \le \frac{k\pi}{3} < \pi \Leftrightarrow 0 \le k < 3$$
- Vì $k \in \mathbb{Z}$ nên $k \in \{0; 1; 2\}$, ứng với $3$ nghiệm là $x = 0$, $x = \dfrac{\pi}{3}$, $x = \dfrac{2\pi}{3}$.
- **Đáp số:** `3` *(Bẫy: quên chia $3$ ở $k\pi$ sẽ chỉ ra `1` nghiệm; lấy nhầm dấu `<=` ở biên $\pi)$ sẽ lấy thêm $k = 3$ thành `4`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Thời điểm qua li độ lần thứ hai trong dao động)
Một vật nhỏ dao động điều hòa dọc theo trục thẳng đứng với li độ $x$ (cm) tại thời điểm $t$ (giây, $t \ge 0$) được cho bởi phương trình:
$$x(t) = 6\sin\left(\frac{\pi}{3}t + \frac{\pi}{6}\right)$$
Hỏi kể từ lúc bắt đầu ($t = 0$), vào thời điểm $t$ bằng bao nhiêu giây thì vật đi qua vị trí có li độ $x = -3\text{ cm}$ **lần thứ hai**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Thay $x(t) = -3$ vào phương trình dao động:
  $$6\sin\left(\frac{\pi}{3}t + \frac{\pi}{6}\right) = -3 \Leftrightarrow \sin\left(\frac{\pi}{3}t + \frac{\pi}{6}\right) = -\frac{1}{2} = \sin\left(-\frac{\pi}{6}\right)$$
- Giải hai họ nghiệm ($k \in \mathbb{Z}$):
  + Họ 1: $\dfrac{\pi}{3}t + \dfrac{\pi}{6} = -\dfrac{\pi}{6} + k2\pi \Leftrightarrow \dfrac{\pi}{3}t = -\dfrac{\pi}{3} + k2\pi \Leftrightarrow t = -1 + 6k$.
    Với $t \ge 0$ ($k \ge 1$): ta được các thời điểm $t = 5;\; 11;\; 17\dots$
  + Họ 2: $\dfrac{\pi}{3}t + \dfrac{\pi}{6} = \pi - \left(-\dfrac{\pi}{6}\right) + k2\pi = \dfrac{7\pi}{6} + k2\pi \Leftrightarrow \dfrac{\pi}{3}t = \pi + k2\pi \Leftrightarrow t = 3 + 6k$.
    Với $t \ge 0$ ($k \ge 0$): ta được các thời điểm $t = 3;\; 9;\; 15\dots$
- Sắp xếp các thời điểm $t \ge 0$ của cả hai họ theo thứ tự tăng dần: $t_1 = 3;\; t_2 = 5;\; t_3 = 9;\; t_4 = 11\dots$
- Vậy vật đi qua vị trí $x = -3\text{ cm}$ lần thứ hai vào thời điểm $t = 5$ giây.
- **Đáp số:** `5` *(Bẫy: quên đổi dấu $-\left(-\frac{\pi}{6}\right)$, hoặc chỉ lấy nghiệm ở một họ mà không so sánh cả hai họ).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Biện luận số nghiệm trên đoạn bằng đường tròn)
Có bao nhiêu giá trị **nguyên** của tham số $m$ sao cho phương trình:
$$\cos 2x = \frac{m - 1}{4}$$
có đúng **$2$ nghiệm** thuộc đoạn $\left[0;\; \dfrac{3\pi}{4}\right]$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $u = 2x$. Khi $x$ chạy trên đoạn $\left[0;\; \dfrac{3\pi}{4}\right]$ thì $u$ chạy trên đoạn $\left[0;\; \dfrac{3\pi}{2}\right]$ ($3$ góc phần tư đầu tiên trên đường tròn lượng giác).
- Quan sát sự thay đổi của $\cos u$ trên $\left[0;\; \dfrac{3\pi}{2}\right]$:
  + Khi $u \in [0; \pi]$: $\cos u$ giảm liên tục từ $1$ xuống $-1$ (mỗi giá trị trong $[-1; 1]$ xuất hiện đúng $1$ lần).
  + Khi $u \in \left(\pi;\; \dfrac{3\pi}{2}\right]$: $\cos u$ tăng liên tục từ $-1$ lên $0$ (mỗi giá trị trong $(-1; 0]$ xuất hiện thêm đúng $1$ lần nữa!).
- Do đó phương trình $\cos u = \dfrac{m - 1}{4}$ có đúng **$2$ nghiệm** $u \in \left[0;\; \dfrac{3\pi}{2}\right]$ (tức $2$ nghiệm $x \in \left[0;\; \dfrac{3\pi}{4}\right]$) khi và chỉ khi:
  $$-1 < \frac{m - 1}{4} \le 0$$
  *(Kiểm tra tại hai đầu mút: nếu $= -1$ chỉ có $1$ nghiệm $u = \pi$; nếu $= 0$ có đúng $2$ nghiệm $u = \dfrac{\pi}{2}$ và $u = \dfrac{3\pi}{2}$).*
- Giải bất đẳng thức: $-4 < m - 1 \le 0 \Leftrightarrow -3 < m \le 1$.
- Vì $m \in \mathbb{Z}$ nên $m \in \{-2; -1; 0; 1\}$, gồm $4$ giá trị.
- **Đáp số:** `4` *(Bẫy: đặt sai dấu tại đầu mút $-1$ hoặc $0$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 04 – Dạng 01: Giải PT lượng giác cơ bản & Đếm nghiệm (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ chia hệ số trước x cho cả đuôi chu kỳ k2π/kπ không, có kiểm tra kỹ hai đầu mút đoạn/khoảng không, hay ở Câu 3 có so sánh thứ tự thời điểm của cả hai họ nghiệm không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đếm số nghiệm của sin(2x + π/6) = 1/2 trên đoạn [-π; π] để tôi luyện tiếp.
```
