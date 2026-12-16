# 🔹 Bài 10 (Lớp 12) – Dạng 01: Tính Phương sai ($S^2$) & Độ lệch chuẩn ($S$) của mẫu ghép nhóm

> **Mục tiêu:** Thành thạo quy trình $4$ bước tính giá trị đại diện $c_i$, số trung bình $\bar{x}$, **phương sai $S^2$** và **độ lệch chuẩn $S$** theo đúng công thức chuẩn chia cho $n$ của SGK Kết nối tri thức (cả bảng tần số lẫn bảng tỷ lệ $\%$).

---

## 1. Bảng công thức chuẩn Phương sai & Độ lệch chuẩn (SGK KNTT)

Với mẫu số liệu ghép nhóm có $k$ nhóm $[a_i; a_{i+1})$ có tần số $m_i$ ($i = 1, \dots, k$) và cỡ mẫu $n = m_1 + m_2 + \dots + m_k$:

| Đại lượng | Công thức chuẩn | Lưu ý bắt buộc |
|---|---|---|
| **Giá trị đại diện nhóm $i$** | $c_i = \dfrac{a_i + a_{i+1}}{2}$ | Là trung bình cộng $2$ đầu mút của từng nhóm. |
| **Số trung bình ($\bar{x}$)** | $\bar{x} = \dfrac{m_1 c_1 + m_2 c_2 + \dots + m_k c_k}{n}$ | Giữ đủ chữ số thập phân (hoặc phân số) để tính $S^2$ không bị sai số tích lũy! |
| **Phương sai ($S^2$)** | $$S^2 = \frac{1}{n}\sum_{i=1}^k m_i (c_i - \bar{x})^2$$ | Theo chương trình phổ thông Việt Nam (KNTT), mẫu số chia cho **$n$** (không chia $n - 1$). |
| **Độ lệch chuẩn ($S$)** | **$S = \sqrt{S^2}$** | $S$ có **cùng đơn vị đo** với số liệu gốc, còn $S^2$ có đơn vị bình phương. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn giữa Phương sai ($S^2$) và Độ lệch chuẩn ($S$):** Đề hỏi *"Tính độ lệch chuẩn"* lại dừng ở $S^2 = 81$, quên lấy căn bậc hai $S = 9$!
2. **Chia nhầm cho $n - 1$** (theo thói quen phần mềm thống kê đại học) hoặc quên nhân với tần số $m_i$ ở từng bình phương $(c_i - \bar{x})^2$.
3. **Làm tròn quá sớm số trung bình $\bar{x}$:** Ví dụ $\bar{x} = 10{,}59$ mà làm tròn thành $10{,}6$ rồi mới tính $S^2$ sẽ làm sai lệch kết quả $S$ ở hàng phần trăm!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính $S$ có giá trị nguyên đẹp)
Khảo sát số điểm đạt được của $20$ người chơi trong một trò chơi thu được bảng phân bố ghép nhóm sau:

| Nhóm điểm | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ |
|---|---|---|---|---|
| **Số người** | $2$ | $6$ | $8$ | $4$ |

Tính **độ lệch chuẩn** $S$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giá trị đại diện của $4$ nhóm lần lượt là: $c_1 = 15;\; c_2 = 25;\; c_3 = 35;\; c_4 = 45$. Cỡ mẫu $n = 20$.
- Số trung bình:
  $$\bar{x} = \frac{2\cdot 15 + 6\cdot 25 + 8\cdot 35 + 4\cdot 45}{20} = \frac{30 + 150 + 280 + 180}{20} = \frac{640}{20} = 32$$
- Phương sai:
  $$S^2 = \frac{2(15 - 32)^2 + 6(25 - 32)^2 + 8(35 - 32)^2 + 4(45 - 32)^2}{20}$$
  $$= \frac{2\cdot 289 + 6\cdot 49 + 8\cdot 9 + 4\cdot 169}{20} = \frac{578 + 294 + 72 + 676}{20} = \frac{1620}{20} = 81$$
- Độ lệch chuẩn: $S = \sqrt{81} = 9$.
- **Đáp số:** `9` *(Bẫy: dừng lại ở phương sai `81`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Mẫu số liệu có giá trị thập phân)
Bảng thống kê thời gian sử dụng điện thoại trong ngày (đơn vị giờ) của $20$ học sinh:

| Thời gian (giờ) | $[2; 4)$ | $[4; 6)$ | $[6; 8)$ | $[8; 10)$ |
|---|---|---|---|---|
| **Số học sinh** | $4$ | $8$ | $6$ | $2$ |

Tính độ lệch chuẩn $S$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giá trị đại diện của các nhóm: $3;\; 5;\; 7;\; 9$. Cỡ mẫu $n = 20$.
- Số trung bình:
  $$\bar{x} = \frac{4\cdot 3 + 8\cdot 5 + 6\cdot 7 + 2\cdot 9}{20} = \frac{12 + 40 + 42 + 18}{20} = \frac{112}{20} = 5{,}6$$
