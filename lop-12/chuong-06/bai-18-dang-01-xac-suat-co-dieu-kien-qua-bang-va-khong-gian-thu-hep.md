# 🔹 Bài 18 (Lớp 12) – Dạng 01: Xác suất có điều kiện qua Bảng thống kê & Không gian mẫu thu hẹp

> **Mục tiêu:** Hiểu đúng bản chất của xác suất có điều kiện $P(A \mid B)$ (*xác suất xảy ra $A$ khi biết chắc chắn $B$ đã xảy ra*), biết cách **thu hẹp không gian mẫu về riêng tập $B$** khi đọc bảng $2 \times 2$ hoặc liệt kê kết quả phép thử.

---

## 1. Bảng quy tắc chuẩn Không gian mẫu thu hẹp

| Khái niệm / Phương pháp | Công thức chuẩn | Mẹo tránh nhầm lẫn |
|---|---|---|
| **Ký hiệu $P(A \mid B)$** | *"Xác suất của $A$ với điều kiện $B$ đã xảy ra"* ($P(B) > 0$) | Biến cố đứng **SAU dấu gạch dọc `|`** là biến cố **đã xảy ra** (dùng làm mẫu số mới!). |
| **Cách tính trên không gian đồng khả năng** | $$P(A \mid B) = \frac{n(AB)}{n(B)}$$ | Không chia cho $n(\Omega)$ ban đầu, mà chỉ chia cho **$n(B)$**! |
| **Đọc bảng thống kê $2 \times 2$** | Khoanh tròn đúng **hàng** (hoặc **cột**) của biến cố điều kiện đứng sau dấu `|` | $P(A \mid B) \ne P(B \mid A)$ — **tuyệt đối không** đổi chỗ hai biến cố! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Chia nhầm mẫu số cho tổng cả lớp $n(\Omega)$** (tính thành $P(AB)$ thay vì $P(A \mid B)$!).
2. **Đảo ngược $P(A \mid B)$ và $P(B \mid A)$:** Ví dụ *"Biết người đó có chứng chỉ Tin học ($T$), tính xác suất người đó biết tiếng Anh ($E$)"* là **$P(E \mid T)$** (mẫu số là tổng số người có Tin học), hoàn toàn khác $P(T \mid E)$!
3. **Đếm thiếu cặp đảo vị trí $(3; 6)$ và $(6; 3)$** khi thu hẹp không gian mẫu phép thử gieo $2$ con xúc xắc.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đọc bảng thống kê $2 \times 2$ — Bài 6.1 SGK)
Một lớp học có $40$ học sinh, kết quả phân loại theo giới tính và thành tích học tập môn Toán như bảng sau:

| | Đạt Giỏi ($A$) | Không đạt Giỏi ($\bar{A}$) | Tổng |
|---|---|---|---|
| **Nam ($B$)** | $12$ | $8$ | $20$ |
| **Nữ ($\bar{B}$)** | $15$ | $5$ | $20$ |

