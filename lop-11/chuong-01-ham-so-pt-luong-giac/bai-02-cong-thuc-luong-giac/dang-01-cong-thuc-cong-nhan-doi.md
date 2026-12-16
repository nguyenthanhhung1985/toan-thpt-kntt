# 🔹 Bài 02 (Lớp 11) – Dạng 01: Công thức cộng, Nhân đôi & Hạ bậc

> **Mục tiêu:** Thuộc và dùng đúng dấu các công thức cộng, công thức nhân đôi và hệ quả hạ bậc; vận dụng tính nhanh giá trị lượng giác khi biết góc phần tư, rút gọn biểu thức bậc hai đối xứng và giải bài toán góc nhìn thực tế.

---

## 1. Bộ công thức nền tảng (cần thuộc chính xác từng dấu)
- **Công thức cộng:**
  + $\cos(a - b) = \cos a\cos b + \sin a\sin b$; $\qquad \cos(a + b) = \cos a\cos b - \sin a\sin b$
  + $\sin(a - b) = \sin a\cos b - \cos a\sin b$; $\qquad \sin(a + b) = \sin a\cos b + \cos a\sin b$
  + $\tan(a - b) = \dfrac{\tan a - \tan b}{1 + \tan a\tan b}$; $\qquad \tan(a + b) = \dfrac{\tan a + \tan b}{1 - \tan a\tan b}$
- **Công thức nhân đôi:**
  + $\sin 2a = 2\sin a\cos a$
  + $\cos 2a = \cos^2 a - \sin^2 a = 2\cos^2 a - 1 = 1 - 2\sin^2 a$
  + $\tan 2a = \dfrac{2\tan a}{1 - \tan^2 a}$
- **Công thức hạ bậc (rất hay dùng để khử bình phương $\sin^2, \cos^2$):**
  $$\cos^2 a = \frac{1 + \cos 2a}{2}; \qquad \sin^2 a = \frac{1 - \cos 2a}{2}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu trong công thức $\cos(a \pm b)$ và $\tan(a \pm b)$:** Nhớ quy tắc: *$\sin$ thì cùng dấu giữa tử ($\sin(a+b) \to +$), còn $\cos$ thì ngược dấu ($\cos(a+b) \to -$)*. Với $\tan(a + b)$, tử là dấu `+` nhưng **mẫu là dấu `-`** ($1 - \tan a\tan b$)!
2. **Nhầm công thức $\cos 2a = 1 - 2\sin^2 a$ thành $2\sin^2 a - 1$:** Làm đổi ngược hoàn toàn dấu của $\cos 2a$!
3. **Tính $\tan(\alpha - \beta)$ bằng cách trừ thẳng $\tan\alpha - \tan\beta$:** Trong bài toán góc nhìn thực tế, phải dùng công thức $\tan(\alpha - \beta) = \dfrac{\tan\alpha - \tan\beta}{1 + \tan\alpha\tan\beta}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Công thức cộng $\tan$)
Biết $\tan a = 2$ và $\tan b = 3$ (với $a, b$ thỏa mãn điều kiện xác định của các biểu thức). Tính giá trị của $\tan(a + b)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức cộng đối với $\tan$:
  $$\tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a\tan b} = \frac{2 + 3}{1 - 2\cdot 3} = \frac{5}{-5} = -1$$
- **Đáp số:** `-1` *(Bẫy: viết nhầm dấu `+` ở mẫu $1 + \tan a\tan b$ sẽ ra sai thành $\dfrac{5}{7}$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nhân đôi & dấu góc phần tư)
Cho góc lượng giác $\alpha$ thỏa mãn $\dfrac{\pi}{2} < \alpha < \pi$ và $\sin\alpha = \dfrac{3}{5}$. Tính giá trị biểu thức $T = 25(\sin 2\alpha + \cos 2\alpha)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $\dfrac{\pi}{2} < \alpha < \pi$ ($\alpha$ nằm ở góc phần tư thứ II) nên $\cos\alpha < 0$:
  $$\cos\alpha = -\sqrt{1 - \sin^2\alpha} = -\sqrt{1 - \left(\frac{3}{5}\right)^2} = -\frac{4}{5}$$
- Áp dụng công thức nhân đôi:
  + $\sin 2\alpha = 2\sin\alpha\cos\alpha = 2\cdot \dfrac{3}{5}\cdot \left(-\dfrac{4}{5}\right) = -\dfrac{24}{25}$.
  + $\cos 2\alpha = 1 - 2\sin^2\alpha = 1 - 2\cdot \dfrac{9}{25} = \dfrac{7}{25}$.
