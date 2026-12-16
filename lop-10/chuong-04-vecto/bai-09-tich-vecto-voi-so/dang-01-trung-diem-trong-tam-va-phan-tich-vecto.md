# 🔹 Bài 09 – Dạng 01: Trung điểm, Trọng tâm & Phân tích vectơ

> **Mục tiêu:** Sử dụng thành thạo công thức trung điểm, trọng tâm với điểm bất kỳ, tính đúng độ dài $|k\vec{a}|$ và biểu thị chuẩn một vectơ theo hai vectơ không cùng phương.

---

## 1. Hệ thức cốt lõi & Quy trình phân tích vectơ (3 bước)
- **Định nghĩa độ dài & hướng của $k\vec{a}$:**
  + $|k\vec{a}| = |k|\cdot |\vec{a}|$ *(lưu ý có dấu giá trị tuyệt đối $|k|$ khi $k < 0$!)*.
  + $k > 0$: cùng hướng với $\vec{a}$; $\quad k < 0$: ngược hướng với $\vec{a}$.
- **Công thức trung điểm & trọng tâm (với mọi điểm $M$ bất kỳ):**
  + $I$ là trung điểm $AB \Leftrightarrow \overrightarrow{MA} + \overrightarrow{MB} = 2\overrightarrow{MI}$.
  + $G$ là trọng tâm $\triangle ABC \Leftrightarrow \overrightarrow{MA} + \overrightarrow{MB} + \overrightarrow{MC} = 3\overrightarrow{MG}$.
- **Quy trình phân tích vectơ $\overrightarrow{XY}$ theo hai vectơ gốc $\overrightarrow{AB}$ và $\overrightarrow{AD}$ (hoặc $\overrightarrow{AC}$):**
  1. **Chèn điểm gốc $A$** vào $\overrightarrow{XY}$ (dùng quy tắc hiệu $\overrightarrow{XY} = \overrightarrow{AY} - \overrightarrow{AX}$, hoặc quy tắc 3 điểm).
  2. Thay thế các điểm trung gian (trung điểm, trọng tâm, điểm chia tỉ lệ đoạn thẳng) về đúng hai vectơ gốc.
  3. Gom hệ số của từng vectơ gốc; nhớ rằng sự biểu thị $\vec{x} = m\vec{u} + n\vec{v}$ là **duy nhất** khi $\vec{u}, \vec{v}$ không cùng phương.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên hệ số $2$ hoặc $3$ trong công thức trung điểm, trọng tâm:** Viết nhầm $\overrightarrow{AB} + \overrightarrow{AC} = \overrightarrow{AM}$ thay vì **$2\overrightarrow{AM}$**, hoặc $\overrightarrow{MA} + \overrightarrow{MB} + \overrightarrow{MC} = \overrightarrow{MG}$ thay vì **$3\overrightarrow{MG}$**.
