# 🔹 Bài 30 (Lớp 11) – Dạng 01: Công thức nhân xác suất cho hai hộp & Nhiều phép thử độc lập

> **Mục tiêu:** Sử dụng thành thạo sơ đồ cây và công thức nhân $P(AB) = P(A)\cdot P(B)$ khi thực hiện các phép thử độc lập trên **hai hộp riêng biệt**, kết hợp nhiều phép thử hoặc bài toán thi $2$ vòng độc lập.

---

## 1. Bảng quy tắc chuẩn cho Hai phép thử độc lập (Sơ đồ cây)

| Mô hình | Cách tính xác suất chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Hai phép thử tách biệt** *(đồng xu + xúc xắc, Hộp 1 + Hộp 2)* | Nhân xác suất từng nhánh theo quy tắc nhân: $P(AB) = P(A) \cdot P(B)$. | Xác suất ở Hộp 1 và Hộp 2 độc lập hoàn toàn với nhau. |
| **Hai hộp lấy ra cùng màu** *(Đỏ-Đỏ hoặc Xanh-Xanh)* | $P = P(\text{Đ}_1)\cdot P(\text{Đ}_2) + P(\text{X}_1)\cdot P(\text{X}_2)$ | Hai nhánh *"cùng Đỏ"* và *"cùng Xanh"* **xung khắc nhau** nên cộng lại sau khi nhân! |
| **Một thí sinh phải qua $2$ vòng thi độc lập** | $P(\text{đạt}) = P(\text{qua vòng 1}) \cdot P(\text{qua vòng 2})$ | Trượt chỉ cần trượt ít nhất $1$ vòng: $P(\text{trượt}) = 1 - P(\text{đạt})$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn "lấy từ $2$ hộp riêng" với "lấy $2$ lần không hoàn lại từ $1$ hộp":** Lấy từ $2$ hộp riêng là độc lập tuyệt đối; còn lấy từ $1$ hộp không hoàn lại thì xác suất lần $2$ thay đổi theo lần $1$!
2. **Quên một nhánh trong bài toán "cùng màu":** Ví dụ có $2$ màu Trắng và Đen thì phải cộng đủ cả nhánh *(cùng Trắng)* lẫn nhánh *(cùng Đen)*.
3. **Tính sai biến cố đối khi 1 thí sinh trượt bài thi $2$ vòng:** Xác suất không đạt bằng lái là $1 - P(\text{đỗ cả 2 vòng})$, **không phải** $P(\text{trượt vòng 1}) \cdot P(\text{trượt vòng 2})$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tung $2$ đồng xu và gieo $1$ con xúc xắc)
Tung một đồng xu cân đối đồng chất $2$ lần liên tiếp và gieo một con xúc xắc cân đối đồng chất $1$ lần một cách độc lập. Tính xác suất để **đồng xu có ít nhất $1$ lần xuất hiện mặt sấp VÀ con xúc xắc xuất hiện mặt chẵn** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Gọi $A$ là biến cố *"Trong $2$ lần tung đồng xu có ít nhất $1$ mặt sấp"*:
  + Không gian mẫu của $2$ lần tung xu là $\{SS, SN, NS, NN\}$ $\Rightarrow P(A) = 1 - \dfrac{1}{4} = \dfrac{3}{4} = 0{,}75$.
- Gọi $B$ là biến cố *"Con xúc xắc xuất hiện mặt chẵn"* ($\{2; 4; 6\}$): $P(B) = \dfrac{3}{6} = 0{,}5$.
- Vì hai phép thử độc lập nhau nên xác suất biến cố giao $AB$ là:
  $$P(AB) = P(A) \cdot P(B) = 0{,}75 \cdot 0{,}5 = 0{,}375$$
- **Đáp số:** `0,375`

</details>

---

### 🟡 Câu 2 (Mức 2 — Hai hộp bi độc lập lấy mỗi hộp $1$ viên — Bài 8.15 SGK)
Hộp thứ nhất chứa $6$ viên bi đỏ và $4$ viên bi xanh. Hộp thứ hai chứa $3$ viên bi đỏ và $7$ viên bi xanh (các viên bi có cùng kích thước và khối lượng). Lấy ngẫu nhiên từ mỗi hộp $1$ viên bi. Tính xác suất để $2$ viên bi lấy được **có cùng màu** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Ở Hộp 1 ($10$ viên): $P(\text{Đ}_1) = \dfrac{6}{10} = 0{,}6$;\quad $P(\text{X}_1) = \dfrac{4}{10} = 0{,}4$.
- Ở Hộp 2 ($10$ viên): $P(\text{Đ}_2) = \dfrac{3}{10} = 0{,}3$;\quad $P(\text{X}_2) = \dfrac{7}{10} = 0{,}7$.
- Biến cố *"Hai viên cùng màu"* gồm $2$ trường hợp xung khắc:
  + Cả $2$ viên màu đỏ: $P(\text{Đ}_1\text{Đ}_2) = 0{,}6 \cdot 0{,}3 = 0{,}18$.
  + Cả $2$ viên màu xanh: $P(\text{X}_1\text{X}_2) = 0{,}4 \cdot 0{,}7 = 0{,}28$.
