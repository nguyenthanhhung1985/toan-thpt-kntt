# 🔹 Bài 19 (Lớp 12) – Dạng 04: Ứng dụng thực tế — Y khoa, Lọc thư rác & Tổng hợp Chương VI (`Bài 6.8, 6.10` SGK)

> **Mục tiêu:** Hiểu sâu sắc ứng dụng thực tiễn quan trọng bậc nhất của định lý Bayes trong đời sống hiện đại (`Bài 6.8, 6.10` SGK): **bộ lọc thư rác Email**, **nghịch lý bệnh hiếm trong xét nghiệm y khoa** (vì sao test dương tính $99\%$ vẫn có thể chỉ có $33\%$ mắc bệnh thật và vì sao cần xét nghiệm lần $2$!), và bài toán **tìm tỷ lệ nguồn hàng** qua xác suất Bayes.

---

## 1. Bảng giải mã Thuật ngữ Thực tế sang Xác suất Bayes

| Thuật ngữ thực tế (SGK & Đề thi) | Ký hiệu xác suất điều kiện | Lưu ý đọc đề |
|---|---|---|
| **Tỷ lệ mắc bệnh / Thư rác trong tổng thể** | $P(B)$ (xác suất tiên nghiệm) | Khi $P(B)$ rất nhỏ (bệnh hiếm $1\%$), lượng người **dương tính giả** từ $99\%$ người khỏe mạnh có thể lớn hơn cả người bệnh thật! |
| **Độ nhạy của xét nghiệm** | $P(\text{Dương tính} \mid \text{Có bệnh}) = P(D \mid B)$ | Khả năng phát hiện đúng khi có bệnh. |
| **Tỷ lệ dương tính giả** | $P(\text{Dương tính} \mid \text{Không bệnh}) = P(D \mid \bar{B})$ | Nếu đề cho **độ đặc hiệu** $= 98\%$ thì dương tính giả $= 1 - 0{,}98 = 0{,}02$! |
| **Giá trị tiên đoán dương** | **$P(B \mid D)$** | Dùng **Công thức Bayes** để tính xác suất thực sự mắc bệnh sau khi có kết quả dương tính! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn $P(B \mid D)$ với độ nhạy $P(D \mid B)$:** Thấy độ nhạy xét nghiệm là $99\%$ liền tưởng người có kết quả dương tính chắc chắn $99\%$ bị bệnh (đây là lỗi ngụy biện tỷ lệ gốc kinh điển!).
2. **Quên đổi từ "Độ đặc hiệu" sang "Dương tính giả":** Dương tính giả $= 1 - \text{Độ đặc hiệu}$.
3. **Khi xét nghiệm lặp lại $2$ lần độc lập ($D_1 D_2$):** Phải bình phương xác suất điều kiện ở cả $2$ nhánh: $P(D_1 D_2 \mid B) = \big[P(D \mid B)\big]^2$ và $P(D_1 D_2 \mid \bar{B}) = \big[P(D \mid \bar{B})\big]^2$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế Công nghệ / Bộ lọc thư rác Email — Spam Filter)
Một hệ thống lọc email ghi nhận $20\%$ tổng số thư đến là thư rác ($S$), còn $80\%$ là thư thường ($\bar{S}$). Bộ lọc phát hiện từ khóa quảng cáo ($K$) xuất hiện trong $80\%$ số thư rác và chỉ xuất hiện trong $5\%$ số thư thường. Chọn ngẫu nhiên $1$ bức thư thì thấy nó có chứa từ khóa quảng cáo ($K$). Tính xác suất để bức thư đó thực sự là **thư rác** (tức $P(S \mid K)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Từ đề bài: $P(S) = 0{,}2$, $P(\bar{S}) = 0{,}8$;\quad $P(K \mid S) = 0{,}8$, $P(K \mid \bar{S}) = 0{,}05$.
- Tính xác suất toàn phần để một email bất kỳ chứa từ khóa $K$:
  $$P(K) = 0{,}2\cdot 0{,}8 + 0{,}8\cdot 0{,}05 = 0{,}16 + 0{,}04 = 0{,}20$$
- Áp dụng công thức Bayes:
  $$P(S \mid K) = \frac{0{,}2 \cdot 0{,}8}{0{,}20} = \frac{0{,}16}{0{,}20} = 0{,}8$$
- **Đáp số:** `0,8`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế Y khoa / Nghịch lý bệnh hiếm & Dương tính giả — Bài 6.8 SGK)
Một căn bệnh hiếm chỉ xuất hiện ở $1\%$ dân số ($P(B) = 0{,}01$). Một loại xét nghiệm nhanh có độ nhạy là $99\%$ (nếu mắc bệnh thì cho kết quả dương tính với xác suất $0{,}99$) và tỷ lệ dương tính giả là $2\%$ (nếu **không** mắc bệnh vẫn cho kết quả dương tính với xác suất $0{,}02$). Một người đi xét nghiệm ngẫu nhiên và nhận kết quả **dương tính** ($D$). Tính xác suất để người đó **thực sự mắc bệnh** *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tỷ lệ người không mắc bệnh là $P(\bar{B}) = 1 - 0{,}01 = 0{,}99$.
- Tính xác suất toàn phần nhận kết quả dương tính $P(D)$:
  $$P(D) = P(B)\cdot P(D \mid B) + P(\bar{B})\cdot P(D \mid \bar{B}) = 0{,}01\cdot 0{,}99 + 0{,}99\cdot 0{,}02 = 0{,}0099 + 0{,}0198 = 0{,}0297$$
