# 🔹 Bài 05 – Dạng 02: Biết 1 giá trị lượng giác tính các giá trị còn lại

> **Mục tiêu:** Vận dụng thành thạo các hệ thức lượng giác cơ bản, lấy đúng dấu `+/-` khi khai căn dựa vào góc nhọn/góc tù và xử lý nhanh biểu thức đẳng cấp theo $\tan\alpha, \cot\alpha$ hoặc $\sin\alpha \pm \cos\alpha$.

---

## 1. Bộ công thức nền tảng & Quy trình tính (3 bước)
Các hệ thức lượng giác cơ bản (trong miền xác định của $0^\circ \le \alpha \le 180^\circ$):
1. $\sin^2\alpha + \cos^2\alpha = 1$
2. $\tan\alpha = \dfrac{\sin\alpha}{\cos\alpha}$ ($\alpha \ne 90^\circ$); $\quad \cot\alpha = \dfrac{\cos\alpha}{\sin\alpha}$ ($0^\circ < \alpha < 180^\circ$); $\quad \tan\alpha \cdot \cot\alpha = 1$
3. $1 + \tan^2\alpha = \dfrac{1}{\cos^2\alpha}$ ($\alpha \ne 90^\circ$); $\quad 1 + \cot^2\alpha = \dfrac{1}{\sin^2\alpha}$ ($0^\circ < \alpha < 180^\circ$)

**Quy trình giải chuẩn:**
- **Bước 1 (Kiểm tra khoảng của góc $\alpha$):** Xác định trước dấu của $\sin\alpha, \cos\alpha, \tan\alpha, \cot\alpha$ (nếu đề cho $90^\circ < \alpha < 180^\circ$ thì khoanh tròn chú ý **$\cos\alpha < 0, \tan\alpha < 0, \cot\alpha < 0$**; hoặc nếu đề cho $\tan\alpha < 0$ thì tự suy ra ngay $\alpha$ là góc tù!).
- **Bước 2 (Áp dụng công thức phù hợp để tính):**
  + Biết $\sin\alpha$ $\rightarrow$ dùng $\sin^2\alpha + \cos^2\alpha = 1$ tìm $\cos\alpha$ (chú ý lấy đúng dấu khi khai căn!).
  + Biết $\cos\alpha$ $\rightarrow$ dùng $\sin^2\alpha + \cos^2\alpha = 1$ tìm $\sin\alpha$ (với $0^\circ < \alpha < 180^\circ$ thì $\sin\alpha > 0$).
  + Biết $\tan\alpha$ hoặc $\cot\alpha$ và cần tính phân thức bậc nhất/bậc hai theo $\sin\alpha, \cos\alpha$ $\rightarrow$ **chia cả tử và mẫu cho $\cos\alpha$** (hoặc $\cos^2\alpha$, $\sin\alpha$, $\sin^2\alpha$) để đưa về $\tan\alpha$ mà không cần tìm lẻ từng $\sin, \cos$!
- **Bước 3 (Nếu đề cho tổng $\sin\alpha + \cos\alpha$):** Bình phương hai vế để rút ra tích $\sin\alpha \cdot \cos\alpha$, từ đó suy ra dấu của $\cos\alpha$ và tính các biểu thức còn lại.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy dấu dương mặc định khi khai căn $\cos\alpha = \pm\sqrt{1 - \sin^2\alpha}$:** Khi $90^\circ < \alpha < 180^\circ$ (hoặc $\tan\alpha < 0$), phải lấy dấu **âm ($-$)** cho $\cos\alpha$.
2. **Chia cả tử và mẫu sai bậc trong phân thức đẳng cấp:** Ví dụ tử là $\sin^2\alpha + 2\cos^2\alpha$ (bậc 2) mà lại chia cho $\cos\alpha$ (bậc 1) thay vì chia cho $\cos^2\alpha$.
3. **Không xét dấu khi rút căn $(\sin\alpha - \cos\alpha)^2$:** Phải dựa vào $\sin\alpha > 0$ và dấu của $\cos\alpha$ (suy ra từ tích $\sin\alpha\cos\alpha$) để kết luận chắc chắn $\sin\alpha - \cos\alpha$ dương hay âm.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho góc nhọn $\alpha$ ($0^\circ < \alpha < 90^\circ$) có $\sin\alpha = \dfrac{4}{5}$. Tính giá trị biểu thức $P = 5\cos\alpha + 6\tan\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Ta có $\cos^2\alpha = 1 - \sin^2\alpha = 1 - \left(\dfrac{4}{5}\right)^2 = \dfrac{9}{25}$.
- Vì $0^\circ < \alpha < 90^\circ$ ($\alpha$ là góc nhọn) nên $\cos\alpha > 0 \Rightarrow \cos\alpha = \dfrac{3}{5}$.
- Suy ra $\tan\alpha = \dfrac{\sin\alpha}{\cos\alpha} = \dfrac{4/5}{3/5} = \dfrac{4}{3}$.
- Thay vào biểu thức $P$:
  $$P = 5 \cdot \frac{3}{5} + 6 \cdot \frac{4}{3} = 3 + 8 = 11$$
