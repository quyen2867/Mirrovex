# Mirrovex

**Phản chiếu và điều khiển iPhone hoặc điện thoại Android từ Windows hay macOS.** Cắm cáp USB rồi chọn loại thiết bị trong Cài đặt. iPhone hỗ trợ điều khiển game đa điểm; Android hiện hỗ trợ phản chiếu và thao tác chuột một ngón qua ADB.

· Phát triển bởi **quyen2867**

> **Thử nghiệm.** Mirrovex cần **iOS 27+** và bật Developer Mode. App dùng dịch vụ màn hình và cảm ứng mà iOS 27 cung cấp qua USB, nên không cài gì lên iPhone và không cần jailbreak. Đã thử với iPhone 16 Pro trên macOS; bản Windows vẫn đang được kiểm thử.

## Tính năng

- **Phản chiếu**: luồng HEVC tới 60 fps, giải mã phần cứng (VideoToolbox / D3D11VA), chất lượng Thấp / Vừa / Gốc, tự xoay theo iPhone.
- **Cảm ứng**: click, kéo và vuốt trên hình; tối đa 5 điểm chạm cùng lúc; nút Home thật.
- **Chế độ game**: khoá chuột trong cửa sổ. Chuột xoay camera, WASD điều khiển joystick, phím và nút chuột bấm các nút trên màn hình.
- **Trình sửa phím**: bấm chỗ trống để thêm nút rồi nhấn phím, kéo để di chuyển, đặt vùng joystick và camera. Profile là file JSON.
- **Chỉ ánh xạ 1:1**: một lần nhấn phím là một lần chạm. Không có macro, auto-fire hay chống giật.

## Yêu cầu

| | Cần có |
| --- | --- |
| iPhone | iOS 27+, bật **Developer Mode**, tin cậy máy tính này |
| Android | Bật Gỡ lỗi USB, chấp nhận máy tính, cài Android Platform Tools (`adb`) trong PATH |
| macOS | macOS 14+, `brew install ffmpeg` |
| Windows | Windows 10/11, app **Apple Devices** (hoặc iTunes) để có driver USB, `winget install ffmpeg` hoặc đặt `ffmpeg.exe` cạnh `mirrovex.exe` |

## Build và chạy

Cần Rust stable (edition 2024).

```bash
git clone https://github.com/quyen2867/Mirrovex.git && cd Mirrovex
cargo run --release -p mirrovex
```

Đóng gói:

```bash
scripts/bundle-macos.sh       # xuất ra target/Mirrovex.app
scripts/package-windows.sh    # build chéo từ Mac ra target/dist/Mirrovex-<version>-windows-x64.zip
```

Build chéo cho Windows cần `rustup target add x86_64-pc-windows-gnu` và `brew install mingw-w64`.

## Điều khiển

Với Android, chọn **Android** trong Cài đặt rồi mở lại Mirrovex. ADB `screenrecord` cung cấp video H.264; ADB `input` gửi thao tác chạm hoặc vuốt khi thả chuột. Cách này có độ trễ cao hơn, chưa hỗ trợ chạm đồng thời hoặc chế độ game. Sau khi xoay điện thoại có thể cần mở lại Mirrovex.

| Phím | Tác dụng |
| --- | --- |
| Click / kéo trên hình | Chạm / vuốt |
| `` ` `` | Bật / tắt chế độ game |
| `Esc` | Thoát chế độ game |
| `F1` | Hiện vị trí phím |
| `R` | Xoay hình |
| `H` | Home |

Mặc định cho Free Fire (HUD của iPhone 16 Pro): `WASD` di chuyển, `Alt` đi bộ, chuột ngắm, chuột trái bắn, chuột phải ngắm scope, `Space` nhảy, `C` ngồi, `R` nạp đạn, `Q` / `E` / `Z` / `2` / `5` / `Tab` các nút khác. Đổi bất kỳ phím nào bằng **Sửa phím**.

Profile đã lưu nằm ở `%APPDATA%\Mirrovex\profiles` (Windows) hoặc `~/Library/Application Support/Mirrovex/profiles` (macOS).

## Xử lý sự cố

### macOS: mở từ Dock báo "không tìm thấy ffmpeg"

App mở từ Dock chỉ thấy `PATH` mặc định (`/usr/bin:/bin:/usr/sbin:/sbin`), không có `/opt/homebrew/bin` của Homebrew, nên Mirrovex không tìm thấy `ffmpeg` dù đã `brew install ffmpeg`. Cách xử lý:

- Mở từ Terminal: `open -a Mirrovex` (app hưởng `PATH` của Terminal).
- Sửa vĩnh viễn: tạo LaunchAgent chạy `launchctl setenv PATH "/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"` lúc đăng nhập (`~/Library/LaunchAgents/com.user.homebrew-path.plist`), rồi khởi động lại Dock (`killall Dock`) để Dock nhận môi trường mới. Lưu ý process của app tên là `mirrovex` (chữ thường).

### iPhone: lặp lại "chưa mount Developer Disk Image"

Mirrovex không tự mount Developer Disk Image; nó chỉ kết nối tới `displayservice`, mà dịch vụ này cần image đã được mount sẵn. Mount một lần bằng Xcode (cắm iPhone vào rồi để Xcode chuẩn bị) hoặc bằng pymobiledevice3:

```bash
brew install pipx
pipx install pymobiledevice3
pymobiledevice3 mounter auto-mount
```

(Homebrew không có gói pymobiledevice3.) Image giữ nguyên cho tới khi khởi động lại iPhone hoặc cập nhật iOS. iPhone cũng cần mở khoá, đã bấm Tin cậy (Finder thấy máy) và đã bật Developer Mode.

## Phát triển

| Thư mục | Vai trò |
| --- | --- |
| `app/` | Giao diện (egui), bộ giải mã ffmpeg, trình sửa phím |
| `crates/mv-device/` | Kết nối iPhone: tunnel USB, video, cảm ứng, xoay, Home |
| `app/src/android.rs` | Kết nối Android: video ADB, chạm một ngón, Home |
| `crates/mv-keymap/` | Profile và bộ chuyển phím sang chạm |
| `crates/mv-touch/` | Điểm chạm, hướng màn hình, toạ độ |
| `profiles/` | Profile game có sẵn |

```bash
cargo test --workspace
```

[AGPL-3.0](LICENSE) · © quyen2867 · Mirrovex không liên quan tới Apple hay nhà phát triển game nào.
