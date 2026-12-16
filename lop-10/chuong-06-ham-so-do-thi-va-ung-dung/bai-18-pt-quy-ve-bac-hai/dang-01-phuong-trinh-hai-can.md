# 🔹 Bài 18 – Dạng 01: Phương trình hai căn $\sqrt{ax^2 + bx + c} = \sqrt{dx^2 + ex + f}$

> **Mục tiêu:** Thành thạo phương pháp bình phương hai vế rồi thử lại nghiệm chuẩn SGK Toán 10 KNTT, loại sạch nghiệm ngoại lai làm biểu thức trong căn âm và giải được bài toán tham số, bài toán định vị khoảng cách.

---

## 1. Quy trình giải chuẩn 3 bước (SGK Toán 10 KNTT)
Để giải phương trình $\sqrt{f(x)} = \sqrt{g(x)}$ (với $f(x), g(x)$ là các đa thức bậc không quá hai):
- **Bước 1 (Bình phương hai vế để khử căn):**
  $$\sqrt{f(x)} = \sqrt{g(x)} \Longrightarrow f(x) = g(x)$$
  *(Lưu ý: đây chỉ là phép biến đổi hệ quả $\Rightarrow$, **không** phải tương đương $\Leftrightarrow$!).*
- **Bước 2 (Giải phương trình bậc hai / bậc nhất nhận được):** Chuyển vế thu gọn $f(x) - g(x) = 0$ để tìm tất cả các giá trị $x$ khả dĩ.
- **Bước 3 (BẮT BUỘC — Thử lại vào phương trình ban đầu):** Thay từng giá trị $x$ vừa tìm được vào biểu thức dưới dấu căn ($f(x)$ hoặc $g(x)$, vì khi chúng bằng nhau thì chỉ cần kiểm tra một bên):
  + Nếu $f(x) \ge 0$ (và $g(x) \ge 0$): **nhận** nghiệm đó.
  + Nếu $f(x) < 0$: **loại ngay** (đây là nghiệm ngoại lai).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên bước thử lại sau khi bình phương hai vế:** Dẫn tới nhận cả nghiệm làm hai biểu thức dưới căn cùng bằng số âm (ví dụ $\sqrt{-1} = \sqrt{-1}$ là vô nghĩa trên $\mathbb{R}$!).
2. **Dùng dấu tương đương $\Leftrightarrow$ ngay từ bước bình phương khi chưa đặt điều kiện $f(x) \ge 0$:** Nếu không đặt điều kiện trước thì bắt buộc phải dùng dấu suy ra $\Rightarrow$ và thử lại ở cuối.
3. **Trong bài toán tham số, quên điều kiện $x^2 - 4x + 3 \ge 0$ (hoặc $\Delta > 0$ không kiểm tra miền xác định):** Chỉ xét hai nghiệm của phương trình hệ quả mà quên rằng các nghiệm đó phải nằm trong miền làm cho biểu thức dưới căn không âm.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Tìm tổng các nghiệm của phương trình:
$$\sqrt{3x^2 - 4x + 5} = \sqrt{2x^2 - x + 9}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Bình phương hai vế của phương trình, ta được:
  $$3x^2 - 4x + 5 = 2x^2 - x + 9 \Leftrightarrow x^2 - 3x - 4 = 0 \Leftrightarrow x = -1 \text{ hoặc } x = 4$$
- Thử lại vào phương trình ban đầu:
  + Với $x = -1$: vế trái $= \sqrt{3(-1)^2 - 4(-1) + 5} = \sqrt{12}$; vế phải $= \sqrt{2(-1)^2 - (-1) + 9} = \sqrt{12}$ $\Rightarrow$ **nhận** $x = -1$.
  + Với $x = 4$: vế trái $= \sqrt{3\cdot 16 - 16 + 5} = \sqrt{37}$; vế phải $= \sqrt{2\cdot 16 - 4 + 9} = \sqrt{37}$ $\Rightarrow$ **nhận** $x = 4$.
- Tổng các nghiệm của phương trình là $(-1) + 4 = 3$.
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nghiệm ngoại lai)
Tìm tổng tất cả các nghiệm của phương trình:
$$\sqrt{2x^2 - 6x + 3} = \sqrt{x^2 - x - 1}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Bình phương hai vế của phương trình:
  $$2x^2 - 6x + 3 = x^2 - x - 1 \Leftrightarrow x^2 - 5x + 4 = 0 \Leftrightarrow x = 1 \text{ hoặc } x = 4$$
- Thử lại từng giá trị vào phương trình ban đầu:
  + Với $x = 1$: biểu thức dưới căn bằng $2\cdot 1^2 - 6\cdot 1 + 3 = -1 < 0$ (không xác định) $\Rightarrow$ **loại** $x = 1$.
  + Với $x = 4$: hai vế đều bằng $\sqrt{2\cdot 16 - 6\cdot 4 + 3} = \sqrt{11}$ (xác định và bằng nhau) $\Rightarrow$ **nhận** $x = 4$.
