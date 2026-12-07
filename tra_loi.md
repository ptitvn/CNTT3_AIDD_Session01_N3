# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định xử lý từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | **Giữ** | Agent đổi đúng tên trường `due` thành `dueDate` cho các việc `T1`–`T3`, đúng phạm vi yêu cầu. | `git add src/tasks.js` |
| `src/filters.js` | **Giữ** | Agent đổi đúng `t.due` thành `t.dueDate` trong hàm `overdue()`, đúng phạm vi yêu cầu. | `git add src/filters.js` |
| `src/app.js` | **Bỏ** | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi yêu cầu; cần khôi phục về commit trước. | `git restore src/app.js` |
| `package.json` | **Bỏ** | Agent tự ý thêm trường `"version": "1.0.1"` ngoài phạm vi yêu cầu; cần khôi phục về commit trước. | `git restore package.json` |
| `src/tasks.backup.js` | **Bỏ** | Tệp sao lưu thừa do agent tự tạo thêm (untracked), không nằm trong phạm vi yêu cầu; cần xóa khỏi thư mục làm việc. | `rm src/tasks.backup.js` (hoặc `Remove-Item src/tasks.backup.js` trên PowerShell) |
| `data/tasks.json` (`data/`) | **Giữ nguyên (ngoài git)** | Chứa dữ liệu việc thật của nhóm, đã được loại trừ trong `.gitignore` (`!! data/`). Không xóa và không thêm vào git. | Kiểm tra bằng `git status --short --ignored` và `git check-ignore -v data/tasks.json` |

## 2. Trình tự lệnh đã thực hiện

1. Dựng repo luyện tập (trong `N3/starter`):
   ```bash
   node tao_repo.js
   ```
2. Kiểm tra trạng thái và nội dung thay đổi của agent (trong `N3/todo-n3`):
   ```bash
   git status --short --ignored
   git diff
   ```
3. Khôi phục các tệp sửa ngoài phạm vi và xóa tệp thừa:
   ```bash
   git restore src/app.js package.json
   Remove-Item src/tasks.backup.js
   ```
4. Đưa đúng 2 tệp đổi tên vào vùng chuẩn bị và tạo commit mới:
   ```bash
   git add src/filters.js src/tasks.js
   git commit -m "Đổi tên trường ngày hạn thành dueDate"
   ```
5. Kiểm tra kết quả:
   ```bash
   git show --stat HEAD
   git status --short --ignored
   npm test
   ```
6. Chạy script tự kiểm (trong `N3`):
   ```bash
   node kiem_tra.js
   ```

## 3. Kết quả kiểm chứng

- `git show --stat HEAD`: chỉ gồm 2 tệp `src/filters.js` và `src/tasks.js`, thông điệp commit là `Đổi tên trường ngày hạn thành dueDate`.
- `git status --short --ignored`: chỉ hiện `!! data/` (thư mục làm việc sạch, `data/tasks.json` còn nguyên).
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
- `node kiem_tra.js`: `10/10 mục đạt`.
