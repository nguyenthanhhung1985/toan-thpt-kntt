# 🔹 Bài 5 (Lớp 12) – Dạng 02: Bài toán tối ưu Kinh tế, Chi phí biên & Vận tải

> **Mục tiêu:** Hiểu ý nghĩa kinh tế của đạo hàm (**chi phí biên $C'(x)$**, **doanh thu biên $R'(x)$**), sử dụng quy tắc $R'(x) = C'(x)$ tối đa hóa lợi nhuận và giải thuần thục bài toán tối ưu tốc độ vận tải / giá cho thuê.

---

## 1. Bảng công thức Kinh tế & Vận tải chuẩn

| Khái niệm / Bài toán | Công thức chuẩn | Điều kiện tối ưu |
|---|---|---|
| **Chi phí trung bình** | $\bar{C}(x) = \dfrac{C(x)}{x}$ | Nhỏ nhất khi $\bar{C}'(x) = 0$ (cũng chính là $\bar{C}(x) = C'(x)$!). |
| **Lợi nhuận từ Doanh thu & Chi phí** | $L(x) = R(x) - C(x)$ | Đạt cực đại khi **$L'(x) = 0 \Leftrightarrow R'(x) = C'(x)$** *(Doanh thu biên = Chi phí biên)*. |
| **Tàu / Xe chạy quãng đường $S$** với vận tốc $v$ | Thời gian $t = \dfrac{S}{v}$; Tổng chi phí $T(v) = \big(a v^2 + b\big) \cdot \dfrac{S}{v}$ | Đạt nhỏ nhất khi $a v^2 = b$ (tiền nhiên liệu mỗi giờ = tiền cố định mỗi giờ!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn "Tổng chi phí $C(x)$" với "Chi phí trung bình $\bar{C}(x) = \dfrac{C(x)}{x}$":** Nếu tìm $x$ để $\bar{C}(x)$ nhỏ nhất, bắt buộc phải chia $C(x)$ cho $x$ trước rồi mới lấy đạo hàm!
2. **Ở bài toán tàu/xe chạy ở vận tốc $v$:** Đề cho chi phí nhiên liệu **theo giờ** ($0{,}2 v^2$ nghìn/giờ), nhiều bạn quên nhân với thời gian $t = \dfrac{120}{v}$ (giờ) khi tính tổng chi phí cả chuyến!
3. **Ở bài toán cho thuê căn hộ có chi phí bảo trì cho từng căn đã thuê:** Quên trừ chi phí bảo trì trên **mỗi căn có người thuê** (nhân với $50 - x$, chứ không phải nhân với $50$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chi phí trung bình nhỏ nhất)
Tổng chi phí (đơn vị triệu đồng) để sản xuất $x$ sản phẩm ($x > 0$) của một cơ sở được cho bởi hàm số $C(x) = 0{,}01 x^2 + 4x + 100$. Hỏi cơ sở cần sản xuất bao nhiêu sản phẩm để **chi phí trung bình** cho mỗi sản phẩm $\bar{C}(x) = \dfrac{C(x)}{x}$ đạt giá trị nhỏ nhất?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hàm chi phí trung bình cho mỗi sản phẩm ($x > 0$):
  $$\bar{C}(x) = \frac{0{,}01 x^2 + 4x + 100}{x} = 0{,}01 x + 4 + \frac{100}{x}$$
- Đạo hàm:
  $$\bar{C}'(x) = 0{,}01 - \frac{100}{x^2} = 0 \Leftrightarrow x^2 = \frac{100}{0{,}01} = 10\,000 \Leftrightarrow x = 100\text{ (vì } x > 0\text{)}$$
- Qua $x = 100$, $\bar{C}'(x)$ đổi dấu từ $-$ sang $+$ nên $\bar{C}(x)$ đạt GTNN tại $x = 100$ sản phẩm.
- **Đáp số:** `100`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tối đa hóa lợi nhuận qua Doanh thu biên & Chi phí biên)
Một doanh nghiệp bán $x$ tấn sản phẩm ($x \ge 0$) với tổng doanh thu $R(x) = 50x - 0{,}1x^2$ và tổng chi phí $C(x) = 0{,}15x^2 + 10x + 200$ (đơn vị triệu đồng). Hỏi sản lượng $x$ bằng bao nhiêu tấn để lợi nhuận thu được là **lớn nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Thiết lập hàm lợi nhuận $L(x) = R(x) - C(x)$:
  $$L(x) = (50x - 0{,}1x^2) - (0{,}15x^2 + 10x + 200) = -0{,}25x^2 + 40x - 200$$
