# 🔹 Bài 15 (Lớp 11) – Dạng 01: Giới hạn dãy số & Cấp số nhân lùi vô hạn

> **Mục tiêu:** Thành thạo kỹ thuật chia bậc cao nhất (cho đa thức và hàm mũ $q^n$), nhận biết đúng dạng vô định $\infty - \infty$ để nhân lượng liên hợp, tính nhanh tổng cấp số nhân lùi vô hạn $S = \dfrac{u_1}{1 - q}$ và xử lý bài toán tìm tham số từ giới hạn.

---

## 1. Bốn quy tắc giải nhanh chuẩn SGK Toán 11 KNTT
- **Quy tắc 1 (Các giới hạn cơ bản cần nhớ):**
  $$\lim \frac{1}{n^k} = 0\;\; (k \in \mathbb{N}^*);\qquad \lim q^n = 0\;\; (\text{khi } |q| < 1);\qquad \lim q^n = +\infty\;\; (\text{khi } q > 1)$$
- **Quy tắc 2 (Giới hạn phân thức $\dfrac{P(n)}{Q(n)}$ và phân thức chứa mũ):**
  + Với đa thức / căn thức bậc $k$: chia cả tử và mẫu cho **$n^k$ có bậc cao nhất ở mẫu** (nhớ $\sqrt{n^2} = n$ vì $n > 0$).
  + Với hàm mũ: chia cả tử và mẫu cho **$b^n$ có cơ số $|b|$ lớn nhất**.
- **Quy tắc 3 (Dạng vô định $\infty - \infty$ chứa căn $\sqrt{a^2 n^2 + bn + c} - an$):**
  + **Bắt buộc nhân lượng liên hợp** $(A - B)(A + B) = A^2 - B^2$ để khử $n^2$:
    $$\sqrt{a^2n^2 + bn + c} - an = \frac{bn + c}{\sqrt{a^2n^2 + bn + c} + an} \longrightarrow \frac{b}{2a} \quad (a > 0)$$
  + *(Lưu ý: nếu hệ số hai số hạng KHÔNG triệt tiêu — ví dụ $\sqrt{4n^2 + n} - n \approx 2n - n = n$ — thì không cần nhân liên hợp, giới hạn ra thẳng $\pm\infty$!)*
- **Quy tắc 4 (Cấp số nhân lùi vô hạn có $|q| < 1$):**
  $$S = u_1 + u_2 + \dots + u_n + \dots = \frac{u_1}{1 - q}$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Rút $n$ ra ngoài dạng vô định $\infty - \infty$ rồi kết luận bằng $0$:** Khi gặp $\sqrt{4n^2 - 12n + 1} - 2n$, nếu rút $n$ ra viết thành $n(\sqrt{4 - 0 + 0} - 2) = n\cdot 0 = 0$ là **SAI HOÀN TOÀN** (vì $\infty \cdot 0$ là dạng vô định!). Phải nhân lượng liên hợp!
2. **Đưa sai mẫu hoặc quên nhân $2$ trong bài toán bóng nảy vô hạn:** Ở bài toán quả bóng nảy lên rồi rơi xuống đến khi dừng hẳn, đoạn rơi đầu tiên ($h_0$) chỉ đi **1 lần**, còn từ nhịp nảy tiếp theo đều phải nhân **$2$** ($u_1 = 2 h_0 q$) trước khi áp dụng $S = \dfrac{u_1}{1 - q}$.
3. **Không khử bậc cao nhất trước khi giải tìm tham số $a, b$ trong $\lim(\sqrt{4n^2 + an + 3} + bn) = 5$:** Phải lập luận ngay hệ số của $n$ triệt tiêu ($2 + b = 0 \Rightarrow b = -2$) trước, nếu không giới hạn sẽ là $\pm\infty$ (không thể bằng $5$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Phân thức & Hàm mũ)
Tính giá trị tổng hai giới hạn sau:
$$L = \lim \frac{6n^2 - 5n + 1}{2n^2 + 3n - 4} + \lim \frac{4\cdot 3^n + 2^n}{2\cdot 3^n - 5}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính giới hạn thứ nhất bằng cách chia cả tử và mẫu cho $n^2$:
  $$\lim \frac{6 - \dfrac{5}{n} + \dfrac{1}{n^2}}{2 + \dfrac{3}{n} - \dfrac{4}{n^2}} = \frac{6}{2} = 3$$
- Tính giới hạn thứ hai bằng cách chia cả tử và mẫu cho $3^n$:
  $$\lim \frac{4 + \left(\dfrac{2}{3}\right)^n}{2 - 5\cdot \left(\dfrac{1}{3}\right)^n} = \frac{4 + 0}{2 - 0} = 2$$
  *(vì $\left|\dfrac{2}{3}\right| < 1$ và $\left|\dfrac{1}{3}\right| < 1$ nên $\lim\left(\dfrac{2}{3}\right)^n = \lim\left(\dfrac{1}{3}\right)^n = 0$).*
