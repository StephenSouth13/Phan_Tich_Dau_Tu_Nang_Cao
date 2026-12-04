# Trực quan hoá dữ liệu & Hệ thống thông tin địa lý (GIS)

Kho lưu trữ tài liệu, dữ liệu thực hành và bài tập của học phần **Trực quan hoá dữ liệu & Hệ thống thông tin địa lý** tại Đại học Kinh tế TP.HCM (UEH), ngành Kinh tế Đầu tư.

Người thực hiện: **Quách Thành Long**

Repo này là hồ sơ học tập: lưu theo từng buổi học, gồm file Power BI (`.pbix`), dữ liệu Excel/CSV, đề bài Word và script R. Đây không phải một phần mềm cần cài đặt.

---

## Thông tin học phần

| Mục | Nội dung |
|---|---|
| Trường | Đại học Kinh tế TP.HCM (UEH) |
| Ngành | Kinh tế Đầu tư |
| Số tín chỉ | 3 |
| Đối tượng | Sinh viên năm 2 |
| Phân bổ | 15 tiết lý thuyết · 30 tiết thực hành & thảo luận · 90 tiết tự học |
| Công cụ | R (RStudio, ggplot2) và Microsoft Power BI |
| Đánh giá | Bài tập nhóm 50% · Tiểu luận cá nhân 50% |

**Mô tả.** Học phần rèn kỹ năng trực quan hoá dữ liệu kinh tế bằng R và Power BI, đồng thời giới thiệu hệ thống thông tin địa lý (GIS), dữ liệu không gian và ảnh viễn thám.

**Nội dung chính theo đề cương**

1. R & trực quan hoá dữ liệu: cài đặt R/RStudio, xử lý dữ liệu cơ bản, biểu đồ với ggplot2, trực quan nâng cao.
2. GIS & bản đồ: dữ liệu không gian, bản đồ kinh tế, ứng dụng thực tế.
3. Power BI: Business Intelligence, kết nối và biến đổi dữ liệu, xây dựng dashboard, phân tích và báo cáo.

**Tài liệu theo đề cương**

- Bắt buộc: *Data Visualization with R* (Rob Kabacoff); *Data Visualisation with R* (Thomas Rahlf); *Learn Power BI* (Greg Deckler).
- Tham khảo: *ggplot2* (Hadley Wickham); *Mastering Power BI* (Deckler & Powell).

---

## Cấu trúc repo

```
.
├── 01. Microsoft Power BI basics/   Bộ học liệu Power BI nền tảng
│   ├── Bài tập trên lớp/            Đề và file mẫu bài tập trên lớp
│   ├── Dữ liệu thực hành/           Dữ liệu mẫu (Excel, DAX sample)
│   └── Tài liệu tham khảo/          Giáo trình, sách tham khảo (PDF)
├── Buoi_1/ … Buoi_7/                Thực hành Power BI theo buổi
├── Buoi_8/ , Buoi_9/                Thực hành vẽ đồ thị bằng R
├── PDF/                             Giáo trình và tài liệu đọc
└── readme.md
```

---

## Bộ học liệu Power BI nền tảng

Thư mục [`01. Microsoft Power BI basics`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/01.%20Microsoft%20Power%20BI%20basics)

