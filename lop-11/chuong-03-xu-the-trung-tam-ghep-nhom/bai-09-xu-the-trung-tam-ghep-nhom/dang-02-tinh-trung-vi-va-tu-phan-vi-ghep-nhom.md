# 🔹 Bài 09 (Lớp 11) – Dạng 02: Trung vị & Tứ phân vị mẫu số liệu ghép nhóm

> **Mục tiêu:** Thành thạo bảng tần số tích lũy, nội suy chính xác $M_e = Q_2$, $Q_1$, $Q_3$ và khoảng tứ phân vị $\Delta_Q$ (kể cả sau khi hiệu chỉnh bảng số liệu rời rạc), hiểu ý nghĩa thực tế phân chia $25\% - 50\% - 75\%$ của tứ phân vị.

---

## 1. Quy trình 3 bước tính Trung vị & Tứ phân vị (chuẩn SGK Toán 11 KNTT)
Cho mẫu số liệu ghép nhóm đã sắp xếp tăng dần theo các nhóm $[a_i; a_{i+1})$ với tần số $m_i$ và cỡ mẫu $n$:
- **Bước 1 (Lập hàng tần số tích lũy $cf_i$):** Tính dồn $cf_1 = m_1$, $cf_2 = m_1 + m_2$, ..., $cf_k = n$ (quy ước $cf_0 = 0$). *(Nếu bảng ở dạng rời rạc $k_1 - k_2$, phải **hiệu chỉnh** về $[k_1 - 0{,}5;\; k_2 + 0{,}5)$ trước!)*.
- **Bước 2 (Xác định nhóm chứa $Q_1$, $M_e = Q_2$, $Q_3$):**
  + Tìm $Q_1$: chọn nhóm đầu tiên có tần số tích lũy **$cf_p \ge \dfrac{n}{4}$**.
  + Tìm $M_e = Q_2$: chọn nhóm đầu tiên có tần số tích lũy **$cf_p \ge \dfrac{n}{2}$**.
  + Tìm $Q_3$: chọn nhóm đầu tiên có tần số tích lũy **$cf_p \ge \dfrac{3n}{4}$**.
- **Bước 3 (Áp dụng công thức nội suy tương ứng cho nhóm thứ $p$: $[a_p; a_{p+1})$):**
  $$Q_1 = a_p + \frac{\dfrac{n}{4} - cf_{p-1}}{m_p} \cdot (a_{p+1} - a_p)$$
  $$M_e = Q_2 = a_p + \frac{\dfrac{n}{2} - cf_{p-1}}{m_p} \cdot (a_{p+1} - a_p)$$
  $$Q_3 = a_p + \frac{\dfrac{3n}{4} - cf_{p-1}}{m_p} \cdot (a_{p+1} - a_p)$$
  *(Chú ý: luôn lấy **$\dfrac{n}{4}, \dfrac{n}{2}, \dfrac{3n}{4}$**, và $cf_{p-1}$ là tần số tích lũy của nhóm **ngay trước** nhóm $p$)*.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên hiệu chỉnh bảng rời rạc $k_1 - k_2$ trước khi tìm $Q_1, M_e, Q_3$:** Lấy thẳng đầu mút trái $k_1$ (bị lớn hơn thực tế $0{,}5$) và độ dài $k_2 - k_1$ (bị hụt mất $1$ đơn vị!).
2. **Trừ nhầm $m_p$ hoặc $cf_p$ trên tử số thay vì $cf_{p-1}$ (tổng tần số các nhóm đứng TRƯỚC nhóm $p$):** Dẫn đến phân số bị âm hoặc lớn hơn $1$!
3. **Nhầm lẫn $\dfrac{n}{4}$ với $\dfrac{3n}{4}$ trong bài toán phân loại top $25\%$ cao nhất:** Nhóm có $25\%$ giá trị cao nhất nằm từ **$Q_3$ trở lên** (vì $75\%$ số liệu nằm dưới $Q_3$); còn $25\%$ giá trị thấp nhất nằm từ $Q_1$ trở xuống.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính Trung vị $M_e$)
Thống kê cân nặng (đơn vị: kg) của $40$ bao gạo tại một đại lý thu được bảng sau:

