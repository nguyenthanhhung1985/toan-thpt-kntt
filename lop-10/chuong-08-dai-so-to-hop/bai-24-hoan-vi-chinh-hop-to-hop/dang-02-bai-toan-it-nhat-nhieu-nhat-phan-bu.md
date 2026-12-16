# 🔹 Bài 24 – Dạng 02: Bài toán "ít nhất / nhiều nhất", Phần bù & Hình học tổ hợp

> **Mục tiêu:** Tránh hoàn toàn bẫy **đếm trùng lặp** bằng phương pháp Phần bù hoặc chia trường hợp rời nhau; đếm chuẩn đường chéo đa giác, tam giác từ các điểm thẳng hàng và hình chữ nhật nội tiếp đa giác đều.

---

## 1. Quy trình chuẩn tránh bẫy đếm trùng & Hình học tổ hợp
- **Bài toán "có ít nhất $1$...":**
  + **Phương pháp Phần bù (nhanh và an toàn nhất):**
    $$\text{Số cách thỏa} = \text{Tổng số cách chọn bất kỳ} - \text{Số cách KHÔNG thỏa (vi phạm)}$$
    *(Ví dụ: "có ít nhất $1$ bác sĩ và ít nhất $1$ điều dưỡng" $\longrightarrow$ lấy Tổng trừ đi **(Toàn bác sĩ) + (Toàn điều dưỡng)**).*
  + **Phương pháp Trực tiếp:** Chia thành các trường hợp **rời nhau hoàn toàn** theo đúng số lượng cụ thể (ví dụ: đúng $1$ bác sĩ + $3$ điều dưỡng; đúng $2$ bác sĩ + $2$ điều dưỡng; đúng $3$ bác sĩ + $1$ điều dưỡng) rồi cộng lại.
- **Công thức Hình học tổ hợp hay dùng:**
  + Đa giác lồi $n$ đỉnh: số đoạn thẳng nối $2$ đỉnh là $C_n^2$ $\longrightarrow$ **số đường chéo $= C_n^2 - n$**.
  + Chọn $3$ điểm tạo thành **tam giác**: lấy $C_{\text{tổng điểm}}^3$ **trừ đi** $C_k^3$ cho mỗi nhóm $k \ge 3$ điểm thẳng hàng.
  + **Hình chữ nhật nội tiếp đa giác đều $2n$ đỉnh:** Hai đường chéo của hình chữ nhật nội tiếp đường tròn chính là **hai đường kính** $\longrightarrow$ số hình chữ nhật $= C_n^2$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đếm trùng lặp kinh điển ($C_7^1 \cdot C_5^1 \cdot C_{10}^2$):** Khi chọn $4$ người cần *"ít nhất $1$ bác sĩ và $1$ điều dưỡng"*, nếu chọn trước $1$ bác sĩ ($C_7^1$), $1$ điều dưỡng ($C_5^1$), rồi chọn $2$ người bất kỳ trong $10$ người còn lại ($C_{10}^2$) là **SAI NGHIÊM TRỌNG**, vì cùng một tổ $2$ bác sĩ–$2$ điều dưỡng sẽ bị đếm lặp tới $4$ lần!
2. **Quên trừ đi $n$ cạnh của đa giác khi đếm đường chéo:** Trả lời luôn $C_n^2$ là ra cả cạnh lẫn đường chéo.
3. **Quên loại các bộ $3$ điểm thẳng hàng khi đếm số tam giác** (hoặc đếm nhầm số hình chữ nhật trên đa giác đều $20$ đỉnh bằng $C_{20}^4$ thay vì $C_{10}^2$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đường chéo đa giác)
Cho một đa giác lồi có $12$ đỉnh. Hỏi đa giác đó có tất cả bao nhiêu **đường chéo**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Mỗi cặp $2$ đỉnh bất kỳ trong $12$ đỉnh của đa giác tạo thành một đoạn thẳng (hoặc là **cạnh**, hoặc là **đường chéo**).
- Số đoạn thẳng nối $2$ đỉnh bất kỳ là $C_{12}^2 = \dfrac{12 \cdot 11}{2} = 66$.
- Đa giác $12$ đỉnh có đúng $12$ cạnh, nên số đường chéo là:
  $$C_{12}^2 - 12 = 66 - 12 = 54$$
