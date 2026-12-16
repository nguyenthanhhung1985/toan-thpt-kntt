# 🔹 Bài 07 – Dạng 01: Vectơ cùng phương, cùng hướng & Hai vectơ bằng nhau

> **Mục tiêu:** Phân biệt chính xác khái niệm giá, độ dài, cùng phương, cùng hướng/ngược hướng và hai vectơ bằng nhau; đếm đúng số vectơ trên đa giác và biết dựng điểm thỏa mãn hai vectơ bằng nhau.

---

## 1. Quy trình nhận diện & kiểm tra chuẩn (3 bước)
- **Bước 1 (Phân biệt "Đoạn thẳng" với "Vectơ"):**
  + Với $n$ điểm phân biệt, mỗi cặp điểm $(A, B)$ tạo ra **$1$ đoạn thẳng** nhưng tạo ra **$2$ vectơ khác $\vec{0}$** là $\overrightarrow{AB}$ và $\overrightarrow{BA}$ (nên có $n(n - 1)$ vectơ khác $\vec{0}$).
  + Độ dài vectơ là độ dài đoạn thẳng: $|\overrightarrow{AB}| = AB$ (không phụ thuộc hướng).
- **Bước 2 (Xét cùng phương $\rightarrow$ cùng hướng / ngược hướng):**
  + Hai vectơ **cùng phương** khi giá của chúng **song song hoặc trùng nhau**. *(Ứng dụng: $3$ điểm $A, B, C$ thẳng hàng $\Leftrightarrow \overrightarrow{AB}$ và $\overrightarrow{AC}$ cùng phương).*
  + Chỉ xét cùng hướng hay ngược hướng **sau khi** biết hai vectơ đã cùng phương.
- **Bước 3 (Kiểm tra hai vectơ bằng nhau $\vec{a} = \vec{b}$):** Phải thỏa mãn **đồng thời $2$ điều kiện**:
  1. **Cùng hướng** (chứ không chỉ cùng phương!).
  2. **Cùng độ dài** ($|\vec{a}| = |\vec{b}|$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm hai cạnh đối của hình bình hành $ABCD$ thành $\overrightarrow{AB} = \overrightarrow{CD}$:** Hai vectơ này cùng độ dài nhưng **ngược hướng**! Phải viết đúng chiều là **$\overrightarrow{AB} = \overrightarrow{DC}$**.
2. **Quên trường hợp đặc biệt của vectơ-không ($\vec{0}$):** Vectơ-không cùng phương và **cùng hướng với mọi vectơ**. Do đó khẳng định *"Nếu $\vec{a}$ và $\vec{b}$ cùng hướng với $\vec{c}$ thì $\vec{a}$ và $\vec{b}$ cùng hướng"* là **SAI** nếu thiếu điều kiện $\vec{c} \ne \vec{0}$.
3. **Đếm sót vectơ đi qua tâm trên lục giác đều (hoặc đếm nhầm cả vectơ ngược hướng):** Ví dụ trên lục giác đều $ABCDEF$ tâm $O$, vectơ bằng $\overrightarrow{OB}$ ngoài các cạnh ngoài $\overrightarrow{FA}, \overrightarrow{DC}$ còn có đường chéo nối tâm $\overrightarrow{EO}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho $5$ điểm phân biệt $A, B, C, D, E$ trên mặt phẳng. Hỏi có tất cả bao nhiêu vectơ **khác vectơ-không** có điểm đầu và điểm cuối là hai trong $5$ điểm đã cho?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Để lập một vectơ khác vectơ-không $\overrightarrow{XY}$, ta chọn:
  + Điểm đầu $X$: có $5$ cách chọn.
  + Điểm cuối $Y$ (khác $X$ để khác vectơ-không): có $4$ cách chọn.
- Theo quy tắc nhân, số vectơ lập được là $5 \cdot 4 = 20$.
- **Đáp số:** `20` *(Bẫy: đếm nhầm số đoạn thẳng $\dfrac{5\cdot 4}{2} = 10$, hoặc đếm cả $5$ vectơ-không $\overrightarrow{AA},\dots,\overrightarrow{EE}$ ra `25`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hình bình hành & vectơ-không)
Cho hình bình hành $ABCD$ tâm $O$ (các cạnh không bằng nhau và góc không vuông). Xét $4$ khẳng định sau:
(1) $\overrightarrow{AB} = \overrightarrow{CD}$
(2) $|\overrightarrow{AD}| = |\overrightarrow{CB}|$
(3) Hai vectơ $\overrightarrow{OA}$ và $\overrightarrow{OC}$ cùng phương nhưng ngược hướng.
(4) Nếu hai vectơ $\vec{a}$ và $\vec{b}$ cùng hướng với vectơ $\vec{c}$ thì $\vec{a}$ và $\vec{b}$ chắc chắn cùng hướng với nhau.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Trong hình bình hành $ABCD$, $\overrightarrow{AB}$ và $\overrightarrow{CD}$ ngược hướng nên $\overrightarrow{AB} \ne \overrightarrow{CD}$ ($\overrightarrow{AB} = \overrightarrow{DC}$ mới đúng) $\rightarrow$ **Sai**.
- (2) $|\overrightarrow{AD}| = AD$ và $|\overrightarrow{CB}| = CB$. Vì $AD = CB$ nên $|\overrightarrow{AD}| = |\overrightarrow{CB}|$ $\rightarrow$ **Đúng**.
- (3) Vì $O$ là trung điểm $AC$ nên $\overrightarrow{OA}$ và $\overrightarrow{OC}$ có chung giá là đường thẳng $AC$ (cùng phương) và đi về hai phía ngược nhau $\rightarrow$ **Đúng**.
- (4) Nếu $\vec{c} = \vec{0}$ thì mọi vectơ $\vec{a}, \vec{b}$ bất kỳ đều cùng hướng với $\vec{c}$, nhưng $\vec{a}$ và $\vec{b}$ không nhất thiết cùng hướng với nhau (tính chất bắc cầu chỉ đúng khi $\vec{c} \ne \vec{0}$) $\rightarrow$ **Sai**.
- Có $2$ khẳng định đúng là (2) và (3).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Biển báo lục giác đều)
Một tấm biển kỹ thuật có dạng hình lục giác đều $ABCDEF$ tâm $O$. Xét tất cả các vectơ khác vectơ-không có điểm đầu và điểm cuối lấy từ $7$ điểm $\{A, B, C, D, E, F, O\}$. Hỏi có bao nhiêu vectơ **khác $\overrightarrow{OB}$** và **bằng** vectơ $\overrightarrow{OB}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Trong hình lục giác đều $ABCDEF$ tâm $O$, các tam giác $OAB, OBC, OCD, ODE, OEF, OFA$ đều là các tam giác đều có cạnh bằng nhau.
- Các vectơ có cùng hướng và cùng độ dài với $\overrightarrow{OB}$ (khác chính $\overrightarrow{OB}$) gồm:
  1. $\overrightarrow{FA}$ (nằm trên cạnh $FA$ song song cùng chiều với $OB$, $FA = OB$).
  2. $\overrightarrow{DC}$ (nằm trên cạnh $DC$ song song cùng chiều với $OB$, $DC = OB$).
  3. $\overrightarrow{EO}$ (vì $E, O, B$ thẳng hàng theo thứ tự đó, $EO = OB$ và cùng hướng).
