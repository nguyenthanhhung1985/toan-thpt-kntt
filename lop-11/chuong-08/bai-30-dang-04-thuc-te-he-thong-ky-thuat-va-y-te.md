# 🔹 Bài 30 (Lớp 11) – Dạng 04: Bài toán thực tế Hệ thống kỹ thuật (Nối tiếp – Song song) & Tổng hợp Chương VIII

> **Mục tiêu:** Mô hình hóa và tính độ tin cậy (xác suất hoạt động an toàn) của các hệ thống kỹ thuật thực tế: **mắc nối tiếp**, **mắc song song**, **mạch điện hỗn hợp**, động cơ máy bay và hệ thống dự phòng theo đa số.

---

## 1. Bảng quy tắc chuẩn Mạch kỹ thuật độc lập

| Sơ đồ mắc các linh kiện $A_1, A_2, \dots, A_n$ | Điều kiện hệ thống hoạt động | Công thức tính độ tin cậy |
|---|---|---|
| **Mắc nối tiếp** *(A — B)* | **Tất cả** các linh kiện đều phải hoạt động tốt | **$P = P(A_1) \cdot P(A_2) \cdots P(A_n)$** |
| **Mắc song song** *(A $\parallel$ B)* | Chỉ cần **ít nhất $1$ nhánh** hoạt động tốt | **$P = 1 - \big(1 - P(A_1)\big)\big(1 - P(A_2)\big)\cdots \big(1 - P(A_n)\big)$** |
| **Mạch hỗn hợp** | Tính riêng từng cụm song song/nối tiếp nhỏ, rồi ghép thành sơ đồ đơn giản | Gom cụm song song $(B \parallel C)$ thành $1$ khối $X$, sau đó nhân nối tiếp với $A$: $P = P(A)\cdot P(X)$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm lẫn công thức giữa Nối tiếp và Song song:** Mắc nối tiếp thì nhân xác suất **chạy tốt**; mắc song song thì lấy $1$ trừ đi tích xác suất **cùng hỏng**!
2. **Đọc nhầm đề cho xác suất "hỏng" hay xác suất "hoạt động tốt":** Luôn gạch chân cụm từ *"bị lỗi/hỏng"* ($q$) hay *"hoạt động bình thường"* ($p = 1 - q$) trước khi bấm máy tính.
3. **Ở bài toán hệ thống cần đa số ("ít nhất $2$ trong $3$ máy tốt"):** Phải cộng đủ cả hai trường hợp **đúng $2$ máy tốt** và **cả $3$ máy đều tốt**.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Mạch điện mắc nối tiếp)
Một đoạn mạch điện gồm hai công tắc $K_1$ và $K_2$ mắc **nối tiếp** nhau, hoạt động độc lập (dòng điện chỉ chạy qua được đoạn mạch khi **cả hai** công tắc cùng đóng). Biết xác suất để $K_1$ đóng là $0{,}85$ và $K_2$ đóng là $0{,}9$. Tính xác suất để đoạn mạch đó có dòng điện chạy qua.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì hai công tắc mắc nối tiếp nên mạch thông khi cả $K_1$ và $K_2$ cùng đóng.
- Do $K_1, K_2$ độc lập nhau nên xác suất đoạn mạch có dòng điện chạy qua là:
  $$P = 0{,}85 \cdot 0{,}9 = 0{,}765$$
- **Đáp số:** `0,765`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / An toàn động cơ máy bay mắc song song)
Một máy bay nhỏ được trang bị $2$ động cơ hoạt động độc lập với nhau. Trong suốt chuyến bay, xác suất để mỗi động cơ **bị hỏng** đều bằng $0{,}05$. Biết rằng máy bay vẫn hạ cánh an toàn nếu có **ít nhất một động cơ** hoạt động bình thường. Tính xác suất để máy bay hạ cánh an toàn trong chuyến bay đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Máy bay chỉ gặp sự cố mất an toàn khi **cả $2$ động cơ đều bị hỏng**.
- Xác suất cả $2$ động cơ cùng hỏng trong chuyến bay là:
  $$P(\text{hỏng cả 2}) = 0{,}05 \cdot 0{,}05 = 0{,}0025$$
