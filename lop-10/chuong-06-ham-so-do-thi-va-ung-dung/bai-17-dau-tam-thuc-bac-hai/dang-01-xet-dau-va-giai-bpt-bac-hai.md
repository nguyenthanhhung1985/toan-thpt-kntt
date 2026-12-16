# 🔹 Bài 17 – Dạng 01: Xét dấu tam thức & Giải bất phương trình bậc hai

> **Mục tiêu:** Nắm vững định lí dấu tam thức bậc hai ("Trong trái – Ngoài cùng"), giải chính xác bất phương trình bậc hai, tích – thương các tam thức bậc hai và mô hình hóa bài toán thực tế.

---

## 1. Quy trình xét dấu & giải bất phương trình bậc hai (3 bước chuẩn)
Cho tam thức bậc hai $f(x) = ax^2 + bx + c$ ($a \ne 0$) có biệt thức $\Delta = b^2 - 4ac$:
- **Bước 1 (Tìm nghiệm và phân loại theo dấu $\Delta$):**
  + **$\Delta < 0$:** $f(x)$ vô nghiệm $\rightarrow$ **$f(x)$ luôn cùng dấu với $a$** với mọi $x \in \mathbb{R}$.
  + **$\Delta = 0$:** $f(x)$ có nghiệm kép $x_0 = -\dfrac{b}{2a}$ $\rightarrow$ **$f(x)$ luôn cùng dấu với $a$** với mọi $x \ne x_0$ (và $f(x_0) = 0$).
  + **$\Delta > 0$:** $f(x)$ có hai nghiệm phân biệt $x_1 < x_2$ $\rightarrow$ áp dụng quy tắc **"Trong trái – Ngoài cùng"**:
    - Bên trong $(x_1; x_2)$: **trái dấu** với $a$.
    - Bên ngoài $(-\infty; x_1)$ và $(x_2; +\infty)$: **cùng dấu** với $a$.
- **Bước 2 (Với bất phương trình tích / thương các tam thức):**
  + Tìm nghiệm tất cả các tam thức ở tử và mẫu, sắp xếp tăng dần lên **1 bảng xét dấu chung** (đánh dấu `||` không xác định tại các nghiệm của mẫu!).
  + Nếu gặp nhân tử **nghiệm kép** $(x - x_0)^2$, khi đi qua $x_0$ biểu thức **không đổi dấu**, nhưng **phải kiểm tra riêng** xem tại $x = x_0$ bất phương trình có xảy ra dấu `=` hay không!
- **Bước 3 (Kết luận tập nghiệm):** Cẩn thận phân biệt ngoặc tròn `(...)` (khi dấu là `>`, `<`, hoặc tại nghiệm của mẫu) với ngoặc vuông `[...]` (khi dấu là `>=`, `<=` tại nghiệm của tử).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đổi chiều hoặc xét sai dấu khi $a < 0$:** Ví dụ $-x^2 + 4x - 3 > 0$ có $a = -1 < 0$, nên khoảng trong hai nghiệm $(1; 3)$ mang dấu `+` (trái dấu với $a$).
2. **Triệt tiêu mất nghiệm kép cô lập khi gặp dấu `>= 0` hoặc `<= 0`:** Khi gặp $(x - 5)^2(x^2 - 2x - 3) \le 0$, nếu vội chia cả hai vế cho $(x - 5)^2$ sẽ làm **biến mất nghiệm $x = 5$**!
3. **Lấy luôn nghiệm của mẫu thức vào tập nghiệm bất phương trình phân thức có dấu `>= 0` hoặc `<= 0`:** Nghiệm làm mẫu bằng $0$ **không bao giờ** được lấy (luôn dùng ngoặc tròn).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Có bao nhiêu giá trị **nguyên** của $x$ thỏa mãn bất phương trình $2x^2 - 7x - 15 \le 0$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tam thức $f(x) = 2x^2 - 7x - 15$ có $a = 2 > 0$ và hai nghiệm là $x_1 = -\dfrac{3}{2} = -1{,}5$ và $x_2 = 5$.
- Áp dụng quy tắc "Trong trái – Ngoài cùng", $f(x) \le 0$ (trái dấu hoặc bằng $0$) khi $x$ nằm trong đoạn hai nghiệm:
  $$-\frac{3}{2} \le x \le 5$$
- Các giá trị nguyên thỏa mãn là $x \in \{-1; 0; 1; 2; 3; 4; 5\}$.
- **Đáp số:** `7`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nghiệm kép cô lập & $a < 0$)
Có bao nhiêu giá trị **nguyên** của $x$ thuộc đoạn $[-5; 5]$ thỏa mãn bất phương trình:
$$(-x^2 + 10x - 25)(x^2 - 2x - 3) \ge 0$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Nhận xét $-x^2 + 10x - 25 = -(x - 5)^2$, nên bất phương trình viết lại thành:
  $$-(x - 5)^2 (x^2 - 2x - 3) \ge 0 \Leftrightarrow (x - 5)^2 (x^2 - 2x - 3) \le 0$$
