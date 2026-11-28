# 👻 House-Gost — Hệ Thống Điều Khiển Nhà Ma STM32 (v2)

Hệ thống điều khiển tự động đa bo mạch cho phòng **Nhà Ma (Haunted House)** phát triển trên nền tảng **STM32F103C8T6 (Blue Pill)** bằng **PlatformIO (Arduino Framework)**, nạp firmware qua **ST-Link V2**.

Phiên bản **v2** tổng hợp hoàn chỉnh toàn bộ mã nguồn làm việc mới nhất (đồng bộ **V11.0**), **18 phiên bản firmware biên dịch sẵn (`.bin`)** cho 2 chế độ thời gian (chạy thực tế / test nhanh), bộ công cụ **kiểm tra sống/chết & test toàn bộ chân GPIO STM32**, kịch bản khôi phục khi cúp điện qua Flash nội và bảng kê vật tư/linh kiện.

---

## 1. Kiến trúc hệ thống (3 bo STM32F103C8T6)

```mermaid
flowchart LR
    subgraph RELAY["Bo 1: STM32_RELAY"]
        R_MCU["STM32F103C8T6"]
        PCF["PCF8575 I2C (PB12/PB13)<br/>15 Relay Output P0..P14<br/>3 RF433 Input P15..P17"]
        R_IN["Nút/Cảm biến kích âm:<br/>PA6, PA5, PA4 dự phòng"]
        R_FLASH["Flash Page 63<br/>Checkpoint cúp điện"]
        R_MCU --- PCF
        R_MCU --- R_IN
        R_MCU --- R_FLASH
    end

    subgraph SOUND["Bo 2: STM32_SOUND"]
        S_MCU["STM32F103C8T6"]
        S_REL["7 Relay Âm thanh Active-HIGH<br/>PA0..PA6"]
        S_IN["Nút bấm & RF433 R1:<br/>PB0, PB1, PB5, PB6, PB7, PB8, PB9"]
        S_FLASH["Flash Page 63<br/>Checkpoint cúp điện"]
        S_MCU --- S_REL
        S_MCU --- S_IN
        S_MCU --- S_FLASH
    end

    subgraph JUMP["Bo 3: STM32_JUMPSCARE"]
        J_MCU["STM32F103C8T6"]
        J_IN["3 kênh kích LOW:<br/>PA1, PA2, PA3"]
        J_DF["DFPlayer Mini (UART3)<br/>PB10 TX / PB11 RX"]
        J_LED["3 LED báo bài:<br/>PA7, PA6, PB4"]
        J_MCU --- J_IN
        J_MCU --- J_DF
        J_MCU --- J_LED
    end

    R_MCU <-->|"UART 9600 baud (8-N-1)<br/>PA2/PA3 ↔ PB13/PB12 + GND chung"| S_MCU
```

### Tóm tắt nhiệm vụ từng phân hệ

| Phân hệ | Vi điều khiển | Nhiệm vụ chính | Tài liệu chi tiết |
| :--- | :---: | :--- | :--- |
| **`STM32_RELAY`** | STM32F103C8 | Điều khiển 15 kênh rơ-le loa/đèn/cơ cấu qua module mở rộng I2C **`PCF8575`** (`P0`–`P14`), đọc 3 kênh remote RF433 (`R2`, `R3`, `R4`), nhận cảm biến/nút nhấn kích âm (`PA6`, `PA5`, nút dự phòng `PA4`), tự phục hồi lỗi UART Overrun (ORE) và lưu Checkpoint Flash nội. | [README_RELAY.md](JOB_2_HAUNTED_HOUSE/STM32_RELAY/README_RELAY.md) |
| **`STM32_SOUND`** | STM32F103C8 | Điều khiển 7 kênh rơ-le âm thanh Active-HIGH (`PA0`–`PA6`), cụm nút nhấn kịch bản & RF433 `R1` (`PB0`, `PB1`, `PB5`–`PB9`), nút kích âm `PB1` (V11.0) tắt `A0..A5` và chỉ bật `A6` (nhạc chiến thắng), nút `PB8` khôi phục sau cúp điện. | [README_SOUND.md](JOB_2_HAUNTED_HOUSE/STM32_SOUND/README_SOUND.md) |
| **`STM32_JUMPSCARE`** | STM32F103C8 | Bo phát âm thanh Jumpscare độc lập giao tiếp **DFPlayer Mini** qua Hardware UART3 (`PB10`/`PB11`, 9600 baud), kích bằng 3 chân mức LOW (`PA1`–`PA3`) tương ứng bài `0001`–`0003` kèm 3 LED báo trạng thái (`PA7`, `PA6`, `PB4`). | [FLOWCHART_JUMPSCARE.md](JOB_2_HAUNTED_HOUSE/STM32_JUMPSCARE/FLOWCHART_JUMPSCARE.md) |

