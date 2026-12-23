BiModalDDoSNet: Nâng cấp khâu phát hiện lưu lượng tấn công DDoS cho chiến dịch Traceback

Đồ án cuối kỳ môn An toàn & Bảo mật Hệ thống thông tin — Trường Đại học Tài nguyên và Môi trường TP.HCM (Khoa Công nghệ Thông tin).
• Sinh viên thực hiện: Trương Văn Quốc Phong (1150080153) — Lớp 11_ĐH_CNPM2
• Giảng viên hướng dẫn: ThS. Phạm Trọng Huynh
• Nghiên cứu gốc tham chiếu: Collier, B., & Clayton, R. (2025). Peer(ing) pressure: A cybersecurity intervention at global scale in the internet infrastructure. Journal of Cybersecurity, 11(1), tyaf005.

1. Cấu trúc repository

Hiển thị mã
Tải biểu đồ xuống dưới dạng SVG (Đồ hoạ vectơ có thể mở rộng)

2. Tóm tắt kết quả thực nghiệm (khóa ngưỡng τ* từ Validation)

Mô hình hai nhánh BiModalDDoSNet (Conv1D song song với BiLSTM + Attention) được đối chứng với 7 mô hình nền (BiLSTM, CNN_BiLSTM, CNN1D, DWConv_BiGRU, Transformer, TransformerLite, BiGRU), chia cụm GroupShuffleSplit (70% Train / 10% Validation / 20% Test) và kiểm định bằng Bootstrap ghép cặp 2.000 lần cùng kiểm định McNemar:
• CIC-DDoS2019: VAL_ACC* = 0.9856 | TEST_ACC = 0.9840 | AUROC = 0.9986 | AUPRC = 0.9988 | τ* = 0.4800 | 566.145 tham số
• CICIoT2023: VAL_ACC* = 0.9888 | TEST_ACC = 0.9874 | AUROC = 0.9983 | AUPRC = 0.9987 | τ* = 0.10 | 23.746 tham số

3. Hướng dẫn chạy lại trên Google Colab

1. Tải hai bộ dữ liệu từ Kaggle (CIC-DDoS2019 và CICIoT2023), đưa vào Google Drive tại hai thư mục MyDrive/dataset-kaggle-1 và MyDrive/dataset-kaggle-2.
2. Mở tệp BiModalDDoSNet_Traceback_DDoS.ipynb trên Google Colab và chọn Runtime -> Change runtime type -> T4 GPU.
3. Cấp quyền gắn kết Google Drive khi được hỏi, sau đó chạy lần lượt các ô mã nguồn từ trên xuống dưới. Bảng .csv và các biểu đồ .png sẽ tự động lưu vào MyDrive.
