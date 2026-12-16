# 🔹 Bài 01 (Lớp 11) – Dạng 02: Tính GTLG & Góc có liên quan đặc biệt

> **Mục tiêu:** Thành thạo xét dấu $\sin, \cos, \tan, \cot$ trên cả $4$ góc phần tư, thuộc nhuần nhuyễn $5$ nhóm góc liên quan đặc biệt (*Đối – Bù – Phụ – Hơn kém $\pi$ – Hơn kém $\frac{\pi}{2}$*) và xử lý chuẩn bẫy xét dấu trên nửa góc phần tư.

---

## 1. Bảng dấu 4 góc phần tư & Quy tắc "Cos đối – Sin bù – Phụ chéo – Tan/Cot hơn kém $\pi$"
- **Dấu của $\sin\alpha, \cos\alpha, \tan\alpha, \cot\alpha$:**
  + Phần tư I $\left(0; \dfrac{\pi}{2}\right)$: **Cả $4$ đều dương** ($+$).
  + Phần tư II $\left(\dfrac{\pi}{2}; \pi\right)$: **Chỉ $\sin > 0$**; còn $\cos, \tan, \cot < 0$.
  + Phần tư III $\left(\pi; \dfrac{3\pi}{2}\right)$: **$\tan, \cot > 0$**; còn $\sin, \cos < 0$.
  + Phần tư IV $\left(\dfrac{3\pi}{2}; 2\pi\right)$: **Chỉ $\cos > 0$**; còn $\sin, \tan, \cot < 0$.
- **5 nhóm góc có liên quan đặc biệt:**
  1. **Đối nhau ($\alpha$ và $-\alpha$) — *"Cos đối"*:** $\cos(-\alpha) = \cos\alpha$; ba giá trị còn lại **đổi dấu**.
  2. **Bù nhau ($\alpha$ và $\pi - \alpha$) — *"Sin bù"*:** $\sin(\pi - \alpha) = \sin\alpha$; ba giá trị còn lại **đổi dấu**.
  3. **Hơn kém $\pi$ ($\alpha$ và $\pi + \alpha$) — *"Tan, Cot hơn kém $\pi$"*:** $\tan(\pi + \alpha) = \tan\alpha$, $\cot(\pi + \alpha) = \cot\alpha$; còn $\sin, \cos$ **đổi dấu**.
  4. **Phụ nhau ($\alpha$ và $\dfrac{\pi}{2} - \alpha$) — *"Phụ chéo"*:** $\sin \leftrightarrow \cos$, $\tan \leftrightarrow \cot$ (giữ nguyên dấu dương).
  5. **Hơn kém $\dfrac{\pi}{2}$ ($\dfrac{\pi}{2} + \alpha$):** Vẫn **chéo hàm**, nhưng chú ý dấu của góc $\dfrac{\pi}{2} + \alpha$:
     $$\sin\left(\frac{\pi}{2} + \alpha\right) = \cos\alpha; \quad \cos\left(\frac{\pi}{2} + \alpha\right) = -\sin\alpha; \quad \tan\left(\frac{\pi}{2} + \alpha\right) = -\cot\alpha; \quad \cot\left(\frac{\pi}{2} + \alpha\right) = -\tan\alpha$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu $\cos\left(\dfrac{\pi}{2} + \alpha\right) = \sin\alpha$:** Quên rằng khi $\alpha$ là góc nhọn thì $\dfrac{\pi}{2} + \alpha$ rơi vào góc phần tư II (nơi $\cos < 0$), nên bắt buộc phải có dấu trừ: **$\cos\left(\dfrac{\pi}{2} + \alpha\right) = -\sin\alpha$**!
