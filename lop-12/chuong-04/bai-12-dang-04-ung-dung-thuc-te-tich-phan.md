# 🔹 Bài 12 (Lớp 12) – Dạng 04: Ứng dụng thực tế của Tích phân (`Bài 4.12, 4.13` SGK)

> **Mục tiêu:** Giải quyết trọn vẹn các bài toán thực tế trọng tâm của Bài 12 SGK Kết nối tri thức: tính lượng chất tích lũy trong khoảng $[t_1; t_2]$ ($\Delta Q = \int_{t_1}^{t_2} Q'(t)\,dt$), phân biệt rõ **độ dịch chuyển** $\int_{a}^{b} v(t)\,dt$ với **tổng quãng đường** $\int_a^b |v(t)|\,dt$ (`Bài 4.12`), và chuyển động nhiều giai đoạn.

---

## 1. Bảng công thức Ứng dụng thực tế Tích phân

| Mô hình thực tế (SGK KNTT) | Công thức Tích phân chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Lượng nước / Chi phí / Dân số tăng thêm** từ $t_1$ đến $t_2$ (`Bài 4.13`) | $$\Delta Q = Q(t_2) - Q(t_1) = \int_{t_1}^{t_2} Q'(t)\,dt$$ | Không cần tìm hằng số $C$ như ở Bài 11 Nguyên hàm! |
| **Độ dịch chuyển** trong $[t_1; t_2]$ | $\Delta s = \displaystyle\int_{t_1}^{t_2} v(t)\,dt$ | Có thể âm/dương/bằng $0$ nếu vật quay lại chỗ cũ. |
| **Tổng quãng đường đi được** (`Bài 4.12`) | **$S = \displaystyle\int_{t_1}^{t_2} |v(t)|\,dt$** | **BẮT BUỘC giải $v(t) = 0$** trong $(t_1; t_2)$ để tách đoạn khi vật đổi chiều chuyển động! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng nhầm $\int_0^4 v(t)\,dt$ để tính "Tổng quãng đường":** Nếu $v(t)$ âm trên một khoảng (vật chạy lùi lại), tích phân không có dấu trị tuyệt đối sẽ bị trừ bớt đi!
2. **Ở bài toán chuyển động $3$ giai đoạn nối tiếp (tăng tốc $\rightarrow$ chạy đều $\rightarrow$ hãm phanh):** Lấy nhầm mốc thời gian hoặc quên tính vận tốc đạt được ở cuối giai đoạn $1$ làm vận tốc ban đầu của giai đoạn $2$ và $3$!
3. **Tính sai cận thời gian** (ví dụ "từ phút thứ $2$ đến phút thứ $5$" là tích phân từ $2$ đến $5$, không phải từ $0$ đến $5$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Lượng nước bơm vào bồn — Bài 4.13 SGK)
Một bồn chứa nước được mở vòi bơm nước vào với tốc độ (lưu lượng) tại thời điểm $t$ phút ($t \ge 0$) là $Q'(t) = 6t + 4$ (lít/phút). Tính tổng lượng nước bơm được vào bồn trong khoảng thời gian từ phút thứ $2$ đến phút thứ $5$ (đơn vị lít).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Lượng nước bơm thêm được từ $t = 2$ đến $t = 5$ là tích phân của tốc độ $Q'(t)$ trên $[2; 5]$:
  $$\Delta Q = \int_2^5 (6t + 4)\,dt = \Big.\left(3t^2 + 4t\right)\Big|_2^5 = (3\cdot 25 + 4\cdot 5) - (3\cdot 4 + 4\cdot 2) = 95 - 20 = 75\text{ (lít)}$$
- **Đáp số:** `75`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế Kinh tế / Tổng chi phí tăng thêm khi mở rộng sản xuất)
Một nhà máy có chi phí biên (đơn vị nghìn đồng/sản phẩm) khi sản xuất sản phẩm thứ $x$ là $C'(x) = 0{,}6 x^2 + 4x + 20$. Hỏi khi tăng mức sản xuất từ $10$ sản phẩm lên $20$ sản phẩm, tổng chi phí sản xuất của nhà máy **tăng thêm** bao nhiêu nghìn đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chi phí tăng thêm khi sản lượng tăng từ $10$ lên $20$ sản phẩm chính là $C(20) - C(10)$:
  $$\Delta C = \int_{10}^{20} (0{,}6 x^2 + 4x + 20)\,dx = \Big.\left(0{,}2 x^3 + 2x^2 + 20x\right)\Big|_{10}^{20}$$
- Thay hai cận:
  + Tại $x = 20$: $0{,}2\cdot 8000 + 2\cdot 400 + 20\cdot 20 = 1600 + 800 + 400 = 2800$.
  + Tại $x = 10$: $0{,}2\cdot 1000 + 2\cdot 100 + 20\cdot 10 = 200 + 200 + 200 = 600$.
