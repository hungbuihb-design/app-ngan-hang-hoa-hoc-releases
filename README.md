# app-ngan-hang-hoa-hoc-releases

Repo chứa **artifacts phát hành** cho **App Ngân hàng Hóa học** (Mr Hưng) — file
cài đặt, file cập nhật app và file ngân hàng câu hỏi.

> ⚠️ Repo này **KHÔNG chứa source code** của app. Source code là sản phẩm
> thương mại, giữ riêng tư. Repo này chỉ chứa các file đã build / đã phát
> hành để app trên máy khách tải về.

## Các file trong repo

| File | Ý nghĩa |
|---|---|
| `bank-manifest.json` | Manifest ngân hàng hiện tại: phiên bản bank, số câu, link tải file bank JSON, mã sha256 kiểm tra. App đọc file này (qua raw.githubusercontent.com) để biết có bank mới không. |
| `bank-vN.json` (asset của Release `bank-vN`) | File ngân hàng đầy đủ của phiên bản N (vd `bank-v1.json` = 3.414 câu). |
| `App-Ngan-hang-Hoa-hoc-Setup-X.Y.Z.exe` (asset của Release `vX.Y.Z`) | File cài đặt app bản X.Y.Z. Tên file asset dùng dạng ASCII không dấu (vd `App-Ngan-hang-Hoa-hoc-Setup-0.4.2.exe`) vì GitHub tự đổi tên file asset có ký tự tiếng Việt khi upload (vd thành `App.Ngan.hang.Hoa.h.c.Setup.0.4.2.exe`) làm sai tên trong `latest.yml` khiến updater tải lỗi 404 — `latest.yml` phải ghi đúng tên asset ASCII này. |
| `latest.yml` (asset của Release `vX.Y.Z`) | File mô tả bản app mới cho electron-updater (tự sinh bởi electron-builder). |

## Cách app cập nhật

- **Ngân hàng câu hỏi:** app tải `bank-manifest.json` (nhánh main) → so
  `bankVersion` với bản local → có bản mới thì tải file bank JSON (asset
  Release `bank-vN`), kiểm tra sha256, sao lưu DB rồi gộp (câu mới thì thêm,
  câu đã sửa đáp án thì cập nhật). Không cần cài lại app.
- **App:** electron-updater đọc `latest.yml` của Release app mới nhất
  (`vX.Y.Z`) → tải file Setup → khởi động lại để cài.

## Quy trình phát hành

Xem `RELEASE-FLOW.md` trong source app (không public). Tóm tắt:

- Bank mới: gộp câu hỏi → tạo `bank-vN.json` + tính sha256 → tạo Release
  `bank-vN` đính kèm file → cập nhật `bank-manifest.json` trên nhánh main.
- App mới: đổi version → build Setup + portable → tạo Release `vX.Y.Z`
  đính kèm file Setup + `latest.yml`.

## Lưu ý

- **KHÔNG tạo Release public đầu tiên khi chưa có duyệt** của thầy (tên
  repo, chế độ public/private, thời điểm phát hành).
- **KHÔNG push source code app** lên repo này.
- License secret trong app đã xoay sang khóa thật ngày 2026-12-05 (xem `LICENSE-DESIGN.md`). Khóa thật KHÔNG có trong repo này và không được push lên đây.
