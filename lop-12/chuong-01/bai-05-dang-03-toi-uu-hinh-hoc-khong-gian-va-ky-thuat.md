# 🔹 Bài 5 (Lớp 12) – Dạng 03: Bài toán tối ưu Hình học & Kỹ thuật (Trang sách, Lon trụ, Máng nước, Cửa sổ)

> **Mục tiêu:** Thành thạo nhóm bài toán tối ưu hình học – kỹ thuật chuẩn mực nhất của Chương I (`Bài 1.27, 1.29` SGK): thiết kế trang sách có lề, tối thiểu nhôm làm lon hình trụ kín, gấp máng nước mặt cắt hình thang cân và thiết kế cửa sổ Norman.

---

## 1. Bảng công thức Hình học hay dùng trong bài toán Tối ưu

| Mô hình kỹ thuật | Đại lượng cố định & Hàm cần tối ưu | Kết quả đẹp để tự kiểm tra |
|---|---|---|
| **Trang sách có lề** (`Bài 1.29`) *(in chữ diện tích $S_0$, lề trên-dưới $a$, lề trái-phải $b$)* | $S_{\text{trang}}(x) = (x + 2b)\left(\dfrac{S_0}{x} + 2a\right)$ | Đạt nhỏ nhất khi $\dfrac{x}{y} = \dfrac{b}{a}$ (tỉ lệ $2$ cạnh phần chữ $=$ tỉ lệ $2$ lề!). |
| **Lon nước hình trụ kín $2$ đáy** *(thể tích $V_0$)* | $S_{\text{tp}}(R) = 2\pi R^2 + \dfrac{2V_0}{R}$ | Tốn ít vật liệu nhất khi chiều cao bằng đường kính đáy: **$h = 2R$**! |
| **Máng nước hình thang cân** *(đáy nhỏ $a$, $2$ cạnh bên $a$)* | $S(x) = (a + x)\sqrt{a^2 - x^2}$ *(với $x$ là phần mở rộng mỗi bên)* | Lưu lượng lớn nhất khi cạnh bên nghiêng góc $60^\circ$ ($x = \dfrac{a}{2}$, đáy lớn $= 2a$!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên tính cả $2$ lề trái-phải và $2$ lề trên-dưới ở bài toán trang sách:** Chiều rộng trang phải là $x + 2b$ (chứ không phải $x + b$!).
2. **Nhầm $S_{\text{tp}}$ lon hình trụ kín với hình trụ không nắp:** Lon kín hai đáy có $2\pi R^2 + 2\pi Rh$, còn cốc/hộp trụ **không nắp** chỉ có $\pi R^2 + 2\pi Rh$ (khi đó tối ưu là $h = R$).
3. **Ở bài toán cửa sổ Norman (hình chữ nhật $2x \times y$ + nửa hình tròn bán kính $x$):** Tính nhầm chu vi gồm cả đường kính $2x$ ở giữa (đường ranh giới bên trong không tính vào khung bao ngoài!) hoặc tính nhầm diện tích nửa hình tròn thành $\pi x^2$ thay vì $\dfrac{1}{2}\pi x^2$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Trang sách có lề — Bài 1.29 SGK)
Một trang sách hình chữ nhật có diện tích phần chữ in (hình chữ nhật ở giữa) phải bằng $384\text{ cm}^2$. Lề trên và lề dưới đều rộng $3\text{ cm}$, lề trái và lề phải đều rộng $2\text{ cm}$. Gọi $x$ ($\text{cm}$, $x > 0$) là chiều rộng của phần chữ in. Cần chọn $x$ bằng bao nhiêu $\text{cm}$ để **diện tích của cả trang sách là nhỏ nhất**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chiều cao phần chữ in là $\dfrac{384}{x}$ ($\text{cm}$).
- Kích thước cả trang sách (cộng thêm $2$ lần lề mỗi chiều) là:
  + Chiều rộng trang: $x + 2\cdot 2 = x + 4$ (cm).
  + Chiều cao trang: $\dfrac{384}{x} + 2\cdot 3 = \dfrac{384}{x} + 6$ (cm).
- Diện tích cả trang sách là:
  $$S(x) = (x + 4)\left(\frac{384}{x} + 6\right) = 408 + 6x + \frac{1536}{x},\quad x > 0$$
- Đạo hàm:
  $$S'(x) = 6 - \frac{1536}{x^2} = 0 \Leftrightarrow x^2 = \frac{1536}{6} = 256 \Leftrightarrow x = 16\text{ (cm)}$$
- Lập BBT trên $(0; +\infty)$ thấy $S'(x)$ đổi dấu từ $-$ sang $+$ qua $x = 16$, nên chọn $x = 16\text{ cm}$.
- **Đáp số:** `16` *(Chú ý: nếu đề hỏi chiều rộng cả trang sách thì là $16 + 4 = 20\text{ cm}$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tối ưu vỏ lon hình trụ kín hai đáy)
Một nhà máy muốn sản xuất các lon nước ngọt hình trụ kín hai đáy có thể tích đúng bằng $128\pi\text{ cm}^3$. Gọi $R$ ($\text{cm}$, $R > 0$) là bán kính đáy của lon. Để tiết kiệm vật liệu nhôm nhất (diện tích toàn phần $S_{\text{tp}} = 2\pi R^2 + 2\pi Rh$ đạt nhỏ nhất), nhà máy cần chọn bán kính $R$ bằng bao nhiêu $\text{cm}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Từ thể tích $V = \pi R^2 h = 128\pi \Rightarrow$ chiều cao lon là $h = \dfrac{128}{R^2}$ (cm).
- Thay $h$ vào công thức diện tích toàn phần:
  $$S_{\text{tp}}(R) = 2\pi R^2 + 2\pi R \cdot \frac{128}{R^2} = 2\pi \left(R^2 + \frac{128}{R}\right),\quad R > 0$$