- Vì $(x - 5)^2 \ge 0$ với mọi $x \in \mathbb{R}$, bất phương trình tương đương với:
  $$\text{hoặc } x - 5 = 0 \text{ (tức } x = 5\text{)}, \quad \text{hoặc } x^2 - 2x - 3 \le 0 \text{ (tức } -1 \le x \le 3\text{)}$$
- Các giá trị nguyên thuộc $[-5; 5]$ thỏa mãn là: $x \in \{-1; 0; 1; 2; 3; 5\}$.
- **Đáp số:** `6` *(Bẫy: chia bỏ mất nhân tử $(x - 5)^2$ sẽ bỏ sót nghiệm $x = 5$, đếm thiếu còn `5`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Bất phương trình chuyển động thẳng đứng)
Một quả pháo hoa được bắn thẳng đứng từ mặt đất lên trên; độ cao $h$ (mét) của quả pháo hoa sau $t$ giây được cho bởi công thức $h(t) = -4{,}9t^2 + 29{,}4t$ ($t \ge 0$). Trong khoảng thời gian tổng cộng bao nhiêu giây, quả pháo hoa ở độ cao **không thấp hơn $24{,}5\text{ m}$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Yêu cầu độ cao không thấp hơn $24{,}5\text{ m}$ tương ứng với bất phương trình:
  $$-4{,}9t^2 + 29{,}4t \ge 24{,}5 \Leftrightarrow 4{,}9t^2 - 29{,}4t + 24{,}5 \le 0$$
- Chia cả hai vế cho $4{,}9 > 0$:
  $$t^2 - 6t + 5 \le 0 \Leftrightarrow 1 \le t \le 5$$
- Quả pháo hoa đạt độ cao $\ge 24{,}5\text{ m}$ từ giây thứ $1$ đến giây thứ $5$, tức trong khoảng thời gian dài $5 - 1 = 4$ (giây).
- **Đáp số:** `4` *(Bẫy: lấy luôn nghiệm lớn `5` thay vì khoảng thời gian $5 - 1 = 4$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / BPT phân thức bậc hai trong căn thức)
Có bao nhiêu giá trị **nguyên** của $x$ thuộc đoạn $[-10; 10]$ nằm trong tập xác định của hàm số:
$$y = \sqrt{\frac{x^2 - 5x + 4}{-x^2 + 2x + 15}}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Điều kiện xác định của hàm số là:
  $$\frac{x^2 - 5x + 4}{-x^2 + 2x + 15} \ge 0$$
- Tìm nghiệm của tử và mẫu:
  + Tử số: $x^2 - 5x + 4 = 0 \Leftrightarrow x = 1$ hoặc $x = 4$ (hệ số $a_1 = 1 > 0$).
  + Mẫu số: $-x^2 + 2x + 15 = 0 \Leftrightarrow x = -3$ hoặc $x = 5$ (hệ số $a_2 = -1 < 0$, điều kiện mẫu $\ne 0 \Rightarrow x \ne -3, x \ne 5$).
- Lập bảng xét dấu trên các khoảng chia bởi $-3;\; 1;\; 4;\; 5$ (lưu ý tại $x > 5$, tử dương còn mẫu âm nên thương mang dấu **`-`**):
  + $(-\infty; -3)$: `-`
  + $(-3; 1]$: `+` *(nhận)*
  + $(1; 4)$: `-`
  + $[4; 5)$: `+` *(nhận)*
  + $(5; +\infty)$: `-`
- Tập xác định là $D = (-3; 1] \cup [4; 5)$.
- Các giá trị nguyên thuộc $D \cap [-10; 10]$ là: $x \in \{-2; -1; 0; 1; 4\}$.
- **Đáp số:** `5` *(Bẫy: quên $a_2 = -1 < 0$ của mẫu nên lấy sai dấu ngoài cùng, hoặc đếm luôn nghiệm mẫu $-3$ và $5$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 17 – Dạng 01: Xét dấu tam thức & Giải BPT bậc hai (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có áp dụng đúng quy tắc "Trong trái - Ngoài cùng" với dấu của hệ số a không, có giữ lại nghiệm kép cô lập khi giải BPT >= 0 hoặc <= 0 không, hay có loại đúng nghiệm của mẫu số trong phân thức không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán giải bất phương trình thương hai tam thức bậc hai mới để tôi luyện tiếp.
```
