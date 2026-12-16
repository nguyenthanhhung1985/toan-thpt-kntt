# 🔹 Bài 08 (Lớp 11) – Dạng 01: Lập bảng ghép nhóm, Hiệu chỉnh & Giá trị đại diện

> **Mục tiêu:** Đếm chuẩn xác tần số vào các nhóm nửa khoảng $[a_i; a_{i+1})$ không sai ranh giới, nắm vững quy tắc **hiệu chỉnh** mẫu số liệu rời rạc nguyên $k_1 - k_2$ sang $[k_1 - 0{,}5;\; k_2 + 0{,}5)$ và tính đúng độ dài nhóm, giá trị đại diện.

---

## 1. Quy trình chuẩn ghép nhóm & hiệu chỉnh (SGK Toán 11 KNTT)
- **Cấu trúc một nhóm chuẩn $[a_i; a_{i+1})$:**
  + Đầu mút trái là $a_i$ (**có lấy** giá trị bằng $a_i$); đầu mút phải là $a_{i+1}$ (**không lấy** giá trị bằng $a_{i+1}$).
  + **Độ dài nhóm:** $d_i = a_{i+1} - a_i$.
  + **Giá trị đại diện của nhóm:** $x_i = \dfrac{a_i + a_{i+1}}{2}$.
- **Quy trình ghép nhóm mẫu số liệu thô có cỡ mẫu $n$:**
  1. **Bước 1:** Chia miền giá trị thành các nhóm không giao nhau $[a_1; a_2),\; [a_2; a_3), \dots, [a_k; a_{k+1})$ (thường có độ dài bằng nhau và phủ hết từ $x_{\min}$ đến $x_{\max}$).
  2. **Bước 2:** Đếm số giá trị thỏa $a_i \le x < a_{i+1}$ để điền tần số $m_i$ vào từng nhóm, rồi **kiểm tra lại tổng $m_1 + m_2 + \dots + m_k = n$**.
- **Quy tắc hiệu chỉnh mẫu số liệu rời rạc nguyên dạng $k_1 - k_2$ ($k_1, k_2 \in \mathbb{N}$):**
  + Trước khi tính các số đặc trưng (đặc biệt là trung vị, tứ phân vị, mốt), bắt buộc hiệu chỉnh mỗi nhóm $k_1 - k_2$ thành nửa khoảng chuẩn:
    $$[k_1 - 0{,}5;\; k_2 + 0{,}5)$$
  + Sau khi hiệu chỉnh, **độ dài nhóm** bằng $(k_2 + 0{,}5) - (k_1 - 0{,}5) = k_2 - k_1 + 1$ (chứ không phải $k_2 - k_1$!).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đếm nhầm giá trị nằm đúng ở đầu mút vào nhóm đứng trước:** Với hai nhóm liên tiếp $[35; 45)$ và $[45; 55)$, số `45` **không** thuộc nhóm $[35; 45)$ mà phải đếm vào nhóm **$[45; 55)$**!
2. **Quên hiệu chỉnh bảng rời rạc $51 - 60;\; 61 - 70$ mà lấy luôn độ dài nhóm bằng $60 - 51 = 9$:** Độ dài chuẩn sau khi hiệu chỉnh $[50{,}5;\; 60{,}5)$ phải là **$60{,}5 - 50{,}5 = 10$**!
3. **Nhầm khoảng cách giữa giá trị đại diện nhóm $1$ ($x_1$) và nhóm $k$ ($x_k$) là $k\cdot d$:** Nếu các nhóm có độ dài đều bằng $d$, thì khoảng cách từ $x_1$ đến $x_k$ chỉ là **$(k - 1)\cdot d$**!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho mẫu số liệu ghép nhóm thống kê chiều cao (đơn vị: cm) của học sinh lớp 11A:

| Chiều cao (cm) | $[150; 156)$ | $[156; 162)$ | $[162; 168)$ | $[168; 174)$ | $[174; 180)$ |
|---|---|---|---|---|---|
| Số học sinh | $4$ | $10$ | $14$ | $8$ | $4$ |

