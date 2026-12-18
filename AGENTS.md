# steam-unblock — hướng dẫn tác nhân

Đọc trước; trạng thái/việc dở ở `HANDOFF.md` nếu có (chỉ local, `.git/info/exclude`), đọc thêm `README.md` (bản chính tiếng Việt). Bền vững → file này; tạm thời → `HANDOFF.md`.

## Dự án
**Steam Unblock**: app khay Windows cục bộ (không VPN/server/VPS) mở lại Steam Store/Community khi bị chặn SNI (`Error Code: -101`, `ERR_CONNECTION_RESET` với `store.steampowered.com`, game vẫn chạy). Repo `ChipXinhDep/steam-unblock` nhánh `main`.

## File chính
- `steam_unblock.py`: proxy asyncio `127.0.0.1:8899` (chia TLS ClientHello né SNI), PAC `/steam.pac`, đặt/khôi phục `AutoConfigURL`, Tk + tray pystray, startup `HKCU\...\Run` (`SteamUnblock`), `--test`, `--minimized`.
- `assets/unlocked.png`, `assets/locked.png` (icon tray CC0); `requirements.txt` (`pystray`, `pillow` + stdlib).
- `.github/workflows/release.yml`: push tag `v*` → build `SteamUnblock.exe` (`windows-latest`, Python 3.13), chạy self-test, đính exe + `THIRD_PARTY_NOTICES.md` vào Release.
- `README.md`, `README.en.md`, `LICENSE` (MIT), `THIRD_PARTY_NOTICES.md`. Chưa có bộ test riêng hay cấu hình lint/typecheck.

## Luật bắt buộc
- **Chỉ bind `127.0.0.1:8899`** (không `0.0.0.0`/LAN/public); trả 403 ngoài tên miền Steam — không thành open proxy.
- PAC chỉ route đúng 5 tên miền: `steampowered.com`, `steamcommunity.com`, `steamstatic.com`, `steamusercontent.com`, `steam-chat.com`; còn lại `DIRECT`.
- Không giải mã TLS, không cài cert, không server trung gian, không telemetry/thu thập dữ liệu, không thêm listener/domain ngoài danh sách trên.
- Registry chỉ trong `HKCU` (không cần Admin); Stop/Quit phải trả lại `AutoConfigURL` cũ.
- Không đưa bí mật/dữ liệu cá nhân vào repo. Chỉ hỗ trợ Windows (đừng hứa macOS/Linux).

## Bẫy
- **pystray cache icon đầu:** phải `self.start()` trước `tray.run_detached()`, nếu không icon xám dù proxy chạy (`8bbc410`).
- Tray chạy trên thread pystray, Tk không thread-safe: thao tác UI đẩy qua `self.actions` rồi `poll()` trên Tk.
- App bị kill đột ngột có thể còn `AutoConfigURL` — vô hại; chạy lại rồi tắt là sạch (code đã xử lý giá trị cũ trùng `PAC_URL`).
- Phải cắt **bên trong SNI** (host không xuất hiện nguyên vẹn trong mảnh nào; self-test kiểm); khớp `host == d` hoặc `host.endswith("." + d)` chống `evilsteampowered.com`.
- Cổng 8899 bận → báo lỗi tự thoát. Exe chưa ký số (SmartScreen có thể cảnh báo) — đừng hứa "đã ký số".

## Kiểm thử & phát hành
- Test: `python steam_unblock.py --test`. Chạy: `pip install -r requirements.txt` rồi `python steam_unblock.py`.
- Build exe: `pip install pyinstaller` rồi `python -m PyInstaller --onefile --windowed --hidden-import pystray._win32 --add-data "assets;assets" --name SteamUnblock steam_unblock.py`.
- Phát hành: push tag `v*` (vd `v1.1.0`) — chỉ khi người dùng yêu cầu.

## Quy trình
Pipeline C theo `D:\CLAUDE_MIGRATION\agent-brain\CONTEXT.md`. Commit tiếng Anh (git identity repo, có `Co-Authored-By`), push (PC/laptop).
