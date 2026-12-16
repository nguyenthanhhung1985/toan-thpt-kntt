# 🔹 Bài 07 (Lớp 11) – Dạng 02: Bài toán thực tế Cấp số nhân

> **Mục tiêu:** Mô hình hóa chính xác bài toán tăng/giảm theo tỉ lệ phần trăm (lãi kép, khấu hao, vi khuẩn phân đôi), phân biệt đúng giá trị ban đầu $u_0$ với sau $1$ chu kỳ $u_1$, và tính đúng tổng quãng đường bóng nảy cả hai chiều lên–xuống.

---

## 1. Quy trình chuẩn cho 3 mô hình thực tế Cấp số nhân
- **Mô hình 1 — Tăng/giảm đều theo tỉ lệ $r$ sau mỗi chu kỳ (Lãi kép, dân số, khấu hao):**
  + Tăng thêm $r$ mỗi chu kỳ $\longrightarrow$ công bội **$q = 1 + r$** $\longrightarrow T_n = T_0(1 + r)^n$.
  + Giảm bớt $r$ mỗi chu kỳ $\longrightarrow$ công bội **$q = 1 - r$** $\longrightarrow T_n = T_0(1 - r)^n$.
- **Mô hình 2 — Phân chia tế bào / vi khuẩn:**
  + Ban đầu lúc $t = 0$ có $N_0$ tế bào; sau $k$ lần phân chia thành $m$ tế bào con thì số tế bào tại thời điểm đó là **$N_k = N_0 \cdot m^k$** *(số mũ là **$k$**, không phải $k - 1$ vì $N_0$ là mốc $t = 0$!)*.
- **Mô hình 3 — Quả bóng thả từ độ cao $h_0$ và nảy lên với tỉ số $q \in (0; 1)$:**
  + Tổng quãng đường từ lúc thả đến khi **chạm đất lần thứ $n$** gồm:
    - $1$ đoạn rơi đầu tiên dài **$h_0$** (tới chạm đất lần $1$).
    - **$(n - 1)$ chu kỳ nảy lên rồi rơi xuống**, mỗi chu kỳ đi quãng đường gấp **$2$ lần** độ cao đỉnh nảy lên, lập thành cấp số nhân với $u_1 = 2 h_0 q$, công bội $q$:
      $$S = h_0 + 2h_0 q \cdot \frac{1 - q^{n - 1}}{1 - q}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm số mũ $k$ thành $k - 1$ khi mốc ban đầu là $t = 0$:** Ban đầu có $50$ vi khuẩn (mốc $0$), sau $6$ lần phân đôi phải là $50 \cdot 2^6$, không phải $50 \cdot 2^5$!
2. **Nhầm khấu hao kép $(1 - r)^n$ thành khấu hao đơn $(1 - n\cdot r)$, hoặc lấy công bội là $r$ thay vì $1 - r$:** Giá xe giảm $10\%$ mỗi năm tức còn lại **$90\%$ ($q = 0{,}9$)**, không phải $q = 0{,}1$!
3. **Quên nhân $2$ và nhầm số số hạng ở bài toán bóng nảy:** Sau lần chạm đất thứ $1$, mỗi nhịp tiếp theo bóng phải **bay lên rồi rơi xuống** ($2$ lần độ cao) và tới lần chạm đất thứ $5$ chỉ có **$4$ nhịp** nảy lên–rơi xuống!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Vi khuẩn phân đôi)
Một loại vi khuẩn cứ sau mỗi $20$ phút lại phân đôi một lần (từ $1$ tế bào thành $2$ tế bào). Ban đầu có $50$ con vi khuẩn. Hỏi sau đúng $2$ giờ, trong môi trường nuôi cấy có tất cả bao nhiêu con vi khuẩn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đổi thời gian: $2\text{ giờ} = 120\text{ phút}$. Số lần vi khuẩn phân đôi là $k = \dfrac{120}{20} = 6$ (lần).
- Vì ban đầu (mốc $0$) có $50$ con và sau mỗi lần phân đôi số lượng tăng gấp $2$, nên sau $6$ lần phân đôi số vi khuẩn là:
  $$N = 50 \cdot 2^6 = 50 \cdot 64 = 3\,200\text{ (con)}$$
- **Đáp số:** `3200` *(Bẫy: dùng nhầm công thức $50 \cdot 2^{6 - 1} = 1\,600$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy khấu hao theo phần trăm)
Một chiếc ô tô mới mua có giá $800$ triệu đồng. Theo thống kê, cứ sau mỗi năm sử dụng, giá trị của chiếc xe lại giảm đi $10\%$ so với giá trị của năm ngay trước đó. Hỏi sau $3$ năm sử dụng, giá trị còn lại của chiếc xe đó là bao nhiêu triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì giá trị xe mỗi năm giảm đi $10\%$ so với năm trước, nên tỉ lệ giá trị còn lại sau mỗi năm là $q = 1 - 10\% = 0{,}9$.
- Gọi $T_0 = 800$ (triệu đồng) là giá trị ban đầu. Giá trị của xe sau $3$ năm sử dụng là:
  $$T_3 = T_0 \cdot q^3 = 800 \cdot (0{,}9)^3 = 800 \cdot 0{,}729 = 583{,}2\text{ (triệu đồng)}$$