2. **Quên dấu âm ở góc phần tư III, IV khi khai căn:** Ví dụ ở góc phần tư III $\left(\pi < \alpha < \dfrac{3\pi}{2}\right)$ có $\tan\alpha = 3 > 0$, nhiều bạn quên mất cả $\sin\alpha$ lẫn $\cos\alpha$ ở đây đều **âm ($< 0$)**!
3. **Không xét được dấu của $\sin\alpha + \cos\alpha$ trong góc phần tư II hoặc IV:** Trong góc phần tư II, $\sin\alpha > 0, \cos\alpha < 0$, nên dấu của tổng $\sin\alpha + \cos\alpha$ phụ thuộc vào việc $\alpha$ nằm trước hay sau $\dfrac{3\pi}{4}$ (tại $\dfrac{3\pi}{4}$ thì $\sin + \cos = 0$; từ $\dfrac{3\pi}{4}$ đến $\pi$ thì $|\cos\alpha| > \sin\alpha \Rightarrow \sin\alpha + \cos\alpha < 0$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Góc phần tư IV)
Cho góc lượng giác $\alpha$ thỏa mãn $\dfrac{3\pi}{2} < \alpha < 2\pi$ và $\cos\alpha = \dfrac{3}{5}$. Tính giá trị biểu thức $P = 5\sin\alpha + 3\tan\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Ta có $\sin^2\alpha = 1 - \cos^2\alpha = 1 - \left(\dfrac{3}{5}\right)^2 = \dfrac{16}{25} \Rightarrow \sin\alpha = \pm\dfrac{4}{5}$.
- Vì $\dfrac{3\pi}{2} < \alpha < 2\pi$ ($\alpha$ thuộc góc phần tư thứ IV) nên $\sin\alpha < 0$, suy ra $\sin\alpha = -\dfrac{4}{5}$.
- Khi đó $\tan\alpha = \dfrac{\sin\alpha}{\cos\alpha} = \dfrac{-4/5}{3/5} = -\dfrac{4}{3}$.
- Thay vào $P$: $P = 5\cdot \left(-\dfrac{4}{5}\right) + 3\cdot \left(-\dfrac{4}{3}\right) = -4 - 4 = -8$.
- **Đáp số:** `-8` *(Bẫy: quen như lớp 10 lấy $\sin\alpha > 0$ sẽ tính sai thành `+8`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc liên quan đặc biệt)
Với mọi góc $\alpha$ mà các biểu thức sau đều có nghĩa, rút gọn biểu thức:
$$A = 2\cos\left(\frac{\pi}{2} + \alpha\right) + \sin(\pi - \alpha) - \sin(\pi + \alpha) + 3\tan(\pi + \alpha)\cdot\tan\left(\frac{\pi}{2} - \alpha\right)$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng đúng công thức $5$ nhóm góc liên quan đặc biệt cho từng số hạng:
  + $\cos\left(\dfrac{\pi}{2} + \alpha\right) = -\sin\alpha$
  + $\sin(\pi - \alpha) = \sin\alpha$
  + $\sin(\pi + \alpha) = -\sin\alpha$
  + $\tan(\pi + \alpha) = \tan\alpha$ và $\tan\left(\dfrac{\pi}{2} - \alpha\right) = \cot\alpha$
- Thay vào biểu thức $A$:
  $$A = 2(-\sin\alpha) + \sin\alpha - (-\sin\alpha) + 3(\tan\alpha\cdot \cot\alpha)$$
  $$= (-2\sin\alpha + \sin\alpha + \sin\alpha) + 3\cdot 1 = 0 + 3 = 3$$
- **Đáp số:** `3` *(Bẫy: viết nhầm $\cos\left(\dfrac{\pi}{2} + \alpha\right) = +\sin\alpha$ sẽ không triệt tiêu được $\sin\alpha$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Góc phần tư III & Chia phân thức)
Cho góc lượng giác $\alpha$ thỏa mãn $\pi < \alpha < \dfrac{3\pi}{2}$ và $\tan\alpha = 3$. Tính giá trị biểu thức:
$$K = \frac{5\sin\alpha - 3\cos\alpha}{\sin\alpha + \cos\alpha} + 2\sqrt{10}\sin\alpha$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Tính phân thức đầu:** Chia cả tử và mẫu cho $\cos\alpha \ne 0$:
  $$\frac{5\sin\alpha - 3\cos\alpha}{\sin\alpha + \cos\alpha} = \frac{5\tan\alpha - 3}{\tan\alpha + 1} = \frac{5\cdot 3 - 3}{3 + 1} = \frac{12}{4} = 3$$
