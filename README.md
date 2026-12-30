# Mô phỏng Process State, PCB và Context Switch (`OS_PROC_06`)

Ứng dụng Desktop bằng **Python** mô phỏng vòng đời tiến trình (**5 trạng thái**: `NEW`, `READY`, `RUNNING`, `WAITING`, `TERMINATED`), cấu trúc **PCB (Process Control Block)**, hoạt động của **Ready / Waiting Queue** và quá trình **Save / Restore ngữ cảnh CPU** khi **Context Switch** trên **1 CPU đơn nhân** theo thuật toán **Round Robin (RR)**.

---

## 1. Cấu trúc cây thư mục

```text
OS_2627105_06-OS_PROC_06/
├── main.py                      # Điểm khởi chạy chính của ứng dụng
├── README.md                    # Tài liệu mô tả cấu trúc dự án
├── .gitignore                   # Cấu hình loại trừ file tạm/cache khi dùng Git
│
├── src/                         # Mã nguồn chính (tách 3 tầng độc lập)
│   ├── core/                    # Thuật toán lõi mô phỏng (PCB, CPU, Round Robin, Context Switch)
│   ├── csv_io/                  # Đọc/kiểm tra hợp lệ CSV đầu vào và xuất CSV kết quả
│   └── gui/                     # Giao diện Desktop hiển thị Gantt, Queue, bảng PCB & Save/Restore
│
├── input/                       # Các file CSV đầu vào mẫu dùng để chạy & kiểm thử
│   ├── 01_basic.csv             # Kịch bản chuẩn (3 tiến trình, khớp bảng chạy tay đối chiếu)
│   ├── 02_tie.csv               # Kịch bản trùng sự kiện cùng 1 tick (kiểm tra quy tắc Tie-breaking)
│   ├── 03_edge_idle.csv         # Kịch bản biên hợp lệ (1 tiến trình duy nhất, có khoảng CPU IDLE)
│   ├── 04_stress.csv            # Kịch bản nhiều tiến trình để so sánh khi đổi Q, CS & đo tải
│   └── invalid/                 # Các file CSV sai định dạng để kiểm thử bắt lỗi không crash
│       └── 01_invalid_burst.csv
│
├── output/                      # Thư mục chứa file kết quả xuất ra (trace.csv & summary.csv)
├── tests/                       # Unit test cho Parser, Core Engine và script đo hiệu năng
└── report/                      # Tài liệu phân tích mô hình, pseudocode, bảng test & báo cáo
```