- **Đáp số:** `54` *(Bẫy: quên trừ $12$ cạnh sẽ trả lời nhầm là `66`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy đếm trùng lặp)
Một đoàn công tác gồm $7$ bác sĩ và $5$ điều dưỡng. Cần chọn ra một tổ công tác gồm $4$ người sao cho trong tổ **có ít nhất $1$ bác sĩ và ít nhất $1$ điều dưỡng**. Hỏi có tất cả bao nhiêu cách chọn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tổng số thành viên trong đoàn là $7 + 5 = 12$ người.
- Số cách chọn $4$ người bất kỳ từ $12$ người là $C_{12}^4 = 495$.
- Các trường hợp **không thỏa mãn** (vi phạm điều kiện "có ít nhất 1 bác sĩ và ít nhất 1 điều dưỡng") gồm $2$ trường hợp rời nhau:
  + Tổ gồm $4$ bác sĩ (không có điều dưỡng nào): có $C_7^4 = 35$ cách.
  + Tổ gồm $4$ điều dưỡng (không có bác sĩ nào): có $C_5^4 = 5$ cách.
- Áp dụng phương pháp phần bù, số cách chọn thỏa yêu cầu là:
  $$495 - (35 + 5) = 455$$
  *(Kiểm tra lại bằng cách chia $3$ trường hợp trực tiếp: $C_7^1 C_5^3 + C_7^2 C_5^2 + C_7^3 C_5^1 = 70 + 210 + 175 = 455$).*
- **Đáp số:** `455` *(Bẫy: làm theo kiểu $C_7^1 \cdot C_5^1 \cdot C_{10}^2 = 1575$ bị đếm lặp rất nhiều lần).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tam giác từ hai đường thẳng song song)
Trên một bản vẽ kỹ thuật có hai thanh ngang song song $d_1$ và $d_2$. Trên thanh $d_1$ đánh dấu $6$ điểm phân biệt, trên thanh $d_2$ đánh dấu $5$ điểm phân biệt. Hỏi có thể tạo thành bao nhiêu **tam giác** có $3$ đỉnh là $3$ điểm trong $11$ điểm đã cho?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Cách 1 (Dùng phần bù):**
  + Số cách chọn $3$ điểm bất kỳ từ $11$ điểm là $C_{11}^3 = 165$.
  + Một bộ $3$ điểm không tạo thành tam giác khi $3$ điểm đó thẳng hàng (tức cùng nằm trên $d_1$ hoặc cùng nằm trên $d_2$).
  + Số bộ $3$ điểm thẳng hàng trên $d_1$ là $C_6^3 = 20$; trên $d_2$ là $C_5^3 = 10$.
  + Vậy số tam giác tạo thành là $165 - (20 + 10) = 135$.
- **Cách 2 (Chia trực tiếp 2 trường hợp rời nhau):**
  + Chọn $2$ điểm trên $d_1$ và $1$ điểm trên $d_2$: $C_6^2 \cdot C_5^1 = 15 \cdot 5 = 75$ tam giác.
  + Chọn $1$ điểm trên $d_1$ và $2$ điểm trên $d_2$: $C_6^1 \cdot C_5^2 = 6 \cdot 10 = 60$ tam giác.
  + Tổng số tam giác là $75 + 60 = 135$.
- **Đáp số:** `135` *(Bẫy: tính luôn $C_{11}^3 = 165$ quên trừ bộ $3$ điểm thẳng hàng).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Hình chữ nhật trên đa giác đều $20$ đỉnh)
Cho một đa giác đều có $20$ đỉnh nội tiếp một đường tròn tâm $O$. Hỏi có tất cả bao nhiêu **hình chữ nhật** có $4$ đỉnh là các đỉnh của đa giác đều $20$ cạnh đó *(lưu ý: hình vuông cũng được tính là một hình chữ nhật)*?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Một tứ giác nội tiếp đường tròn tâm $O$ là hình chữ nhật khi và chỉ khi hai đường chéo của nó là **hai đường kính** của đường tròn tâm $O$ (vì khi đó hai đường chéo cắt nhau tại trung điểm $O$ của mỗi đường và có độ dài bằng nhau).
- Đa giác đều $20$ đỉnh có $10$ cặp đỉnh đối xứng qua tâm $O$, tương ứng tạo thành đúng **$10$ đường kính** đi qua tâm $O$.
- Mỗi cách chọn $2$ đường kính khác nhau từ $10$ đường kính đó tạo ra một cặp $4$ đỉnh lập thành đúng một hình chữ nhật.
- Vậy số hình chữ nhật thỏa mãn là:
  $$C_{10}^2 = \frac{10 \cdot 9}{2} = 45$$
- **Đáp số:** `45` *(Bẫy: chọn bừa $C_{20}^4 = 4845$ cho mọi tứ giác).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 24 – Dạng 02: Bài toán ít nhất/nhiều nhất, Phần bù & Hình học tổ hợp (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có bị đếm trùng lặp (như chọn C_n^1 trước rồi nhân phần còn lại) không, có dùng phần bù sạch sẽ không, có trừ đi cạnh đa giác hoặc bộ 3 điểm thẳng hàng trong hình học tổ hợp không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán đếm số hình chữ nhật trên lưới ô vuông hoặc bài toán tìm số đỉnh n của đa giác đều khi biết số đường chéo để tôi luyện tiếp.
```
