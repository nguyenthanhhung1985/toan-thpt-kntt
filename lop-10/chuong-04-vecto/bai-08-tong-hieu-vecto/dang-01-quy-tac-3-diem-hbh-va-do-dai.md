# 🔹 Bài 08 – Dạng 01: Quy tắc 3 điểm, Hình bình hành & Độ dài tổng/hiệu

> **Mục tiêu:** Thành thạo các phép biến đổi tổng – hiệu vectơ (quy tắc 3 điểm, quy tắc hình bình hành, quy tắc hiệu, tính chất trung điểm – trọng tâm) và tính chính xác độ dài $|\vec{a} \pm \vec{b}|$, đặc biệt trong bài toán hợp lực.

---

## 1. Bộ quy tắc vàng cần nhớ & Quy trình tính độ dài
- **Quy tắc 3 điểm (nối đuôi):** $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$.
- **Quy tắc hình bình hành:** Nếu $ABCD$ là hình bình hành thì $\overrightarrow{AB} + \overrightarrow{AD} = \overrightarrow{AC}$.
- **Quy tắc vectơ đối:** $-\overrightarrow{AB} = \overrightarrow{BA}$ và $\vec{a} + (-\vec{a}) = \vec{0}$.
- **Quy tắc hiệu (chung gốc — nhớ mẹo "Đuôi trừ Đầu"):** $\overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}$.
- **Tính chất đặc biệt:**
  + $I$ là trung điểm $AB \Leftrightarrow \overrightarrow{IA} + \overrightarrow{IB} = \vec{0}$.
  + $G$ là trọng tâm $\triangle ABC \Leftrightarrow \overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$.
- **Quy trình tính độ dài $|\vec{u}|$:**
  1. **Không bao giờ** tách thẳng $|\vec{a} + \vec{b}|$ thành $|\vec{a}| + |\vec{b}|$!
  2. Hãy **thu gọn** biểu thức trong dấu `|...|` thành **1 vectơ duy nhất** (bằng quy tắc 3 điểm, đổi dấu trừ thành cộng vectơ đối, hoặc vẽ hình bình hành).
  3. Dùng định lí Pythagore hoặc Định lí Cosin để tính độ dài đoạn thẳng đại diện cho vectơ kết quả đó.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cộng thẳng độ dài $|\vec{a} + \vec{b}| = |\vec{a}| + |\vec{b}|$:** Đẳng thức này chỉ đúng khi hai vectơ **cùng hướng**; nói chung $|\vec{a} + \vec{b}| \le |\vec{a}| + |\vec{b}|$.
2. **Viết ngược chiều quy tắc hiệu:** Viết nhầm $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{BC}$ (đúng phải là **$\overrightarrow{CB}$**, đi từ điểm cuối của vectơ bị trừ sang điểm cuối hay nhớ **gốc $A$: $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{CB}$**).
3. **Nhầm góc trong hình bình hành hợp lực:** Khi hai lực $\vec{F}_1 = \overrightarrow{OA}$ và $\vec{F}_2 = \overrightarrow{OB}$ tạo với nhau góc $\alpha$, thì góc tại đỉnh $A$ trong $\triangle OAC$ (để dùng Định lí Cosin tìm $OC$) là góc kề bù **$180^\circ - \alpha$**, không phải $\alpha$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho hình chữ nhật $ABCD$ có $AB = 6$, $AD = 8$. Tính độ dài của vectơ $\vec{u} = \overrightarrow{AB} + \overrightarrow{BC} - \overrightarrow{DC}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Thu gọn biểu thức vectơ $\vec{u}$ bằng quy tắc 3 điểm và vectơ đối ($-\overrightarrow{DC} = \overrightarrow{CD}$):
  $$\vec{u} = (\overrightarrow{AB} + \overrightarrow{BC}) + \overrightarrow{CD} = \overrightarrow{AC} + \overrightarrow{CD} = \overrightarrow{AD}$$