| Cân nặng (kg) | $[48; 49)$ | $[49; 50)$ | $[50; 51)$ | $[51; 52)$ | $[52; 53)$ |
|---|---|---|---|---|---|
| Số bao | $4$ | $10$ | $16$ | $7$ | $3$ |

Tính **trung vị ($M_e$)** của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Lập dãy tần số tích lũy: $cf_1 = 4;\; cf_2 = 14;\; cf_3 = 30;\; cf_4 = 37;\; cf_5 = 40$.
- Ta có $\dfrac{n}{2} = \dfrac{40}{2} = 20$. Nhóm đầu tiên có tần số tích lũy $\ge 20$ là nhóm thứ $3$: $[50; 51)$ (có $a_3 = 50$, độ dài $h = 1$, $m_3 = 16$ và $cf_2 = 14$).
- Áp dụng công thức tính trung vị:
  $$M_e = 50 + \frac{20 - 14}{16} \cdot 1 = 50 + \frac{6}{16} = 50{,}375$$
- **Đáp số:** `50,375`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hiệu chỉnh bảng rời rạc tính $\Delta_Q = Q_3 - Q_1$)
Thống kê số sản phẩm bán được trong ngày (đơn vị: chiếc) của $40$ cửa hàng được cho bởi bảng số liệu rời rạc sau:

| Số sản phẩm | $21 - 30$ | $31 - 40$ | $41 - 50$ | $51 - 60$ |
|---|---|---|---|---|
| Số cửa hàng | $4$ | $10$ | $20$ | $6$ |

Tính hiệu $Q_3 - Q_1$ (với $Q_1, Q_3$ lần lượt là tứ phân vị thứ nhất và thứ ba của mẫu số liệu sau khi hiệu chỉnh).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Bước 1 (Hiệu chỉnh về nửa khoảng chuẩn):**
  $$[20{,}5;\; 30{,}5), \quad [30{,}5;\; 40{,}5), \quad [40{,}5;\; 50{,}5), \quad [50{,}5;\; 60{,}5)$$
  *(Mỗi nhóm có độ dài $h = 10$).*
- **Bước 2 (Tần số tích lũy):** $cf_1 = 4;\; cf_2 = 14;\; cf_3 = 34;\; cf_4 = 40$.
- **Bước 3 (Tính $Q_1$ và $Q_3$):**
  + $\dfrac{n}{4} = 10 \Rightarrow Q_1$ thuộc nhóm $2$: $[30{,}5;\; 40{,}5)$ ($cf_1 = 4,\; m_2 = 10$):
    $$Q_1 = 30{,}5 + \frac{10 - 4}{10} \cdot 10 = 36{,}5$$
  + $\dfrac{3n}{4} = 30 \Rightarrow Q_3$ thuộc nhóm $3$: $[40{,}5;\; 50{,}5)$ ($cf_2 = 14,\; m_3 = 20$):
    $$Q_3 = 40{,}5 + \frac{30 - 14}{20} \cdot 10 = 48{,}5$$
- Vậy hiệu $Q_3 - Q_1 = 48{,}5 - 36{,}5 = 12$.
- **Đáp số:** `12` *(Bẫy: quên hiệu chỉnh, dùng $a_2 = 31, a_3 = 41, h = 9$ sẽ tính sai thành $48{,}2 - 36{,}4 = 11{,}8$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Ngưỡng thưởng cho top $25\%$ nhân viên)
Một công ty thống kê doanh số bán hàng trong tháng (đơn vị: triệu đồng) của $80$ nhân viên như sau:

| Doanh số | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ | $[50; 60)$ | $[60; 70)$ |
|---|---|---|---|---|---|
| Số nhân viên | $8$ | $18$ | $26$ | $20$ | $8$ |

