# 🔹 Bài 06 – Dạng 02: Diện tích tam giác & Bán kính $r, R$

> **Mục tiêu:** Sử dụng linh hoạt $5$ công thức tính diện tích tam giác (đặc biệt công thức $S = \frac{1}{2}ab\sin C$ và công thức Heron), tính nhanh bán kính nội tiếp $r$, ngoại tiếp $R$ và giải các bài toán phân chia diện tích.

---

## 1. Bộ 5 công thức Diện tích tam giác (cần thuộc lòng)
Cho tam giác $ABC$ với $BC = a, AC = b, AB = c$, nửa chu vi $p = \dfrac{a + b + c}{2}$, bán kính ngoại tiếp $R$ và bán kính nội tiếp $r$:
1. $S = \dfrac{1}{2} a h_a = \dfrac{1}{2} b h_b = \dfrac{1}{2} c h_c$ *(Biết đáy và đường cao)*
2. $S = \dfrac{1}{2} ab\sin C = \dfrac{1}{2} bc\sin A = \dfrac{1}{2} ca\sin B$ *(Biết 2 cạnh và góc xen giữa)*
3. $S = \dfrac{abc}{4R}$ *(Liên hệ với bán kính ngoại tiếp $R$)*
4. $S = p \cdot r$ *(Liên hệ với nửa chu vi $p$ và bán kính nội tiếp $r$)*
5. **Công thức Heron:** $S = \sqrt{p(p - a)(p - b)(p - c)}$ *(Biết 3 cạnh)*

**Quy trình giải ngược tìm $r, R, h_a$:** Tính $S$ trước bằng công thức phù hợp (thường là Công thức 2 hoặc Công thức 5), sau đó suy ngược lại $r = \dfrac{S}{p}$, $R = \dfrac{abc}{4S}$, hoặc $h_a = \dfrac{2S}{a}$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm $p$ là chu vi thay vì nửa chu vi ($p = \dfrac{a+b+c}{2}$):** Thay thẳng $a + b + c$ vào công thức Heron hoặc $S = pr$ khiến kết quả sai hoàn toàn.
2. **Nhầm lẫn giữa $r$ (nội tiếp: $r = \dfrac{S}{p}$) và $R$ (ngoại tiếp: $R = \dfrac{abc}{4S}$):** Hoặc quên hệ số $4$ ở mẫu trong $\dfrac{abc}{4S}$.
3. **Quên chia $2$ trong công thức $S = \dfrac{1}{2}ab\sin C$:** Nhất là khi giải nhanh trắc nghiệm.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho tam giác $ABC$ có $AB = 6$, $AC = 10$ và $\widehat{A} = 30^\circ$. Tính diện tích tam giác $ABC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức $S = \dfrac{1}{2} AB \cdot AC \cdot \sin A$:
  $$S = \frac{1}{2} \cdot 6 \cdot 10 \cdot \sin 30^\circ = 30 \cdot \frac{1}{2} = 15$$
- **Đáp số:** `15` *(Bẫy: quên nhân $\dfrac{1}{2}$ sẽ ra `30`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nửa chu vi $p$ & bán kính $r$)
Cho tam giác $ABC$ có độ dài ba cạnh $a = 13$, $b = 14$, $c = 15$. Tính bán kính đường tròn **nội tiếp** $r$ của tam giác $ABC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tính **nửa chu vi** $p$:
  $$p = \frac{13 + 14 + 15}{2} = \frac{42}{2} = 21$$
- Áp dụng công thức Heron tính diện tích $S$:
  $$S = \sqrt{21(21 - 13)(21 - 14)(21 - 15)} = \sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$$
  *(Mẹo nhẩm căn không cần nhân to: $21 \cdot 8 \cdot 7 \cdot 6 = (3\cdot 7)\cdot 8 \cdot 7 \cdot (2\cdot 3) = 3^2 \cdot 7^2 \cdot 16 \Rightarrow \sqrt{\dots} = 3\cdot 7\cdot 4 = 84$).*
