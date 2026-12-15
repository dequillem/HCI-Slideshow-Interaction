# HGISS — Điều khiển slide bằng cử chỉ tay
*Hand-Gesture Interaction Slideshow System — hệ thống tương tác không chạm dựa trên cử chỉ.*

## Chạy thử trong 5 phút

**Cần có:** Thiết bị có webcam, Python **3.10 – 3.12** và slide trình chiếu.

```powershell
# 1. Lấy mã nguồn
git clone https://github.com/dequillem/HCI-Slideshow-Interaction.git
cd HCI-Slideshow-Interaction

# 2. Tạo môi trường ảo và cài thư viện
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

# 3. Mở giao diện điều khiển
python -m src ui
```

> Nếu PowerShell chặn `Activate.ps1`: chạy `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` một lần, hoặc gọi thẳng `.\.venv\Scripts\python.exe -m src ui`.
> macOS / Linux: `python3 -m venv .venv && source .venv/bin/activate`, các lệnh còn lại giống hệt.

### Các cách chạy khác

```powershell
python -m src ui --maximized                  # giao diện, mở phóng to
python -m src ui --policy adaptive            # chọn bộ lọc lệnh ngay từ đầu
python -m src live                            # không giao diện: webcam + in lệnh ra terminal (dry-run)
python -m src live --send-keys --policy fixed # không giao diện, gửi phím thật
python -m src probe                           # đo số liệu bàn tay để chỉnh ngưỡng
python -m src replay sessions\<file>.jsonl    # chạy lại một phiên đã ghi để so sánh các bộ lọc
```

### Dùng lần đầu

1. Cửa sổ HGISS mở ra ở chế độ **Tập** (chỉ hiện lệnh nhận được, không bấm phím nào). Bấm **Bắt đầu nhận cử chỉ** (phím `S`).
2. Đứng cách camera một khoảng vừa phải, giơ một tay vào khung hình. Một ô trạng thái nhỏ hiện ở góc phải màn hình cho biết hệ thống đang chờ, đang giữ hay đã nhận lệnh. Bật **Camera** (phím `C`) nếu muốn xem hình webcam và các điểm bàn tay.
3. Thử các cử chỉ trong bảng bên dưới. Mở **Hướng dẫn** (phím `I`) để xem ảnh minh họa từng cử chỉ.
4. Khi đã quen, chuyển sang **Gửi phím thật** (phím `M`), mở PowerPoint ở chế độ trình chiếu (`F5`) rồi **bấm vào cửa sổ PowerPoint**. Phím luôn được gửi vào cửa sổ đang được chọn, không phải cửa sổ camera hay cửa sổ HGISS.
5. Bấm **Dừng** (phím `S`) để kết thúc. Cửa sổ camera cũng thoát bằng phím `Q`.


## Cử chỉ và lệnh

| Cử chỉ | Lệnh | Cách làm |
|---|---|---|
| Vuốt phải | Slide tiếp theo | Mở bàn tay, đưa nhanh từ phải sang trái rồi dừng. |
| Vuốt trái | Slide trước | Mở bàn tay, đưa nhanh từ trái sang phải rồi dừng. |
| Like | Vào trình chiếu | Nắm tay, ngón cái chĩa lên, giữ yên khoảng 0,6 giây |
| Dislike | Thoát trình chiếu | Nắm tay, ngón cái chĩa xuống, giữ yên khoảng 0,6 giây |

Phím thực sự gửi cho từng lệnh nằm ở mục `keymap` trong `config.yaml` (ví dụ `next: right`, `previous: left`, `exit_show: esc`; có thể đổi sang `page_down`, `n`, `alt+p`...). Lệnh nào muốn tắt hẳn thì thêm vào `disabled_commands`.

### Phím tắt trong giao diện

| Phím | Tác dụng |
|---|---|
| `S` | Bắt đầu / dừng nhận cử chỉ |
| `M` | Chuyển Tập ⇄ Gửi phím thật |
| `P` | Đổi bộ lọc lệnh (chỉ khi chưa chạy) |
| `C` | Bật / tắt cửa sổ camera |
| `I` | Hiện / ẩn phần hướng dẫn |

Ô trạng thái nổi: kéo để dời, chuột phải để dừng hoặc đổi chế độ.

### Bộ lọc lệnh (Intent Gate policy)

