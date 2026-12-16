# 🔹 Bài 06 (Lớp 11) – Dạng 02: Bài toán thực tế Cấp số cộng

> **Mục tiêu:** Chuyển hóa chuẩn xác các mô hình thực tế tăng/giảm đều (rạp hát, xếp gạch, khoan giếng, chuyển động đuổi kịp) thành cấp số cộng; phân biệt rõ $u_n$ và $S_n$, kiểm tra điều kiện thực tế của nghiệm $n$ và đổi đúng đơn vị.

---

## 1. Quy trình 4 bước giải bài toán thực tế Cấp số cộng
- **Bước 1 (Xác định đúng $u_1$, công sai $d$ và dấu của $d$):**
  + Tăng đều mỗi bước thêm $k$ $\longrightarrow d = +k$.
  + Giảm đều mỗi bước bớt $k$ $\longrightarrow d = -k$.
- **Bước 2 (Phân biệt rõ câu hỏi đang hỏi $u_n$ hay $S_n$):**
  + Hỏi về **một hàng / một mét / một ngày thứ $n$** $\longrightarrow$ tính **$u_n$**.
  + Hỏi về **tổng cộng cả $n$ hàng / tổng toàn bộ giếng $n$ mét / tổng quãng đường sau $n$ phút** $\longrightarrow$ tính **$S_n$**.
- **Bước 3 (Giải tìm $n$ khi biết tổng $S_n$):** Lập phương trình bậc hai từ $S_n = \dfrac{n[2u_1 + (n - 1)d]}{2}$.
- **Bước 4 (Kiểm tra điều kiện thực tế của $n$ và $u_n$):**
  + $n$ phải là **số nguyên dương** ($n \in \mathbb{N}^*$).
  + Với cấp số cộng giảm ($d < 0$), **BẮT BUỘC kiểm tra $u_n > 0$** (không thể có số lượng gạch/ghế bị âm!).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn giữa $u_n$ và $S_n$:** Đề hỏi *"tổng số ghế của rạp"* ($S_{20}$) nhưng lại dừng ở tính số ghế của hàng cuối cùng ($u_{20}$).
2. **Nhận nhầm cả $2$ nghiệm nguyên dương khi $d < 0$:** Khi xếp gạch giảm dần, giải phương trình $S_n = 105$ ra $n = 5$ và $n = 21$ (cả hai đều nguyên dương!), nhưng tại $n = 21$ thì $u_{21} = -15 < 0$ nên **phải loại $n = 21$**!
3. **Quên đổi đơn vị (nghìn đồng $\leftrightarrow$ triệu đồng) hoặc quên cộng phần thời gian xuất phát trước** ở bài toán hai người đuổi kịp nhau.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Xếp ghế rạp hát)
Một rạp hát có $20$ hàng ghế. Hàng đầu tiên có $18$ ghế, và mỗi hàng phía sau nhiều hơn hàng ngay trước nó $2$ ghế. Hỏi rạp hát đó có tất cả bao nhiêu ghế?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Số ghế ở mỗi hàng lập thành một cấp số cộng với $u_1 = 18$, công sai $d = 2$ và số hàng $n = 20$.
- Tổng số ghế trong rạp hát là tổng của $20$ số hạng đầu tiên:
  $$S_{20} = \frac{20\left[2u_1 + (20 - 1)d\right]}{2} = 10 \cdot (2\cdot 18 + 19\cdot 2) = 10 \cdot (36 + 38) = 740\text{ (ghế)}$$
- **Đáp số:** `740` *(Bẫy: chỉ tính số ghế hàng cuối $u_{20} = 56$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hai nghiệm nguyên dương khi $d < 0$)
Một bác thợ xây xếp các viên gạch thành từng hàng ngang chồng lên nhau: hàng dưới cùng có $25$ viên gạch, mỗi hàng ngay phía trên ít hơn hàng ngay dưới nó $2$ viên gạch. Tổng số gạch bác thợ đã xếp cho toàn bộ các hàng là $105$ viên. Hỏi bác thợ đã xếp được bao nhiêu hàng gạch?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Số gạch mỗi hàng từ dưới lên trên lập thành cấp số cộng với $u_1 = 25$ và công sai $d = -2$.
- Gọi $n$ ($n \in \mathbb{N}^*$) là số hàng gạch đã xếp. Theo giả thiết $S_n = 105$:
  $$\frac{n\left[2\cdot 25 + (n - 1)(-2)\right]}{2} = 105 \Leftrightarrow n(26 - n) = 105 \Leftrightarrow n^2 - 26n + 105 = 0$$
  $$\Leftrightarrow n = 5 \text{ hoặc } n = 21$$
