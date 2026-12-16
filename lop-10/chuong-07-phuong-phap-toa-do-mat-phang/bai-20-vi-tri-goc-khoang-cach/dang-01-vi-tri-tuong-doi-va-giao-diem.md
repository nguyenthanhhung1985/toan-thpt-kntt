# 🔹 Bài 20 – Dạng 01: Vị trí tương đối & Giao điểm hai đường thẳng

> **Mục tiêu:** Xác định chính xác khi nào hai đường thẳng cắt nhau, song song, trùng nhau hoặc vuông góc; giải đúng bài toán tham số (không bị sập bẫy trùng nhau) và giải quyết bài toán cực trị khoảng cách qua đối xứng.

---

## 1. Quy trình xét vị trí tương đối & Tìm giao điểm chuẩn
Cho hai đường thẳng $\Delta_1: a_1x + b_1y + c_1 = 0$ (VTPT $\vec{n}_1 = (a_1; b_1)$) và $\Delta_2: a_2x + b_2y + c_2 = 0$ (VTPT $\vec{n}_2 = (a_2; b_2)$):
- **Cách 1 (Giải hệ phương trình — dùng được trong mọi trường hợp, kể cả có hệ số $= 0$):**
  $$\begin{cases} a_1x + b_1y + c_1 = 0 \\ a_2x + b_2y + c_2 = 0 \end{cases}$$
  + Hệ có **1 nghiệm duy nhất** $(x_0; y_0)$ $\Rightarrow$ $\Delta_1$ **cắt** $\Delta_2$ tại $M(x_0; y_0)$. *(Đặc biệt: $\Delta_1 \perp \Delta_2 \Leftrightarrow a_1a_2 + b_1b_2 = 0$).*
  + Hệ **vô nghiệm** $\Rightarrow$ $\Delta_1$ **song song** $\Delta_2$.
  + Hệ **vô số nghiệm** $\Rightarrow$ $\Delta_1$ **trùng** $\Delta_2$.
- **Cách 2 (Lập tỉ số nhanh khi $a_2, b_2, c_2 \ne 0$):**
  + **Cắt nhau:** $\dfrac{a_1}{a_2} \ne \dfrac{b_1}{b_2}$ (tức $a_1b_2 - a_2b_1 \ne 0$).
  + **Song song:** $\dfrac{a_1}{a_2} = \dfrac{b_1}{b_2} \ne \dfrac{c_1}{c_2}$.
  + **Trùng nhau:** $\dfrac{a_1}{a_2} = \dfrac{b_1}{b_2} = \dfrac{c_1}{c_2}$.
- **Xét vị trí 2 điểm $A, B$ đối với đường thẳng $\Delta: ax + by + c = 0$:**
  + Tính tích $T = (ax_A + by_A + c)(ax_B + by_B + c)$: nếu $T > 0$ thì $A, B$ nằm **cùng một phía** với $\Delta$; nếu $T < 0$ thì $A, B$ nằm **khác phía** với $\Delta$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên kiểm tra $\ne \dfrac{c_1}{c_2}$ khi tìm $m$ để hai đường thẳng SONG SONG:** Chỉ giải $\dfrac{a_1}{a_2} = \dfrac{b_1}{b_2}$ rồi chọn cả giá trị làm cho $\dfrac{a_1}{a_2} = \dfrac{b_1}{b_2} = \dfrac{c_1}{c_2}$ (lúc đó hai đường thẳng **trùng nhau**, không phải song song!).
2. **Chia tỉ số khi mẫu thức chứa $m$ có thể bằng $0$:** An toàn nhất là giải $a_1b_2 - a_2b_1 = 0$ trước, rồi **thay trực tiếp** từng giá trị $m$ vào hai phương trình để phân biệt song song hay trùng nhau.
3. **Ở bài toán tìm $M \in \Delta$ để $MA + MB$ nhỏ nhất khi $A, B$ cùng phía, lấy nhầm giao điểm của $AB$ với $\Delta$ (hoặc hình chiếu của $A$):** Phải lấy điểm **$A'$ đối xứng với $A$ qua $\Delta$**, rồi tìm giao điểm của đường thẳng **$A'B$** với $\Delta$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong mặt phẳng tọa độ $Oxy$, cho hai đường thẳng $d_1: \begin{cases} x = 1 + 2t \\ y = 3 - t \end{cases}$ và $d_2: 3x + 2y - 13 = 0$. Biết $d_1$ và $d_2$ cắt nhau tại điểm $M(x_M; y_M)$. Tính tổng $x_M + y_M$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Thay biểu thức tham số của $d_1$ vào phương trình tổng quát của $d_2$:
  $$3(1 + 2t) + 2(3 - t) - 13 = 0 \Leftrightarrow 3 + 6t + 6 - 2t - 13 = 0 \Leftrightarrow 4t - 4 = 0 \Leftrightarrow t = 1$$
- Thay $t = 1$ vào $d_1$, ta được tọa độ giao điểm $M(1 + 2\cdot 1;\; 3 - 1) = (3; 2)$.
- Vậy $x_M + y_M = 3 + 2 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy song song vs trùng nhau)
Tìm giá trị của tham số $m$ để hai đường thẳng sau **song song** với nhau:
$$d_1: (m - 1)x + 2y - 4 = 0 \quad \text{và} \quad d_2: 3x + (m + 4)y - 6m = 0$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Để hai đường thẳng song song (hoặc trùng nhau), hai VTPT phải cùng phương:
  $$(m - 1)(m + 4) - 2\cdot 3 = 0 \Leftrightarrow m^2 + 3m - 10 = 0 \Leftrightarrow m = 2 \text{ hoặc } m = -5$$
