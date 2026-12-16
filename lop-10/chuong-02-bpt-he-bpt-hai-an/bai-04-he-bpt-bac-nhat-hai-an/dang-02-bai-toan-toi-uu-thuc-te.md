# 🔹 Bài 04 – Dạng 02: Bài toán Tối ưu hóa thực tế

> **Mục tiêu:** Chuyển hóa chính xác dữ kiện văn bản thực tế thành hệ bất phương trình ràng buộc, thiết lập hàm lợi nhuận/chi phí và xử lý được cả tình huống đỉnh tối ưu ra số lẻ khi sản phẩm bắt buộc là số nguyên.

---

## 1. Quy trình 5 bước giải bài toán thực tế
- **Bước 1 (Đặt ẩn và điều kiện thực tế):** Gọi $x, y$ là số lượng hai đối tượng cần tìm, kèm điều kiện **$x \ge 0, y \ge 0$** (và ghi chú thêm $x, y \in \mathbb{N}$ nếu là số cái, số chuyến xe, số sản phẩm rời rạc).
- **Bước 2 (Chuyển từ khóa thành bất phương trình):**
  + *"tối đa / không quá / nhiều nhất / trong giới hạn có..."* $\longrightarrow$ dấu **`<=`**
  + *"tối thiểu / ít nhất / không dưới / đạt chuẩn..."* $\longrightarrow$ dấu **`>=`**
- **Bước 3 (Lập hàm mục tiêu $L(x; y)$ hoặc $T(x; y)$):** Biểu thị tổng lợi nhuận (cần **tối đa**) hoặc tổng chi phí (cần **tối thiểu**) theo $x, y$.
- **Bước 4 (Tìm miền nghiệm và tất cả các đỉnh):** Chú ý:
  + Nếu toàn hệ dấu `<=`, miền nghiệm thường là đa giác khép kín tựa vào $Ox, Oy$.
  + Nếu toàn hệ dấu `>=` (bài toán chi phí tối thiểu), miền nghiệm là **miền không bị chặn** nằm phía trên-phải; GTNN vẫn đạt tại một trong các đỉnh góc dưới của đường biên!
- **Bước 5 (Kiểm tra tính nguyên nếu đề yêu cầu & Kết luận):** Nếu đỉnh tối ưu có tọa độ phân số mà $x, y$ phải là số nguyên, hãy kiểm tra các **điểm có tọa độ nguyên nằm sát vùng đỉnh nhất** bên trong miền nghiệm.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện $x \ge 0, y \ge 0$ (hoặc bỏ sót ràng buộc phụ "ít nhất..."):** Khiến miền nghiệm bị thiếu bờ, mất đỉnh hoặc lấy nhầm giá trị âm.
2. **Đặt ngược dấu `<=` với `>=` ở bài toán chi phí tối thiểu:** Dùng nhầm `<=` cho nhu cầu *"ít nhất $8$ đơn vị đạm"* làm miền nghiệm dính về $O(0; 0)$ và ra chi phí bằng `0`!
3. **Làm tròn ẩu khi đỉnh ra số thập phân trong bài toán nguyên:** Ví dụ đỉnh là $(3{,}8;\; 3{,}8)$ không thể làm tròn lên $(4; 4)$ (vì vượt giới hạn nguyên liệu!), mà làm tròn xuống $(3; 3)$ cũng chưa chắc tối ưu bằng điểm nguyên $(5; 2)$ nằm sát biên!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Lợi nhuận trồng trọt)
Một nông trại dự định trồng hai loại cây là đậu xanh và ngô trên diện tích tối đa $8\text{ ha}$. Nếu trồng đậu xanh thì cần $20$ ngày công/ha và thu lãi $4$ triệu đồng/ha; nếu trồng ngô thì cần $30$ ngày công/ha và thu lãi $5$ triệu đồng/ha. Biết nông trại có tối đa $180$ ngày công. Hỏi số tiền lãi lớn nhất nông trại có thể thu được là bao nhiêu triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $x, y$ ($x \ge 0,\; y \ge 0$) lần lượt là diện tích trồng đậu xanh và ngô (đơn vị: ha).
- Hệ bất phương trình ràng buộc:
  $$\begin{cases} x \ge 0,\; y \ge 0 \\ x + y \le 8 \text{ (diện tích)} \\ 20x + 30y \le 180 \Leftrightarrow 2x + 3y \le 18 \text{ (ngày công)} \end{cases}$$
  và hàm tiền lãi cần tối đa: $L(x; y) = 4x + 5y$ (triệu đồng).
