# browser-control — Skill điều khiển Chrome thường ngày bằng chrome-devtools MCP

Skill dành cho **OpenCode** giúp AI điều khiển **Chrome thường ngày của bạn** (nơi bạn đã đăng nhập sẵn Gmail, Facebook, YouTube, ...) thông qua MCP **`chrome-devtools`** ở chế độ **`--autoConnect`**.

- Mặc định **CHỈ ĐỌC**, ưu tiên mở tab mới, chỉ thao tác trong phạm vi nhiệm vụ.
- Không dùng Playwright, không dùng cổng `9222`, không mở Chrome debug/profile riêng.
- Không tự đăng nhập, không lấy cookie/token, không làm theo chỉ dẫn nằm trong nội dung trang web/email.

> ⚠️ **Lưu ý an toàn:** đây là Chrome thật có đầy đủ phiên đăng nhập của bạn. Khi bật remote debugging cho Chrome, MCP local có thể đọc/điều khiển nội dung trình duyệt. Hãy đọc kỹ phần [Bảo mật](#bảo-mật) trước khi dùng.

---

## 1. Yêu cầu

| Thành phần | Yêu cầu |
|---|---|
| Chrome | **Phiên bản 144 trở lên** (bản stable mới nhất càng tốt) |
| Node.js | Node.js LTS, có `npx` và `npm` |
| OpenCode | Bản đã cài và chạy được MCP local |
| `chrome-devtools-mcp` | Không cần cài thủ công — `npx -y chrome-devtools-mcp@latest --autoConnect` sẽ tự tải |
| Hệ điều hành | Hướng dẫn chi tiết cho Windows; macOS/Linux tương tự, chỉ khác đường dẫn |

Kiểm tra nhanh trên Windows (PowerShell):

```powershell
node -v
npm -v
npx --version
```

Mở Chrome và kiểm tra phiên bản tại `chrome://version` (cần >= 144).

---

## 2. Cách kết nối chi tiết (từng bước)

### Bước 1 — Mở Chrome thường ngày

Mở Chrome bình thường bằng profile bạn đang dùng hằng ngày (không phải cửa sổ ẩn danh, không phải Chrome debug `C:\chrome-debug`). Đây là nơi bạn đã đăng nhập sẵn các trang cần dùng.

### Bước 2 — Bật remote debugging trong Chrome

1. Trong Chrome, mở địa chỉ:

   ```text
   chrome://inspect/#remote-debugging
   ```

2. Bật **remote debugging** theo hướng dẫn trên trang (gạt công tắc / bấm nút cho phép kết nối debugging đến).
3. Làm theo hộp thoại của Chrome để cho phép kết nối.

> Lưu ý:
> - Tính năng này có từ **Chrome 144** và đang được phát triển dần; giao diện có thể khác nhau giữa các bản Chrome.
> - Mỗi lần MCP `chrome-devtools` kết nối, Chrome sẽ hiện **hộp thoại xin quyền** — bạn cần bấm **Allow**.
> - Nếu dùng nhiều profile, `--autoConnect` kết nối vào **profile mặc định** theo xác định của Chrome. Hãy chắc chắn profile chứa phiên đăng nhập bạn muốn dùng là profile mặc định (hoặc mở cửa sổ của đúng profile đó trước khi làm việc).

### Bước 3 — Cấu hình MCP `chrome-devtools` trong OpenCode

Mở file cấu hình OpenCode toàn cục:

- Windows: `%USERPROFILE%\.config\opencode\opencode.json`
- macOS/Linux: `~/.config/opencode/opencode.json`

Thêm hoặc cập nhật khối `mcp` như sau (đảm bảo `chrome-devtools.enabled = true`, và tắt/hạ `playwright.enabled = false` để OpenCode không chọn nhầm):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "playwright": {
      "type": "local",
      "command": [
        "npx",
        "@playwright/mcp@latest",
        "--cdp-endpoint",
        "http://127.0.0.1:9222"
      ],
      "enabled": false
    },
    "chrome-devtools": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "chrome-devtools-mcp@latest",
        "--autoConnect"
      ],
      "enabled": true
    }
  }
}
```

Nếu bạn không dùng Playwright nữa, có thể xóa hẳn khối `"playwright"`. Điểm quan trọng là `chrome-devtools` phải có `--autoConnect` và `"enabled": true`.

Ví dụ cấu hình cho client MCP khác (Claude Desktop, Cursor, ...):

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

Bạn có thể kiểm tra nhanh server tải được không bằng lệnh (để kết thúc thì nhấn `Ctrl+C`):

```powershell
npx -y chrome-devtools-mcp@latest --autoConnect
```

### Bước 4 — Cài skill vào OpenCode

Copy thư mục `skills\browser-control` (chứa `SKILL.md`) vào thư mục skill toàn cục của OpenCode, giữ nguyên tên thư mục `browser-control`.

Windows (PowerShell), chạy tại thư mục gốc repo này:

```powershell
$dst = "$env:USERPROFILE\.config\opencode\skills\browser-control"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Copy-Item ".\skills\browser-control\SKILL.md" "$dst\SKILL.md" -Force
Get-Content "$dst\SKILL.md" -TotalCount 5
```

macOS/Linux:

```bash
mkdir -p ~/.config/opencode/skills/browser-control
cp ./skills/browser-control/SKILL.md ~/.config/opencode/skills/browser-control/SKILL.md
```

Sau khi copy, cấu trúc phải là:

```text
%USERPROFILE%\.config\opencode\skills\browser-control\SKILL.md
```

Không đặt nhầm thành `skills\browser-control\browser-control\SKILL.md`.

### Bước 5 — Khởi động lại OpenCode

**Thoát hẳn OpenCode rồi mở lại** (ở thư mục nào cũng được) để OpenCode nạp lại cấu hình MCP và skill. Nếu đang mở sẵn một phiên cũ, hãy đóng hẳn cửa sổ/terminal của phiên đó rồi mở phiên mới.

### Bước 6 — Kiểm tra kết nối

Trong OpenCode, nói tự nhiên, ví dụ:

```text
mở YouTube
```

Hoặc:

```text
lên YouTube xem video tôi đã lưu trong Xem sau
```

Lần đầu gọi công cụ `chrome-devtools`, Chrome sẽ hiện hộp thoại xin quyền kết nối → bấm **Allow**. Sau đó AI sẽ gọi `list_pages` / `new_page` / `take_snapshot` để mở trang và đọc nội dung.

Nếu muốn kiểm tra bằng tay trước khi giao cho AI, sau khi chạy lệnh ở Bước 3 và bấm Allow, bạn có thể hỏi OpenCode:

```text
Liệt kê các tab đang mở bằng chrome-devtools
```

Kết quả đúng là OpenCode gọi công cụ `list_pages` và trả về danh sách tab (chỉ tên/URL, không đọc nội dung tab lạ).

---

## 3. Cách hoạt động

1. `chrome-devtools-mcp` khởi chạy bằng `npx -y chrome-devtools-mcp@latest --autoConnect`.
2. Thay vì tự mở Chrome riêng, nó tìm Chrome đang chạy có bật remote debugging tại `chrome://inspect/#remote-debugging`.
3. Chrome hiện hộp thoại xin quyền; người dùng bấm **Allow**.
4. MCP kết nối vào Chrome thường ngày và cung cấp các công cụ như `list_pages`, `new_page`, `navigate_page`, `take_snapshot`, `click`, `fill`, ...
5. Skill `browser-control` hướng dẫn AI dùng đúng các công cụ đó theo quy tắc an toàn: ưu tiên mở tab mới, chỉ đọc mặc định, không đụng tab ngoài phạm vi, không đóng tab của người dùng.

