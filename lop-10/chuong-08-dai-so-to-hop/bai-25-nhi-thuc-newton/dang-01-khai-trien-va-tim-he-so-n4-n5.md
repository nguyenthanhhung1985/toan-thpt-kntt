# 🔹 Bài 25 – Dạng 01: Khai triển Nhị thức Newton ($n = 4, n = 5$) & Tìm hệ số

> **Mục tiêu:** Viết chuẩn xác hai công thức khai triển $(a + b)^4$ và $(a + b)^5$ (không nhầm dấu và lũy thừa hệ số), tìm nhanh hệ số của $x^k$, số hạng không chứa $x$, ước lượng xấp xỉ thực tế và khai triển biểu thức $3$ hạng tử bằng cách nhóm cặp.

---

## 1. Công thức chuẩn SGK Toán 10 KNTT & Quy trình tìm hệ số
- **Khai triển với $n = 4$ (bộ hệ số `1 - 4 - 6 - 4 - 1`):**
  $$(a + b)^4 = C_4^0 a^4 + C_4^1 a^3 b + C_4^2 a^2 b^2 + C_4^3 a b^3 + C_4^4 b^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4$$
- **Khai triển với $n = 5$ (bộ hệ số `1 - 5 - 10 - 10 - 5 - 1`):**
  $$(a + b)^5 = C_5^0 a^5 + C_5^1 a^4 b + C_5^2 a^3 b^2 + C_5^3 a^2 b^3 + C_5^4 a b^4 + C_5^5 b^5 = a^5 + 5a^4b + 10a^3b^2 + 10a^2b^3 + 5ab^4 + b^5$$
- **Quy trình tìm hệ số / số hạng không chứa $x$ (3 bước chắc ăn):**
  1. **Bước 1 (Tách đúng $a$ và dấu của $b$):** Luôn viết phép trừ $(A - B)^n$ thành $[A + (-B)]^n$, giữ **dấu trừ và ngoặc đơn** đi kèm với $b = -B$.
  2. **Bước 2 (Xác định số hạng tương ứng):** Chọn cặp số mũ $(n - k;\; k)$ của $a^{n-k} b^k$ sao cho sau khi thu gọn lũy thừa của $x$ ta được đúng bậc $x^m$ đề yêu cầu *(số hạng không chứa $x$ ứng với bậc $x^0$)*.
  3. **Bước 3 (Tính chính xác giá trị số):** Nâng lũy thừa đầy đủ cho **cả hệ số số học bên trong ngoặc** lẫn dấu âm của $(-B)^k$, rồi nhân với $C_n^k$.
- *(Mẹo tính nhanh tổng tất cả hệ số của đa thức $P(x)$: chỉ cần thay **$x = 1$** vào $P(x)$; muốn bỏ hệ số tự do $a_0$ thì lấy $P(1) - P(0)$).*

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên nâng lũy thừa cho hệ số đi kèm $x$ bên trong ngoặc:** Ví dụ viết $(3x)^3 = 3x^3$ (đúng phải là **$27x^3$**!) hoặc $\left(-\dfrac{2}{x^2}\right)^3 = -\dfrac{2}{x^6}$ (đúng phải là **$-\dfrac{8}{x^6}$**!).
2. **Làm mất dấu trừ khi lũy thừa bậc lẻ:** Chẳng hạn $(-2)^3 = 8$ thay vì **$-8$**.
3. **Nhầm giữa "hệ số" và "số hạng":** Đề hỏi **hệ số** của $x^3$ thì chỉ ghi con số (ví dụ `1080`), không viết kèm chữ $x^3$ vào đáp số.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong khai triển biểu thức $(3x + 2)^5$, hệ số của số hạng chứa $x^3$ bằng bao nhiêu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức $(a + b)^5$ với $a = 3x$ và $b = 2$:
  $$(3x + 2)^5 = (3x)^5 + 5(3x)^4\cdot 2 + 10(3x)^3\cdot 2^2 + 10(3x)^2\cdot 2^3 + 5(3x)\cdot 2^4 + 2^5$$
- Số hạng chứa $x^3$ là:
  $$10 \cdot (3x)^3 \cdot 2^2 = 10 \cdot 27x^3 \cdot 4 = 1\,080x^3$$
