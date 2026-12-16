# 🔹 Bài 28 (Lớp 11) – Dạng 01: Biến cố hợp ($A \cup B$) & Biến cố giao ($AB$)

> **Mục tiêu:** Mô tả chính xác biến cố hợp và biến cố giao bằng ngôn ngữ đời thường lẫn tập hợp, đếm đúng số phần tử của $A \cup B$ và $AB$ thông qua công thức bù trừ $n(A \cup B) = n(A) + n(B) - n(AB)$ mà không bị đếm trùng.

---

## 1. Bảng phân biệt chuẩn Phép toán Biến cố

| Ký hiệu | Tên gọi & Nghĩa bằng lời | Công thức đếm phần tử |
|---|---|---|
| **$A \cup B$** | **Biến cố hợp** (*"Có ít nhất một trong hai biến cố $A$ hoặc $B$ xảy ra"*) | $n(A \cup B) = n(A) + n(B) - n(A \cap B)$ |
| **$A \cap B$** *(hay $AB$)* | **Biến cố giao** (*"Cả $A$ và $B$ đồng thời xảy ra"*) | Liệt kê phần tử chung hoặc đếm gián tiếp qua phần bù: $n(AB) = n(A) + n(B) - n(A \cup B)$ |

**Mẹo đếm phần tử biến cố có chữ "ít nhất một" (như tích chẵn):**
- Để tích $2$ số là **số chẵn**, thay vì liệt kê $3$ trường hợp (Chẵn-Lẻ, Lẻ-Chẵn, Chẵn-Chẵn), hãy lấy **Tổng số phần tử trừ đi phần bù** (Cả hai số đều **lẻ**)!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Cộng thẳng $n(A) + n(B)$ làm $n(A \cup B)$ mà quên trừ đi $n(AB)$:** Khi $A$ và $B$ có phần tử chung, cộng thẳng sẽ làm các phần tử chung bị đếm **hai lần**.
2. **Nhầm lẫn "Biến cố hợp" với "Cả hai cùng xảy ra":** "Cả $A$ và $B$ cùng xảy ra" là **giao ($AB$)**; còn "Ít nhất một trong hai xảy ra" mới là **hợp ($A \cup B$)**.
3. **Đếm sót cặp đối xứng khi gieo $2$ con xúc xắc (hoặc tung đồng xu nhiều lần):** Ví dụ cặp $(2; 6)$ và $(6; 2)$ là **hai** kết quả khác nhau trong không gian mẫu $36$ phần tử!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chọn số nguyên dương)
Chọn ngẫu nhiên một số nguyên dương từ $1$ đến $20$. Gọi $A$ là biến cố *"Số được chọn chia hết cho $2$"* và $B$ là biến cố *"Số được chọn chia hết cho $3$"*. Hỏi biến cố hợp $A \cup B$ có bao nhiêu phần tử?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Trong tập $\{1; 2; \dots; 20\}$:
  + $A = \{2; 4; 6; 8; 10; 12; 14; 16; 18; 20\} \Rightarrow n(A) = 10$.
  + $B = \{3; 6; 9; 12; 15; 18\} \Rightarrow n(B) = 6$.
  + Biến cố giao $AB$ (chia hết cho cả $2$ và $3$, tức chia hết cho $6$): $AB = \{6; 12; 18\} \Rightarrow n(AB) = 3$.
- Số phần tử của biến cố hợp $A \cup B$ là:
  $$n(A \cup B) = n(A) + n(B) - n(AB) = 10 + 6 - 3 = 13$$
- **Đáp số:** `13` *(Bẫy: cộng $10 + 6 = 16$ mà quên trừ $3$ số chia hết cho $6$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Bộ bài tây 52 lá — Bài 8.2 SGK)
Rút ngẫu nhiên một lá bài từ bộ bài tây $52$ lá. Gọi $A$ là biến cố *"Rút được quân Át"* và $B$ là biến cố *"Rút được quân chất Cơ"*. Đặt $n_1 = n(A \cap B)$ và $n_2 = n(A \cup B)$. Tính tổng $n_1 + n_2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Bộ bài $52$ lá gồm $4$ chất (Cơ, Rô, Chuồn, Bích), mỗi chất có $13$ quân bài và có $4$ quân Át.
- Ta có $n(A) = 4$ và $n(B) = 13$.
- Biến cố giao $A \cap B$ (*"Rút được quân Át Cơ"*) có đúng $1$ lá bài $\Rightarrow n_1 = 1$.
- Biến cố hợp $A \cup B$ (*"Rút được quân Át hoặc quân Cơ"*) có số phần tử là:
  $$n_2 = n(A \cup B) = 4 + 13 - 1 = 16$$
