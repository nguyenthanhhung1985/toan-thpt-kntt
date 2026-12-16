# 🔹 Bài 22 – Dạng 02: Parabol chính tắc $y^2 = 2px$ & Ứng dụng

> **Mục tiêu:** Xác định chính xác tham số tiêu $p$, tọa độ tiêu điểm $F$, phương trình đường chuẩn $\Delta$ của parabol chính tắc $y^2 = 2px$; vận dụng thành thạo tính chất $MF = x_M + \dfrac{p}{2}$ và mô hình chảo parabol thực tế.

---

## 1. Bộ công thức Parabol chính tắc $(P): y^2 = 2px$ ($p > 0$)
- **Tham số tiêu:** **$p$** *(lấy hệ số đứng trước $x$ **chia cho $2$**!)*.
- **Tọa độ tiêu điểm:** **$F\left(\dfrac{p}{2};\; 0\right)$**.
- **Phương trình đường chuẩn:** **$\Delta: x = -\dfrac{p}{2}$** *(hay $x + \dfrac{p}{2} = 0$)*.
- **Tính chất đặc trưng:** Với mọi điểm $M(x_M; y_M) \in (P)$ (luôn có $x_M \ge 0$), khoảng cách từ $M$ đến tiêu điểm $F$ bằng khoảng cách từ $M$ đến đường chuẩn $\Delta$:
  $$MF = d(M, \Delta) = x_M + \frac{p}{2}$$
- **Với dây cung $AB$ đi qua tiêu điểm $F$:** Vì $F$ nằm giữa $A$ và $B$ nên độ dài dây cung bằng:
  $$AB = AF + BF = \left(x_A + \frac{p}{2}\right) + \left(x_B + \frac{p}{2}\right) = x_A + x_B + p$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đọc nhầm $p$ bằng cả hệ số của $x$:** Ví dụ với $y^2 = 8x$, phải viết $2p = 8 \Rightarrow p = 4$ và $F(2; 0)$; rất nhiều bạn đọc nhầm $p = 8 \Rightarrow F(4; 0)$!
2. **Quên chia đôi bề rộng miệng chảo parabol khi gắn tọa độ thực tế:** Khi chảo đặt ngang đối xứng qua $Ox$, đường kính miệng chảo bằng $80\text{ cm}$ thì tung độ mép chảo chỉ là **$y = 40\text{ cm}$** (bán kính!), không phải $y = 80$!
3. **Nhầm dấu phương trình đường chuẩn:** Tiêu điểm là $F\left(+\dfrac{p}{2}; 0\right)$ thì đường chuẩn phải nằm phía đối diện là $x = -\dfrac{p}{2}$ (dấu âm!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho parabol $(P)$ có phương trình chính tắc $y^2 = 8x$. Gọi $p$ là tham số tiêu, $F(x_F; 0)$ là tiêu điểm và $\Delta: x = d$ là đường chuẩn của $(P)$. Tính giá trị biểu thức $T = p + x_F - d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- So sánh $y^2 = 8x$ với dạng chính tắc $y^2 = 2px$, ta có $2p = 8 \Rightarrow p = 4$.
- Tọa độ tiêu điểm là $F\left(\dfrac{p}{2}; 0\right) = (2; 0) \Rightarrow x_F = 2$.
- Phương trình đường chuẩn là $\Delta: x = -\dfrac{p}{2} = -2 \Rightarrow d = -2$.
- Vậy $T = 4 + 2 - (-2) = 8$.
- **Đáp số:** `8` *(Bẫy: đọc nhầm $p = 8$ hoặc nhầm dấu $d = +2$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy lập $(P)$ qua điểm & dùng tính chất $NF = x_N + \frac{p}{2}$)
Biết parabol $(P): y^2 = 2px$ ($p > 0$) đi qua điểm $M(2; -4)$. Tính khoảng cách từ điểm $N(5; y_N)$ thuộc $(P)$ đến tiêu điểm $F$ của $(P)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $M(2; -4) \in (P)$ nên thay $x = 2, y = -4$ vào phương trình $y^2 = 2px$:
  $$(-4)^2 = 2p\cdot 2 \Leftrightarrow 16 = 4p \Leftrightarrow p = 4$$
- Theo tính chất định nghĩa của parabol, khoảng cách từ điểm $N(5; y_N) \in (P)$ đến tiêu điểm $F$ bằng khoảng cách từ $N$ đến đường chuẩn $\Delta: x = -\dfrac{p}{2}$:
  $$NF = x_N + \frac{p}{2} = 5 + \frac{4}{2} = 7$$
  *(Kiểm tra lại bằng công thức khoảng cách: $F(2; 0)$, $y_N^2 = 8\cdot 5 = 40 \Rightarrow NF = \sqrt{(5 - 2)^2 + 40} = \sqrt{49} = 7$).*
- **Đáp số:** `7`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chảo thu sóng Parabol)
Một chiếc chảo ăng-ten thu sóng vệ tinh có mặt cắt qua trục đối xứng là một parabol $(P): y^2 = 2px$ ($p > 0$) nằm ngang (đỉnh chảo nằm tại gốc tọa độ $O(0; 0)$, trục đối xứng trùng với $Ox$, đơn vị: cm). Chảo có miệng rộng (đường kính miệng) bằng $80\text{ cm}$ và độ sâu tính từ mặt phẳng miệng chảo đến đỉnh $O$ bằng $10\text{ cm}$. Để thu tín hiệu mạnh nhất, bộ thu được gắn đúng tại **tiêu điểm $F$** của parabol. Hỏi bộ thu tín hiệu cách đỉnh chảo $O$ bao nhiêu cm?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì chảo đối xứng qua trục $Ox$, độ sâu $10\text{ cm}$ ứng với hoành độ $x = 10$ và đường kính miệng $80\text{ cm}$ ứng với bán kính miệng $y = \dfrac{80}{2} = 40\text{ cm}$.
- Do đó mép trên của miệng chảo là điểm $M(10; 40)$ thuộc $(P): y^2 = 2px$.
- Thay tọa độ $M(10; 40)$ vào phương trình:
  $$40^2 = 2p \cdot 10 \Leftrightarrow 1600 = 20p \Leftrightarrow p = 80\text{ (cm)}$$