- **Thử lại từng giá trị** vào hai phương trình để kiểm tra song song hay trùng nhau:
  + Với $m = 2$: $d_1: x + 2y - 4 = 0$ và $d_2: 3x + 6y - 12 = 0 \Leftrightarrow x + 2y - 4 = 0$. Hai đường thẳng **trùng nhau** $\Rightarrow$ **loại** $m = 2$.
  + Với $m = -5$: $d_1: -6x + 2y - 4 = 0 \Leftrightarrow 3x - y + 2 = 0$ và $d_2: 3x - y + 30 = 0$. Hai đường thẳng **song song** $\Rightarrow$ **nhận** $m = -5$.
- **Đáp số:** `-5` *(Bẫy: quên thử lại sẽ nhận cả `2` hoặc chọn nhầm `2`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Giao điểm & Đường thẳng vuông góc)
Trên bản đồ quy hoạch gắn hệ trục tọa độ $Oxy$, hai khu dân cư nằm tại $A(1; 3)$ và $B(4; -1)$. Một tuyến đường sắt được thiết kế đi qua giao điểm $I$ của hai tuyến đường $d_1: 2x - y - 1 = 0$ và $d_2: x + 2y - 8 = 0$, đồng thời **vuông góc** với đoạn đường nối hai khu dân cư $AB$. Tuyến đường sắt này có phương trình tổng quát dạng $3x + by + c = 0$. Tính giá trị biểu thức $P = b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tìm tọa độ giao điểm $I$ của $d_1$ và $d_2$ bằng cách giải hệ:
  $$\begin{cases} 2x - y = 1 \\ x + 2y = 8 \end{cases} \Leftrightarrow \begin{cases} y = 2x - 1 \\ x + 2(2x - 1) = 8 \end{cases} \Leftrightarrow \begin{cases} x = 2 \\ y = 3 \end{cases} \Rightarrow I(2; 3)$$
- Tuyến đường sắt vuông góc với $AB$ nên nhận $\overrightarrow{AB} = (4 - 1;\; -1 - 3) = (3; -4)$ làm VTPT.
- Phương trình đường thẳng đi qua $I(2; 3)$ có VTPT $\vec{n} = (3; -4)$ là:
  $$3(x - 2) - 4(y - 3) = 0 \Leftrightarrow 3x - 4y + 6 = 0$$
- Đối chiếu với $3x + by + c = 0$, ta được $b = -4$ và $c = 6$. Vậy $P = -4 + 6 = 2$.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Cực trị $MA + MB$ qua điểm đối xứng)
Trong mặt phẳng tọa độ $Oxy$, cho hai điểm $A(1; 1)$, $B(2; 0)$ và đường thẳng $\Delta: x + y - 5 = 0$. Tìm **hoành độ** của điểm $M$ nằm trên đường thẳng $\Delta$ sao cho tổng khoảng cách $MA + MB$ đạt giá trị **nhỏ nhất**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Kiểm tra vị trí của $A, B$ so với $\Delta: x + y - 5 = 0$:
  + Thay $A(1; 1)$: $1 + 1 - 5 = -3 < 0$.
  + Thay $B(2; 0)$: $2 + 0 - 5 = -3 < 0$.
  Vì cùng dấu âm nên $A$ và $B$ nằm **cùng một phía** đối với đường thẳng $\Delta$.
- Tìm điểm $A'$ đối xứng với $A(1; 1)$ qua $\Delta$:
  + Đường thẳng $AA'$ qua $A(1; 1)$ vuông góc với $\Delta$ ($\vec{n}_\Delta = (1; 1)$) có VTCP $(1; 1)$ $\Rightarrow$ VTPT $(1; -1)$: $x - y = 0$.
  + Hình chiếu $H$ của $A$ trên $\Delta$ là giao của $x - y = 0$ và $x + y - 5 = 0$, được $H\left(\dfrac{5}{2};\; \dfrac{5}{2}\right)$.
  + Suy ra $A' = 2H - A = (4; 4)$.
- Với mọi $M \in \Delta$, ta luôn có $MA = MA'$, nên $MA + MB = MA' + MB \ge A'B$. Dấu `=` xảy ra khi $M$ là giao điểm của đoạn thẳng $A'B$ và $\Delta$ (vì $A'$ và $B$ đã nằm khác phía đối với $\Delta$).
- Phương trình đường thẳng $A'B$ qua $A'(4; 4)$ và $B(2; 0)$ ($\overrightarrow{BA'} = (2; 4) \Rightarrow$ VTPT $(2; -1)$):
  $$2(x - 2) - 1(y - 0) = 0 \Leftrightarrow 2x - y - 4 = 0$$
- Giao điểm $M$ của $A'B$ và $\Delta$ là nghiệm của hệ:
  $$\begin{cases} 2x - y - 4 = 0 \\ x + y - 5 = 0 \end{cases} \Leftrightarrow \begin{cases} x = 3 \\ y = 2 \end{cases} \Rightarrow M(3; 2)$$
- Vậy hoành độ điểm $M$ là $3$.
- **Đáp số:** `3` *(Bẫy: nhầm $M$ là hình chiếu vuông góc $H$ sẽ ra sai thành `2,5`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 20 – Dạng 01: Vị trí tương đối & Giao điểm (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có kiểm tra lại trường hợp trùng nhau khi giải tham số song song không, có thay đúng tham số t để tìm giao điểm giữa tham số và tổng quát không, hay ở Câu 4 có kiểm tra cùng phía/khác phía trước khi lấy điểm đối xứng không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tìm m để hai đường thẳng vuông góc hoặc ba đường thẳng đồng quy để tôi luyện tiếp.
```
