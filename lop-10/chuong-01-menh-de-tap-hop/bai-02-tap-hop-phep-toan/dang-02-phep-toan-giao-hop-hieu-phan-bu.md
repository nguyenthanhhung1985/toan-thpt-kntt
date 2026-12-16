# 🔹 Bài 02 – Dạng 02: Các phép toán Giao, Hợp, Hiệu & Phần bù

> **Mục tiêu:** Thực hiện chính xác các phép toán $A \cap B$, $A \cup B$, $A \setminus B$ và $C_E A$ trên tập hữu hạn lẫn trên trục số $\mathbb{R}$, tuyệt đối không sai ngoặc tại các đầu mút.

---

## 1. Quy trình thực hiện trên trục số $\mathbb{R}$ (3 bước chuẩn)
- **Bước 1 (Nhận diện đúng bản chất phép toán):**
  + **Giao ($A \cap B$):** Thuộc **cả $A$ và $B$** (phần chung không bị gạch ở cả 2 trục).
  + **Hợp ($A \cup B$):** Thuộc **$A$ hoặc $B$** (gộp tất cả phần có thuộc ít nhất 1 tập).
  + **Hiệu ($A \setminus B$):** Thuộc **$A$ nhưng KHÔNG thuộc $B$** (lấy $A$, rồi gạch bỏ phần của $B$).
  + **Phần bù ($C_E A = E \setminus A$):** Xác định khi $A \subset E$; là phần thuộc $E$ nhưng **không thuộc $A$**.
- **Bước 2 (Vẽ trục số để tránh nhầm):** Biểu diễn tập cần giữ lại và **gạch chéo phần bị loại bỏ**.
- **Bước 3 (Kiểm tra kỹ đầu mút khi lấy Hiệu $A \setminus B$ hoặc Phần bù $C_E A$):**
  + Nếu điểm biên $x_0$ **nằm trong phần bị gạch bỏ** (ngoặc vuông ở tập bị trừ $B$) $\rightarrow$ kết quả còn lại **không được lấy $x_0$** (đổi sang **ngoặc tròn**).
  + Nếu điểm biên $x_0$ **không nằm trong phần bị gạch bỏ** (ngoặc tròn ở tập bị trừ $B$) $\rightarrow$ kết quả còn lại **vẫn giữ $x_0$** (đổi sang **ngoặc vuông**, miễn là $x_0 \in A$).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Không đảo loại ngoặc khi tính $A \setminus B$ hoặc $C_{\mathbb{R}} A$:** Ví dụ $[-3; 5) \setminus [1; 7]$ lại viết nhầm là $[-3; 1]$ (đúng phải là $[-3; 1)$ vì số $1$ thuộc $[1; 7]$ nên bị trừ mất!).