---

## 2. Giao thức truyền thông UART đồng bộ (`STM32_RELAY` ↔ `STM32_SOUND`)

- **Thông số:** `9600 baud`, `8-N-1`. **Bắt buộc nối chung mass (`GND`)** giữa các bo mạch.
- **Đấu dây:** `STM32_RELAY PA2 (TX)` ➔ `STM32_SOUND PB13 (RX)` và `STM32_SOUND PB12 (TX)` ➔ `STM32_RELAY PA3 (RX)`.

| Mã lệnh | Chiều truyền | Ý nghĩa & Hành động chính |
| :---: | :---: | :--- |
| **`'S'`** | Sound ➔ Relay | Bắt đầu kịch bản ván chơi (nhấn `PB0`), bật nhạc nền `A0`, kích hoạt pha quan sát (`P0`, `P3`). |
| **`'D'`** | Relay ➔ Sound | Chuyển pha thoại trên gác: bật thêm `A1` theo thời gian cấu hình rồi tự tắt và phản hồi `'F'`. |
| **`'F'`** | Sound ➔ Relay | Kết thúc thoại `A1`, kích hoạt tiếp đèn/cơ cấu (`P3`, `P5`). |
| **`'G'`** | Relay ➔ Sound | Khi chân `PA6` kích âm (1 lần duy nhất): tắt `P5`, chốt mở vĩnh viễn Cửa từ 1 (`P6`), bật tiếng kẽo kẹt `A2`. |
| **`'H'`** | Sound ➔ Relay | Xác nhận kích chuỗi đèn tự động: sau 5s bật đèn bức tranh (`P7`), sau 50s bật đèn Rồng Phượng (`P10`) & `P3`. |
| **`'J'`** | Relay ➔ Sound | Kết thúc bộ gõ `P14` (45s + 10s chờ): tắt toàn bộ đèn, chỉ giữ `P2`, phát `A3` (60s) ➔ chờ 5s ➔ phát `A4` (30s). |
| **`'K'`** | Sound ➔ Relay | Chuyển pha nguyên khối (Atomic I2C): kích búp bê rơi (`P11`), bật đèn đỏ (`P13`) 10s ➔ tắt 20s ➔ bật lại `P3`. |
| **`'L'`** | Sound ➔ Relay | Kích từ nút `PB6`: bật `A5` trên bo Sound, xuất `PA7` HIGH và bật thêm `P3` trên bo Relay. |
| **`'V'`** | Sound ➔ Relay | Chế độ **Chiến Thắng (Toggle)** từ nút `PB7`/`PB1`: lần 1 bật nhạc thắng `A6` + đèn cuốn sổ `P12` (`P6` giữ mở); lần 2 reset về ban đầu. |
| **`'R'`** | Sound ➔ Relay | **Khôi phục khi cúp điện** (nhấn `PB8`): đọc Flash Page 63, mở lại chốt `P6` (nếu đã mở) và khôi phục đúng mốc dở dang. |
| **`'0'`** | Hai chiều | Dừng khẩn cấp / ngắt toàn bộ rơ-le. |

---

## 3. Các phiên bản Firmware & Chế độ thời gian

Hệ thống lưu trữ đầy đủ mã nguồn gốc tại `JOB_2_HAUNTED_HOUSE/VERSIONS/` và file nhị phân biên dịch sẵn tại `BIN_CODE/` cho **18 phiên bản** (từ `V1_CHUAN` đến `V11_0`), hỗ trợ 2 chế độ biên dịch qua cờ `-DCHE_DO_THOI_GIAN`:

- **Chế độ 1 — Giờ Mới / Đúng Giờ (`-DCHE_DO_THOI_GIAN=1`, chạy thực tế):** Relay chuyển pha sau **3 phút (180s)** từ lệnh `'S'`; Sound phát thoại `A1` **3 phút 43 giây (223s)** sau lệnh `'D'`.
- **Chế độ 2 — Giờ Cũ / Test Nhanh (`-DCHE_DO_THOI_GIAN=2`, rút ngắn để kiểm thử):** Relay chuyển pha sau **10 giây**; Sound phát thoại `A1` **15 giây**.

### Các mốc nâng cấp nổi bật

