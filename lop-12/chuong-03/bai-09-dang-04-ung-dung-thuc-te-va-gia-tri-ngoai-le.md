# 🔹 Bài 9 (Lớp 12) – Dạng 04: Ứng dụng thực tế & Phát hiện giá trị ngoại lệ bằng $\Delta_Q$

> **Mục tiêu:** Vận dụng khoảng tứ phân vị $\Delta_Q$ để phân tích dữ liệu thực tế (tiền lương nhân viên), sử dụng quy tắc **$1{,}5 \Delta_Q$** để xác định ngưỡng phát hiện **giá trị ngoại lệ (outliers)**, và giải bài toán tìm tham số tần số của mẫu ghép nhóm.

---

## 1. Bảng quy tắc Phát hiện giá trị ngoại lệ bằng $\Delta_Q$

| Đại lượng | Công thức chuẩn | Ý nghĩa thực tế |
|---|---|---|
| **Ngưỡng dưới** | $L_{\text{dưới}} = Q_1 - 1{,}5 \cdot \Delta_Q$ | Giá trị thực nghiệm $x < Q_1 - 1{,}5\Delta_Q$ là **giá trị ngoại lệ thấp bất thường**. |
| **Ngưỡng trên** | $L_{\text{trên}} = Q_3 + 1{,}5 \cdot \Delta_Q$ | Giá trị thực nghiệm $x > Q_3 + 1{,}5\Delta_Q$ là **giá trị ngoại lệ cao bất thường**. |
| **Tại sao dùng $\Delta_Q$ lọc ngoại lệ?** | $Q_1, Q_3$ không bị kéo lệch bởi giá trị ngoại lệ. | Trong thống kê lương, một vài giám đốc lương rất cao làm $R$ vọt lên nhưng $\Delta_Q$ vẫn phản ánh đúng thu nhập đại đa số nhân viên! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm công thức ngưỡng ngoại lệ thành $Q_3 + 1{,}5 Q_1$ hoặc $Q_3 + \Delta_Q$:** Đúng phải là **$Q_3 + 1{,}5\Delta_Q$** (và ngưỡng dưới là **$Q_1 - 1{,}5\Delta_Q$**!).
2. **Kiểm tra thiếu ngưỡng dưới khi xét giá trị ngoại lệ:** Một số liệu cực nhỏ (nhỏ hơn $Q_1 - 1{,}5\Delta_Q$) cũng là giá trị ngoại lệ!
3. **Trong bài toán tham số tần số $a, b$:** Quên kiểm tra điều kiện $Q_1$ và $Q_3$ có thực sự rơi vào đúng hai nhóm như giả định không sau khi giải ra $a$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Khoảng tứ phân vị bảng lương nhân viên)
Bảng dưới đây thống kê mức lương hằng tháng (đơn vị triệu đồng) của $40$ nhân viên tại một doanh nghiệp:

| Mức lương (triệu đồng) | $[5; 10)$ | $[10; 15)$ | $[15; 20)$ | $[20; 25)$ | $[25; 30)$ |
|---|---|---|---|---|---|
| **Số nhân viên** | $4$ | $12$ | $14$ | $6$ | $4$ |

Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu tiền lương trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Cỡ mẫu $n = 40$. Tần số tích lũy lần lượt là $4;\; 16;\; 30;\; 36;\; 40$.
- **Tìm $Q_1$:** $\dfrac{n}{4} = 10$ thuộc nhóm $[10; 15)$ ($cf_{\text{trước}} = 4,\; n_p = 12,\; h = 5$):
  $$Q_1 = 10 + \frac{10 - 4}{12} \cdot 5 = 10 + 2{,}5 = 12{,}5$$
- **Tìm $Q_3$:** $\dfrac{3n}{4} = 30$ thuộc nhóm $[15; 20)$ ($cf_{\text{trước}} = 16,\; n_q = 14,\; h = 5$):
  $$Q_3 = 15 + \frac{30 - 16}{14} \cdot 5 = 15 + 5 = 20$$
