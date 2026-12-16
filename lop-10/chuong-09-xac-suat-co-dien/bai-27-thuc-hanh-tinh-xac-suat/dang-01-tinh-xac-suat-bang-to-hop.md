# 🔹 Bài 27 – Dạng 01: Tính xác suất bằng Tổ hợp, Chỉnh hợp & Hoán vị

> **Mục tiêu:** Đồng bộ chuẩn xác cách đếm cho $n(\Omega)$ và $n(A)$ (dùng $C_n^k$, $A_n^k$, $P_n$), giải thành thạo các bài toán xếp hàng có điều kiện, lập số ngẫu nhiên và xác suất hình học trên đa giác đều.

---

## 1. Quy trình 3 bước tính xác suất kết hợp Đại số tổ hợp
- **Bước 1 (Chọn đúng phép đếm ĐỒNG BỘ cho cả $\Omega$ và $A$):**
  + **Rút đồng thời / chọn nhóm không phân biệt vai trò:** Dùng **Tổ hợp ($C_n^k$)** cho cả $n(\Omega)$ và $n(A)$.
  + **Xếp hàng / chọn có phân biệt thứ tự, chức vụ / lập số tự nhiên:** Dùng **Hoán vị ($P_n$)**, **Chỉnh hợp ($A_n^k$)** hoặc **Quy tắc nhân** cho cả $n(\Omega)$ và $n(A)$.
- **Bước 2 (Tính $n(\Omega)$ và $n(A)$):**
  + Với bài xếp hàng đứng cạnh nhau: nhớ áp dụng kỹ thuật **"buộc nhóm"** và **nhân thêm hoán vị nội bộ**.
  + Với bài chọn $3$ đỉnh của đa giác đều $2n$ đỉnh nội tiếp đường tròn tâm $O$:
    - **Tam giác vuông:** Có $1$ cạnh là đường kính ($n$ đường kính $\times (2n - 2)$ đỉnh còn lại).
    - **Tam giác tù:** Cả $3$ đỉnh nằm trong cùng một nửa đường tròn (chọn $1$ đỉnh đầu cung theo chiều quay $\times C_{n - 1}^2$ cách chọn $2$ đỉnh còn lại trong $n - 1$ đỉnh kế tiếp).
- **Bước 3 (Rút gọn phân số hoặc đổi thập phân):** Tính $P(A) = \dfrac{n(A)}{n(\Omega)}$ và kiểm tra lại xem $0 \le P(A) \le 1$ hay không.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lệch pha cách đếm giữa $n(\Omega)$ và $n(A)$:** Tính $n(\Omega)$ bằng Tổ hợp ($C_n^k$ — không thứ tự) nhưng lại đi tính $n(A)$ bằng Chỉnh hợp ($A_n^k$ — có thứ tự), khiến kết quả xác suất sai (thậm chí $> 1$!).
2. **Quên nhân $m!$ hoán vị nội bộ khi buộc nhóm xếp hàng:** Dẫn tới tử số $n(A)$ bị nhỏ hơn thực tế $m!$ lần.
3. **Đếm thiếu hoặc đếm thừa tam giác tù trên đa giác đều $2n$ đỉnh:** Nếu chọn tới $n$ đỉnh tiếp theo thay vì $(n - 1)$ đỉnh sẽ đếm lẫn cả tam giác vuông!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Một hộp chứa $6$ viên bi đỏ và $4$ viên bi xanh có cùng kích thước và khối lượng. Lấy ngẫu nhiên đồng thời $3$ viên bi từ hộp. Tính xác suất để $3$ viên bi lấy được gồm **$2$ viên bi đỏ và $1$ viên bi xanh** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Lấy ngẫu nhiên đồng thời $3$ viên bi trong tổng số $10$ viên bi, số phần tử không gian mẫu là:
  $$n(\Omega) = C_{10}^3 = 120$$
- Số cách lấy được $2$ bi đỏ (từ $6$ bi đỏ) và $1$ bi xanh (từ $4$ bi xanh) là:
  $$n(A) = C_6^2 \cdot C_4^1 = 15 \cdot 4 = 60$$
- Xác suất cần tìm là: $P(A) = \dfrac{60}{120} = 0{,}5$.
- **Đáp số:** `0,5` *(Bẫy: cộng nhầm $C_6^2 + C_4^1 = 19$ thay vì nhân).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy quên hoán vị nội bộ khi xếp hàng)
Xếp ngẫu nhiên $5$ học sinh gồm $2$ nam và $3$ nữ thành một hàng ngang. Tính xác suất để **cả $3$ học sinh nữ đứng cạnh nhau** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Số cách xếp ngẫu nhiên $5$ học sinh thành một hàng ngang là:
  $$n(\Omega) = 5! = 120$$
- Áp dụng kỹ thuật buộc nhóm cho biến cố $A$ (*"cả $3$ học sinh nữ đứng cạnh nhau"*):
  + Buộc $3$ bạn nữ thành $1$ khối, xếp cùng với $2$ bạn nam (tổng $3$ phần tử): có $3! = 6$ cách.
  + Hoán vị nội bộ $3$ bạn nữ bên trong khối đó: có $3! = 6$ cách.
  + Suy ra $n(A) = 3! \cdot 3! = 6 \cdot 6 = 36$.
