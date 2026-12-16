# 🔹 Bài 03 – Dạng 01: Biểu diễn miền nghiệm & Điểm thuộc miền nghiệm

> **Mục tiêu:** Nhận diện chuẩn bất phương trình bậc nhất hai ẩn, vẽ đúng nửa mặt phẳng nghiệm (nét liền/nét đứt), kiểm tra chính xác điểm thuộc/không thuộc miền nghiệm và đếm phương án nguyên trong bài toán thực tế.

---

## 1. Quy trình nhận diện & biểu diễn miền nghiệm (3 bước chuẩn)
Cho bất phương trình $ax + by \le c$ (hoặc $<, \ge, >$ với $a, b$ **không đồng thời bằng $0$**):
- **Bước 1 (Vẽ đường thẳng bờ $d: ax + by = c$):**
  + Dùng **nét liền** nếu bất phương trình có dấu `<=` hoặc `>=` (**có lấy** các điểm nằm trên bờ $d$).
  + Dùng **nét đứt** nếu bất phương trình có dấu `<` hoặc `>` (**không lấy** các điểm nằm trên bờ $d$).
- **Bước 2 (Chọn điểm thử $M_0(x_0; y_0)$ không nằm trên $d$):**
  + Nếu $c \ne 0$: ưu tiên chọn ngay gốc tọa độ $O(0; 0)$ để thay nhanh.
  + Nếu $c = 0$ (đường thẳng $d$ đi qua $O$): **bắt buộc** chọn điểm khác, ví dụ $(1; 0)$ hoặc $(0; 1)$.
- **Bước 3 (Xác định nửa mặt phẳng nghiệm):** Thay tọa độ $M_0$ vào bất phương trình:
  + Nếu được mệnh đề **đúng** $\rightarrow$ giữ lại nửa mặt phẳng **chứa $M_0$** (gạch bỏ nửa còn lại).
  + Nếu được mệnh đề **sai** $\rightarrow$ gạch bỏ nửa mặt phẳng chứa $M_0$ (giữ lại nửa kia).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhận diện sai bất phương trình bậc nhất hai ẩn:**
   + Biểu thức chứa $x^2$, $y^2$, tích $xy$, $\dfrac{1}{x}$ đều **không** phải bất phương trình bậc nhất hai ẩn.
   + Ngược lại, $x + 0y \ge 5$ (hoặc $\dfrac{1}{2}x - y > 0$) **vẫn là** bất phương trình bậc nhất hai ẩn vì $a, b$ không đồng thời bằng $0$ và bậc của $x, y$ đều là bậc nhất.
2. **Thử nhầm gốc tọa độ $O(0; 0)$ khi $c = 0$** hoặc quên đảo dấu đúng khi xét điều kiện điểm **không** thuộc miền nghiệm (phủ định của `< 0` phải là `>= 0`, không phải `> 0`!).
3. **Nhầm ranh giới bờ nét đứt (`<`, `>`) khi đếm nghiệm nguyên:** Các điểm nằm đúng trên đường thẳng bờ $ax + by = c$ **bị loại** nếu bất phương trình không có dấu `=`.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong các bất phương trình sau, có bao nhiêu bất phương trình là **bất phương trình bậc nhất hai ẩn**?
(1) $2x - 3y + 1 \le 0$
(2) $x^2 + y > 4$
(3) $x + 0y \ge 5$
(4) $xy - 2x < 3$
(5) $\dfrac{1}{2}x - y > 0$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Kiểm tra dạng chuẩn $ax + by \le c$ (hoặc $<, \ge, >$) với $a, b$ không đồng thời bằng $0$:
  + (1) Đúng dạng ($a = 2, b = -3, c = -1$) $\rightarrow$ **Là BPT bậc nhất hai ẩn**.
  + (2) Chứa $x^2$ (bậc hai) $\rightarrow$ Loại.
  + (3) Có $a = 1, b = 0$ (không đồng thời bằng $0$) $\rightarrow$ **Là BPT bậc nhất hai ẩn**.
  + (4) Chứa tích $xy$ (bậc hai theo hai ẩn) $\rightarrow$ Loại.
  + (5) Có $a = \dfrac{1}{2}, b = -1$ (hệ số là phân số vẫn hợp lệ vì $x, y$ ở tử bậc nhất) $\rightarrow$ **Là BPT bậc nhất hai ẩn**.
- Có $3$ bất phương trình thỏa mãn: (1), (3), (5).
- **Đáp số:** `3` *(Bẫy: loại nhầm (3) vì thấy hệ số của $y$ bằng $0$, hoặc loại nhầm (5) vì thấy phân số).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy phủ định dấu bờ)
Cho bất phương trình bậc nhất hai ẩn $2x - 3y + m < 0$. Có bao nhiêu giá trị **nguyên** của tham số $m$ thuộc đoạn $[-10; 10]$ sao cho điểm $M(1; 2)$ **thuộc** miền nghiệm của bất phương trình đã cho, đồng thời điểm $O(0; 0)$ **không thuộc** miền nghiệm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Điểm $M(1; 2)$ **thuộc** miền nghiệm khi thay $x = 1, y = 2$ vào bất phương trình được mệnh đề đúng:
  $$2\cdot 1 - 3\cdot 2 + m < 0 \Leftrightarrow m - 4 < 0 \Leftrightarrow m < 4$$
