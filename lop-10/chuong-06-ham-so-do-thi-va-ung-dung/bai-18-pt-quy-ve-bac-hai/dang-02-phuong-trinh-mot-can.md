# 🔹 Bài 18 – Dạng 02: Phương trình một căn $\sqrt{ax^2 + bx + c} = dx + e$

> **Mục tiêu:** Giải chính xác phương trình dạng $\sqrt{f(x)} = g(x)$ (bắt buộc thử lại vào phương trình gốc để loại nghiệm làm vế phải âm), lập phương trình cho bài toán thực tế và biện luận nghiệm chứa tham số.

---

## 1. Quy trình giải chuẩn 3 bước (SGK Toán 10 KNTT)
Để giải phương trình $\sqrt{ax^2 + bx + c} = dx + e$:
- **Bước 1 (Bình phương hai vế):**
  $$\sqrt{ax^2 + bx + c} = dx + e \Longrightarrow ax^2 + bx + c = (dx + e)^2$$
- **Bước 2 (Khai triển & giải phương trình bậc hai):** Khai triển đúng hằng đẳng thức $(dx + e)^2 = d^2x^2 + 2dex + e^2$, chuyển vế thu gọn và tìm nghiệm.
- **Bước 3 (BẮT BUỘC — Thử lại trực tiếp vào phương trình gốc):** Thay từng giá trị $x$ vừa tìm được vào **cả hai vế** của phương trình ban đầu:
  + Nếu thấy vế phải $dx + e \ge 0$ và hai vế bằng nhau $\rightarrow$ **nhận** nghiệm.
  + Nếu thấy vế phải $dx + e < 0$ (ví dụ $\sqrt{1} = -1$!) $\rightarrow$ **loại ngay** nghiệm ngoại lai đó.
- *(Cách ghi tương đương cho bài toán tham số:* $\sqrt{f(x)} = g(x) \Leftrightarrow \begin{cases} g(x) \ge 0 \\ f(x) = [g(x)]^2 \end{cases}$ — chú ý khi $f(x) = [g(x)]^2 \ge 0$ thì tự động $f(x) \ge 0$ luôn được thỏa mãn!*).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Chỉ kiểm tra điều kiện trong căn $f(x) \ge 0$ mà quên kiểm tra vế phải $dx + e \ge 0$:** Rất nhiều nghiệm ngoại lai làm $f(x) > 0$ (căn hoàn toàn có nghĩa!) nhưng lại làm vế phải bị âm ($dx + e < 0$). Cách an toàn tuyệt đối là **thay thẳng vào hai vế phương trình gốc** để so sánh!
2. **Khai triển sai hằng đẳng thức $(dx + e)^2$:** Quên số $2$ trong $2de x$, hoặc quên bình phương $d$ thành $d^2x^2$.
3. **Trong bài toán thực tế chuyển động/độ dài, quên cô lập căn trước khi bình phương:** Khi gặp $2\sqrt{x^2 + 9} + 8 - x = 14$, phải **chuyển hết phần không chứa căn sang một vế** ($2\sqrt{x^2 + 9} = x + 6$) rồi mới bình phương!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Tìm tổng các nghiệm của phương trình:
$$\sqrt{2x^2 - 3x + 5} = x + 1$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Bình phương hai vế của phương trình:
  $$2x^2 - 3x + 5 = (x + 1)^2 \Leftrightarrow 2x^2 - 3x + 5 = x^2 + 2x + 1 \Leftrightarrow x^2 - 5x + 4 = 0 \Leftrightarrow x = 1 \text{ hoặc } x = 4$$
- Thử lại vào phương trình ban đầu:
  + Với $x = 1$: vế trái $= \sqrt{2 - 3 + 5} = \sqrt{4} = 2$, vế phải $= 1 + 1 = 2$ $\Rightarrow$ **nhận** $x = 1$.
  + Với $x = 4$: vế trái $= \sqrt{32 - 12 + 5} = \sqrt{25} = 5$, vế phải $= 4 + 1 = 5$ $\Rightarrow$ **nhận** $x = 4$.
- Tổng các nghiệm của phương trình là $1 + 4 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy vế phải âm dù căn dương)
Tìm nghiệm của phương trình $\sqrt{2x^2 - 15x + 23} = x - 3$. *(Nếu phương trình có nhiều nghiệm, hãy tính tổng các nghiệm).*

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Bình phương hai vế của phương trình:
  $$2x^2 - 15x + 23 = (x - 3)^2 \Leftrightarrow 2x^2 - 15x + 23 = x^2 - 6x + 9 \Leftrightarrow x^2 - 9x + 14 = 0 \Leftrightarrow x = 2 \text{ hoặc } x = 7$$
- Thử lại từng giá trị vào phương trình ban đầu:
  + Với $x = 2$: vế trái $= \sqrt{2\cdot 4 - 15\cdot 2 + 23} = \sqrt{1} = 1$, còn vế phải $= 2 - 3 = -1$. Vì $1 \ne -1$ (vế phải âm!) nên **loại** $x = 2$.
  + Với $x = 7$: vế trái $= \sqrt{2\cdot 49 - 15\cdot 7 + 23} = \sqrt{16} = 4$, vế phải $= 7 - 3 = 4$ (thỏa mãn) $\Rightarrow$ **nhận** $x = 7$.
