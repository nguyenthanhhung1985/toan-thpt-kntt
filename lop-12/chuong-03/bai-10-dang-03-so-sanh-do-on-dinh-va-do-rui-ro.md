# 🔹 Bài 10 (Lớp 12) – Dạng 03: Dùng Phương sai & Độ lệch chuẩn đo độ ổn định và độ rủi ro

> **Mục tiêu:** Giải quyết nhóm bài toán ứng dụng trọng tâm của Bài 10 SGK: đánh giá **mức độ ổn định** của máy móc/dây chuyền sản xuất (`Bài mở đầu` máy đo độ ẩm, `Bài tập` hai phân xưởng sản xuất linh kiện) và đo **độ rủi ro tài chính** của các phương án đầu tư thông qua $S^2$ và $S$.

---

## 1. Bảng quy tắc Đánh giá Độ ổn định & Độ rủi ro

| Lĩnh vực | Chỉ số so sánh | Quy tắc kết luận chuẩn |
|---|---|---|
| **Sản xuất / Đo đạc kỹ thuật** *(khi $\bar{x}$ tương đương)* | So sánh $S_A$ và $S_B$ (hoặc $S_A^2$ và $S_B^2$) | Mẫu nào có **$S$ nhỏ hơn** $\Rightarrow$ **ổn định hơn / đồng đều hơn / chính xác hơn**. |
| **Kiểm định thiết bị đo** *(Mở đầu SGK tr. 80)* | Đối chiếu $S$ với ngưỡng cho phép $S_0$ | Nếu $S > S_0$ $\Rightarrow$ máy đo bị nhảy số thất thường, **cần sửa chữa/hiệu chỉnh**. |
| **Tài chính / Đầu tư cổ phiếu** | $\bar{x}$ là *lợi suất kỳ vọng*; $S$ là *mức độ rủi ro* | $S$ càng lớn $\Rightarrow$ lợi suất biến động càng mạnh $\Rightarrow$ **rủi ro càng cao**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn "Độ lệch chuẩn lớn hơn là tốt hơn":** Trong sản xuất và đầu tư, $S$ đo sự dao động quanh mức trung bình — $S$ **càng nhỏ** thì chất lượng càng đồng đều và ít rủi ro!
2. **So sánh khi hai mẫu chưa cùng đơn vị:** Luôn phải đưa về cùng đơn vị (hoặc dùng độ lệch chuẩn $S$ để giữ nguyên đơn vị thực tế).
3. **Chỉ nhìn số trung bình $\bar{x}$ mà bỏ qua độ lệch chuẩn $S$:** Hai máy đóng gói cùng cho khối lượng trung bình $500\text{ g}$ nhưng máy nào có $S$ lớn hơn sẽ tạo ra nhiều gói quá thiếu hoặc quá thừa hơn!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / So sánh độ ổn định của hai máy đóng gói)
Hai máy đóng gói tự động $A$ và $B$ cùng đóng gói loại sản phẩm có khối lượng tiêu chuẩn $500\text{ g}$. Kiểm tra ngẫu nhiên $32$ gói của mỗi máy cho kết quả như sau:

| Khối lượng (gam) | $[490; 494)$ | $[494; 498)$ | $[498; 502)$ | $[502; 506)$ | $[506; 510)$ |
|---|---|---|---|---|---|
| **Số gói Máy $A$** | $1$ | $5$ | $20$ | $5$ | $1$ |
| **Số gói Máy $B$** | $3$ | $4$ | $18$ | $4$ | $3$ |

