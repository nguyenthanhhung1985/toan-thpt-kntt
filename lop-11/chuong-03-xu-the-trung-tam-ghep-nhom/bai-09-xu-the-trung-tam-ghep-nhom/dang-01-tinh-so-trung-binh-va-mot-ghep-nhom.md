# 🔹 Bài 09 (Lớp 11) – Dạng 01: Số trung bình & Mốt của mẫu số liệu ghép nhóm

> **Mục tiêu:** Tính chính xác số trung bình $\overline{x}$ và mốt $M_o$ (kể cả khi nhóm chứa mốt nằm ở biên đầu/cuối hoặc trên bảng rời rạc cần hiệu chỉnh), đồng thời giải thành thạo bài toán tìm tần số ẩn từ $\overline{x}$ hoặc $M_o$.

---

## 1. Bộ công thức chuẩn SGK Toán 11 KNTT
Cho bảng số liệu ghép nhóm gồm $k$ nhóm $[a_i; a_{i+1})$ có giá trị đại diện $x_i = \dfrac{a_i + a_{i+1}}{2}$, tần số $m_i$ và cỡ mẫu $n = m_1 + m_2 + \dots + m_k$:
- **Số trung bình cộng ($\overline{x}$):**
  $$\overline{x} = \frac{m_1 x_1 + m_2 x_2 + \dots + m_k x_k}{n}$$
- **Mốt ($M_o$):**
  1. Tìm **nhóm chứa mốt** — là nhóm có **tần số lớn nhất**, giả sử là nhóm thứ $j$: $[a_j; a_{j+1})$ với tần số $m_j$ và độ dài $h = a_{j+1} - a_j$. *(Nếu bảng là số rời rạc $k_1 - k_2$, phải **hiệu chỉnh** về $[k_1 - 0{,}5;\; k_2 + 0{,}5)$ trước khi lấy $a_j$ và $h$!)*.
  2. Áp dụng công thức:
     $$M_o = a_j + \frac{m_j - m_{j-1}}{(m_j - m_{j-1}) + (m_j - m_{j+1})} \cdot (a_{j+1} - a_j)$$
  3. **Quy ước tại hai nhóm biên:** Nếu nhóm chứa mốt là nhóm đầu tiên ($j = 1$) thì lấy **$m_0 = 0$**; nếu là nhóm cuối cùng ($j = k$) thì lấy **$m_{k+1} = 0$**.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm đầu mút trái $a_i$ thay cho giá trị đại diện $x_i = \dfrac{a_i + a_{i+1}}{2}$ khi tính $\overline{x}$:** Làm kết quả trung bình bị lệch đi đúng $\dfrac{h}{2}$.
2. **Không biết xử lý khi nhóm chứa mốt nằm ở đầu hoặc cuối bảng:** Quên quy ước $m_0 = 0$ (nếu $j = 1$) và $m_{k+1} = 0$ (nếu $j = k$), hoặc quên nhân thêm độ dài nhóm $(a_{j+1} - a_j)$ vào phân số!
3. **Quên hiệu chỉnh bảng rời rạc $k_1 - k_2$ trước khi tính Mốt $M_o$:** Lấy nhầm $a_j = k_1$ và độ dài $h = k_2 - k_1$ thay vì $a_j = k_1 - 0{,}5$ và $h = k_2 - k_1 + 1$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính $\overline{x}$)
Khảo sát thời gian sử dụng điện thoại mỗi ngày (đơn vị: giờ) của $40$ học sinh lớp 11B thu được bảng số liệu ghép nhóm sau:

| Thời gian (giờ) | $[0; 1)$ | $[1; 2)$ | $[2; 3)$ | $[3; 4)$ | $[4; 5)$ |
|---|---|---|---|---|---|
| Số học sinh | $4$ | $10$ | $16$ | $6$ | $4$ |

Tính số trung bình cộng ($\overline{x}$) của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giá trị đại diện của các nhóm lần lượt là: $x_1 = 0{,}5;\; x_2 = 1{,}5;\; x_3 = 2{,}5;\; x_4 = 3{,}5;\; x_5 = 4{,}5$.
- Cỡ mẫu: $n = 4 + 10 + 16 + 6 + 4 = 40$.
- Số trung bình cộng:
  $$\overline{x} = \frac{4\cdot 0{,}5 + 10\cdot 1{,}5 + 16\cdot 2{,}5 + 6\cdot 3{,}5 + 4\cdot 4{,}5}{40} = \frac{2 + 15 + 40 + 21 + 18}{40} = \frac{96}{40} = 2{,}4$$
- **Đáp số:** `2,4` *(Bẫy: dùng đầu mút trái $0, 1, 2, 3, 4$ sẽ tính sai thành `1,9`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy Mốt ở nhóm đầu tiên $m_0 = 0$)
Thống kê số lỗi chính tả trong một bài kiểm tra tiếng Anh của $50$ học sinh thu được bảng sau:

| Số lỗi | $[0; 2)$ | $[2; 4)$ | $[4; 6)$ | $[6; 8)$ |
|---|---|---|---|---|
| Số học sinh | $20$ | $15$ | $10$ | $5$ |

Tìm **mốt ($M_o$)** của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Nhóm có tần số lớn nhất là nhóm đầu tiên $[0; 2)$, nên đây là nhóm chứa mốt với $a_1 = 0$, độ dài $h = 2 - 0 = 2$ và $m_1 = 20$.
- Vì là nhóm đầu tiên nên ta quy ước $m_0 = 0$, còn $m_2 = 15$.
- Áp dụng công thức tính mốt:
  $$M_o = 0 + \frac{20 - 0}{(20 - 0) + (20 - 15)} \cdot 2 = \frac{20}{20 + 5} \cdot 2 = \frac{40}{25} = 1{,}6$$
