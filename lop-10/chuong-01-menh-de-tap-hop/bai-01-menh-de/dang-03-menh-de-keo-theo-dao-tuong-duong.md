# 🔹 Bài 01 – Dạng 03: Mệnh đề kéo theo, Đảo, Tương đương & Điều kiện cần/đủ

> **Mục tiêu:** Xác định chính xác tính đúng/sai của mệnh đề $P \Rightarrow Q$, viết đúng mệnh đề đảo và không bao giờ nhầm "điều kiện cần" với "điều kiện đủ".

---

## 1. Quy tắc chân trị & đọc "Điều kiện cần / Điều kiện đủ"
- **Mệnh đề kéo theo $P \Rightarrow Q$ ("Nếu $P$ thì $Q$"):**
  + **Chỉ SAI trong duy nhất 1 trường hợp:** **$P$ đúng và $Q$ sai**.
  + Tất cả các trường hợp còn lại (kể cả khi $P$ sai mà $Q$ đúng hoặc $Q$ sai) thì $P \Rightarrow Q$ **đều ĐÚNG**.
- **Cách đọc chuẩn khi $P \Rightarrow Q$ là mệnh đề đúng:**
  + Đứng **trước** mũi tên ($P$) là **điều kiện đủ** để có $Q$.
  + Đứng **sau** mũi tên ($Q$) là **điều kiện cần** để có $P$.
  + *(Mẹo nhớ nhanh: **"Trước Đủ – Sau Cần"**).*
- **Mệnh đề đảo & Mệnh đề tương đương:**
  + Mệnh đề đảo của $P \Rightarrow Q$ là $Q \Rightarrow P$ (lưu ý: $P \Rightarrow Q$ đúng **không** đảm bảo $Q \Rightarrow P$ đúng!).
  + $P \Leftrightarrow Q$ ("$P$ khi và chỉ khi $Q$", hay "$P$ là **điều kiện cần và đủ** để có $Q$") đúng khi **cả $P \Rightarrow Q$ và $Q \Rightarrow P$ cùng đúng**.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Tưởng $P$ sai và $Q$ sai thì $P \Rightarrow Q$ sai:** Theo bảng chân trị Toán 10 KNTT, "$2 > 5 \Rightarrow 1 + 1 = 3$" là mệnh đề **đúng** vì giả thiết $P$ đã sai.
2. **Đảo ngược "điều kiện cần" và "điều kiện đủ":** Thấy "$A$ là hình vuông $\Rightarrow$ $A$ là hình chữ nhật" đúng nhưng lại nói *"Hình chữ nhật là điều kiện đủ để là hình vuông"* (sai! Phải là điều kiện **cần**).
3. **Ngộ nhận mệnh đề đảo luôn đúng theo mệnh đề thuận:** Quên kiểm tra chiều ngược lại bằng phản ví dụ (như $x^2 = 9 \Rightarrow x = 3$ là sai vì còn $x = -3$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Cho 4 mệnh đề kéo theo sau:
(1) "Nếu hai số nguyên $a$ và $b$ cùng chia hết cho $3$ thì $a + b$ chia hết cho $3$."
(2) "Nếu tam giác $ABC$ đều thì tam giác $ABC$ cân."
(3) "Nếu $x > 2$ thì $x^2 > 4$."
(4) "Nếu $x^2 = 9$ thì $x = 3$."
Có bao nhiêu mệnh đề **đúng** trong 4 mệnh đề trên?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- (1) $a = 3k, b = 3m \Rightarrow a + b = 3(k + m) \vdots 3$ $\rightarrow$ **Đúng**.
- (2) Tam giác đều có ba cạnh bằng nhau nên chắc chắn có ít nhất hai cạnh bằng nhau (cân) $\rightarrow$ **Đúng**.
- (3) $x > 2 > 0 \Rightarrow x^2 > 2^2 = 4$ $\rightarrow$ **Đúng**.
- (4) Khi $x = -3$, ta có $(-3)^2 = 9$ (giả thiết đúng) nhưng $x = 3$ (kết luận sai) $\rightarrow$ **Sai**.
- Vậy có $3$ mệnh đề đúng: (1), (2), (3).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chân trị & mệnh đề đảo)
Xét ba mệnh đề $P$: "$2 > 5$", $Q$: "$1 + 1 = 3$", $R$: "$3 + 1 = 4$". Trong các mệnh đề dưới đây, có bao nhiêu mệnh đề **đúng**?
(1) $P \Rightarrow Q$
(2) $P \Rightarrow R$
(3) $R \Rightarrow P$
(4) Mệnh đề đảo của mệnh đề: *"Nếu tứ giác $ABCD$ là hình vuông thì tứ giác $ABCD$ là hình chữ nhật."*

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Xác định giá trị chân trị ban đầu: $P$ **sai**, $Q$ **sai**, $R$ **đúng**.
- Kiểm tra từng mệnh đề:
  + (1) $P \Rightarrow Q$: Vì $P$ **sai** nên kéo theo luôn **Đúng**.
  + (2) $P \Rightarrow R$: Vì $P$ **sai** nên kéo theo luôn **Đúng**.
  + (3) $R \Rightarrow P$: $R$ **đúng** nhưng $P$ **sai** (Đúng $\Rightarrow$ Sai) $\rightarrow$ **Sai**.
  + (4) Mệnh đề đảo là: *"Nếu tứ giác $ABCD$ là hình chữ nhật thì tứ giác $ABCD$ là hình vuông"* $\rightarrow$ **Sai** (ví dụ hình chữ nhật cạnh $2$ và $3$).