Chọn ngẫu nhiên $1$ học sinh của lớp. Biết rằng học sinh được chọn là **Nam** (biến cố $B$), tính xác suất để học sinh đó đạt Giỏi môn Toán (tức $P(A \mid B)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khi biết chắc học sinh được chọn là **Nam** ($B$), không gian mẫu được thu hẹp lại chỉ còn $n(B) = 20$ học sinh nam.
- Trong $20$ bạn nam đó, có $n(AB) = 12$ bạn đạt Giỏi môn Toán.
- Do đó:
  $$P(A \mid B) = \frac{n(AB)}{n(B)} = \frac{12}{20} = 0{,}6$$
- **Đáp số:** `0,6` *(Bẫy: chia cho $40$ ra $0{,}3$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đảo ngược điều kiện $P(E \mid T)$ trên bảng $2 \times 2$)
Khảo sát $100$ nhân viên của một công ty: có $60$ người biết tiếng Anh ($E$), trong đó có $24$ người có chứng chỉ Tin học nâng cao ($T$); còn trong $40$ người không biết tiếng Anh có $16$ người có chứng chỉ Tin học nâng cao. Chọn ngẫu nhiên $1$ nhân viên của công ty. Biết rằng nhân viên được chọn **có chứng chỉ Tin học nâng cao** ($T$), tính xác suất để nhân viên đó **biết tiếng Anh** (tức $P(E \mid T)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chú ý biến cố điều kiện đứng sau dấu gạch dọc là **$T$** (*"có chứng chỉ Tin học nâng cao"*).
- Tổng số nhân viên có chứng chỉ Tin học nâng cao là: $n(T) = 24 + 16 = 40$ người.
- Số nhân viên vừa có chứng chỉ Tin học nâng cao vừa biết tiếng Anh là: $n(ET) = 24$ người.
- Xác suất cần tìm:
  $$P(E \mid T) = \frac{n(ET)}{n(T)} = \frac{24}{40} = 0{,}6$$
- **Đáp số:** `0,6` *(Bẫy: chia cho $60$ để tính nhầm $P(T \mid E) = 0{,}4$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thu hẹp không gian mẫu khi gieo $2$ con xúc xắc — Bài 6.2 SGK)
Gieo đồng thời hai con xúc xắc cân đối đồng chất. Biết rằng **tổng số chấm xuất hiện trên hai con xúc xắc lớn hơn hoặc bằng $9$** (biến cố $B$). Tính xác suất để **có ít nhất một con xúc xắc xuất hiện mặt $6$ chấm** (biến cố $A$, tức $P(A \mid B)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Liệt kê tất cả các cặp $(x; y)$ thỏa $x + y \ge 9$ (biến cố $B$):
  + Tổng $= 9$: $(3;6), (4;5), (5;4), (6;3)$ ($4$ cặp).
  + Tổng $= 10$: $(4;6), (5;5), (6;4)$ ($3$ cặp).
  + Tổng $= 11$: $(5;6), (6;5)$ ($2$ cặp).
  + Tổng $= 12$: $(6;6)$ ($1$ cặp).
  $\Rightarrow n(B) = 4 + 3 + 2 + 1 = 10$.
- Trong $10$ cặp thuộc $B$, đếm số cặp có ít nhất một mặt $6$ chấm (biến cố $AB$):
  $$AB = \big\{(3;6), (6;3), (4;6), (6;4), (5;6), (6;5), (6;6)\big\} \Rightarrow n(AB) = 7$$
- Vậy $P(A \mid B) = \dfrac{n(AB)}{n(B)} = \dfrac{7}{10} = 0{,}7$.
- **Đáp số:** `0,7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Rút $2$ thẻ từ $\{1; \dots; 10\}$ thu hẹp không gian mẫu)
Một hộp chứa $10$ tấm thẻ được đánh số từ $1$ đến $10$. Rút ngẫu nhiên đồng thời $2$ tấm thẻ. Biết rằng **tổng hai số ghi trên $2$ tấm thẻ là một số chẵn** (biến cố $B$). Tính xác suất để **tích hai số ghi trên $2$ tấm thẻ chia hết cho $3$** (biến cố $A$, tức $P(A \mid B)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tập $\{1; \dots; 10\}$ có $5$ số lẻ $\{1; 3; 5; 7; 9\}$ và $5$ số chẵn $\{2; 4; 6; 8; 10\}$.
- Để tổng $2$ số là **chẵn** (biến cố $B$), hai thẻ rút được phải cùng lẻ hoặc cùng chẵn:
  $$n(B) = C_5^2 + C_5^2 = 10 + 10 = 20$$
- Trong $20$ cặp thuộc $B$, đếm số cặp có tích **chia hết cho $3$** (biến cố $AB$, tức có ít nhất $1$ số chia hết cho $3$):
  + Trường hợp $2$ số cùng lẻ (trong $\{1; 3; 5; 7; 9\}$ có $2$ bội của $3$ là $3, 9$ và $3$ số còn lại $\{1; 5; 7\}$): số cặp không chứa $3, 9$ là $C_3^2 = 3 \Rightarrow$ có $10 - 3 = 7$ cặp chia hết cho $3$.
  + Trường hợp $2$ số cùng chẵn (trong $\{2; 4; 6; 8; 10\}$ chỉ có duy nhất $1$ bội của $3$ là $6$): ghép $6$ với $4$ số chẵn còn lại được $4$ cặp chia hết cho $3$.
  $\Rightarrow n(AB) = 7 + 4 = 11$.
- Vậy $P(A \mid B) = \dfrac{11}{20} = 0{,}55$.
- **Đáp số:** `0,55`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 18 – Dạng 01: Xác suất có điều kiện qua Bảng & Thu hẹp (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 2 tôi có lấy đúng mẫu số là n(biến cố điều kiện đứng sau dấu |) không, và ở Câu 4 có đếm đủ cả hai nhánh (cùng lẻ và cùng chẵn) cho biến cố tổng chẵn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, xác suất có điều kiện P(B | A) (biết học sinh đạt Giỏi, tính xác suất bạn đó là Nam) có bằng P(A | B) = 0,6 không và bằng bao nhiêu (làm tròn đến hàng phần trăm)?
```