- **Kiểm tra điều kiện thực tế ($u_n > 0$):**
  + Với $n = 5$: hàng trên cùng có $u_5 = 25 + 4(-2) = 17 > 0$ (**Thỏa mãn**).
  + Với $n = 21$: hàng trên cùng có $u_{21} = 25 + 20(-2) = -15 < 0$ (số gạch âm, vô lý $\Rightarrow$ **Loại**).
- Vậy bác thợ đã xếp được $5$ hàng gạch.
- **Đáp số:** `5` *(Bẫy: không thử lại $u_n > 0$ sẽ nhận nhầm cả $n = 21$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Hợp đồng khoan giếng tăng giá theo mét)
Một công ty địa chất nhận hợp đồng khoan một giếng sâu $30\text{ m}$ với đơn giá: mét khoan đầu tiên giá $200$ nghìn đồng; từ mét thứ hai trở đi, giá mỗi mét khoan sau **tăng thêm $30$ nghìn đồng** so với mét khoan ngay trước đó. Hỏi tổng số tiền chủ nhà phải trả để khoan xong giếng sâu $30\text{ m}$ là bao nhiêu **triệu đồng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giá tiền khoan từng mét lập thành cấp số cộng (đơn vị: nghìn đồng) với $u_1 = 200$, $d = 30$, $n = 30$.
- Tổng số tiền phải trả là:
  $$S_{30} = \frac{30\left[2\cdot 200 + 29\cdot 30\right]}{2} = 15\cdot (400 + 870) = 15\cdot 1\,270 = 19\,050\text{ (nghìn đồng)}$$
- Đổi đơn vị sang triệu đồng ($1\text{ triệu đồng} = 1\,000\text{ nghìn đồng}$):
  $$19\,050\text{ nghìn đồng} = 19{,}05\text{ triệu đồng}$$
- **Đáp số:** `19,05` *(Bẫy: quên đổi từ nghìn đồng sang triệu đồng, hoặc viết nhầm $30\cdot 30$ thay vì $29\cdot 30$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chuyển động đuổi kịp nhau)
Hai vận động viên chạy bộ trên cùng một đường thẳng xuất phát từ cùng một vạch:
- Vận động viên $A$ chạy với tốc độ đều, mỗi phút chạy được $180\text{ m}$.
- Vận động viên $B$ xuất phát **sau $A$ đúng $2$ phút**: trong phút đầu tiên $B$ chạy được $120\text{ m}$, và cứ mỗi phút tiếp theo $B$ chạy nhiều hơn phút ngay trước đó $30\text{ m}$.
Hỏi kể từ lúc **$B$ bắt đầu xuất phát**, sau bao nhiêu phút thì $B$ đuổi kịp $A$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $n$ ($n \in \mathbb{N}^*$) là số phút tính từ lúc $B$ bắt đầu xuất phát cho đến khi đuổi kịp $A$.
- Trong $n$ phút đó, quãng đường $B$ chạy được là tổng $n$ số hạng đầu của cấp số cộng có $u_1 = 120$ và $d = 30$:
  $$S_B = \frac{n\left[2\cdot 120 + (n - 1)\cdot 30\right]}{2} = n(120 + 15n - 15) = 15n^2 + 105n\text{ (m)}$$
- Vì $B$ xuất phát sau $A$ đúng $2$ phút, nên khi $B$ chạy được $n$ phút thì $A$ đã chạy được tổng cộng $(n + 2)$ phút, đi được quãng đường:
  $$S_A = 180(n + 2) = 180n + 360\text{ (m)}$$
- Hai vận động viên gặp nhau (đuổi kịp) khi $S_B = S_A$:
  $$15n^2 + 105n = 180n + 360 \Leftrightarrow 15n^2 - 75n - 360 = 0 \Leftrightarrow n^2 - 5n - 24 = 0$$
  $$\Leftrightarrow n = 8 \text{ hoặc } n = -3$$
- Vì $n > 0$ nên chọn $n = 8$ (phút). *(Kiểm tra lại: $A$ chạy $10$ phút được $1\,800\text{ m}$; $B$ chạy $8$ phút được $1\,800\text{ m}$).*
- **Đáp số:** `8` *(Bẫy: quên cộng $2$ phút chạy trước của $A$ sẽ giải ra sai thành $n = 5$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 06 – Dạng 02: Bài toán thực tế Cấp số cộng (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng lúc nào cần u_n và lúc nào cần S_n không, ở Câu 2 có kiểm tra điều kiện u_n > 0 để loại nghiệm thừa không, ở Câu 3 có đổi đúng đơn vị triệu đồng không, hay ở Câu 4 có cộng đủ thời gian chạy trước của A không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán thực tế về kế hoạch tiết kiệm tiền tăng đều mỗi tháng để tôi luyện tiếp.
```
