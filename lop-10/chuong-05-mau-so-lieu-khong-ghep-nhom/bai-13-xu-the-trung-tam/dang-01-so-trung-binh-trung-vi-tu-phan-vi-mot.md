# 🔹 Bài 13 – Dạng 01: Số trung bình, Trung vị, Tứ phân vị & Mốt

> **Mục tiêu:** Tính chính xác $\overline{x}$, $M_e$, $Q_1, Q_2, Q_3$ và $M_o$ của mẫu số liệu không ghép nhóm (cả dạng liệt kê lẫn bảng tần số), nắm chắc quy tắc bỏ số chính giữa khi tìm $Q_1, Q_3$ với cỡ mẫu $n$ lẻ.

---

## 1. Công thức & Quy trình tìm nhanh (chuẩn SGK Toán 10 KNTT)
- **Số trung bình cộng ($\overline{x}$):**
  + Dạng liệt kê: $\overline{x} = \dfrac{x_1 + x_2 + \dots + x_n}{n}$.
  + Dạng bảng tần số: $\overline{x} = \dfrac{n_1x_1 + n_2x_2 + \dots + n_kx_k}{n}$ (với $n = n_1 + \dots + n_k$).
- **Quy trình 3 bước tìm Trung vị ($M_e$) và Tứ phân vị ($Q_1, Q_2, Q_3$):**
  1. **Bước 1 (Bắt buộc):** **Sắp xếp** toàn bộ $n$ số liệu theo thứ tự **không giảm** ($x_1 \le x_2 \le \dots \le x_n$).
  2. **Bước 2 (Tìm $Q_2 = M_e$):**
     - Nếu $n$ **lẻ**: $Q_2$ là số đứng chính giữa (vị trí thứ $\dfrac{n + 1}{2}$).
     - Nếu $n$ **chẵn**: $Q_2$ là trung bình cộng của hai số đứng giữa (vị trí $\dfrac{n}{2}$ và $\dfrac{n}{2} + 1$).
  3. **Bước 3 (Tìm $Q_1$ và $Q_3$):** Chia dãy đã sắp xếp thành hai nửa trái – phải:
     - Nếu $n$ **chẵn**: mỗi nửa gồm $\dfrac{n}{2}$ số.
     - Nếu $n$ **lẻ**: **BỎ GIÁ TRỊ CHÍNH GIỮA ($Q_2$) RA**, nửa dưới gồm $\dfrac{n - 1}{2}$ số bên trái $Q_2$, nửa trên gồm $\dfrac{n - 1}{2}$ số bên phải $Q_2$.
     - Khi đó $Q_1$ là **trung vị của nửa dưới**, còn $Q_3$ là **trung vị của nửa trên**.
- **Mốt ($M_o$):** Giá trị xuất hiện với **tần số lớn nhất** trong mẫu (có thể có nhiều mốt hoặc không có mốt).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên sắp xếp mẫu số liệu trước khi tìm $M_e, Q_1, Q_2, Q_3$:** Lấy thẳng số ở giữa của dãy đề bài cho sẵn dẫn đến sai hoàn toàn.
2. **Không bỏ giá trị $Q_2$ ra khỏi hai nửa khi $n$ lẻ:** Theo chuẩn SGK Toán 10 KNTT, với $n$ lẻ phải **loại $Q_2$** trước khi lấy trung vị từng nửa để tìm $Q_1, Q_3$.
3. **Nhầm Mốt ($M_o$) với tần số lớn nhất:** Ví dụ điểm `8` xuất hiện `12` lần (nhiều nhất) thì $M_o = 8$ (chứ không phải `12`!). Ngoài ra, khi mẫu có giá trị đột biến quá lớn/bé, $M_e$ phản ánh xu thế trung tâm chuẩn hơn $\overline{x}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Bảng tần số)
Thống kê điểm kiểm tra $15$ phút môn Toán của $20$ học sinh được ghi lại trong bảng tần số sau:

| Điểm ($x_i$) | $6$ | $7$ | $8$ | $9$ | $10$ |
|---|---|---|---|---|---|
| Số học sinh ($n_i$) | $2$ | $5$ | $8$ | $3$ | $2$ |

Tính tổng của số trung bình cộng ($\overline{x}$) và mốt ($M_o$) của mẫu số liệu trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tổng số học sinh (cỡ mẫu): $n = 2 + 5 + 8 + 3 + 2 = 20$.
- Số trung bình cộng:
  $$\overline{x} = \frac{6\cdot 2 + 7\cdot 5 + 8\cdot 8 + 9\cdot 3 + 10\cdot 2}{20} = \frac{12 + 35 + 64 + 27 + 20}{20} = \frac{158}{20} = 7{,}9$$
- Giá trị có tần số lớn nhất là điểm $8$ (xuất hiện $8$ lần), nên mốt $M_o = 8$.
- Tổng cần tìm là $\overline{x} + M_o = 7{,}9 + 8 = 15{,}9$.
- **Đáp số:** `15,9`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chưa sắp xếp & $n$ lẻ tìm $Q_1, Q_3$)
Cho mẫu số liệu về thời gian hoàn thành một bài tập (đơn vị: phút) của $9$ học sinh:
$$14;\; 8;\; 19;\; 10;\; 12;\; 7;\; 15;\; 11;\; 20$$
Tính giá trị biểu thức $T = Q_3 - Q_1$ (với $Q_1, Q_3$ lần lượt là tứ phân vị thứ nhất và thứ ba).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- **Bước 1:** Sắp xếp $9$ số liệu theo thứ tự không giảm:
  $$7;\; 8;\; 10;\; 11;\; 12;\; 14;\; 15;\; 19;\; 20$$