| Phiên bản | Thư mục / Tài liệu | Cải tiến chính |
| :--- | :--- | :--- |
| **V1.0 – V6.6** | `V1_CHUAN` → `V6_6_TICH_HOP_UART_SOUND_JUMPSCARE` | Nền tảng chuẩn 2 bo Relay/Sound, thêm reset `PB0` (V2), tinh chỉnh kịch bản & bộ gõ `P14`, tích hợp bo Jumpscare (V6.6). |
| **V7.0** | [README_V7_0.md](JOB_2_HAUNTED_HOUSE/README_V7_0.md) | Khắc phục triệt để lỗi treo lệnh UART (tự xóa cờ `USART2` ORE/NE/FE/PE), bỏ trùng lệnh `'P'`, nâng bộ lọc nhiễu RF433 lên 12 mẫu (240ms), chuyển sang Non-blocking FSM 100%. |
| **V8.0** | [README_V8_0.md](JOB_2_HAUNTED_HOUSE/README_V8_0.md) | Nâng cấp bộ gõ `P14` từ nhấp nháy ngẫu nhiên sang **kích ON liên tục 45 giây**, sau đó chờ 10s rồi tắt đèn, bật `P2` và gửi `'J'`. |
| **V9.0** | [README_V9_0.md](JOB_2_HAUNTED_HOUSE/README_V9_0.md) | Chuyển đầu vào `PA5` từ cảm biến NPN 5V sang **nút nhấn cơ kích âm GND (`INPUT_PULLUP`)**, lọc chống dội 50ms và khóa chốt vĩnh viễn 1 lần (One-shot Lock). |
| **V10.0** | [README_V10_0.md](JOB_2_HAUNTED_HOUSE/README_V10_0.md) | Bổ sung **nút nhấn dự phòng `PA4`** chạy song song (OR Logic) với `PA5` cho bộ gõ `P14` (Dual Hardware Trigger). |
| **V11.0 (Mới nhất)** | [README_V11_0.md](JOB_2_HAUNTED_HOUSE/README_V11_0.md) | Bổ sung chân **`PB1` (B1)** trên `STM32_SOUND` kích âm GND (lọc nhiễu 150ms, bảo vệ khởi động 3s): tắt sạch `A0..A5`, chỉ bật `A6` (nhạc chiến thắng) và đồng bộ lệnh `'V'` sang bo Relay (Toggle an toàn). |

---

## 4. Cấu trúc thư mục

```text
House-Gost/
├── JOB_2_HAUNTED_HOUSE/
│   ├── STM32_RELAY/               # Mã nguồn làm việc hiện tại của bo Relay + README_RELAY.md
│   ├── STM32_SOUND/               # Mã nguồn làm việc hiện tại của bo Sound + README_SOUND.md
│   ├── STM32_JUMPSCARE/           # Mã nguồn làm việc hiện tại của bo Jumpscare + Flowchart
│   ├── TEST_STM32/                # 7 firmware test: Chip Alive, All Pins, Cảm biến, UART, Upload...
│   ├── VERSIONS/                  # Mã nguồn lưu trữ & file .bin của 18 phiên bản (V1..V11)
│   ├── README_V7_0.md .. V11_0.md # Tài liệu chi tiết thay đổi theo từng phiên bản
│   └── SƠ ĐỒ TỦ ĐIỆN.drawio       # Sơ đồ đấu nối tủ điện (Diagrams.net / Draw.io)
├── BIN_CODE/                      # Toàn bộ file .bin đã biên dịch sẵn theo từng version + TEST/
├── backup/                        # Bản sao lưu tham chiếu
├── platformio.ini                 # Cấu hình PlatformIO cho toàn bộ bo mạch, version & bộ test
├── NAP_CODE.bat / NAP_CODE.ps1    # Menu tương tác chọn mạch, chọn version & nạp code qua ST-Link
├── build_all_versions_bin.ps1     # Script tự động build lại file .bin cho tất cả 18 phiên bản
├── get_versions.ps1               # Script liệt kê và sắp xếp tự nhiên danh sách phiên bản
├── TEST_KIEM_TRA_STM32_SONG_CHET.bat  # Nạp nhanh firmware kiểm tra sống/chết chip STM32
├── TEST_TAT_CA_CAC_CHAN_STM32.bat     # Nạp nhanh firmware xuất xung 3.3V/0V toàn bộ chân GPIO
├── NAP_TEST_CAM_BIEN.bat              # Nạp nhanh bài test cảm biến (PB0 + PC13)
├── NAP_TEST_NUT_A6_RELAY_A4.bat       # Nạp nhanh bài test nút PA6 kích relay PA4
├── Danh_Sach_Do_Luc_Nhan.xlsx         # Bảng kê thiết bị lúc nhận
├── Do_Co_Trong_Tu_Va_Do_Mua.xlsx      # Bảng kê thiết bị có sẵn trong tủ & đồ mua bổ sung
└── Do_Luc_Ban_Giao_Khong_Su_Dung.xlsx # Bảng kê thiết bị bàn giao không sử dụng
```

