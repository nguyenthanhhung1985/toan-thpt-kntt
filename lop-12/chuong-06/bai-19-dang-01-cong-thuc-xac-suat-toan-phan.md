# 🔹 Bài 19 (Lớp 12) – Dạng 01: Công thức xác suất toàn phần (Hệ $2$ và $3$ biến cố đầy đủ)

> **Mục tiêu:** Thành thạo sử dụng công thức xác suất toàn phần để tính xác suất của một biến cố $B$ xảy ra thông qua $2$ kịch bản xung khắc ($A, \bar{A}$) hoặc $3$ kịch bản đầy đủ ($H_1, H_2, H_3$), và giải bài toán tìm ngược tỷ lệ nguồn cung cấp.

---

## 1. Bảng công thức chuẩn Xác suất toàn phần

| Mô hình phân hoạch | Công thức chuẩn | Ý nghĩa trực quan |
|---|---|---|
| **Hệ $2$ biến cố đối lập $A, \bar{A}$** ($0 < P(A) < 1$) | $$P(B) = P(A)\cdot P(B \mid A) + P(\bar{A})\cdot P(B \mid \bar{A})$$ | Cộng xác suất của **$2$ nhánh** dẫn tới $B$ trên sơ đồ hình cây. |
| **Hệ đầy đủ $3$ biến cố $H_1, H_2, H_3$** *(xung khắc từng đôi, tổng xác suất $= 1$)* | $$P(B) = \sum_{i=1}^3 P(H_i)\cdot P(B \mid H_i)$$ | Chia tổng thể thành $3$ nhóm (3 tổ, 3 phân xưởng), tính tỉ lệ có tính chất $B$ ở từng nhóm rồi cộng lại. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cộng thẳng hai xác suất điều kiện $P(B \mid A) + P(B \mid \bar{A})$** mà quên nhân với xác suất $P(A)$ và $P(\bar{A})$ của từng nhóm gốc!
2. **Tổng xác suất các nhóm gốc $P(H_1) + P(H_2) + P(H_3)$ chưa kiểm tra xem có bằng $1$ không:** Hệ đầy đủ bắt buộc phải phủ kín $100\%$ mẫu.
3. **Đọc nhầm đề bài cho xác suất biến cố đối:** Ví dụ cho tỷ lệ *đạt chuẩn* nhưng hỏi xác suất *phế phẩm* (phải lấy $1$ trừ đi).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hai phân xưởng sản xuất — Bài 6.7a SGK)
Một nhà máy có hai phân xưởng I và II cùng sản xuất một loại linh kiện. Phân xưởng I sản xuất $60\%$ tổng sản lượng với tỷ lệ phế phẩm là $2\%$; phân xưởng II sản xuất $40\%$ tổng sản lượng với tỷ lệ phế phẩm là $3\%$. Chọn ngẫu nhiên $1$ linh kiện của nhà máy. Tính xác suất để linh kiện được chọn là **phế phẩm**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $A$ là biến cố linh kiện do phân xưởng I sản xuất ($P(A) = 0{,}6 \Rightarrow P(\bar{A}) = 0{,}4$).
- Gọi $B$ là biến cố linh kiện là phế phẩm: $P(B \mid A) = 0{,}02$ và $P(B \mid \bar{A}) = 0{,}03$.
- Áp dụng công thức xác suất toàn phần:
  $$P(B) = P(A)\cdot P(B \mid A) + P(\bar{A})\cdot P(B \mid \bar{A}) = 0{,}6\cdot 0{,}02 + 0{,}4\cdot 0{,}03 = 0{,}012 + 0{,}012 = 0{,}024$$