- **Bước 2:** Vì $n = 9$ (lẻ), số đứng chính giữa (vị trí thứ $5$) là $Q_2 = 12$.
- **Bước 3:** **Bỏ số chính giữa $12$ ra**, ta có hai nửa đều gồm $4$ số:
  + Nửa dưới: $\{7;\; 8;\; 10;\; 11\} \Rightarrow Q_1 = \dfrac{8 + 10}{2} = 9$.
  + Nửa trên: $\{14;\; 15;\; 19;\; 20\} \Rightarrow Q_3 = \dfrac{15 + 19}{2} = 17$.
- Vậy $T = Q_3 - Q_1 = 17 - 9 = 8$.
- **Đáp số:** `8` *(Bẫy: quên sắp xếp dãy số, hoặc không bỏ số $12$ ra khi chia nửa sẽ tính sai thành $15 - 10 = 5$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tìm ẩn từ Trung vị & Tác động ngoại lệ)
Mức lương hàng tháng (đơn vị: triệu đồng) của $10$ nhân viên tại một cửa hàng (đã sắp xếp theo thứ tự không giảm) lần lượt là:
$$6;\; 7;\; 7;\; 8;\; x;\; 10;\; 11;\; 12;\; 14;\; 45$$
Biết rằng **trung vị** $M_e$ của mẫu số liệu trên bằng $9{,}5$ triệu đồng. Hỏi tổng của giá trị $x$ và mức lương trung bình $\overline{x}$ bằng bao nhiêu triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì cỡ mẫu $n = 10$ (chẵn) và dãy đã được sắp xếp không giảm, trung vị $M_e$ là trung bình cộng của hai số đứng giữa (vị trí thứ $5$ là $x$ và vị trí thứ $6$ là $10$):
  $$M_e = \frac{x + 10}{2} = 9{,}5 \Leftrightarrow x + 10 = 19 \Leftrightarrow x = 9$$
  *(Kiểm tra lại thứ tự không giảm: $8 \le 9 \le 10$, thỏa mãn).*
- Tính mức lương trung bình $\overline{x}$:
  $$\overline{x} = \frac{6 + 7 + 7 + 8 + 9 + 10 + 11 + 12 + 14 + 45}{10} = \frac{129}{10} = 12{,}9$$
  *(Nhận xét thực tế: chỉ vì một mức lương $45$ triệu mà $\overline{x} = 12{,}9$ bị kéo lên cao hơn hầu hết nhân viên, nên $M_e = 9{,}5$ phản ánh đúng hơn).*
- Tổng cần tìm là $x + \overline{x} = 9 + 12{,}9 = 21{,}9$.
- **Đáp số:** `21,9`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hệ phương trình từ $\overline{x}$ và Tứ phân vị)
Một mẫu số liệu gồm $8$ số nguyên dương đã được sắp xếp theo thứ tự không giảm là:
$$3;\; a;\; 7;\; 10;\; 12;\; 15;\; b;\; 23$$
Biết rằng số trung bình cộng của mẫu số liệu bằng $12$ và hiệu $Q_3 - Q_1 = 11$. Tính tích $P = a \cdot b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Từ giả thiết số trung bình cộng $\overline{x} = 12$ với $n = 8$, tổng $8$ số hạng là $8 \cdot 12 = 96$:
  $$3 + a + 7 + 10 + 12 + 15 + b + 23 = 96 \Leftrightarrow a + b + 70 = 96 \Leftrightarrow a + b = 26 \quad (1)$$
- Vì $n = 8$ (chẵn), ta chia mẫu đã sắp xếp thành hai nửa đều gồm $4$ số:
  + Nửa dưới: $\{3;\; a;\; 7;\; 10\} \Rightarrow Q_1 = \dfrac{a + 7}{2}$.
  + Nửa trên: $\{12;\; 15;\; b;\; 23\} \Rightarrow Q_3 = \dfrac{15 + b}{2}$.
- Theo giả thiết $Q_3 - Q_1 = 11$:
  $$\frac{15 + b}{2} - \frac{a + 7}{2} = 11 \Leftrightarrow b - a + 8 = 22 \Leftrightarrow b - a = 14 \quad (2)$$
- Giải hệ phương trình gồm $(1)$ và $(2)$:
  $$\begin{cases} a + b = 26 \\ -a + b = 14 \end{cases} \Leftrightarrow \begin{cases} a = 6 \\ b = 20 \end{cases}$$
- Kiểm tra lại điều kiện sắp xếp không giảm: $3 \le 6 \le 7 \le 10 \le 12 \le 15 \le 20 \le 23$ (hoàn toàn thỏa mãn!).
- Vậy $P = a \cdot b = 6 \cdot 20 = 120$.
- **Đáp số:** `120`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 13 – Dạng 01: Số trung bình, Trung vị, Tứ phân vị & Mốt (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi đã sắp xếp dãy số theo thứ tự không giảm chưa, khi cỡ mẫu n lẻ tôi có bỏ giá trị Q_2 ở giữa ra trước khi tìm Q_1 và Q_3 không, hay có nhầm Mốt thành tần số không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm Q_1, Q_2, Q_3 cho một mẫu số liệu mới (cỡ mẫu 10 hoặc 11 chưa sắp xếp) để tôi luyện tiếp.
```
