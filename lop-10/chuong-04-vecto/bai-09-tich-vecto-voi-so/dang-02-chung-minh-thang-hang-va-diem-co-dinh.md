# 🔹 Bài 09 – Dạng 02: Điều kiện cùng phương, Thẳng hàng & Điểm cố định

> **Mục tiêu:** Dùng thuần thục điều kiện $\vec{u} = k\vec{v}$ để tìm tham số khi hai vectơ cùng phương, chứng minh 3 điểm thẳng hàng và xác định điểm cố định của đường thẳng vectơ.

---

## 1. Quy trình giải chuẩn (3 bước)
- **Bước 1 (Thiết lập điều kiện cùng phương):**
  + Hai vectơ $\vec{u} = a_1\vec{a} + b_1\vec{b}$ và $\vec{v} = a_2\vec{a} + b_2\vec{b}$ (với $\vec{a}, \vec{b}$ không cùng phương và $\vec{u} \ne \vec{0}$) cùng phương $\Leftrightarrow \exists k \in \mathbb{R}$ sao cho **$\vec{v} = k\vec{u}$** (hay khi $a_1, b_1 \ne 0$ thì tỉ số hệ số bằng nhau: **$\dfrac{a_2}{a_1} = \dfrac{b_2}{b_1}$**).
- **Bước 2 (Chứng minh / tìm điều kiện 3 điểm $M, N, P$ thẳng hàng):**
  1. Chọn hai vectơ gốc không cùng phương (thường là $\overrightarrow{AB}$ và $\overrightarrow{AC}$).
  2. Biểu diễn cả $\overrightarrow{MN}$ và $\overrightarrow{MP}$ theo hai vectơ gốc đó.
  3. Cho tỉ số các hệ số tương ứng bằng nhau (tức $\overrightarrow{MP} = k\overrightarrow{MN}$) để giải ra ẩn.
- **Bước 3 (Tìm điểm cố định của đường thẳng $MN$ cho bởi $\overrightarrow{MN} = \alpha\overrightarrow{MA} + \beta\overrightarrow{MB} + \gamma\overrightarrow{MC}$):**
  + Nếu $\alpha + \beta + \gamma \ne 0$: gọi $I$ là điểm cố định thỏa $\alpha\overrightarrow{IA} + \beta\overrightarrow{IB} + \gamma\overrightarrow{IC} = \vec{0}$. Khi đó $\overrightarrow{MN} = (\alpha + \beta + \gamma)\overrightarrow{MI}$, suy ra đường thẳng $MN$ luôn đi qua điểm cố định $I$!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu âm khi đặt điểm trên đường thẳng $\overrightarrow{BP} = x\overrightarrow{BC}$:** Nếu $P$ nằm ngoài đoạn $BC$ về phía $B$ thì $\overrightarrow{BP}$ **ngược hướng** $\overrightarrow{BC}$, dẫn tới $x < 0$ (nhiều bạn thấy độ dài $BP = BC$ liền kết luận nhầm $x = 1$ thay vì $x = -1$!).
2. **Cho hai vectơ bằng nhau mà quên hệ số tỉ lệ $k$:** Ba điểm $M, N, P$ thẳng hàng chỉ cần $\overrightarrow{MP} = k\overrightarrow{MN}$, **không** bắt buộc $\overrightarrow{MP} = \overrightarrow{MN}$.
3. **Đảo ngược tỉ số khi xác định điểm $D$ chia đoạn $BC$ từ $\overrightarrow{DB} + 3\overrightarrow{DC} = \vec{0}$:** Hệ thức này có nghĩa $DB = 3\cdot DC$ (tức $D$ gần $C$ hơn, $BD = \dfrac{3}{4}BC$), nhiều bạn lại ghi nhầm $BD = \dfrac{1}{4}BC$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho hai vectơ $\vec{a}$ và $\vec{b}$ không cùng phương. Biết hai vectơ $\vec{u} = 2\vec{a} - 3\vec{b}$ và $\vec{v} = m\vec{a} + 6\vec{b}$ cùng phương. Tìm giá trị của tham số $m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $\vec{u} \ne \vec{0}$ (do $\vec{a}, \vec{b}$ không cùng phương) nên $\vec{v}$ cùng phương với $\vec{u}$ khi và chỉ khi tồn tại số thực $k$ sao cho $\vec{v} = k\vec{u}$:
  $$m\vec{a} + 6\vec{b} = k(2\vec{a} - 3\vec{b}) = 2k\vec{a} - 3k\vec{b}$$