| Nhóm | File |
|---|---|
| [`Bài tập trên lớp`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/01.%20Microsoft%20Power%20BI%20basics/B%C3%A0i%20t%E1%BA%ADp%20tr%C3%AAn%20l%E1%BB%9Bp) | [`Ex3.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/B%C3%A0i%20t%E1%BA%ADp%20tr%C3%AAn%20l%E1%BB%9Bp/Ex3.docx) (đề), [`Assignment 3.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/B%C3%A0i%20t%E1%BA%ADp%20tr%C3%AAn%20l%E1%BB%9Bp/Assignment%203.pbix), [`2015 Sales.xlsx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/B%C3%A0i%20t%E1%BA%ADp%20tr%C3%AAn%20l%E1%BB%9Bp/2015%20Sales.xlsx), logo và ảnh nền dùng cho báo cáo |
| [`Dữ liệu thực hành`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/01.%20Microsoft%20Power%20BI%20basics/D%E1%BB%AF%20li%E1%BB%87u%20th%E1%BB%B1c%20h%C3%A0nh) | [`1 DAX Sample Data.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/D%E1%BB%AF%20li%E1%BB%87u%20th%E1%BB%B1c%20h%C3%A0nh/1%20DAX%20Sample%20Data.pbix), [`Budgets and Forecasts.xlsx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/D%E1%BB%AF%20li%E1%BB%87u%20th%E1%BB%B1c%20h%C3%A0nh/Budgets%20and%20Forecasts.xlsx), [`Hours.xlsx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/D%E1%BB%AF%20li%E1%BB%87u%20th%E1%BB%B1c%20h%C3%A0nh/Hours.xlsx), [`Internet Sales.xlsx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/D%E1%BB%AF%20li%E1%BB%87u%20th%E1%BB%B1c%20h%C3%A0nh/Internet%20Sales.xlsx), [`People and Tasks.xlsx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/01.%20Microsoft%20Power%20BI%20basics/D%E1%BB%AF%20li%E1%BB%87u%20th%E1%BB%B1c%20h%C3%A0nh/People%20and%20Tasks.xlsx) |
| [`Tài liệu tham khảo`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/01.%20Microsoft%20Power%20BI%20basics/T%C3%A0i%20li%E1%BB%87u%20tham%20kh%E1%BA%A3o) | Giáo trình *Khám phá Power BI*, tài liệu `4.pdf` và `4.1.pdf`, hai sách *Storytelling with Data* của Cole Nussbaumer Knaflic |

---

## Nội dung từng buổi

Mô tả dưới đây dựa trên file có trong từng thư mục.

### [`Buổi 1`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_1) · Power BI
- [`buoi1.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_1/buoi1.pbix): file thực hành trên lớp (kèm bản nén `buoi1.rar`).
- [`ex3_QuachThanhLong.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_1/ex3_QuachThanhLong.pbix): bài Ex3 đã làm.

### [`Buổi 2`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_2) · Power BI
- [`Buoi_2.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_2/Buoi_2.pbix): file thực hành trên lớp.
- [`baitap2_powerBI.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_2/baitap2_powerBI.pbix): bài tập 2 (kèm bản `.zip`).

### [`Buổi 3`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_3) · Power BI, ghép dữ liệu nhiều nguồn
- Đề [`Ex14.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_3/Ex14.docx).
- Dữ liệu đơn hàng theo khu vực: `Orders_Central.csv`, `Orders_East.xlsx`, `Orders_West.csv`, `orders_south_2015.csv` … `orders_south_2018.csv`, cùng `Returns.xlsx` và `Budgets and Forecasts.xlsx`.
- Bài làm [`baitap3_powerBI.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_3/baitap3_powerBI.pbix).

### [`Buổi 4`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_4) · Bài tập cá nhân 3
- Hướng dẫn [`Cách làm bài tập.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_4/C%C3%A1ch%20l%C3%A0m%20b%C3%A0i%20t%E1%BA%ADp.docx) và đề [`Ex14.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_4/Ex14.docx).
- Bộ dữ liệu đơn hàng giống Buổi 3.
- Bài nộp [`BTCN_3-QuachThanhLong.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_4/BTCN_3-QuachThanhLong.pbix) (kèm bản `.zip`).

### [`Buổi 5`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_5) · DAX
- [`1 DAX Sample Data.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_5/1%20DAX%20Sample%20Data.pbix): dữ liệu mẫu DAX.
- [`Thuchanh22-4.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_5/Thuchanh22-4.pbix): file thực hành trên lớp (khoảng 28 MB).

### [`Buổi 6`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_6) · Bài tập cá nhân 4
- Đề [`Ex13.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_6/Ex13.docx) và hướng dẫn [`Cách làm bài bài tập cá nhân 4.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_6/C%C3%A1ch%20l%C3%A0m%20b%C3%A0i%20b%C3%A0i%20t%E1%BA%ADp%20c%C3%A1%20nh%C3%A2n%204.docx).
- Dữ liệu [`AdventureWorks-Sales.xlsx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_6/AdventureWorks-Sales.xlsx), logo UEH dùng trong báo cáo.
- Bài làm [`BaiTapCaNhan.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_6/BaiTapCaNhan.pbix) và [`BaiTapCaNhan4.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_6/BaiTapCaNhan4.pbix) (kèm bản `.zip`).