- Thay vào biểu thức $T$:
  $$T = 25\left(-\frac{24}{25} + \frac{7}{25}\right) = -17$$
- **Đáp số:** `-17` *(Bẫy: lấy $\cos\alpha = +\dfrac{4}{5}$ sẽ tính sai thành `31`; hoặc nhầm $\cos 2\alpha = 2\sin^2\alpha - 1$ sẽ ra `-31`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Góc nhìn tấm biển quảng cáo)
Một tấm biển quảng cáo hình chữ nhật cao $3\text{ m}$ được treo thẳng đứng trên tường, sao cho mép dưới của biển cao hơn đường ngang tầm mắt người quan sát $1\text{ m}$ (tức mép dưới cao hơn tầm mắt $1\text{ m}$ và mép trên cao hơn tầm mắt $4\text{ m}$). Người quan sát đứng cách bức tường một khoảng $2\text{ m}$ theo phương ngang. Gọi $\theta$ là góc nhìn từ mắt người quan sát tới toàn bộ chiều cao tấm biển ($\theta = \alpha - \beta$, với $\alpha, \beta$ lần lượt là góc nâng lên mép trên và mép dưới của biển). Tính giá trị $\tan\theta$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Xét hai tam giác vuông tạo bởi đường ngang tầm mắt ($2\text{ m}$) và mặt tường thẳng đứng:
  + $\tan\alpha = \dfrac{4}{2} = 2$
  + $\tan\beta = \dfrac{1}{2} = 0{,}5$
- Áp dụng công thức cộng cho $\tan(\alpha - \beta)$:
  $$\tan\theta = \tan(\alpha - \beta) = \frac{\tan\alpha - \tan\beta}{1 + \tan\alpha\tan\beta} = \frac{2 - 0{,}5}{1 + 2\cdot 0{,}5} = \frac{1{,}5}{2} = 0{,}75$$
- **Đáp số:** `0,75` *(Bẫy: tính nhầm $\tan\theta = \tan\alpha - \tan\beta = 1{,}5$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hạ bậc kết hợp Công thức cộng)
Tính giá trị (không phụ thuộc vào $x$) của biểu thức:
$$M = \cos^2 x + \cos^2\left(x + \frac{\pi}{3}\right) + \cos^2\left(x - \frac{\pi}{3}\right)$$
*(Viết kết quả dưới dạng số thập phân).*

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Áp dụng công thức hạ bậc $\cos^2 u = \dfrac{1 + \cos 2u}{2}$ cho cả $3$ số hạng:
  $$M = \frac{1 + \cos 2x}{2} + \frac{1 + \cos\left(2x + \dfrac{2\pi}{3}\right)}{2} + \frac{1 + \cos\left(2x - \dfrac{2\pi}{3}\right)}{2}$$
  $$= \frac{3}{2} + \frac{1}{2}\left[\cos 2x + \cos\left(2x + \frac{2\pi}{3}\right) + \cos\left(2x - \frac{2\pi}{3}\right)\right]$$
- Khai triển hai số hạng sau bằng công thức cộng:
  $$\cos\left(2x + \frac{2\pi}{3}\right) + \cos\left(2x - \frac{2\pi}{3}\right) = \left(\cos 2x\cos\frac{2\pi}{3} - \sin 2x\sin\frac{2\pi}{3}\right) + \left(\cos 2x\cos\frac{2\pi}{3} + \sin 2x\sin\frac{2\pi}{3}\right)$$
  $$= 2\cos 2x\cos\frac{2\pi}{3} = 2\cos 2x \cdot \left(-\frac{1}{2}\right) = -\cos 2x$$
- Thay trở lại vào $M$:
  $$M = \frac{3}{2} + \frac{1}{2}(\cos 2x - \cos 2x) = \frac{3}{2} = 1{,}5$$
- **Đáp số:** `1,5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 02 – Dạng 01: Công thức cộng, Nhân đôi & Hạ bậc (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ đúng dấu trong tan(a ± b) và cos 2α không, có xét đúng dấu cos α theo góc phần tư trước khi dùng công thức nhân đôi không, hay ở Câu 4 có dùng công thức hạ bậc cos^2 u = (1 + cos 2u)/2 chính xác không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính cos(α/2) khi biết cos α và góc phần tư của α để tôi luyện tiếp.
```
