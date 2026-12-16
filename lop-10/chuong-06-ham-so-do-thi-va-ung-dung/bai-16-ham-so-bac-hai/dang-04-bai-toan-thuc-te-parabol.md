# 🔹 Bài 16 – Dạng 04: Bài toán thực tế Parabol

> **Mục tiêu:** Mô hình hóa các tình huống thực tế (chuyển động ném vật, cầu vòm/hầm chui parabol, tối ưu hóa diện tích rào vườn và bài toán xe qua hầm lệch làn) thành phương trình hàm số bậc hai.

---

## 1. Quy trình 4 bước giải bài toán thực tế Parabol
- **Bước 1 (Chọn hệ trục tọa độ $Oxy$ khéo léo cho bài toán hình vòm):**
  + Luôn đặt trục $Oy$ trùng với **trục đối xứng** của cổng/vòm parabol, và trục $Ox$ nằm trên **mặt đường/mặt đất**.
  + Khi đó đỉnh luôn có dạng **$I(0; H)$** (với $H$ là chiều cao vòm), còn hai chân vòm nằm đối xứng tại **$(-\frac{W}{2}; 0)$** và **$(\frac{W}{2}; 0)$** (với $W$ là bề rộng chân vòm). Phương trình rút gọn cực nhanh về dạng: **$y = ax^2 + H$**.
- **Bước 2 (Tìm hệ số $a$):** Thay tọa độ chân vòm $\left(\dfrac{W}{2}; 0\right)$ vào $y = ax^2 + H$ để tìm $a = -\dfrac{H}{(W/2)^2}$.
- **Bước 3 (Xác định đúng hoành độ $x$ của đối tượng cần tính):**
  + Nếu tính chiều cao thanh giằng cách **chân vòm** một đoạn $d$, hoành độ là $x = -\dfrac{W}{2} + d$ (hoặc $\dfrac{W}{2} - d$).
  + Nếu tính giới hạn chiều cao xe đi **lệch làn** so với tim đường, phải cộng cả khoảng cách từ tim đường ra tới **mép ngoài cùng** của thùng xe!
- **Bước 4 (Với bài toán tối ưu đại lượng $S(x)$ hoặc chuyển động $h(t)$):** Lập hàm bậc hai theo 1 biến $x$ (kiểm tra kỹ xem có cạnh nào tận dụng tường không cần rào không!), rồi tìm tung độ đỉnh $y_I$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm vị trí đo "cách chân vòm $d$" thành "cách tim đường $d$":** Nếu đã đặt gốc $O(0; 0)$ ở giữa lòng đường thì điểm cách chân vòm trái $8\text{ m}$ có hoành độ là $-20 + 8 = -12$, **không** phải $x = 8$!
2. **Mặc định xe tải luôn đi chính giữa tim đường parabol:** Khi đề cho đường hầm 2 làn (xe chạy một bên làn cách tim đường một khoảng $c$), mép ngoài thùng xe có hoành độ bằng **$c + \text{bề rộng xe}$**, chứ không phải $\dfrac{\text{bề rộng xe}}{2}$!
3. **Dùng công thức chu vi $4$ cạnh khi bài toán đã tận dụng $1$ cạnh làm bờ tường có sẵn:** Phải viết tổng chiều dài lưới $= 2x + y$ (chỉ $3$ cạnh!), không phải $2(x + y)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Chuyển động ném vật)
Một quả bóng được ném lên từ độ cao $1{,}5\text{ m}$ so với mặt đất. Độ cao $h$ (mét) của quả bóng sau $t$ giây được mô tả bởi công thức $h(t) = -5t^2 + 10t + 1{,}5$ ($t \ge 0$). Hỏi độ cao **lớn nhất** mà quả bóng đạt được so với mặt đất là bao nhiêu mét?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Hàm số $h(t) = -5t^2 + 10t + 1{,}5$ là hàm bậc hai có $a = -5 < 0$, nên đạt GTLN tại đỉnh:
  $$t_I = -\frac{b}{2a} = -\frac{10}{2\cdot (-5)} = 1\text{ (giây)} \quad (\text{thỏa } t \ge 0)$$
- Độ cao lớn nhất quả bóng đạt được là:
  $$h_{\max} = h(1) = -5\cdot 1^2 + 10\cdot 1 + 1{,}5 = 6{,}5\text{ (m)}$$