- Các đỉnh của miền tứ giác nghiệm là:
  + $O(0; 0) \Rightarrow L(0; 0) = 0$.
  + $A(0; 6)$ (giao của $x = 0$ và $2x + 3y = 18$) $\Rightarrow L(0; 6) = 30$.
  + $B(6; 2)$ (giao của $x + y = 8$ và $2x + 3y = 18$) $\Rightarrow L(6; 2) = 4\cdot 6 + 5\cdot 2 = 34$.
  + $C(8; 0)$ (giao của $y = 0$ và $x + y = 8$) $\Rightarrow L(8; 0) = 32$.
- **Đáp số:** `34` *(Bẫy: lấy nhầm $(0; 8)$ hoặc $(9; 0)$ nằm ngoài miền nghiệm sẽ ra sai).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy bài toán Chi phí tối thiểu dùng dấu $\ge$)
Một trang trại cần pha trộn hai loại thức ăn gia súc $X$ và $Y$. Mỗi kg loại $X$ giá $30$ nghìn đồng, chứa $2$ đơn vị đạm và $1$ đơn vị chất xơ. Mỗi kg loại $Y$ giá $20$ nghìn đồng, chứa $1$ đơn vị đạm và $2$ đơn vị chất xơ. Để đạt chuẩn dinh dưỡng mỗi ngày, khẩu phần ăn cần **ít nhất $8$ đơn vị đạm** và **ít nhất $10$ đơn vị chất xơ**. Hỏi chi phí mua thức ăn **thấp nhất** mỗi ngày là bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $x, y$ ($x \ge 0,\; y \ge 0$) lần lượt là khối lượng thức ăn loại $X$ và $Y$ (đơn vị: kg).
- Hệ bất phương trình ràng buộc (chú ý từ khóa **"ít nhất"** tương ứng dấu `>=`):
  $$\begin{cases} x \ge 0,\; y \ge 0 \\ 2x + y \ge 8 \text{ (lượng đạm)} \\ x + 2y \ge 10 \text{ (lượng chất xơ)} \end{cases}$$
  và hàm chi phí cần tối thiểu: $T(x; y) = 30x + 20y$ (nghìn đồng).
- Vẽ miền nghiệm nằm ở phần trên-phải (miền không bị chặn), ta tìm được $3$ đỉnh ở biên dưới:
  + $A(0; 8)$ (giao của $x = 0$ và $2x + y = 8$; kiểm tra $0 + 2\cdot 8 = 16 \ge 10$, thỏa mãn) $\Rightarrow T(0; 8) = 160$.
  + $B(2; 4)$ (giao của $2x + y = 8$ và $x + 2y = 10$) $\Rightarrow T(2; 4) = 30\cdot 2 + 20\cdot 4 = 140$.
  + $C(10; 0)$ (giao của $y = 0$ và $x + 2y = 10$; kiểm tra $2\cdot 10 + 0 = 20 \ge 8$, thỏa mãn) $\Rightarrow T(10; 0) = 300$.
- **Đáp số:** `140` *(Bẫy: lấy nhầm giao điểm $(0; 5)$ với $x + 2y = 10$ sẽ bị thiếu đạm $5 < 8$ và tính sai thành `100`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hệ có thêm ràng buộc hợp đồng)
Một phân xưởng sản xuất hai mẫu túi xách: mẫu $A$ và mẫu $B$. Để may một túi mẫu $A$ cần $1\text{ m}^2$ da, $2$ giờ công và lãi $150$ nghìn đồng; để may một túi mẫu $B$ cần $2\text{ m}^2$ da, $1$ giờ công và lãi $180$ nghìn đồng. Mỗi ngày phân xưởng có tối đa $10\text{ m}^2$ da và $11$ giờ công; đồng thời theo hợp đồng tối thiểu mỗi ngày phải may ít nhất $1$ túi mẫu $A$ và $1$ túi mẫu $B$. Hỏi số tiền lãi cao nhất mỗi ngày phân xưởng thu được là bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $x, y$ lần lượt là số túi mẫu $A$ và mẫu $B$ sản xuất mỗi ngày ($x, y \in \mathbb{N}$).
- Do ràng buộc hợp đồng tối thiểu, ta có $x \ge 1$ và $y \ge 1$ (chứ không phải $\ge 0$!). Hệ bất phương trình đầy đủ là:
  $$\begin{cases} x \ge 1,\; y \ge 1 \\ x + 2y \le 10 \text{ (lượng da)} \\ 2x + y \le 11 \text{ (giờ công)} \end{cases}$$
  và hàm lợi nhuận: $L(x; y) = 150x + 180y$ (nghìn đồng).