- **Đáp số:** `0,024`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tung đồng xu chọn hộp trước khi rút bi)
Có hai hộp đựng bi: Hộp I có $7$ bi đỏ và $3$ bi xanh; Hộp II có $4$ bi đỏ và $6$ bi xanh. Tung một đồng xu cân đối đồng chất: nếu xuất hiện mặt sấp thì lấy ngẫu nhiên $1$ viên bi từ Hộp I, nếu xuất hiện mặt ngửa thì lấy ngẫu nhiên $1$ viên bi từ Hộp II. Tính xác suất để lấy được viên bi **màu đỏ**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $A$ là biến cố đồng xu ra mặt sấp (chọn Hộp I) $\Rightarrow P(A) = P(\bar{A}) = 0{,}5$.
- Gọi $B$ là biến cố lấy được viên bi màu đỏ:
  + Nếu chọn Hộp I ($7$ đỏ / $10$ viên): $P(B \mid A) = \dfrac{7}{10} = 0{,}7$.
  + Nếu chọn Hộp II ($4$ đỏ / $10$ viên): $P(B \mid \bar{A}) = \dfrac{4}{10} = 0{,}4$.
- Áp dụng công thức xác suất toàn phần:
  $$P(B) = 0{,}5 \cdot 0{,}7 + 0{,}5 \cdot 0{,}4 = 0{,}35 + 0{,}20 = 0{,}55$$
- **Đáp số:** `0,55`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hệ đầy đủ $3$ nhóm học sinh)
Lớp 12A có $50\%$ học sinh xếp loại Tốt ($H_1$), $30\%$ xếp loại Khá ($H_2$) và $20\%$ xếp loại Đạt ($H_3$). Tỷ lệ học sinh tham gia câu lạc bộ Thể thao ở ba nhóm trên lần lượt là $40\%$, $50\%$ và $25\%$. Chọn ngẫu nhiên $1$ học sinh lớp 12A. Tính xác suất để học sinh được chọn **tham gia câu lạc bộ Thể thao**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Ba biến cố $H_1, H_2, H_3$ lập thành hệ đầy đủ ($0{,}5 + 0{,}3 + 0{,}2 = 1$).
- Áp dụng công thức xác suất toàn phần cho $3$ nhánh:
  $$P(B) = P(H_1)\cdot P(B \mid H_1) + P(H_2)\cdot P(B \mid H_2) + P(H_3)\cdot P(B \mid H_3)$$
  $$= 0{,}5 \cdot 0{,}4 + 0{,}3 \cdot 0{,}5 + 0{,}2 \cdot 0{,}25 = 0{,}20 + 0{,}15 + 0{,}05 = 0{,}4$$
- **Đáp số:** `0,4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tỷ lệ nguồn nhập từ xác suất toàn phần)
Trong một kho hàng, sản phẩm được nhập từ hai nhà cung cấp $A$ (chiếm tỷ lệ $x$) và $B$ (chiếm tỷ lệ $1 - x$). Tỷ lệ hàng đạt chuẩn loại 1 của nhà cung cấp $A$ là $90\%$ và của nhà cung cấp $B$ là $70\%$. Sau khi trộn lẫn vào kho, chọn ngẫu nhiên $1$ sản phẩm thì xác suất lấy được hàng đạt chuẩn loại 1 bằng $0{,}82$. Tìm tỷ lệ sản phẩm nhập từ nhà cung cấp $A$ (viết giá trị $x$ dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $E$ là biến cố chọn được sản phẩm đạt chuẩn loại 1.
- Theo công thức xác suất toàn phần:
  $$P(E) = P(A)\cdot P(E \mid A) + P(B)\cdot P(E \mid B) = 0{,}9x + 0{,}7(1 - x)$$
- Theo giả thiết $P(E) = 0{,}82$:
  $$0{,}9x + 0{,}7 - 0{,}7x = 0{,}82 \Leftrightarrow 0{,}2x = 0{,}12 \Leftrightarrow x = 0{,}6$$
- **Đáp số:** `0,6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 19 – Dạng 01: Công thức xác suất toàn phần (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhân đầy đủ xác suất từng nhóm nguồn P(Hᵢ) với xác suất có điều kiện P(B | Hᵢ) không, và tổng các P(Hᵢ) có bằng 1 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, xác suất chọn được một linh kiện ĐẠT CHUẨN (không phải phế phẩm) của nhà máy là bao nhiêu?
```
