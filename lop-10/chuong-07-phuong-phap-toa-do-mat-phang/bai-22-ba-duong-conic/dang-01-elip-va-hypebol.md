# 🔹 Bài 22 – Dạng 01: Elip & Hypebol (Tiêu điểm, Tiêu cự & Định nghĩa)

> **Mục tiêu:** Phân biệt rạch ròi phương trình chính tắc, công thức tính $c^2$ và định nghĩa khoảng cách tới hai tiêu điểm của Elip và Hypebol; vận dụng vào bài toán quỹ đạo vệ tinh thực tế.

---

## 1. Bảng so sánh chuẩn Elip & Hypebol (cần thuộc lòng)
| Đặc điểm | **Elip $(E)$** | **Hypebol $(H)$** |
|---|---|---|
| **Phương trình chính tắc** | $\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1\;\; (a > b > 0)$ | $\dfrac{x^2}{a^2} - \dfrac{y^2}{b^2} = 1\;\; (a > 0,\; b > 0)$ |
| **Hệ thức liên hệ $a, b, c$** | **$c^2 = a^2 - b^2$** *(số $a$ lớn nhất)* | **$c^2 = a^2 + b^2$** *(số $c$ lớn nhất)* |
| **Hai tiêu điểm & Tiêu cự** | $F_1(-c; 0),\; F_2(c; 0)$; tiêu cự $= 2c$ | $F_1(-c; 0),\; F_2(c; 0)$; tiêu cự $= 2c$ |
| **Độ dài trục & Đỉnh** | Trục lớn $2a$, trục nhỏ $2b$ | Khoảng cách hai đỉnh $2a$ |
| **Định nghĩa điểm $M$ thuộc đường** | **$MF_1 + MF_2 = 2a$** | **$|MF_1 - MF_2| = 2a$** |

**Quy trình xử lý nhanh:**
- **Bước 1:** Nếu phương trình chưa có vế phải bằng $1$ (dạng $Ax^2 \pm By^2 = C$), **chia cả hai vế cho $C$** rồi đưa về dạng $\dfrac{x^2}{a^2} \pm \dfrac{y^2}{b^2} = 1$.
- **Bước 2:** Đọc đúng $a^2$ (mẫu của $x^2$) và $b^2$ (mẫu của $y^2$), kiểm tra đúng dấu `+` (Elip) hay `-` (Hypebol) để chọn $c^2 = a^2 - b^2$ hoặc $c^2 = a^2 + b^2$.
- **Bước 3:** Với bài toán $\triangle MF_1F_2$ biết góc $\widehat{F_1MF_2}$, bình phương đẳng thức định nghĩa $MF_1 \pm MF_2 = 2a$ rồi ghép vào Định lí Cosin cho $F_1F_2^2 = (2c)^2$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn công thức $c^2$ giữa Elip và Hypebol:** Elip là **$a^2 - b^2$**, còn Hypebol là **$a^2 + b^2$** (mẹo nhớ: trong Elip luôn có dấu `+` nên $c^2$ dùng dấu `-`; trong Hypebol có dấu `-` nên $c^2$ dùng dấu `+`!).
2. **Đọc nhầm hệ số chưa chia vế phải về `1`:** Gặp $25x^2 - 144y^2 = 3600$ mà lấy luôn $a^2 = 25, b^2 = 144$ là **sai hoàn toàn**.
3. **Quên nhân $2$ khi đề hỏi "tiêu cự" hoặc "độ dài trục lớn":** Tính ra $c = 13$ hay $a = 5$ rồi điền luôn vào đáp án thay vì $2c = 26$, $2a = 10$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho elip $(E)$ có phương trình chính tắc $\dfrac{x^2}{25} + \dfrac{y^2}{9} = 1$. Tính tổng của **độ dài trục lớn** và **tiêu cự** của elip $(E)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Từ phương trình chính tắc của $(E)$, ta có $a^2 = 25 \Rightarrow a = 5$ và $b^2 = 9 \Rightarrow b = 3$.
- Với elip: $c^2 = a^2 - b^2 = 25 - 9 = 16 \Rightarrow c = 4$.
- Độ dài trục lớn là $2a = 2\cdot 5 = 10$; tiêu cự là $2c = 2\cdot 4 = 8$.
- Tổng cần tìm là $10 + 8 = 18$.
- **Đáp số:** `18` *(Bẫy: quên nhân $2$ cho $a$ và $c$ sẽ tính sai thành `9`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chưa chia về `1` & công thức $c^2$ Hypebol)
Cho hypebol $(H)$ có phương trình $25x^2 - 144y^2 = 3600$. Tính **tiêu cự** của hypebol $(H)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chia cả hai vế của phương trình cho $3600$ để đưa về dạng chính tắc (vế phải bằng $1$):
  $$\frac{25x^2}{3600} - \frac{144y^2}{3600} = 1 \Leftrightarrow \frac{x^2}{144} - \frac{y^2}{25} = 1$$