- Tìm $4$ đỉnh của miền tứ giác nghiệm:
  + $M(1; 1) \Rightarrow L(1; 1) = 330$.
  + $N(1; 4{,}5)$ (giao của $x = 1$ và $x + 2y = 10$) $\Rightarrow L(1; 4{,}5) = 960$ *(thực tế nguyên $y = 4$ cho $870$)*.
  + $P(4; 3)$ (giao của $x + 2y = 10$ và $2x + y = 11$) $\Rightarrow L(4; 3) = 150\cdot 4 + 180\cdot 3 = 1140$ (nguyên đẹp!).
  + $Q(5; 1)$ (giao của $y = 1$ và $2x + y = 11$) $\Rightarrow L(5; 1) = 150\cdot 5 + 180\cdot 1 = 930$.
- **Đáp số:** `1140`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Nghiệm nguyên thực tế khi đỉnh bị lẻ)
Một xưởng thủ công sản xuất hai loại sản phẩm nguyên chiếc: lọ hoa và đĩa gốm. Để làm một lọ hoa cần $3\text{ kg}$ đất sét và $2$ giờ nung; để làm một đĩa gốm cần $2\text{ kg}$ đất sét và $3$ giờ nung. Mỗi ngày xưởng có tối đa $19\text{ kg}$ đất sét và $19$ giờ nung. Biết tiền lãi bán một lọ hoa là $100$ nghìn đồng và một đĩa gốm là $90$ nghìn đồng. Hỏi số tiền lãi **cao nhất** xưởng có thể thu được mỗi ngày là bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $x, y$ ($x, y \in \mathbb{N}$) là số lọ hoa và số đĩa gốm làm mỗi ngày.
- Hệ bất phương trình ràng buộc:
  $$\begin{cases} x \ge 0,\; y \ge 0,\; x, y \in \mathbb{N} \\ 3x + 2y \le 19 \\ 2x + 3y \le 19 \end{cases}$$
  và hàm tiền lãi: $L(x; y) = 100x + 90y$ (nghìn đồng).
- Tìm các đỉnh lý thuyết của tứ giác nghiệm: $O(0; 0)$, $A\left(0; \dfrac{19}{3}\right)$, $B\left(\dfrac{19}{5}; \dfrac{19}{5}\right) = (3{,}8;\; 3{,}8)$, $C\left(\dfrac{19}{3}; 0\right)$.
- Vì $x, y$ phải là **số nguyên** nên đỉnh $B(3{,}8;\; 3{,}8)$ không dùng được trực tiếp (không được lấy $(4; 4)$ vì $3\cdot 4 + 2\cdot 4 = 20 > 19$!).
- Do lọ hoa ($x$) cho lãi cao hơn ($100 > 90$), ta ưu tiên kiểm tra các cặp **điểm nguyên nằm sát hai đường biên** gần $B$ theo chiều tăng $x$:
  + Tại $(3; 4)$: $3(3) + 2(4) = 17 \le 19;\; 2(3) + 3(4) = 18 \le 19 \Rightarrow L(3; 4) = 300 + 360 = 660$.
  + Tại $(4; 3)$: $3(4) + 2(3) = 18 \le 19;\; 2(4) + 3(3) = 17 \le 19 \Rightarrow L(4; 3) = 400 + 270 = 670$.
  + Tại $(5; 2)$: $3(5) + 2(2) = 19 \le 19;\; 2(5) + 3(2) = 16 \le 19 \Rightarrow L(5; 2) = 500 + 180 = 680$.
  + Tại $(6; 0)$: $3(6) + 0 = 18 \le 19 \Rightarrow L(6; 0) = 600$ (với $x = 6$, không thể lấy $y = 1$ vì $3\cdot 6 + 2\cdot 1 = 20 > 19$).
- So sánh tất cả phương án nguyên khả dĩ, tiền lãi lớn nhất đạt $680$ nghìn đồng (khi làm $5$ lọ hoa và $2$ đĩa gốm).
- **Đáp số:** `680` *(Bẫy: tính luôn tại $(3{,}8; 3{,}8)$ ra `722`, hoặc chỉ thử điểm nguyên gần nhất $(4; 3)$ ra `670` mà quên rà dọc đường biên ra $(5; 2)$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 04 – Dạng 02: Bài toán Tối ưu hóa thực tế (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi phần lập hệ và giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có đặt thiếu điều kiện x >= 0, y >= 0 (hoặc ràng buộc phụ) không, có đặt ngược dấu "ít nhất" (>=) với "tối đa" (<=) không, có lấy nhầm đỉnh ngoài miền nghiệm không, hoặc ở Câu 4 có quên rà lại các điểm nguyên sát biên không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tối ưu thực tế (lợi nhuận hoặc chi phí) mới để tôi tự lập hệ lại từ đầu.
```