- Phương sai:
  $$S^2 = \frac{4(3 - 5{,}6)^2 + 8(5 - 5{,}6)^2 + 6(7 - 5{,}6)^2 + 2(9 - 5{,}6)^2}{20}$$
  $$= \frac{4\cdot 6{,}76 + 8\cdot 0{,}36 + 6\cdot 1{,}96 + 2\cdot 11{,}56}{20} = \frac{27{,}04 + 2{,}88 + 11{,}76 + 23{,}12}{20} = \frac{64{,}8}{20} = 3{,}24$$
- Độ lệch chuẩn: $S = \sqrt{3{,}24} = 1{,}8$ (giờ).
- **Đáp số:** `1,8`

</details>

---

### 🟠 Câu 3 (Mức 3 — Luyện tập 1 SGK: Thời gian chạy $100\text{ m}$ của vận động viên)
Một vận động viên luyện tập chạy cự li $100\text{ m}$ trong $20$ lần chạy được ghi lại trong bảng sau:

| Thời gian (giây) | $[10{,}2; 10{,}4)$ | $[10{,}4; 10{,}6)$ | $[10{,}6; 10{,}8)$ | $[10{,}8; 11{,}0)$ |
|---|---|---|---|---|
| **Số lần chạy** | $3$ | $7$ | $8$ | $2$ |

Tính độ lệch chuẩn $S$ của mẫu số liệu ghép nhóm trên *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giá trị đại diện lần lượt là: $10{,}3;\; 10{,}5;\; 10{,}7;\; 10{,}9$. Cỡ mẫu $n = 20$.
- Số trung bình chính xác (không làm tròn!):
  $$\bar{x} = \frac{3\cdot 10{,}3 + 7\cdot 10{,}5 + 8\cdot 10{,}7 + 2\cdot 10{,}9}{20} = \frac{211{,}8}{20} = 10{,}59\text{ (giây)}$$
- Phương sai:
  $$S^2 = \frac{3(-0{,}29)^2 + 7(-0{,}09)^2 + 8(0{,}11)^2 + 2(0{,}31)^2}{20} = \frac{0{,}2523 + 0{,}0567 + 0{,}0968 + 0{,}1922}{20} = \frac{0{,}598}{20} = 0{,}0299$$
- Độ lệch chuẩn: $S = \sqrt{0{,}0299} \approx 0{,}1729 \approx 0{,}17$ (giây).
- **Đáp số:** `0,17`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Bảng phân bố theo tỷ lệ phần trăm $\%$)
Kết quả khảo sát chi tiêu hằng tháng (đơn vị triệu đồng) của một khu dân cư được cho dưới dạng bảng tỷ lệ phần trăm (%) như sau:

| Mức chi tiêu (triệu) | $[0; 10)$ | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ |
|---|---|---|---|---|---|
| **Tỷ lệ ($\%$)** | $10\%$ | $20\%$ | $40\%$ | $20\%$ | $10\%$ |

Tính **phương sai** $S^2$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giá trị đại diện của $5$ nhóm lần lượt là: $5;\; 15;\; 25;\; 35;\; 45$.
- Khi cho tỷ lệ phần trăm ($p_i = \frac{m_i}{n}$), ta có thể chọn đại diện $n = 100$ với tần số $10;\; 20;\; 40;\; 20;\; 10$:
  $$\bar{x} = 0{,}1\cdot 5 + 0{,}2\cdot 15 + 0{,}4\cdot 25 + 0{,}2\cdot 35 + 0{,}1\cdot 45 = 25$$
  *(Nhận xét nhanh: bảng phân bố đối xứng qua $25$ nên $\bar{x} = 25$ ngay lập tức!).*
- Phương sai:
  $$S^2 = 0{,}1(5 - 25)^2 + 0{,}2(15 - 25)^2 + 0{,}4(25 - 25)^2 + 0{,}2(35 - 25)^2 + 0{,}1(45 - 25)^2$$
  $$= 0{,}1\cdot 400 + 0{,}2\cdot 100 + 0 + 0{,}2\cdot 100 + 0{,}1\cdot 400 = 40 + 20 + 20 + 40 = 120$$
- **Đáp số:** `120`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 10 – Dạng 01: Tính Phương sai & Độ lệch chuẩn (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có tính đúng giá trị đại diện và chia cho n (thay vì n - 1) không, ở Câu 3 có giữ nguyên 10,59 không làm tròn khi tính S², và có lấy căn bậc hai khi đề hỏi Độ lệch chuẩn S không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1 và Câu 2, tại sao dù cỡ mẫu đều bằng 20 nhưng phép tính ở Câu 2 lại chính xác bằng S = 1,8 (tỉ lệ gì với độ lệch chuẩn ở Câu 1)?
```
