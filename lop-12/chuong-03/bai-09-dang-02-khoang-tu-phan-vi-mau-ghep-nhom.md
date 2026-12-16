# 🔹 Bài 9 (Lớp 12) – Dạng 02: Khoảng tứ phân vị $\Delta_Q = Q_3 - Q_1$ của mẫu ghép nhóm

> **Mục tiêu:** Thành thạo quy trình tính tứ phân vị thứ nhất $Q_1$, tứ phân vị thứ ba $Q_3$ và khoảng tứ phân vị $\Delta_Q = Q_3 - Q_1$ cho bảng tần số lẫn bảng tỷ lệ phần trăm ($\%$), cũng như bài toán tìm ngược tần số khi biết trước $Q_1$ hoặc $\Delta_Q$.

---

## 1. Bảng công thức chuẩn Tứ phân vị $Q_1, Q_3$ & Khoảng tứ phân vị $\Delta_Q$

Với cỡ mẫu $n = n_1 + n_2 + \dots + n_k$:

| Đại lượng | Cách xác định nhóm chứa & Công thức nội suy | Ý nghĩa |
|---|---|---|
| **Tứ phân vị thứ nhất $Q_1$** | Nhóm đầu tiên có tần số tích lũy **$\ge \dfrac{n}{4}$**, giả sử là $[a_p; a_{p+1})$:<br>$$Q_1 = a_p + \frac{\dfrac{n}{4} - cf_{p-1}}{n_p} \cdot (a_{p+1} - a_p)$$ | Khoảng $25\%$ số liệu nhỏ hơn $Q_1$ và $75\%$ số liệu lớn hơn $Q_1$. |
| **Tứ phân vị thứ ba $Q_3$** | Nhóm đầu tiên có tần số tích lũy **$\ge \dfrac{3n}{4}$**, giả sử là $[a_q; a_{q+1})$:<br>$$Q_3 = a_q + \frac{\dfrac{3n}{4} - cf_{q-1}}{n_q} \cdot (a_{q+1} - a_q)$$ | Khoảng $75\%$ số liệu nhỏ hơn $Q_3$ và $25\%$ số liệu lớn hơn $Q_3$. |
| **Khoảng tứ phân vị $\Delta_Q$** | **$\Delta_Q = Q_3 - Q_1$** | Đo độ phân tán của **$50\%$ số liệu chính giữa**, **KHÔNG** bị ảnh hưởng bởi giá trị ngoại lệ! |

*(Chú ý: $cf_{p-1}$ là tổng tần số của tất cả các nhóm đứng **trước** nhóm chứa tứ phân vị đang xét; nếu rơi vào ngay nhóm đầu tiên thì $cf_0 = 0$).*

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm $cf$ (tần số tích lũy) của chính nhóm đang xét thay vì nhóm đứng TRƯỚC nó:** Tử số phải là $\dfrac{n}{4} - cf_{\text{nhóm trước}}$ (nhờ vậy kết quả luôn $\ge 0$!).
2. **Quên nhân với độ dài nhóm $(a_{p+1} - a_p)$:** Công thức có $\cdot (a_{p+1} - a_p)$ ở cuối phân số; rất nhiều bạn chỉ cộng $a_p + \dfrac{\frac{n}{4} - cf}{n_p}$ khi độ dài nhóm là $5$ hoặc $10$!
3. **Khi đề cho bảng tỷ lệ phần trăm ($\%$):** Chỉ cần coi cỡ mẫu $n = 100$, khi đó $\dfrac{n}{4} = 25\%$ và $\dfrac{3n}{4} = 75\%$ rồi tính y hệt bảng tần số!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Cỡ mẫu $n = 40$)
Thống kê điểm kiểm tra (thang $50$) của $40$ học sinh thu được bảng ghép nhóm sau:

| Nhóm điểm | $[0; 10)$ | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ |
|---|---|---|---|---|---|
| **Số học sinh** | $4$ | $12$ | $14$ | $6$ | $4$ |

Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Cỡ mẫu $n = 4 + 12 + 14 + 6 + 4 = 40$. Lập cột tần số tích lũy: $4;\; 16;\; 30;\; 36;\; 40$.
- **Tìm $Q_1$:** Có $\dfrac{n}{4} = 10$. Nhóm đầu tiên có tần số tích lũy $\ge 10$ là $[10; 20)$ (tần số $12$, tần số tích lũy trước đó là $4$):
  $$Q_1 = 10 + \frac{10 - 4}{12}\cdot (20 - 10) = 10 + 5 = 15$$
- **Tìm $Q_3$:** Có $\dfrac{3n}{4} = 30$. Nhóm đầu tiên có tần số tích lũy $\ge 30$ là $[20; 30)$ (tần số $14$, tần số tích lũy trước đó là $16$):
  $$Q_3 = 20 + \frac{30 - 16}{14}\cdot (30 - 20) = 20 + 10 = 30$$
- Khoảng tứ phân vị: $\Delta_Q = Q_3 - Q_1 = 30 - 15 = 15$.
- **Đáp số:** `15`

</details>

---

### 🟡 Câu 2 (Mức 2 — Độ dài nhóm $h = 5$ và cỡ mẫu $n = 60$)
Bảng dưới đây thống kê quãng đường đi làm hằng ngày ($\text{km}$) của $60$ nhân viên một công ty:

