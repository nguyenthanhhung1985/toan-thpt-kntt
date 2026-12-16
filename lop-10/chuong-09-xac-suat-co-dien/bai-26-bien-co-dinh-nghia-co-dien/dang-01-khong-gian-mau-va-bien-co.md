# 🔹 Bài 26 – Dạng 01: Không gian mẫu, Biến cố & Định nghĩa cổ điển của xác suất

> **Mục tiêu:** Mô tả chính xác không gian mẫu $\Omega$ (đảm bảo các kết quả sơ cấp **đồng khả năng**), phân biệt đúng rút có hoàn lại và không hoàn lại, và tính chuẩn xác suất $P(A) = \dfrac{n(A)}{n(\Omega)}$.

---

## 1. Quy trình 3 bước chuẩn tính xác suất cổ điển
- **Bước 1 (Mô tả không gian mẫu $\Omega$ và tính $n(\Omega)$):**
  + Tung đồng xu $k$ lần $\longrightarrow n(\Omega) = 2^k$.
  + Gieo con xúc xắc cân đối $2$ lần (hoặc $2$ con xúc xắc khác nhau) $\longrightarrow n(\Omega) = 6 \cdot 6 = 36$ *(lưu ý có phân biệt thứ tự cặp $(x; y)$ và $(y; x)$ khi $x \ne y$!)*.
  + Rút $2$ lần từ $m$ thẻ: **có hoàn lại** (xem rồi bỏ lại) $\longrightarrow n(\Omega) = m^2$; **không hoàn lại** $\longrightarrow n(\Omega) = m(m - 1)$.