- Vậy $n_1 + n_2 = 1 + 16 = 17$.
- **Đáp số:** `17`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tung đồng xu 3 lần — Bài 8.1 SGK)
Tung một đồng xu cân đối đồng chất $3$ lần liên tiếp. Gọi $A$ là biến cố *"Lần tung đầu tiên xuất hiện mặt sấp (S)"* và $B$ là biến cố *"Trong $3$ lần tung có ít nhất $2$ lần xuất hiện mặt sấp"*. Gọi $m$ là số phần tử của biến cố giao $AB$ và $k$ là số phần tử của biến cố hợp $A \cup B$. Tính tổng $m + k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Liệt kê các phần tử của $A$ và $B$ (ký hiệu S: sấp, N: ngửa):
  + $A = \{SSS;\; SSN;\; SNS;\; SNN\} \Rightarrow n(A) = 4$.
  + $B = \{SSS;\; SSN;\; SNS;\; NSS\} \Rightarrow n(B) = 4$.
- Biến cố giao $AB$ gồm các kết quả vừa có lần đầu S vừa có ít nhất $2$ lần S:
  $$AB = \{SSS;\; SSN;\; SNS\} \Rightarrow m = 3$$
- Biến cố hợp $A \cup B$ gồm các kết quả có lần đầu S hoặc có ít nhất $2$ lần S:
  $$A \cup B = \{SSS;\; SSN;\; SNS;\; SNN;\; NSS\} \Rightarrow k = 5$$
  *(Hoặc dùng công thức: $k = 4 + 4 - 3 = 5$).*
- Vậy $m + k = 3 + 5 = 8$.
- **Đáp số:** `8`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Gieo 2 con xúc xắc)
Gieo đồng thời hai con xúc xắc cân đối đồng chất màu xanh và màu đỏ. Gọi $A$ là biến cố *"Tổng số chấm xuất hiện trên hai con xúc xắc chia hết cho $3$"* và $B$ là biến cố *"Tích số chấm xuất hiện trên hai con xúc xắc là một số chẵn"*. Tính số phần tử của biến cố hợp $A \cup B$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Không gian mẫu có $n(\Omega) = 6 \cdot 6 = 36$ cặp $(x; y)$.
- **Đếm $n(A)$** (tổng $x + y \in \{3; 6; 9; 12\}$):
  + Tổng $= 3$: $(1;2), (2;1)$ ($2$ cặp).
  + Tổng $= 6$: $(1;5), (2;4), (3;3), (4;2), (5;1)$ ($5$ cặp).
  + Tổng $= 9$: $(3;6), (4;5), (5;4), (6;3)$ ($4$ cặp).
  + Tổng $= 12$: $(6;6)$ ($1$ cặp).
  $\Rightarrow n(A) = 2 + 5 + 4 + 1 = 12$.
- **Đếm $n(B)$** (tích $xy$ chẵn $\Leftrightarrow$ không phải cả hai cùng lẻ):
  + Số cặp cả hai đều lẻ ($x, y \in \{1; 3; 5\}$) là $3 \cdot 3 = 9 \Rightarrow n(B) = 36 - 9 = 27$.
- **Đếm $n(AB)$** (tổng chia hết cho $3$ VÀ tích chẵn, tức loại các cặp **cả hai cùng lẻ** ra khỏi $A$):
  + Trong $A$ có đúng $3$ cặp cùng lẻ là $(1;5), (5;1), (3;3)$ (tổng $= 6$, vì tổng hai số lẻ luôn chẵn nên không thể bằng $3$ hay $9$, còn $12 = 6+6$ đều chẵn).
  + Suy ra $n(AB) = 12 - 3 = 9$.
- Vậy số phần tử của $A \cup B$ là:
  $$n(A \cup B) = 12 + 27 - 9 = 30$$
- **Đáp số:** `30`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 28 – Dạng 01: Biến cố hợp & Biến cố giao (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên trừ phần tử giao n(AB) khi tính n(A ∪ B) không, và ở Câu 4 có đếm sót cặp đối xứng (a; b) ≠ (b; a) hoặc đếm nhầm số cặp cùng lẻ trong A không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, biến cố "Tổng số chấm chia hết cho 3 nhưng tích số chấm là số lẻ" có bao nhiêu phần tử?
```
