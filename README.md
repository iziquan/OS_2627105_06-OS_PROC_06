# Mô phỏng Process State, PCB và Context Switch (`OS_PROC_06`)

Ứng dụng Desktop bằng **Python** mô phỏng vòng đời tiến trình (**5 trạng thái**: `NEW`, `READY`, `RUNNING`, `WAITING`, `TERMINATED`), cấu trúc **PCB (Process Control Block)**, hoạt động của **Ready / Waiting Queue** và quá trình **Save / Restore ngữ cảnh CPU** khi **Context Switch** trên **1 CPU đơn nhân** theo thuật toán **Round Robin (RR)**.

---

## 1. Cấu trúc cây thư mục

```text
OS_2627105_06-OS_PROC_06/
├── main.py                      # Điểm khởi chạy chính của ứng dụng (mở GUI hoặc chạy CLI)
├── README.md                    # Tài liệu tổng quan, cấu trúc dự án, định dạng CSV & cách chạy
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

---

## 2. Định dạng dữ liệu CSV

### 2.1. File CSV Input (`input/*.csv`)
- **Dòng cấu hình tùy chọn ở đầu file** *(bắt đầu bằng `#`)*: `# time_quantum=2, cs_overhead=1`  
  *(Nếu không ghi dòng này, chương trình dùng mặc định `time_quantum=2`, `cs_overhead=1`; người dùng vẫn có thể chỉnh lại trên giao diện GUI).*
- **Bảng dữ liệu gồm 3 cột:** `pid,arrival_time,burst_sequence`
  - `pid`: Mã tiến trình duy nhất (`P1`, `P2`, ...).
  - `arrival_time`: Thời điểm xuất hiện (số nguyên `>= 0`).
  - `burst_sequence`: Chuỗi các đợt `CPU` và `IO` xen kẽ nối bằng `;`, bắt đầu và kết thúc bằng `CPU`, thời lượng mỗi đợt `>= 1` (ví dụ: `CPU:3;IO:2;CPU:1`).

Ví dụ (`input/01_basic.csv`):
```csv
# time_quantum=2, cs_overhead=1
pid,arrival_time,burst_sequence
P1,0,CPU:3;IO:2;CPU:1
P2,1,CPU:3
P3,2,CPU:2
```

### 2.2. File CSV Output (`output/`)
Chương trình xuất ra **2 file CSV** từ kết quả mô phỏng:
1. **`*_trace.csv` *(Nhật ký từng tick)*:** Ghi lại chi tiết theo từng nhịp thời gian (`tick`, `events`, `cpu_status`, `cpu_context`, `ready_queue`, `waiting_queue`, `saved_context`, `restored_context`, `pcb_states`) để truy vết quá trình chuyển trạng thái và Save/Restore.
2. **`*_summary.csv` *(Bảng tổng kết)*:** Ghi dòng chỉ số toàn hệ thống ở đầu file (`total_ticks`, `context_switch_count`, `cpu_utilization`, `cs_overhead_ratio`, `throughput`, ...) và bảng thời gian của từng tiến trình (`arrival_time`, `first_run_time`, `completion_time`, `waiting_time`, `turnaround_time`, `response_time`).

---

## 3. Cách chạy chương trình

Yêu cầu **Python 3.10+** trên Windows/macOS/Linux:

```bash
# Mở giao diện Desktop (GUI)
python main.py

# Hoặc chạy chế độ dòng lệnh (CLI) với file CSV đầu vào
python main.py --cli input/01_basic.csv
```