- Từ $S = p \cdot r$, suy ra bán kính đường tròn nội tiếp:
  $$r = \frac{S}{p} = \frac{84}{21} = 4$$
- **Đáp số:** `4` *(Bẫy: lấy nhầm chu vi $42$ thay cho nửa chu vi $21$ sẽ tính sai ra `2` hoặc hỏng công thức Heron).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chia tứ giác tính diện tích đất)
Một mảnh đất hình tứ giác $ABCD$ có kích thước các cạnh và góc đo được như sau: $\widehat{BAD} = 90^\circ$, $AB = 6\text{ m}$, $AD = 8\text{ m}$, $BC = 10\text{ m}$ và $CD = 12\text{ m}$. Tính tổng diện tích mảnh đất $ABCD$ (đơn vị: $\text{m}^2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Nối đường chéo $BD$, chia tứ giác $ABCD$ thành hai tam giác $ABD$ và $BCD$:
  + Vì $\triangle ABD$ vuông tại $A$ nên:
    $$S_{\triangle ABD} = \frac{1}{2} \cdot AB \cdot AD = \frac{1}{2} \cdot 6 \cdot 8 = 24\text{ (m}^2\text{)}$$
    và theo định lí Pythagore: $BD = \sqrt{6^2 + 8^2} = 10\text{ m}$.
  + Tam giác $BCD$ có ba cạnh $BD = 10\text{ m}$, $BC = 10\text{ m}$, $CD = 12\text{ m}$, nên có nửa chu vi $p = \dfrac{10 + 10 + 12}{2} = 16\text{ m}$.
    Áp dụng công thức Heron:
    $$S_{\triangle BCD} = \sqrt{16(16 - 10)(16 - 10)(16 - 12)} = \sqrt{16 \cdot 6 \cdot 6 \cdot 4} = 4 \cdot 6 \cdot 2 = 48\text{ (m}^2\text{)}$$
- Tổng diện tích mảnh đất là $S_{ABCD} = 24 + 48 = 72\text{ m}^2$.
- **Đáp số:** `72`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dùng diện tích tính đường phân giác)
Cho tam giác $ABC$ có $AB = 10$, $AC = 15$ và $\widehat{BAC} = 120^\circ$. Gọi $AD$ là đường phân giác trong của góc $A$ ($D \in BC$). Tính độ dài đoạn thẳng $AD$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $AD$ là đường phân giác trong của $\widehat{BAC} = 120^\circ$ nên $\widehat{BAD} = \widehat{CAD} = 60^\circ$.
- Sử dụng tính chất cộng diện tích $S_{\triangle ABC} = S_{\triangle ABD} + S_{\triangle ACD}$:
  $$\frac{1}{2} AB \cdot AC \cdot \sin 120^\circ = \frac{1}{2} AB \cdot AD \cdot \sin 60^\circ + \frac{1}{2} AC \cdot AD \cdot \sin 60^\circ$$
- Vì $\sin 120^\circ = \sin 60^\circ = \dfrac{\sqrt{3}}{2}$, ta chia cả hai vế cho $\dfrac{1}{2}\sin 60^\circ$:
  $$AB \cdot AC = (AB + AC) \cdot AD \Rightarrow 10 \cdot 15 = (10 + 15) \cdot AD \Leftrightarrow 150 = 25 \cdot AD \Leftrightarrow AD = 6$$
- **Đáp số:** `6` *(Mẹo hay: tổng quát với $\widehat{A} = 120^\circ$ thì độ dài phân giác luôn là $AD = \dfrac{AB\cdot AC}{AB + AC}$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 06 – Dạng 02: Diện tích tam giác & Bán kính r, R (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên chia đôi chu vi để lấy nửa chu vi p không, có nhầm r = S/p với R = abc/(4S) không, hay có biết tách mảnh đất/diện tích thành hai tam giác chung đỉnh không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính đường cao h_a hoặc bán kính ngoại tiếp R từ 3 cạnh tam giác để tôi luyện tiếp.
```
