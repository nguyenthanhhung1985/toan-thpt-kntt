# 🔹 Bài 04 – Dạng 01: Miền nghiệm hệ BPT & Tìm GTLN / GTNN của $F(x; y)$

> **Mục tiêu:** Xác định chính xác miền đa giác nghiệm của hệ bất phương trình bậc nhất hai ẩn, tìm đúng tọa độ tất cả các đỉnh (không lấy nhầm đỉnh ngoài miền nghiệm) để tính GTLN/GTNN hoặc diện tích miền nghiệm.

---

## 1. Quy trình giải chuẩn (4 bước)
Cho hệ bất phương trình bậc nhất hai ẩn và hàm mục tiêu $F(x; y) = Ax + By$:
- **Bước 1 (Vẽ từng đường bờ và gạch bỏ phần sai):** Trên cùng một mặt phẳng tọa độ $Oxy$, vẽ lần lượt từng đường thẳng bờ $d_i$ và gạch bỏ nửa mặt phẳng không thỏa mãn bất phương trình thứ $i$.
- **Bước 2 (Khoanh vùng miền nghiệm $(S)$):** Phần **trắng hoàn toàn** (không bị gạch bởi bất kỳ bất phương trình nào) chính là miền nghiệm $(S)$ của hệ.
- **Bước 3 (Tìm tọa độ các đỉnh bao quanh $(S)$):** Giải từng cặp phương trình đường thẳng cắt nhau tạo thành đỉnh của miền $(S)$. **Bắt buộc thay thử từng đỉnh vừa tìm vào tất cả các bất phương trình trong hệ** để chắc chắn không lấy nhầm giao điểm nằm ngoài miền nghiệm.
- **Bước 4 (Tính $F(x; y)$ tại các đỉnh và kết luận):** Khi $(S)$ là miền đa giác lồi khép kín, GTLN và GTNN của $F(x; y)$ luôn đạt tại một trong các đỉnh của đa giác.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm giao điểm nằm NGOÀI miền nghiệm:** Vẽ hình phác thảo không cẩn thận nên gom luôn giao điểm của đường thẳng với trục $Ox, Oy$ dù điểm đó vi phạm một bất phương trình khác trong hệ.
2. **Kiểm tra thiếu bất phương trình khi thử điểm thuộc miền nghiệm:** Một điểm chỉ thuộc miền nghiệm của hệ khi nó thỏa mãn **đồng thời tất cả** các bất phương trình (chỉ cần sai 1 dòng là loại ngay!).
3. **Thử sót đỉnh trong bài toán chứa tham số $m$:** Khi cho giá trị cực trị tại một đỉnh bằng số cho trước để tìm $m$, phải thay ngược $m$ vào các đỉnh còn lại để kiểm tra xem có đỉnh nào vượt quá (làm đổi GTLN/GTNN) không.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho hệ bất phương trình $\begin{cases} 2x - y \le 3 \\ x + 2y \ge 4 \\ y \le 3 \end{cases}$. Trong 4 điểm $A(1; 2)$, $B(3; 1)$, $C(0; 2)$ và $D(4; 3)$, có bao nhiêu điểm **thuộc** miền nghiệm của hệ bất phương trình đã cho?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Lần lượt thay tọa độ từng điểm vào cả $3$ bất phương trình:
  + Điểm $A(1; 2)$: $2(1) - 2 = 0 \le 3$ (Đúng); $1 + 2(2) = 5 \ge 4$ (Đúng); $2 \le 3$ (Đúng) $\rightarrow$ **Thuộc**.
  + Điểm $B(3; 1)$: $2(3) - 1 = 5 \le 3$ (Sai ngay từ BPT đầu) $\rightarrow$ Loại.
  + Điểm $C(0; 2)$: $2(0) - 2 = -2 \le 3$ (Đúng); $0 + 2(2) = 4 \ge 4$ (Đúng, có dấu `=`); $2 \le 3$ (Đúng) $\rightarrow$ **Thuộc**.
  + Điểm $D(4; 3)$: $2(4) - 3 = 5 \le 3$ (Sai) $\rightarrow$ Loại.
- Vậy có $2$ điểm thuộc miền nghiệm là $A$ và $C$.
- **Đáp số:** `2` *(Bẫy: quên dấu `=` ở $x + 2y \ge 4$ sẽ loại nhầm điểm $C(0; 2)$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đỉnh nằm ngoài miền nghiệm)
Tìm giá trị lớn nhất của biểu thức $F(x; y) = 5x + 2y$ với $(x; y)$ thỏa mãn hệ bất phương trình:
$$\begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \le 4 \\ 3x + y \le 6 \end{cases}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Biểu diễn miền nghiệm trên góc phần tư thứ nhất ($x \ge 0,\; y \ge 0$), ta thu được miền tứ giác $OABC$ với các đỉnh:
  + $O(0; 0)$
  + $A(0; 4)$ (giao của $x = 0$ và $x + y = 4$; kiểm tra thấy $3\cdot 0 + 4 = 4 \le 6$, thỏa mãn).
  + $B(1; 3)$ (nghiệm của hệ $\begin{cases} x + y = 4 \\ 3x + y = 6 \end{cases}$).
  + $C(2; 0)$ (giao của $y = 0$ và $3x + y = 6$; kiểm tra thấy $2 + 0 = 2 \le 4$, thỏa mãn).
  *(Lưu ý: các giao điểm $(4; 0)$ và $(0; 6)$ vi phạm một BPT còn lại nên bị loại).*
