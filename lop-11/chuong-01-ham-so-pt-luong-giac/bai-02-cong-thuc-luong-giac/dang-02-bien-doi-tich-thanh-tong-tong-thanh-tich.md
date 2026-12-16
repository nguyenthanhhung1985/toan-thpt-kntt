# 🔹 Bài 02 (Lớp 11) – Dạng 02: Biến đổi Tích ↔ Tổng & Rút gọn biểu thức

> **Mục tiêu:** Thuộc lòng cả hai chiều biến đổi Tích thành Tổng và Tổng thành Tích (đặc biệt tránh bẫy dấu âm ở $\sin a\sin b$ và $\cos u - \cos v$), biết ghép cặp đối xứng trong phân thức và nhân thêm $\sin$ để tạo chuỗi nhân đôi liên hoàn.

---

## 1. Bảng công thức biến đổi Tích $\leftrightarrow$ Tổng (cần thuộc chính xác)
- **Biến đổi Tích thành Tổng (luôn có hệ số $\dfrac{1}{2}$ và góc $a - b$ viết TRƯỚC):**
  + $\cos a\cos b = \dfrac{1}{2}\left[\cos(a - b) + \cos(a + b)\right]$
  + $\sin a\sin b = \dfrac{1}{2}\left[\cos(a - b) - \cos(a + b)\right]$ *(cẩn thận dấu trừ!)*
  + $\sin a\cos b = \dfrac{1}{2}\left[\sin(a + b) + \sin(a - b)\right]$
- **Biến đổi Tổng thành Tích (luôn có số $2$, nửa tổng $\dfrac{u+v}{2}$ trước, nửa hiệu $\dfrac{u-v}{2}$ sau):**
  + $\cos u + \cos v = 2\cos\dfrac{u + v}{2}\cos\dfrac{u - v}{2}$
  + $\cos u - \cos v = -2\sin\dfrac{u + v}{2}\sin\dfrac{u - v}{2}$ *(cẩn thận dấu trừ **`-2`** ở đầu!)*
  + $\sin u + \sin v = 2\sin\dfrac{u + v}{2}\cos\dfrac{u - v}{2}$
  + $\sin u - \sin v = 2\cos\dfrac{u + v}{2}\sin\dfrac{u - v}{2}$

**Mẹo giải phân thức & chuỗi tích nâng cao:**
1. Gặp phân thức $3$ số hạng như $\dfrac{\sin x + \sin 3x + \sin 5x}{\cos x + \cos 3x + \cos 5x}$: luôn **ghép số hạng đầu và cuối** ($x$ với $5x$) để trung bình cộng ra đúng số hạng ở giữa ($3x$), rồi đặt nhân tử chung!
2. Gặp tích $\cos\alpha\cos 2\alpha\cos 4\alpha\dots$ (góc nhân đôi liên tiếp): **nhân cả hai vế với $\sin\alpha \ne 0$** rồi dùng $\sin 2u = 2\sin u\cos u$ gộp dây chuyền từ trái sang phải!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu trừ `−2` trong $\cos u - \cos v = -2\sin\dfrac{u + v}{2}\sin\dfrac{u - v}{2}$:** Hoặc viết ngược $\cos(a + b) - \cos(a - b)$ trong công thức $\sin a\sin b$.
2. **Quên hệ số $\dfrac{1}{2}$ khi đổi Tích thành Tổng (hoặc quên số $2$ khi đổi Tổng thành Tích).**
3. **Ở bước chốt của chuỗi $\cos\dfrac{\pi}{7}\cos\dfrac{2\pi}{7}\cos\dfrac{4\pi}{7}$, nhầm dấu $\sin\dfrac{8\pi}{7} = \sin\dfrac{\pi}{7}$:** Vì $\dfrac{8\pi}{7} = \pi + \dfrac{\pi}{7}$ nên **$\sin\dfrac{8\pi}{7} = -\sin\dfrac{\pi}{7}$** (phải có dấu âm)!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tích thành Tổng)
Tính giá trị của biểu thức $A = 4\cos 75^\circ \cos 15^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức biến đổi tích thành tổng $\cos a\cos b = \dfrac{1}{2}[\cos(a - b) + \cos(a + b)]$:
  $$A = 4 \cdot \frac{1}{2}\left[\cos(75^\circ - 15^\circ) + \cos(75^\circ + 15^\circ)\right] = 2(\cos 60^\circ + \cos 90^\circ)$$
- Thay $\cos 60^\circ = \dfrac{1}{2}$ và $\cos 90^\circ = 0$:
  $$A = 2\left(\frac{1}{2} + 0\right) = 1$$
- **Đáp số:** `1` *(Bẫy: quên hệ số $\dfrac{1}{2}$ sẽ tính sai thành `2`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy dấu âm của $\sin a\sin b$ và $\cos u - \cos v$)
Tính giá trị của biểu thức:
$$B = 12\sin 75^\circ \sin 15^\circ + \frac{\cos 50^\circ - \cos 10^\circ}{\sin 20^\circ}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tính số hạng thứ nhất bằng công thức $\sin a\sin b = \dfrac{1}{2}[\cos(a - b) - \cos(a + b)]$:
  $$12\sin 75^\circ\sin 15^\circ = 12\cdot \frac{1}{2}\left[\cos 60^\circ - \cos 90^\circ\right] = 6\left(\frac{1}{2} - 0\right) = 3$$
