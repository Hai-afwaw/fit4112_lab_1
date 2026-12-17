# Báo cáo Lab 1 – Luật kết hợp (Apriori)
**Họ tên / MSSV:** ...

## 1. Dữ liệu và làm sạch
File `transactions_demo.csv` có 62 dòng. Loại 3 dòng thiếu mã hóa đơn hoặc tên sản phẩm (`HD026` thiếu một sản phẩm, dòng `,Sữa` thiếu mã, `HD027` không có sản phẩm). Còn 59 dòng, **26 hóa đơn**, **8 sản phẩm**. File demo không có cột Quantity/UnitPrice hay hóa đơn hủy; với dữ liệu thật, notebook 01 loại thêm hóa đơn mã `C…` và số lượng/đơn giá ≤ 0 vì đó là hoàn trả, không phản ánh việc mua cùng nhau.

## 2. Ma trận basket
Kích thước 26 × 8. Mỗi hàng là một hóa đơn, mỗi cột là một sản phẩm; giá trị 1 nếu hóa đơn có sản phẩm đó. Dùng 0/1 vì support đếm số giao dịch *có chứa* tập sản phẩm, không phụ thuộc số lượng mua.

## 3. So sánh hai ngưỡng min_support (confidence ≥ 0.4)
| min_support | Số tập phổ biến | Số luật |
|---|---|---|
| 0.08 | 15 | 11 |
| 0.20 | 5 | 4 |

Ngưỡng cao cho kết quả gọn nhưng mất luật lift cao (Cà phê–Đường, Mì gói–Xúc xích, support ≈ 0.19).

## 4. Năm luật tiêu biểu
| Luật | Support | Confidence | Lift |
|---|---|---|---|
| Cà phê → Đường | 0.192 | 1.00 | 5.20 |
| Mì gói → Xúc xích | 0.192 | 1.00 | 5.20 |
| Bơ → Bánh mì | 0.154 | 1.00 | 2.17 |
| Trứng → Sữa | 0.269 | 0.875 | 1.52 |
| Bánh mì → Sữa | 0.346 | 0.75 | 1.30 |

## 5. Giải thích hai luật
**Cà phê → Đường:** 19,2% hóa đơn có cả hai; 100% hóa đơn có cà phê đều có đường; lift 5,2 nghĩa là khả năng mua đường khi đã mua cà phê gấp 5,2 lần mức ngẫu nhiên → liên kết rất mạnh.

**Trứng → Sữa:** 26,9% hóa đơn có cả hai; 87,5% khách mua trứng cũng mua sữa; lift 1,52 chỉ liên kết vừa phải vì sữa vốn có mặt ở 57,7% hóa đơn.

## 6. Đề xuất áp dụng
Tạo combo "Pha cà phê" (cà phê + đường) và đặt hai sản phẩm cùng kệ; gợi ý mua kèm khi thanh toán. Thêm combo bữa sáng *Bánh mì + Trứng + Sữa*.

## 7. Giới hạn của dữ liệu
Chỉ 26 hóa đơn giả lập; mỗi luật dựa trên 4–5 hóa đơn nên dễ do ngẫu nhiên; không có giá, thời gian, khách hàng; luật chỉ là tương quan, không chứng minh nhân quả. Luật *Sữa, Trứng → Bánh mì* có lift 0.929 < 1 nên không dùng để bán kèm.
