# 🔹 Bài 1 (Lớp 12) – Dạng 02: Đọc tính đơn điệu & Cực trị từ Đồ thị $f(x)$, $f'(x)$ & Điểm không có đạo hàm

> **Mục tiêu:** Phân biệt chuẩn xác cách đọc đồ thị **$y = f(x)$** (nhìn chiều đi lên/đi xuống) với đồ thị/biểu thức **$y = f'(x)$** (nhìn phần nằm trên/dưới trục $Ox$ và nghiệm bội lẻ), đồng thời nhận biết điểm cực trị tại nơi **không có đạo hàm** (`Bài 1.1b` SGK, `Bài 1.6` SBT).

---

## 1. Bảng phân biệt chuẩn Đọc $f(x)$ vs Đọc $f'(x)$

| Dữ kiện đề bài cho | Cách nhận biết **Đồng biến / Nghịch biến** | Cách đếm **Điểm cực trị** |
|---|---|---|
| **Đồ thị / BBT của $f(x)$** | Nhìn **chiều đi lên** ($\nearrow$ là đồng biến) và **đi xuống** ($\searrow$ là nghịch biến). | Đếm các **đỉnh lồi / đỉnh lõm** (nơi đổi chiều đi lên $\leftrightarrow$ đi xuống). |
| **Đồ thị / Biểu thức dấu của $f'(x)$** | • **$f'(x) > 0$** (nằm **phía trên** $Ox$) $\Rightarrow$ đồng biến.<br>• **$f'(x) < 0$** (nằm **phía dưới** $Ox$) $\Rightarrow$ nghịch biến. | Đếm số **nghiệm bội lẻ** (nơi $f'(x)$ **cắt xuyên qua** $Ox$ và đổi dấu; **BỎ** điểm tiếp xúc $Ox$!). |
| **Điểm $x_0$ không có đạo hàm** | Hàm $f(x)$ liên tục tại $x_0$ và $f'(x)$ vẫn xét dấu được hai bên $x_0$. | Nếu $f'(x)$ **đổi dấu khi đi qua $x_0$** thì $x_0$ **VẪN LÀ điểm cực trị**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhìn nhầm đồ thị $f'(x)$ thành đồ thị $f(x)$:** Thấy đồ thị $f'(x)$ đi xuống rồi vội kết luận $f(x)$ nghịch biến (sai hoàn toàn — phải xem đồ thị $f'(x)$ nằm **trên hay dưới** trục hoành!).
2. **Đếm cả nghiệm bội chẵn (điểm tiếp xúc trục $Ox$) vào số điểm cực trị:** Qua nghiệm bội chẵn như $(x - 1)^2$, đạo hàm $f'(x)$ **không đổi dấu** nên $x = 1$ không phải điểm cực trị!
3. **Bỏ sót điểm cực trị không có đạo hàm** (như hàm $y = |x|$ tại $x = 0$ hay $y = \sqrt[3]{(x^2 - 4)^2}$ tại $x = \pm 2$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đếm điểm cực trị từ nghiệm bội của $f'(x)$)
Cho hàm số $y = f(x)$ xác định và có đạo hàm trên $\mathbb{R}$ là $f'(x) = x(x - 1)^2(x + 3)^3$. Hỏi hàm số $y = f(x)$ có bao nhiêu điểm cực trị?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giải $f'(x) = 0$:
  + $x = 0$ (nghiệm bội $1$ — bội **lẻ**, $f'(x)$ đổi dấu).
  + $x = 1$ (nghiệm bội $2$ — bội **chẵn**, $f'(x)$ **không** đổi dấu).
  + $x = -3$ (nghiệm bội $3$ — bội **lẻ**, $f'(x)$ đổi dấu).
- Chỉ các nghiệm bội lẻ mới là điểm cực trị của hàm số $y = f(x)$, gồm $x = -3$ và $x = 0$.
- Vậy hàm số có $2$ điểm cực trị.
- **Đáp số:** `2` *(Bẫy: đếm cả $x = 1$ thành `3`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Xác định đúng điểm cực đại từ $f'(x)$)
Cho hàm số $y = f(x)$ có đạo hàm trên $\mathbb{R}$ là $f'(x) = (x^2 - 4)(x - 1)$. Hỏi hàm số $y = f(x)$ đạt **cực đại** tại điểm $x_0$ bằng bao nhiêu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Ta có $f'(x) = (x + 2)(x - 1)(x - 2) = 0 \Leftrightarrow x \in \{-2;\; 1;\; 2\}$.
- Xét dấu $f'(x)$ (với $x > 2$ thì $f'(x) > 0$, qua mỗi nghiệm đơn đổi dấu):
  + $(-\infty; -2)$: $f'(x) < 0$
  + $(-2; 1)$: $f'(x) > 0$
  + $(1; 2)$: $f'(x) < 0$
  + $(2; +\infty)$: $f'(x) > 0$
- Qua $x = 1$, $f'(x)$ đổi dấu từ dương ($+$) sang âm ($-$) nên hàm số đạt **cực đại** tại $x_0 = 1$ (còn $x = -2$ và $x = 2$ là hai điểm cực tiểu).
- **Đáp số:** `1`

</details>

---

### 🟠 Câu 3 (Mức 3 — Điểm cực trị không có đạo hàm — Bài 1.1b SGK & 1.6 SBT)
Cho hàm số $y = \sqrt[3]{(x^2 - 4)^2}$ (hàm số liên tục trên $\mathbb{R}$). Hỏi hàm số đã cho có bao nhiêu điểm cực trị?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Viết hàm số dưới dạng $y = (x^2 - 4)^{\frac{2}{3}}$, xác định và liên tục trên toàn bộ $\mathbb{R}$.
- Với mọi $x \ne \pm 2$, hàm số có đạo hàm:
  $$y' = \frac{2}{3}(x^2 - 4)^{-\frac{1}{3}} \cdot 2x = \frac{4x}{3\sqrt[3]{x^2 - 4}}$$
- Lập bảng xét dấu $y'$ trên $\mathbb{R}$ (tử đổi dấu tại $0$, mẫu đổi dấu tại $-2$ và $2$):
  + Trên $(-\infty; -2)$: tử $< 0$, mẫu $> 0 \Rightarrow y' < 0$.
  + Trên $(-2; 0)$: tử $< 0$, mẫu $< 0 \Rightarrow y' > 0$.
  + Trên $(0; 2)$: tử $> 0$, mẫu $< 0 \Rightarrow y' < 0$.
  + Trên $(2; +\infty)$: tử $> 0$, mẫu $> 0 \Rightarrow y' > 0$.
- Dù không có đạo hàm tại $x = -2$ và $x = 2$, nhưng hàm số vẫn liên tục và $y'$ **đổi dấu** qua cả ba điểm $-2,\; 0,\; 2$ (cực tiểu tại $\pm 2$, cực đại tại $0$).
- Vậy hàm số có $3$ điểm cực trị.
- **Đáp số:** `3` *(Bẫy: chỉ giải $y' = 0 \Leftrightarrow x = 0$ rồi kết luận có `1` điểm cực trị).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Số điểm cực trị của hàm trị tuyệt đối $y = |f(x)|$)
Cho hàm số bậc ba $f(x) = ax^3 + bx^2 + cx + d$ ($a \ne 0$) có hai điểm cực trị là $x = 0$ và $x = 2$, trong đó giá trị cực đại là $f(0) = 1$ và giá trị cực tiểu là $f(2) = -3$. Hỏi hàm số $y = |f(x)|$ có bao nhiêu điểm cực trị?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì hàm số bậc ba đạt cực đại tại $x = 0$ ($f(0) = 1$) và cực tiểu tại $x = 2$ ($f(2) = -3$) nên bảng biến thiên có dạng $\nearrow$ trên $(-\infty; 0)$, $\searrow$ trên $(0; 2)$ và $\nearrow$ trên $(2; +\infty)$ (ứng với $a > 0$, $\lim_{x\to -\infty} f(x) = -\infty$, $\lim_{x\to +\infty} f(x) = +\infty$).
- Xét số giao điểm cắt ngang qua trục hoành $y = 0$:
  + Trên $(-\infty; 0)$: $f(x)$ tăng từ $-\infty$ lên $1 > 0 \Rightarrow$ cắt $Ox$ tại $1$ điểm.
  + Trên $(0; 2)$: $f(x)$ giảm từ $1 > 0$ xuống $-3 < 0 \Rightarrow$ cắt $Ox$ tại $1$ điểm.
  + Trên $(2; +\infty)$: $f(x)$ tăng từ $-3 < 0$ lên $+\infty \Rightarrow$ cắt $Ox$ tại $1$ điểm.
  Suy ra phương trình $f(x) = 0$ có $3$ nghiệm đơn phân biệt (đều khác $0$ và $2$).
- Khi lấy trị tuyệt đối $y = |f(x)|$, phần đồ thị dưới $Ox$ được lấy đối xứng lên trên $Ox$, nên $3$ giao điểm cắt qua $Ox$ trở thành $3$ điểm cực tiểu mới, giữ nguyên $2$ điểm cực trị cũ của $f(x)$.
- Tổng số điểm cực trị của $y = |f(x)|$ là $2 + 3 = 5$.
- **Đáp số:** `5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 1 – Dạng 02: Đọc đồ thị & Cực trị không đạo hàm (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt được nghiệm bội chẵn (không phải cực trị) ở Câu 1 không, và ở Câu 3 có giải thích được vì sao x = ±2 vẫn là cực trị dù y' không xác định tại đó không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu giá trị cực tiểu đổi thành f(2) = 0 (thay vì -3) thì hàm số y = |f(x)| chỉ còn bao nhiêu điểm cực trị?
```