- Do đó $|\vec{u}| = |\overrightarrow{AD}| = AD = 8$.
- **Đáp số:** `8`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy độ dài & quy tắc hiệu)
Cho tam giác $ABC$ đều cạnh bằng $5$. Gọi $I$ là trung điểm $BC$ và $G$ là trọng tâm $\triangle ABC$. Xét $4$ khẳng định sau:
(1) $|\overrightarrow{AB} + \overrightarrow{BC}| = 5$
(2) $|\overrightarrow{AB} + \overrightarrow{AC}| = |\overrightarrow{AB}| + |\overrightarrow{AC}| = 10$
(3) $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{BC}$
(4) $\overrightarrow{IB} + \overrightarrow{IC} + \overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$, nên $|\overrightarrow{AB} + \overrightarrow{BC}| = AC = 5$ $\rightarrow$ **Đúng**.
- (2) Hai vectơ $\overrightarrow{AB}$ và $\overrightarrow{AC}$ tạo với nhau góc $60^\circ$ (không cùng hướng), nên theo quy tắc hình bình hành, $|\overrightarrow{AB} + \overrightarrow{AC}| = 5\sqrt{3} \ne 10$ $\rightarrow$ **Sai**.
- (3) Theo quy tắc hiệu: $\overrightarrow{AB} - \overrightarrow{AC} = \overrightarrow{CB} \ne \overrightarrow{BC}$ $\rightarrow$ **Sai**.
- (4) Vì $I$ là trung điểm $BC$ nên $\overrightarrow{IB} + \overrightarrow{IC} = \vec{0}$; vì $G$ là trọng tâm $\triangle ABC$ nên $\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}$. Tổng hai vectơ-không vẫn là $\vec{0}$ $\rightarrow$ **Đúng**.
- Có $2$ khẳng định đúng là (1) và (4).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Bài toán hợp lực Vật lí)
Một vật chịu tác dụng đồng thời của hai lực $\vec{F}_1$ và $\vec{F}_2$ có cùng điểm đặt $O$, với độ lớn lần lượt là $|\vec{F}_1| = 30\text{ N}$ và $|\vec{F}_2| = 50\text{ N}$. Biết góc giữa hai vectơ lực $\vec{F}_1$ và $\vec{F}_2$ bằng $60^\circ$. Tính độ lớn của hợp lực $\vec{F} = \vec{F}_1 + \vec{F}_2$ (đơn vị: Newton).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Đặt $\overrightarrow{OA} = \vec{F}_1$ ($OA = 30$), $\overrightarrow{OB} = \vec{F}_2$ ($OB = 50$) với $\widehat{AOB} = 60^\circ$.
- Dựng hình bình hành $OACB$. Theo quy tắc hình bình hành, ta có:
  $$\vec{F} = \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OC} \Rightarrow |\vec{F}| = OC$$
- Trong hình bình hành $OACB$, ta có $AC = OB = 50$, và hai góc $\widehat{OAC}$ với $\widehat{AOB}$ trong cùng phía bù nhau nên:
  $$\widehat{OAC} = 180^\circ - 60^\circ = 120^\circ$$
- Áp dụng Định lí Cosin cho $\triangle OAC$:
  $$OC^2 = OA^2 + AC^2 - 2\cdot OA\cdot AC\cdot \cos 120^\circ = 30^2 + 50^2 - 2\cdot 30\cdot 50\cdot \left(-\frac{1}{2}\right) = 900 + 2500 + 1500 = 4900$$
- Suy ra $|\vec{F}| = OC = \sqrt{4900} = 70\text{ N}$.
- **Đáp số:** `70` *(Bẫy: dùng nhầm góc $60^\circ$ thay cho $120^\circ$ trong $\triangle OAC$ sẽ tính ra $\sqrt{1900}$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Triệt tiêu điểm $M$ bất kỳ)
Cho hình chữ nhật $ABCD$ có $AB = 5$, $AD = 12$. Với một điểm $M$ bất kỳ trên mặt phẳng, xét vectơ:
$$\vec{w} = \overrightarrow{MA} + \overrightarrow{MC} - \overrightarrow{MB} - \overrightarrow{MD} + \overrightarrow{AB} - \overrightarrow{CB}$$
Tính độ dài vectơ $\vec{w}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Nhóm các cặp có cùng điểm đầu $M$ để dùng quy tắc hiệu:
  $$\vec{w} = (\overrightarrow{MA} - \overrightarrow{MB}) + (\overrightarrow{MC} - \overrightarrow{MD}) + (\overrightarrow{AB} - \overrightarrow{CB})$$
  $$= \overrightarrow{BA} + \overrightarrow{DC} + (\overrightarrow{AB} + \overrightarrow{BC})$$
- Vì $ABCD$ là hình chữ nhật nên $\overrightarrow{DC} = \overrightarrow{AB}$, suy ra $\overrightarrow{BA} + \overrightarrow{DC} = \overrightarrow{BA} + \overrightarrow{AB} = \vec{0}$ (điểm $M$ bị triệt tiêu hoàn toàn!).
- Phần còn lại là $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$. Vậy $\vec{w} = \overrightarrow{AC}$.
- Trong hình chữ nhật $ABCD$ có $AB = 5, AD = 12$, theo định lí Pythagore:
  $$|\vec{w}| = AC = \sqrt{AB^2 + AD^2} = \sqrt{5^2 + 12^2} = \sqrt{169} = 13$$
- **Đáp số:** `13` *(Bẫy: thấy có điểm $M$ bất kỳ tưởng đề thiếu dữ kiện tọa độ $M$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 08 – Dạng 01: Quy tắc 3 điểm, Hình bình hành & Độ dài tổng/hiệu (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có cộng thẳng độ dài |a + b| = |a| + |b| không, có viết ngược quy tắc hiệu AB - AC = BC không, hay ở bài hợp lực có quên lấy góc kề bù 180° - α trong tam giác OAC không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán rút gọn biểu thức vectơ chứa điểm M bất kỳ hoặc hợp lực hai vectơ vuông góc/60° để tôi luyện tiếp.
```
