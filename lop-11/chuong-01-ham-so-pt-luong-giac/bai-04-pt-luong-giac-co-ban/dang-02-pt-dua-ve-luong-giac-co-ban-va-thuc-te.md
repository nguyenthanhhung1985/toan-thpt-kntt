# 🔹 Bài 04 (Lớp 11) – Dạng 02: PT đưa về lượng giác cơ bản & Bài toán thực tế

> **Mục tiêu:** Dùng thành thạo các công thức góc liên quan đặc biệt (để chuyển $\sin u = \pm\cos v$ về cùng $\sin$ hoặc $\cos$), biến đổi tổng thành tích đặt nhân tử chung, luôn đặt điều kiện mẫu/$\tan/\cot$ để loại nghiệm ngoại lai và giải chuẩn bài toán vòng quay Ferris.

---

## 1. Quy trình giải chuẩn cho các phương trình biến đổi về cơ bản
- **Bước 1 (Đặt điều kiện xác định NẾU CÓ):**
  + Phương trình có mẫu thức $\dfrac{A(x)}{B(x)} = 0 \longrightarrow B(x) \ne 0$.
  + Có chứa $\tan u \longrightarrow \cos u \ne 0$; chứa $\cot u \longrightarrow \sin u \ne 0$.
- **Bước 2 (Biến đổi về dạng cơ bản $\sin u = \sin v$ hoặc $\cos u = \cos v$, hoặc phương trình tích):**
  + **Đưa $-\sin u$ về $\sin$:** $-\sin u = \sin(-u)$.
  + **Đưa $-\cos u$ về $\cos$:** $-\cos u = \cos(\pi - u)$.
  + **Đưa $\cos u$ về $\sin$ (hoặc $-\cos u$ về $\sin$):**
    $$\cos u = \sin\left(\frac{\pi}{2} - u\right); \qquad -\cos u = \sin\left(u - \frac{\pi}{2}\right)$$
  + **Gặp $3$ số hạng dạng $\sin 3x + \sin x = \sin 2x$:** Dùng tổng thành tích nhóm $(\sin 3x + \sin x) = 2\sin 2x\cos x$ rồi đặt $\sin 2x$ làm nhân tử chung!
- **Bước 3 (BẮT BUỘC — Đối chiếu điều kiện xác định):** Biểu diễn cả nghiệm và điều kiện bị loại lên **đường tròn lượng giác** để loại sạch các nghiệm làm mẫu bằng $0$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đối chiếu điều kiện mẫu $\ne 0$:** Giải $\dfrac{2\cos^2 x + \cos x - 1}{\sin x} = 0$ mà chỉ giải tử $= 0$, dẫn đến nhận cả $x = \pi$ làm mẫu $\sin \pi = 0$!
2. **Đổi sai dấu khi chuyển $-\cos u$ sang $\sin$:** Chẳng hạn thay $-\cos\left(x + \dfrac{\pi}{6}\right)$ bằng $\sin\left(\dfrac{\pi}{2} - x - \dfrac{\pi}{6}\right)$ là bị thiếu dấu trừ (đúng phải là $\sin\left(x + \dfrac{\pi}{6} - \dfrac{\pi}{2}\right) = \sin\left(x - \dfrac{\pi}{3}\right)$!).
3. **Chia mất nghiệm chung khi thấy $\sin 2x$ ở cả hai vế:** Ví dụ từ $2\sin 2x\cos x = \sin 2x$ mà vội chia hai vế cho $\sin 2x$ sẽ làm mất toàn bộ họ nghiệm $\sin 2x = 0$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đưa về $\sin u = \sin v$)
Hỏi trên đoạn $[0; 2\pi]$, phương trình $\sin 2x + \cos\left(x + \dfrac{\pi}{6}\right) = 0$ có tất cả bao nhiêu nghiệm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chuyển $-\cos\left(x + \dfrac{\pi}{6}\right)$ về $\sin$ bằng công thức $-\cos u = \sin\left(u - \dfrac{\pi}{2}\right)$:
  $$\sin 2x = -\cos\left(x + \frac{\pi}{6}\right) = \sin\left(x + \frac{\pi}{6} - \frac{\pi}{2}\right) = \sin\left(x - \frac{\pi}{3}\right)$$
