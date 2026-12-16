# 🔹 Bài 24 – Dạng 01: Phân biệt $P_n$, $A_n^k$, $C_n^k$ & Bài toán xếp vị trí

> **Mục tiêu:** Chọn đúng công thức Hoán vị ($P_n$), Chỉnh hợp ($A_n^k$) hay Tổ hợp ($C_n^k$) theo tiêu chí "có thứ tự hay không", nắm vững kỹ thuật **"buộc nhóm"** (đứng cạnh nhau) và **"chèn khe"** (không đứng cạnh nhau).

---

## 1. Bảng phân biệt chuẩn & 2 kỹ thuật xếp hàng kinh điển
Cho tập hợp $X$ có $n$ phần tử phân biệt và số nguyên $k$ ($0 \le k \le n$):
- **Hoán vị ($P_n = n!$):** Dùng **tất cả $n$** phần tử đem **sắp xếp thứ tự** vào $n$ vị trí.
- **Chỉnh hợp ($A_n^k = \dfrac{n!}{(n - k)!}$):** Chọn ra **$k$** phần tử từ $n$ phần tử và **có phân biệt thứ tự / vai trò** (chọn ban cán sự có chức vụ riêng, trao giải Nhất–Nhì–Ba, xếp vào $k$ ghế đánh số).
- **Tổ hợp ($C_n^k = \dfrac{n!}{k!(n - k)!}$):** Chọn ra **$k$** phần tử từ $n$ phần tử và **không phân biệt thứ tự** (chọn tổ trực nhật, lập đội, chọn điểm tạo tam giác).

**Hai kỹ thuật xử lý điều kiện đứng cạnh nhau / không cạnh nhau:**
1. **Nhóm $m$ người PHẢI đứng cạnh nhau ("Buộc nhóm"):**
   + Buộc $m$ người đó thành $1$ khối thống nhất $X$, xếp $X$ chung với $(n - m)$ người còn lại $\rightarrow$ có **$(n - m + 1)!$** cách.
   + Hoán vị nội bộ $m$ người bên trong khối $X$ $\rightarrow$ nhân thêm **$m!$** cách.
2. **Nhóm $m$ người KHÔNG được đứng cạnh nhau ("Chèn khe"):**
   + **Bước 1:** Xếp $(n - m)$ người còn lại trước $\rightarrow$ có $(n - m)!$ cách.
   + **Bước 2:** $(n - m)$ người này tạo ra **$(n - m + 1)$ khoảng trống (khe)** ở giữa và hai đầu.
   + **Bước 3:** Chọn $m$ khe và xếp $m$ người vào đó $\rightarrow$ nhân thêm **$A_{n - m + 1}^m$** cách.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm Chỉnh hợp ($A_n^k$) sang Tổ hợp ($C_n^k$) khi có phân công nhiệm vụ/chức vụ khác nhau:** Chỉ cần thấy từ *"chọn 3 bạn"* liền bấm $C_n^3$, quên đọc vế sau là *"làm Trưởng ban, Phó ban, Thư ký"*.
2. **Quên nhân $m!$ hoán vị nội bộ khi buộc nhóm đứng cạnh nhau:** Chỉ tính $(n - m + 1)!$ mà quên rằng $m$ người trong cùng khối vẫn đổi chỗ được cho nhau!
3. **Dùng phần bù sai ở bài toán "không có hai bạn nữ nào đứng cạnh nhau":** Lấy $8! - 6!\cdot 3!$ là **sai hoàn toàn**, vì $6!\cdot 3!$ chỉ trừ đi trường hợp *cả $3$ nữ đứng dính liền*, vẫn còn sót trường hợp *đúng $2$ nữ đứng cạnh nhau và $1$ nữ đứng lẻ*! Phải dùng kỹ thuật **chèn khe**.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Một câu lạc bộ tin học có $12$ thành viên. Giáo viên phụ trách muốn chọn ra $3$ thành viên để tham gia ban tổ chức gồm $3$ nhiệm vụ khác nhau: Trưởng ban, Phó ban và Thư ký (mỗi bạn chỉ đảm nhận một nhiệm vụ). Hỏi có tất cả bao nhiêu cách chọn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $3$ nhiệm vụ (Trưởng ban, Phó ban, Thư ký) có vai trò khác nhau (có phân biệt thứ tự), mỗi cách chọn là một **chỉnh hợp** chập $3$ của $12$.
- Số cách chọn là: $A_{12}^3 = 12 \cdot 11 \cdot 10 = 1\,320$.
- **Đáp số:** `1320` *(Bẫy: dùng nhầm tổ hợp $C_{12}^3 = 220$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy buộc nhóm đứng cạnh nhau)
Có $4$ học sinh nam và $3$ học sinh nữ xếp thành một hàng ngang để chụp ảnh. Hỏi có tất cả bao nhiêu cách xếp sao cho **$3$ học sinh nữ luôn đứng cạnh nhau**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng kỹ thuật **buộc nhóm**:
  + Coi $3$ học sinh nữ như một khối thống nhất $X$. Xếp khối $X$ cùng với $4$ học sinh nam (tổng cộng $5$ phần tử) thành một hàng ngang: có $5! = 120$ cách.
  + Trong nội bộ khối $X$, $3$ học sinh nữ có thể hoán đổi vị trí cho nhau: có $3! = 6$ cách.
