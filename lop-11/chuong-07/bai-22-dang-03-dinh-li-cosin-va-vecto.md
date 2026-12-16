# 🔹 Bài 22 (Lớp 11) – Dạng 03: Tính góc bằng Định lí Côsin & Vectơ trong không gian

> **Mục tiêu:** Dùng thành thạo công thức tích vô hướng $\cos(a, b) = \dfrac{|\vec{u}\cdot\vec{v}|}{|\vec{u}|\cdot|\vec{v}|}$ (luôn có trị tuyệt đối!) và biết kết hợp định lí côsin khi không có góc vuông sẵn.

---

## 1. Bộ công thức chuẩn

**1. Phương pháp Vectơ (Tối ưu cho tứ diện, hình lăng trụ, hình chóp):**
Nếu $a$ có vectơ chỉ phương $\vec{u}$ và $b$ có vectơ chỉ phương $\vec{v}$ thì:
$$\cos(a, b) = |\cos(\vec{u}, \vec{v})| = \frac{|\vec{u} \cdot \vec{v}|}{|\vec{u}| \cdot |\vec{v}|}$$
- Kỹ thuật phân tích vectơ: Chọn $3$ vectơ không đồng phẳng xuất phát từ cùng một đỉnh (ví dụ $\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}$ hoặc $\overrightarrow{OA}, \overrightarrow{OB}, \overrightarrow{OC}$) rồi biểu diễn $\vec{u}, \vec{v}$ qua $3$ vectơ gốc đó.
- Nhớ tích vô hướng gốc: $\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\vec{a}, \vec{b})$.

**2. Phương pháp Định lí Côsin (Sau khi tịnh tiến về tam giác $MNP$):**
$$\cos\widehat{MPN} = \frac{PM^2 + PN^2 - MN^2}{2 \cdot PM \cdot PN} \quad \Rightarrow \quad \cos(a, b) = |\cos\widehat{MPN}|$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu giá trị tuyệt đối $|\vec{u} \cdot \vec{v}|$ ở tử số:** Khi $\vec{u}\cdot\vec{v} < 0$, góc giữa hai *vectơ* là góc tù (ví dụ $120^\circ$), nhưng góc giữa hai *đường thẳng* phải lấy trị tuyệt đối để ra $60^\circ$.
2. **Đảo nhầm điểm đầu – điểm cuối khi tính góc giữa hai vectơ xuất phát chung đỉnh:** Ví dụ góc $(\overrightarrow{AB}, \overrightarrow{BC}) = 180^\circ - \widehat{ABC}$, chứ **không phải** $\widehat{ABC}$ (vì điểm $B$ là điểm cuối của $\overrightarrow{AB}$ nhưng lại là điểm đầu của $\overrightarrow{BC}$!).
3. **Tính sai độ dài trung tuyến khi tính $|\vec{u}|$:** Với trung điểm $M$ của $BC$, nên tính $|\overrightarrow{AM}|^2 = \left(\dfrac{\overrightarrow{AB} + \overrightarrow{AC}}{2}\right)^2$ hoặc dùng đường cao tam giác đều/vuông thay vì đoán mò.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Áp dụng công thức tích vô hướng)
Cho hai đường thẳng $a$ và $b$ trong không gian có hai vectơ chỉ phương lần lượt là $\vec{u}$ và $\vec{v}$ thỏa mãn $|\vec{u}| = 2$, $|\vec{v}| = 3$ và $\vec{u}\cdot\vec{v} = -3$. Tính số đo góc (đơn vị độ) giữa hai đường thẳng $a$ và $b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức góc giữa hai đường thẳng (có dấu giá trị tuyệt đối!):
  $$\cos(a, b) = \frac{|\vec{u}\cdot\vec{v}|}{|\vec{u}|\cdot|\vec{v}|} = \frac{|-3|}{2\cdot 3} = \frac{3}{6} = \frac{1}{2}$$