- Phương trình có nghiệm duy nhất $x = 7$.
- **Đáp số:** `7` *(Bẫy: chỉ kiểm tra $2x^2 - 15x + 23 \ge 0$ thấy tại $x = 2$ cho $1 > 0$ nên nhận nhầm cả $x = 2$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Bài toán chèo thuyền qua sông)
Một đoạn sông thẳng có bề rộng $AH = 3\text{ km}$ ($H$ là hình chiếu vuông góc của vị trí xuất phát $A$ sang bờ đối diện). Một người muốn đi từ $A$ đến trạm $B$ ở bờ bên kia (cách $H$ một khoảng $HB = 7\text{ km}$) bằng cách: chèo thuyền thẳng từ $A$ đến một điểm $M$ nằm trên đoạn $HB$ (đặt $HM = x\text{ km}$, với $0 \le x \le 7$) ở vận tốc $5\text{ km/h}$, rồi đi xe đạp dọc theo bờ từ $M$ đến $B$ ở vận tốc $15\text{ km/h}$. Biết tổng thời gian di chuyển từ $A$ đến $B$ đúng bằng $1{,}2$ giờ ($1$ giờ $12$ phút). Tính khoảng cách $x = HM$ (đơn vị: km).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Trong tam giác vuông $AHM$ ($\widehat{H} = 90^\circ$), độ dài quãng đường chèo thuyền là $AM = \sqrt{AH^2 + HM^2} = \sqrt{x^2 + 9}$ (km).
- Quãng đường đi xe đạp dọc bờ là $MB = HB - HM = 7 - x$ (km).
- Tổng thời gian di chuyển bằng $1{,}2$ giờ, ta lập được phương trình:
  $$\frac{\sqrt{x^2 + 9}}{5} + \frac{7 - x}{15} = 1{,}2$$
- Quy đồng mẫu số chung là $15$ ($1{,}2 \cdot 15 = 18$) và cô lập căn thức:
  $$3\sqrt{x^2 + 9} + 7 - x = 18 \Leftrightarrow 3\sqrt{x^2 + 9} = x + 11$$
- Bình phương hai vế:
  $$9(x^2 + 9) = (x + 11)^2 \Leftrightarrow 9x^2 + 81 = x^2 + 22x + 121 \Leftrightarrow 8x^2 - 22x - 40 = 0$$
  $$\Leftrightarrow 4x^2 - 11x - 20 = 0 \Leftrightarrow x = 4 \text{ hoặc } x = -\frac{5}{4}$$
- Vì điều kiện thực tế $0 \le x \le 7$, ta loại $x = -\dfrac{5}{4}$ và nhận $x = 4\text{ km}$ (thử lại thấy $\dfrac{\sqrt{16 + 9}}{5} + \dfrac{7 - 4}{15} = 1 + 0{,}2 = 1{,}2$ giờ, đúng!).
- **Đáp số:** `4`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $m$ dùng Parabol trên $[1; +\infty)$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ sao cho phương trình:
$$\sqrt{2x^2 - 10x + m} = x - 1$$
có đúng **$2$ nghiệm thực phân biệt**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Áp dụng phép biến đổi tương đương cho phương trình một căn:
  $$\sqrt{2x^2 - 10x + m} = x - 1 \Leftrightarrow \begin{cases} x - 1 \ge 0 \\ 2x^2 - 10x + m = (x - 1)^2 \end{cases}$$
  $$\Leftrightarrow \begin{cases} x \ge 1 \\ x^2 - 8x + m - 1 = 0 \end{cases} \Leftrightarrow \begin{cases} x \ge 1 \\ m = -x^2 + 8x + 1 \end{cases}$$
- Xét hàm số bậc hai $y = f(x) = -x^2 + 8x + 1$ trên nửa khoảng $[1; +\infty)$:
  + Parabol có bề lõm quay xuống ($a = -1 < 0$), hoành độ đỉnh $x_I = 4 \in [1; +\infty)$ với $y_I = f(4) = -16 + 32 + 1 = 17$.
  + Tại điểm đầu mút $x = 1$: $f(1) = -1 + 8 + 1 = 8$.
  + Trên $[1; +\infty)$, đồ thị đi từ $8$ (tại $x = 1$) tăng lên đến đỉnh $17$ (tại $x = 4$), rồi giảm dần xuống $-\infty$.
- Đường thẳng ngang $y = m$ cắt đồ thị trên $[1; +\infty)$ tại **đúng $2$ điểm phân biệt** khi và chỉ khi:
  $$8 \le m < 17$$
  *(Kiểm tra tại $m = 8$: cho $x = 1$ và $x = 7$, cả hai đều $\ge 1$, đúng 2 nghiệm!).*
- Vì $m \in \mathbb{Z}$ nên $m \in \{8; 9; 10; 11; 12; 13; 14; 15; 16\}$, gồm $16 - 8 + 1 = 9$ giá trị nguyên.
- **Đáp số:** `9` *(Bẫy: quên điều kiện $x \ge 1$ sẽ chỉ xét $\Delta > 0$ và ra vô số giá trị $m < 17$; hoặc quên dấu `=` ở $m = 8$ sẽ đếm thiếu còn `8`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 18 – Dạng 02: Phương trình một căn √f(x) = dx + e (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra ngay giúp tôi: tôi có nhớ kiểm tra dấu của vế phải dx + e >= 0 (bằng cách thay thẳng vào phương trình gốc) không, có cô lập căn trước khi bình phương ở Câu 3 không, hay ở Câu 4 có lập luận đúng trên miền x >= 1 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán √f(x) = dx + e có nghiệm ngoại lai hoặc bài toán thực tế tính quãng đường để tôi luyện tiếp.
```
