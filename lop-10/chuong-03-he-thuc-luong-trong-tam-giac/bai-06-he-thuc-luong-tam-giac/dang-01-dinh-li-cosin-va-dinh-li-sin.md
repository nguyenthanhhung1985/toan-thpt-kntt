# 🔹 Bài 06 – Dạng 01: Định lí Cosin & Định lí Sin

> **Mục tiêu:** Lựa chọn đúng định lí (Cosin hay Sin) tùy theo dữ kiện cạnh–góc của tam giác $ABC$, tính chính xác cạnh, góc tù, bán kính đường tròn ngoại tiếp $R$ và độ dài đường trung tuyến.

---

## 1. Quy trình chọn định lí & tính chuẩn (3 bước)
Cho tam giác $ABC$ có độ dài các cạnh $BC = a$, $AC = b$, $AB = c$ và bán kính đường tròn ngoại tiếp $R$:
- **Bước 1 (Chọn đúng định lí theo dữ kiện đề bài):**
  + **Dùng Định lí Cosin** khi biết **(2 cạnh + 1 góc xen giữa)** để tìm cạnh thứ ba, hoặc biết **(3 cạnh)** để tìm góc:
    $$a^2 = b^2 + c^2 - 2bc\cos A \quad \Longrightarrow \quad \cos A = \frac{b^2 + c^2 - a^2}{2bc}$$
    *(Tương tự cho $b^2$ và $c^2$).*
  + **Dùng Định lí Sin** khi biết **(1 cạnh + góc đối diện)** và muốn tìm cạnh còn lại, góc còn lại, hoặc **bán kính đường tròn ngoại tiếp $R$**:
    $$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R$$
- **Bước 2 (Xử lý góc chưa cho trực tiếp):** Nếu đề cho $2$ góc, luôn tính góc thứ ba bằng $180^\circ - (\text{tổng hai góc kia})$ trước khi ghép cặp vào Định lí Sin.
- **Bước 3 (Kiểm tra tính chất góc tù và kết luận):**
  + Nếu $\cos A < 0 \Rightarrow \widehat{A}$ là **góc tù** ($90^\circ < A < 180^\circ$).
  + Khi tìm góc qua $\sin A$, luôn có thể tồn tại $2$ góc (nhọn và tù bù nhau) $\rightarrow$ phải kiểm tra điều kiện góc tù/tổng ba góc để loại nghiệm.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu trừ ở $\cos$ của góc tù:** Ví dụ khi $\widehat{A} = 120^\circ$ thì $\cos 120^\circ = -\dfrac{1}{2}$, dẫn tới $a^2 = b^2 + c^2 + bc$ (nhiều bạn quên đổi dấu trừ trước $2bc\cos A$ thành dấu cộng!).
2. **Quên số $2$ trong công thức $\dfrac{a}{\sin A} = 2R$:** Tính ra đường kính $2R$ rồi ghi nhầm thành bán kính $R$.
3. **Lấy nhầm góc không đối diện với cạnh khi áp dụng Định lí Sin:** Ví dụ biết cạnh $BC$ và góc $B, C$ thì phải tìm $\widehat{A} = 180^\circ - \widehat{B} - \widehat{C}$ rồi mới lấy $\dfrac{BC}{\sin A} = 2R$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho tam giác $ABC$ có $AB = 5$, $AC = 8$ và góc $\widehat{A} = 60^\circ$. Tính độ dài cạnh $BC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng Định lí Cosin cho tam giác $ABC$ tại góc $\widehat{A}$:
  $$BC^2 = AB^2 + AC^2 - 2\cdot AB\cdot AC\cdot \cos A$$
  $$BC^2 = 5^2 + 8^2 - 2\cdot 5\cdot 8\cdot \cos 60^\circ = 25 + 64 - 80\cdot \frac{1}{2} = 49$$
- Suy ra $BC = \sqrt{49} = 7$.
- **Đáp số:** `7`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc tù)
Cho tam giác $ABC$ có độ dài ba cạnh $a = 7$, $b = 8$, $c = 13$. Tính số đo góc $\widehat{C}$ (tính theo đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng hệ quả Định lí Cosin để tính $\cos C$:
  $$\cos C = \frac{a^2 + b^2 - c^2}{2ab} = \frac{7^2 + 8^2 - 13^2}{2\cdot 7\cdot 8} = \frac{49 + 64 - 169}{112} = \frac{-56}{112} = -\frac{1}{2}$$
- Vì $\cos C = -\dfrac{1}{2} < 0$ (và $0^\circ < C < 180^\circ$) nên $C = 120^\circ$.
- **Đáp số:** `120` *(Bẫy: quên dấu âm ở $-56$ sẽ ra $\cos C = \dfrac{1}{2}$ và kết luận nhầm thành `60`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tìm bán kính $R$)
Một khung giàn thép hình tam giác $ABC$ có cạnh đáy $BC = 12\text{ m}$ và hai góc ở đáy đo được là $\widehat{B} = 45^\circ$, $\widehat{C} = 105^\circ$. Tính bán kính $R$ của đường tròn ngoại tiếp tam giác $ABC$ (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính góc đối diện cạnh $BC$ trong tam giác $ABC$:
  $$\widehat{A} = 180^\circ - (\widehat{B} + \widehat{C}) = 180^\circ - (45^\circ + 105^\circ) = 30^\circ$$
- Áp dụng Định lí Sin:
  $$\frac{BC}{\sin A} = 2R \Leftrightarrow 2R = \frac{12}{\sin 30^\circ} = \frac{12}{1/2} = 24 \Rightarrow R = 12\text{ (m)}$$
- **Đáp số:** `12` *(Bẫy: quên chia $2$ ở bước $2R = 24$ sẽ kết luận nhầm thành `24`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tính trung tuyến bằng Định lí Cosin 2 lần)
Cho tam giác $ABC$ có $AB = 9$, $AC = 7$ và $BC = 14$. Gọi $M$ là trung điểm của cạnh $BC$. Tính độ dài đường trung tuyến $AM$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1:** Áp dụng hệ quả Định lí Cosin trong $\triangle ABC$ để tính $\cos B$:
  $$\cos B = \frac{AB^2 + BC^2 - AC^2}{2\cdot AB\cdot BC} = \frac{9^2 + 14^2 - 7^2}{2\cdot 9\cdot 14} = \frac{81 + 196 - 49}{252} = \frac{228}{252} = \frac{19}{21}$$
- **Bước 2:** Vì $M$ là trung điểm $BC$ nên $BM = \dfrac{14}{2} = 7$. Áp dụng Định lí Cosin trong $\triangle ABM$:
  $$AM^2 = AB^2 + BM^2 - 2\cdot AB\cdot BM\cdot \cos B = 9^2 + 7^2 - 2\cdot 9\cdot 7\cdot \frac{19}{21} = 81 + 49 - 114 = 16$$
- Suy ra $AM = 4$.
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 06 – Dạng 01: Định lí Cosin & Định lí Sin (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có chọn đúng định lí chưa, có quên đổi dấu khi cos của góc tù bị âm không, có quên chia 2 trong công thức a / sin A = 2R không, hay có tính nhầm độ dài trung tuyến AM không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán Định lí Sin có 2 trường hợp góc hoặc tìm bán kính R để tôi luyện tiếp.
```