- Theo quy tắc nhân, tổng số cách xếp là: $5! \cdot 3! = 120 \cdot 6 = 720$.
- **Đáp số:** `720` *(Bẫy: quên nhân $3!$ hoán vị nội bộ sẽ ra `120`, hoặc đếm nhầm thành $4! \cdot 3! = 144$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Chèn khe không ngồi cạnh nhau)
Trong một buổi tọa đàm, có $5$ học sinh nam và $3$ học sinh nữ được xếp ngồi vào một dãy gồm $8$ ghế xếp thành hàng ngang. Hỏi có tất cả bao nhiêu cách xếp sao cho **không có hai học sinh nữ nào ngồi cạnh nhau**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Áp dụng kỹ thuật **chèn khe**:
  + **Bước 1:** Xếp $5$ học sinh nam vào hàng ngang trước: có $5! = 120$ cách.
  + **Bước 2:** $5$ học sinh nam tạo ra $6$ khoảng trống (khe) nằm giữa các bạn nam và ở hai đầu dãy: `_ Nam _ Nam _ Nam _ Nam _ Nam _`.
  + **Bước 3:** Chọn $3$ khe trong $6$ khe đó và xếp $3$ học sinh nữ vào (có phân biệt thứ tự ngồi): có $A_6^3 = 6 \cdot 5 \cdot 4 = 120$ cách.
- Theo quy tắc nhân, tổng số cách xếp thỏa mãn là: $5! \cdot A_6^3 = 120 \cdot 120 = 14\,400$.
- **Đáp số:** `14400` *(Bẫy: lấy $8! - 6!\cdot 3!$ sẽ bị sót trường hợp có đúng $2$ bạn nữ ngồi cạnh nhau).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Chia tổ có tên phân biệt)
Có bao nhiêu cách chia $9$ học sinh (trong đó có An và Bình) thành $3$ đội tình nguyện $A, B, C$, mỗi đội gồm $3$ học sinh, sao cho **An và Bình luôn ở chung một đội**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $3$ đội $A, B, C$ có tên phân biệt, ta chia các công đoạn liên tiếp như sau:
  + **Bước 1:** Chọn $1$ trong $3$ đội ($A$, $B$ hoặc $C$) để xếp cả An và Bình vào: có $3$ cách.
  + **Bước 2:** Chọn thêm $1$ bạn từ $7$ bạn còn lại vào chung đội với An và Bình cho đủ $3$ người: có $C_7^1 = 7$ cách.
  + **Bước 3:** Còn $6$ bạn chia đều vào $2$ đội còn lại (mỗi đội $3$ người): chọn $3$ bạn cho đội thứ nhất trong $2$ đội còn lại có $C_6^3 = 20$ cách, $3$ bạn cuối cùng tự động vào đội còn lại ($C_3^3 = 1$ cách).
- Áp dụng quy tắc nhân, số cách chia thỏa mãn là:
  $$3 \cdot 7 \cdot 20 \cdot 1 = 420$$
- **Đáp số:** `420` *(Bẫy: quên nhân $3$ ở Bước 1 sẽ tính sai thành `140`; hoặc chia thêm cho $3!$ như trường hợp các đội không phân biệt tên).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 24 – Dạng 01: Phân biệt Pn, Ank, Cnk & Xếp vị trí (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt đúng lúc nào có thứ tự (A_n^k) và lúc nào không thứ tự (C_n^k) không, có nhớ nhân hoán vị nội bộ khi buộc nhóm đứng cạnh nhau không, hay có dùng đúng kỹ thuật chèn khe cho bài toán không đứng cạnh nhau không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán xếp học sinh nam nữ ngồi xen kẽ hoặc chia nhóm có 2 bạn không đứng chung đội để tôi luyện tiếp.
```