### [`Buổi 7`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_7) · Bài tập cá nhân Power BI
- Đề [`Bai tap ca nhan Power BI - yeu cau.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_7/Bai%20tap%20ca%20nhan%20-%20Power%20BI/Bai%20tap%20ca%20nhan%20-%20Power%20BI/Bai%20tap%20ca%20nhan%20Power%20BI%20-%20yeu%20cau.docx).
- Dữ liệu điểm và thông tin sinh viên mẫu *CoolSchool University* (6 file Excel) trong thư mục [`Bai tap ca nhan - Power BI`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_7/Bai%20tap%20ca%20nhan%20-%20Power%20BI/Bai%20tap%20ca%20nhan%20-%20Power%20BI).
- Bài làm [`BaiTapCaNhan.pbix`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_7/BaiTapCaNhan.pbix) (kèm bản `.rar`).

### [`Buổi 8`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_8) · R, đồ thị đường
- Đề [`Bai tap ve do thi duong.docx`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_8/Bai%20tap%20ve%20do%20thi%20duong.docx) và ảnh minh hoạ `image.png`.
- Script [`r-ex06-s.R`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_8/r-ex06-s.R): vẽ đồ thị đường bằng R base graphics (`plot`, `lines`, `points`, `par`) trên bộ dữ liệu `trees` (đường kính, chiều cao, thể tích cây black cherry).

### [`Buổi 9`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/Buoi_9) · R, ggplot2
- Script [`Baitap.R`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_9/Baitap.R): các câu bài tập dùng `ggplot2`, `ggpubr`, `dplyr`. Có biểu đồ phân tán trên dữ liệu `airquality` và biểu đồ cột nhóm có thanh sai số đọc từ [`bar1.rds`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/Buoi_9/bar1.rds).
- `.RData`, `.Rhistory`: phiên làm việc RStudio.

---

## Thư mục PDF

Thư mục [`PDF`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/tree/main/PDF)

| Tài liệu | Ghi chú |
|---|---|
| [`10 GiaoTrinh_KhamPha_Power BI (1).pdf`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/PDF/10%20GiaoTrinh_KhamPha_Power%20BI%20%281%29.pdf) | Giáo trình Power BI (~73 MB) |
| [`[Reading]-PowerBI.pdf`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/PDF/%5BReading%5D-PowerBI.pdf) | Tài liệu đọc Power BI |
| [`Cole Nussbaumer Knaflic - Storytelling with Data Viet V2.pdf`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/PDF/Cole%20Nussbaumer%20Knaflic%20-%20Storytelling%20with%20Data%20Viet%20V2.pdf) | *Storytelling with Data*, bản tiếng Việt |
| [`Storytelling with data Let_s Practice - Vi V2.pdf`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/PDF/Storytelling%20with%20data%20Let_s%20Practice%20-%20Vi%20V2.pdf) | *Storytelling with Data: Let's Practice!*, bản tiếng Việt |
| [`Superstore.csv`](https://github.com/StephenSouth13/Truc_Quan_Hoa-He_Thong_Thong_Tin_Dia_Ly/blob/main/PDF/Superstore.csv) | Dữ liệu mẫu Superstore |

Một số PDF lớn hơn giới hạn xem trước của GitHub. Nên tải về để đọc.

---

## Cách sử dụng

- **File `.pbix`**: mở bằng [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows). Nếu báo lỗi đường dẫn dữ liệu, vào *Transform data → Data source settings* và trỏ lại tới file Excel/CSV cùng thư mục.
- **Script `.R`**: mở bằng RStudio và cài gói trước khi chạy:
  ```r
  install.packages(c("ggplot2", "ggpubr", "dplyr"))
  ```
  Đặt *working directory* là thư mục của buổi (`Session → Set Working Directory → To Source File Location`) để đọc được `bar1.rds`.

---

## Ghi chú

- Giáo trình và sách tham khảo trong repo thuộc bản quyền của tác giả và nhà xuất bản, chỉ lưu để học cá nhân.
- Bài làm và file Power BI là sản phẩm học tập của Quách Thành Long.
