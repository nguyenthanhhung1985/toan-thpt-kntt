# 🔹 Bài 05 – Dạng 01: Dấu của GTLG, Góc tù & Quan hệ góc bù nhau

> **Mục tiêu:** Xác định chính xác dấu của $\sin\alpha, \cos\alpha, \tan\alpha, \cot\alpha$ trên nửa đường tròn đơn vị ($0^\circ \le \alpha \le 180^\circ$), thuộc lòng quan hệ hai góc bù nhau và vận dụng tìm góc tù.

---

## 1. Quy trình nhớ nhanh & tính chuẩn (3 bước)
- **Bước 1 (Gắn tọa độ lên nửa đường tròn đơn vị):** Với mỗi góc $\alpha$ ($0^\circ \le \alpha \le 180^\circ$), gọi $M(x_0; y_0)$ là điểm biểu diễn trên nửa đường tròn đơn vị ($y_0 \ge 0$):
  + $\cos\alpha = x_0$, $\quad \sin\alpha = y_0$
  + $\tan\alpha = \dfrac{y_0}{x_0}$ ($\alpha \ne 90^\circ$), $\quad \cot\alpha = \dfrac{x_0}{y_0}$ ($0^\circ < \alpha < 180^\circ$).
- **Bước 2 (Xét dấu theo góc nhọn / góc tù):**
  + Góc nhọn ($0^\circ < \alpha < 90^\circ$): cả $4$ giá trị $\sin, \cos, \tan, \cot$ đều **dương ($> 0$)**.
  + Góc tù ($90^\circ < \alpha < 180^\circ$): **CHỈ $\sin\alpha > 0$**; còn lại $\cos\alpha < 0$, $\tan\alpha < 0$, $\cot\alpha < 0$.
- **Bước 3 (Áp dụng công thức hai góc bù nhau & phụ nhau):**
  + **Bù nhau ($\alpha$ và $180^\circ - \alpha$):** chỉ $\sin$ giữ nguyên dấu, ba giá trị còn lại **đổi dấu**:
    $$\sin(180^\circ - \alpha) = \sin\alpha;\quad \cos(180^\circ - \alpha) = -\cos\alpha;\quad \tan(180^\circ - \alpha) = -\tan\alpha;\quad \cot(180^\circ - \alpha) = -\cot\alpha$$
  + **Phụ nhau ($\alpha$ và $90^\circ - \alpha$):** chéo hàm ($\sin(90^\circ - \alpha) = \cos\alpha$, $\cos(90^\circ - \alpha) = \sin\alpha$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu âm của $\cos, \tan, \cot$ khi gặp góc tù:** Ví dụ nhớ $\cos 60^\circ = \dfrac{1}{2}$ nên viết nhầm $\cos 120^\circ = \dfrac{1}{2}$ (đúng phải là $-\dfrac{1}{2}$).
2. **Đặt nhầm máy tính sang chế độ Radian (`R`) thay vì Độ (`D`):** Dẫn tới bấm $\sin 150^\circ$ ra kết quả hoàn toàn sai lệch.
3. **Nhầm công thức bình phương tổng các góc bù nhau:** Tuy $\cos(180^\circ - \alpha) = -\cos\alpha$ nhưng khi **bình phương** lên thì $\cos^2(180^\circ - \alpha) = \cos^2\alpha$ (không triệt tiêu dấu trừ!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Tính giá trị của biểu thức $A = \sin 150^\circ + \cos 120^\circ - \tan 135^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức hai góc bù nhau:
  + $\sin 150^\circ = \sin(180^\circ - 30^\circ) = \sin 30^\circ = \dfrac{1}{2}$.
  + $\cos 120^\circ = \cos(180^\circ - 60^\circ) = -\cos 60^\circ = -\dfrac{1}{2}$.
  + $\tan 135^\circ = \tan(180^\circ - 45^\circ) = -\tan 45^\circ = -1$.
- Thay vào biểu thức $A$:
  $$A = \frac{1}{2} + \left(-\frac{1}{2}\right) - (-1) = 1$$
- **Đáp số:** `1` *(Bẫy: quên dấu `-` ở $\cos 120^\circ$ hoặc ở $-(-1)$ sẽ ra sai thành `2` hoặc `-1`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy xét dấu góc tù)
Cho góc $\alpha$ thỏa mãn $90^\circ < \alpha < 180^\circ$. Xét $4$ khẳng định sau:
(1) $\sin\alpha > 0$
(2) $\cos\alpha \cdot \tan\alpha > 0$
(3) $\sin(180^\circ - \alpha) + \cos(180^\circ - \alpha) = \sin\alpha + \cos\alpha$
(4) Trong tam giác $ABC$ bất kỳ, ta luôn có $\cos(A + B) = -\cos C$.
Hỏi có bao nhiêu khẳng định **đúng** trong $4$ khẳng định trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) Với $90^\circ < \alpha < 180^\circ$ thì tung độ $y_0 > 0 \Rightarrow \sin\alpha > 0$: **Đúng**.
- (2) Vì $90^\circ < \alpha < 180^\circ$ nên $\cos\alpha < 0$ và $\tan\alpha < 0$; tích hai số âm là một số dương (hoặc rút gọn $\cos\alpha \cdot \tan\alpha = \sin\alpha > 0$): **Đúng**.
- (3) $\sin(180^\circ - \alpha) + \cos(180^\circ - \alpha) = \sin\alpha - \cos\alpha \ne \sin\alpha + \cos\alpha$ (vì $\cos\alpha < 0 \ne 0$): **Sai**.
- (4) Trong tam giác $ABC$ có $A + B + C = 180^\circ \Rightarrow A + B = 180^\circ - C \Rightarrow \cos(A + B) = \cos(180^\circ - C) = -\cos C$: **Đúng**.
- Có $3$ khẳng định đúng: (1), (2), (4).
- **Đáp số:** `3` *(Bẫy: ở (2) thấy $\cos\alpha$ và $\tan\alpha$ đều âm nên tưởng nhầm tích âm).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Rút gọn chuỗi đối xứng)
Trong bài toán tính hệ số quét góc của một cánh tay robot xoay từ $10^\circ$ đến $170^\circ$, kỹ sư cần tính giá trị tổng bình phương:
$$S = \cos^2 10^\circ + \cos^2 20^\circ + \cos^2 30^\circ + \dots + \cos^2 170^\circ$$
*(Gồm $17$ số hạng ứng với các góc là bội của $10^\circ$ từ $10^\circ$ đến $170^\circ$)*. Tính giá trị của $S$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tách tổng $S$ thành $3$ phần:
  + **Phần 1 ($10^\circ$ đến $80^\circ$):** Nhóm thành $4$ cặp góc phụ nhau có tổng bằng $90^\circ$:
    $$(\cos^2 10^\circ + \cos^2 80^\circ) + (\cos^2 20^\circ + \cos^2 70^\circ) + (\cos^2 30^\circ + \cos^2 60^\circ) + (\cos^2 40^\circ + \cos^2 50^\circ)$$
    Vì $\cos(90^\circ - \alpha) = \sin\alpha$ nên mỗi cặp $\cos^2\alpha + \cos^2(90^\circ - \alpha) = \cos^2\alpha + \sin^2\alpha = 1$. Do đó Phần 1 $= 4 \cdot 1 = 4$.
  + **Phần 2 (Số hạng ở giữa):** $\cos^2 90^\circ = 0^2 = 0$.
  + **Phần 3 ($100^\circ$ đến $170^\circ$):** Vì $\cos(180^\circ - \alpha) = -\cos\alpha$ nên $\cos^2(180^\circ - \alpha) = \cos^2\alpha$. Do đó tổng từ $100^\circ$ đến $170^\circ$ bằng đúng tổng từ $10^\circ$ đến $80^\circ$, tức là cũng bằng $4$.
