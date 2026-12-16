# 🔹 Bài 1 (Lớp 12) – Dạng 01: Tính đơn điệu & Cực trị của hàm đa thức, phân thức

> **Mục tiêu:** Thành thạo xét tính đơn điệu và tìm cực trị của hàm bậc ba, hàm phân thức $\dfrac{ax+b}{cx+d}$ và $\dfrac{ax^2+bx+c}{mx+n}$; không mắc lỗi ký hiệu hợp ($\cup$) và phân biệt rạch ròi giữa *điểm cực trị* ($x_0$) với *giá trị cực trị* ($y_0$).

---

## 1. Bảng quy tắc chuẩn xét Đơn điệu & Cực trị

| Loại hàm số | Đạo hàm & Quy tắc xét dấu | Lưu ý đặc biệt |
|---|---|---|
| **Hàm bậc ba:** $y = ax^3 + bx^2 + cx + d$ | $y' = 3ax^2 + 2bx + c$ | • $\Delta_{y'} \le 0$: hàm số **luôn đơn điệu** trên $\mathbb{R}$, không có cực trị.<br>• $\Delta_{y'} > 0$: luôn có $2$ cực trị trái dấu đạo hàm. |
| **Phân thức $1/1$:** $y = \dfrac{ax + b}{cx + d}$ | $y' = \dfrac{ad - bc}{(cx + d)^2}$ | • **KHÔNG có cực trị.**<br>• Kết luận đồng/nghịch biến trên **từng khoảng** $(-\infty; -\frac{d}{c})$ **và** $(-\frac{d}{c}; +\infty)$ — **CẤM dùng dấu hợp $\cup$**! |
| **Phân thức $2/1$:** $y = \dfrac{ax^2 + bx + c}{mx + n}$ | Quy tắc tính nhanh tử của $y'$:<br>$(mx + n)^2 \cdot y' = amx^2 + 2anx + (bn - cm)$ | • **Cẩn thận:** Giá trị cực đại có thể **nhỏ hơn** giá trị cực tiểu ($y_{\text{CĐ}} < y_{\text{CT}}$)! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng dấu $\cup$ khi kết luận khoảng đồng biến/nghịch biến của hàm phân thức:** Ví dụ hàm $y = \frac{2x-1}{x+2}$ đồng biến trên $(-\infty; -2)$ và $(-2; +\infty)$, **TUYỆT ĐỐI SAI** nếu viết đồng biến trên $(-\infty; -2) \cup (-2; +\infty)$!
2. **Ngộ nhận "Giá trị cực đại luôn lớn hơn giá trị cực tiểu":** Với hàm phân thức bậc $2$/bậc $1$ (như $y = \frac{x^2+x+4}{x-3}$ ở `Bài 1.3b` SGK), nhánh bên trái tiệm cận đứng có $y_{\text{CĐ}} = -1$ nhưng nhánh bên phải lại có $y_{\text{CT}} = 15 > -1$!
3. **Nhầm lẫn $3$ thuật ngữ:** *Điểm cực đại của hàm số* là $x_{\text{CĐ}}$; *Giá trị cực đại* (cực đại của hàm số) là $y_{\text{CĐ}}$; *Điểm cực đại của đồ thị* là tọa độ $A(x_{\text{CĐ}}; y_{\text{CĐ}})$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hàm bậc ba — Bài 1.2a SGK)
Cho hàm số $y = \dfrac{1}{3}x^3 - 2x^2 + 3x + 1$. Gọi $x_{\text{CĐ}}$ và $x_{\text{CT}}$ lần lượt là điểm cực đại và điểm cực tiểu của hàm số đã cho. Tính giá trị biểu thức $2x_{\text{CĐ}} + 3x_{\text{CT}}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tập xác định: $D = \mathbb{R}$. Đạo hàm: $y' = x^2 - 4x + 3$.
- Cho $y' = 0 \Leftrightarrow x = 1$ hoặc $x = 3$.
- Xét dấu $y'$ (hệ số $a = 1 > 0$, trong trái ngoài cùng):
  + $y' > 0$ trên $(-\infty; 1)$ và $(3; +\infty)$; $y' < 0$ trên $(1; 3)$.
  + Qua $x = 1$, $y'$ đổi dấu từ $+$ sang $-$ $\Rightarrow x_{\text{CĐ}} = 1$.
  + Qua $x = 3$, $y'$ đổi dấu từ $-$ sang $+$ $\Rightarrow x_{\text{CT}} = 3$.
- Vậy $2x_{\text{CĐ}} + 3x_{\text{CT}} = 2 \cdot 1 + 3 \cdot 3 = 11$.
- **Đáp số:** `11` *(Bẫy: đảo ngược vị trí cực đại và cực tiểu thành $2\cdot 3 + 3\cdot 1 = 9$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy khoảng đơn điệu hàm phân thức $1/1$ — Bài 1.3a SGK)
Cho hàm số $y = \dfrac{2x - 1}{x + 2}$. Xét $4$ khẳng định sau:
(1) Hàm số đồng biến trên $(-\infty; -2) \cup (-2; +\infty)$.
(2) Hàm số đồng biến trên các khoảng $(-\infty; -2)$ và $(-2; +\infty)$.
(3) Hàm số đồng biến trên khoảng $(0; 5)$.
(4) Hàm số đã cho không có điểm cực trị nào.
Hỏi có bao nhiêu khẳng định **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tập xác định: $D = \mathbb{R} \setminus \{-2\}$. Đạo hàm:
  $$y' = \frac{2 \cdot 2 - (-1) \cdot 1}{(x + 2)^2} = \frac{5}{(x + 2)^2} > 0,\quad \forall x \ne -2$$