- Vậy $L = 3 + 2 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nhân liên hợp dạng $\infty - \infty$)
Tính giá trị giới hạn:
$$I = \lim \left(\sqrt{4n^2 - 12n + 1} - 2n + 1\right)$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hai số hạng đầu có dạng vô định $\infty - \infty$, ta nhân và chia cho biểu thức liên hợp $\sqrt{4n^2 - 12n + 1} + 2n$:
  $$\sqrt{4n^2 - 12n + 1} - 2n = \frac{(4n^2 - 12n + 1) - 4n^2}{\sqrt{4n^2 - 12n + 1} + 2n} = \frac{-12n + 1}{\sqrt{4n^2 - 12n + 1} + 2n}$$
- Chia cả tử và mẫu của phân thức cho $n > 0$:
  $$\lim \frac{-12 + \dfrac{1}{n}}{\sqrt{4 - \dfrac{12}{n} + \dfrac{1}{n^2}} + 2} = \frac{-12}{\sqrt{4} + 2} = \frac{-12}{4} = -3$$
- Cộng thêm hằng số $+1$ ở ngoài: $I = -3 + 1 = -2$.
- **Đáp số:** `-2` *(Bẫy: không nhân liên hợp mà rút $n$ ra sẽ tính sai thành $0 + 1 = 1$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Quả bóng nảy vô hạn đến khi dừng hẳn)
Một quả bóng cao su được thả rơi từ độ cao $12\text{ m}$ xuống mặt sàn phẳng. Sau mỗi lần chạm sàn, quả bóng lại nảy lên theo phương thẳng đứng đạt độ cao bằng $\dfrac{3}{5}$ độ cao ngay trước đó. Giả sử quá trình nảy lên rồi rơi xuống cứ lặp lại mãi theo quy luật trên cho đến khi bóng dừng hẳn. Tính **tổng quãng đường** quả bóng đã đi được (đơn vị: mét).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tách tổng quãng đường $S$ thành $2$ phần:
  + Quãng đường rơi từ lúc thả tới khi chạm sàn lần đầu tiên: $12\text{ m}$.
  + Từ lần chạm sàn thứ nhất trở đi, mỗi nhịp gồm **1 lượt nảy lên và 1 lượt rơi xuống** bằng nhau, tạo thành một **cấp số nhân lùi vô hạn** với:
    - Số hạng đầu: $u_1 = 2 \cdot \left(12 \cdot \dfrac{3}{5}\right) = 14{,}4\text{ (m)}$.
    - Công bội: $q = \dfrac{3}{5} = 0{,}6$ (thỏa $|q| < 1$).
- Tổng quãng đường của tất cả các nhịp nảy vô hạn là:
  $$S_{\text{nảy}} = \frac{u_1}{1 - q} = \frac{14{,}4}{1 - 0{,}6} = \frac{14{,}4}{0{,}4} = 36\text{ (m)}$$
- Vậy tổng quãng đường quả bóng đi được cho đến khi dừng hẳn là $S = 12 + 36 = 48\text{ (m)}$.
- **Đáp số:** `48` *(Bẫy: quên nhân $2$ cho lượt lên–xuống sẽ ra `30`, hoặc quên cộng $12\text{ m}$ rơi đầu tiên sẽ ra `36`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tham số từ giới hạn chứa căn)
Biết rằng $\lim \left(\sqrt{4n^2 + an + 3} + bn\right) = 5$ (với $a, b$ là các số thực). Tính giá trị biểu thức $T = a + 2b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đặt $n > 0$ làm nhân tử chung:
  $$\sqrt{4n^2 + an + 3} + bn = n\left(\sqrt{4 + \frac{a}{n} + \frac{3}{n^2}} + b\right)$$
- Khi $n \to +\infty$, biểu thức trong ngoặc tiến tới $(2 + b)$. Nếu $2 + b \ne 0$ thì giới hạn sẽ tiến ra $+\infty$ hoặc $-\infty$ (không thể hữu hạn bằng $5$).
- Do đó, điều kiện cần là $2 + b = 0 \Leftrightarrow b = -2$.
- Thay $b = -2$ vào và nhân liên hợp:
  $$\lim \left(\sqrt{4n^2 + an + 3} - 2n\right) = \lim \frac{an + 3}{\sqrt{4n^2 + an + 3} + 2n} = \frac{a}{2 + 2} = \frac{a}{4}$$
- Theo giả thiết giới hạn bằng $5$, ta có: $\dfrac{a}{4} = 5 \Leftrightarrow a = 20$.
- Vậy $T = a + 2b = 20 + 2\cdot (-2) = 16$.
- **Đáp số:** `16`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 15 – Dạng 01: Giới hạn dãy số & Cấp số nhân lùi vô hạn (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhận biết đúng lúc nào cần nhân liên hợp dạng ∞ - ∞ không, có chia đúng cho bậc cao nhất / cơ số lớn nhất không, ở Câu 3 có nhớ cả quãng đường rơi ban đầu và nhân 2 ở các nhịp sau không, hay ở Câu 4 có đặt điều kiện triệt tiêu hệ số của n trước không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đổi số thập phân vô hạn tuần hoàn 2,141414... thành phân số tối giản bằng cấp số nhân lùi vô hạn để tôi luyện tiếp.
```