- Phương trình có nghiệm duy nhất $x = 4$, nên tổng các nghiệm bằng $4$.
- **Đáp số:** `4` *(Bẫy: quên thử lại sẽ lấy cả $1 + 4 = 5$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Định vị khoảng cách trên trục tọa độ)
Trên mặt phẳng tọa độ $Oxy$ (đơn vị: km), hai trạm phát sóng đặt tại $A(0; 4)$ và $B(3; 2)$. Một tàu thăm dò di chuyển dọc theo trục hoành $Ox$ tại vị trí $M(x; 0)$ ($x \ge 0$). Tìm tổng tất cả các giá trị hoành độ $x$ của tàu sao cho khoảng cách từ tàu đến trạm $A$ **gấp đôi** khoảng cách từ tàu đến trạm $B$ ($MA = 2MB$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính khoảng cách từ $M(x; 0)$ đến hai trạm $A(0; 4)$ và $B(3; 2)$:
  + $MA = \sqrt{(x - 0)^2 + (0 - 4)^2} = \sqrt{x^2 + 16}$.
  + $2MB = 2\sqrt{(x - 3)^2 + (0 - 2)^2} = \sqrt{4\left[(x - 3)^2 + 4\right]} = \sqrt{4x^2 - 24x + 52}$.
- Theo giả thiết $MA = 2MB$, ta có phương trình:
  $$\sqrt{x^2 + 16} = \sqrt{4x^2 - 24x + 52}$$
- Bình phương hai vế:
  $$x^2 + 16 = 4x^2 - 24x + 52 \Leftrightarrow 3x^2 - 24x + 36 = 0 \Leftrightarrow x^2 - 8x + 12 = 0 \Leftrightarrow x = 2 \text{ hoặc } x = 6$$
- Thử lại: cả $x = 2$ và $x = 6$ đều thỏa mãn $x \ge 0$ và hai biểu thức dưới căn đều dương.
- Tổng các hoành độ tìm được là $2 + 6 = 8$.
- **Đáp số:** `8` *(Bẫy: quên bình phương số $2$ khi đưa vào trong căn ở $2MB$ sẽ viết nhầm thành $\sqrt{2(x-3)^2 + 8}$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $m$ dùng đồ thị Parabol)
Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho phương trình:
$$\sqrt{2x^2 - 6x + m} = \sqrt{x^2 - 4x + 3}$$
có đúng **$2$ nghiệm thực phân biệt**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Phương trình đã cho tương đương với hệ điều kiện (chỉ cần $1$ vế không âm khi hai vế bằng nhau):
  $$\begin{cases} x^2 - 4x + 3 \ge 0 \\ 2x^2 - 6x + m = x^2 - 4x + 3 \end{cases} \Leftrightarrow \begin{cases} x \le 1 \text{ hoặc } x \ge 3 \\ m = -x^2 + 2x + 3 \end{cases}$$
- Xét hàm số bậc hai $y = f(x) = -x^2 + 2x + 3$ trên miền $D = (-\infty; 1] \cup [3; +\infty)$:
  + Parabol có bề lõm quay xuống ($a = -1 < 0$), đỉnh $I(1; 4)$ và $f(3) = -9 + 6 + 3 = 0$.
  + Trên $(-\infty; 1]$: $f(x)$ đồng biến từ $-\infty$ lên $4$.
  + Trên $[3; +\infty)$: $f(x)$ nghịch biến từ $0$ xuống $-\infty$.
- Vẽ bảng biến thiên trên hai nhánh đó, đường thẳng ngang $y = m$ cắt cả hai nhánh tại **đúng $2$ điểm phân biệt** khi và chỉ khi:
  $$m \le 0$$
  *(Kiểm tra tại $m = 0$: cắt tại $x = -1 \le 1$ và $x = 3 \ge 3$ — đúng 2 nghiệm; nếu $0 < m < 4$ chỉ cắt nhánh trái nên chỉ có 1 nghiệm!).*
- Vì $m \in \mathbb{Z} \cap [-10; 10]$ nên $m \in \{-10; -9; \dots; -1; 0\}$, có $0 - (-10) + 1 = 11$ giá trị nguyên.
- **Đáp số:** `11`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 18 – Dạng 01: Phương trình hai căn √f(x) = √g(x) (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có nhớ thử lại nghiệm vào biểu thức trong căn để loại nghiệm ngoại lai không, có đưa hệ số vào căn đúng (nhân bình phương) ở bài khoảng cách không, hay ở Câu 4 có loại bỏ khoảng (1; 3) khi xét bảng biến thiên không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán √f(x) = √g(x) có nghiệm ngoại lai mới để tôi luyện tiếp.
```
