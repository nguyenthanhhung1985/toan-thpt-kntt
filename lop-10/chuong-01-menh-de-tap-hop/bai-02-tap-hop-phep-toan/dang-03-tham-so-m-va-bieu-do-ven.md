# 🔹 Bài 02 – Dạng 03: Bài toán tham số $m$ & Biểu đồ Ven thực tế

> **Mục tiêu:** Giải đúng mọi bài toán tìm $m$ để $A \subset B$, $A \cap B = \emptyset$ (không sai dấu `=` ở đầu mút) và xử lý nhanh bài toán đếm phần tử bằng biểu đồ Ven 2 tập, 3 tập.

---

## 1. Quy trình giải chuẩn cho 2 nhánh bài toán
### Nhánh A — Bài toán tham số $m$ trên trục số
- **Bước 1 (Điều kiện tồn tại tập hợp khác rỗng):**
  + Tập $[a; b]$ khác rỗng $\Leftrightarrow a \le b$.
  + Các tập $(a; b), [a; b), (a; b]$ khác rỗng $\Leftrightarrow a < b$.
- **Bước 2 (Đặt điều kiện theo yêu cầu đề bài):**
  + **$A \subset B$:** Vẽ đoạn $A$ nằm lọt hẳn bên trong $B$, rồi so sánh hai đầu trái và hai đầu phải.
  + **$A \cap B = \emptyset$:** Cho hai đoạn tách hẳn về hai phía (hoặc $A$ nằm trọn trong phần bù $C_{\mathbb{R}} B$).
  + **$A \cap B \ne \emptyset$:** Thường dễ nhất là tìm điều kiện để $A \cap B = \emptyset$ trước, rồi lấy **phần bù** (kết hợp lại với điều kiện khác rỗng ở Bước 1!).
- **Bước 3 (Kiểm tra dấu `=` ở đầu mút — Quy tắc bắt buộc):**
  + Với $A \subset B$: Chỉ **cấm dấu `=`** (phải dùng `<` hoặc `>`) khi tập con $A$ lấy **ngoặc vuông** (chứa điểm biên) còn tập mẹ $B$ lấy **ngoặc tròn** (không chứa điểm biên). Cả 3 trường hợp còn lại đều dùng được `<=` hoặc `>=`.
  + Với $A \cap B = \emptyset$: Nếu hai tập chạm nhau tại đúng 1 điểm biên, giao chỉ khác rỗng khi **cả hai đầu mút đều là ngoặc vuông** (khi đó bắt buộc dùng `<` hoặc `>`); còn lại được phép dùng `<=` hoặc `>=`.

### Nhánh B — Bài toán thực tế Biểu đồ Ven
- **Với 2 tập $A, B$:** $n(A \cup B) = n(A) + n(B) - n(A \cap B)$.
  + Luôn nhớ: $\text{Tổng số người} = n(A \cup B) + n(\text{không tham gia cả hai})$.
- **Với 3 tập $A, B, C$:**
  $$n(A \cup B \cup C) = n(A) + n(B) + n(C) - n(A \cap B) - n(B \cap C) - n(C \cap A) + n(A \cap B \cap C)$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên đặt điều kiện tập hợp khác rỗng** (ví dụ $[m - 1; 2m + 2] \ne \emptyset \Leftrightarrow m - 1 \le 2m + 2$).
2. **Sai dấu `=` tại đầu mút ngoặc tròn gặp ngoặc vuông:** Ví dụ để $[m; m+2] \subset (-1; 5]$ thì phải có $m > -1$ (nếu viết $m \ge -1$ thì khi $m = -1$, phần tử $-1 \in A$ nhưng $-1 \notin B$, vô lý!).
3. **Trong biểu đồ Ven, quên trừ nhóm "không tham gia mục nào"** hoặc cộng trùng 2 lần phần giao chung của cả 3 tập.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Biểu đồ Ven 2 tập)
Lớp 10A có $40$ học sinh, trong đó có $24$ em thích môn Toán, $18$ em thích môn Văn và $7$ em không thích cả hai môn trên. Hỏi có bao nhiêu học sinh lớp 10A thích **cả hai môn** Toán và Văn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $T, V$ lần lượt là tập hợp học sinh thích môn Toán và môn Văn.
- Số học sinh thích **ít nhất một** trong hai môn là:
  $$n(T \cup V) = 40 - 7 = 33$$
- Áp dụng công thức $n(T \cup V) = n(T) + n(V) - n(T \cap V)$, số học sinh thích cả hai môn là:
  $$n(T \cap V) = 24 + 18 - 33 = 9$$
