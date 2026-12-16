# 🔹 Bài 3 (Lớp 12) – Dạng 02: Đường tiệm cận xiên ($y = ax + b,\; a \ne 0$)

> **Mục tiêu:** Thành thạo cả $2$ phương pháp tìm đường tiệm cận xiên: (1) **chia đa thức** đối với hàm phân thức $2/1$, và (2) **công thức giới hạn tổng quát** cho hàm chứa căn thức (nhận biết khi nào đồ thị có $2$ tiệm cận xiên khác nhau ở $+\infty$ và $-\infty$).

---

## 1. Bảng công thức chuẩn Đường tiệm cận xiên ($a \ne 0$)

| Dạng hàm số | Cách tìm nhanh $y = ax + b$ ($a \ne 0$) | Lưu ý quan trọng |
|---|---|---|
| **Phân thức $2/1$:** $y = \dfrac{Ax^2 + Bx + C}{mx + n}$ | Chia tử cho mẫu viết về dạng:<br>$$y = ax + b + \frac{r}{mx + n}$$ | Nếu $r \ne 0$ thì **$y = ax + b$** chính là **TCX duy nhất** (khi cả $x \to +\infty$ và $x \to -\infty$). |
| **Hàm bất kỳ** *(chứa căn $\sqrt{Ax^2 + Bx + C}$)* | Tính tách riêng từng chiều $x \to +\infty$ và $x \to -\infty$:<br>1. **$a = \lim \dfrac{f(x)}{x}$** (phải hữu hạn và **$a \ne 0$**)<br>2. **$b = \lim \big[f(x) - ax\big]$** (hữu hạn) | Nếu $a = 0$ thì đó là **TCN** (không phải TCX); nếu $a = \pm\infty$ thì không có TCX. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn khi chia đa thức ở hàm phân thức $2/1$:** Chia sai hệ số tự do $b$ (hoặc tưởng khi bậc tử lớn hơn bậc mẫu $2$ bậc như $\frac{x^3+1}{x-1}$ vẫn có tiệm cận xiên!).
2. **Với hàm $\sqrt{4x^2 - 12x + 13}$ khi $x \to -\infty$:** Rút nhầm $\sqrt{x^2} = x$ thay vì **$-x$**, làm sai cả dấu của $a$ lẫn cách trục căn thức tìm $b$!
3. **Bỏ sót hoặc nhầm diện tích tam giác tạo bởi TCX, TCĐ và trục tọa độ:** Phải xác định đúng tọa độ $3$ đỉnh giao điểm của $3$ đường thẳng rồi vẽ phác trên mặt phẳng tọa độ.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chia đa thức tìm TCX hàm $2/1$ — Bài 1.16b SGK)
Cho hàm số $y = \dfrac{2x^2 - 3x + 4}{x + 1}$. Biết đồ thị hàm số có đường tiệm cận xiên là đường thẳng $y = ax + b$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Thực hiện phép chia đa thức $(2x^2 - 3x + 4)$ cho $(x + 1)$:
  $$2x^2 - 3x + 4 = (x + 1)(2x - 5) + 9 \Rightarrow y = 2x - 5 + \frac{9}{x + 1}$$
