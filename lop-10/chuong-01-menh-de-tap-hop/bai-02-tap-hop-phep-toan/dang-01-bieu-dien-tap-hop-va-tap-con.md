# 🔹 Bài 02 – Dạng 01: Biểu diễn tập hợp & Đếm tập hợp con

> **Mục tiêu:** Chuyển đổi thành thạo giữa hai cách cho tập hợp (liệt kê và tính chất đặc trưng), hiểu đúng ký hiệu khoảng/đoạn trên $\mathbb{R}$ và tính chính xác số tập hợp con.

---

## 1. Quy trình giải chuẩn (3 bước)
- **Bước 1 (Xác định tập hợp nguồn khi liệt kê phần tử):**
  + Luôn nhìn kỹ điều kiện đứng trước dấu gạch đứng `|` xem ẩn thuộc tập nào: $\mathbb{N}$ (từ `0`), $\mathbb{N}^*$ hoặc $\mathbb{Z}^+$ (từ `1`), $\mathbb{Z}$ (số nguyên âm, `0`, dương), $\mathbb{Q}$ (phân số), hay $\mathbb{R}$ (mọi số thực).
  + Mỗi phần tử trong tập hợp **chỉ được viết đúng 1 lần** (dù là nghiệm kép hay nghiệm trùng nhau của nhiều thừa số).
- **Bước 2 (Đếm phần tử trong khoảng / đoạn trên $\mathbb{R}$):**
  + Ngoặc vuông `[a`, `b]`: **có lấy** đầu mút $a, b$.
  + Ngoặc tròn `(a`, `b)`: **không lấy** đầu mút $a, b$.
- **Bước 3 (Tính số tập con):**
  + Tập hợp $A$ có $n$ phần tử $\Rightarrow$ có tất cả **$2^n$ tập hợp con** (đã tính cả tập rỗng $\emptyset$ và chính tập $A$).
  + Số tập con **khác rỗng** là **$2^n - 1$**.
  + Số tập $X$ thỏa $A \subset X \subset B$ (với $A \subset B$, $B$ có $m$ phần tử, $A$ có $k$ phần tử) là **$2^{m - k}$**.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên lọc nghiệm theo điều kiện tập số ($\mathbb{N}, \mathbb{Z}$):** Giải phương trình ra nghiệm phân số hoặc số âm rồi đưa hết vào tập hợp, quên rằng đề ghi $x \in \mathbb{N}$ hoặc $x \in \mathbb{Z}$.
2. **Viết lặp cùng một phần tử 2 lần:** Khi giải phương trình tích $(x - 2)(x^2 - 4) = 0$ ra $x = 2, x = 2, x = -2$ lại đếm tập nghiệm có $3$ phần tử (đúng chỉ có $2$ phần tử là $\{-2; 2\}$).
3. **Nhầm công thức số tập con $2^n$ thành $2n$, hoặc bỏ quên tập rỗng $\emptyset$:** Mọi tập hợp đều có $\emptyset$ là tập con.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho tập hợp $A = \{x \in \mathbb{N} \mid x^2 - 5x + 4 \le 0\}$. Tập hợp $A$ có tất cả bao nhiêu tập hợp con?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giải bất phương trình: $x^2 - 5x + 4 \le 0 \Leftrightarrow (x - 1)(x - 4) \le 0 \Leftrightarrow 1 \le x \le 4$.
- Vì $x \in \mathbb{N}$ nên $A = \{1; 2; 3; 4\}$ (có $n = 4$ phần tử).
- Số tập hợp con của $A$ là $2^4 = 16$.
- **Đáp số:** `16` *(Bẫy: tính nhầm thành $2\cdot 4 = 8$, hoặc quên tính $\emptyset$ và $A$ thành `14`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy)
Cho tập hợp $B = \{x \in \mathbb{Z} \mid (x^2 - 4)(2x^2 - 5x + 2) = 0\}$. Tính tổng tất cả các phần tử của tập hợp $B$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giải phương trình $(x^2 - 4)(2x^2 - 5x + 2) = 0$:
  + $x^2 - 4 = 0 \Leftrightarrow x = 2$ hoặc $x = -2$.
  + $2x^2 - 5x + 2 = 0 \Leftrightarrow x = 2$ hoặc $x = \dfrac{1}{2}$.
- Vì $x \in \mathbb{Z}$ nên **loại $x = \dfrac{1}{2}$**, và nghiệm $x = 2$ chỉ tính **1 lần** trong tập hợp.
- Suy ra $B = \{-2; 2\}$. Tổng tất cả các phần tử của $B$ là $(-2) + 2 = 0$.
- **Đáp số:** `0` *(Bẫy: không loại $\dfrac{1}{2}$ sẽ tính ra `0,5`, hoặc cộng trùng $x = 2$ hai lần sẽ tính nhầm ra `2`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Vận dụng)
Một cảm biến nhiệt độ công nghiệp hoạt động ổn định khi nhiệt độ môi trường $t$ ($^\circ\text{C}$) nằm trong nửa khoảng $[-5; 12)$. Hỏi có bao nhiêu giá trị **nguyên dương** của nhiệt độ $t$ nằm trong miền hoạt động ổn định này?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Điều kiện "nguyên dương" có nghĩa là $t \in \mathbb{Z}$ và $t > 0$ (tức $t \ge 1$, **không** lấy $t = 0$ và các số âm).
- Kết hợp với $t \in [-5; 12)$ (ngoặc tròn ở $12$ nên không lấy $t = 12$), ta được $t \in \{1; 2; 3; \dots; 11\}$.
- Số giá trị nguyên dương thỏa mãn là $11$.
- **Đáp số:** `11` *(Bẫy: quên ngoặc tròn ở `12)` sẽ đếm thêm `12` thành `12`, hoặc đếm cả $t = 0$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao)
Cho hai tập hợp $A = \{1; 2\}$ và $B = \{1; 2; 3; 4; 5\}$. Có tất cả bao nhiêu tập hợp $X$ thỏa mãn $A \subset X \subset B$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $A \subset X$ nên tập $X$ **bắt buộc** phải chứa sẵn hai phần tử $1$ và $2$.
- Vì $X \subset B$ nên các phần tử còn lại có thể thêm vào $X$ phải lấy từ tập $B \setminus A = \{3; 4; 5\}$.
- Mỗi tập hợp con $Y$ của tập $\{3; 4; 5\}$ khi ghép với $\{1; 2\}$ (tức $X = \{1; 2\} \cup Y$) sẽ tạo thành đúng một tập $X$ thỏa yêu cầu.
- Tập $\{3; 4; 5\}$ có $3$ phần tử nên có $2^3 = 8$ tập con $Y$, suy ra có $8$ tập hợp $X$.
  *(Liệt kê kiểm tra: $\{1;2\}, \{1;2;3\}, \{1;2;4\}, \{1;2;5\}, \{1;2;3;4\}, \{1;2;3;5\}, \{1;2;4;5\}, \{1;2;3;4;5\}$).*
- **Đáp số:** `8` *(Bẫy: quên tính $X = A$ và $X = B$ sẽ đếm thiếu còn `6`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 02 – Dạng 01: Biểu diễn tập hợp & Đếm tập hợp con (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay xem tôi có lọc đúng điều kiện tập số (N, Z, Z+) không, có viết trùng phần tử không, có phân biệt đúng ngoặc tròn/ngoặc vuông không, hay có quên tập rỗng khi đếm tập con không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đếm tập con X thỏa điều kiện A ⊂ X ⊂ B để tôi luyện thêm.
```
