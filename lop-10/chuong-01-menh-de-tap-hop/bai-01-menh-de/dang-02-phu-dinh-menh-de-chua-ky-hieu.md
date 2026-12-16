# 🔹 Bài 01 – Dạng 02: Lập mệnh đề phủ định & Mệnh đề chứa ký hiệu $\forall, \exists$

> **Mục tiêu:** Viết chính xác mệnh đề phủ định $\overline{P}$ (đổi đúng ký hiệu $\forall \leftrightarrow \exists$ và đổi đúng dấu so sánh), biết dùng phản ví dụ để bác bỏ mệnh đề chứa $\forall$.

---

## 1. Quy trình phủ định & xét đúng/sai (3 bước chuẩn)
- **Bước 1 (Đổi ký hiệu lượng từ):**
  + Phủ định của "$\forall x \in X,\; P(x)$" là **"$\exists x \in X,\; \overline{P(x)}$"** (*giữ nguyên tập $X$!*).
  + Phủ định của "$\exists x \in X,\; P(x)$" là **"$\forall x \in X,\; \overline{P(x)}$"**.
- **Bước 2 (Đổi dấu mệnh đề tính chất $P(x) \rightarrow \overline{P(x)}$):**
  + `$=$` $\longleftrightarrow$ `$\ne$`
  + `$<$ ` $\longleftrightarrow$ `$\ge$`
  + `$>$` $\longleftrightarrow$ `$\le$`
  + *"Tất cả / Mọi ... đều thỏa"* $\longleftrightarrow$ *"Có ít nhất một ... không thỏa"*
- **Bước 3 (Xét tính đúng/sai):**
  + Để chứng minh "$\forall x \in X,\; P(x)$" **sai**, chỉ cần chỉ ra **1 giá trị $x_0 \in X$** làm $P(x_0)$ sai (*phản ví dụ*).
  + Để chứng minh "$\exists x \in X,\; P(x)$" **đúng**, chỉ cần chỉ ra **1 giá trị $x_0 \in X$** làm $P(x_0)$ đúng.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Phủ định sai dấu so sánh:** Đổi `>` thành `<` (thiếu dấu `=`), đúng phải là `>` $\leftrightarrow$ `<=`, `<` $\leftrightarrow$ `>=`.
2. **Đổi nhầm tập $X$ khi phủ định:** Ví dụ $\forall x \in \mathbb{R}$ lại viết phủ định thành $\exists x \notin \mathbb{R}$ (tập $X$ luôn phải **giữ nguyên**!).
3. **Phủ định câu nói đời thường từ "Tất cả" sang "Không có ai":** Phủ định của *"Tất cả đều giỏi"* là *"Có ít nhất một người không giỏi"*, **không phải** *"Tất cả đều không giỏi"*.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho 4 mệnh đề chứa ký hiệu sau:
(1) "$\forall x \in \mathbb{R},\; x^2 + 1 > 0$"
(2) "$\exists n \in \mathbb{N},\; n^2 = 2$"
(3) "$\forall n \in \mathbb{N},\; n^2 \ge n$"
(4) "$\exists x \in \mathbb{Q},\; x^2 = 3$"
Có bao nhiêu mệnh đề **đúng** trong 4 mệnh đề trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) Với mọi $x \in \mathbb{R}$, ta có $x^2 \ge 0 \Rightarrow x^2 + 1 \ge 1 > 0$ $\rightarrow$ **Đúng**.
- (2) $n^2 = 2 \Leftrightarrow n = \pm\sqrt{2} \notin \mathbb{N}$ $\rightarrow$ **Sai**.
- (3) Với $n \in \mathbb{N}$: khi $n = 0$ thì $0 \ge 0$ (đúng); khi $n \ge 1$ thì $n^2 = n \cdot n \ge 1 \cdot n = n$ (đúng) $\rightarrow$ **Đúng**.
- (4) $x^2 = 3 \Leftrightarrow x = \pm\sqrt{3} \notin \mathbb{Q}$ $\rightarrow$ **Sai**.
- Vậy có $2$ mệnh đề đúng là (1) và (3).
- **Đáp số:** `2`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy)
Cho mệnh đề $A$: "$\forall x \in \mathbb{R},\; x^2 - 4x + 4 > 0$". Hãy lập mệnh đề phủ định $\overline{A}$ và cho biết có bao nhiêu giá trị thực của $x$ làm cho tính chất sau ký hiệu tồn tại ($\exists$) trong $\overline{A}$ trở thành đúng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Phủ định đúng của $A$ là:
  $$\overline{A}: "\exists x \in \mathbb{R},\; x^2 - 4x + 4 \le 0"$$
- Giải bất phương trình sau ký hiệu $\exists$:
  $$x^2 - 4x + 4 \le 0 \Leftrightarrow (x - 2)^2 \le 0 \Leftrightarrow x = 2$$
- Vậy $\overline{A}$ là mệnh đề **đúng** (tức $A$ sai), và có đúng $1$ giá trị thực là $x = 2$.
- **Đáp số:** `1` *(Bẫy: nếu phủ định sai dấu `>` thành `<` sẽ giải $(x - 2)^2 < 0$ ra vô nghiệm và trả lời nhầm là `0`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Ngôn ngữ tự nhiên)
Sau kỳ thi giữa kỳ, giáo viên nêu nhận xét $P$: *"Tất cả học sinh trong tổ 1 đều đạt từ $8$ điểm trở lên."* Biết rằng tổ 1 có $10$ học sinh và nhận xét $P$ là **sai**. Hỏi trong tổ 1 có **ít nhất bao nhiêu** học sinh đạt điểm dưới $8$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $P$ sai nên mệnh đề phủ định $\overline{P}$ phải đúng.
- Phủ định của "Tất cả học sinh đạt $\ge 8$ điểm" là: **"Có ít nhất một học sinh đạt dưới $8$ điểm"** (tức $< 8$).
- Vậy số học sinh đạt điểm dưới $8$ ít nhất là $1$ em.
- **Đáp số:** `1` *(Bẫy: hiểu nhầm phủ định thành "Tất cả học sinh đều dưới 8 điểm" dẫn tới trả lời nhầm là `10`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số)
Có bao nhiêu giá trị nguyên của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho mệnh đề $P$: "$\forall x \in \mathbb{R},\; x^2 + 2mx + 5m - 4 > 0$" là mệnh đề **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tam thức bậc hai $f(x) = x^2 + 2mx + 5m - 4$ có hệ số $a = 1 > 0$.
- Để $f(x) > 0,\; \forall x \in \mathbb{R}$, điều kiện cần và đủ là $\Delta' < 0$:
  $$\Delta' = m^2 - 1\cdot (5m - 4) < 0 \Leftrightarrow m^2 - 5m + 4 < 0 \Leftrightarrow (m - 1)(m - 4) < 0 \Leftrightarrow 1 < m < 4$$
- Vì $m \in \mathbb{Z} \cap [-10; 10]$ nên $m \in \{2; 3\}$.
- **Đáp số:** `2` *(Bẫy: dùng nhầm $\Delta' \le 0$ sẽ đếm thêm $m = 1, m = 4$ và trả lời sai thành `4`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 01 – Dạng 02: Phủ định mệnh đề và ký hiệu ∀, ∃ (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đổi đúng ∀ ↔ ∃ và giữ nguyên tập hợp gốc không, có đổi sai dấu (> thành < thay vì <=) không, hay có phủ định nhầm "tất cả" thành "không ai" không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm xong đúng hết, hãy ra thêm 1 bài toán phủ định hoặc phản ví dụ mới để tôi tự luyện.
```