- Vậy có $2$ mệnh đề đúng là (1) và (2).
- **Đáp số:** `2` *(Bẫy: tưởng nhầm ở (1) "Sai $\Rightarrow$ Sai" là sai).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Điều kiện cần & đủ)
Trong một bài kiểm tra phân loại khái niệm, có 4 phát biểu sau:
(1) "Tam giác $ABC$ cân là điều kiện **đủ** để tam giác $ABC$ đều."
(2) "Tứ giác $ABCD$ là hình chữ nhật là điều kiện **đủ** để tứ giác $ABCD$ là hình vuông."
(3) "Số tự nhiên $n$ chia hết cho $6$ là điều kiện **cần** để $n$ chia hết cho $3$."
(4) "Số nguyên $a$ có chữ số tận cùng là $0$ là điều kiện **đủ** để $a$ chia hết cho $5$."
Hỏi có bao nhiêu phát biểu **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Áp dụng quy tắc **"Trước Đủ – Sau Cần"** (kiểm tra phép suy ra tương ứng):
  + (1) Kiểm tra: "Tam giác cân $\Rightarrow$ Tam giác đều" (**Sai**, nên cân chỉ là ĐK *cần*, không phải ĐK *đủ*).
  + (2) Kiểm tra: "Hình chữ nhật $\Rightarrow$ Hình vuông" (**Sai**, HCN là ĐK *cần*, không phải ĐK *đủ*).
  + (3) Đọc là "$n \vdots 6$ là ĐK cần để $n \vdots 3$", tức phải kiểm tra chiều "$n \vdots 3 \Rightarrow n \vdots 6$" (**Sai**, ví dụ $n = 9$; thực ra $n \vdots 6$ là ĐK *đủ*!).
  + (4) Kiểm tra: "$a$ có tận cùng là $0 \Rightarrow a \vdots 5$" (**Đúng**, nên đứng trước là ĐK *đủ* $\rightarrow$ **Đúng**).
- Chỉ có phát biểu (4) đúng.
- **Đáp số:** `1` *(Bẫy: nhầm lẫn giữa "điều kiện cần" và "điều kiện đủ" ở cả 3 câu đầu).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số)
Cho hai mệnh đề chứa biến với số thực $x$: $P(x)$: "$x^2 - 5x \le 0$" và $Q(x)$: "$x^2 - 2mx + m^2 - 16 \le 0$". Có bao nhiêu giá trị nguyên của tham số $m$ sao cho mệnh đề "$P(x) \Rightarrow Q(x)$" **đúng với mọi $x \in \mathbb{R}$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Giải tập giá trị $x$ làm $P(x)$ đúng:
  $$x^2 - 5x \le 0 \Leftrightarrow 0 \le x \le 5 \quad (\text{tức } x \in [0; 5])$$
- Giải tập giá trị $x$ làm $Q(x)$ đúng:
  $$(x - m)^2 \le 16 \Leftrightarrow -4 \le x - m \le 4 \Leftrightarrow m - 4 \le x \le m + 4 \quad (\text{tức } x \in [m - 4; m + 4])$$
- Để "$P(x) \Rightarrow Q(x)$" đúng với mọi $x \in \mathbb{R}$, không được xảy ra trường hợp $P(x)$ đúng mà $Q(x)$ sai; nghĩa là mọi $x \in [0; 5]$ đều phải thuộc $[m - 4; m + 4]$, tức $[0; 5] \subset [m - 4; m + 4]$:
  $$\begin{cases} m - 4 \le 0 \\ m + 4 \ge 5 \end{cases} \Leftrightarrow \begin{cases} m \le 4 \\ m \ge 1 \end{cases} \Leftrightarrow 1 \le m \le 4$$
- Vì $m \in \mathbb{Z}$ nên $m \in \{1; 2; 3; 4\}$.
- **Đáp số:** `4` *(Bẫy: đảo ngược thành $[m - 4; m + 4] \subset [0; 5]$ sẽ dẫn tới vô nghiệm).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 01 – Dạng 03: Mệnh đề kéo theo, Đảo, Tương đương & Điều kiện cần/đủ (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhầm chân trị "Sai => Sai" thành Sai không, có đảo ngược quy tắc "Trước Đủ - Sau Cần" không, hay có viết ngược bao hàm tập hợp ở Câu 4 không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 câu hỏi về "điều kiện cần / đủ" dễ gây nhầm lẫn để tôi luyện phản xạ.
```