- Xác suất để máy bay hạ cánh an toàn (ít nhất $1$ động cơ hoạt động bình thường) là:
  $$P(\text{an toàn}) = 1 - 0{,}0025 = 0{,}9975$$
- **Đáp số:** `0,9975` *(Bẫy: lấy $0{,}95 \cdot 0{,}95 = 0{,}9025$ — đó là xác suất cả 2 động cơ đều tốt, không phải điều kiện an toàn).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Mạch điện hỗn hợp Nối tiếp + Song song)
Một mạch điện điều khiển gồm $3$ linh kiện $A, B, C$ hoạt động độc lập nhau, được mắc theo sơ đồ: linh kiện $A$ mắc **nối tiếp** với cụm hai linh kiện $(B \parallel C)$ mắc **song song** với nhau. Biết xác suất hoạt động tốt của các linh kiện lần lượt là $P(A) = 0{,}9$, $P(B) = 0{,}8$ và $P(C) = 0{,}7$. Mạch hoạt động bình thường khi dòng điện chạy qua được từ đầu đến cuối mạch. Tính xác suất để mạch điện hoạt động bình thường.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Bước 1 — Tính xác suất cụm song song $(B \parallel C)$ cho dòng điện đi qua:**
  + Cụm $(B \parallel C)$ chỉ hỏng khi cả $B$ và $C$ đều hỏng: $P(\bar{B}\bar{C}) = (1 - 0{,}8)(1 - 0{,}7) = 0{,}2 \cdot 0{,}3 = 0{,}06$.
  + Suy ra $P(B \parallel C) = 1 - 0{,}06 = 0{,}94$.
- **Bước 2 — Tính xác suất cả mạch (vì $A$ mắc nối tiếp với cụm $(B \parallel C)$):**
  $$P(\text{mạch tốt}) = P(A) \cdot P(B \parallel C) = 0{,}9 \cdot 0{,}94 = 0{,}846$$
- **Đáp số:** `0,846`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Trạm phát điện dự phòng theo quy tắc đa số)
Một trạm phát điện dự phòng có $3$ máy phát điện $M_1, M_2, M_3$ hoạt động độc lập nhau. Trong một ngày có bão, xác suất để mỗi máy hoạt động tốt đều là $0{,}8$. Để đủ công suất cấp điện cho bệnh viện, trạm cần có **ít nhất $2$ máy** hoạt động tốt. Tính xác suất để trạm cấp điện đủ công suất cho bệnh viện trong ngày bão đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Ở mỗi máy: xác suất hoạt động tốt là $0{,}8$; xác suất bị hỏng là $1 - 0{,}8 = 0{,}2$.
- Biến cố *"Có ít nhất $2$ máy hoạt động tốt"* gồm $2$ trường hợp xung khắc nhau:
  + **Đúng $2$ máy tốt và $1$ máy hỏng** (có $C_3^2 = 3$ cách chọn $1$ máy bị hỏng):
    $$P_1 = 3 \cdot (0{,}8)^2 \cdot 0{,}2 = 3 \cdot 0{,}64 \cdot 0{,}2 = 0{,}384$$
  + **Cả $3$ máy đều tốt:**
    $$P_2 = (0{,}8)^3 = 0{,}512$$
- Xác suất trạm cấp điện đủ công suất cho bệnh viện là:
  $$P = P_1 + P_2 = 0{,}384 + 0{,}512 = 0{,}896$$
- **Đáp số:** `0,896`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 30 – Dạng 04: Hệ thống kỹ thuật & Tổng hợp Chương VIII (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2, 3 tôi có phân biệt đúng giữa mạch song song (lấy 1 trừ tích xác suất hỏng) với mạch nối tiếp (nhân xác suất tốt) không, và ở Câu 4 có cộng đủ cả trường hợp "đúng 2 máy tốt" và "cả 3 máy tốt" không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu trạm phát điện ở Câu 4 chỉ cần ít nhất 1 máy hoạt động tốt (như hệ thống đèn chiếu sáng khẩn cấp) thì độ tin cậy tăng lên bao nhiêu?
```