Ban giám đốc quyết định trao thưởng cho **$25\%$ nhân viên có doanh số cao nhất** trong công ty. Dựa vào ước lượng tứ phân vị của mẫu số liệu ghép nhóm trên, nhân viên phải đạt doanh số từ bao nhiêu triệu đồng trở lên thì được nhận thưởng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Nhóm $25\%$ nhân viên có doanh số cao nhất tương ứng với nhóm đạt doanh số từ **tứ phân vị thứ ba ($Q_3$)** trở lên (vì $75\%$ nhân viên còn lại có doanh số thấp hơn $Q_3$).
- Lập tần số tích lũy: $cf_1 = 8;\; cf_2 = 26;\; cf_3 = 52;\; cf_4 = 72;\; cf_5 = 80$.
- Ta có $\dfrac{3n}{4} = \dfrac{3\cdot 80}{4} = 60$. Nhóm đầu tiên có tần số tích lũy $\ge 60$ là nhóm thứ $4$: $[50; 60)$ (có $a_4 = 50,\; h = 10,\; m_4 = 20,\; cf_3 = 52$).
- Tính $Q_3$:
  $$Q_3 = 50 + \frac{60 - 52}{20} \cdot 10 = 50 + 4 = 54\text{ (triệu đồng)}$$
- **Đáp số:** `54` *(Bẫy: hiểu nhầm top $25\%$ tính theo $Q_1$ thay vì $Q_3$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tần số ẩn từ $M_e$ rồi tính $Q_3 - Q_1$)
Cho bảng mẫu số liệu ghép nhóm gồm $40$ giá trị với hai tần số bị khuyết $x, y$ như sau:

| Nhóm giá trị | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ |
|---|---|---|---|---|
| Tần số | $8$ | $x$ | $y$ | $4$ |

Biết rằng **trung vị** của mẫu số liệu ghép nhóm trên bằng $M_e = 27{,}5$. Hãy tính hiệu $Q_3 - Q_1$ của mẫu số liệu đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $M_e = 27{,}5 \in [20; 30)$ nên nhóm chứa trung vị chính là nhóm thứ $2$: $[20; 30)$ (có $a_2 = 20,\; h = 10,\; cf_1 = 8,\; m_2 = x$).
- Với cỡ mẫu $n = 40 \Rightarrow \dfrac{n}{2} = 20$. Áp dụng công thức trung vị:
  $$20 + \frac{20 - 8}{x} \cdot 10 = 27{,}5 \Leftrightarrow \frac{120}{x} = 7{,}5 \Leftrightarrow x = 16$$
- Từ tổng tần số $n = 40$: $8 + 16 + y + 4 = 40 \Leftrightarrow y = 12$.
- Lập lại tần số tích lũy đầy đủ: $cf_1 = 8;\; cf_2 = 24;\; cf_3 = 36;\; cf_4 = 40$.
- Tính $Q_1$ ($\dfrac{n}{4} = 10$, thuộc nhóm $2$ $[20; 30)$):
  $$Q_1 = 20 + \frac{10 - 8}{16} \cdot 10 = 20 + 1{,}25 = 21{,}25$$
- Tính $Q_3$ ($\dfrac{3n}{4} = 30$, thuộc nhóm $3$ $[30; 40)$):
  $$Q_3 = 30 + \frac{30 - 24}{12} \cdot 10 = 30 + 5 = 35$$
- Vậy $Q_3 - Q_1 = 35 - 21{,}25 = 13{,}75$.
- **Đáp số:** `13,75`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 09 – Dạng 02: Trung vị & Tứ phân vị mẫu ghép nhóm (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có tính đúng tần số tích lũy cf_{p-1} của nhóm đứng trước không, có hiệu chỉnh bảng rời rạc k1 - k2 sang [k1 - 0,5; k2 + 0,5) trước khi áp dụng công thức Q_1, M_e, Q_3 không, hay ở Câu 3 có xác định đúng ngưỡng 25% cao nhất ứng với Q_3 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm trung vị và tứ phân vị cho bảng ghép nhóm cỡ mẫu lẻ n = 45 để tôi luyện tiếp.
```