- Cộng lại: $S = 4 + 0 + 4 = 8$.
- **Đáp số:** `8` *(Bẫy: tưởng $\cos(180^\circ - \alpha) = -\cos\alpha$ làm cả tổng triệt tiêu về `0`, quên dấu bình phương).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Nửa đường tròn đơn vị)
Cho điểm $M(x_0; y_0)$ nằm trên nửa đường tròn đơn vị tạo với tia $Ox$ góc $\alpha = \widehat{xOM}$ ($0^\circ < \alpha < 180^\circ$). Biết rằng $3x_0^2 - y_0^2 = 0$ và $x_0 < 0$. Tìm số đo góc $\alpha$ (tính theo đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $M(x_0; y_0)$ nằm trên nửa đường tròn đơn vị tâm $O$, bán kính $R = 1$ nên:
  $$x_0^2 + y_0^2 = 1 \quad \text{và} \quad y_0 > 0$$
- Kết hợp với giả thiết $3x_0^2 - y_0^2 = 0 \Leftrightarrow y_0^2 = 3x_0^2$, thay vào phương trình đường tròn:
  $$x_0^2 + 3x_0^2 = 1 \Leftrightarrow 4x_0^2 = 1 \Leftrightarrow x_0 = \pm\frac{1}{2}$$
- Vì $x_0 < 0$ nên $x_0 = -\dfrac{1}{2}$. Theo định nghĩa giá trị lượng giác trên nửa đường tròn đơn vị, ta có:
  $$\cos\alpha = x_0 = -\frac{1}{2} \quad (0^\circ < \alpha < 180^\circ) \Rightarrow \alpha = 120^\circ$$
- **Đáp số:** `120` *(Bẫy: quên điều kiện $x_0 < 0$ sẽ lấy nhầm góc nhọn $\alpha = 60^\circ$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 05 – Dạng 01: Dấu GTLG, Góc tù & Quan hệ góc bù nhau (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay xem tôi có nhớ nhầm dấu của cos, tan, cot khi góc là góc tù (90° < α < 180°) không, có áp dụng nhầm dấu của góc bù nhau không, hay có quên điều kiện x_0^2 + y_0^2 = 1 trên nửa đường tròn đơn vị không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính tổng các GTLG góc bù nhau hoặc tìm góc tù mới để tôi luyện tiếp.
```