- Tính đạo hàm (hoặc đặt $R'(x) = C'(x)$):
  $$L'(x) = -0{,}5x + 40 = 0 \Leftrightarrow x = 80\text{ (tấn)}$$
- Vì hệ số $a = -0{,}25 < 0$, lợi nhuận đạt cực đại tại $x = 80$ tấn.
- **Đáp số:** `80`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tối ưu tốc độ tàu thủy giảm chi phí cả chuyến)
Một chiếc tàu thủy chạy trên đoạn sông dài $120\text{ km}$ (nước đứng yên) với vận tốc không đổi $v$ ($\text{km/h}$, $v > 0$). Chi phí nhiên liệu tiêu tốn cho tàu là $0{,}2 v^2$ (nghìn đồng/giờ), còn chi phí cố định trả cho thủy thủ đoàn và khấu hao máy là $500$ nghìn đồng/giờ. Hỏi tàu nên chạy với vận tốc $v$ bằng bao nhiêu $\text{km/h}$ để **tổng chi phí cho chuyến đi $120\text{ km}$ là nhỏ nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Thời gian tàu chạy hết $120\text{ km}$ là $t = \dfrac{120}{v}$ (giờ).
- Chi phí cho mỗi giờ vận hành là $0{,}2 v^2 + 500$ (nghìn đồng/giờ).
- Tổng chi phí cả chuyến đi (nghìn đồng) là:
  $$T(v) = \left(0{,}2 v^2 + 500\right) \cdot \frac{120}{v} = 120 \left(0{,}2 v + \frac{500}{v}\right),\quad v > 0$$
- Đạo hàm theo $v$:
  $$T'(v) = 120 \left(0{,}2 - \frac{500}{v^2}\right) = 0 \Leftrightarrow v^2 = \frac{500}{0{,}2} = 2500 \Leftrightarrow v = 50\text{ (km/h)}$$
- Qua $v = 50$, $T'(v)$ đổi dấu từ $-$ sang $+$ nên chi phí thấp nhất đạt tại $v = 50\text{ km/h}$.
- **Đáp số:** `50`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tối ưu giá thuê căn hộ kèm chi phí bảo trì)
Một công ty bất động sản có $50$ căn hộ cho thuê. Nếu giá thuê mỗi căn là $4$ triệu đồng/tháng thì cả $50$ căn đều có người thuê. Biết rằng cứ tăng giá thuê mỗi căn thêm $200\,000$ đồng/tháng thì có thêm $1$ căn bị bỏ trống. Ngoài ra, mỗi căn hộ **có người thuê** đều phát sinh chi phí bảo trì $400\,000$ đồng/tháng (căn trống không tốn bảo trì). Hỏi công ty nên đặt giá thuê mới là bao nhiêu **triệu đồng/tháng** để **lợi nhuận ròng hằng tháng lớn nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $x$ là số lần tăng giá $0{,}2$ triệu đồng ($0 \le x \le 50$). Khi đó:
  + Số căn cho thuê được: $50 - x$.
  + Giá thuê mỗi căn: $4 + 0{,}2x$ (triệu đồng).
  + Tiền lãi thu được trên mỗi căn sau khi trừ $0{,}4$ triệu bảo trì: $(4 + 0{,}2x) - 0{,}4 = 3{,}6 + 0{,}2x$ (triệu đồng).
- Tổng lợi nhuận ròng hằng tháng (triệu đồng) là:
  $$L(x) = (50 - x)(3{,}6 + 0{,}2x) = -0{,}2x^2 + 6{,}4x + 180,\quad x \in [0; 50]$$
- Đạo hàm: $L'(x) = -0{,}4x + 6{,}4 = 0 \Leftrightarrow x = 16 \in [0; 50]$.
- Do $L'(x)$ đổi dấu từ $+$ sang $-$ qua $16$, lợi nhuận lớn nhất khi tăng giá $16$ lần.
- **Giá thuê mới** cần đặt là: $4 + 0{,}2 \cdot 16 = 4 + 3{,}2 = 7{,}2$ (triệu đồng/tháng).
- **Đáp số:** `7,2` *(Bẫy: quên trừ $0{,}4$ bảo trì ra `7`, hoặc điền nhầm số lần tăng `16`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 5 – Dạng 02: Tối ưu Kinh tế & Vận tải (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có nhân chi phí theo giờ với thời gian 120/v không, và ở Câu 4 có trừ chi phí bảo trì 0,4 triệu trên đúng số căn đã cho thuê (50 - x) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, tổng chi phí nhỏ nhất cho chuyến đi 120 km khi chạy ở tốc độ tối ưu 50 km/h là bao nhiêu nghìn đồng?
```