- Vậy hệ số của số hạng chứa $x^3$ là $1\,080$.
- **Đáp số:** `1080` *(Bẫy: tính nhầm $(3x)^3 = 3x^3$ sẽ ra `120`, hoặc quên $2^2$ sẽ ra `270`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy dấu trừ & số hạng không chứa $x$)
Tìm **số hạng không chứa $x$** trong khai triển biểu thức $\left(x^3 - \dfrac{2}{x^2}\right)^5$ ($x \ne 0$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng công thức $(a + b)^5$ với $a = x^3$ và $b = -\dfrac{2}{x^2}$:
  $$\left(x^3 - \frac{2}{x^2}\right)^5 = (x^3)^5 + 5(x^3)^4\left(-\frac{2}{x^2}\right) + 10(x^3)^3\left(-\frac{2}{x^2}\right)^2 + 10(x^3)^2\left(-\frac{2}{x^2}\right)^3 + 5(x^3)\left(-\frac{2}{x^2}\right)^4 + \left(-\frac{2}{x^2}\right)^5$$
- Quan sát bậc của $x$ ở số hạng thứ tư (ứng với $C_5^3 = 10$):
  $$10\cdot (x^3)^2 \cdot \left(-\frac{2}{x^2}\right)^3 = 10 \cdot x^6 \cdot \left(\frac{-8}{x^6}\right) = -80$$
  *(Các số hạng còn lại có bậc của $x$ lần lượt là $15, 10, 5, -5, -10$).*
- Vậy số hạng không chứa $x$ là $-80$.
- **Đáp số:** `-80` *(Bẫy: quên dấu âm ở $(-2)^3 = -8$ sẽ ra sai thành `80`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Ước lượng lãi kép bằng Nhị thức Newton)
Một người gửi tiết kiệm $100$ triệu đồng kỳ hạn $1$ năm với lãi suất $4\%$ mỗi năm theo thể thức lãi kép (lãi nhập gốc sau mỗi năm). Sau $5$ năm, tổng số tiền nhận được là $T = 100(1 + 0{,}04)^5$ triệu đồng. Nếu áp dụng khai triển Nhị thức Newton cho $(1 + x)^5$ (với $x = 0{,}04$) nhưng **bỏ qua các số hạng chứa $x^3, x^4, x^5$** (do $x$ rất nhỏ), thì giá trị xấp xỉ của $T$ thu được bằng bao nhiêu triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khai triển $(1 + x)^5 = 1 + 5x + 10x^2 + 10x^3 + 5x^4 + x^5$.
- Khi bỏ qua các số hạng từ bậc $3$ trở lên ($10x^3 + 5x^4 + x^5$), ta có công thức xấp xỉ:
  $$(1 + x)^5 \approx 1 + 5x + 10x^2$$
- Thay $x = 0{,}04$ vào:
  $$(1 + 0{,}04)^5 \approx 1 + 5\cdot 0{,}04 + 10\cdot (0{,}04)^2 = 1 + 0{,}2 + 10\cdot 0{,}0016 = 1 + 0{,}2 + 0{,}016 = 1{,}216$$
- Vậy số tiền xấp xỉ nhận được sau $5$ năm là: $T \approx 100 \cdot 1{,}216 = 121{,}6$ (triệu đồng).
- **Đáp số:** `121,6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm hệ số trong đa thức $3$ hạng tử)
Tìm hệ số của số hạng chứa $x^3$ trong khai triển biểu thức $P(x) = (1 - 2x + 3x^2)^4$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Nhóm hai hạng tử đầu thành một khối để đưa về dạng $(a + b)^4$ với $a = 1 - 2x$ và $b = 3x^2$:
  $$P(x) = \left[(1 - 2x) + 3x^2\right]^4 = (1 - 2x)^4 + 4(1 - 2x)^3(3x^2) + 6(1 - 2x)^2(3x^2)^2 + 4(1 - 2x)(3x^2)^3 + (3x^2)^4$$
- Nhận xét: Ba số hạng cuối đều chứa $(3x^2)^2, (3x^2)^3, (3x^2)^4$ nên mọi hạng tử sinh ra từ chúng đều có bậc của $x$ tối thiểu là $4$ (không thể tạo ra $x^3$!). Do đó $x^3$ chỉ xuất hiện ở $2$ số hạng đầu tiên:
  + Trong $(1 - 2x)^4$: số hạng chứa $x^3$ là $C_4^3 \cdot 1^1 \cdot (-2x)^3 = 4 \cdot (-8x^3) = -32x^3$.
  + Trong $4(1 - 2x)^3(3x^2) = 12x^2(1 - 2x)^3$: muốn có $x^3$ thì trong $(1 - 2x)^3$ ta phải lấy số hạng bậc $1$ là $C_3^1 \cdot 1^2 \cdot (-2x)^1 = -6x$. Nhân lại được $12x^2 \cdot (-6x) = -72x^3$.
- Cộng cả hai phần lại, số hạng chứa $x^3$ trong $P(x)$ là $(-32 - 72)x^3 = -104x^3$.
- Vậy hệ số của $x^3$ là $-104$.
- **Đáp số:** `-104`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 25 – Dạng 01: Nhị thức Newton n=4, n=5 (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có quên nâng lũy thừa hệ số bên trong ngoặc như (3x)^3 hay (-2)^3 không, có quên dấu trừ của hạng tử thứ hai khi khai triển hiệu không, hay ở Câu 4 có biết nhóm thành [(1 - 2x) + 3x^2]^4 và xét đủ 2 số hạng đầu không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính tổng các hệ số trong khai triển (2x - 1)^5 hoặc tìm hệ số x^2 trong (x + 1/x)^4 để tôi luyện tiếp.
```