---

## 5. Hướng dẫn Build, Nạp Code & Kiểm thử

### Yêu cầu chuẩn bị
- **Phần mềm:** VS Code + [PlatformIO IDE](https://platformio.org/) (hoặc PlatformIO CLI `pio`), driver ST-Link V2.
- **Đấu dây ST-Link V2 ↔ STM32 Blue Pill:** `SWDIO → SWDIO`, `SWCLK → SWCLK`, `GND → GND`, `3.3V → 3.3V`; đặt jumper `BOOT0 = 0`, `BOOT1 = 0`.

### Cách 1: Nạp nhanh bằng Menu tự động (Khuyên dùng)
Chạy trực tiếp file **`NAP_CODE.bat`** (hoặc `NAP_CODE.ps1`) tại thư mục gốc để:
- Tự động kiểm tra kết nối **ST-Link**.
- Chọn nạp `STM32_RELAY`, `STM32_SOUND`, hoặc `STM32_JUMPSCARE` theo bản đang làm việc hoặc bất kỳ phiên bản nào trong `VERSIONS/`.
- Lưu/tạo phiên bản mới, build kiểm tra cả 3 mạch, hoặc nạp các firmware test nhanh (`T0`, `T1`, `TS`, `TJ`, `8`, `9`).

### Cách 2: Nạp bằng dòng lệnh PlatformIO CLI
```bash
# Nạp bản hiện tại (Chế độ Giờ mới - chạy thực tế)
pio run -e NAP_MACH_RELAY -t upload
pio run -e NAP_MACH_AM_THANH -t upload
pio run -e NAP_MACH_JUMPSCARE -t upload

# Nạp bản V11.0 (Giờ mới / Giờ cũ test nhanh)
pio run -e NAP_RELAY_V11_GIO_MOI -t upload
pio run -e NAP_SOUND_V11_GIO_MOI -t upload
pio run -e NAP_RELAY_V11_GIO_CU -t upload
pio run -e NAP_SOUND_V11_GIO_CU -t upload
```

### Bộ công cụ Test phần cứng STM32
1. **Kiểm tra chip sống/chết (`TEST_KIEM_TRA_STM32_SONG_CHET.bat` / env `TEST_STM32_CHIP_ALIVE`):**
   - 3 giây đầu LED `PC13` nháy chậm (500ms), sau 3 giây nháy nhanh (100ms).
   - Chạm dây `GND` vào bất kỳ chân GPIO (`PA`/`PB`/`PC`) nào: nếu chân còn tốt thì LED `PC13` tắt trong lúc chạm và cổng Serial `PA9` (115200 baud) in log chân vừa kéo GND.
2. **Test toàn bộ chân GPIO (`TEST_TAT_CA_CAC_CHAN_STM32.bat` / env `TEST_ALL_PINS`):**
   - Xuất luân phiên **1 giây `3.3V` (HIGH) / 1 giây `0V` (LOW)** đồng loạt trên tất cả chân `PA`, `PB`, `PC` (giữ nguyên `PA13`/`PA14` nạp ST-Link và `PA9`/`PA10` Serial) để đo nhanh bằng đồng hồ VOM hoặc LED kiểm tra.

---

## 6. Bảng kê & Sơ đồ tủ điện

- Sơ đồ đấu nối tổng thể: [`JOB_2_HAUNTED_HOUSE/SƠ ĐỒ TỦ ĐIỆN.drawio`](JOB_2_HAUNTED_HOUSE/S%C6%A0%20%C4%90%E1%BB%92%20T%E1%BB%A6%20%C4%90I%E1%BB%86N.drawio)
- Quản lý vật tư & bàn giao:
  - [`Danh_Sach_Do_Luc_Nhan.xlsx`](Danh_Sach_Do_Luc_Nhan.xlsx)
  - [`Do_Co_Trong_Tu_Va_Do_Mua.xlsx`](Do_Co_Trong_Tu_Va_Do_Mua.xlsx)
  - [`Do_Luc_Ban_Giao_Khong_Su_Dung.xlsx`](Do_Luc_Ban_Giao_Khong_Su_Dung.xlsx)