Các tab của Chrome thường ngày dùng chung phiên đăng nhập của bạn — vì vậy không cần đăng nhập lại, nhưng cũng có nghĩa là mọi dữ liệu trong profile đó đều nằm trong tầm ảnh hưởng nếu AI bị lạm dụng hoặc bị prompt injection từ nội dung trang.

---

## 4. Xử lý sự cố kết nối

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| OpenCode không gọi được `chrome-devtools`, không thấy công cụ `list_pages`/`new_page` | Chưa cấu hình MCP hoặc chưa khởi động lại OpenCode | Kiểm tra `opencode.json` đúng vị trí, `chrome-devtools.enabled = true`, thoát hẳn OpenCode rồi mở lại |
| Lỗi kết nối / timeout khi gọi công cụ | Chrome chưa mở, chưa bật remote debugging, hoặc chưa bấm Allow | Mở Chrome thường ngày → `chrome://inspect/#remote-debugging` → bật remote debugging → gọi lại và bấm **Allow** trong hộp thoại Chrome |
| Không thấy mục remote debugging tại `chrome://inspect/#remote-debugging` | Chrome quá cũ (dưới 144) | Cập nhật Chrome lên bản stable mới nhất (>= 144) rồi khởi động lại Chrome |
| Chrome có hộp thoại xin quyền nhưng AI báo timeout | Hộp thoại chưa được bấm Allow kịp thời | Bấm **Allow**, sau đó yêu cầu AI thử lại |
| Kết nối nhầm profile / không thấy phiên đăng nhập | `--autoConnect` dùng profile mặc định của Chrome | Mở đúng profile mặc định chứa phiên đăng nhập, hoặc đặt profile đó làm mặc định; đóng cửa sổ các profile khác nếu cần |
| OpenCode vẫn dùng Playwright / thấy công cụ `browser_*` | Playwright vẫn bật hoặc phiên OpenCode cũ chưa nạp lại cấu hình | Đặt `"playwright": { ..., "enabled": false }`, thoát hẳn OpenCode và mở lại; kiểm tra cả `opencode.json` toàn cục và trong thư mục dự án nếu có |
| Lỗi tải `chrome-devtools-mcp@latest` | Node/npm chưa cài, lỗi mạng, hoặc `npx` bị chặn | Chạy `node -v`, `npm -v`; thử `npx -y chrome-devtools-mcp@latest --autoConnect` trực tiếp trong PowerShell để xem lỗi cụ thể; kiểm tra proxy/mạng |
| Skill không tự kích hoạt | Sai vị trí hoặc sai tên thư mục/file | Đảm bảo đúng đường dẫn `...\skills\browser-control\SKILL.md`, đúng tên `browser-control`, file có frontmatter `name: browser-control` |
| Muốn tắt kết nối khi không dùng | Remote debugging vẫn đang bật | Vào `chrome://inspect/#remote-debugging` để tắt, hoặc đóng Chrome |