Giữa "nhận ra cử chỉ" và "gửi phím" có một lớp lọc để tay vô tình đưa qua không bị tính là lệnh. Có thể đổi trong giao diện (phím `P`) hoặc bằng `--policy` / `policy:` trong `config.yaml`:

| Nhãn | `policy` | Cách hoạt động |
|---|---|---|
| Mặc định | `swipe` | Cấu hình demo: vuốt được nhận ngay (giữ rất ngắn), vẫn có ngưỡng tin cậy và thời gian nghỉ |
| C1 | `fixed` | Nhận lệnh khi độ tin cậy đạt ngưỡng và cử chỉ được giữ đủ lâu. Ngưỡng và thời gian giữ không đổi. |
| C2 | `adaptive` | Như C1, nhưng ngưỡng tự tăng khi cử chỉ mơ hồ (hai lựa chọn sát nhau, nhãn chưa ổn định). |
| C3 | `abstain` | Như C1, nhưng khi còn nghi ngờ (chưa đủ chắc, vừa thấy chiều ngược) thì quan sát thêm, vẫn không rõ thì từ chối |
| C4 | `combined` | Kết hợp C2 và C3: chặt nhất, ít nhận nhầm nhất, đổi lại dễ bỏ sót hơn |
| Không lọc | `naive` | Mốc so sánh: nhận mọi lệnh ngay (chỉ dùng qua dòng lệnh) |

Bộ lọc đang đặt trong `config.yaml` luôn xuất hiện trong danh sách chọn của giao diện.

## Cấu hình (`config.yaml`)

Mọi tham số thí nghiệm nằm trong một file; bản sao được ghi vào dòng đầu của mỗi file log phiên để tái hiện lại.
Các tham số chính:

| Tham số | Ý nghĩa |
|---|---|
| `policy` | Bộ lọc lệnh (bảng trên) |
| `recognizer` | hybrid (GRU vuốt + luật tư thế) / gru / rule (chỉ tư thế tĩnh, không chuyển slide được) |
| `preview_width`, `preview_topmost` | Cỡ cửa sổ camera, và có luôn nổi trên cùng hay không |
| `dry_run` | `true`: chỉ ghi lệnh định gửi, không gửi phím |
| `conf`, `hold_ms`, `command_hold_ms` | Ngưỡng tin cậy; thời gian giữ cử chỉ (chung và riêng từng lệnh) |
| `cooldown_ms` | Nghỉ sau mỗi lệnh để một cử chỉ không kích hoạt hai lần |
| `disabled_commands` | Danh sách lệnh bị tắt |
| `keymap` | Lệnh → phím gửi vào PowerPoint (`right`, `left`, `esc`, `alt+p`...) |
| `log_dir` | Thư mục ghi log phiên (`sessions/`) |


## Hệ thống hoạt động thế nào

Webcam → OpenCV thu khung hình → MediaPipe Hands trích landmark → chuẩn hóa tọa độ và tính đặc trưng → nhận diện cử chỉ → Intent Gate xử lý Midas Touch → thực thi lệnh bằng pynput → phản hồi trực quan → ghi nhật ký.

`Pipeline` (`src/pipeline.py`) là nơi duy nhất nối các khối. Chế độ chạy trực tiếp và chế độ `replay` dùng chung lớp này, chỉ khác nguồn dữ liệu, nên số liệu đánh giá và hành vi thật luôn khớp nhau.

**Intent Gate** là máy trạng thái


| Trạng thái / khối quyết định | Vai trò trong pipeline |
|---|---|
| **IDLE** — Chờ | Không thực thi cử chỉ thông thường; chờ trạng thái sẵn sàng hoặc tín hiệu kích hoạt theo thiết kế. |
| **ARMED** — Sẵn sàng | Hệ thống tiếp nhận chuỗi cử chỉ để kiểm tra. Nếu hết thời gian chờ hoặc người dùng hủy, quay về IDLE. |
| **COMMAND** — Giữ yên | Nhận dạng cử chỉ, tính độ tin cậy/độ mơ hồ và chạy chính sách đang được thử nghiệm. |
| **UNCERTAIN** — Chưa chắc | Không phát lệnh ngay; quan sát thêm trong thời gian giới hạn hoặc yêu cầu xác nhận. Nếu vẫn không rõ, từ chối an toàn. |
| **REJECT** — Từ chối | Đầu vào không phải lệnh hoặc không đủ bằng chứng sau thời gian chờ; không thực thi hành động. |
| **EXECUTE** — Nhận lệnh | Gửi sự kiện bàn phím/chuột đúng một lần, hiển thị phản hồi và ghi nhật ký. |
| **COOLDOWN** — Nghỉ | Đợi một khoảng thời gian trước khi về trạng thái IDLE |