- **Đáp số:** `11`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy góc tù)
Cho $\sin\alpha = \dfrac{5}{13}$ với $90^\circ < \alpha < 180^\circ$. Tính giá trị biểu thức $Q = 13\cos\alpha + 5\cot\alpha$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Ta có $\cos^2\alpha = 1 - \sin^2\alpha = 1 - \left(\dfrac{5}{13}\right)^2 = \dfrac{144}{169}$.
- Vì $90^\circ < \alpha < 180^\circ$ ($\alpha$ là góc tù) nên **$\cos\alpha < 0$** $\Rightarrow \cos\alpha = -\dfrac{12}{13}$.
- Suy ra $\cot\alpha = \dfrac{\cos\alpha}{\sin\alpha} = \dfrac{-12/13}{5/13} = -\dfrac{12}{5}$.
- Thay vào biểu thức $Q$:
  $$Q = 13 \cdot \left(-\frac{12}{13}\right) + 5 \cdot \left(-\frac{12}{5}\right) = -12 + (-12) = -24$$
- **Đáp số:** `-24` *(Bẫy: quên dấu âm của $\cos\alpha$ ở góc tù sẽ tính sai thành `24`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chia tử và mẫu đưa về $\tan\alpha$)
Trong một mô hình tính lực kéo xiên theo góc nâng $\alpha$ ($0^\circ < \alpha < 90^\circ$) của cần cẩu, biết tỉ số $\tan\alpha = 2$. Tính giá trị hệ số phân bố lực:
$$K = \frac{5\sin\alpha - 4\cos\alpha}{\sin\alpha - \cos\alpha}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì $\alpha \ne 90^\circ$ nên $\cos\alpha \ne 0$. Chia cả tử và mẫu của $K$ cho $\cos\alpha$, ta được:
  $$K = \frac{\dfrac{5\sin\alpha}{\cos\alpha} - \dfrac{4\cos\alpha}{\cos\alpha}}{\dfrac{\sin\alpha}{\cos\alpha} - \dfrac{\cos\alpha}{\cos\alpha}} = \frac{5\tan\alpha - 4}{\tan\alpha - 1}$$
- Thay $\tan\alpha = 2$ vào:
  $$K = \frac{5 \cdot 2 - 4}{2 - 1} = \frac{6}{1} = 6$$
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Phối hợp $\sin\alpha + \cos\alpha$ và xét dấu)
Cho góc $\alpha$ ($0^\circ < \alpha < 180^\circ$) thỏa mãn $\sin\alpha + \cos\alpha = \dfrac{1}{5}$. Tính giá trị biểu thức $M = 5(\sin\alpha - \cos\alpha)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Bình phương hai vế đẳng thức $\sin\alpha + \cos\alpha = \dfrac{1}{5}$:
  $$(\sin\alpha + \cos\alpha)^2 = \frac{1}{25} \Leftrightarrow \sin^2\alpha + \cos^2\alpha + 2\sin\alpha\cos\alpha = \frac{1}{25}$$
  $$\Leftrightarrow 1 + 2\sin\alpha\cos\alpha = \frac{1}{25} \Leftrightarrow 2\sin\alpha\cos\alpha = -\frac{24}{25}$$
- Từ đó tính bình phương của $(\sin\alpha - \cos\alpha)$:
  $$(\sin\alpha - \cos\alpha)^2 = \sin^2\alpha + \cos^2\alpha - 2\sin\alpha\cos\alpha = 1 - \left(-\frac{24}{25}\right) = \frac{49}{25}$$
  $$\Rightarrow \sin\alpha - \cos\alpha = \pm\frac{7}{5}$$
- **Xác định dấu của $\sin\alpha - \cos\alpha$:**
  + Vì $0^\circ < \alpha < 180^\circ$ nên $\sin\alpha > 0$.
  + Mặt khác $2\sin\alpha\cos\alpha = -\dfrac{24}{25} < 0$, suy ra $\cos\alpha < 0$.
  + Do $\sin\alpha > 0$ và $\cos\alpha < 0$ nên $\sin\alpha - \cos\alpha > 0 \Rightarrow \sin\alpha - \cos\alpha = \dfrac{7}{5}$.
- Vậy $M = 5 \cdot \dfrac{7}{5} = 7$. *(Kiểm tra thêm: giải hệ ra $\sin\alpha = \dfrac{4}{5}, \cos\alpha = -\dfrac{3}{5}$).*
- **Đáp số:** `7` *(Bẫy: không lập luận dấu dẫn tới băn khoăn $\pm 7$ hoặc lấy sai dấu âm).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 05 – Dạng 02: Biết 1 GTLG tính các GTLG còn lại (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên lấy dấu âm cho cos α, tan α, cot α khi α là góc tù không, có chia nhầm bậc khi đưa phân thức về tan α không, hoặc ở Câu 4 có lập luận đúng dấu của (sin α - cos α) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán biết cot α tính phân thức bậc hai theo sin α, cos α để tôi luyện thêm.
```
