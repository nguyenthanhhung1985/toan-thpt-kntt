# 🔹 Bài 4 (Lớp 12) – Dạng 04: Bài toán thực tế từ Đồ thị (`Bài 1.25` SGK) & Tổng hợp khảo sát

> **Mục tiêu:** Đọc hiểu và phân tích biến thiên từ các hàm mô hình thực tế (mực nước hồ chứa, lượng oxy hòa tan trong nước, đường cong doanh thu – chi phí hòa vốn) và xử lý bài toán tìm điểm tọa độ nguyên trên đồ thị hàm phân thức $2/1$.

---

## 1. Bảng kỹ năng giải Toán thực tế qua Khảo sát hàm số

| Bài toán thực tế | Kỹ thuật giải quyết | Lưu ý bắt buộc |
|---|---|---|
| **Mực nước hồ chứa / Thủy triều** (`Bài 1.25`) | Khảo sát $h(t)$ trên đoạn thời gian $[0; T]$ (tìm $h'(t) = 0$, lập BBT). | Kiểm tra kỹ **thời điểm $t$** đạt cực đại ($t_{\max}$) và **giá trị mực nước** $h(t_{\max})$ để trả lời đúng câu hỏi. |
| **Nồng độ oxy / Độ ô nhiễm** | Hàm dạng $y = A - \dfrac{Bt}{t^2 + C}$ (có $1$ cực tiểu trên $[0; +\infty)$). | Cực tiểu chính là **thời điểm nước bị thiếu oxy nhất** trước khi tự làm sạch trở lại! |
| **Điểm tọa độ nguyên trên đồ thị $2/1$** | Chia đa thức: $y = px + q + \dfrac{r}{mx + n}$. | Điểm $M(x; y)$ nguyên $\Leftrightarrow mx + n$ là **ước nguyên của số dư $r$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Trả lời nhầm giữa thời điểm $t$ và giá trị hàm $h(t)$:** Đề hỏi *"vào giờ thứ mấy mực nước cao nhất"* ($t = 6$) nhưng lại điền $7{,}4$ (mực nước cao nhất!).
2. **Khi tìm điểm tọa độ nguyên của hàm $y = x + 2 + \dfrac{4}{x + 1}$:** Chỉ lấy các ước **dương** $\{1; 2; 4\}$ của $4$ mà quên mất $3$ ước **âm** $\{-1; -2; -4\}$!
3. **Ở bài toán doanh thu $R(x)$ và chi phí $C(x)$:** Quên rằng lợi nhuận là $L(x) = R(x) - C(x)$, rồi đi tìm cực đại của $R(x)$ thay vì $L(x)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Mực nước hồ chứa — Bài 1.25 SGK style)
Mực nước của một hồ chứa trong $9$ giờ sau một trận mưa được mô hình hóa bởi hàm số $h(t) = -0{,}05 t^3 + 0{,}45 t^2 + 2$ (đơn vị mét, với $0 \le t \le 9$ giờ). Hỏi vào **giờ thứ mấy** kể từ lúc bắt đầu quan sát ($t > 0$) thì mực nước trong hồ đạt mức cao nhất?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khảo sát $h(t)$ trên đoạn $[0; 9]$:
  $$h'(t) = -0{,}15 t^2 + 0{,}9 t = -0{,}15 t(t - 6)$$
- Cho $h'(t) = 0 \Leftrightarrow t = 0$ hoặc $t = 6 \in (0; 9)$.
- Xét dấu $h'(t)$ trên $[0; 9]$:
  + Trên $(0; 6)$: $h'(t) > 0$ (mực nước dâng lên).
  + Trên $(6; 9)$: $h'(t) < 0$ (mực nước rút xuống).
