# 🔹 Bài 11 (Lớp 12) – Dạng 02: Nguyên hàm hàm số lượng giác & Biến đổi hạ bậc

> **Mục tiêu:** Phân biệt chính xác dấu $+/-$ giữa **đạo hàm** và **nguyên hàm** của $\sin x, \cos x$; biết vận dụng hằng đẳng thức $\sin^2 x + \cos^2 x = 1$, $\tan^2 x = \dfrac{1}{\cos^2 x} - 1$ và **công thức hạ bậc** để đưa các hàm lượng giác về bảng nguyên hàm chuẩn (`Bài 4.3` SGK).

---

## 1. Bảng công thức chuẩn Nguyên hàm Lượng giác & Biến đổi nhanh

| Hàm số | Họ nguyên hàm chuẩn | Mẹo nhớ & Biến đổi hay dùng |
|---|---|---|
| **$\int \sin x\, dx$** | **$-\cos x + C$** | **Nhớ ngược với đạo hàm:** $(\cos x)' = -\sin x$ nên $\int \sin x\, dx$ phải có **dấu trừ**! |
| **$\int \cos x\, dx$** | **$\sin x + C$** | $(\sin x)' = +\cos x \Rightarrow \int \cos x\, dx = +\sin x + C$. |
| **$\int \dfrac{1}{\cos^2 x}\, dx$** | **$\tan x + C$** | Dùng khi gặp **$\tan^2 x = \dfrac{1}{\cos^2 x} - 1$**. |
| **$\int \dfrac{1}{\sin^2 x}\, dx$** | **$-\cot x + C$** | Chú ý **dấu trừ**! Dùng khi gặp $\cot^2 x = \dfrac{1}{\sin^2 x} - 1$. |
| **Hạ bậc & Nhân đôi** | $\sin^2 x = \dfrac{1 - \cos 2x}{2}$<br>$\cos^2 x = \dfrac{1 + \cos 2x}{2}$ | • $\sin x\cos x = \dfrac{1}{2}\sin 2x$<br>• $\int \cos(ax)\,dx = \dfrac{1}{a}\sin(ax) + C$,\quad $\int \sin(ax)\,dx = -\dfrac{1}{a}\cos(ax) + C$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu $\int \sin x\, dx$ thành $+\cos x$** (và $\int \cos x\, dx$ thành $-\sin x$) do lẫn lộn với công thức đạo hàm! *(Cách tự kiểm tra: lấy đạo hàm kết quả vừa tìm, nếu không khớp lại đề bài là sai dấu ngay!)*
2. **Quên chia hệ số góc $2$ khi lấy nguyên hàm $\cos 2x$ hoặc $\sin 2x$** sau khi hạ bậc.
3. **Thấy $\sin^2 x$ lại tự viết thành $\dfrac{\sin^3 x}{3}$:** Sai hoàn toàn! Không có công thức $\int u^2 dx = \frac{u^3}{3}$ khi thiếu $u'$. Bắt buộc phải hạ bậc!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Nguyên hàm $\sin x, \cos x$ & tìm $C$)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = 2\sin x + 3\cos x$ thỏa mãn $F(0) = 4$. Tính giá trị $F\left(\dfrac{\pi}{2}\right)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tìm họ nguyên hàm (kiểm tra kỹ dấu!):
  $$F(x) = \int (2\sin x + 3\cos x)\,dx = -2\cos x + 3\sin x + C$$
- Từ $F(0) = 4$: $-2\cos 0 + 3\sin 0 + C = 4 \Leftrightarrow -2 + 0 + C = 4 \Leftrightarrow C = 6$.
- Thay $x = \dfrac{\pi}{2}$:
  $$F\left(\frac{\pi}{2}\right) = -2\cos\frac{\pi}{2} + 3\sin\frac{\pi}{2} + 6 = 0 + 3\cdot 1 + 6 = 9$$
- **Đáp số:** `9` *(Bẫy: nhầm dấu $\int \sin x = +\cos x$ ra `5`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tách tử bằng $\sin^2 x + \cos^2 x = 1$ — Bài 4.3 SGK)
Cho hàm số $f(x) = \dfrac{1}{\sin^2 x \cos^2 x}$ xác định trên khoảng $\left(0; \dfrac{\pi}{2}\right)$. Biết $F(x)$ là một nguyên hàm của $f(x)$ trên $\left(0; \dfrac{\pi}{2}\right)$ thỏa mãn $F\left(\dfrac{\pi}{4}\right) = 0$. Tính giá trị biểu thức $3\left[F\left(\dfrac{\pi}{3}\right)\right]^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Thay $1 = \sin^2 x + \cos^2 x$ lên tử số để tách thành $2$ phân thức cơ bản:
  $$f(x) = \frac{\sin^2 x + \cos^2 x}{\sin^2 x \cos^2 x} = \frac{1}{\cos^2 x} + \frac{1}{\sin^2 x}$$
