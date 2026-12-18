# Phân tích mối tương quan giữa ngành nghề và nhu cầu mua nhà của người thu nhập thấp

Đồ án cơ sở ngành – Khoa Công nghệ Thông tin, Trường Kỹ thuật và Công nghệ, Trường Đại học Trà Vinh

| | |
|---|---|
| **Sinh viên** | Nguyễn Tấn Trường – MSSV 110124204 – Lớp DA24TTC |
| **Email** | truongtvltv7@gmail.com |
| **Điện thoại** | 0896400596 |
| **GVHD** | ThS. Phan Thị Phương Nam |
| **Phương pháp** | Phân tích phương sai (ANOVA) nhiều yếu tố |
| **Công cụ** | Python, Google Colab (pandas, SciPy, statsmodels, Matplotlib, seaborn) |

## Câu hỏi nghiên cứu

Khi đã tính đến các đặc điểm khác của người lao động, **ngành nghề có ảnh hưởng đến nhu cầu mua nhà của người thu nhập thấp hay không?**

Đồ án dựa trên 3 yếu tố:

- **Thu nhập thấp:** thu nhập ≤ trung vị của mẫu (72.943 USD/năm).
- **Đang thuê nhà:** người chưa có nhà riêng được xem là có nhu cầu mua nhà (Thuê nhà = 1, Sở hữu = 0).
- **Nghề nghiệp:** Công nghệ, Giáo dục, Tài chính, Y tế, Khác.

## Cấu trúc thư mục

```
├── progress-report/      Báo cáo tiến độ
├── setup/                Hướng dẫn cài đặt, requirements.txt
│   └── data/             Dữ liệu thử tương ứng với kết quả trong báo cáo
├── src/                  Mã nguồn: notebook ANOVA nhiều yếu tố
│   └── output/hinh_anh/  Biểu đồ kết quả do notebook vẽ
└── thesis/               Tài liệu đồ án
    ├── doc/              Báo cáo dạng Word (.docx)
    ├── pdf/              Báo cáo dạng PDF
    ├── abs/              Slide thuyết trình (.pptx) và kịch bản thuyết trình
    └── refs/             Danh mục tài liệu tham khảo
```

## Cách chạy nhanh

1. Mở `src/ANOVA_Nhieu_Yeu_To.ipynb` trên [Google Colab](https://colab.research.google.com/).
2. Chọn **Runtime → Run all** (Ctrl + F9).
3. Ở ô **Bước 0**, bấm **Choose Files** và chọn hai tập tin trong `setup/data/`.

Hướng dẫn chi tiết (kể cả chạy trên máy cá nhân): xem [`setup/HUONG_DAN_CAI_DAT.md`](setup/HUONG_DAN_CAI_DAT.md).

## Quy trình phân tích

| Bước | Nội dung |
|:--:|---|
| 1 | Đọc và đối chiếu hai tệp dữ liệu |
| 2 | Làm sạch dữ liệu |
| 3 | Xác định 3 yếu tố: thu nhập thấp, thuê nhà, nghề nghiệp |
| 4 | Thống kê mô tả tỷ lệ thuê nhà theo ngành (KTC 95% Wilson) |
| 5 | Kiểm tra giả định ANOVA (xấp xỉ chuẩn, Hartley F_max) |
| 6 | ANOVA nhiều yếu tố trong nhóm thu nhập thấp (SS loại III) |
| 7 | ANOVA ba yếu tố có tương tác: Nghề nghiệp × Nhóm thu nhập × Khu vực sinh sống |
| 8 | Tổng kết và xuất kết quả ra Excel |

## Kết quả chính

- 5.000 người thu nhập thấp, trong đó 1.600 người (32,0%) đang thuê nhà; tỷ lệ thuê giữa các ngành chỉ từ 30,5% đến 35,1%.
- **ANOVA nhiều yếu tố:** sau khi kiểm soát khu vực, hôn nhân, nhóm tuổi, học vấn, hình thức làm việc và giới tính, ngành nghề **không có ảnh hưởng có ý nghĩa** (F(4; 4982) = 1,462; p = 0,211; η²p = 0,12%). Trình độ học vấn và khu vực sinh sống có ý nghĩa.
- **ANOVA ba yếu tố:** ngành nghề chỉ tạo khác biệt ở nhóm thu nhập cao (p = 0,002), không ở nhóm thu nhập thấp (p = 0,875).
- **Hàm ý:** chính sách nhà ở xã hội cho người thu nhập thấp nên dựa vào thu nhập, tình trạng chưa có nhà và hoàn cảnh cụ thể, thay vì ưu tiên theo ngành nghề.

![Tổng hợp p-value](src/output/hinh_anh/09_tong_hop_p_value.png)

## Nguồn dữ liệu

Stealth Technologies, *Regression Dataset for Household Income Analysis*, Kaggle:
<https://www.kaggle.com/datasets/stealthtechnologies/regression-dataset-for-household-income-analysis>

Đây là dữ liệu mô phỏng (synthetic), đã được Việt hóa tên biến và giá trị. Kết quả cần được kiểm chứng thêm trên dữ liệu khảo sát thực tế.