Biết cả hai máy đều có khối lượng trung bình $\bar{x}_A = \bar{x}_B = 500\text{ g}$. Tính độ chênh lệch độ lệch chuẩn $|S_B - S_A|$ (đơn vị gam, qua đó kết luận máy $A$ chạy ổn định hơn máy $B$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Giá trị đại diện của $5$ nhóm: $492;\; 496;\; 500;\; 504;\; 508$ (lệch so với $\bar{x} = 500$ lần lượt là $-8;\; -4;\; 0;\; 4;\; 8$).
- **Máy $A$ ($n = 32$):**
  $$S_A^2 = \frac{1(-8)^2 + 5(-4)^2 + 20\cdot 0^2 + 5\cdot 4^2 + 1\cdot 8^2}{32} = \frac{64 + 80 + 0 + 80 + 64}{32} = \frac{288}{32} = 9 \Rightarrow S_A = 3\text{ (g)}$$
- **Máy $B$ ($n = 32$):**
  $$S_B^2 = \frac{3(-8)^2 + 4(-4)^2 + 18\cdot 0^2 + 4\cdot 4^2 + 3\cdot 8^2}{32} = \frac{192 + 64 + 0 + 64 + 192}{32} = \frac{512}{32} = 16 \Rightarrow S_B = 4\text{ (g)}$$
- Chênh lệch độ lệch chuẩn: $|S_B - S_A| = 4 - 3 = 1\text{ (g)}$ *(Máy $A$ ổn định hơn vì $S_A = 3 < S_B = 4$)*.
- **Đáp số:** `1`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế Tài chính / Đo độ rủi ro của hai cổ phiếu)
Bảng dưới đây thống kê tỷ suất sinh lời hằng năm (đơn vị $\%$) trong $20$ kỳ của hai mã cổ phiếu $X$ và $Y$:

| Tỷ suất sinh lời ($\%$) | $[-10; 0)$ | $[0; 10)$ | $[10; 20)$ | $[20; 30)$ |
|---|---|---|---|---|
| **Số kỳ Cổ phiếu $X$** | $4$ | $8$ | $6$ | $2$ |
| **Số kỳ Cổ phiếu $Y$** | $3$ | $13$ | $3$ | $1$ |

Tính hiệu phương sai $S_X^2 - S_Y^2$ (để chứng minh cổ phiếu $X$ tuy lợi suất trung bình cao hơn nhưng rủi ro cao hơn cổ phiếu $Y$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Giá trị đại diện của $4$ nhóm là: $-5;\; 5;\; 15;\; 25$. Cỡ mẫu $n = 20$.
- **Cổ phiếu $X$:**
  + $\bar{x}_X = \dfrac{4(-5) + 8\cdot 5 + 6\cdot 15 + 2\cdot 25}{20} = \dfrac{-20 + 40 + 90 + 50}{20} = \dfrac{160}{20} = 8\%$.
  + $S_X^2 = \dfrac{4(-5 - 8)^2 + 8(5 - 8)^2 + 6(15 - 8)^2 + 2(25 - 8)^2}{20} = \dfrac{676 + 72 + 294 + 578}{20} = \dfrac{1620}{20} = 81$.
- **Cổ phiếu $Y$:**
  + $\bar{x}_Y = \dfrac{3(-5) + 13\cdot 5 + 3\cdot 15 + 1\cdot 25}{20} = \dfrac{-15 + 65 + 45 + 25}{20} = \dfrac{120}{20} = 6\%$.
  + $S_Y^2 = \dfrac{3(-5 - 6)^2 + 13(5 - 6)^2 + 3(15 - 6)^2 + 1(25 - 6)^2}{20} = \dfrac{363 + 13 + 243 + 361}{20} = \dfrac{980}{20} = 49$.
- Hiệu hai phương sai: $S_X^2 - S_Y^2 = 81 - 49 = 32$.
- **Đáp số:** `32`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tình huống mở đầu SGK: Kiểm định máy đo độ ẩm)
Để kiểm tra độ ổn định của một máy đo độ ẩm (tiêu chuẩn kỹ thuật cho phép máy đạt chuẩn nếu độ lệch chuẩn không vượt quá $0{,}1\%$), kỹ thuật viên đo $20$ lần cùng một môi trường mẫu chuẩn thu được bảng sau:

| Độ ẩm đo được ($\%$) | $[52{,}0; 52{,}1)$ | $[52{,}1; 52{,}2)$ | $[52{,}2; 52{,}3)$ | $[52{,}3; 52{,}4)$ |
|---|---|---|---|---|
| **Số lần đo** | $2$ | $6$ | $8$ | $4$ |

