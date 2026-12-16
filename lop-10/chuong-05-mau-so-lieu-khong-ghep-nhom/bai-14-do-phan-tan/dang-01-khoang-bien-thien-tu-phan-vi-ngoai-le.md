# 🔹 Bài 14 – Dạng 01: Khoảng biến thiên, Khoảng tứ phân vị & Giá trị bất thường

> **Mục tiêu:** Tính chính xác $R$, $\Delta_Q = Q_3 - Q_1$, nhận biết sự bền vững của $\Delta_Q$ trước dữ liệu đột biến và xác định đúng ngưỡng giá trị bất thường (ngoại lệ).

---

## 1. Công thức & Quy trình phát hiện giá trị bất thường (3 bước chuẩn)
- **Khoảng biến thiên ($R$):** $R = x_{\max} - x_{\min}$ *(hiệu giữa số lớn nhất và số nhỏ nhất trong mẫu)*.
- **Khoảng tứ phân vị ($\Delta_Q$):** $\Delta_Q = Q_3 - Q_1$ *(đo mức độ phân tán của $50\%$ số liệu nằm ở giữa, **không** bị ảnh hưởng bởi các giá trị ngoại lệ)*.
- **Quy trình phát hiện giá trị bất thường (ngoại lệ):**
  1. **Bước 1:** Sắp xếp mẫu không giảm, tìm $Q_1, Q_3$ *(nhớ **bỏ $Q_2$** khi cỡ mẫu $n$ lẻ)* rồi tính $\Delta_Q = Q_3 - Q_1$.
  2. **Bước 2:** Tính hai ngưỡng kiểm tra:
     + **Ngưỡng dưới:** $m = Q_1 - 1{,}5\,\Delta_Q$
     + **Ngưỡng trên:** $M = Q_3 + 1{,}5\,\Delta_Q$
  3. **Bước 3:** Giá trị $x$ trong mẫu được xem là **giá trị bất thường** nếu **$x < Q_1 - 1{,}5\,\Delta_Q$** hoặc **$x > Q_3 + 1{,}5\,\Delta_Q$**.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm công thức khoảng tứ phân vị $\Delta_Q = Q_3 - Q_1$ với $\dfrac{Q_3 - Q_1}{2}$ hoặc quên nhân $1{,}5$:** Khi tính ngưỡng ngoại lệ lại lấy $Q_3 + \Delta_Q$ thay vì **$Q_3 + 1{,}5\,\Delta_Q$**.
2. **Quên sắp xếp dãy số hoặc không bỏ $Q_2$ ra khi $n$ lẻ:** Làm sai $Q_1, Q_3$, kéo theo cả $\Delta_Q$ và ngưỡng ngoại lệ đều sai theo.
3. **Chủ quan lấy $R = \text{số cuối} - \text{số đầu}$ khi đề chưa sắp xếp:** Luôn phải tìm đúng giá trị lớn nhất $x_{\max}$ và nhỏ nhất $x_{\min}$ trong toàn mẫu.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho mẫu số liệu đã sắp xếp không giảm về chiều cao (đơn vị: cm) của $8$ cây non trong vườn ươm:
$$12;\; 15;\; 17;\; 18;\; 21;\; 23;\; 25;\; 30$$
Tính tổng của khoảng biến thiên ($R$) và khoảng tứ phân vị ($\Delta_Q$) của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khoảng biến thiên: $R = x_{\max} - x_{\min} = 30 - 12 = 18$.
- Vì $n = 8$ (chẵn), ta chia mẫu thành hai nửa đều gồm $4$ số:
  + Nửa dưới: $\{12;\; 15;\; 17;\; 18\} \Rightarrow Q_1 = \dfrac{15 + 17}{2} = 16$.
  + Nửa trên: $\{21;\; 23;\; 25;\; 30\} \Rightarrow Q_3 = \dfrac{23 + 25}{2} = 24$.
- Khoảng tứ phân vị: $\Delta_Q = Q_3 - Q_1 = 24 - 16 = 8$.
- Tổng cần tìm là $R + \Delta_Q = 18 + 8 = 26$.
- **Đáp số:** `26`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chưa sắp xếp & $n$ lẻ)
Cho mẫu số liệu về thời gian đi học (đơn vị: phút) của $9$ học sinh:
$$20;\; 12;\; 18;\; 50;\; 14;\; 15;\; 22;\; 16;\; 10$$
Tính **ngưỡng trên** $M = Q_3 + 1{,}5\,\Delta_Q$ dùng để phát hiện giá trị bất thường của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Bước 1:** Sắp xếp $9$ số liệu theo thứ tự không giảm:
  $$10;\; 12;\; 14;\; 15;\; 16;\; 18;\; 20;\; 22;\; 50$$