- Do sự biểu diễn theo $\vec{a}, \vec{b}$ là duy nhất, ta có hệ:
  $$\begin{cases} m = 2k \\ 6 = -3k \end{cases} \Leftrightarrow \begin{cases} k = -2 \\ m = -4 \end{cases}$$
- *(Cách nhanh: lập tỉ số $\dfrac{m}{2} = \dfrac{6}{-3} \Rightarrow m = -4$).*
- **Đáp số:** `-4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hướng âm trên đường thẳng)
Cho tam giác $ABC$. Gọi $M$ là trung điểm $AB$, $N$ là điểm thuộc cạnh $AC$ sao cho $\overrightarrow{AN} = \dfrac{1}{3}\overrightarrow{AC}$, và $P$ là điểm nằm trên đường thẳng $BC$ thỏa mãn $\overrightarrow{BP} = x\overrightarrow{BC}$. Tìm giá trị của $x$ để ba điểm $M, N, P$ thẳng hàng.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Biểu diễn $\overrightarrow{MN}$ và $\overrightarrow{MP}$ theo hai vectơ gốc $\overrightarrow{AB}, \overrightarrow{AC}$:
  + $\overrightarrow{MN} = \overrightarrow{AN} - \overrightarrow{AM} = -\dfrac{1}{2}\overrightarrow{AB} + \dfrac{1}{3}\overrightarrow{AC}$.
  + $\overrightarrow{MP} = \overrightarrow{MB} + \overrightarrow{BP} = \dfrac{1}{2}\overrightarrow{AB} + x(\overrightarrow{AC} - \overrightarrow{AB}) = \left(\dfrac{1}{2} - x\right)\overrightarrow{AB} + x\overrightarrow{AC}$.
- Để $M, N, P$ thẳng hàng, $\overrightarrow{MP}$ và $\overrightarrow{MN}$ phải cùng phương, tức tỉ số các hệ số bằng nhau:
  $$\frac{\frac{1}{2} - x}{-\frac{1}{2}} = \frac{x}{\frac{1}{3}} \Leftrightarrow -2\left(\frac{1}{2} - x\right) = 3x \Leftrightarrow -1 + 2x = 3x \Leftrightarrow x = -1$$
- *(Ý nghĩa hình học: $x = -1$ nghĩa là $\overrightarrow{BP} = -\overrightarrow{BC} = \overrightarrow{CB}$, tức $P$ nằm ngoài đoạn $BC$ sao cho $B$ là trung điểm của $PC$).*
- **Đáp số:** `-1` *(Bẫy: nghĩ $P$ luôn nằm trong đoạn $BC$ nên bỏ qua hoặc tự đổi thành `+1`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Ba điểm thẳng hàng qua trọng tâm)
Cho tam giác $ABC$ có trọng tâm $G$. Lấy điểm $E$ trên cạnh $AC$ sao cho $AE = \dfrac{3}{4}AC$ và điểm $F$ trên đường thẳng $AB$ sao cho $\overrightarrow{AF} = k\overrightarrow{AB}$. Biết ba điểm $E, G, F$ thẳng hàng, tính giá trị của biểu thức $10k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $E$ nằm trên cạnh $AC$ và $AE = \dfrac{3}{4}AC$ nên $\overrightarrow{AE} = \dfrac{3}{4}\overrightarrow{AC}$. Trọng tâm $G$ thỏa $\overrightarrow{AG} = \dfrac{1}{3}\overrightarrow{AB} + \dfrac{1}{3}\overrightarrow{AC}$.
- Biểu diễn $\overrightarrow{EG}$ và $\overrightarrow{EF}$ theo $\overrightarrow{AB}, \overrightarrow{AC}$:
  + $\overrightarrow{EG} = \overrightarrow{AG} - \overrightarrow{AE} = \dfrac{1}{3}\overrightarrow{AB} + \left(\dfrac{1}{3} - \dfrac{3}{4}\right)\overrightarrow{AC} = \dfrac{1}{3}\overrightarrow{AB} - \dfrac{5}{12}\overrightarrow{AC}$.
  + $\overrightarrow{EF} = \overrightarrow{AF} - \overrightarrow{AE} = k\overrightarrow{AB} - \dfrac{3}{4}\overrightarrow{AC}$.
- Để $E, G, F$ thẳng hàng, ta cho tỉ số hệ số bằng nhau:
  $$\frac{k}{\frac{1}{3}} = \frac{-\frac{3}{4}}{-\frac{5}{12}} \Leftrightarrow 3k = \frac{9}{5} \Leftrightarrow k = \frac{3}{5}$$
- Vậy $10k = 10 \cdot \dfrac{3}{5} = 6$.
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm điểm cố định của đường thẳng)
Cho tam giác $ABC$ có cạnh $BC = 12$. Với mỗi điểm $M$ di động trên mặt phẳng, gọi $N$ là điểm xác định bởi đẳng thức:
$$\overrightarrow{MN} = 2\overrightarrow{MA} + \overrightarrow{MB} + 3\overrightarrow{MC}$$
Biết rằng khi $M$ thay đổi, đường thẳng $MN$ luôn đi qua một điểm cố định $I$. Gọi $D$ là giao điểm của đường thẳng $AI$ và cạnh $BC$. Tính độ dài đoạn thẳng $BD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $I$ là điểm cố định thỏa mãn đẳng thức:
  $$2\overrightarrow{IA} + \overrightarrow{IB} + 3\overrightarrow{IC} = \vec{0}$$
  *(Điểm $I$ tồn tại duy nhất và không phụ thuộc vào $M$).*
- Chèn điểm $I$ vào vế phải của giả thiết:
  $$\overrightarrow{MN} = 2(\overrightarrow{MI} + \overrightarrow{IA}) + (\overrightarrow{MI} + \overrightarrow{IB}) + 3(\overrightarrow{MI} + \overrightarrow{IC}) = 6\overrightarrow{MI} + (2\overrightarrow{IA} + \overrightarrow{IB} + 3\overrightarrow{IC}) = 6\overrightarrow{MI}$$
  Do $\overrightarrow{MN} = 6\overrightarrow{MI}$ nên $M, I, N$ luôn thẳng hàng, tức đường thẳng $MN$ luôn đi qua điểm cố định $I$.
- Để tìm giao điểm $D$ của $AI$ với $BC$, lấy điểm $D' \in BC$ sao cho $\overrightarrow{D'B} + 3\overrightarrow{D'C} = \vec{0}$. Khi đó $\overrightarrow{IB} + 3\overrightarrow{IC} = 4\overrightarrow{ID'}$, thay vào hệ thức của $I$ ta được:
  $$2\overrightarrow{IA} + 4\overrightarrow{ID'} = \vec{0} \Leftrightarrow \overrightarrow{IA} = -2\overrightarrow{ID'}$$
  Suy ra $A, I, D'$ thẳng hàng, hay $D' \equiv D$.
- Từ $\overrightarrow{DB} + 3\overrightarrow{DC} = \vec{0} \Leftrightarrow \overrightarrow{DB} = -3\overrightarrow{DC}$, suy ra $D$ nằm giữa $B$ và $C$ với $DB = 3\cdot DC$.
- Do đó $BD = \dfrac{3}{4}BC = \dfrac{3}{4} \cdot 12 = 9$.
- **Đáp số:** `9` *(Bẫy: đảo ngược tỉ số từ $\overrightarrow{DB} + 3\overrightarrow{DC} = \vec{0}$ thành $BD = \dfrac{1}{4}BC = 3$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 09 – Dạng 02: Cùng phương, Thẳng hàng & Điểm cố định (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân tích đúng hai vectơ về cùng bộ gốc AB, AC trước khi lập tỉ số không, có đặt đúng dấu của tham số khi điểm nằm ngoài đoạn thẳng không, hay ở Câu 4 có đảo ngược tỉ số BD và DC từ DB + 3DC = 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán chứng minh 3 điểm thẳng hàng mới (có điểm chia tỉ lệ trên cạnh tam giác) để tôi tự luyện.
```