- Tính $F(x; y) = 5x + 2y$ tại $4$ đỉnh của miền nghiệm:
  + $F(0; 0) = 0$
  + $F(0; 4) = 8$
  + $F(1; 3) = 5\cdot 1 + 2\cdot 3 = 11$
  + $F(2; 0) = 10$
- **Đáp số:** `11` *(Bẫy: không kiểm tra điều kiện mà lấy nhầm giao điểm $(4; 0)$ thay vào $F$ sẽ ra sai thành `20`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Ứng dụng hình học tính Diện tích)
Trên mặt phẳng tọa độ $Oxy$, tính **diện tích** miền nghiệm của hệ bất phương trình:
$$\begin{cases} x \ge 0 \\ y \ge 0 \\ x + y \le 6 \\ x - y \le 2 \end{cases}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Xác định các đỉnh của tứ giác miền nghiệm $OABC$:
  + $O(0; 0)$
  + $A(0; 6)$ (giao của $x = 0$ và $x + y = 6$; kiểm tra $0 - 6 = -6 \le 2$, thỏa mãn).
  + $B(4; 2)$ (nghiệm của hệ $\begin{cases} x + y = 6 \\ x - y = 2 \end{cases}$).
  + $C(2; 0)$ (giao của $y = 0$ và $x - y = 2$; kiểm tra $2 + 0 = 2 \le 6$, thỏa mãn).
- Gọi $D(6; 0)$ là giao điểm của đường thẳng $x + y = 6$ với trục $Ox$. Khi đó tứ giác $OABC$ chính là tam giác vuông $OAD$ bỏ đi phần tam giác $CBD$:
  + $S_{\triangle OAD} = \dfrac{1}{2} \cdot OA \cdot OD = \dfrac{1}{2} \cdot 6 \cdot 6 = 18$.
  + $\triangle CBD$ có đáy $CD = 6 - 2 = 4$ (nằm trên $Ox$) và chiều cao là tung độ của $B$ bằng $y_B = 2 \Rightarrow S_{\triangle CBD} = \dfrac{1}{2} \cdot 4 \cdot 2 = 4$.
- Vậy diện tích miền nghiệm là $S_{OABC} = 18 - 4 = 14$.
- **Đáp số:** `14`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $m$)
Cho $(x; y)$ là nghiệm của hệ bất phương trình $\begin{cases} x \ge 0 \\ y \ge 0 \\ x + 2y \le 6 \\ 2x + y \le 6 \end{cases}$. Tìm giá trị của tham số $m$ sao cho giá trị lớn nhất của biểu thức $F(x; y) = x + my$ trên miền nghiệm của hệ bằng $9$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm $4$ đỉnh của tứ giác miền nghiệm:
  + $O(0; 0) \Rightarrow F(0; 0) = 0$.
  + $A(0; 3) \Rightarrow F(0; 3) = 3m$.
  + $B(2; 2)$ (giao của $x + 2y = 6$ và $2x + y = 6$) $\Rightarrow F(2; 2) = 2 + 2m$.
  + $C(3; 0) \Rightarrow F(3; 0) = 3$.
- Nhận xét: Nếu $m \le 0$ thì $3m \le 0$ và $2 + 2m \le 2$, khi đó $\max F = 3 \ne 9$ (loại). Vậy bắt buộc $m > 0$.
- Khi $m > 0$, giá trị lớn nhất của $F$ chỉ có thể rơi vào $A(0; 3)$ hoặc $B(2; 2)$ (hoặc $C(3; 0)$ nhưng $3 < 9$):
  + Nếu $\max F = F(0; 3) = 9 \Rightarrow 3m = 9 \Leftrightarrow m = 3$. Thử lại với $m = 3$: $F(2; 2) = 2 + 6 = 8 < 9$ và $F(3; 0) = 3 < 9$ (**Thỏa mãn**!).
  + Nếu $\max F = F(2; 2) = 9 \Rightarrow 2 + 2m = 9 \Leftrightarrow m = 3{,}5$. Thử lại với $m = 3{,}5$: $F(0; 3) = 3 \cdot 3{,}5 = 10{,}5 > 9$ (**Loại**, vì lúc này GTLN là $10{,}5$ chứ không phải $9$!).
- Vậy giá trị duy nhất thỏa mãn là $m = 3$.
- **Đáp số:** `3` *(Bẫy: giải $2 + 2m = 9$ ra `3,5` mà quên kiểm tra lại xem tại đỉnh $A(0; 3)$ có vượt quá $9$ không).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 04 – Dạng 01: Miền nghiệm hệ BPT & GTLN/GTNN (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay xem tôi có lấy nhầm giao điểm nằm ngoài miền nghiệm không, có kiểm tra thiếu BPT nào trong hệ không, hoặc ở Câu 4 có quên thử lại tham số m vào các đỉnh còn lại không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính diện tích miền nghiệm hoặc tìm GTLN/GTNN mới để tôi luyện tiếp.
```
