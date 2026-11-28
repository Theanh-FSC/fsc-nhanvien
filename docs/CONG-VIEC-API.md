# Chức năng Công việc – App HR FSC (bản 2.2)

Tab **Công việc** trong app HR FSC: giao việc cho cá nhân hoặc cả nhóm, theo dõi tiến độ theo dự án, nhắc hạn qua App · Email · Zalo.
Tab chỉ hiện với tài khoản được **admin phân quyền trên web FSC (fscco.vn)**. Người không có quyền không thấy tab, không gọi được API.

App đã làm xong phần giao diện (`app/app.js`, mục `TAB CÔNG VIỆC`). Máy chủ `fscco.vn/api/app` cần làm các phần dưới đây.

## 1. Phân quyền trên web admin

Trong màn hình quản lý nhân viên của web FSC, thêm 2 ô quyền cho từng tài khoản:

| Mã quyền | Tên hiển thị | Được làm gì |
|---|---|---|
| `CONG_VIEC` | Dùng Công việc | Thấy tab Công việc; xem việc giao cho mình hoặc nhóm mình; đổi trạng thái, đánh dấu việc con, trao đổi; tự tạo việc cho chính mình |
| `GIAO_VIEC` | Giao việc | Gồm toàn bộ quyền `CONG_VIEC`, thêm: giao việc cho người khác / cả nhóm, sửa, xóa, nhắc ngay việc mình đã giao, xem tab "Tôi giao" |

Máy chủ trả quyền trong `profile.quyen` (mảng chuỗi) ở các lệnh `login`, `setPin`, `status`, `me`:

```json
"profile": { "code": "F001", "name": "Nguyễn Thế Anh", "team": "Văn phòng", "quanLy": true, "quyen": ["CONG_VIEC", "GIAO_VIEC"] }
```

- Thu hồi quyền trên web: lần mở app tiếp theo (`status`) tab tự ẩn.
- **Máy chủ phải kiểm tra quyền ở mọi lệnh `task*`**. Không có quyền thì trả `{ "ok": false, "code": "role", "error": "Tài khoản chưa được admin cấp quyền Công việc." }`. App nhận `role` sẽ ẩn tab.
- Người chỉ có `CONG_VIEC` gửi `taskSave` với `giaoCho` khác chính mình → trả `role`.
- `taskSave` (sửa), `taskDelete`, `taskRemind`: chỉ người giao việc (hoặc admin) được làm.

## 2. Các lệnh API (POST JSON, giống các lệnh hiện có, kèm `token`, `deviceId`)

| action | Gửi lên | Trả về |
|---|---|---|
| `tasks` | – | `viec[]`, `duAn[]`, `nguoi[]`, `nhom[]`, `quyen[]` |
| `taskSave` | `viec` (không có `id` = tạo mới) | `viec[]` |
| `taskUpdate` | `id`, `trangThai?`, `viecCon?` | `viec[]` |
| `taskComment` | `id`, `noiDung` | `viec[]` |
| `taskRemind` | `id` | `soNguoi` |
| `taskDelete` | `id` | `viec[]` |

`tasks` chỉ trả việc **giao cho người đăng nhập, cho nhóm của họ, hoặc do họ giao**.
`nguoi` / `nhom` (danh sách để chọn người nhận) chỉ cần trả khi có `GIAO_VIEC`.

### Đối tượng `viec`

```json
{
  "id": "V123",
  "tieuDe": "Kiểm kê tồn kho cuối kỳ 25",
  "moTa": "Đối chiếu Odoo với thực tế",
  "duAn": "P1", "duAnTen": "Kho Frozen SCF",
  "loaiGiao": "NV",                 // NV = cá nhân, NHOM = cả nhóm
  "giaoCho": "F003",                // Mã NV, hoặc mã nhóm/tổ
  "giaoChoTen": "Trần Thị Cúc",
  "nguoiGiao": "F001", "nguoiGiaoTen": "Nguyễn Thế Anh",
  "uuTien": "CAO",                  // CAO | TB | THAP
  "trangThai": "DANG_LAM",          // CAN_LAM | DANG_LAM | CHO_DUYET | HOAN_THANH
  "han": "2026-12-01",
  "nhacTruoc": 1,                   // số ngày nhắc trước hạn
  "kenh": ["APP", "EMAIL", "ZALO"],
  "viecCon": [{ "t": "Lập biên bản", "xong": false }],
  "binhLuan": [{ "ten": "Trần Thị Cúc", "luc": "08:10 28/11", "nd": "Đang chờ bảng kê" }],
  "cuaToi": true,                   // việc giao cho người đăng nhập / nhóm của họ
  "toiGiao": false,                 // người đăng nhập là người giao
  "capNhatLuc": "2026-11-28T08:10:00+07:00"
}
```

### Đối tượng khác

```json
"duAn":  [{ "id": "P1", "ten": "Kho Frozen SCF", "phuTrachTen": "Nguyễn Văn An", "ketThuc": "2026-12-25" }]
"nguoi": [{ "code": "F003", "name": "Trần Thị Cúc", "team": "Tổ kho Frozen" }]
"nhom":  [{ "ma": "Tổ kho Frozen", "ten": "Tổ kho Frozen" }]
```

Dự án do admin tạo trên web (app chỉ chọn dự án có sẵn).

## 3. Thông báo Email / Zalo (máy chủ gửi)

App chỉ hiển thị thông báo trong app (chuông + số đỏ trên tab). Email và Zalo do máy chủ gửi, theo `kenh` của từng việc, tới email / số Zalo trong hồ sơ nhân sự:

| Sự kiện | Gửi cho |
|---|---|
| Tạo việc mới (`taskSave` không id) | Người nhận (cả nhóm nếu `NHOM`) |
| Còn `nhacTruoc` ngày đến hạn, đến hạn, quá hạn (chạy lịch mỗi sáng, mỗi việc tối đa 1 lần/ngày) | Người nhận |
| `taskRemind` | Người nhận |
| Chuyển sang `CHO_DUYET` / `HOAN_THANH` | Người giao |
| Bình luận mới | Bên còn lại (người giao ↔ người nhận) |

- Email: SMTP của công ty (hoặc Gmail Apps Script `MailApp`).
- Zalo: Zalo Official Account của FSC + dịch vụ ZNS (cần đăng ký mẫu tin với Zalo). Mẫu gợi ý:
  `FSC: Công việc "<tên>" hạn <ngày>, tiến độ <x>%. Mở app HR FSC để cập nhật.`
- Ghi nhật ký đã gửi (thời gian, kênh, người nhận, kết quả) để đối soát.

## 4. Thử trên máy dev

Mở `app/index.html?web=http://localhost:3400/api/app` với máy chủ thử chạy ở cổng 3400.