2. **Đảo nhầm trọng số khi chia đoạn thẳng theo tỉ lệ:** Ví dụ $M$ thuộc đoạn $BC$ sao cho $BM = 2MC$, nhiều bạn viết nhầm $\overrightarrow{AM} = \dfrac{2}{3}\overrightarrow{AB} + \dfrac{1}{3}\overrightarrow{AC}$ (sai! Vì $M$ gần $C$ hơn nên hệ số của $\overrightarrow{AC}$ phải lớn hơn: $\overrightarrow{AM} = \dfrac{1}{3}\overrightarrow{AB} + \dfrac{2}{3}\overrightarrow{AC}$).
3. **Quên dấu trị tuyệt đối ở $|k\vec{a}| = |k|\cdot|\vec{a}|$:** Khi $k = -3$ lại trả lời độ dài bằng $-3|\vec{a}|$ (độ dài luôn không âm!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho tam giác $ABC$ vuông tại $A$ có $AB = 6$, $AC = 8$. Gọi $M$ là trung điểm của cạnh $BC$. Tính độ dài vectơ $\vec{u} = \overrightarrow{AB} + \overrightarrow{AC}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $M$ là trung điểm $BC$ nên theo tính chất trung điểm: $\overrightarrow{AB} + \overrightarrow{AC} = 2\overrightarrow{AM}$.
- Trong tam giác $ABC$ vuông tại $A$, cạnh huyền là $BC = \sqrt{6^2 + 8^2} = 10$.
- Trung tuyến ứng với cạnh huyền bằng nửa cạnh huyền nên $AM = \dfrac{BC}{2} = 5$.
- Vậy $|\vec{u}| = |2\overrightarrow{AM}| = 2 \cdot AM = 2 \cdot 5 = 10$.
- **Đáp số:** `10` *(Bẫy: quên hệ số $2$ trước $\overrightarrow{AM}$ sẽ tính sai thành `5`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tỉ lệ chia đoạn thẳng)
Cho tam giác $ABC$. Lấy điểm $M$ thuộc cạnh $BC$ sao cho $BM = 2MC$. Khi phân tích $\overrightarrow{AM} = x\overrightarrow{AB} + y\overrightarrow{AC}$, hãy tính giá trị của biểu thức $T = 3x + 9y$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $M$ nằm trên cạnh $BC$ (giữa $B$ và $C$) và $BM = 2MC$ nên $\overrightarrow{BM} = \dfrac{2}{3}\overrightarrow{BC}$.
- Chèn điểm $A$ theo quy tắc 3 điểm và quy tắc hiệu:
  $$\overrightarrow{AM} = \overrightarrow{AB} + \overrightarrow{BM} = \overrightarrow{AB} + \frac{2}{3}\overrightarrow{BC} = \overrightarrow{AB} + \frac{2}{3}(\overrightarrow{AC} - \overrightarrow{AB}) = \frac{1}{3}\overrightarrow{AB} + \frac{2}{3}\overrightarrow{AC}$$
- Suy ra $x = \dfrac{1}{3}$ và $y = \dfrac{2}{3}$.
- Thay vào $T$: $T = 3\cdot \dfrac{1}{3} + 9\cdot \dfrac{2}{3} = 1 + 6 = 7$.
- **Đáp số:** `7` *(Bẫy: đảo nhầm thành $x = \dfrac{2}{3}, y = \dfrac{1}{3}$ sẽ tính sai thành `5`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Trọng tâm trên hình bình hành)
Cho hình bình hành $ABCD$. Gọi $M$ là trung điểm của cạnh $AB$ và $G$ là trọng tâm của tam giác $BCD$. Khi biểu diễn $\overrightarrow{MG} = a\overrightarrow{AB} + b\overrightarrow{AD}$, tính giá trị biểu thức $S = 6a + 12b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chọn gốc tại $A$ để chèn điểm: $\overrightarrow{MG} = \overrightarrow{AG} - \overrightarrow{AM}$.
- Vì $M$ là trung điểm $AB$ nên $\overrightarrow{AM} = \dfrac{1}{2}\overrightarrow{AB}$.
- Vì $G$ là trọng tâm $\triangle BCD$ nên:
  $$\overrightarrow{AG} = \frac{1}{3}(\overrightarrow{AB} + \overrightarrow{AC} + \overrightarrow{AD})$$
  Mà $ABCD$ là hình bình hành nên $\overrightarrow{AC} = \overrightarrow{AB} + \overrightarrow{AD}$. Thay vào ta được:
  $$\overrightarrow{AG} = \frac{1}{3}\left(\overrightarrow{AB} + \overrightarrow{AB} + \overrightarrow{AD} + \overrightarrow{AD}\right) = \frac{2}{3}\overrightarrow{AB} + \frac{2}{3}\overrightarrow{AD}$$
- Suy ra:
  $$\overrightarrow{MG} = \left(\frac{2}{3}\overrightarrow{AB} + \frac{2}{3}\overrightarrow{AD}\right) - \frac{1}{2}\overrightarrow{AB} = \frac{1}{6}\overrightarrow{AB} + \frac{2}{3}\overrightarrow{AD}$$
- Đối chiếu được $a = \dfrac{1}{6},\; b = \dfrac{2}{3}$, nên $S = 6\cdot \dfrac{1}{6} + 12\cdot \dfrac{2}{3} = 1 + 8 = 9$.
- **Đáp số:** `9`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xác định điểm $M$ và tính độ dài)
Cho tam giác $ABC$ vuông tại $A$ có $AB = 9$, $AC = 8$. Gọi $M$ là điểm thỏa mãn đẳng thức vectơ:
$$5\overrightarrow{MA} + 2\overrightarrow{MB} + 3\overrightarrow{MC} = \vec{0}$$
Tính độ dài đoạn thẳng $AM$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chèn điểm $A$ vào $\overrightarrow{MB}$ và $\overrightarrow{MC}$ ($\overrightarrow{MB} = \overrightarrow{MA} + \overrightarrow{AB}$, $\overrightarrow{MC} = \overrightarrow{MA} + \overrightarrow{AC}$):
  $$5\overrightarrow{MA} + 2(\overrightarrow{MA} + \overrightarrow{AB}) + 3(\overrightarrow{MA} + \overrightarrow{AC}) = \vec{0}$$
  $$\Leftrightarrow 10\overrightarrow{MA} + 2\overrightarrow{AB} + 3\overrightarrow{AC} = \vec{0} \Leftrightarrow 10\overrightarrow{AM} = 2\overrightarrow{AB} + 3\overrightarrow{AC}$$
- Vì tam giác $ABC$ vuông tại $A$ nên hai vectơ $2\overrightarrow{AB}$ và $3\overrightarrow{AC}$ có giá vuông góc với nhau! Áp dụng định lí Pythagore cho hai cạnh có độ dài $|2\overrightarrow{AB}| = 2\cdot 9 = 18$ và $|3\overrightarrow{AC}| = 3\cdot 8 = 24$:
  $$|10\overrightarrow{AM}| = |2\overrightarrow{AB} + 3\overrightarrow{AC}| = \sqrt{18^2 + 24^2} = \sqrt{324 + 576} = \sqrt{900} = 30$$
- Do đó $10\cdot AM = 30 \Leftrightarrow AM = 3$.
- **Đáp số:** `3` *(Bẫy: cộng thẳng $18 + 24 = 42$ thay vì dùng Pythagore cho hai vectơ vuông góc).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 09 – Dạng 01: Trung điểm, Trọng tâm & Phân tích vectơ (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có quên hệ số 2 (trung điểm) hoặc 3 (trọng tâm) không, có đảo nhầm tỉ lệ khi chia đoạn thẳng không, hay ở Câu 4 có quên dùng Pythagore cho hai vectơ vuông góc không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán phân tích vectơ qua trung điểm/trọng tâm mới để tôi luyện tiếp.
```
