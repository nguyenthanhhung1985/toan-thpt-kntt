# 🔹 Bài 2 (Lớp 12) – Dạng 04: Bài toán tối ưu Thực tế & Hình học

> **Mục tiêu:** Thành thạo quy trình $4$ bước giải bài toán tối ưu thực tế (lập hàm $1$ biến theo ẩn $x$, xác định đúng **miền điều kiện thực tế của $x$**, tìm cực trị/GTLN–GTNN bằng đạo hàm và kết luận đúng đối tượng đề hỏi) trong các bài toán rào vườn, doanh thu, chi phí xây dựng và thời gian di chuyển.

---

## 1. Quy trình 4 bước giải mọi bài toán Tối ưu thực tế

| Bước | Thao tác thực hiện | Lưu ý chống nhầm lẫn |
|---|---|---|
| **Bước 1** | Đặt ẩn $x$ hợp lý kèm **điều kiện thực tế** ($x > 0$, $x \in [a; b]$...) | Có thể đặt $x$ là kích thước, số lần giảm giá, hoặc khoảng cách từ chân vuông góc. |
| **Bước 2** | Biểu diễn đại lượng cần tối ưu thành hàm một biến $F(x)$ | Dùng hình học/dữ kiện thể tích/chu vi để **khử bớt biến thứ hai** ($y$ hoặc $h$). |
| **Bước 3** | Tính $F'(x) = 0$, lập BBT trên miền điều kiện tìm $\max$ hoặc $\min$ | Luôn kiểm tra nghiệm tìm được có nằm trong miền thực tế không! |
| **Bước 4** | Đọc kỹ câu hỏi đề bài để trả lời đúng đại lượng | Hỏi **$x$**, hỏi **giá bán mới**, hay hỏi **GTLN/GTNN $F(x)$**? |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở bài toán rào vườn dựa vào tường có sẵn:** Vẫn chia chu vi đều cho $4$ cạnh thay vì $3$ cạnh ($2x + y = L$).
2. **Ở bài toán kinh tế (tăng/giảm giá bán):** Tính ra số lần giảm $x = 4$ rồi điền luôn `4` thay vì tính **giá vé mới** ($80 - 5 \cdot 4 = 60$ nghìn đồng!).
3. **Ở bài toán chèo thuyền – chạy bộ (thời gian ngắn nhất):** Đặt sai biến hoặc lấy nhầm thời gian bằng tích vận tốc $\times$ quãng đường thay vì $t = \dfrac{\text{quãng đường}}{\text{vận tốc}}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Tối ưu diện tích rào vườn sát tường)
Bác Tư có $40\text{ m}$ lưới rào, muốn rào thành một mảnh vườn hình chữ nhật sát một bức tường thẳng có sẵn (bức tường làm một cạnh của hình chữ nhật nên chỉ cần rào $3$ cạnh còn lại). Hỏi diện tích lớn nhất của mảnh vườn mà bác Tư có thể rào được là bao nhiêu $\text{m}^2$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $x$ (m) là độ dài mỗi cạnh vuông góc với bức tường ($0 < x < 20$). Khi đó chiều dài cạnh song song với bức tường là $40 - 2x$ (m).
- Diện tích mảnh vườn là:
  $$S(x) = x(40 - 2x) = -2x^2 + 40x,\quad x \in (0; 20)$$
- Đạo hàm: $S'(x) = -4x + 40 = 0 \Leftrightarrow x = 10 \in (0; 20)$.
- Vì parabol có $a = -2 < 0$ (hoặc lập BBT thấy $S'$ đổi dấu $+$ sang $-$ qua $10$), diện tích đạt lớn nhất tại $x = 10\text{ m}$:
  $$S_{\max} = 10 \cdot (40 - 20) = 200\text{ (m}^2)$$
- **Đáp số:** `200` *(Bẫy: rào cả $4$ cạnh ra hình vuông $10 \times 10 = 100$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Tối ưu doanh thu bán vé rạp chiếu phim)
Một rạp chiếu phim đặt giá vé hiện tại là $80\,000$ đồng/vé thì trung bình mỗi suất chiếu bán được $120$ vé. Theo khảo sát thị trường, cứ giảm giá vé đi $5\,000$ đồng thì số vé bán được tăng thêm $15$ vé. Hỏi rạp nên đặt giá vé mới là bao nhiêu **nghìn đồng** để tổng doanh thu mỗi suất chiếu là lớn nhất?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $x$ là số lần giảm giá $5$ nghìn đồng ($x \in [0; 16]$ để giá vé không âm).
- Khi đó giá vé mới là $80 - 5x$ (nghìn đồng) và số vé bán được là $120 + 15x$ (vé).
- Doanh thu mỗi suất chiếu (nghìn đồng) là:
  $$R(x) = (80 - 5x)(120 + 15x) = 75(16 - x)(8 + x) = 75(-x^2 + 8x + 128)$$
- Đạo hàm: $R'(x) = 75(-2x + 8) = 0 \Leftrightarrow x = 4 \in [0; 16]$.
- Qua $x = 4$, $R'(x)$ đổi dấu từ $+$ sang $-$, nên doanh thu lớn nhất khi giảm giá $4$ lần.
- **Giá vé mới** cần đặt là: $80 - 5 \cdot 4 = 60$ (nghìn đồng).
- **Đáp số:** `60` *(Bẫy: dừng lại ở $x = 4$ hoặc tính tổng doanh thu).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tối ưu chi phí xây dựng bể chứa nước)
Một trang trại cần xây một bể chứa nước hình hộp chữ nhật **không nắp** có đáy là hình vuông cạnh $x$ ($\text{m}$, $x > 0$) và thể tích chứa đúng $27\text{ m}^3$. Chi phí xây dựng phần đáy bể là $300$ nghìn đồng/$\text{m}^2$, còn chi phí xây dựng $4$ mặt thành xung quanh là $150$ nghìn đồng/$\text{m}^2$. Hỏi cần chọn cạnh đáy $x$ bằng bao nhiêu mét để **tổng chi phí xây bể là nhỏ nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì thể tích bể $V = x^2 \cdot h = 27 \Rightarrow$ chiều cao bể là $h = \dfrac{27}{x^2}$ (m).
- Tổng chi phí xây dựng (đơn vị nghìn đồng) gồm diện tích đáy ($x^2$) và $4$ mặt bên ($4xh$):
  $$C(x) = 300 x^2 + 150 \cdot 4xh = 300 x^2 + 600 x \cdot \frac{27}{x^2} = 300 x^2 + \frac{16\,200}{x},\quad x > 0$$