- Vậy có $3$ vectơ thỏa mãn yêu cầu.
- **Đáp số:** `3` *(Bẫy: quên mất vectơ $\overrightarrow{EO}$ đi qua tâm $O$ nên đếm thiếu còn `2`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dựng điểm & Định lí Cosin)
Cho tam giác $ABC$ có $AB = 7$, $AC = 8$ và $\widehat{BAC} = 60^\circ$. Gọi $M$ là điểm trên mặt phẳng thỏa mãn $\overrightarrow{BM} = \overrightarrow{AC}$. Tính độ dài vectơ $\overrightarrow{AM}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $\overrightarrow{BM} = \overrightarrow{AC}$ (và $A, B, C$ không thẳng hàng) nên tứ giác **$ABMC$** là hình bình hành (chú ý thứ tự đỉnh: $BM \parallel AC$ và cùng hướng từ $B \rightarrow M$ như từ $A \rightarrow C$).
- Do $AB \parallel CM$ và $BM \parallel AC$ nên $\widehat{ABM}$ và $\widehat{BAC}$ là hai góc trong cùng phía bù nhau:
  $$\widehat{ABM} = 180^\circ - \widehat{BAC} = 180^\circ - 60^\circ = 120^\circ$$
- Xét $\triangle ABM$ có $AB = 7$, $BM = AC = 8$ và $\widehat{ABM} = 120^\circ$. Áp dụng Định lí Cosin:
  $$AM^2 = AB^2 + BM^2 - 2\cdot AB\cdot BM\cdot \cos 120^\circ = 7^2 + 8^2 - 2\cdot 7\cdot 8\cdot \left(-\frac{1}{2}\right) = 49 + 64 + 56 = 169$$
- Suy ra $|\overrightarrow{AM}| = AM = \sqrt{169} = 13$.
- **Đáp số:** `13` *(Bẫy: dựng nhầm thứ tự đỉnh hình bình hành $ABCM$ hoặc lấy nhầm góc $\widehat{ABM} = 60^\circ$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 07 – Dạng 01: Vectơ cùng phương, cùng hướng & Hai vectơ bằng nhau (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhầm độ dài với hướng của vectơ không, có quên trường hợp c = 0 trong tính chất bắc cầu không, có đọc ngược chiều hai cạnh đối hình bình hành không, hay ở Câu 4 có dựng sai vị trí điểm M từ đẳng thức BM = AC không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đếm vectơ bằng nhau trên lục giác đều hoặc hình bình hành mới để tôi luyện tiếp.
```