- Suy ra $(a, b) = 60^\circ$.
- **Đáp số:** `60` *(Bẫy: quên trị tuyệt đối ra $\cos = -\dfrac{1}{2} \Rightarrow 120^\circ$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Lăng trụ đứng đáy tam giác đều / Kết hợp Côsin & Vectơ)
Cho hình lăng trụ đứng $ABC.A'B'C'$ có tất cả các cạnh đều bằng $a$. Gọi $M$ là trung điểm của cạnh $BC$ và $\varphi$ là góc giữa hai đường thẳng $AM$ và $A'B$. Tính giá trị biểu thức $8\cos^2\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Cách 1 (Phương pháp Vectơ):**
  + Vì lăng trụ đứng nên $AA' \perp AB$ và $AA' \perp AC \Rightarrow \overrightarrow{AA'}\cdot\overrightarrow{AB} = \overrightarrow{AA'}\cdot\overrightarrow{AC} = 0$.
  + Đáy $ABC$ là tam giác đều cạnh $a$ nên $\overrightarrow{AB}\cdot\overrightarrow{AC} = a\cdot a\cdot \cos 60^\circ = \dfrac{a^2}{2}$.
  + Ta có: $\overrightarrow{AM} = \dfrac{1}{2}\left(\overrightarrow{AB} + \overrightarrow{AC}\right)$ với $|\overrightarrow{AM}| = \dfrac{a\sqrt{3}}{2}$; và $\overrightarrow{A'B} = \overrightarrow{AB} - \overrightarrow{AA'}$ với $|\overrightarrow{A'B}| = a\sqrt{2}$.
  + Tích vô hướng:
    $$\overrightarrow{AM}\cdot\overrightarrow{A'B} = \frac{1}{2}\left(\overrightarrow{AB}^2 + \overrightarrow{AC}\cdot\overrightarrow{AB}\right) = \frac{1}{2}\left(a^2 + \frac{a^2}{2}\right) = \frac{3a^2}{4}$$
  + Suy ra $\cos\varphi = \dfrac{\frac{3a^2}{4}}{\frac{a\sqrt{3}}{2}\cdot a\sqrt{2}} = \dfrac{3}{2\sqrt{6}} = \dfrac{\sqrt{6}}{4} \Rightarrow 8\cos^2\varphi = 8\cdot \dfrac{6}{16} = 3$.
- **Cách 2 (Dùng Định lí Côsin):** Lấy $K$ là trung điểm $A'C \Rightarrow MK \parallel A'B$, $MK = \dfrac{a\sqrt{2}}{2}$, $AK = \dfrac{a\sqrt{2}}{2}$, $AM = \dfrac{a\sqrt{3}}{2} \Rightarrow \cos\widehat{AMK} = \dfrac{\sqrt{6}}{4}$.
- **Đáp số:** `3`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tứ diện đều bằng phương pháp vectơ)
Cho tứ diện đều $ABCD$ cạnh $a$. Gọi $M$ là trung điểm của cạnh $BC$ và $\varphi$ là góc giữa hai đường thẳng $AM$ và $BD$. Tính giá trị biểu thức $12\cos^2\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chọn $3$ vectơ gốc $\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}$ (độ dài đều bằng $a$ và góc giữa từng cặp đều bằng $60^\circ$, nên tích vô hướng từng cặp bằng $\dfrac{a^2}{2}$).
- Phân tích:
  + $\overrightarrow{AM} = \dfrac{1}{2}\left(\overrightarrow{AB} + \overrightarrow{AC}\right)$, có độ dài $AM = \dfrac{a\sqrt{3}}{2}$.
  + $\overrightarrow{BD} = \overrightarrow{AD} - \overrightarrow{AB}$, có độ dài $BD = a$.
- Tính tích vô hướng:
  $$\overrightarrow{AM}\cdot\overrightarrow{BD} = \frac{1}{2}\left(\overrightarrow{AB}\cdot\overrightarrow{AD} - AB^2 + \overrightarrow{AC}\cdot\overrightarrow{AD} - \overrightarrow{AC}\cdot\overrightarrow{AB}\right)$$
  $$= \frac{1}{2}\left(\frac{a^2}{2} - a^2 + \frac{a^2}{2} - \frac{a^2}{2}\right) = -\frac{a^2}{4}$$
- Do đó:
  $$\cos\varphi = \frac{\left|-\dfrac{a^2}{4}\right|}{\dfrac{a\sqrt{3}}{2}\cdot a} = \frac{1}{2\sqrt{3}} = \frac{\sqrt{3}}{6} \Rightarrow 12\cos^2\varphi = 12\cdot \frac{3}{36} = 1$$
- **Đáp số:** `1`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tứ diện có ba cạnh đôi một vuông góc)
Cho tứ diện $OABC$ có $OA, OB, OC$ đôi một vuông góc với nhau và $OA = 1,\; OB = 2,\; OC = 2$. Gọi $M$ là trung điểm của cạnh $BC$ và $\varphi$ là góc giữa hai đường thẳng $OM$ và $AB$. Tính giá trị biểu thức $5\cos^2\varphi$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $OA, OB, OC$ đôi một vuông góc nên $\overrightarrow{OA}\cdot\overrightarrow{OB} = \overrightarrow{OB}\cdot\overrightarrow{OC} = \overrightarrow{OC}\cdot\overrightarrow{OA} = 0$.
- Ta có:
  + $\overrightarrow{OM} = \dfrac{1}{2}\left(\overrightarrow{OB} + \overrightarrow{OC}\right) \Rightarrow |\overrightarrow{OM}| = \dfrac{1}{2}\sqrt{OB^2 + OC^2} = \dfrac{\sqrt{4 + 4}}{2} = \sqrt{2}$.
  + $\overrightarrow{AB} = \overrightarrow{OB} - \overrightarrow{OA} \Rightarrow |\overrightarrow{AB}| = \sqrt{OA^2 + OB^2} = \sqrt{1 + 4} = \sqrt{5}$.
- Tích vô hướng:
  $$\overrightarrow{OM}\cdot\overrightarrow{AB} = \frac{1}{2}\left(\overrightarrow{OB} + \overrightarrow{OC}\right)\cdot\left(\overrightarrow{OB} - \overrightarrow{OA}\right) = \frac{1}{2}\cdot OB^2 = \frac{4}{2} = 2$$
- Suy ra:
  $$\cos\varphi = \frac{2}{\sqrt{2}\cdot \sqrt{5}} = \frac{2}{\sqrt{10}} \Rightarrow 5\cos^2\varphi = 5\cdot \frac{4}{10} = 2$$
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 22 – Dạng 03: Định lí Côsin & Vectơ (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên dấu giá trị tuyệt đối ở công thức cos(a, b) không, và lúc phân tích vectơ theo 3 cạnh gốc có tính đúng góc giữa hai vectơ (cùng điểm đầu) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài tính cos(a, b) giữa hai đường chéo mặt bên không cắt nhau của hình hộp chữ nhật kích thước 1 × 2 × 2 để tôi luyện tiếp.
```
