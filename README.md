## DataSyncTool (PowerShell)

Công cụ đồng bộ file hai chiều giữa HOYU và SMAS qua SFTP, được viết hoàn toàn bằng PowerShell scripts. Không cần build hay cài đặt ứng dụng .NET.

### Tính năng
- **SFTP Sync**: Download/upload files qua SFTP với xác thực password hoặc private key
- **Nhiều Backend**: Hỗ trợ 3 phương thức SFTP:
  - `SyncTool.ps1` - Dùng module Posh-SSH (tự cài nếu thiếu)
  - `SyncTool.SshNet.ps1` - Dùng DLL Renci.SshNet (không cần cài module)
  - `SyncTool.OpenSSH.ps1` - Dùng OpenSSH command line (ssh/sftp)
- **Cấu hình linh hoạt**: Có thể bật/tắt upload hoặc download độc lập
- **Tự động Archive**: 
  - Thư mục archive riêng cho upload và download (`archive/upload/`, `archive/download/`)
  - Archive file với định dạng ISO 8601 timestamp (ví dụ: `download_20241102T143025.zip`)
  - Chỉ archive các file đã transfer thành công
  - Tự động dọn dẹp archive cũ (có thể cấu hình số ngày giữ lại)
- **Logging**: Log file theo ngày với thông tin chi tiết
- **Cấu hình JSON**: Không cần rebuild khi thay đổi config
- **Email Notifications**: Hỗ trợ gửi email thông báo (tùy chọn)

### Yêu cầu hệ thống

- **PowerShell 7+** (`pwsh`) hoặc Windows PowerShell 5.1+
- **Tùy chọn backend:**
  - **Posh-SSH**: Cần `Install-Module Posh-SSH` (script sẽ tự cài nếu có quyền)
  - **SSH.NET**: Cần DLL `Renci.SshNet.dll` (có sẵn trong `scripts/dlls/renci.sshnet_x86/`)
  - **OpenSSH**: Cần `ssh` và `sftp` trong PATH

### Cài đặt & Thiết lập

**Công cụ có thể chạy từ bất kỳ thư mục nào trên server.**

1. **Tạo cấu trúc thư mục** (relative hoặc absolute paths):
   - `download/` - File đã tải về từ SFTP server
   - `upload/` - File cần upload lên SFTP server
   - `archive/` - Lưu trữ archive (sẽ tự tạo `upload/` và `download/` subdirectories)
   - `logs/` - Log files
   - `keys/` - Lưu private key (tùy chọn, có thể đặt bất kỳ đâu)

2. **Tạo file cấu hình:**
   - Copy `scripts/config.json` làm mẫu
   - Đặt ở thư mục gốc repo hoặc bất kỳ đâu, chỉ định path khi chạy script

3. **Đặt file private key** (nếu dùng key-based auth):
   - Có thể đặt bất kỳ đâu trên hệ thống
   - Chỉ định path trong `config.json` (relative hoặc absolute)
   - Đảm bảo user chạy Task Scheduler có quyền đọc

#### Quy tắc Resolve Path:
- **Relative paths** trong `config.json` được resolve relative to:
  1. Thư mục chứa config file (nếu chỉ định config path)
  2. Thư mục chứa script (nếu config ở cùng thư mục với script)
- **Absolute paths** trong `config.json` được dùng trực tiếp
- Các thư mục local (`download_dir`, `upload_dir`, etc.) có thể:
  - Relative paths (ví dụ: `"download"` → `{script_dir}/download`)
  - Absolute paths (ví dụ: `"C:\\DataSyncTool\\download"`)

#### Tùy chọn Cấu hình

**SFTP Settings:**
- `host`, `port`, `username` - Thông tin kết nối SFTP (bắt buộc)
- `password` - Mật khẩu SFTP (tùy chọn nếu dùng private key)
- `private_key_path` - Đường dẫn tới file private key (tùy chọn nếu dùng password)
- `remote_download_dir` - Thư mục remote cho download (tùy chọn, bỏ qua download nếu không set)
- `remote_upload_dir` - Thư mục remote cho upload (tùy chọn, bỏ qua upload nếu không set)
- `timeout_seconds` - Timeout kết nối (mặc định: 30)

**Local Settings:**
- `download_dir` - Thư mục local cho file đã download (mặc định: "download", relative to script)
- `upload_dir` - Thư mục local cho file cần upload (mặc định: "upload", relative to script)
- `archive_dir` - Thư mục archive gốc (mặc định: "archive", relative to script)
- `log_dir` - Thư mục log file (mặc định: "logs", relative to script)
- `archive_days_to_keep` - Số ngày giữ archive trước khi tự động xóa (mặc định: 30)

**Lưu ý:** Tất cả thư mục local có thể dùng relative paths (resolve từ script directory) hoặc absolute paths.