- Giải hai họ nghiệm ($k \in \mathbb{Z}$):
  + Họ 1: $2x = x - \dfrac{\pi}{3} + k2\pi \Leftrightarrow x = -\dfrac{\pi}{3} + k2\pi$.
    Trên $[0; 2\pi]$, chọn $k = 1$ được $x = \dfrac{5\pi}{3}$ ($1$ nghiệm).
  + Họ 2: $2x = \pi - \left(x - \dfrac{\pi}{3}\right) + k2\pi \Leftrightarrow 3x = \dfrac{4\pi}{3} + k2\pi \Leftrightarrow x = \dfrac{4\pi}{9} + \dfrac{k2\pi}{3}$.
    Trên $[0; 2\pi]$, lần lượt thay $k = 0, 1, 2$ được $3$ nghiệm là $\dfrac{4\pi}{9},\; \dfrac{10\pi}{9},\; \dfrac{16\pi}{9}$.
- Vì $4$ giá trị tìm được đôi một khác nhau, phương trình có tất cả $1 + 3 = 4$ nghiệm trên $[0; 2\pi]$.
- **Đáp số:** `4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy điều kiện mẫu $\sin x \ne 0$)
Hỏi trên khoảng $(0; 2\pi)$, phương trình $\dfrac{2\cos^2 x + \cos x - 1}{\sin x} = 0$ có tất cả bao nhiêu nghiệm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Điều kiện xác định:** $\sin x \ne 0 \Leftrightarrow x \ne k\pi$ ($k \in \mathbb{Z}$). Trên khoảng $(0; 2\pi)$, bắt buộc $x \ne \pi$.
- Cho tử số bằng $0$:
  $$2\cos^2 x + \cos x - 1 = 0 \Leftrightarrow (2\cos x - 1)(\cos x + 1) = 0 \Leftrightarrow \cos x = \frac{1}{2} \text{ hoặc } \cos x = -1$$
- Xét từng nhánh trên khoảng mở $(0; 2\pi)$:
  + Với $\cos x = -1 \Leftrightarrow x = \pi + k2\pi$: trên $(0; 2\pi)$ có $x = \pi$, nhưng **vi phạm điều kiện $\sin x \ne 0$ nên bị LOẠI**!
  + Với $\cos x = \dfrac{1}{2} \Leftrightarrow x = \pm\dfrac{\pi}{3} + k2\pi$: trên $(0; 2\pi)$ có $2$ nghiệm là $x = \dfrac{\pi}{3}$ và $x = \dfrac{5\pi}{3}$ (cả hai đều thỏa $\sin x \ne 0$).
- Vậy phương trình có $2$ nghiệm trên $(0; 2\pi)$.
- **Đáp số:** `2` *(Bẫy: quên điều kiện mẫu thức sẽ đếm nhầm thêm nghiệm $x = \pi$ thành `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Cabin vòng quay Mặt Trời Ferris Wheel)
Một vòng quay Mặt Trời có bán kính $20\text{ m}$, tâm quay ở độ cao $25\text{ m}$ so với mặt đất và quay đều một vòng hết $60$ giây. Độ cao $h$ (mét) của một cabin so với mặt đất sau $t$ giây ($t \ge 0$) được mô tả bởi công thức:
$$h(t) = 25 - 20\cos\left(\frac{\pi}{30}t\right)$$
Hỏi trong vòng quay đầu tiên ($0 \le t \le 60$), cabin ở độ cao **từ $35\text{ m}$ trở lên** trong tổng cộng bao nhiêu giây?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tìm hai thời điểm cabin đạt đúng độ cao $h(t) = 35\text{ m}$ trong vòng đầu tiên ($0 \le t \le 60$):
  $$25 - 20\cos\left(\frac{\pi}{30}t\right) = 35 \Leftrightarrow -20\cos\left(\frac{\pi}{30}t\right) = 10 \Leftrightarrow \cos\left(\frac{\pi}{30}t\right) = -\frac{1}{2}$$
