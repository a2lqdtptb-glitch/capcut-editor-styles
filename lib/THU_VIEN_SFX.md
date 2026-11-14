# Thư viện SFX (skill v3.29, 2026-11-14)

Người vận hành chốt: **chỉ dùng SFX trong thư viện, không tự tạo SFX** (không SFX tổng hợp của engine, không bộ Kenney). Danh sách máy đọc: `lib/thu_vien_sfx.json`.

## Nơi để file (máy người vận hành)
- `Downloads/đăng skibidi/Pixabay SFX/` — 26 tiếng Pixabay S01–S26, tên `<mã>_<loại>_<tên ngắn>.mp3`.
- `Downloads/đăng skibidi/` — 28 tiếng `SFX 01 … SFX 28 - <tên>.MP3` (người vận hành gửi) + 10 bài nhạc `01 … 10 - <tên>.MP3`.

## Xếp vào thư mục engine (`<lib>/sfx/<loại>/`)
| Loại | Pixabay | đăng skibidi |
| --- | --- | --- |
| whoosh | S10, S11, S15–S19 | SFX 23 |
| impact | S01, S23, S24, S25 | SFX 09, 13, 19, 28 |
| ting | S02–S07, S20, S21 | SFX 02, 06, 16, 22, 27 |
| click | S08, S09, S13, S14 | SFX 20 |
| riser | S22 | SFX 08 |
| shutter | — | SFX 01, 07, 17, 26 |
| sparkle | S12 | SFX 14 |
| stop | S26 | SFX 03 |
| `notice/` — gây tò mò, không tự chèn | — | SFX 24, 25 |
| `vui_khong_tu_chen/` — tiếng vui, chỉ khi người vận hành yêu cầu | — | SFX 04, 05, 10, 11, 12, 15, 18, 21 |

## Dùng
1. Xin quyền `~/Downloads/đăng skibidi`, stage các file về container, chép vào `<lib>/sfx/<loại>/` theo `thu_vien_sfx.json`.
2. Render với `--sfx-dir=<lib>/sfx`. Engine tự tổng hợp khi thư mục một loại trống → kiểm đủ 8 loại trước khi render.
3. QA: `<tên>_timeline.json` → `music.sfx` phải toàn tên file thư viện; thấy "tổng hợp" thì dừng, bổ sung file, render lại.
4. Không lấy được thư viện → không render, báo người vận hành.

## Khi Pixabay bị chặn tải thẳng
Mở `https://pixabay.com/sound-effects/` trong trình duyệt tích hợp; trong trang chạy `fetch(cdn)` → blob → `<a download>` từng file cách nhau 1,5 s. File rơi vào Downloads dạng `<uuid>.tmp` đúng thứ tự → đối chiếu dung lượng, đổi tên theo mã, chuyển vào `đăng skibidi/Pixabay SFX/`.