- Khoảng tứ phân vị là $\Delta_Q = 20 - 12{,}5 = 7{,}5$ (triệu đồng).
- **Đáp số:** `7,5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm ngưỡng trên phát hiện giá trị ngoại lệ)
Thống kê mức thưởng Tết (đơn vị triệu đồng) của $40$ nhân viên tại một công ty thu được bảng sau:

| Mức thưởng (triệu) | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ | $[50; 60)$ |
|---|---|---|---|---|---|
| **Số nhân viên** | $4$ | $12$ | $14$ | $8$ | $2$ |

Theo quy tắc khoảng tứ phân vị, những nhân viên có mức thưởng lớn hơn ngưỡng $L_{\text{trên}} = Q_3 + 1{,}5\Delta_Q$ được xem là **giá trị ngoại lệ**. Tính giá trị ngưỡng $L_{\text{trên}}$ (đơn vị triệu đồng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Cỡ mẫu $n = 40$. Tần số tích lũy: $4;\; 16;\; 30;\; 38;\; 40$.
- Tính $Q_1, Q_3$:
  + $\dfrac{n}{4} = 10 \in [20; 30) \Rightarrow Q_1 = 20 + \dfrac{10 - 4}{12}\cdot 10 = 25$.
  + $\dfrac{3n}{4} = 30 \in [30; 40) \Rightarrow Q_3 = 30 + \dfrac{30 - 16}{14}\cdot 10 = 40$.
- Suy ra $\Delta_Q = Q_3 - Q_1 = 40 - 25 = 15$.
- Ngưỡng trên phát hiện giá trị ngoại lệ là:
  $$L_{\text{trên}} = Q_3 + 1{,}5\Delta_Q = 40 + 1{,}5 \cdot 15 = 40 + 22{,}5 = 62{,}5\text{ (triệu đồng)}$$
- **Đáp số:** `62,5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Đếm số giá trị ngoại lệ trong tập số liệu bổ sung)
Sử dụng bảng phân bố và quy tắc phát hiện giá trị ngoại lệ từ Câu 2 ($Q_1 = 25,\; Q_3 = 40,\; \Delta_Q = 15$). Giả sử có $4$ nhân sự mới được thống kê thêm với mức thưởng lần lượt là: $3\text{ triệu}$, $55\text{ triệu}$, $64\text{ triệu}$ và $70\text{ triệu}$. Hỏi trong $4$ mức thưởng đó có bao nhiêu **giá trị ngoại lệ**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính đầy đủ cả $2$ ngưỡng phát hiện giá trị ngoại lệ:
  + Ngưỡng dưới: $L_{\text{dưới}} = Q_1 - 1{,}5\Delta_Q = 25 - 1{,}5\cdot 15 = 25 - 22{,}5 = 2{,}5$ (triệu).
  + Ngưỡng trên: $L_{\text{trên}} = Q_3 + 1{,}5\Delta_Q = 40 + 22{,}5 = 62{,}5$ (triệu).
- Một giá trị là ngoại lệ khi nằm ngoài đoạn $[2{,}5;\; 62{,}5]$ (tức $< 2{,}5$ hoặc $> 62{,}5$). Kiểm tra từng số:
  + $3 \in [2{,}5;\; 62{,}5]$ $\rightarrow$ Không phải ngoại lệ.
  + $55 \in [2{,}5;\; 62{,}5]$ $\rightarrow$ Không phải ngoại lệ.
  + $64 > 62{,}5$ $\rightarrow$ **Giá trị ngoại lệ**.
  + $70 > 62{,}5$ $\rightarrow$ **Giá trị ngoại lệ**.
- Vậy có $2$ giá trị ngoại lệ là $64$ và $70$.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tham số tần số $a$ từ khoảng tứ phân vị $\Delta_Q$)
Cho mẫu số liệu ghép nhóm có cỡ mẫu $n = 40$ như bảng sau (trong đó $a, b$ là các số nguyên dương):

| Nhóm giá trị | $[0; 10)$ | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ |
|---|---|---|---|---|
| **Tần số** | $5$ | $a$ | $20$ | $b$ |

Biết rằng $Q_1 \in [10; 20),\; Q_3 \in [20; 30)$ và khoảng tứ phân vị của mẫu số liệu bằng $\Delta_Q = 12{,}5$. Tìm giá trị của $a$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Với $n = 40$, ta có $\dfrac{n}{4} = 10$ và $\dfrac{3n}{4} = 30$.
- Vì $Q_1 \in [10; 20)$ ($cf_{\text{trước}} = 5,\; n_p = a,\; h = 10$):
  $$Q_1 = 10 + \frac{10 - 5}{a}\cdot 10 = 10 + \frac{50}{a}$$
- Vì $Q_3 \in [20; 30)$ ($cf_{\text{trước}} = 5 + a,\; n_q = 20,\; h = 10$):
  $$Q_3 = 20 + \frac{30 - (5 + a)}{20}\cdot 10 = 20 + \frac{25 - a}{2}$$
- Theo giả thiết $\Delta_Q = Q_3 - Q_1 = 12{,}5$:
  $$\left(20 + \frac{25 - a}{2}\right) - \left(10 + \frac{50}{a}\right) = 12{,}5 \Leftrightarrow 10 + 12{,}5 - \frac{a}{2} - \frac{50}{a} = 12{,}5$$
  $$\Leftrightarrow \frac{a}{2} + \frac{50}{a} = 10 \Leftrightarrow a^2 - 20a + 100 = 0 \Leftrightarrow (a - 10)^2 = 0 \Leftrightarrow a = 10$$
- Kiểm tra lại điều kiện với $a = 10 \Rightarrow b = 40 - 5 - 10 - 20 = 5 > 0$; khi đó $cf = (5; 15; 35; 40)$ nên $10 \le 15$ ($Q_1 \in [10; 20)$) và $15 < 30 \le 35$ ($Q_3 \in [20; 30)$) đều thỏa mãn!
- **Đáp số:** `10`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 9 – Dạng 04: Thực tế & Giá trị ngoại lệ (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2, 3 tôi có dùng đúng hệ số 1,5·ΔQ và kiểm tra cả hai đầu ngưỡng dưới/trên không, và ở Câu 4 có kiểm tra lại điều kiện Q₁, Q₃ rơi đúng nhóm sau khi tìm được a = 10 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu xuất hiện thêm một nhân viên có mức thưởng 1,5 triệu đồng thì giá trị này có bị coi là giá trị ngoại lệ không và vì sao?
```