- Đạo hàm theo $R$:
  $$S'_{\text{tp}}(R) = 2\pi \left(2R - \frac{128}{R^2}\right) = 0 \Leftrightarrow 2R^3 = 128 \Leftrightarrow R^3 = 64 \Leftrightarrow R = 4\text{ (cm)}$$
- Qua $R = 4$, $S'_{\text{tp}}(R)$ đổi dấu từ $-$ sang $+$ nên diện tích toàn phần nhỏ nhất tại $R = 4\text{ cm}$ (khi đó $h = 8\text{ cm} = 2R$).
- **Đáp số:** `4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gấp máng dẫn nước mặt cắt hình thang cân — Bài 1.27 SGK)
Từ một tấm tôn phẳng rộng $30\text{ cm}$ (chiều dài rất lớn), người ta gập hai mép hai bên lên một góc như nhau sao cho mặt cắt ngang của máng nước là một **hình thang cân** có đáy nhỏ bằng $10\text{ cm}$ và hai cạnh bên đều bằng $10\text{ cm}$. Hỏi phải mở độ rộng miệng máng (đáy lớn của hình thang cân) bằng bao nhiêu $\text{cm}$ để **lưu lượng nước qua máng lớn nhất** (tức diện tích mặt cắt ngang của máng đạt giá trị lớn nhất)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $x$ ($\text{cm}$, $0 < x < 10$) là độ rộng mở thêm sang mỗi bên tính từ đầu mút đáy nhỏ (hình chiếu cạnh bên lên phương ngang). Khi đó:
  + Đáy lớn (miệng máng) bằng $10 + 2x$ (cm).
  + Chiều cao hình thang cân là $h = \sqrt{10^2 - x^2} = \sqrt{100 - x^2}$ (cm).
- Diện tích mặt cắt ngang hình thang cân là:
  $$S(x) = \frac{10 + (10 + 2x)}{2} \sqrt{100 - x^2} = (10 + x)\sqrt{100 - x^2},\quad x \in (0; 10)$$
- Tính đạo hàm:
  $$S'(x) = \sqrt{100 - x^2} + (10 + x)\cdot \frac{-x}{\sqrt{100 - x^2}} = \frac{100 - 10x - 2x^2}{\sqrt{100 - x^2}}$$
- Cho $S'(x) = 0 \Leftrightarrow 2x^2 + 10x - 100 = 0 \Leftrightarrow x^2 + 5x - 50 = 0 \Leftrightarrow x = 5$ (loại $x = -10$).
- Qua $x = 5$, $S'(x)$ đổi dấu từ $+$ sang $-$, nên $S(x)$ đạt lớn nhất tại $x = 5\text{ cm}$.
- Khi đó độ rộng miệng máng (đáy lớn) bằng: $10 + 2 \cdot 5 = 20\text{ (cm)}$.
- **Đáp số:** `20` *(Bẫy: vội điền $x = 5$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thiết kế cửa sổ Norman đón nhiều ánh sáng nhất)
Một cửa sổ có dạng phía dưới là hình chữ nhật kích thước $2x$ (chiều rộng) và $y$ (chiều cao), phía trên gắn liền với một **nửa hình tròn** có đường kính bằng đúng chiều rộng $2x$ của hình chữ nhật. Biết tổng chu vi khung bao quanh bên ngoài cửa sổ (gồm $2$ cạnh đứng, $1$ cạnh đáy dưới và cung nửa đường tròn phía trên) bằng $8\text{ m}$. Để cửa sổ đón được nhiều ánh sáng nhất (tổng diện tích lớn nhất), giá trị bán kính $x$ phải chọn có dạng $\dfrac{a}{\pi + b}$ ($\text{m}$, với $a, b$ là các số nguyên dương). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Thiết lập phương trình tổng chu vi khung bao ngoài bằng $8\text{ m}$:
  $$2x + 2y + \frac{1}{2}(2\pi x) = 8 \Leftrightarrow (2 + \pi)x + 2y = 8 \Rightarrow 2y = 8 - (2 + \pi)x$$
- Tổng diện tích cửa sổ (gồm hình chữ nhật $2xy$ và nửa hình tròn $\dfrac{1}{2}\pi x^2$):
  $$S(x) = x(2y) + \frac{1}{2}\pi x^2 = x\big[8 - (2 + \pi)x\big] + \frac{1}{2}\pi x^2 = 8x - \left(2 + \frac{\pi}{2}\right)x^2$$
- Đạo hàm theo $x$:
  $$S'(x) = 8 - (4 + \pi)x = 0 \Leftrightarrow x = \frac{8}{\pi + 4}$$
- Kiểm tra $2y = 8 - (2+\pi)\dfrac{8}{\pi+4} = \dfrac{16}{\pi+4} > 0 \Rightarrow y = \dfrac{8}{\pi + 4} > 0$ (thỏa điều kiện thực tế!).
- Suy ra $a = 8$ và $b = 4$, nên $a + b = 8 + 4 = 12$.
- **Đáp số:** `12`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 5 – Dạng 03: Tối ưu Hình học & Kỹ thuật (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có cộng đúng 2 lần chiều rộng lề không, ở Câu 3 có trả lời đúng đáy lớn (10 + 2x) thay vì x không, và ở Câu 4 có tính đúng chu vi khung ngoài không chứa đường kính ngăn ở giữa không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2, nếu chiếc lon hình trụ đó làm thành cái cốc KHÔNG NẮP (chỉ có 1 đáy tròn) vẫn giữ thể tích 128π cm³ thì bán kính tối ưu R bằng bao nhiêu cm?
```