- Suy ra $a^2 = 144$ và $b^2 = 25$.
- Với hypebol, ta áp dụng công thức $c^2 = a^2 + b^2 = 144 + 25 = 169 \Rightarrow c = 13$.
- Tiêu cự của hypebol $(H)$ là $2c = 2\cdot 13 = 26$.
- **Đáp số:** `26`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Quỹ đạo Elip của vệ tinh)
Một vệ tinh nhân tạo chuyển động quanh Trái Đất theo quỹ đạo là một đường elip $(E)$, trong đó tâm Trái Đất nằm tại một tiêu điểm $F_1$ của $(E)$. Biết khoảng cách ngắn nhất từ vệ tinh đến tâm Trái Đất là $6\,800\text{ km}$ và khoảng cách dài nhất là $9\,200\text{ km}$. Tính **tiêu cự** $2c$ của quỹ đạo elip đó (đơn vị: km).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $a$ là nửa độ dài trục lớn và $c$ là nửa tiêu cự của quỹ đạo elip $(E)$ ($a > c > 0$).
- Khi vệ tinh ở đỉnh gần tiêu điểm $F_1$ nhất, khoảng cách từ vệ tinh đến $F_1$ là ngắn nhất: $d_{\min} = a - c = 6\,800$.
- Khi vệ tinh ở đỉnh xa tiêu điểm $F_1$ nhất, khoảng cách đến $F_1$ là dài nhất: $d_{\max} = a + c = 9\,200$.
- Lấy hiệu hai phương trình:
  $$(a + c) - (a - c) = 9\,200 - 6\,800 \Leftrightarrow 2c = 2\,400\text{ (km)}$$
  *(Kiểm tra thêm: $a = 8\,000\text{ km}$ và $c = 1\,200\text{ km}$).*
- **Đáp số:** `2400`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Định nghĩa Hypebol & Định lí Cosin)
Cho hypebol $(H): \dfrac{x^2}{9} - \dfrac{y^2}{16} = 1$ có hai tiêu điểm là $F_1, F_2$. Gọi $M$ là một điểm nằm trên $(H)$ sao cho góc $\widehat{F_1MF_2} = 60^\circ$. Tính giá trị tích $T = MF_1 \cdot MF_2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Từ phương trình chính tắc của $(H)$, ta có $a^2 = 9 \Rightarrow a = 3$ và $b^2 = 16 \Rightarrow c = \sqrt{9 + 16} = 5$.
- Suy ra khoảng cách hai tiêu điểm là $F_1F_2 = 2c = 10$.
- Theo định nghĩa hypebol, mọi điểm $M \in (H)$ đều thỏa mãn $|MF_1 - MF_2| = 2a = 6$.
  Bình phương hai vế:
  $$(MF_1 - MF_2)^2 = 36 \Leftrightarrow MF_1^2 + MF_2^2 - 2MF_1\cdot MF_2 = 36 \Leftrightarrow MF_1^2 + MF_2^2 = 36 + 2MF_1\cdot MF_2$$
- Áp dụng Định lí Cosin trong $\triangle MF_1F_2$ tại góc $\widehat{F_1MF_2} = 60^\circ$:
  $$F_1F_2^2 = MF_1^2 + MF_2^2 - 2MF_1\cdot MF_2\cdot \cos 60^\circ = (36 + 2MF_1\cdot MF_2) - 2MF_1\cdot MF_2\cdot \frac{1}{2}$$
  $$\Leftrightarrow 10^2 = 36 + MF_1\cdot MF_2 \Leftrightarrow MF_1\cdot MF_2 = 100 - 36 = 64$$
- **Đáp số:** `64`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 22 – Dạng 01: Elip & Hypebol (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng công thức c^2 = a^2 - b^2 (Elip) với c^2 = a^2 + b^2 (Hypebol) không, có nhớ chia hai vế về dạng = 1 trước khi đọc a^2, b^2 không, hay có quên nhân 2 khi đề hỏi tiêu cự/trục lớn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán viết phương trình chính tắc của Elip (biết 1 điểm đi qua và tiêu cự) hoặc tam giác MF1F2 vuông tại M để tôi luyện tiếp.
```