- Áp dụng công thức Bayes tính xác suất thực sự mắc bệnh khi đã dương tính:
  $$P(B \mid D) = \frac{0{,}0099}{0{,}0297} = \frac{1}{3} \approx 0{,}33$$
- *(Nhận xét y học cực hay: Dù test chính xác rất cao, nhưng vì bệnh hiếm $1\%$ nên chỉ khoảng $33\%$ người dương tính thực sự mắc bệnh!).*
- **Đáp số:** `0,33`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế Y khoa / Sức mạnh của xét nghiệm khẳng định lần $2$)
Với cùng căn bệnh hiếm và bộ xét nghiệm như Câu 2 ($P(B) = 0{,}01$, độ nhạy $0{,}99$, dương tính giả $0{,}02$), để chắc chắn hơn, bác sĩ cho người đó làm **thêm xét nghiệm lần thứ $2$** (giả sử kết quả $2$ lần xét nghiệm độc lập nhau khi biết tình trạng bệnh thật của người đó). Nếu cả $2$ lần xét nghiệm đều cho kết quả **dương tính** ($D_1 D_2$), hãy tính xác suất người đó **thực sự mắc bệnh** *(làm tròn kết quả đến hàng phần trăm)*.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khi biết tình trạng bệnh thật, hai lần test độc lập nên:
  + Nếu thực sự mắc bệnh ($B$): $P(D_1 D_2 \mid B) = 0{,}99 \cdot 0{,}99 = 0{,}9801$.
  + Nếu không mắc bệnh ($\bar{B}$): $P(D_1 D_2 \mid \bar{B}) = 0{,}02 \cdot 0{,}02 = 0{,}0004$.
- Tính xác suất toàn phần cả $2$ lần đều dương tính:
  $$P(D_1 D_2) = 0{,}01\cdot 0{,}9801 + 0{,}99\cdot 0{,}0004 = 0{,}009801 + 0{,}000396 = 0{,}010197$$
- Áp dụng công thức Bayes:
  $$P(B \mid D_1 D_2) = \frac{0{,}009801}{0{,}010197} \approx 0{,}9612 \approx 0{,}96$$
- *(Chỉ cần làm thêm lần test thứ $2$, độ tin cậy từ $33\%$ tăng vọt lên $96\%$!).*
- **Đáp số:** `0,96`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm tỷ lệ sản lượng từ xác suất Bayes)
Một nhà máy có hai phân xưởng $A$ và $B$ cùng sản xuất một loại linh kiện, trong đó phân xưởng $A$ có tỷ lệ phế phẩm là $2\%$ và phân xưởng $B$ có tỷ lệ phế phẩm là $3\%$. Chọn ngẫu nhiên $1$ sản phẩm của nhà máy thì thấy nó là **phế phẩm**, và người ta biết rằng xác suất để phế phẩm đó do phân xưởng $A$ sản xuất là $0{,}5$. Hỏi phân xưởng $A$ chiếm bao nhiêu **phần trăm ($\%$)** tổng sản lượng của nhà máy?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Gọi $x$ là tỷ lệ sản lượng của phân xưởng $A$ ($0 < x < 1$), suy ra tỷ lệ của phân xưởng $B$ là $1 - x$.
- Gọi $E$ là biến cố sản phẩm bị phế phẩm: $P(E \mid A) = 0{,}02$, $P(E \mid B) = 0{,}03$.
- Theo công thức Bayes, xác suất phế phẩm thuộc về phân xưởng $A$ là:
  $$P(A \mid E) = \frac{0{,}02 x}{0{,}02 x + 0{,}03(1 - x)} = 0{,}5$$
- Giải phương trình tìm $x$:
  $$0{,}02 x = 0{,}5\big[0{,}02 x + 0{,}03(1 - x)\big] \Leftrightarrow 0{,}04 x = 0{,}02 x + 0{,}03 - 0{,}03 x \Leftrightarrow 0{,}05 x = 0{,}03 \Leftrightarrow x = 0{,}6$$
- Đổi ra phần trăm: $0{,}6 = 60\%$.
- **Đáp số:** `60`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 19 – Dạng 04: Thực tế Bayes & Tổng hợp Chương VI (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2, 3 tôi có phân biệt được độ nhạy P(D | B) với giá trị tiên đoán P(B | D) và nhân đủ trọng số 0,01 và 0,99 không, và ở Câu 4 có thiết lập đúng phương trình Bayes theo ẩn x không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2 (test nhanh $1$ lần), nếu một người nhận kết quả ÂM TÍNH (tức $\bar{D}$) thì xác suất để người đó thực sự KHÔNG mắc bệnh là bao nhiêu phần trăm (làm tròn đến hàng phần trăm)?
```