- **Đáp số:** `583,2` *(Bẫy: tính khấu hao đơn $800(1 - 3\cdot 0{,}1) = 560$, hoặc nhầm số mũ $(0{,}9)^2$ ra `648`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tìm số ngày tối thiểu theo tổng $S_n$)
Trong một trò chơi tích điểm thưởng, ngày thứ nhất người chơi nhận được $5$ điểm, và từ ngày thứ hai trở đi, số điểm nhận được mỗi ngày đều **gấp đôi** ngày ngay trước đó. Hỏi người chơi cần tích lũy ít nhất bao nhiêu ngày liên tiếp để **tổng số điểm** đạt được vượt quá $1\,000$ điểm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Số điểm mỗi ngày lập thành một cấp số nhân với $u_1 = 5$ và công bội $q = 2$.
- Tổng số điểm tích lũy sau $n$ ngày ($n \in \mathbb{N}^*$) là:
  $$S_n = u_1 \cdot \frac{q^n - 1}{q - 1} = 5 \cdot \frac{2^n - 1}{2 - 1} = 5(2^n - 1)$$
- Để tổng số điểm vượt quá $1\,000$:
  $$5(2^n - 1) > 1\,000 \Leftrightarrow 2^n - 1 > 200 \Leftrightarrow 2^n > 201$$
- Thử các lũy thừa của $2$: $2^7 = 128 < 201$, còn $2^8 = 256 > 201$.
- Vậy cần ít nhất $n = 8$ ngày liên tiếp *(kiểm tra: sau $7$ ngày mới được $635$ điểm, sau $8$ ngày đạt $1\,275$ điểm)*.
- **Đáp số:** `8` *(Bẫy: nhầm tổng điểm thành điểm của riêng ngày thứ $n$ là $5\cdot 2^{n-1} > 1\,000$ sẽ ra sai thành `9`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tổng quãng đường quả bóng nảy lên xuống)
Một quả bóng cao su được thả rơi thẳng đứng từ độ cao $64\text{ m}$ so với mặt đất. Mỗi lần chạm đất, quả bóng nảy lên theo phương thẳng đứng đạt độ cao bằng $\dfrac{3}{4}$ độ cao ngay trước đó. Tính **tổng quãng đường** quả bóng đã di chuyển được kể từ lúc bắt đầu thả cho đến khi quả bóng **chạm đất lần thứ $5$** (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tách chuyển động của quả bóng từ lúc thả đến khi **chạm đất lần thứ $5$** thành hai phần:
  + **Quãng đường rơi ban đầu** (tới khi chạm đất lần $1$): $64\text{ m}$.
  + **Bốn chu kỳ nảy lên rồi rơi xuống** (từ chạm đất lần $1$ đến chạm đất lần $5$):
    - Chu kỳ 1 (chạm đất lần $2$): nảy lên và rơi xuống $2 \cdot \left(64 \cdot \dfrac{3}{4}\right) = 96\text{ m}$.
    - Chu kỳ 2 (chạm đất lần $3$): $96 \cdot \dfrac{3}{4}\text{ m}$.
    - ...
    - Bốn chu kỳ này lập thành một cấp số nhân gồm $n = 4$ số hạng với $u_1 = 96$ và công bội $q = \dfrac{3}{4}$.
- Tổng quãng đường của $4$ chu kỳ nảy lên–rơi xuống là:
  $$S_4 = 96 \cdot \frac{1 - \left(\dfrac{3}{4}\right)^4}{1 - \dfrac{3}{4}} = 96 \cdot 4 \cdot \left(1 - \frac{81}{256}\right) = 384 \cdot \frac{175}{256} = \frac{3}{2} \cdot 175 = 262{,}5\text{ (m)}$$
- Tổng quãng đường quả bóng đã đi được là: $64 + 262{,}5 = 326{,}5\text{ (m)}$.
- **Đáp số:** `326,5` *(Bẫy: quên nhân $2$ chiều lên–xuống, hoặc dùng nhầm $n = 5$ thay vì $n = 4$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 07 – Dạng 02: Bài toán thực tế Cấp số nhân (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng mốc ban đầu u_0 với sau 1 chu kỳ u_1 không, có dùng đúng công bội q = 1 - r trong bài toán khấu hao không, hay ở Câu 4 có nhớ nhân đôi cho hai lượt lên-xuống và đếm đúng (n - 1) nhịp nảy không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán gửi tiết kiệm lãi kép hoặc tính tổng diện tích dãy hình vuông lồng nhau để tôi luyện tiếp.
```