- Lấy nguyên hàm trên $\left(0; \dfrac{\pi}{2}\right)$:
  $$F(x) = \tan x - \cot x + C$$
- Từ $F\left(\dfrac{\pi}{4}\right) = 0 \Rightarrow \tan\dfrac{\pi}{4} - \cot\dfrac{\pi}{4} + C = 0 \Leftrightarrow 1 - 1 + C = 0 \Leftrightarrow C = 0$.
- Tại $x = \dfrac{\pi}{3}$: $F\left(\dfrac{\pi}{3}\right) = \tan\dfrac{\pi}{3} - \cot\dfrac{\pi}{3} = \sqrt{3} - \dfrac{1}{\sqrt{3}} = \dfrac{2}{\sqrt{3}}$.
- Vậy $3\left[F\left(\dfrac{\pi}{3}\right)\right]^2 = 3 \cdot \left(\dfrac{2}{\sqrt{3}}\right)^2 = 3 \cdot \dfrac{4}{3} = 4$.
- **Đáp số:** `4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Biến đổi hạ bậc $\sin^2 x$)
Biết $F(x)$ là một nguyên hàm của hàm số $f(x) = 4\sin^2 x$ thỏa mãn $F(0) = 1$. Khi viết $F\left(\dfrac{\pi}{2}\right) = a\pi + b$ (với $a, b$ là các số nguyên), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Dùng công thức hạ bậc $\sin^2 x = \dfrac{1 - \cos 2x}{2}$:
  $$f(x) = 4 \cdot \frac{1 - \cos 2x}{2} = 2 - 2\cos 2x$$
- Lấy nguyên hàm (nhớ chia cho $2$ khi lấy nguyên hàm $\cos 2x$):
  $$F(x) = 2x - 2\cdot \frac{1}{2}\sin 2x + C = 2x - \sin 2x + C$$
- Từ $F(0) = 1 \Rightarrow 0 - 0 + C = 1 \Leftrightarrow C = 1$.
- Thay $x = \dfrac{\pi}{2}$:
  $$F\left(\frac{\pi}{2}\right) = 2\cdot \frac{\pi}{2} - \sin\pi + 1 = \pi + 1$$
- Suy ra $a = 1$ và $b = 1$, nên $a + b = 1 + 1 = 2$.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Kết hợp công thức nhân đôi và góc nửa $\dfrac{x}{2}$)
Cho hàm số $f(x) = 4\sin x \cos x + 2\cos^2 \dfrac{x}{2}$. Biết $F(x)$ là một nguyên hàm của $f(x)$ thỏa mãn $F(0) = 3$. Khi viết $F(\pi) = a\pi + b$ ($a, b \in \mathbb{Z}$), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Rút gọn $f(x)$ bằng công thức nhân đôi và hạ bậc:
  + $4\sin x\cos x = 2(2\sin x\cos x) = 2\sin 2x$.
  + $2\cos^2 \dfrac{x}{2} = 1 + \cos x$.
  $\Rightarrow f(x) = 2\sin 2x + 1 + \cos x$.
- Lấy nguyên hàm từng số hạng:
  $$F(x) = 2\cdot \left(-\frac{1}{2}\cos 2x\right) + x + \sin x + C = -\cos 2x + x + \sin x + C$$
- Từ $F(0) = 3 \Rightarrow -\cos 0 + 0 + \sin 0 + C = 3 \Leftrightarrow -1 + C = 3 \Leftrightarrow C = 4$.
- Thay $x = \pi$:
  $$F(\pi) = -\cos(2\pi) + \pi + \sin\pi + 4 = -1 + \pi + 0 + 4 = \pi + 3$$
- Suy ra $a = 1,\; b = 3 \Rightarrow a + b = 1 + 3 = 4$.
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 11 – Dạng 02: Nguyên hàm lượng giác (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đặt đúng dấu âm cho nguyên hàm sin x và 1/sin²x không, và ở Câu 3, 4 có áp dụng đúng công thức hạ bậc trước khi lấy nguyên hàm không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: làm thế nào để tìm một nguyên hàm của hàm số f(x) = tan²x trên khoảng (-π/2; π/2)?
```