- Khi $t \in [0; 60]$ thì góc $u = \dfrac{\pi}{30}t \in [0; 2\pi]$, giải phương trình $\cos u = -\dfrac{1}{2}$ trên $[0; 2\pi]$ được hai giá trị:
  + $\dfrac{\pi}{30}t_1 = \dfrac{2\pi}{3} \Leftrightarrow t_1 = 20\text{ (giây)}$
  + $\dfrac{\pi}{30}t_2 = \dfrac{4\pi}{3} \Leftrightarrow t_2 = 40\text{ (giây)}$
- Kiểm tra tại $t = 30$: $h(30) = 25 - 20\cos\pi = 45\text{ m} \ge 35\text{ m}$. Vậy cabin ở độ cao $\ge 35\text{ m}$ liên tục từ giây thứ $20$ đến giây thứ $40$.
- Tổng thời gian thỏa mãn trong vòng đầu tiên là: $40 - 20 = 20\text{ (giây)}$.
- **Đáp số:** `20` *(Bẫy: quên dấu âm ở $\cos = -\dfrac{1}{2}$ mà giải $\cos = +\dfrac{1}{2}$ sẽ ra sai thành $50 - 10 = 40$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tổng thành tích đưa về phương trình tích)
Biết tổng tất cả các nghiệm thuộc đoạn $[0; \pi]$ của phương trình $\sin 3x + \sin x = \sin 2x$ có dạng $\dfrac{a\pi}{b}$ (với $\dfrac{a}{b}$ là phân số tối giản, $a, b \in \mathbb{N}^*$). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Áp dụng công thức biến đổi tổng thành tích $\sin 3x + \sin x = 2\sin 2x\cos x$:
  $$2\sin 2x\cos x = \sin 2x \Leftrightarrow \sin 2x(2\cos x - 1) = 0$$
- Phương trình tương đương với hai trường hợp (tuyệt đối không chia hai vế cho $\sin 2x$!):
  + **Trường hợp 1:** $\sin 2x = 0 \Leftrightarrow 2x = k\pi \Leftrightarrow x = \dfrac{k\pi}{2}$.
    Trên đoạn $[0; \pi]$, ta được $3$ nghiệm: $x \in \left\{0;\; \dfrac{\pi}{2};\; \pi\right\}$.
  + **Trường hợp 2:** $2\cos x - 1 = 0 \Leftrightarrow \cos x = \dfrac{1}{2} \Leftrightarrow x = \pm\dfrac{\pi}{3} + k2\pi$.
    Trên đoạn $[0; \pi]$, ta được $1$ nghiệm: $x = \dfrac{\pi}{3}$.
- Cả $4$ nghiệm $\left\{0;\; \dfrac{\pi}{3};\; \dfrac{\pi}{2};\; \pi\right\}$ đều phân biệt, có tổng là:
  $$0 + \frac{\pi}{3} + \frac{\pi}{2} + \pi = \frac{11\pi}{6}$$
- Đối chiếu với $\dfrac{a\pi}{b}$, ta có $a = 11$ và $b = 6$. Vậy $a + b = 11 + 6 = 17$.
- **Đáp số:** `17` *(Bẫy: chia bỏ mất $\sin 2x$ sẽ đánh mất tới $3$ nghiệm $0,\; \dfrac{\pi}{2},\; \pi$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 04 – Dạng 02: PT đưa về lượng giác cơ bản & Thực tế (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đặt điều kiện mẫu/tan/cot và loại nghiệm ngoại lai không, có giữ lại nhân tử chung sin 2x thay vì chia bỏ mất nghiệm không, hay ở Câu 3 có giải đúng dấu âm của cos(πt/30) = -1/2 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán giải phương trình lượng giác có chứa tan x để tôi rèn phản xạ đối chiếu điều kiện.
```