2. **Ngược lại, đánh mất điểm biên ở ngoặc tròn của tập bị trừ:** Ví dụ $[-2; 6] \setminus (1; 5)$ thì số $1$ và $5$ **không** thuộc $(1; 5)$ nên khi trừ đi, số $1$ và $5$ **vẫn còn lại** $\rightarrow$ kết quả phải là $[-2; 1] \cup [5; 6]$.
3. **Nhầm $A \setminus B$ thành $B \setminus A$:** Phép hiệu không có tính giao hoán.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho hai tập hợp $A = \{1; 3; 5; 7; 9\}$ và $B = \{2; 3; 5; 8\}$. Tính tổng tất cả các phần tử của tập hợp $A \setminus B$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tập $A \setminus B$ gồm các phần tử thuộc $A$ nhưng không thuộc $B$.
- So sánh $A$ và $B$, hai phần tử chung là $3$ và $5$ bị bỏ đi, nên $A \setminus B = \{1; 7; 9\}$.
- Tổng các phần tử của $A \setminus B$ là: $1 + 7 + 9 = 17$.
- **Đáp số:** `17` *(Bẫy: tính nhầm $B \setminus A = \{2; 8\}$ ra `10`, hoặc tính $A \cap B$ ra `8`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy ngoặc vuông / ngoặc tròn)
Cho hai tập hợp $A = [-3; 5)$ và $B = [1; 7]$. Hỏi tập hợp $A \setminus B$ chứa tất cả bao nhiêu số nguyên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vẽ trên trục số: lấy phần $A = [-3; 5)$ rồi bỏ đi phần thuộc $B = [1; 7]$.
- Tại đầu mút $x = 1$: vì $1 \in B$ nên khi trừ tập $B$, số $1$ bị loại bỏ $\rightarrow$ đầu mút bên phải là **ngoặc tròn**.
- Do đó $A \setminus B = [-3; 1)$.
- Các số nguyên thuộc $[-3; 1)$ là $\{-3; -2; -1; 0\}$.
- **Đáp số:** `4` *(Bẫy: giữ nhầm ngoặc vuông thành $[-3; 1]$ sẽ đếm thêm số `1` và trả lời sai thành `5`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Khoảng thời gian)
Trong một ca vận hành từ $7\text{ giờ}$ đến $17\text{ giờ}$ (tập $E = [7; 17]$), một hệ thống máy chủ tạm ngừng bảo trì trong hai khoảng thời gian $A = [9; 11)$ và $B = (14; 16]$. Khoảng thời gian hệ thống **hoạt động bình thường** (tức tập $E \setminus (A \cup B)$) có tổng thời lượng bằng bao nhiêu giờ?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Hợp hai khoảng thời gian bảo trì là $A \cup B = [9; 11) \cup (14; 16]$.
- Khoảng thời gian hoạt động bình thường là phần bù của $A \cup B$ trong $E = [7; 17]$:
  $$E \setminus (A \cup B) = [7; 9) \cup [11; 14] \cup (16; 17]$$
  *(Lưu ý cách đổi ngoặc tại các điểm giao: $9 \in A$ nên bỏ, $11 \notin A$ nên giữ, $14 \notin B$ nên giữ, $16 \in B$ nên bỏ).*
- Tổng thời lượng hoạt động bình thường là:
  $$(9 - 7) + (14 - 11) + (17 - 16) = 2 + 3 + 1 = 6\text{ (giờ)}$$
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao)
Cho hai tập hợp $A = \{x \in \mathbb{R} \mid |x - 2| \le 4\}$ và $B = \{x \in \mathbb{R} \mid x^2 - 6x + 5 < 0\}$. Tính tổng tất cả các số nguyên thuộc tập hợp $A \setminus B$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xác định tập $A$: $|x - 2| \le 4 \Leftrightarrow -4 \le x - 2 \le 4 \Leftrightarrow -2 \le x \le 6 \Rightarrow A = [-2; 6]$.
- Xác định tập $B$: $x^2 - 6x + 5 < 0 \Leftrightarrow 1 < x < 5 \Rightarrow B = (1; 5)$.
- Tính $A \setminus B = [-2; 6] \setminus (1; 5)$:
  Vì $1 \notin (1; 5)$ và $5 \notin (1; 5)$ nên khi lấy $A$ trừ $B$, cả hai số $1$ và $5$ **vẫn còn lại trong kết quả**:
  $$A \setminus B = [-2; 1] \cup [5; 6]$$
- Các số nguyên thuộc $A \setminus B$ là $\{-2; -1; 0; 1; 5; 6\}$.
- Tổng các số nguyên đó là: $(-2) + (-1) + 0 + 1 + 5 + 6 = 9$.
- **Đáp số:** `9` *(Bẫy: viết nhầm $A \setminus B = [-2; 1) \cup (5; 6]$ sẽ làm mất `1` và `5`, tính sai thành `3`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 02 – Dạng 02: Các phép toán Giao, Hợp, Hiệu & Phần bù (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra kỹ xem tôi có viết đúng loại ngoặc tròn/ngoặc vuông tại các điểm đầu mút khi tính A \ B hoặc phần bù không, hay có giải sai bất phương trình trước khi thực hiện phép toán tập hợp không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính (A \ B) hoặc phần bù C_R(A ∩ B) để tôi kiểm tra lại phản xạ đổi ngoặc.
```