| Quãng đường ($\text{km}$) | $[10; 15)$ | $[15; 20)$ | $[20; 25)$ | $[25; 30)$ | $[30; 35)$ |
|---|---|---|---|---|---|
| **Số nhân viên** | $7$ | $16$ | $17$ | $10$ | $10$ |

Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Cỡ mẫu $n = 60$. Tần số tích lũy lần lượt là: $7;\; 23;\; 40;\; 50;\; 60$.
- **Tìm $Q_1$:** $\dfrac{n}{4} = 15$ thuộc nhóm $[15; 20)$ ($cf_{\text{trước}} = 7,\; n_p = 16,\; h = 5$):
  $$Q_1 = 15 + \frac{15 - 7}{16} \cdot 5 = 15 + 2{,}5 = 17{,}5$$
- **Tìm $Q_3$:** $\dfrac{3n}{4} = 45$ thuộc nhóm $[25; 30)$ ($cf_{\text{trước}} = 40,\; n_q = 10,\; h = 5$):
  $$Q_3 = 25 + \frac{45 - 40}{10} \cdot 5 = 25 + 2{,}5 = 27{,}5$$
- Khoảng tứ phân vị: $\Delta_Q = 27{,}5 - 17{,}5 = 10$.
- **Đáp số:** `10` *(Bẫy: quên nhân độ dài nhóm $h = 5$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Tìm ngược tần số bị ẩn $x$ rồi tính $\Delta_Q$)
Cho mẫu số liệu ghép nhóm sau (trong đó $x$ là một số nguyên dương):

| Nhóm giá trị | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ | $[50; 60)$ |
|---|---|---|---|---|
| **Tần số** | $3$ | $x$ | $15$ | $12$ |

Biết tứ phân vị thứ nhất của mẫu số liệu trên là $Q_1 = 34$ (thuộc nhóm $[30; 40)$). Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Cỡ mẫu là $n = 3 + x + 15 + 12 = 30 + x \Rightarrow \dfrac{n}{4} = \dfrac{30 + x}{4}$.
- Vì $Q_1 = 34 \in [30; 40)$, áp dụng công thức nội suy cho nhóm $[30; 40)$:
  $$30 + \frac{\dfrac{30 + x}{4} - 3}{x} \cdot 10 = 34 \Leftrightarrow \frac{\dfrac{18 + x}{4}}{x} \cdot 10 = 4 \Leftrightarrow \frac{180 + 10x}{4x} = 4$$
  $$\Leftrightarrow 180 + 10x = 16x \Leftrightarrow 6x = 180 \Leftrightarrow x = 30$$
- Khi $x = 30$, cỡ mẫu là $n = 60$, tần số tích lũy là $3;\; 33;\; 48;\; 60$.
- **Tìm $Q_3$:** $\dfrac{3n}{4} = 45$ thuộc nhóm $[40; 50)$ ($cf_{\text{trước}} = 33,\; n_q = 15$):
  $$Q_3 = 40 + \frac{45 - 33}{15} \cdot 10 = 40 + \frac{12}{15}\cdot 10 = 40 + 8 = 48$$
- Vậy khoảng tứ phân vị là $\Delta_Q = 48 - 34 = 14$.
- **Đáp số:** `14`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Bảng tần suất theo tỷ lệ phần trăm $\%$)
Kết quả khảo sát tỷ lệ thời gian tự học mỗi ngày (đơn vị phút) của học sinh một trường THPT được thống kê dưới dạng phần trăm (%) như sau:

| Thời gian (phút) | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ | $[50; 60)$ |
|---|---|---|---|---|---|
| **Tỷ lệ ($\%$)** | $15\%$ | $25\%$ | $30\%$ | $20\%$ | $10\%$ |

Tính khoảng tứ phân vị $\Delta_Q$ của mẫu số liệu ghép nhóm trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Quy đổi tương đương về cỡ mẫu chuẩn $n = 100$ (với tỷ lệ tích lũy lần lượt là $15\%;\; 40\%;\; 70\%;\; 90\%;\; 100\%$):
  + $\dfrac{n}{4} = 25\%$ nằm trong nhóm $[20; 30)$ ($cf_{\text{trước}} = 15\%,\; f = 25\%,\; h = 10$):
    $$Q_1 = 20 + \frac{25 - 15}{25} \cdot 10 = 20 + 4 = 24$$
  + $\dfrac{3n}{4} = 75\%$ nằm trong nhóm $[40; 50)$ ($cf_{\text{trước}} = 70\%,\; f = 20\%,\; h = 10$):
    $$Q_3 = 40 + \frac{75 - 70}{20} \cdot 10 = 40 + 2{,}5 = 42{,}5$$
- Khoảng tứ phân vị là: $\Delta_Q = Q_3 - Q_1 = 42{,}5 - 24 = 18{,}5$.
- **Đáp số:** `18,5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 9 – Dạng 02: Khoảng tứ phân vị ΔQ (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có lấy đúng tần số tích lũy của nhóm đứng TRƯỚC nhóm chứa tứ phân vị và nhân đủ độ dài khoảng h không, và ở Câu 3 có thiết lập đúng cỡ mẫu n = 30 + x theo ẩn x không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, tìm trung vị (tứ phân vị thứ hai Q₂) của mẫu số liệu đó và cho biết Q₂ có nhất thiết bằng trung bình cộng (Q₁ + Q₃)/2 hay không?
```
