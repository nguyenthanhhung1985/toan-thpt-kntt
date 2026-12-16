# 🔹 Bài 13 (Lớp 12) – Dạng 04: Ứng dụng thực tế — Cổng Parabol, Hoa văn & Thùng tròn xoay (`Bài 4.18, 4.19` SGK)

> **Mục tiêu:** Gắn hệ trục tọa độ $Oxy$ hợp lý vào các vật thể/kiến trúc thực tế có đường cong parabol (`Bài 4.18, 4.19` SGK) để tính diện tích mặt cổng, chi phí lát gạch hoa văn, thể tích chiếc bát và **thể tích thùng rượu vang gỗ sồi**.

---

## 1. Bảng mô hình hóa Tọa độ hóa vật thể thực tế

| Mô hình thực tế (SGK KNTT) | Cách chọn hệ trục & Lập phương trình Parabol | Công thức cần nhớ |
|---|---|---|
| **Cổng chào Parabol** rộng $2a$, cao $h$ (`Bài 4.18`) | Chọn đỉnh tại $(0; h)$ hoặc $(0; 0)$: $y = h - \dfrac{h}{a^2}x^2$ ($x \in [-a; a]$) | $S_{\text{cổng}} = \displaystyle\int_{-a}^a y\,dx = \mathbf{\dfrac{4}{3} a \cdot h} = \dfrac{2}{3} (\text{rộng} \times \text{cao})$! |
| **Bồn hoa hai nhánh Parabol** trong sân vuông | Đưa $2$ parabol đối xứng qua $Ox$ hoặc $Oy$ | $S_{\text{sân còn lại}} = S_{\text{hình vuông}} - S_{\text{bồn hoa}}$. |
| **Chiếc bát / Thùng rượu vang** tròn xoay (`Bài 4.19`) | Trục $Ox$ dọc theo trục đối xứng của bát/thùng; quay đường sinh $y = f(x)$ quanh $Ox$ | $V = \pi\displaystyle\int_a^b [f(x)]^2\,dx$ (chú ý đổi **$1\text{ dm}^3 = 1\text{ lít}$**!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm đường kính với bán kính (chiều rộng cổng $4\text{ m}$ thì $x \in [-2; 2]$ chứ không phải $[-4; 4]$!):** Phải chia đôi bề rộng khi chọn trục đối xứng là trục tung $Oy$.
2. **Đọc nhầm đề hỏi "diện tích bồn hoa" hay "diện tích phần sân còn lại bên ngoài bồn hoa"!**
3. **Ở bài toán thể tích thùng rượu / chiếc bát:** Quên nhân $\pi$ hoặc quên đổi đơn vị $\text{cm}^3 \leftrightarrow \text{dm}^3\text{ (lít)}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Làm kính cổng chào hình Parabol — Bài 4.18 SGK)
Một chiếc cổng chào có dạng hình parabol chiều cao $4\text{ m}$ và chiều rộng chân cổng là $4\text{ m}$ (trên hệ trục $Oxy$ có phương trình $y = 4 - x^2$ với $x \in [-2; 2]$). Người ta lắp kính cường lực kín toàn bộ diện tích mặt cổng với chi phí $1{,}5$ triệu đồng/$\text{m}^2$. Tính tổng số tiền làm kính cho cổng chào (đơn vị triệu đồng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính diện tích mặt cổng parabol trên $[-2; 2]$:
  $$S = \int_{-2}^2 (4 - x^2)\,dx = 2\left.\left(4x - \frac{x^3}{3}\right)\right|_0^2 = 2\left(8 - \frac{8}{3}\right) = \frac{32}{3}\text{ (m}^2)$$
- Tổng chi phí làm kính là:
  $$\text{Tiền} = \frac{32}{3} \cdot 1{,}5 = \frac{32}{3} \cdot \frac{3}{2} = 16\text{ (triệu đồng)}$$
- **Đáp số:** `16`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Diện tích lát gạch ngoài bồn hoa Parabol)
Một khoảng sân hình vuông $ABCD$ cạnh $6\text{ m}$ (chọn gốc tọa độ $O$ tại tâm hình vuông, $x \in [-3; 3],\; y \in [-3; 3]$). Ở giữa sân người ta làm một bồn hoa giới hạn bởi hai đường parabol $y = 3 - \dfrac{1}{3}x^2$ và $y = \dfrac{1}{3}x^2 - 3$. Phần sân còn lại xung quanh bồn hoa được lát gạch chống trượt. Tính diện tích phần sân cần lát gạch (đơn vị $\text{m}^2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giải phương trình hoành độ giao điểm của hai parabol:
  $$3 - \frac{1}{3}x^2 = \frac{1}{3}x^2 - 3 \Leftrightarrow \frac{2}{3}x^2 = 6 \Leftrightarrow x^2 = 9 \Leftrightarrow x = \pm 3$$
- Diện tích bồn hoa nằm giữa hai parabol trên $[-3; 3]$ là:
  $$S_{\text{bồn hoa}} = \int_{-3}^3 \left[\left(3 - \frac{1}{3}x^2\right) - \left(\frac{1}{3}x^2 - 3\right)\right]\,dx = 2\int_0^3 \left(6 - \frac{2}{3}x^2\right)\,dx$$
  $$= 2\left.\left(6x - \frac{2}{9}x^3\right)\right|_0^3 = 2\left(18 - \frac{2}{9}\cdot 27\right) = 2(18 - 6) = 24\text{ (m}^2)$$
- Diện tích cả sân hình vuông là $S_{\text{sân}} = 6 \cdot 6 = 36\text{ (m}^2)$.
- Vậy diện tích phần sân lát gạch (bên ngoài bồn hoa) là:
  $$S_{\text{gạch}} = 36 - 24 = 12\text{ (m}^2)$$
- **Đáp số:** `12` *(Bẫy: dừng lại ở diện tích bồn hoa `24`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Thể tích lòng chiếc bát Parabol — Bài 4.19 SGK)
Một chiếc bát đựng nước có lòng bát được tạo thành bằng cách quay đường cong parabol $y = \sqrt{x}$ ($0 \le x \le 8$, đơn vị $\text{cm}$) quanh trục $Ox$ (tức chiều sâu lòng bát là $8\text{ cm}$). Biết thể tích nước tối đa mà chiếc bát chứa được khi đổ đầy ngang miệng bát viết được dưới dạng $k\pi$ ($\text{cm}^3$). Tìm giá trị $k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khi quay đường cong $y = \sqrt{x}$ trên đoạn $[0; 8]$ quanh trục $Ox$, thể tích khối tròn xoay là:
  $$V = \pi \int_0^8 \left(\sqrt{x}\right)^2\,dx = \pi \int_0^8 x\,dx = \pi \left.\frac{x^2}{2}\right|_0^8 = \pi \cdot \frac{64}{2} = 32\pi\text{ (cm}^3)$$
- Suy ra $k = 32$.
- **Đáp số:** `32`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thể tích thùng đựng rượu vang bằng gỗ sồi)
Một thùng đựng rượu vang bằng gỗ sồi có chiều dài dọc theo trục đối xứng $Ox$ là $10\text{ dm}$ ($x \in [-5; 5]$), được tạo thành khi quay cung parabol $y = 3 - \dfrac{1}{25}x^2$ (đơn vị $\text{dm}$, bán kính ở chính giữa thùng là $3\text{ dm}$ và thu nhỏ về hai đáy bán kính $2\text{ dm}$) quanh trục $Ox$. Tính thể tích tối đa của thùng rượu vang đó *(làm tròn kết quả đến hàng đơn vị lít, biết $1\text{ dm}^3 = 1\text{ lít}$)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Thể tích thùng rượu vang tạo thành khi quay $y = 3 - \dfrac{1}{25}x^2$ ($x \in [-5; 5]$) quanh $Ox$ là:
  $$V = \pi \int_{-5}^5 \left(3 - \frac{1}{25}x^2\right)^2\,dx = 2\pi \int_0^5 \left(9 - \frac{6}{25}x^2 + \frac{1}{625}x^4\right)\,dx$$
- Tính tích phân từng hạng tử:
  $$V = 2\pi \left.\left(9x - \frac{2}{25}x^3 + \frac{1}{3125}x^5\right)\right|_0^5 = 2\pi \left(9\cdot 5 - \frac{2}{25}\cdot 125 + \frac{3125}{3125}\right)$$
  $$= 2\pi (45 - 10 + 1) = 72\pi\text{ (dm}^3)$$
- Đổi ra lít và làm tròn đến hàng đơn vị: $72\pi \approx 226{,}19 \approx 226$ (lít).
- **Đáp số:** `226`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 13 – Dạng 04: Thực tế Ứng dụng Tích phân (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có trừ từ diện tích hình vuông để ra phần sân còn lại không, và ở Câu 4 có khai triển đúng bình phương (3 - x²/25)² rồi nhân π không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu ở Câu 1 người ta muốn làm thêm một cánh cửa hình chữ nhật cao 3 m đặt lọt vào chính giữa lòng cổng parabol y = 4 - x² (hai góc trên chạm vào đường parabol) thì chiều rộng tối đa của cánh cửa chữ nhật đó bằng bao nhiêu mét?
```
