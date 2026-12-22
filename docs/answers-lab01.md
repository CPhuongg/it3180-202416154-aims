# Trả lời câu hỏi thảo luận – Lab 01

- MSSV: 202416154
- Repo: https://github.com/CPhuongg/it3180-202416154-aims

## Câu hỏi nhanh: cấu hình `--global` được lưu ở đâu? Khác gì `--local`?

- `--global` áp dụng cho **mọi repo** của người dùng hiện tại trên máy, lưu trong
  file `~/.gitconfig` (trên Windows: `C:\Users\<tên>\.gitconfig`).
- `--local` chỉ áp dụng cho **một repo**, lưu trong `.git/config` của repo đó.
- Khi cùng một khóa được đặt ở nhiều mức, mức hẹp hơn thắng: `local` ghi đè
  `global`, `global` ghi đè `system`.
- Lệnh `git config --list --show-origin` cho biết từng giá trị lấy từ file nào.
- Ví dụ dùng `--local`: một repo cần commit bằng email khác (email của trường
  thay vì email cá nhân) mà không đổi cấu hình của các repo còn lại.

## 1. Vì sao dùng `git mv`?

`git mv a b` tương đương `mv a b` rồi `git add` cả hai đường dẫn: vừa đổi tên
tệp vừa đưa thay đổi vào staging trong một bước.

Git không lưu "sự kiện đổi tên" mà tự phát hiện bằng cách so sánh nội dung: nếu
tệp mới giống tệp cũ (từ khoảng 50%) thì coi là rename. Vì nội dung `cart.py` và
`dvd.py` không đổi khi chuyển vào `aims/`, Git nhận ra chúng là rename (100%).
Kết quả:

- `git log --follow -- aims/cart.py` vẫn thấy lịch sử trước khi đổi tên.
- Tab **Files changed** của PR hiển thị *renamed*, người review thấy ngay
  tệp chỉ đổi chỗ, không phải xóa rồi viết mới.
- Việc chuyển thư mục tách riêng khỏi việc sửa import, nên diff dễ đọc.

Nếu đổi tên bằng File Explorer, Git vẫn nhận ra rename sau khi `git add`, nhưng
`git mv` rõ ràng và ít sai sót hơn.

## 2. `release/lab01` có phải baseline không?

Có. Baseline là phiên bản đã được thống nhất và chốt lại, sau đó chỉ được thay
đổi qua quy trình chính thức (Change Request → review → merge).

`release/lab01` thỏa điều đó:

- Được tạo từ `master` tại thời điểm hoàn thành bài, và là bản nộp.
- Nhánh `release/*` không bị commit trực tiếp; thay đổi chỉ vào qua Pull Request
  (hotfix ở Lab 05).
- Tại thời điểm tạo, `origin/master` và `origin/release/lab01` trỏ cùng một
  commit (`fdbcfee`), nên có thể truy ra chính xác mã nguồn đã nộp.

Hạn chế: nhánh vẫn di chuyển được (khi có hotfix). Để định danh một phiên bản cố
định, về sau ta gắn **tag** (Lab 04). Tag không bao giờ di chuyển, còn nhánh
release là dòng bảo trì của phiên bản đó.

## 3. Vì sao không commit thẳng `master` dù làm một mình?

- **Quy trình nhất quán.** Release Flow quy định mọi thay đổi đi qua PR. Tập
  thói quen này từ đầu để khi làm nhóm không phải đổi cách làm.
- **Master luôn ổn định.** Công việc dở dang nằm trên nhánh riêng, chỉ merge
  khi đã chạy được (ở Lab 01: `main.py` vẫn in `Total cost: 63.89 $`).
- **Truy vết và kiểm soát thay đổi.** Mỗi PR ghi lại mục đích, thay đổi, cách
  kiểm thử, nên sau này biết vì sao có thay đổi đó (Change Request trong SCM).
- **Dễ hoàn tác.** Cả tính năng nằm trong một merge commit, có thể revert một
  lệnh.
- **Chuẩn bị cho các bài sau.** Từ Lab 02, branch protection sẽ chặn push thẳng
  lên `master` (lỗi `GH006: Protected branch update failed`).
- Làm một mình vẫn nên tự review diff trong tab *Files changed* trước khi merge:
  thường phát hiện được lỗi sót mà khi viết không thấy.