- Vậy $\Delta C = 2800 - 600 = 2200$ (nghìn đồng).
- **Đáp số:** `2200`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế Vật lý / Tổng quãng đường chất điểm có đảo chiều — Bài 4.12 SGK)
Một chất điểm chuyển động thẳng với vận tốc biến thiên theo thời gian là $v(t) = 3t^2 - 12t + 9$ ($\text{m/s}$, $t \ge 0$). Tính **tổng quãng đường** chất điểm đi được trong $4$ giây đầu tiên kể từ lúc $t = 0$ đến $t = 4$ giây (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tổng quãng đường đi được là $S = \displaystyle\int_0^4 |v(t)|\,dt = \displaystyle\int_0^4 |3t^2 - 12t + 9|\,dt$.
- Giải $v(t) = 0$: $3t^2 - 12t + 9 = 0 \Leftrightarrow t = 1$ hoặc $t = 3$ (cả hai đều thuộc $[0; 4]$).
- Xét dấu $v(t)$: dương trên $[0; 1]$ và $[3; 4]$, **âm** trên $(1; 3)$ (chất điểm đi lùi lại).
- Tách tích phân trên $3$ đoạn (đặt nguyên hàm là $F(t) = t^3 - 6t^2 + 9t$):
  + Đoạn $[0; 1]$: $\displaystyle\int_0^1 v(t)\,dt = F(1) - F(0) = 4 - 0 = 4\text{ (m)}$.
  + Đoạn $[1; 3]$: $\displaystyle\int_1^3 \big(-v(t)\big)\,dt = -\big(F(3) - F(1)\big) = -(0 - 4) = 4\text{ (m)}$.
  + Đoạn $[3; 4]$: $\displaystyle\int_3^4 v(t)\,dt = F(4) - F(3) = 4 - 0 = 4\text{ (m)}$.
- Tổng quãng đường đi được là: $S = 4 + 4 + 4 = 12\text{ (m)}$.
- **Đáp số:** `12` *(Bẫy: quên dấu trị tuyệt đối chỉ tính $\int_0^4 v(t)dt = 4$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chuyển động gồm $3$ giai đoạn nối tiếp nhau)
Một ô tô đang chuyển động với vận tốc $12\text{ m/s}$ thì người lái tăng tốc đều với gia tốc $a = 2\text{ m/s}^2$ trong $4$ giây đầu tiên; ngay sau đó xe giữ nguyên tốc độ vừa đạt được để chạy đều trong $5$ giây tiếp theo; cuối cùng người lái đạp phanh cho xe chuyển động chậm dần đều với gia tốc $a' = -4\text{ m/s}^2$ cho đến khi xe dừng hẳn. Tính **tổng quãng đường** ô tô đi được trong cả quá trình trên kể từ lúc bắt đầu tăng tốc (đơn vị mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Giai đoạn 1 (Tăng tốc $4$ giây đầu, từ $v_0 = 12\text{ m/s}$ với $a = 2$):**
  + Vận tốc tại giây thứ $t$ ($0 \le t \le 4$): $v_1(t) = 12 + 2t$.
  + Quãng đường đi được: $s_1 = \displaystyle\int_0^4 (12 + 2t)\,dt = \Big.(12t + t^2)\Big|_0^4 = 48 + 16 = 64\text{ (m)}$.
  + Vận tốc đạt được ở cuối giai đoạn $1$: $v_1(4) = 12 + 2\cdot 4 = 20\text{ (m/s)}$.
- **Giai đoạn 2 (Chạy đều ở $20\text{ m/s}$ trong $5$ giây tiếp theo):**
  + Quãng đường đi được: $s_2 = \displaystyle\int_0^5 20\,dt = 20 \cdot 5 = 100\text{ (m)}$.
- **Giai đoạn 3 (Chậm dần đều từ $20\text{ m/s}$ với $a' = -4$ đến lúc dừng hẳn):**
  + Đặt lại đồng hồ $t \ge 0$ cho giai đoạn phanh: $v_3(t) = 20 - 4t$. Xe dừng khi $v_3(t) = 0 \Leftrightarrow t = 5\text{ (giây)}$.
  + Quãng đường đi được: $s_3 = \displaystyle\int_0^5 (20 - 4t)\,dt = \Big.(20t - 2t^2)\Big|_0^5 = 100 - 50 = 50\text{ (m)}$.
- Tổng quãng đường cả $3$ giai đoạn: $S = 64 + 100 + 50 = 214\text{ (m)}$.
- **Đáp số:** `214`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 12 – Dạng 04: Ứng dụng thực tế Tích phân (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tách đúng 3 khoảng [0; 1], [1; 3], [3; 4] để lấy giá trị tuyệt đối cho tổng quãng đường không, và ở Câu 4 có nối đúng vận tốc cuối giai đoạn 1 sang làm vận tốc đầu của giai đoạn 2 và 3 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, tại thời điểm t = 4 giây thì chất điểm đang đứng cách vị trí xuất phát ban đầu bao nhiêu mét?
```