- Tiêu điểm $F\left(\dfrac{p}{2}; 0\right) = (40; 0)$, nên khoảng cách từ bộ thu tín hiệu đến đỉnh chảo $O$ là $OF = \dfrac{p}{2} = 40\text{ cm}$.
- **Đáp số:** `40` *(Bẫy: quên chia đôi đường kính $80\text{ cm}$, thay nhầm $y = 80$ sẽ ra sai thành `160`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dây cung qua tiêu điểm Parabol)
Cho parabol $(P): y^2 = 4x$ có tiêu điểm $F(1; 0)$. Một đường thẳng $d$ đi qua tiêu điểm $F$ cắt $(P)$ tại hai điểm phân biệt $A$ và $B$ sao cho độ dài dây cung $AB = 20$. Gọi $M$ là trung điểm của đoạn thẳng $AB$. Tính hoành độ của điểm $M$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Từ $(P): y^2 = 4x$, ta có $2p = 4 \Rightarrow p = 2$, tiêu điểm $F(1; 0)$.
- Gọi $A(x_A; y_A)$ và $B(x_B; y_B)$ thuộc $(P)$. Vì đường thẳng $d$ đi qua $F$ và cắt hai nhánh của $(P)$ tại $A, B$ nên điểm $F$ nằm giữa $A$ và $B$, suy ra:
  $$AB = AF + BF$$
- Áp dụng công thức bán kính qua tiêu cho từng điểm trên parabol ($AF = x_A + \dfrac{p}{2} = x_A + 1$, $BF = x_B + \dfrac{p}{2} = x_B + 1$):
  $$AB = (x_A + 1) + (x_B + 1) = x_A + x_B + 2$$
- Theo giả thiết $AB = 20$, ta được:
  $$x_A + x_B + 2 = 20 \Leftrightarrow x_A + x_B = 18$$
- Hoành độ trung điểm $M$ của $AB$ là:
  $$x_M = \frac{x_A + x_B}{2} = \frac{18}{2} = 9$$
  *(Kiểm tra sự tồn tại: với đường thẳng $x = 2y + 1$ qua $F$, phương trình hoành độ cho $x_A + x_B = 18$, $AB = 20$, hoàn toàn tồn tại).*
- **Đáp số:** `9`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 22 – Dạng 02: Parabol chính tắc y^2 = 2px & Ứng dụng (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ chia 2 hệ số của x để tìm p không, có đặt đúng dấu âm cho đường chuẩn x = -p/2 không, có chia đôi đường kính miệng chảo parabol ở Câu 3 không, hay ở Câu 4 có nhớ công thức AB = x_A + x_B + p không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm điểm M trên parabol (P) cách tiêu điểm F một khoảng cho trước để tôi luyện tiếp.
```
