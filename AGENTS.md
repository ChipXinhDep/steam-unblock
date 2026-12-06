# steam-unblock — hướng dẫn cho tác nhân (Opus và Antigravity dùng chung)

Đọc file này trước khi làm gì trong repo. Trạng thái hiện tại và việc dở: `HANDOFF.md` nếu có ở máy này (file chỉ để local, bị loại khỏi git bằng `.git/info/exclude`), ngoài ra `README.md` (bản chính tiếng Việt).
Khi học được điều gì bền vững về dự án, **cập nhật file này** (không ghi trạng thái tạm thời vào đây — cái đó vào
HANDOFF nếu có).

## Dự án là gì
**Steam Unblock**: ứng dụng nhỏ chạy dưới khay hệ thống Windows, giúp mở lại **Steam Store** và **Steam Community**
khi nhà mạng chặn theo tên miền (SNI) — không dùng VPN, không đụng tới game hay traffic khác. Triệu chứng: Steam báo
**Error Code: -101**, trình duyệt báo `ERR_CONNECTION_RESET` với `store.steampowered.com` nhưng game vẫn chạy bình
thường. Người dùng tải `SteamUnblock.exe` từ GitHub Releases. Repo GitHub **`ChipXinhDep/steam-unblock`**, nhánh
`main`. Chạy trên **Windows**, hoàn toàn cục bộ trên máy người dùng (không có server, không có VPS).

## Kiến trúc / các file chính
- `steam_unblock.py` — toàn bộ ứng dụng: proxy asyncio tại `127.0.0.1:8899`, chia gói TLS ClientHello thành nhiều
  mảnh để né lọc SNI, phục vụ file PAC `/steam.pac`, đặt/khôi phục `AutoConfigURL` trong registry, cửa sổ Tk + tray
  pystray, tùy chọn "Run at Windows startup" (khóa `SteamUnblock` trong `HKCU\...\Run`), `--test` (self-test),
  `--minimized`.
- `assets/unlocked.png`, `assets/locked.png` — icon ổ khóa (Kenney "Game Icons", CC0) cho tray.
- `requirements.txt` — chỉ `pystray` và `pillow`; phần còn lại là thư viện chuẩn (asyncio, tkinter, ctypes, winreg).
- `.github/workflows/release.yml` — khi push tag `v*`: build `SteamUnblock.exe` trên `windows-latest` (Python 3.13),
  chạy self-test, đính exe + `THIRD_PARTY_NOTICES.md` vào GitHub Release.
- `README.md` (tiếng Việt, bản chính), `README.en.md` (tiếng Anh), `LICENSE` (MIT), `THIRD_PARTY_NOTICES.md`.
- Chưa có thư mục test, chưa có cấu hình lint/typecheck. `HANDOFF.md` (nếu có) chỉ nằm local, không lên git.

## Luật bắt buộc
- **Chỉ bind `127.0.0.1:8899`**, không bao giờ `0.0.0.0` / LAN / IP public; proxy phải tiếp tục từ chối (403) mọi
  yêu cầu không thuộc các tên miền Steam — không được biến thành open proxy.
- Chỉ route đúng 5 tên miền qua PAC: `steampowered.com`, `steamcommunity.com`, `steamstatic.com`,
  `steamusercontent.com`, `steam-chat.com`; mọi traffic khác phải đi thẳng (DIRECT).
- Không giải mã TLS, không cài chứng chỉ, không đi qua máy chủ trung gian, không thu thập/gửi dữ liệu người dùng.
- Thay đổi registry chỉ trong `HKCU` (không cần Admin); khi Stop/Quit phải trả lại `AutoConfigURL` như cũ.
- Không đưa bí mật/token/mật khẩu/dữ liệu cá nhân vào repo. Repo này không cần bí mật nào.
- Không thêm listener mạng ngoài localhost, không thêm telemetry, không thêm domain ngoài danh sách Steam.
- Ứng dụng chỉ chạy Windows; đừng hứa hỗ trợ macOS/Linux.
- Nếu (về sau) có việc chạm VPS `greencloud`: chỉ SSH qua Tailscale `100.101.125.121` cổng 1512, không bao giờ dùng
  IP public hay mở SSH ra internet. Repo hiện tại không dùng VPS.

## Bài học / cạm bẫy
- **pystray cache icon đầu tiên**: phải `self.start()` trước `tray.run_detached()`; nếu không, icon đứng màu xám dù
  proxy đang chạy (commit `8bbc410` và comment trong `steam_unblock.py`).
- Callback tray chạy trên thread của pystray, còn Tk không thread-safe: mọi thao tác UI phải đẩy qua
  `self.actions` (queue) rồi để `poll()` trên Tk xử lý.
- Nếu app bị kill đột ngột, `AutoConfigURL` có thể còn lại; vô hại — chỉ Steam quay về kết nối thẳng. Chạy app lại
  rồi tắt là sạch. Code đã xử lý trường hợp giá trị cũ trùng `PAC_URL` (lần chạy trước bị crash).
- Phải cắt **bên trong SNI** và không để tên host xuất hiện nguyên vẹn trong bất kỳ mảnh nào; self-test kiểm tra
  đúng điều này. So khớp tên miền dùng `host == d` hoặc `host.endswith("." + d)` để không nhận nhầm
  `evilsteampowered.com`.
- Nếu cổng 8899 bận, app báo lỗi và tự thoát (có thể do một bản khác đang chạy).
- Exe chưa ký số nên Windows SmartScreen/antivirus có thể cảnh báo; exe trong Releases được build từ chính mã nguồn
  này bằng GitHub Actions — đừng hứa "đã ký số".

## Kiểm thử và triển khai
- Test: `python steam_unblock.py --test` (self-test, chỉ cần Windows + deps). Không có bộ test unittest/pytest.
- Chạy từ mã nguồn: `pip install -r requirements.txt` rồi `python steam_unblock.py`.
- Build exe cục bộ: `pip install pyinstaller` rồi
  `python -m PyInstaller --onefile --windowed --hidden-import pystray._win32 --add-data "assets;assets" --name SteamUnblock steam_unblock.py`.
- Phát hành: push tag dạng `v1.1.0` → GitHub Actions tự build và đính `dist/SteamUnblock.exe` +
  `THIRD_PARTY_NOTICES.md` vào Release. Không push tag/deploy khi chưa được yêu cầu.
- Không có bước deploy server; app chỉ chạy trên máy người dùng.

## Quy trình
Đầu phiên đọc `AGENTS.md` rồi HANDOFF (repo hiện **chưa có** `HANDOFF.md`; nếu tạo thì đặt ở root); cuối việc cập nhật
HANDOFF, commit, push. Học được điều gì bền vững thì cập nhật `AGENTS.md`. Người dùng có hai máy (PC, laptop) đồng bộ
qua GitHub. Commit message tiếng Anh; máy có thể không có git identity global nên dùng cấu hình của repo.