**Other Settings:**
- `schedule.interval_minutes` - Khoảng thời gian lên lịch (để tham khảo, thực tế schedule qua Task Scheduler)
- `email` - Cấu hình email thông báo (tùy chọn)

### Chạy thủ công

Công cụ có thể chạy từ bất kỳ thư mục nào. Ví dụ:

```powershell
# Dùng SSH.NET (khuyến nghị, không cần cài module)
pwsh -File "./scripts/SyncTool.SshNet.ps1" -ConfigPath "./scripts/config.json" -Download -Upload

# Dùng Posh-SSH (tự cài module nếu thiếu)
pwsh -File "./scripts/SyncTool.ps1" -ConfigPath "./scripts/config.json" -Download -Upload

# Dùng OpenSSH (cần ssh/sftp trong PATH)
pwsh -File "./scripts/SyncTool.OpenSSH.ps1" -ConfigPath "./scripts/config.json" -Download -Upload

# Dùng script điều phối RunSync.ps1
pwsh -File "./scripts/RunSync.ps1" -Mode both -ConfigPath "./scripts/config.json" -Backend SshNet

# Test SFTP connection
pwsh -File "./scripts/SyncTool.SshNet.ps1" -ConfigPath "./scripts/config.json" -TestSftp
```

**Tham số dòng lệnh:**
- `-ConfigPath <path>` - Đường dẫn tới file config.json (bắt buộc)
- `-Download` - Chỉ thực hiện download
- `-Upload` - Chỉ thực hiện upload
- `-TestSftp` / `-TestSsh` - Chỉ kiểm tra kết nối SFTP (không transfer file)
- `-SshNetPath <path>` - (Chỉ cho SyncTool.SshNet.ps1) Đường dẫn tới DLL hoặc thư mục chứa Renci.SshNet.dll

**Hành vi mặc định:** Nếu không truyền `-Download` hoặc `-Upload`, cả hai thao tác sẽ được chạy.

### Thiết lập Task Scheduler

Công cụ có thể được lên lịch từ bất kỳ thư mục nào. Thiết lập khuyến nghị:

**Ví dụ 1: Config file ở thư mục scripts**
1. Tạo Basic Task → Tên: DataSyncTool
2. Trigger: Daily (hoặc mỗi N phút qua Advanced settings)
3. Action: Start a Program
   - Program/script: `pwsh` (hoặc đường dẫn đầy đủ tới pwsh.exe)
   - Add arguments: `-File "D:\DataSyncTool\scripts\SyncTool.SshNet.ps1" -ConfigPath "D:\DataSyncTool\scripts\config.json"`
   - Start in: `D:\DataSyncTool` (thư mục gốc repo)
4. Đặt user account (khuyến nghị không dùng Administrator)
5. Đảm bảo user có:
   - Quyền đọc file private key (nơi nào đó trên hệ thống)
   - Quyền ghi vào các thư mục trong config (download, upload, archive, logs)
6. Bật "Run whether user is logged on or not"

**Ví dụ 2: Config file ở vị trí riêng**
- Program/script: `pwsh`
- Add arguments: `-File "D:\DataSyncTool\scripts\SyncTool.SshNet.ps1" -ConfigPath "D:\Config\DataSyncTool\config.json"`
- Start in: `D:\DataSyncTool`

**Lưu ý bảo mật:**
- Vị trí private key linh hoạt - chỉ định trong config.json
- Đảm bảo quyền tối thiểu: user chỉ cần truy cập các thư mục cần thiết
- Không cần quyền Administrator

### Cấu trúc Archive

File archive được tổ chức theo loại thao tác và timestamp:

```
archive/
├── upload/
│   └── upload_20241102T143025.zip    # File đã upload lúc 14:30:25 ngày 2/11/2024
├── download/
│   └── download_20241102T143025.zip  # File đã download lúc 14:30:25 ngày 2/11/2024
```

- Tên file archive dùng định dạng ISO 8601: `{type}_{yyyyMMddTHHmmss}.zip`
- Chỉ archive các file đã transfer thành công
- File gốc bị xóa sau khi archive thành công
- Archive cũ tự động bị xóa dựa trên setting `archive_days_to_keep`

### Logs

Log hàng ngày được ghi vào `{log_dir}/YYYYMMDD.log` với thông tin chi tiết:
- Thao tác transfer file (download/upload status)
- Thao tác archive (file đã archive, đường dẫn archive)
- Thông báo lỗi và exceptions
- Trạng thái kết nối SFTP

**Ví dụ vị trí log:**
- Nếu `log_dir: "logs"` (relative): `{script_directory}/logs/20241102.log`
- Nếu `log_dir: "C:\\Logs\\DataSync"` (absolute): `C:\Logs\DataSync\20241102.log`

### Test SFTP

Xem `scripts/README.md` để biết chi tiết về các script và cách test kết nối SFTP.


