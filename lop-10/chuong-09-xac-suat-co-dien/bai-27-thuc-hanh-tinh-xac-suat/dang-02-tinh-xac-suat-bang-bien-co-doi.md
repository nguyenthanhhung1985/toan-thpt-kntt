# 🔹 Bài 27 – Dạng 02: Tính xác suất bằng Biến cố đối

> **Mục tiêu:** Nhận diện nhanh các biến cố nên giải ngược qua biến cố đối (*"có ít nhất 1..."*, *"tích là số chẵn"*, *"tích chia hết cho 4"*), lập đúng phủ định của biến cố và không bỏ sót các trường hợp trong biến cố đối.

---

## 1. Quy trình 3 bước sử dụng Biến cố đối
- **Bước 1 (Nhận diện dấu hiệu nên dùng Biến cố đối $\overline{A}$):**
  + Đề bài chứa từ khóa **"ít nhất một..."**, **"tồn tại..."**, **"có cả hai loại..."**.
  + Biến cố dạng **"tích các số là số chẵn"** ($\overline{A}$: *tích là số lẻ*, tức **tất cả các số đều lẻ**!).
  + Biến cố phải chia quá nhiều trường hợp khi đếm trực tiếp (như *"tích chia hết cho $4$"*, *"hai bạn không ngồi cạnh nhau"*).
- **Bước 2 (Phát biểu CHÍNH XÁC biến cố đối $\overline{A}$ và đếm $n(\overline{A})$):**
  + Đối của *"Có ít nhất $1$ chẵn"* $\longrightarrow$ ***"Tất cả đều lẻ"***.
  + Đối của *"Có cả nam và nữ"* $\longrightarrow$ ***"Hoặc toàn nam, hoặc toàn nữ"***.
  + Đối của *"Tích $4$ số chia hết cho $4$"* $\longrightarrow$ ***"Tất cả đều lẻ, HOẶC có đúng $1$ số chia hết cho $2$ (không chia hết cho $4$) kèm $3$ số lẻ"***.
- **Bước 3 (Áp dụng công thức):**
  $$P(A) = 1 - P(\overline{A}) = 1 - \frac{n(\overline{A})}{n(\Omega)}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm phủ định của "có cả nam và nữ":** Chỉ trừ mỗi trường hợp *"toàn nam"* mà **quên cộng thêm** trường hợp *"toàn nữ"*!
2. **Hiểu sai "tích các số là số chẵn" thành "tất cả các số đều chẵn":** Chỉ cần **ít nhất $1$ thừa số chẵn** thì tích đã chẵn rồi (nên đối của nó là *tất cả đều lẻ*!).
3. **Bỏ sót nhánh ở biến cố đối trong bài toán chia hết cho $4$:** Số $2 \cdot 1 \cdot 3 \cdot 5$ có thừa số $2$ chẵn nhưng **không** chia hết cho $4$! Do đó đối của *"tích chia hết cho $4$"* không chỉ có *"toàn số lẻ"*, mà còn có trường hợp *"1 số thuộc $\{2; 6\}$ và 3 số lẻ"*.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / "Ít nhất 1 số chẵn")
Một hộp có $10$ tấm thẻ giống nhau được đánh số từ $1$ đến $10$. Chọn ngẫu nhiên đồng thời $3$ tấm thẻ. Gọi $P$ là xác suất để trong $3$ thẻ được chọn **có ít nhất $1$ thẻ mang số chẵn**. Biết $P = \dfrac{a}{b}$ với $\dfrac{a}{b}$ là phân số tối giản ($a, b \in \mathbb{N}^*$), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Số phần tử không gian mẫu: $n(\Omega) = C_{10}^3 = 120$.
- Gọi $A$ là biến cố *"có ít nhất $1$ thẻ mang số chẵn"*. Khi đó biến cố đối $\overline{A}$ là: *"Cả $3$ thẻ được chọn đều mang số lẻ"*.
- Trong các số từ $1$ đến $10$ có $5$ số lẻ là $\{1; 3; 5; 7; 9\}$, nên:
  $$n(\overline{A}) = C_5^3 = 10$$
- Xác suất của biến cố $A$ là:
  $$P = 1 - \frac{n(\overline{A})}{n(\Omega)} = 1 - \frac{10}{120} = \frac{11}{12}$$
- Suy ra $a = 11$ và $b = 12$. Vậy $a + b = 11 + 12 = 23$.
- **Đáp số:** `23`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy "Tích là số chẵn")
Từ tập hợp $S = \{1; 2; 3; 4; 5; 6\}$, chọn ngẫu nhiên đồng thời $3$ số. Tính xác suất để **tích của $3$ số được chọn là một số chẵn** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Số phần tử không gian mẫu: $n(\Omega) = C_6^3 = 20$.
- Nhận xét: Tích của $3$ số là số chẵn khi và chỉ khi trong $3$ số đó **có ít nhất $1$ số chẵn**.
- Do đó biến cố đối $\overline{B}$ là: *"Tích $3$ số là số lẻ"*, tức là **cả $3$ số được chọn đều là số lẻ**.
- Tập $S$ có đúng $3$ số lẻ là $\{1; 3; 5\}$, nên số cách chọn $3$ số đều lẻ là $n(\overline{B}) = C_3^3 = 1$.
- Xác suất cần tìm là:
  $$P(B) = 1 - \frac{1}{20} = \frac{19}{20} = 0{,}95$$