- Vì $\lim_{x \to \pm\infty} [y - (2x - 5)] = \lim_{x \to \pm\infty} \dfrac{9}{x + 1} = 0$ nên đường tiệm cận xiên là $y = 2x - 5$.
- Suy ra $a = 2$ và $b = -5$, do đó $a + b = 2 + (-5) = -3$.
- **Đáp số:** `-3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Nhận diện điều kiện tồn tại TCX)
Xét $4$ hàm số sau đây:
(1) $y = \dfrac{x^2 + 1}{x - 1}$
(2) $y = \dfrac{x^3 + 1}{x - 1}$
(3) $y = \dfrac{2x + 3}{x + 1}$
(4) $y = x - 2 + \dfrac{5}{x^2 + 1}$
Hỏi có bao nhiêu hàm số mà đồ thị của nó có **đường tiệm cận xiên**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Viết lại: $y = x + 1 + \dfrac{2}{x - 1} \Rightarrow$ **Có TCX** là $y = x + 1$.
- (2) Bậc tử lớn hơn bậc mẫu $2$ bậc nên $\lim_{x \to \pm\infty} \dfrac{f(x)}{x} = +\infty \Rightarrow$ **Không** có TCX.
- (3) Có $\lim_{x \to \pm\infty} y = 2$ (tức $a = 0$) $\Rightarrow$ Chỉ có tiệm cận ngang $y = 2$, **không** có TCX.
- (4) Vì $\lim_{x \to \pm\infty} [y - (x - 2)] = \lim_{x \to \pm\infty} \dfrac{5}{x^2 + 1} = 0$ (với $a = 1 \ne 0$) $\Rightarrow$ **Có TCX** là $y = x - 2$.
- Có $2$ hàm số có đường tiệm cận xiên là (1) và (4).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tiệm cận xiên của hàm chứa căn khi $x \to -\infty$)
Cho hàm số $y = \sqrt{4x^2 - 12x + 13}$. Biết khi $x \to -\infty$, đồ thị hàm số có đường tiệm cận xiên là đường thẳng $y = ax + b$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khi $x \to -\infty$ ($x < 0$, nhớ $\sqrt{x^2} = -x$):
  $$a = \lim_{x \to -\infty} \frac{\sqrt{4x^2 - 12x + 13}}{x} = \lim_{x \to -\infty} \frac{-x\sqrt{4 - \dfrac{12}{x} + \dfrac{13}{x^2}}}{x} = -\sqrt{4} = -2$$
- Tính $b$ bằng cách nhân liên hợp:
  $$b = \lim_{x \to -\infty} \left(\sqrt{4x^2 - 12x + 13} - (-2x)\right) = \lim_{x \to -\infty} \frac{(4x^2 - 12x + 13) - 4x^2}{\sqrt{4x^2 - 12x + 13} - 2x}$$
  $$= \lim_{x \to -\infty} \frac{-12x + 13}{-x\sqrt{4 - \dfrac{12}{x} + \dfrac{13}{x^2}} - 2x} = \lim_{x \to -\infty} \frac{-12 + \dfrac{13}{x}}{-\sqrt{4 - \dfrac{12}{x} + \dfrac{13}{x^2}} - 2} = \frac{-12}{-2 - 2} = 3$$
- Suy ra $a = -2,\; b = 3 \Rightarrow a + b = -2 + 3 = 1$.
- **Đáp số:** `1` *(Bẫy: quên xét dấu âm khi $x \to -\infty$ ra $a = 2,\; b = -3 \Rightarrow -1$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Diện tích tam giác tạo bởi TCĐ, TCX và trục $Ox$)
Cho hàm số $y = \dfrac{2x^2 - 8x + 7}{x - 1}$. Đường tiệm cận đứng và đường tiệm cận xiên của đồ thị hàm số cắt nhau tại $I$, đồng thời lần lượt cắt trục hoành $Ox$ tại $A$ và $B$. Tính diện tích tam giác $IAB$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chia đa thức: $2x^2 - 8x + 7 = (x - 1)(2x - 6) + 1 \Rightarrow y = 2x - 6 + \dfrac{1}{x - 1}$.
- Suy ra đồ thị có:
  + Đường tiệm cận đứng: $x = 1$.
  + Đường tiệm cận xiên: $y = 2x - 6$.
- Tìm tọa độ $3$ đỉnh của tam giác $IAB$:
  + Giao của TCĐ và TCX: thay $x = 1$ vào $y = 2x - 6$ được $I(1; -4)$.
  + Giao của TCĐ ($x = 1$) và trục $Ox$ ($y = 0$): $A(1; 0)$.
  + Giao của TCX ($y = 2x - 6$) và trục $Ox$ ($y = 0$): $2x - 6 = 0 \Leftrightarrow x = 3 \Rightarrow B(3; 0)$.
- Vì $IA$ nằm dọc theo đường $x = 1$ còn $AB$ nằm trên trục $Ox$ nên $\triangle IAB$ **vuông tại $A$**, với $IA = |-4| = 4$ và $AB = |3 - 1| = 2$.
- Diện tích tam giác $IAB$ là:
  $$S_{\triangle IAB} = \frac{1}{2} \cdot IA \cdot AB = \frac{1}{2} \cdot 4 \cdot 2 = 4$$
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 3 – Dạng 02: Đường tiệm cận xiên (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 4 tôi có chia đa thức đúng dấu phần dư không, và ở Câu 3 khi x → -∞ tôi có đổi đúng √(x²) = -x khi rút ra ngoài căn để tính a và b không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, khi x → +∞ thì đường tiệm cận xiên của đồ thị hàm số đó có phương trình là gì?
```