- **Bước 2 (Xác định tập con biến cố $A$ và đếm $n(A)$):** Liệt kê (hoặc dùng sơ đồ hình cây / quy tắc đếm) tất cả các kết quả **đồng khả năng** làm cho biến cố $A$ xảy ra.
- **Bước 3 (Tính xác suất & Kiểm tra tính hợp lý):**
  $$P(A) = \frac{n(A)}{n(\Omega)} \qquad (\text{luôn phải thỏa } 0 \le P(A) \le 1)$$
  *(Đặc biệt: $P(\Omega) = 1$, $P(\emptyset) = 0$, và biến cố đối $\overline{A} = \Omega \setminus A$).*

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Mô tả không gian mẫu bằng các kết quả KHÔNG đồng khả năng:** Ví dụ tung $3$ đồng xu rồi liệt kê số mặt ngửa là $\{0; 1; 2; 3\}$ để kết luận $P = \dfrac{1}{4}$ là **sai hoàn toàn**, vì ra $1$ hoặc $2$ mặt ngửa dễ xảy ra gấp $3$ lần ra $0$ hoặc $3$ mặt ngửa! Phải liệt kê đầy đủ $2^3 = 8$ bộ thứ tự ($SSS, SSN, \dots$).
2. **Quên phân biệt cặp $(a; b)$ và $(b; a)$ khi gieo $2$ xúc xắc (hoặc rút có hoàn lại $2$ lần):** Cặp $(1; 2)$ và $(2; 1)$ là **$2$ kết quả khác nhau** trong $\Omega$ có $36$ phần tử.
3. **Nhầm rút *có hoàn lại* với rút *không hoàn lại* (hoặc nhầm điều kiện $\Delta \ge 0$ thành $\Delta > 0$):** Luôn đọc kỹ xem thẻ rút xong có bỏ lại vào hộp không, và phương trình bậc hai *"có nghiệm thực"* là $\Delta \ge 0$ (lấy cả nghiệm kép!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tung đồng xu)
Tung một đồng xu cân đối, đồng chất $3$ lần liên tiếp. Tính xác suất của biến cố $A$: *"Có đúng $2$ lần xuất hiện mặt ngửa"* (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Ký hiệu `S` là mặt sấp, `N` là mặt ngửa. Không gian mẫu gồm $2^3 = 8$ kết quả đồng khả năng:
  $$\Omega = \{SSS,\; SSN,\; SNS,\; NSS,\; SNN,\; NSN,\; NNS,\; NNN\} \Rightarrow n(\Omega) = 8$$
- Các kết quả thuận lợi cho biến cố $A$ (có đúng $2$ chữ `N`) là:
  $$A = \{SNN,\; NSN,\; NNS\} \Rightarrow n(A) = 3$$
- Xác suất của biến cố $A$ là: $P(A) = \dfrac{3}{8} = 0{,}375$.
- **Đáp số:** `0,375` *(Bẫy: chia thành $4$ trường hợp $\{0, 1, 2, 3\}$ mặt ngửa rồi tính nhầm thành `0,25`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy thứ tự cặp khi gieo $2$ con xúc xắc)
Gieo đồng thời hai con xúc xắc cân đối và đồng chất (một con màu đỏ, một con màu xanh). Xét biến cố $B$: *"Tổng số chấm xuất hiện trên hai con xúc xắc là một số nguyên tố"*. Biết xác suất $P(B) = \dfrac{a}{b}$ với $\dfrac{a}{b}$ là phân số tối giản ($a, b \in \mathbb{N}^*$), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Mỗi kết quả là một cặp $(x; y)$ với $x, y \in \{1; 2; 3; 4; 5; 6\}$, nên $n(\Omega) = 6 \cdot 6 = 36$.
- Tổng số chấm $x + y$ nằm trong đoạn $[2; 12]$. Các số nguyên tố trong đoạn này là **$2,\; 3,\; 5,\; 7,\; 11$** *(lưu ý: $9$ là hợp số, không phải số nguyên tố!)*.
- Liệt kê các cặp $(x; y)$ thuận lợi cho biến cố $B$:
  + Tổng $= 2$: $(1; 1)$ $\longrightarrow 1$ cặp.
  + Tổng $= 3$: $(1; 2),\; (2; 1)$ $\longrightarrow 2$ cặp.
  + Tổng $= 5$: $(1; 4),\; (4; 1),\; (2; 3),\; (3; 2)$ $\longrightarrow 4$ cặp.
  + Tổng $= 7$: $(1; 6),\; (6; 1),\; (2; 5),\; (5; 2),\; (3; 4),\; (4; 3)$ $\longrightarrow 6$ cặp.
  + Tổng $= 11$: $(5; 6),\; (6; 5)$ $\longrightarrow 2$ cặp.
- Suy ra $n(B) = 1 + 2 + 4 + 6 + 2 = 15$.
- Xác suất $P(B) = \dfrac{15}{36} = \dfrac{5}{12}$, suy ra $a = 5$ và $b = 12$. Vậy $a + b = 5 + 12 = 17$.
- **Đáp số:** `17` *(Bẫy: quên đổi chỗ $(x; y) \ne (y; x)$, hoặc tính nhầm tổng bằng $9$ là số nguyên tố).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Rút thẻ CÓ hoàn lại)
Một hộp đựng $5$ tấm thẻ giống nhau được đánh số từ $1$ đến $5$. Bạn An rút ngẫu nhiên lần lượt $2$ tấm thẻ theo quy tắc: rút thẻ thứ nhất, **xem số rồi bỏ lại vào hộp**, xóc đều rồi rút tiếp thẻ thứ hai. Tính xác suất để **tổng hai số trên hai tấm thẻ rút được là một số chẵn** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì thẻ rút ra xong được **bỏ lại vào hộp** (rút có hoàn lại), mỗi lần rút đều có $5$ khả năng, nên số phần tử không gian mẫu là:
  $$n(\Omega) = 5 \cdot 5 = 25$$