- **Đáp số:** `9` *(Bẫy: quên trừ `7` em không thích môn nào sẽ tính thành $24 + 18 - 40 = 2$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đầu mút $A \subset B$)
Cho hai tập hợp $A = [m; m + 2]$ và $B = (-1; 5]$. Có bao nhiêu giá trị **nguyên** của tham số $m$ để $A \subset B$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tập $A = [m; m + 2]$ luôn khác rỗng với mọi $m$ (vì $m < m + 2$).
- Để $A \subset B$, đoạn $[m; m + 2]$ phải nằm lọt trong $(-1; 5]$:
  + Đầu trái: $A$ lấy ngoặc vuông `[m`, $B$ lấy ngoặc tròn `(-1` $\Rightarrow$ bắt buộc **$m > -1$** (không được bằng $-1$).
  + Đầu phải: $A$ lấy ngoặc vuông `m + 2]`, $B$ lấy ngoặc vuông `5]` $\Rightarrow$ được phép **$m + 2 \le 5 \Leftrightarrow m \le 3$**.
- Vậy $-1 < m \le 3$. Vì $m \in \mathbb{Z}$ nên $m \in \{0; 1; 2; 3\}$.
- **Đáp số:** `4` *(Bẫy: viết nhầm $-1 \le m$ sẽ đếm thêm $m = -1$ thành `5`; quên dấu `=` ở $m + 2 \le 5$ sẽ mất $m = 3$ còn `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Biểu đồ Ven 3 tập)
Khảo sát $65$ học sinh khối 10 về thói quen tự học buổi tối thu được kết quả: có $35$ bạn học qua Video bài giảng, $30$ bạn đọc Sách tham khảo, $25$ bạn dùng Trợ lý AI; trong đó có $15$ bạn dùng cả Video và Sách, $12$ bạn dùng cả Video và AI, $10$ bạn dùng cả Sách và AI, và $5$ bạn dùng cả $3$ hình thức trên. Hỏi có bao nhiêu bạn **không sử dụng bất kỳ hình thức nào** trong ba hình thức đó?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $V, S, A$ lần lượt là tập hợp học sinh dùng Video, Sách và AI.
- Số học sinh sử dụng **ít nhất một** trong ba hình thức là:
  $$n(V \cup S \cup A) = 35 + 30 + 25 - (15 + 12 + 10) + 5 = 90 - 37 + 5 = 58$$
- Số học sinh không sử dụng hình thức nào trong ba hình thức trên là:
  $$65 - 58 = 7$$
- **Đáp số:** `7` *(Bẫy: quên cộng lại $+ 5$ phần giao cả ba tập ở bước cuối sẽ tính ra sai thành `12`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $A \cap B = \emptyset$)
Cho hai tập hợp khác rỗng $A = [m - 1; 2m + 2]$ và $B = (-\infty; -2) \cup [4; +\infty)$. Có bao nhiêu giá trị **nguyên** của tham số $m$ để $A \cap B = \emptyset$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Điều kiện để $A = [m - 1; 2m + 2]$ khác rỗng là:
  $$m - 1 \le 2m + 2 \Leftrightarrow m \ge -3$$
- Phần bù của $B$ trên $\mathbb{R}$ là $C_{\mathbb{R}} B = [-2; 4)$.
- Để $A \cap B = \emptyset$, đoạn $A$ phải nằm trọn trong $[-2; 4)$, tức $[m - 1; 2m + 2] \subset [-2; 4)$:
  + Đầu trái: $m - 1 \ge -2 \Leftrightarrow m \ge -1$ (cả hai đầu đều ngoặc vuông nên được phép có dấu `=`).
  + Đầu phải: $2m + 2 < 4 \Leftrightarrow m < 1$ (vì $A$ ngoặc vuông tại $2m + 2$ còn $C_{\mathbb{R}} B$ ngoặc tròn tại $4$ nên bắt buộc dùng `<`, không được `<=`).
- Kết hợp với điều kiện $m \ge -3$, ta được $-1 \le m < 1$.
- Vì $m \in \mathbb{Z}$ nên $m \in \{-1; 0\}$.
- **Đáp số:** `2` *(Bẫy: viết nhầm $2m + 2 \le 4$ sẽ lấy thêm $m = 1$, khi đó $A = [0; 4]$ giao $B$ bằng $\{4\} \ne \emptyset$!).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 02 – Dạng 03: Tham số m & Biểu đồ Ven (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra kỹ giúp tôi: tôi có quên điều kiện tập hợp khác rỗng không, có đặt sai dấu "=" tại điểm đầu mút ngoặc tròn gặp ngoặc vuông không, hay có quên cộng lại phần giao ba tập trong biểu đồ Ven không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm tham số m để A ∩ B ≠ ∅ để tôi luyện tiếp.
```