- Đạo hàm:
  $$C'(x) = 600x - \frac{16\,200}{x^2} = 0 \Leftrightarrow 600x^3 = 16\,200 \Leftrightarrow x^3 = 27 \Leftrightarrow x = 3$$
- Lập BBT trên $(0; +\infty)$: với $x \in (0; 3)$ có $C'(x) < 0$, với $x \in (3; +\infty)$ có $C'(x) > 0$, nên chi phí nhỏ nhất đạt tại $x = 3\text{ m}$.
- **Đáp số:** `3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chèo thuyền và chạy bộ tối ưu thời gian)
Một vận động viên xuất phát từ điểm $A$ trên bờ biển thẳng để đi đến hòn đảo $C$ cách bờ biển $3\text{ km}$ (hình chiếu vuông góc của $C$ lên bờ biển là điểm $B$, với $AB = 6\text{ km}$). Vận động viên chạy bộ dọc bờ biển từ $A$ đến điểm $M$ nằm giữa $A$ và $B$ với vận tốc $10\text{ km/h}$, sau đó chèo thuyền thẳng từ $M$ ra đảo $C$ với vận tốc $6\text{ km/h}$. Hỏi điểm $M$ phải cách $B$ bao nhiêu $\text{km}$ để **tổng thời gian di chuyển từ $A$ đến $C$ là nhỏ nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt khoảng cách $BM = x$ ($\text{km}$, $0 \le x \le 6$). Khi đó:
  + Quãng đường chạy bộ: $AM = AB - BM = 6 - x$.
  + Quãng đường chèo thuyền (Pytago trong $\triangle CBM$ vuông tại $B$): $MC = \sqrt{BM^2 + BC^2} = \sqrt{x^2 + 9}$.
- Tổng thời gian di chuyển (đơn vị giờ) là:
  $$T(x) = \frac{6 - x}{10} + \frac{\sqrt{x^2 + 9}}{6},\quad x \in [0; 6]$$
- Tính đạo hàm:
  $$T'(x) = -\frac{1}{10} + \frac{2x}{6\cdot 2\sqrt{x^2 + 9}} = -\frac{1}{10} + \frac{x}{6\sqrt{x^2 + 9}}$$
- Giải $T'(x) = 0$:
  $$\frac{x}{6\sqrt{x^2 + 9}} = \frac{1}{10} \Leftrightarrow 5x = 3\sqrt{x^2 + 9} \Leftrightarrow 25x^2 = 9(x^2 + 9) \Leftrightarrow 16x^2 = 81 \Leftrightarrow x = \frac{9}{4} = 2{,}25 \in [0; 6]$$
- Qua $x = 2{,}25$, $T'(x)$ đổi dấu từ $-$ sang $+$ (hoặc so sánh $T(0) = 1{,}1\text{ h}$; $T(2{,}25) = 1\text{ h}$; $T(6) \approx 1{,}12\text{ h}$), nên thời gian nhỏ nhất khi $BM = 2{,}25\text{ km}$.
- **Đáp số:** `2,25` *(Bẫy: đặt $x$ là $BM$ nhưng lại đi trả lời quãng đường chạy bộ $AM = 6 - 2{,}25 = 3{,}75$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 2 – Dạng 04: Tối ưu thực tế & Hình học (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi đã thiết lập đúng hàm 1 biến và miền giá trị của x chưa, và ở bước cuối có trả lời đúng đại lượng đề bài hỏi (như "giá vé mới" ở Câu 2, hay "khoảng cách BM" ở Câu 4) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, tổng chi phí tối thiểu (đơn vị triệu đồng) để xây xong chiếc bể chứa 27 m³ đó là bao nhiêu?
```