- Do đó mực nước đạt mức cao nhất ($h(6) = 7{,}4\text{ m}$) vào giờ thứ $t = 6$.
- **Đáp số:** `6`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Lượng oxy hòa tan trong hồ nước)
Lượng oxy hòa tan $y$ ($\text{mg/L}$) trong một hồ nước tại ngày thứ $t$ ($t \ge 0$) sau khi xử lý chất thải được mô hình hóa bởi công thức $y(t) = 10 - \dfrac{12t}{t^2 + 4}$. Tính lượng oxy hòa tan **thấp nhất** trong hồ (đơn vị $\text{mg/L}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tập xác định thực tế: $t \in [0; +\infty)$. Tính đạo hàm:
  $$y'(t) = -\frac{12(t^2 + 4) - 12t(2t)}{(t^2 + 4)^2} = \frac{12(t^2 - 4)}{(t^2 + 4)^2}$$
- Cho $y'(t) = 0 \Leftrightarrow t^2 = 4 \Leftrightarrow t = 2$ (loại $t = -2$ vì $t \ge 0$).
- Bảng biến thiên trên $[0; +\infty)$: với $t \in (0; 2)$ có $y'(t) < 0$ (giảm), với $t \in (2; +\infty)$ có $y'(t) > 0$ (tăng).
- Lượng oxy hòa tan thấp nhất đạt tại ngày thứ $t = 2$:
  $$y_{\min} = y(2) = 10 - \frac{12 \cdot 2}{2^2 + 4} = 10 - \frac{24}{8} = 7\text{ (mg/L)}$$
- **Đáp số:** `7`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Cực đại lợi nhuận sản xuất)
Một doanh nghiệp ước tính tổng doanh thu và tổng chi phí (đơn vị triệu đồng) khi sản xuất $x$ tấn sản phẩm trong tháng ($0 \le x \le 10$) lần lượt là $R(x) = 30x$ và $C(x) = x^3 - 6x^2 + 15x + 16$. Tính mức **lợi nhuận lớn nhất** mà doanh nghiệp có thể đạt được trong tháng (đơn vị triệu đồng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Thiết lập hàm lợi nhuận $L(x) = R(x) - C(x)$ trên $[0; 10]$:
  $$L(x) = 30x - (x^3 - 6x^2 + 15x + 16) = -x^3 + 6x^2 + 15x - 16$$
- Tính đạo hàm:
  $$L'(x) = -3x^2 + 12x + 15 = -3(x + 1)(x - 5)$$
- Cho $L'(x) = 0 \Leftrightarrow x = -1 \notin [0; 10]$ (loại) hoặc $x = 5 \in [0; 10]$.
- Tính giá trị $L(x)$ tại các điểm thuộc $[0; 10]$:
  + $L(0) = -16$
  + $L(5) = -5^3 + 6\cdot 5^2 + 15\cdot 5 - 16 = -125 + 150 + 75 - 16 = 84$
  + $L(10) = -1000 + 600 + 150 - 16 = -266$
- Vậy lợi nhuận lớn nhất đạt $84$ triệu đồng (khi sản xuất $5$ tấn sản phẩm).
- **Đáp số:** `84`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đếm số điểm tọa độ nguyên trên đồ thị phân thức $2/1$)
Cho hàm số $y = \dfrac{x^2 + 3x + 6}{x + 1}$ có đồ thị $(C)$. Hỏi trên đồ thị $(C)$ có tất cả bao nhiêu điểm có **tọa độ đều là các số nguyên** (tức $x \in \mathbb{Z}$ và $y \in \mathbb{Z}$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Thực hiện phép chia đa thức $(x^2 + 3x + 6)$ cho $(x + 1)$:
  $$x^2 + 3x + 6 = (x + 1)(x + 2) + 4 \Rightarrow y = x + 2 + \frac{4}{x + 1}$$
- Để điểm $M(x; y) \in (C)$ có $x \in \mathbb{Z}$ và $y \in \mathbb{Z}$ thì $\dfrac{4}{x + 1}$ phải là số nguyên, nghĩa là $x + 1$ phải là **ước nguyên của $4$**.
- Liệt kê tất cả các ước nguyên (cả dương và âm!) của $4$:
  $$x + 1 \in \{-4;\; -2;\; -1;\; 1;\; 2;\; 4\} \Leftrightarrow x \in \{-5;\; -3;\; -2;\; 0;\; 1;\; 3\}$$
- Mỗi giá trị $x$ cho duy nhất $1$ điểm nguyên trên $(C)$, nên có tất cả $6$ điểm tọa độ nguyên.
- **Đáp số:** `6` *(Bẫy: quên các ước âm của $4$ nên chỉ đếm $3$ điểm).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 4 – Dạng 04: Thực tế đồ thị & Tổng hợp khảo sát (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có trả lời đúng thời điểm t thay vì độ cao h(t) không, và ở Câu 4 có liệt kê đủ cả ước âm lẫn ước dương của 4 sau khi chia đa thức không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, doanh nghiệp phải sản xuất ít nhất bao nhiêu tấn sản phẩm nguyên để bắt đầu có lãi (L(x) > 0)?
```
