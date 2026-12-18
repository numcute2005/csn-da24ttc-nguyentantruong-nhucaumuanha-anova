# Hướng dẫn cài đặt và chạy lại chương trình

## Thư mục này gồm

| Tập tin | Nội dung |
|---|---|
| `data/Du_Lieu_Khao_Sat_Don_Gian.xlsx` | Dữ liệu dạng đơn giản (10.000 dòng × 14 cột) |
| `data/Du_Lieu_Khao_Sat_Da_Xu_Ly.xlsx` | Dữ liệu đã xử lý, sheet "Dữ liệu chi tiết" – dùng để phân tích |
| `requirements.txt` | Danh sách thư viện Python cần cài |

Đây là dữ liệu thử tương ứng với toàn bộ kết quả đã trình bày trong báo cáo (thư mục `thesis/`).

## Cách 1 – Chạy trên Google Colab (khuyến nghị, không cần cài đặt)

1. Vào https://colab.research.google.com, chọn **File → Upload notebook**, tải lên `src/ANOVA_Nhieu_Yeu_To.ipynb`.
2. Chọn **Runtime → Run all** (Ctrl + F9).
3. Ở ô **Bước 0**, bấm **Choose Files** và chọn hai tập tin trong `setup/data/`.
4. Các ô còn lại tự chạy, in bảng, vẽ biểu đồ và sinh phần giải thích. Ô cuối tải về tập tin `Ket_Qua_ANOVA_Nhieu_Yeu_To.xlsx`.

## Cách 2 – Chạy trên máy tính cá nhân

Yêu cầu: Python 3.10 trở lên và Jupyter Notebook.

```bash
pip install -r setup/requirements.txt
pip install notebook
```

Chép hai tập tin trong `setup/data/` vào cùng thư mục với notebook (`src/`), sau đó:

```bash
cd src
jupyter notebook ANOVA_Nhieu_Yeu_To.ipynb
```

Chọn **Run → Run All Cells**. Khi hai tập tin dữ liệu đã nằm cạnh notebook, ô Bước 0 sẽ bỏ qua bước tải lên.