- Xác suất cần tìm là: $P(A) = \dfrac{36}{120} = 0{,}3$.
- **Đáp số:** `0,3` *(Bẫy: quên nhân $3!$ hoán vị nội bộ $3$ bạn nữ sẽ ra sai thành $\dfrac{6}{120} = 0{,}05$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chọn ngẫu nhiên số tự nhiên chia hết cho $5$)
Từ tập hợp chữ số $A = \{0; 1; 2; 3; 4; 5\}$, viết ngẫu nhiên một số tự nhiên có $4$ chữ số đôi một khác nhau. Tính xác suất để số viết được **chia hết cho $5$** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi số tự nhiên gồm $4$ chữ số đôi một khác nhau là $\overline{abcd}$ ($a \ne 0$).
- Tính $n(\Omega)$:
  + Chọn $a \in A \setminus \{0\}$: có $5$ cách.
  + Chọn $3$ chữ số còn lại $b, c, d$ từ $5$ chữ số còn lại (được lấy `0`): có $A_5^3 = 60$ cách.
  + Vậy $n(\Omega) = 5 \cdot 60 = 300$.
- Tính $n(B)$ với $B$: *"Số tạo thành chia hết cho $5$"* ($d \in \{0; 5\}$, tách $2$ trường hợp):
  + **Trường hợp 1 ($d = 0$):** $a$ có $5$ cách, $b$ có $4$ cách, $c$ có $3$ cách $\Rightarrow 5 \cdot 4 \cdot 3 = 60$ số.
  + **Trường hợp 2 ($d = 5$):** $a$ có $4$ cách ($\ne 0, 5$), $b$ có $4$ cách, $c$ có $3$ cách $\Rightarrow 4 \cdot 4 \cdot 3 = 48$ số.
  + Vậy $n(B) = 60 + 48 = 108$.
- Xác suất cần tìm là: $P(B) = \dfrac{108}{300} = 0{,}36$.
- **Đáp số:** `0,36` *(Bẫy: quên điều kiện $a \ne 0$ khi tính $n(\Omega) = A_6^4 = 360$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xác suất tam giác tù trên đa giác đều $12$ đỉnh)
Cho một đa giác đều $12$ đỉnh nội tiếp đường tròn tâm $O$. Chọn ngẫu nhiên $3$ đỉnh trong $12$ đỉnh của đa giác đó. Gọi $P$ là xác suất để $3$ đỉnh được chọn tạo thành một **tam giác tù**. Biết $P = \dfrac{a}{b}$ với $\dfrac{a}{b}$ là phân số tối giản ($a, b \in \mathbb{N}^*$), tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Số cách chọn ngẫu nhiên $3$ đỉnh bất kỳ trong $12$ đỉnh là: $n(\Omega) = C_{12}^3 = 220$.
- Một tam giác có $3$ đỉnh nằm trên đường tròn tâm $O$ là **tam giác tù** khi và chỉ khi cả $3$ đỉnh cùng nằm gọn trong **một nửa đường tròn** (không chứa hai đầu mút của một đường kính, tức góc chắn cung lớn hơn $180^\circ$).
- Đánh số các đỉnh theo chiều kim đồng hồ từ $1$ đến $12$:
  + Chọn $1$ đỉnh làm **đỉnh bắt đầu** của cung nhỏ hơn nửa đường tròn: có $12$ cách chọn.
  + Để hai đỉnh còn lại cùng nằm trên phần cung có độ dài nhỏ hơn nửa đường tròn tính từ đỉnh đó theo chiều kim đồng hồ (trừ đỉnh đối diện xuyên tâm vì đỉnh đó tạo tam giác vuông!), ta phải chọn $2$ đỉnh từ **$5$ đỉnh kế tiếp** ($12 / 2 - 1 = 5$ đỉnh): có $C_5^2 = 10$ cách.
  + Chú ý: Mỗi tam giác tù chỉ có **duy nhất $1$ đỉnh bắt đầu** như vậy nên hoàn toàn **không bị đếm lặp**.
- Vậy số tam giác tù tạo thành là: $n(A) = 12 \cdot 10 = 120$.
  *(Kiểm tra thêm: có $6\cdot 10 = 60$ tam giác vuông và $220 - 120 - 60 = 40$ tam giác nhọn).*
- Xác suất cần tìm là: $P = \dfrac{120}{220} = \dfrac{6}{11}$, suy ra $a = 6$ và $b = 11$. Vậy $a + b = 6 + 11 = 17$.
- **Đáp số:** `17`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 27 – Dạng 01: Tính xác suất bằng Tổ hợp, Chỉnh hợp & Hoán vị (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: cách đếm n(Ω) và n(A) đã đồng bộ (cùng tổ hợp hoặc cùng có thứ tự) chưa, ở Câu 2 tôi có nhớ nhân hoán vị nội bộ không, hay ở Câu 4 có loại đúng đỉnh đối xứng qua tâm khi đếm tam giác tù không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính xác suất tạo thành tam giác cân hoặc tam giác vuông trên đa giác đều 12 đỉnh để tôi luyện tiếp.
```