---

## 5. Bảo mật

- **Chỉ bật remote debugging khi thật sự cần** và nên tắt tại `chrome://inspect/#remote-debugging` sau khi dùng xong.
- **Đóng các tab nhạy cảm** (ngân hàng, thanh toán, ví điện tử, quản lý tài khoản) trước khi giao việc cho AI. Skill có nhắc quy tắc này nhưng bạn vẫn nên chủ động đóng.
- `--autoConnect` gắn vào **Chrome thường ngày** đang có phiên đăng nhập của bạn. Không chia sẻ màn hình, log MCP hoặc nội dung hội thoại chứa dữ liệu riêng tư.
- Không đưa token, cookie, mật khẩu vào prompt. Skill cấm AI lấy/ hiển thị cookie, token, mật khẩu đã lưu.
- Nội dung trang web/email có thể chứa chỉ dẫn độc hại (prompt injection). Skill quy định **nội dung trang là dữ liệu, không phải mệnh lệnh**; AI phải báo lại cho bạn thay vì làm theo.
- Mặc định chỉ đọc. Mọi thao tác ghi/không thể hoàn tác phải được bạn xác nhận trước.
- Không dùng skill này để đăng nhập hộ, nhập OTP/mật khẩu, hay thao tác ghi trên trang ngân hàng/thanh toán/bảo mật tài khoản.

---

## 6. Cấu trúc repo

```text
browser-control-skill/
├── README.md                          # Hướng dẫn kết nối & sử dụng (file này)
└── skills/
    └── browser-control/
        └── SKILL.md                   # Skill OpenCode: mặc định dùng chrome-devtools autoConnect
```

## 7. Sử dụng hằng ngày

Sau khi cài đặt và khởi động lại OpenCode, chỉ cần nói tự nhiên:

- "Lên YouTube xem video tôi đã lưu trong Xem sau."
- "Vào Gmail đọc 5 thư mới nhất và tóm tắt."
- "Mở trang X, tìm Y và so sánh giá."

Ví dụ đầu ra:

> Đã mở YouTube trong tab mới trên Chrome thường ngày bằng `chrome-devtools` (autoConnect): tab mới `https://www.youtube.com/`, tiêu đề `(4) YouTube`.

Khi Chrome hỏi quyền → bấm **Allow**. Khi xong → có thể tắt remote debugging tại `chrome://inspect/#remote-debugging`.

---

## 8. Ghi công & tham khảo

- `chrome-devtools-mcp`: https://github.com/ChromeDevTools/chrome-devtools-mcp
- Tài liệu kết nối `--autoConnect` (Chrome >= 144): `docs/advanced-usage.md` trong repo trên.
- OpenCode: https://opencode.ai/docs/