- Cộng hai trường hợp lại:
  $$P = 0{,}18 + 0{,}28 = 0{,}46$$
- **Đáp số:** `0,46`

</details>

---

### 🟠 Câu 3 (Mức 3 — Hai hộp bi độc lập, mỗi hộp lấy $2$ viên cùng lúc)
Hộp thứ nhất chứa $5$ viên bi trắng và $3$ viên bi đen ($8$ viên). Hộp thứ hai chứa $4$ viên bi trắng và $2$ viên bi đen ($6$ viên). Từ mỗi hộp lấy ngẫu nhiên đồng thời $2$ viên bi. Tính xác suất để cả $4$ viên bi lấy ra **đều có cùng một màu** (cùng màu trắng hoặc cùng màu đen — viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Ở Hộp 1 ($C_8^2 = 28$ cách):
  + $P(2\text{ trắng}) = \dfrac{C_5^2}{28} = \dfrac{10}{28}$;\qquad $P(2\text{ đen}) = \dfrac{C_3^2}{28} = \dfrac{3}{28}$.
- Ở Hộp 2 ($C_6^2 = 15$ cách):
  + $P(2\text{ trắng}) = \dfrac{C_4^2}{15} = \dfrac{6}{15}$;\qquad $P(2\text{ đen}) = \dfrac{C_2^2}{15} = \dfrac{1}{15}$.
- Vì việc lấy bi ở hai hộp là độc lập và hai trường hợp cùng trắng / cùng đen là xung khắc:
  $$P = \frac{10}{28} \cdot \frac{6}{15} + \frac{3}{28} \cdot \frac{1}{15} = \frac{60 + 3}{420} = \frac{63}{420} = \frac{3}{20} = 0{,}15$$
- **Đáp số:** `0,15`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Sơ đồ cây 2 tầng: Thi bằng lái xe 2 phần)
Hai bạn Minh và Nam cùng tham gia kỳ thi sát hạch bằng lái xe gồm hai phần thi độc lập là **Lý thuyết** và **Thực hành** (mỗi bạn chỉ được cấp bằng nếu đỗ **cả hai** phần). Xác suất đỗ Lý thuyết và Thực hành của Minh lần lượt là $0{,}8$ và $0{,}75$; còn của Nam lần lượt là $0{,}9$ và $0{,}8$. Biết kết quả thi của Minh và Nam độc lập với nhau. Tính xác suất để **có đúng $1$ trong $2$ bạn được cấp bằng lái xe**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Tầng 1 — Tính xác suất được cấp bằng của từng bạn (cùng đỗ cả $2$ phần):**
  + Xác suất Minh được cấp bằng: $P(M) = 0{,}8 \cdot 0{,}75 = 0{,}6 \Rightarrow P(\bar{M}) = 0{,}4$.
  + Xác suất Nam được cấp bằng: $P(N) = 0{,}9 \cdot 0{,}8 = 0{,}72 \Rightarrow P(\bar{N}) = 0{,}28$.
- **Tầng 2 — Xác suất chỉ có đúng $1$ bạn được cấp bằng:**
  + Minh đỗ, Nam trượt: $P(M\bar{N}) = 0{,}6 \cdot 0{,}28 = 0{,}168$.
  + Minh trượt, Nam đỗ: $P(\bar{M}N) = 0{,}4 \cdot 0{,}72 = 0{,}288$.
- Tổng xác suất cần tìm:
  $$P = 0{,}168 + 0{,}288 = 0{,}456$$
- **Đáp số:** `0,456` *(Bẫy: tính $P(\text{trượt})$ của Minh bằng $0{,}2\cdot 0{,}25 = 0{,}05$ — sai vì chỉ cần trượt 1 phần là không được cấp bằng!).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 30 – Dạng 01: Công thức nhân hai hộp & Sơ đồ cây (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có cộng đủ cả hai nhánh (cùng Trắng và cùng Đen) ở Câu 2, 3 không, và ở Câu 4 có lấy đúng xác suất không được cấp bằng là 1 - P(đỗ cả hai phần) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2, xác suất để 2 viên bi lấy được khác màu nhau bằng bao nhiêu?
```