- **Tính $2\sqrt{10}\sin\alpha$:**
  + Áp dụng hệ thức $1 + \cot^2\alpha = \dfrac{1}{\sin^2\alpha}$ (với $\cot\alpha = \dfrac{1}{\tan\alpha} = \dfrac{1}{3}$):
    $$\frac{1}{\sin^2\alpha} = 1 + \frac{1}{9} = \frac{10}{9} \Rightarrow \sin^2\alpha = \frac{9}{10}$$
  + Vì $\pi < \alpha < \dfrac{3\pi}{2}$ ($\alpha$ thuộc góc phần tư thứ III) nên **$\sin\alpha < 0$**, suy ra $\sin\alpha = -\dfrac{3}{\sqrt{10}}$.
  + Do đó $2\sqrt{10}\sin\alpha = 2\sqrt{10}\cdot \left(-\dfrac{3}{\sqrt{10}}\right) = -6$.
- Cộng hai phần lại: $K = 3 + (-6) = -3$.
- **Đáp số:** `-3` *(Bẫy: quên $\sin\alpha < 0$ ở góc phần tư III sẽ tính sai thành $3 + 6 = 9$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xét dấu trên nửa góc phần tư $\left(\frac{3\pi}{4}; \pi\right)$)
Cho góc lượng giác $\alpha$ thỏa mãn $\dfrac{3\pi}{4} < \alpha < \pi$ và $\tan\alpha + \cot\alpha = -\dfrac{25}{12}$. Tính giá trị của biểu thức $M = \sin\alpha + \cos\alpha$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Biến đổi giả thiết $\tan\alpha + \cot\alpha = -\dfrac{25}{12}$:
  $$\frac{\sin\alpha}{\cos\alpha} + \frac{\cos\alpha}{\sin\alpha} = -\frac{25}{12} \Leftrightarrow \frac{\sin^2\alpha + \cos^2\alpha}{\sin\alpha\cos\alpha} = -\frac{25}{12} \Leftrightarrow \frac{1}{\sin\alpha\cos\alpha} = -\frac{25}{12} \Leftrightarrow \sin\alpha\cos\alpha = -\frac{12}{25}$$
- Tính bình phương của $M = \sin\alpha + \cos\alpha$:
  $$M^2 = (\sin\alpha + \cos\alpha)^2 = \sin^2\alpha + \cos^2\alpha + 2\sin\alpha\cos\alpha = 1 + 2\cdot \left(-\frac{12}{25}\right) = \frac{1}{25} \Rightarrow M = \pm\frac{1}{5}$$
- **Xác định chính xác dấu của $M = \sin\alpha + \cos\alpha$ khi $\dfrac{3\pi}{4} < \alpha < \pi$:**
  + Trên nửa góc phần tư này, góc $\alpha$ nằm gần $\pi$ hơn $\dfrac{\pi}{2}$ (điểm biểu diễn nằm bên dưới đường phân giác $y = -x$ của góc phần tư II).
  + Do đó độ lớn hoành độ lớn hơn tung độ: $|\cos\alpha| > \sin\alpha > 0$; vì $\cos\alpha < 0$ nên $\sin\alpha + \cos\alpha < 0$.
- Suy ra $M = -\dfrac{1}{5} = -0{,}2$.
- **Đáp số:** `-0,2` *(Bẫy: không đối chiếu khoảng $\left(\dfrac{3\pi}{4}; \pi\right)$ sẽ lấy nhầm dấu dương `+0,2`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 01 – Dạng 02: Tính GTLG & Góc liên quan đặc biệt (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có lấy đúng dấu âm/dương theo 4 góc phần tư không, có dùng đúng công thức góc (π/2 + α) và (π + α) không, hay ở Câu 4 có lập luận được dấu của (sin α + cos α) trên khoảng (3π/4; π) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính (sin α - cos α) khi biết sin α · cos α trên góc phần tư IV để tôi luyện tiếp.
```