Tính tổng của **cỡ mẫu $n$**, **độ dài mỗi nhóm $d$** và **giá trị đại diện của nhóm có tần số lớn nhất**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Cỡ mẫu: $n = 4 + 10 + 14 + 8 + 4 = 40$.
- Độ dài mỗi nhóm: $d = 156 - 150 = 6$.
- Nhóm có tần số lớn nhất là $[162; 168)$ (tần số bằng $14$). Giá trị đại diện của nhóm này là:
  $$x_3 = \frac{162 + 168}{2} = 165$$
- Tổng cần tìm là $40 + 6 + 165 = 211$.
- **Đáp số:** `211`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy ranh giới nửa khoảng khi tự ghép nhóm)
Thời gian tự học buổi tối (đơn vị: phút) của $16$ học sinh một tổ được ghi lại như sau:
$$35;\; 42;\; 50;\; 48;\; 60;\; 55;\; 38;\; 65;\; 70;\; 45;\; 58;\; 60;\; 50;\; 74;\; 40;\; 62$$
Ghép mẫu số liệu trên thành $4$ nhóm nửa khoảng có độ dài bằng nhau là $[35; 45)$, $[45; 55)$, $[55; 65)$ và $[65; 75)$. Gọi $m_2, m_3$ lần lượt là tần số của nhóm $[45; 55)$ và nhóm $[55; 65)$. Tính giá trị biểu thức $T = m_2 + 2m_3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Sắp xếp hoặc rà soát cẩn thận từng số vào đúng nửa khoảng `[a; b)` (lấy $a$, **không** lấy $b$):
  + Nhóm $[35; 45)$: $\{35;\; 42;\; 38;\; 40\}$ $\Rightarrow m_1 = 4$ *(không lấy `45`)*.
  + Nhóm $[45; 55)$: $\{50;\; 48;\; 45;\; 50\}$ $\Rightarrow m_2 = 4$ *(có lấy `45`, không lấy `55`)*.
  + Nhóm $[55; 65)$: $\{60;\; 55;\; 58;\; 60;\; 62\}$ $\Rightarrow m_3 = 5$ *(có lấy `55`, không lấy `65`)*.
  + Nhóm $[65; 75)$: $\{65;\; 70;\; 74\}$ $\Rightarrow m_4 = 3$ *(có lấy `65`)*.
  *(Kiểm tra tổng tần số: $4 + 4 + 5 + 3 = 16$, đủ cỡ mẫu!).*
- Vậy $T = m_2 + 2m_3 = 4 + 2\cdot 5 = 14$.
- **Đáp số:** `14` *(Bẫy: xếp nhầm `45` vào nhóm 1 hoặc `65` vào nhóm 3 sẽ tính sai $m_2, m_3$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hiệu chỉnh bảng số liệu rời rạc nguyên)
Thống kê điểm thi một kỳ kiểm tra năng lực (thang điểm $100$, làm tròn đến số nguyên) của $50$ thí sinh thu được bảng số liệu rời rạc sau:

| Điểm | $51 - 60$ | $61 - 70$ | $71 - 80$ | $81 - 90$ | $91 - 100$ |
|---|---|---|---|---|---|
| Số thí sinh | $5$ | $11$ | $18$ | $10$ | $6$ |

Sau khi **hiệu chỉnh** bảng số liệu trên về dạng nửa khoảng chuẩn $[a_i; a_{i+1})$, gọi $a_3$ là đầu mút trái của nhóm thứ ba (nhóm ứng với $71 - 80$), $d$ là độ dài của mỗi nhóm sau khi hiệu chỉnh và $x_3$ là giá trị đại diện của nhóm thứ ba. Tính tổng $a_3 + d + x_3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Áp dụng quy tắc hiệu chỉnh nhóm số nguyên $k_1 - k_2$ thành $[k_1 - 0{,}5;\; k_2 + 0{,}5)$:
  + Nhóm 1: $[50{,}5;\; 60{,}5)$
  + Nhóm 2: $[60{,}5;\; 70{,}5)$
  + Nhóm 3: $[70{,}5;\; 80{,}5)$
  + Nhóm 4: $[80{,}5;\; 90{,}5)$
  + Nhóm 5: $[90{,}5;\; 100{,}5)$