- Tính số hạng thứ hai bằng công thức $\cos u - \cos v = -2\sin\dfrac{u + v}{2}\sin\dfrac{u - v}{2}$:
  $$\frac{\cos 50^\circ - \cos 10^\circ}{\sin 20^\circ} = \frac{-2\sin\dfrac{50^\circ + 10^\circ}{2}\sin\dfrac{50^\circ - 10^\circ}{2}}{\sin 20^\circ} = \frac{-2\sin 30^\circ \sin 20^\circ}{\sin 20^\circ} = -2\sin 30^\circ = -2\cdot \frac{1}{2} = -1$$
- Cộng hai phần lại: $B = 3 + (-1) = 2$.
- **Đáp số:** `2` *(Bẫy: quên dấu `-` ở công thức $\cos 50^\circ - \cos 10^\circ$ sẽ tính sai thành $3 + 1 = 4$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Rút gọn phân thức lượng giác $3$ số hạng)
Xét biểu thức $K(x) = \dfrac{\sin x + \sin 3x + \sin 5x}{\cos x + \cos 3x + \cos 5x}$ (với các giá trị $x$ làm mẫu thức khác $0$). Biết rằng sau khi rút gọn, ta viết được $K(x) = \tan(kx)$ với $k$ là một hằng số nguyên dương. Tính giá trị của $k + K\left(\dfrac{\pi}{12}\right)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Ghép số hạng đầu và cuối ($x$ và $5x$) ở cả tử và mẫu rồi dùng công thức tổng thành tích:
  + Tử số: $(\sin 5x + \sin x) + \sin 3x = 2\sin 3x\cos 2x + \sin 3x = \sin 3x(2\cos 2x + 1)$.
  + Mẫu số: $(\cos 5x + \cos x) + \cos 3x = 2\cos 3x\cos 2x + \cos 3x = \cos 3x(2\cos 2x + 1)$.
- Khi $2\cos 2x + 1 \ne 0$ và $\cos 3x \ne 0$, rút gọn thừa số chung $(2\cos 2x + 1)$:
  $$K(x) = \frac{\sin 3x}{\cos 3x} = \tan 3x \Rightarrow k = 3$$
- Tại $x = \dfrac{\pi}{12}$ (lưu ý $2\cos\dfrac{\pi}{6} + 1 = \sqrt{3} + 1 \ne 0$), ta có:
  $$K\left(\frac{\pi}{12}\right) = \tan\left(3\cdot \frac{\pi}{12}\right) = \tan\frac{\pi}{4} = 1$$
- Vậy $k + K\left(\dfrac{\pi}{12}\right) = 3 + 1 = 4$.
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tích chuỗi nhân đôi góc $\frac{\pi}{7}$)
Tính giá trị của tích lượng giác sau:
$$P = 16\cos\frac{\pi}{7}\cos\frac{2\pi}{7}\cos\frac{4\pi}{7}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Nhận thấy các góc $\dfrac{\pi}{7},\; \dfrac{2\pi}{7},\; \dfrac{4\pi}{7}$ tăng gấp đôi liên tiếp, ta nhân cả hai vế của $P$ với $\sin\dfrac{\pi}{7} \ne 0$ rồi áp dụng liên tiếp công thức $2\sin u\cos u = \sin 2u$:
  $$\sin\frac{\pi}{7}\cdot P = 8\cdot \left(2\sin\frac{\pi}{7}\cos\frac{\pi}{7}\right)\cos\frac{2\pi}{7}\cos\frac{4\pi}{7} = 8\sin\frac{2\pi}{7}\cos\frac{2\pi}{7}\cos\frac{4\pi}{7}$$
  $$= 4\cdot \left(2\sin\frac{2\pi}{7}\cos\frac{2\pi}{7}\right)\cos\frac{4\pi}{7} = 4\sin\frac{4\pi}{7}\cos\frac{4\pi}{7} = 2\cdot \left(2\sin\frac{4\pi}{7}\cos\frac{4\pi}{7}\right) = 2\sin\frac{8\pi}{7}$$
- Áp dụng công thức góc hơn kém $\pi$:
  $$\sin\frac{8\pi}{7} = \sin\left(\pi + \frac{\pi}{7}\right) = -\sin\frac{\pi}{7}$$
- Thay vào đẳng thức trên: $\sin\dfrac{\pi}{7}\cdot P = -2\sin\dfrac{\pi}{7}$. Chia cả hai vế cho $\sin\dfrac{\pi}{7} \ne 0$, ta được $P = -2$.
- **Đáp số:** `-2` *(Bẫy: viết nhầm $\sin\dfrac{8\pi}{7} = +\sin\dfrac{\pi}{7}$ sẽ ra sai thành `+2`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 02 – Dạng 02: Biến đổi Tích ↔ Tổng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ đúng dấu âm ở công thức sin a · sin b và cos u - cos v không, có biết ghép cặp đầu-cuối trong phân thức 3 số hạng không, hay ở Câu 4 có đổi đúng dấu của sin(8π/7) = -sin(π/7) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính tổng hoặc tích chuỗi góc π/9 (như 8 cos(π/9) cos(2π/9) cos(4π/9)) để tôi luyện tiếp.
```