Mỗi khung hình, gate trả về một trong `ACCEPT` (chỉ khi `EXECUTE`), `REJECT` hoặc `UNCERTAIN` (chỉ với các policy có `abstain`). Chỉ `ACCEPT` mới sinh phím.

### Cấu trúc thư mục

```
├── config.yaml              # toàn bộ tham số của cấu hình
├── config-experiment.yaml   # cấu hình thực nghiệm
├── requirements.txt         # thư viện chạy ứng dụng
├── requirements-ci.txt      # thư viện cho bộ test
├── models/                  # model
├── sessions/                # log các phiên chạy
├── src/
     ├── __main__.py          # điểm vào: ui | live | probe | replay
     ├── pipeline.py          # nối các khối
     ├── config.py            # dataclass + nạp từ config.yaml
     ├── live.py              # vòng lặp thời gian thực
     ├── datatypes.py         # hợp đồng dữ liệu giữa các khối
     ├── perception/          # camera, MediaPipe, đặc trưng, bộ nhận diện
     ├── decision/            # Intent Gate và các policy
     ├── actions/             # đổi lệnh thành phím
     ├── evaluation/          # ghi dữ liệu các phiên, replay, các thước đo
     ├── ui/                  # giao diện: control_panel, hướng dẫn, HUD, assets
└── tests/                   # bộ kiểm thử (pytest)
```


## Đánh giá và kiểm thử

**Ghi và chạy lại phiên.** Mỗi phiên chạy được ghi vào `sessions/<thời gian>.jsonl` (tắt bằng `--no-log`). `replay` chạy lại cùng dữ liệu qua nhiều bộ lọc để so sánh công bằng:

```powershell
python -m src replay sessions\<file>.jsonl --policies fixed,adaptive,abstain,combined
```

**Test.** Bộ test không cần webcam hay MediaPipe:

```powershell
python -m pip install -r requirements-ci.txt
python -m pytest -m "not hardware"           # có test giao diện: cần Windows có màn hình
python -m pytest -m "not gui and not hardware"   # bỏ test giao diện (Linux / máy chủ)
```

CI trên GitHub Actions chạy lint và test trên Ubuntu và Windows, yêu cầu độ phủ tối thiểu 85 %.

## Khắc phục sự cố

| Triệu chứng | Cách xử lý |
|---|---|
| `can't grab frame` / `Camera không trả khung hình nữa, dừng` | Đóng ứng dụng khác đang dùng camera (Zoom, Teams, trình duyệt), rút cắm lại webcam, thử `camera_index: 1`. |
| Nhận cử chỉ nhưng PowerPoint không đổi slide | Phải ở chế độ **Gửi phím thật**, PowerPoint phải là cửa sổ đang được chọn (bấm vào nó sau khi bấm Bắt đầu). |
| Nhận nhầm quá nhiều | Tăng `conf` hoặc `hold_ms`, hoặc chọn bộ lọc chặt hơn (C3, C4). |
| Bỏ sót cử chỉ | Giảm `conf` / `hold_ms`, chọn bộ lọc dễ hơn, đứng gần camera hơn, đủ sáng. Chạy `python -m src probe` để xem số liệu bàn tay thật. |
| `ModuleNotFoundError` (pynput, mediapipe, cv2...) | Chưa kích hoạt môi trường ảo hoặc chưa chạy `pip install -r requirements.txt`. |
| Không cài được `mediapipe==0.10.21` | Dùng Python 3.10 – 3.12; bản Python mới hơn chưa có gói cài sẵn. |


## Ghi chú

- `models/*.pkl` và `data/*.csv` nằm trong `.gitignore` để không đưa file lớn và dữ liệu camera lên Git.
- Chương trình chỉ đọc hình từ webcam để tính các điểm bàn tay; không lưu hình ảnh. Log phiên chỉ chứa tọa độ các điểm bàn tay và quyết định của hệ thống.
- Font Lato dùng theo giấy phép SIL Open Font License.