- Từ nhóm thứ ba $[70{,}5;\; 80{,}5)$, ta có:
  + Đầu mút trái: $a_3 = 70{,}5$.
  + Độ dài nhóm: $d = 80{,}5 - 70{,}5 = 10$.
  + Giá trị đại diện: $x_3 = \dfrac{70{,}5 + 80{,}5}{2} = 75{,}5$.
- Vậy $a_3 + d + x_3 = 70{,}5 + 10 + 75{,}5 = 156$.
- **Đáp số:** `156` *(Bẫy: quên hiệu chỉnh sẽ lấy nhầm $a_3 = 71$ và độ dài $d = 80 - 71 = 9$, ra sai thành `155,5`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Khôi phục bảng nhóm từ giá trị đại diện)
Một mẫu số liệu ghép nhóm gồm $4$ nhóm có độ dài bằng nhau $[a;\; a + d)$, $[a + d;\; a + 2d)$, $[a + 2d;\; a + 3d)$, $[a + 3d;\; a + 4d)$ với tần số tương ứng là $3;\; 7;\; 6;\; 4$. Biết rằng giá trị đại diện của nhóm đầu tiên bằng $12{,}5$ và giá trị đại diện của nhóm cuối cùng bằng $27{,}5$. Tính số trung bình cộng (ước lượng) $\overline{x}$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tính giá trị đại diện của nhóm thứ nhất ($x_1$) và nhóm thứ tư ($x_4$) theo $a$ và $d$:
  + $x_1 = \dfrac{a + (a + d)}{2} = a + \dfrac{d}{2} = 12{,}5$
  + $x_4 = \dfrac{(a + 3d) + (a + 4d)}{2} = a + \dfrac{7d}{2} = 27{,}5$
- Trừ vế theo vế hai phương trình:
  $$3d = 27{,}5 - 12{,}5 = 15 \Leftrightarrow d = 5$$
- Thay $d = 5$ vào phương trình đầu: $a + 2{,}5 = 12{,}5 \Leftrightarrow a = 10$.
- Vậy $4$ nhóm lần lượt là $[10; 15)$, $[15; 20)$, $[20; 25)$, $[25; 30)$ với các giá trị đại diện là $12{,}5;\; 17{,}5;\; 22{,}5;\; 27{,}5$.
- Cỡ mẫu $n = 3 + 7 + 6 + 4 = 20$. Số trung bình cộng của mẫu số liệu ghép nhóm là:
  $$\overline{x} = \frac{3\cdot 12{,}5 + 7\cdot 17{,}5 + 6\cdot 22{,}5 + 4\cdot 27{,}5}{20} = \frac{37{,}5 + 122{,}5 + 135 + 110}{20} = \frac{405}{20} = 20{,}25$$
- **Đáp số:** `20,25` *(Bẫy: chia nhầm $27{,}5 - 12{,}5$ cho $4$ thay vì $3$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 08 – Dạng 01: Mẫu số liệu ghép nhóm & Hiệu chỉnh (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng đầu mút lấy "[" và không lấy ")" khi đếm tần số không, có hiệu chỉnh đúng nhóm k1 - k2 thành [k1 - 0,5; k2 + 0,5) không, hay ở Câu 4 có tính đúng khoảng cách giữa giá trị đại diện x1 và x4 là 3d không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bảng tần số rời rạc mới (ví dụ số phút hoặc số sản phẩm) để tôi tự hiệu chỉnh và tính các giá trị đại diện.
```