- **Đáp số:** `6,5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hoành độ "cách chân vòm")
Một chiếc cầu có vòm bằng thép dạng hình parabol với khoảng cách giữa hai chân vòm trên mặt đường là $40\text{ m}$, chiều cao tối đa từ mặt đường lên đỉnh vòm là $10\text{ m}$. Người ta lắp một thanh giằng thẳng đứng nối từ mặt đường lên vòm cầu, tại vị trí **cách chân vòm bên trái $8\text{ m}$** theo phương ngang. Tính chiều cao của thanh giằng đó (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chọn hệ trục tọa độ $Oxy$ sao cho mặt đường là trục $Ox$, trục đối xứng của vòm cầu là trục $Oy$. Khi đó đỉnh vòm là $I(0; 10)$, hai chân vòm là $(-20; 0)$ và $(20; 0)$.
- Phương trình parabol có dạng $y = ax^2 + 10$. Vì qua điểm $(20; 0)$ nên:
  $$a\cdot 20^2 + 10 = 0 \Leftrightarrow 400a = -10 \Leftrightarrow a = -\frac{1}{40} \Rightarrow y = -\frac{1}{40}x^2 + 10$$
- Vị trí cách chân vòm bên trái ($x = -20$) một đoạn $8\text{ m}$ về phía bên phải có hoành độ là:
  $$x = -20 + 8 = -12$$
- Chiều cao thanh giằng tại vị trí đó là:
  $$y(-12) = -\frac{1}{40}(-12)^2 + 10 = -\frac{144}{40} + 10 = -3{,}6 + 10 = 6{,}4\text{ (m)}$$
- **Đáp số:** `6,4` *(Bẫy: thay nhầm $x = 8$ vào phương trình sẽ tính sai thành `8,4`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tối ưu diện tích rào vườn tựa tường)
Một bác nông dân có $60\text{ m}$ lưới B40 muốn rào một mảnh vườn hình chữ nhật, trong đó **một cạnh tận dụng bờ tường gạch có sẵn** (không cần dùng lưới rào cạnh này), chỉ dùng toàn bộ $60\text{ m}$ lưới để rào $3$ cạnh còn lại. Hỏi diện tích lớn nhất của mảnh vườn có thể rào được là bao nhiêu $\text{m}^2$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi độ dài hai cạnh vuông góc với bờ tường là $x$ (m, $0 < x < 30$). Khi đó độ dài cạnh song song với bờ tường là $60 - 2x$ (m).
- Diện tích mảnh vườn là hàm số bậc hai theo $x$:
  $$S(x) = x(60 - 2x) = -2x^2 + 60x$$
- Vì $a = -2 < 0$, diện tích đạt GTLN tại đỉnh:
  $$x_I = -\frac{60}{2\cdot (-2)} = 15\text{ (m)} \quad (\text{thỏa } 0 < 15 < 30)$$
- Khi đó kích thước mảnh vườn là $15\text{ m} \times 30\text{ m}$, diện tích lớn nhất đạt:
  $$S_{\max} = 15 \cdot 30 = 450\text{ (m}^2\text{)}$$
- **Đáp số:** `450` *(Bẫy: quên có bờ tường nên giải $2(x + y) = 60$ thành hình vuông $15 \times 15 = 225$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xe tải đi lệch làn qua hầm Parabol)
Một hầm chui đường bộ có mặt cắt ngang là một parabol với bề rộng mặt đường dưới đáy hầm là $8\text{ m}$ và chiều cao ở chính giữa là $6\text{ m}$. Do hầm chia hai làn ngược chiều, một xe tải có bề rộng thùng xe là $2\text{ m}$ phải đi hoàn toàn về làn bên phải, sao cho mép trái của xe cách tim đường chính giữa hầm một khoảng $0{,}4\text{ m}$. Hỏi chiều cao tối đa cho phép của xe tải đó là bao nhiêu mét để xe qua được hầm (nóc xe vừa chạm vòm hầm)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Chọn hệ trục tọa độ $Oxy$ với gốc $O$ nằm tại tim đường giữa đáy hầm, đỉnh vòm hầm là $I(0; 6)$, hai mép mặt đường là $(-4; 0)$ và $(4; 0)$.
- Phương trình parabol vòm hầm có dạng $y = ax^2 + 6$. Thay điểm $(4; 0)$ vào:
  $$a\cdot 4^2 + 6 = 0 \Leftrightarrow 16a = -6 \Leftrightarrow a = -\frac{3}{8} \Rightarrow y = -\frac{3}{8}x^2 + 6$$
- Vì xe tải rộng $2\text{ m}$ đi ở làn bên phải và mép trái cách tim đường ($x = 0$) là $0{,}4\text{ m}$, nên hai mép thùng xe ứng với $x = 0{,}4$ và $x = 0{,}4 + 2 = 2{,}4$.
- Chiều cao vòm hầm giảm dần khi ra xa trục đối xứng $Oy$, nên điểm chạm thấp nhất trên nóc xe nằm ở mép ngoài cùng bên phải tại $x = 2{,}4$:
  $$y(2{,}4) = -\frac{3}{8}\cdot (2{,}4)^2 + 6 = -\frac{3}{8}\cdot 5{,}76 + 6 = -2{,}16 + 6 = 3{,}84\text{ (m)}$$
- Vậy chiều cao tối đa cho phép của xe tải là $3{,}84\text{ m}$.
- **Đáp số:** `3,84` *(Bẫy: chia đôi bề rộng xe lấy nhầm $x = 1$ như khi đi giữa hầm sẽ tính sai thành `5,625`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 16 – Dạng 04: Bài toán thực tế Parabol (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi bản chọn hệ trục Oxy và lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi đã đặt đúng gốc tọa độ và tìm đúng hoành độ của điểm cần tính (cách chân vòm hay mép ngoài xe lệch làn) chưa, hay ở bài rào vườn tôi có quên trừ cạnh bờ tường có sẵn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tối ưu giá bán/doanh thu hoặc cổng parabol có đặt thêm thanh ngang trang trí để tôi luyện tiếp.
```