- **Đáp số:** `0,95` *(Bẫy: hiểu nhầm thành "cả 3 số đều chẵn" sẽ tính sai thành $\dfrac{1}{20} = 0{,}05$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chọn đội có cả nam và nữ)
Một đội văn nghệ gồm $5$ học sinh nam và $5$ học sinh nữ. Giáo viên chọn ngẫu nhiên đồng thời $4$ học sinh để ghép tiết mục biểu diễn. Gọi $P$ là xác suất để $4$ học sinh được chọn **có cả nam và nữ**. Biết $P = \dfrac{a}{b}$ với $\dfrac{a}{b}$ là phân số tối giản ($a, b \in \mathbb{N}^*$), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Số phần tử không gian mẫu: $n(\Omega) = C_{10}^4 = 210$.
- Gọi $C$ là biến cố *"trong $4$ học sinh được chọn có cả nam và nữ"*.
- Biến cố đối $\overline{C}$ là *"$4$ học sinh được chọn chỉ toàn một giới tính"*, gồm $2$ trường hợp rời nhau:
  + Chọn được $4$ bạn đều là nam: $C_5^4 = 5$ cách.
  + Chọn được $4$ bạn đều là nữ: $C_5^4 = 5$ cách.
- Suy ra $n(\overline{C}) = 5 + 5 = 10$.
- Xác suất của biến cố $C$ là:
  $$P = 1 - \frac{10}{210} = 1 - \frac{1}{21} = \frac{20}{21}$$
- Suy ra $a = 20$ và $b = 21$. Vậy $a + b = 20 + 21 = 41$.
- **Đáp số:** `41` *(Bẫy: quên trừ trường hợp $4$ bạn toàn nữ sẽ tính ra $\dfrac{41}{42}$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tích chia hết cho $4$)
Một hộp có $8$ tấm thẻ giống nhau được đánh số từ $1$ đến $8$. Rút ngẫu nhiên đồng thời $4$ tấm thẻ từ hộp. Gọi $P$ là xác suất để **tích các số ghi trên $4$ tấm thẻ rút được chia hết cho $4$**. Biết $P = \dfrac{m}{n}$ với $\dfrac{m}{n}$ là phân số tối giản ($m, n \in \mathbb{N}^*$), tính tổng $m + n$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Số phần tử không gian mẫu: $n(\Omega) = C_8^4 = 70$.
- Phân loại $8$ số trong tập $\{1; 2; 3; 4; 5; 6; 7; 8\}$ theo lũy thừa của $2$:
  + Nhóm lẻ: $\{1; 3; 5; 7\}$ ($4$ số).
  + Nhóm chẵn nhưng không chia hết cho $4$: $\{2; 6\}$ ($2$ số).
  + Nhóm chia hết cho $4$: $\{4; 8\}$ ($2$ số).
- Gọi $D$ là biến cố *"tích $4$ số rút được chia hết cho $4$"*. Biến cố đối $\overline{D}$ là *"tích $4$ số rút được **không** chia hết cho $4$"*, chỉ có thể xảy ra ở $2$ trường hợp rời nhau:
  + **Trường hợp 1:** Cả $4$ số rút được đều là số lẻ $\longrightarrow C_4^4 = 1$ cách.
  + **Trường hợp 2:** Có đúng $1$ số chia hết cho $2$ nhưng không chia hết cho $4$ (lấy từ $\{2; 6\}$) và $3$ số còn lại đều là số lẻ (lấy từ $\{1; 3; 5; 7\}$) $\longrightarrow C_2^1 \cdot C_4^3 = 2 \cdot 4 = 8$ cách.
  *(Kiểm tra: hễ rút từ $2$ số chẵn trở lên, hoặc rút được $4$ hay $8$, tích chắc chắn chia hết cho $4$).*
- Suy ra $n(\overline{D}) = 1 + 8 = 9$.
- Xác suất cần tìm là:
  $$P = 1 - \frac{9}{70} = \frac{61}{70}$$
- Vì $\dfrac{61}{70}$ đã tối giản nên $m = 61,\; n = 70$. Vậy $m + n = 61 + 70 = 131$.
- **Đáp số:** `131` *(Bẫy: quên Trường hợp 2 sẽ tính ra $n(\overline{D}) = 1$ và kết luận sai thành $\dfrac{69}{70}$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 27 – Dạng 02: Tính xác suất bằng Biến cố đối (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phát biểu đúng biến cố đối Ā không (nhất là phủ định của "có cả 2 loại" hay "tích chẵn"), hay ở Câu 4 có nhớ xét cả trường hợp "1 số thuộc {2; 6} kèm 3 số lẻ" không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán chọn 3 số từ {1..9} sao cho tích chia hết cho 3 hoặc tổng chia hết cho 2 bằng biến cố đối để tôi luyện tiếp.
```