- Điểm $O(0; 0)$ **không thuộc** miền nghiệm khi thay $x = 0, y = 0$ vào bất phương trình được mệnh đề **sai** (tức là thỏa bất phương trình ngược dấu $\ge 0$):
  $$2\cdot 0 - 3\cdot 0 + m \ge 0 \Leftrightarrow m \ge 0$$
- Kết hợp hai điều kiện trên, ta có $0 \le m < 4$. Vì $m \in \mathbb{Z}$ nên $m \in \{0; 1; 2; 3\}$.
- **Đáp số:** `4` *(Bẫy: đặt $O(0; 0)$ không thuộc miền nghiệm thành $m > 0$ sẽ làm mất $m = 0$, đếm nhầm ra `3`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Vận dụng)
Một nhóm học sinh được cấp ngân sách tối đa $200$ nghìn đồng để mua đồ dùng làm báo tường gồm bút màu giá $25$ nghìn đồng/hộp và giấy A0 giá $15$ nghìn đồng/tờ. Biết nhóm mua **ít nhất $3$ hộp bút màu** và **ít nhất $4$ tờ giấy A0** (số lượng mua là số nguyên). Hỏi nhóm học sinh có tất cả bao nhiêu phương án mua hàng thỏa mãn ngân sách?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $x$ là số hộp bút màu và $y$ là số tờ giấy A0 ($x, y \in \mathbb{Z}$ với $x \ge 3,\; y \ge 4$).
- Bất phương trình ràng buộc ngân sách tối đa $200$ nghìn đồng là:
  $$25x + 15y \le 200 \Leftrightarrow 5x + 3y \le 40$$
- Vì $y \ge 4$ nên $5x \le 40 - 3\cdot 4 = 28 \Rightarrow x \le 5{,}6 \Rightarrow x \in \{3; 4; 5\}$.
- Thử lần lượt từng giá trị của $x$:
  + Với $x = 3$: $3y \le 40 - 15 = 25 \Rightarrow y \le 8{,}3 \Rightarrow y \in \{4; 5; 6; 7; 8\}$ ($5$ phương án).
  + Với $x = 4$: $3y \le 40 - 20 = 20 \Rightarrow y \le 6{,}6 \Rightarrow y \in \{4; 5; 6\}$ ($3$ phương án).
  + Với $x = 5$: $3y \le 40 - 25 = 15 \Rightarrow y \le 5 \Rightarrow y \in \{4; 5\}$ ($2$ phương án).
- Tổng số phương án mua hàng là: $5 + 3 + 2 = 10$.
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao)
Trên mặt phẳng tọa độ $Oxy$, xét miền nghiệm $(D)$ của bất phương trình $2x + 3y < 18$ nằm trong góc phần tư thứ nhất ($x > 0,\; y > 0$). Hỏi có tất cả bao nhiêu điểm có tọa độ nguyên $(x; y)$ thuộc $(D)$ sao cho tung độ lớn hơn hoành độ ($y > x$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Các điểm tọa độ nguyên $(x; y)$ thỏa đề bài phải đáp ứng: $x, y \in \mathbb{Z}$, $x \ge 1$, $y \ge x + 1$ và $2x + 3y < 18$.
- Do $y \ge x + 1$ nên $2x + 3(x + 1) \le 2x + 3y < 18 \Rightarrow 5x + 3 < 18 \Rightarrow 5x < 15 \Rightarrow x < 3 \Rightarrow x \in \{1; 2\}$.
- Xét từng giá trị của $x$:
  + Với $x = 1$: $y \ge 2$ và $3y < 16 \Rightarrow y \in \{2; 3; 4; 5\}$ ($4$ điểm: $(1; 2), (1; 3), (1; 4), (1; 5)$).
  + Với $x = 2$: $y \ge 3$ và $3y < 14 \Rightarrow y \in \{3; 4\}$ ($2$ điểm: $(2; 3), (2; 4)$).
  *(Chú ý với $x = 3$: $y \ge 4 \Rightarrow 2\cdot 3 + 3\cdot 4 = 18$, không thỏa dấu `< 18` nên loại).*
- Tổng cộng có $4 + 2 = 6$ điểm nguyên thỏa mãn.
- **Đáp số:** `6` *(Bẫy: quên dấu `<` chặt ở $2x + 3y < 18$ sẽ lấy nhầm thêm điểm $(3; 4)$ nằm trên bờ nét đứt, ra sai thành `7`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 03 – Dạng 01: Biểu diễn miền nghiệm & Điểm thuộc miền nghiệm (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có nhận diện nhầm phương trình chứa x^2, xy hoặc khuyết y không, có đổi sai dấu khi xét điểm KHÔNG thuộc miền nghiệm (< thành >=) không, hay có lấy nhầm điểm nằm trên đường bờ nét đứt không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đếm cặp nghiệm nguyên trên miền nghiệm hoặc nhận diện hình vẽ miền nghiệm để tôi tự luyện.
```