- **Đáp số:** `1,6` *(Bẫy: quên nhân $h = 2$ sẽ ra `0,8`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tìm tần số ẩn từ $\overline{x}$ rồi tính Mốt)
Một cửa hàng ghi lại doanh thu theo ngày (đơn vị: triệu đồng) trong $30$ ngày của tháng $11$ như bảng sau (có hai ô tần số bị mờ ký hiệu là $x$ và $y$):

| Doanh thu (triệu đồng) | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ |
|---|---|---|---|---|
| Số ngày | $3$ | $x$ | $14$ | $y$ |

Biết doanh thu trung bình ước lượng từ bảng ghép nhóm của cửa hàng trong $30$ ngày đó là $\overline{x} = 32$ triệu đồng. Tính **mốt ($M_o$)** của mẫu số liệu trên (đơn vị: triệu đồng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Từ tổng số ngày bằng $30$ và doanh thu trung bình $\overline{x} = 32$ (giá trị đại diện các nhóm là $15;\; 25;\; 35;\; 45$), ta lập hệ phương trình:
  $$\begin{cases} 3 + x + 14 + y = 30 \\ 3\cdot 15 + 25x + 14\cdot 35 + 45y = 30 \cdot 32 \end{cases} \Leftrightarrow \begin{cases} x + y = 13 \\ 25x + 45y = 960 - 45 - 490 = 425 \end{cases}$$
- Chia phương trình dưới cho $5$: $5x + 9y = 85$. Giải hệ với $x + y = 13$ được $x = 8,\; y = 5$.
- Nhóm có tần số lớn nhất là $[30; 40)$ với $a_3 = 30,\; h = 10,\; m_3 = 14,\; m_2 = 8,\; m_4 = 5$.
- Áp dụng công thức tính mốt:
  $$M_o = 30 + \frac{14 - 8}{(14 - 8) + (14 - 5)} \cdot 10 = 30 + \frac{6}{6 + 9} \cdot 10 = 30 + 4 = 34$$
- **Đáp số:** `34`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Bảng rời rạc cần hiệu chỉnh & Giải ngược từ Mốt)
Thống kê số sản phẩm hoàn thành trong ngày của $40$ công nhân tại một phân xưởng được ghi lại ở bảng số liệu rời rạc sau (có hai ô tần số bị mờ là $x, y$):

| Số sản phẩm | $11 - 20$ | $21 - 30$ | $31 - 40$ | $41 - 50$ |
|---|---|---|---|---|
| Số công nhân | $4$ | $x$ | $y$ | $6$ |

Biết rằng nhóm $21 - 30$ là nhóm có tần số lớn nhất và **mốt** của mẫu số liệu ghép nhóm sau khi hiệu chỉnh bằng $M_o = 27{,}5$. Tính **số trung bình cộng ($\overline{x}$)** của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 (Hiệu chỉnh bảng số liệu rời rạc):** Đưa các nhóm về dạng nửa khoảng chuẩn:
  $$[10{,}5;\; 20{,}5), \quad [20{,}5;\; 30{,}5), \quad [30{,}5;\; 40{,}5), \quad [40{,}5;\; 50{,}5)$$
  *(Mỗi nhóm có độ dài $h = 10$ và giá trị đại diện lần lượt là $15{,}5;\; 25{,}5;\; 35{,}5;\; 45{,}5$)*.
- **Bước 2 (Giải tìm $x, y$ từ cỡ mẫu $n = 40$ và $M_o = 27{,}5$):**
  + Tổng tần số: $4 + x + y + 6 = 40 \Leftrightarrow x + y = 30 \Leftrightarrow y = 30 - x$.
  + Nhóm chứa mốt là $[20{,}5;\; 30{,}5)$ có $a_2 = 20{,}5,\; h = 10$. Áp dụng công thức mốt:
    $$20{,}5 + \frac{x - 4}{(x - 4) + (x - y)} \cdot 10 = 27{,}5 \Leftrightarrow \frac{x - 4}{2x - y - 4} = 0{,}7$$
  + Thay $y = 30 - x$ vào phương trình:
    $$\frac{x - 4}{3x - 34} = \frac{7}{10} \Leftrightarrow 10x - 40 = 21x - 238 \Leftrightarrow 11x = 198 \Leftrightarrow x = 18$$
  + Suy ra $y = 30 - 18 = 12$ *(kiểm tra: $x = 18 > 12 = y$, thỏa mãn nhóm 2 có tần số lớn nhất)*.
- **Bước 3 (Tính số trung bình cộng $\overline{x}$):**
  $$\overline{x} = \frac{4\cdot 15{,}5 + 18\cdot 25{,}5 + 12\cdot 35{,}5 + 6\cdot 45{,}5}{40} = \frac{62 + 459 + 426 + 273}{40} = \frac{1\,220}{40} = 30{,}5$$
- **Đáp số:** `30,5` *(Bẫy: không hiệu chỉnh nhóm $21 - 30$ sang $[20{,}5; 30{,}5)$ sẽ thay sai $a_2 = 21$ và $h = 9$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 09 – Dạng 01: Số trung bình & Mốt mẫu ghép nhóm (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có dùng đúng giá trị đại diện (a_i + a_{i+1})/2 khi tính trung bình không, có nhớ quy ước m_0 = 0 khi mốt nằm ở nhóm đầu tiên không, hay ở Câu 4 có hiệu chỉnh bảng rời rạc trước khi dùng công thức Mốt không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính Mốt khi nhóm chứa mốt nằm ở nhóm cuối cùng của bảng để tôi luyện tiếp.
```