- Kiểm tra từng khẳng định:
  + (1) **Sai** — Không được dùng ký hiệu hợp $\cup$ để kết luận tính đơn điệu (vì lấy $x_1 = -3 < x_2 = 0$ nhưng $y(-3) = 7 > y(0) = -\frac{1}{2}$!).
  + (2) **Đúng** — Kết luận tách riêng từng khoảng xác định.
  + (3) **Đúng** — Vì $(0; 5) \subset (-2; +\infty)$ nên hàm số đồng biến trên $(0; 5)$.
  + (4) **Đúng** — $y'$ luôn dương và không đổi dấu nên hàm số không có cực trị.
- Có $3$ khẳng định đúng là (2), (3), (4).
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hàm phân thức $2/1$: Cực tiểu lớn hơn Cực đại — Bài 1.3b SGK)
Cho hàm số $y = \dfrac{x^2 + x + 4}{x - 3}$. Gọi $y_{\text{CĐ}}$ và $y_{\text{CT}}$ lần lượt là giá trị cực đại và giá trị cực tiểu của hàm số đã cho. Tính hiệu $y_{\text{CT}} - y_{\text{CĐ}}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tập xác định: $D = \mathbb{R} \setminus \{3\}$. Đạo hàm:
  $$y' = \frac{(2x + 1)(x - 3) - (x^2 + x + 4)}{(x - 3)^2} = \frac{x^2 - 6x - 7}{(x - 3)^2}$$
- Cho $y' = 0 \Leftrightarrow x^2 - 6x - 7 = 0 \Leftrightarrow x = -1$ hoặc $x = 7$.
- Lập bảng xét dấu $y'$ (chú ý loại điểm $x = 3$ nhưng $y'$ không đổi dấu qua $3$ vì mẫu bình phương):
  + Trên $(-\infty; -1)$: $y' > 0$; trên $(-1; 3)$: $y' < 0$ $\Rightarrow$ đạt **cực đại** tại $x = -1$, với $y_{\text{CĐ}} = \dfrac{(-1)^2 + (-1) + 4}{-1 - 3} = -1$.
  + Trên $(3; 7)$: $y' < 0$; trên $(7; +\infty)$: $y' > 0$ $\Rightarrow$ đạt **cực tiểu** tại $x = 7$, với $y_{\text{CT}} = \dfrac{7^2 + 7 + 4}{7 - 3} = \dfrac{60}{4} = 15$.
- Vậy $y_{\text{CT}} - y_{\text{CĐ}} = 15 - (-1) = 16$.
- **Đáp số:** `16` *(Bẫy: thấy $-1 < 15$ nên tưởng nhầm $-1$ là cực tiểu, $15$ là cực đại và tính ra $-16$!).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Khoảng cách hai điểm cực trị của đồ thị)
Cho hàm số $y = \dfrac{x^2 - 2x + 5}{x - 1}$. Gọi $A$ và $B$ là hai điểm cực trị của đồ thị hàm số đã cho. Tính bình phương độ dài đoạn thẳng $AB$ (tức $AB^2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tập xác định: $D = \mathbb{R} \setminus \{1\}$. Đạo hàm:
  $$y' = \frac{(2x - 2)(x - 1) - (x^2 - 2x + 5)}{(x - 1)^2} = \frac{x^2 - 2x - 3}{(x - 1)^2}$$
- Cho $y' = 0 \Leftrightarrow x^2 - 2x - 3 = 0 \Leftrightarrow x = -1$ hoặc $x = 3$ (cả hai đều là nghiệm đơn nên hàm số có $2$ cực trị).
- Tìm tọa độ hai điểm cực trị của đồ thị:
  + Với $x = -1 \Rightarrow y = \dfrac{(-1)^2 - 2(-1) + 5}{-1 - 1} = \dfrac{8}{-2} = -4 \Rightarrow A(-1; -4)$.
  + Với $x = 3 \Rightarrow y = \dfrac{3^2 - 2\cdot 3 + 5}{3 - 1} = \dfrac{8}{2} = 4 \Rightarrow B(3; 4)$.
- Tính $AB^2$:
  $$AB^2 = (3 - (-1))^2 + (4 - (-4))^2 = 4^2 + 8^2 = 16 + 64 = 80$$
- **Đáp số:** `80`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 1 – Dạng 01: Đơn điệu & Cực trị đa thức, phân thức (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có dùng sai ký hiệu hợp ∪ khi kết luận tính đơn điệu không, có phân biệt đúng x_CĐ và y_CĐ không, và ở Câu 3 có bị nhầm -1 là cực tiểu vì nó nhỏ hơn 15 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, đường thẳng đi qua hai điểm cực trị A, B của đồ thị hàm số đó có phương trình là gì?
```