- Để tổng hai số là số chẵn, hai số rút được phải **cùng chẵn** hoặc **cùng lẻ**:
  + Cả $2$ lần đều rút được số lẻ (từ tập $\{1; 3; 5\}$): có $3 \cdot 3 = 9$ kết quả *(có tính cả $(1; 1), (3; 3), (5; 5)$)*.
  + Cả $2$ lần đều rút được số chẵn (từ tập $\{2; 4\}$): có $2 \cdot 2 = 4$ kết quả *(có tính cả $(2; 2), (4; 4)$)*.
- Số kết quả thuận lợi là $n(C) = 9 + 4 = 13$.
- Xác suất cần tìm là: $P(C) = \dfrac{13}{25} = 0{,}52$.
- **Đáp số:** `0,52` *(Bẫy: nhầm sang rút không hoàn lại sẽ tính sai thành $\dfrac{3\cdot 2 + 2\cdot 1}{5\cdot 4} = 0{,}4$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xác suất phương trình bậc hai có nghiệm)
Gieo một con xúc xắc cân đối đồng chất $2$ lần liên tiếp. Gọi $b$ là số chấm xuất hiện ở lần gieo thứ nhất và $c$ là số chấm xuất hiện ở lần gieo thứ hai. Xét biến cố $D$: *"Phương trình bậc hai $x^2 + bx + c = 0$ có **nghiệm thực**"*. Biết $P(D) = \dfrac{m}{n}$ với $\dfrac{m}{n}$ là phân số tối giản ($m, n \in \mathbb{N}^*$), tính tổng $m + n$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Không gian mẫu có $n(\Omega) = 6 \cdot 6 = 36$ cặp $(b; c)$ với $b, c \in \{1; 2; 3; 4; 5; 6\}$.
- Phương trình $x^2 + bx + c = 0$ có nghiệm thực khi và chỉ khi $\Delta = b^2 - 4c \ge 0 \Leftrightarrow c \le \dfrac{b^2}{4}$.
- Xét từng giá trị của $b \in \{1; 2; 3; 4; 5; 6\}$:
  + $b = 1 \Rightarrow c \le \dfrac{1}{4}$: có $0$ giá trị $c$.
  + $b = 2 \Rightarrow c \le 1$: có $1$ giá trị ($c = 1$).
  + $b = 3 \Rightarrow c \le \dfrac{9}{4} = 2{,}25$: có $2$ giá trị ($c \in \{1; 2\}$).
  + $b = 4 \Rightarrow c \le 4$: có $4$ giá trị ($c \in \{1; 2; 3; 4\}$).
  + $b = 5 \Rightarrow c \le \dfrac{25}{4} = 6{,}25$: nhận tất cả $6$ giá trị ($c \in \{1; 2; 3; 4; 5; 6\}$).
  + $b = 6 \Rightarrow c \le 9$: nhận tất cả $6$ giá trị ($c \in \{1; 2; 3; 4; 5; 6\}$).
- Số kết quả thuận lợi cho biến cố $D$ là: $n(D) = 0 + 1 + 2 + 4 + 6 + 6 = 19$.
- Xác suất $P(D) = \dfrac{19}{36}$ (đã tối giản), nên $m = 19,\; n = 36$. Vậy $m + n = 19 + 36 = 55$.
- **Đáp số:** `55` *(Bẫy: dùng nhầm $\Delta > 0$ sẽ bỏ mất hai cặp $(2; 1)$ và $(4; 4)$ có nghiệm kép, tính sai còn $17 + 36 = 53$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 26 – Dạng 01: Không gian mẫu, Biến cố & Định nghĩa cổ điển của xác suất (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: không gian mẫu tôi lập đã đảm bảo đồng khả năng chưa, có đếm đủ cặp đảo thứ tự (x; y) và (y; x) khi gieo 2 xúc xắc không, có phân biệt đúng rút có hoàn lại và không hoàn lại không, hay ở Câu 4 có lấy cả dấu "=" trong Δ >= 0 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán gieo 2 con xúc xắc tính xác suất tích số chấm chia hết cho 6 để tôi luyện tiếp.
```