Tính độ lệch chuẩn $S$ của mẫu số liệu trên (đơn vị $\%$, từ đó kết luận máy có đạt chuẩn hay không).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giá trị đại diện của $4$ nhóm: $52{,}05;\; 52{,}15;\; 52{,}25;\; 52{,}35$. Cỡ mẫu $n = 20$.
- Mẹo tính nhanh: đặt $c'_i = 100(c_i - 52)$ để làm việc với số nguyên $5;\; 15;\; 25;\; 35$:
  + $\bar{x}' = \dfrac{2\cdot 5 + 6\cdot 15 + 8\cdot 25 + 4\cdot 35}{20} = \dfrac{440}{20} = 22 \Rightarrow \bar{x} = 52{,}22\%$.
  + $S'^2 = \dfrac{2(5-22)^2 + 6(15-22)^2 + 8(25-22)^2 + 4(35-22)^2}{20} = \dfrac{1620}{20} = 81 \Rightarrow S' = 9$.
- Chia lại cho $100$ (vì $c'_i = 100(c_i - 52)$): $S = \dfrac{9}{100} = 0{,}09\%$ (và $S^2 = 0{,}0081$).
- Vì $S = 0{,}09\% \le 0{,}1\%$ nên máy vẫn **đạt chuẩn**!
- **Đáp số:** `0,09`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / So sánh tuổi thọ linh kiện hai phân xưởng — Bài tập SGK tr. 84)
Tuổi thọ (đơn vị năm) của $25$ linh kiện điện tử do Phân xưởng $1$ sản xuất và $25$ linh kiện do Phân xưởng $2$ sản xuất được thống kê như sau:

| Tuổi thọ (năm) | $[1; 2)$ | $[2; 3)$ | $[3; 4)$ | $[4; 5)$ |
|---|---|---|---|---|
| **Phân xưởng $1$** | $3$ | $11$ | $9$ | $2$ |
| **Phân xưởng $2$** | $5$ | $3$ | $4$ | $13$ |

Tính hiệu phương sai $S_2^2 - S_1^2$ giữa hai phân xưởng (để thấy tuổi thọ linh kiện của Phân xưởng $1$ tập trung đều hơn nhiều so với Phân xưởng $2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giá trị đại diện của $4$ nhóm: $1{,}5;\; 2{,}5;\; 3{,}5;\; 4{,}5$. Cỡ mẫu mỗi xưởng $n = 25$.
- **Phân xưởng $1$:**
  + $\bar{x}_1 = \dfrac{3\cdot 1{,}5 + 11\cdot 2{,}5 + 9\cdot 3{,}5 + 2\cdot 4{,}5}{25} = \dfrac{4{,}5 + 27{,}5 + 31{,}5 + 9}{25} = \dfrac{72{,}5}{25} = 2{,}9$.
  + $S_1^2 = \dfrac{3(-1{,}4)^2 + 11(-0{,}4)^2 + 9(0{,}6)^2 + 2(1{,}6)^2}{25} = \dfrac{5{,}88 + 1{,}76 + 3{,}24 + 5{,}12}{25} = \dfrac{16}{25} = 0{,}64$ ($S_1 = 0{,}8$).
- **Phân xưởng $2$:**
  + $\bar{x}_2 = \dfrac{5\cdot 1{,}5 + 3\cdot 2{,}5 + 4\cdot 3{,}5 + 13\cdot 4{,}5}{25} = \dfrac{7{,}5 + 7{,}5 + 14 + 58{,}5}{25} = \dfrac{87{,}5}{25} = 3{,}5$.
  + $S_2^2 = \dfrac{5(-2)^2 + 3(-1)^2 + 4\cdot 0^2 + 13\cdot 1^2}{25} = \dfrac{20 + 3 + 0 + 13}{25} = \dfrac{36}{25} = 1{,}44$ ($S_2 = 1{,}2$).
- Hiệu phương sai: $S_2^2 - S_1^2 = 1{,}44 - 0{,}64 = 0{,}8$.
- **Đáp số:** `0,8`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 10 – Dạng 03: Đo độ ổn định & Rủi ro (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có đổi đúng biến tuyến tính để tính nhanh hoặc tính trực tiếp không bị sai số thập phân không, và ở Câu 2, 4 có kết luận đúng mẫu nào ổn định hơn / ít rủi ro hơn không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu người tiêu dùng muốn chọn loại linh kiện có tuổi thọ trung bình cao hơn thì chọn phân xưởng nào, còn muốn chọn loại đồng đều ít hỏng sớm bất ngờ thì chọn phân xưởng nào?
```