- **Bước 2:** Vì $n = 9$ (lẻ), giá trị chính giữa (vị trí thứ $5$) là $Q_2 = 16$. **Bỏ $16$ ra**, chia thành hai nửa đều gồm $4$ số:
  + Nửa dưới $\{10;\; 12;\; 14;\; 15\} \Rightarrow Q_1 = \dfrac{12 + 14}{2} = 13$.
  + Nửa trên $\{18;\; 20;\; 22;\; 50\} \Rightarrow Q_3 = \dfrac{20 + 22}{2} = 21$.
- **Bước 3:** Khoảng tứ phân vị $\Delta_Q = 21 - 13 = 8$.
- Ngưỡng trên là $M = Q_3 + 1{,}5\,\Delta_Q = 21 + 1{,}5\cdot 8 = 21 + 12 = 33$. *(Nhờ đó phát hiện $50 > 33$ là giá trị bất thường).*
- **Đáp số:** `33` *(Bẫy: quên sắp xếp dãy số hoặc không bỏ số `16` ở giữa sẽ tính sai $Q_1, Q_3$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tác động của giá trị bất thường lên $R$ và $\Delta_Q$)
Số ly trà sữa bán được mỗi ngày trong $7$ ngày liên tiếp của một quán nhỏ lần lượt là:
$$42;\; 45;\; 46;\; 48;\; 50;\; 52;\; 120$$
*(Ngày cuối có sự kiện nên doanh số tăng đột biến lên $120$ ly)*. Khi loại bỏ giá trị bất thường $120$ ra khỏi mẫu số liệu, hỏi tổng của **độ giảm khoảng biến thiên** và **độ giảm khoảng tứ phân vị** bằng bao nhiêu đơn vị?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Mẫu ban đầu ($n = 7$):** $\{42;\; 45;\; 46;\; 48;\; 50;\; 52;\; 120\}$:
  + $R_{\text{cũ}} = 120 - 42 = 78$.
  + Bỏ $Q_2 = 48$ ra: $Q_1 = 45$, $Q_3 = 52 \Rightarrow \Delta_{Q\text{ cũ}} = 52 - 45 = 7$. *(Kiểm tra: $52 + 1{,}5\cdot 7 = 62{,}5 < 120$, đúng là ngoại lệ).*
- **Mẫu sau khi bỏ $120$ ($n = 6$):** $\{42;\; 45;\; 46;\; 48;\; 50;\; 52\}$:
  + $R_{\text{mới}} = 52 - 42 = 10$.
  + Nửa dưới $\{42; 45; 46\} \Rightarrow Q_1' = 45$; nửa trên $\{48; 50; 52\} \Rightarrow Q_3' = 50 \Rightarrow \Delta_{Q\text{ mới}} = 50 - 45 = 5$.
- Độ giảm của $R$ là $78 - 10 = 68$; độ giảm của $\Delta_Q$ là $7 - 5 = 2$.
- Tổng cần tìm là $68 + 2 = 70$. *(Ý nghĩa thực tế: $\Delta_Q$ ít bị nhiễu bởi giá trị ngoại lệ hơn $R$ rất nhiều!).*
- **Đáp số:** `70`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm ngưỡng nguyên cực đại)
Cho mẫu số liệu gồm $8$ số nguyên dương đã sắp xếp theo thứ tự không giảm:
$$5;\; 7;\; 9;\; 10;\; 12;\; 14;\; 16;\; x \quad (x \ge 16)$$
Tìm giá trị nguyên **lớn nhất** của $x$ sao cho $x$ **không** phải là giá trị bất thường của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Với $n = 8$ (chẵn) và dãy đã sắp xếp không giảm ($x \ge 16$):
  + Nửa dưới: $\{5;\; 7;\; 9;\; 10\} \Rightarrow Q_1 = \dfrac{7 + 9}{2} = 8$.
  + Nửa trên: $\{12;\; 14;\; 16;\; x\} \Rightarrow Q_3 = \dfrac{14 + 16}{2} = 15$ *(không phụ thuộc $x$ vì $x \ge 16$)*.
- Suy ra khoảng tứ phân vị là $\Delta_Q = 15 - 8 = 7$.
- Để $x$ **không** là giá trị bất thường, $x$ không được vượt quá ngưỡng trên $Q_3 + 1{,}5\,\Delta_Q$:
  $$x \le 15 + 1{,}5 \cdot 7 = 15 + 10{,}5 = 25{,}5$$
- Vì $x$ là số nguyên và $16 \le x \le 25{,}5$, giá trị nguyên lớn nhất của $x$ là $25$.
- **Đáp số:** `25`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 14 – Dạng 01: Khoảng biến thiên, Khoảng tứ phân vị & Giá trị bất thường (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có sắp xếp lại dãy số trước khi tìm Q_1, Q_3 và R không, có nhớ bỏ Q_2 khi n lẻ không, và có nhân đúng hệ số 1,5 vào Δ_Q khi tính ngưỡng ngoại lệ không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm các giá trị bất thường (cả đầu dưới lẫn đầu trên) của một mẫu số liệu mới để tôi luyện tiếp.
```
