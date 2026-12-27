# HƯỚNG DẪN SỬ DỤNG GIT TRONG DỰ ÁN NHÓM

**Dự án:** Bài tập lớn Phân tích thiết kế hệ thống  
**Công cụ:** Git, GitHub, VS Code  
**Môi trường:** Windows – PowerShell

## Danh mục hướng dẫn

```text
Hướng dẫn sử dụng Git
│
├── 1. Cài đặt Git
│   ├── Tải Git về máy
│   ├── Kiểm tra phiên bản
│   └── Cấu hình tài khoản
│
├── 2. Tải dự án về máy
│   ├── Di chuyển đến ổ đĩa
│   ├── Clone dự án
│   └── Mở dự án
│
├── 3. Quản lý nhánh (Branch)
│   ├── Xem danh sách nhánh
│   ├── Tạo nhánh
│   ├── Chuyển nhánh
│   ├── Đổi tên nhánh
│   └── Xóa nhánh
│
├── 4. Cập nhật dữ liệu
│   ├── Git Fetch
│   └── Git Pull
│
├── 5. Đưa dữ liệu lên GitHub
│   ├── Git Status
│   ├── Git Add
│   ├── Git Commit
│   └── Git Push
│
├── 6. Hợp nhất nhánh
│   ├── Git Merge
│   ├── Pull Request
│   └── Xử lý xung đột
│
├── 7. Kiểm tra lịch sử
│   ├── Git Log
│   └── Git Diff
│
├── 8. Khôi phục dữ liệu
│   ├── Git Restore
│   ├── Git Revert
│   └── Git Stash
│
└── 9. Quy trình làm việc nhóm
```

# I. Cài đặt Git

## 1. Tải Git về máy

Truy cập [https://git-scm.com/downloads](https://git-scm.com/downloads), chọn Windows và tiến hành cài đặt.

## 2. Kiểm tra phiên bản

```bash
git --version
```

→ Kiểm tra Git đã được cài đặt trên máy hay chưa.

## 3. Cấu hình tài khoản

### Cấu hình tên

```bash
git config --global user.name "Nguyen Van A"
```

→ Thiết lập tên người thực hiện commit.

### Cấu hình email

```bash
git config --global user.email "example@gmail.com"
```

→ Thiết lập email người thực hiện commit. Nên sử dụng email đã liên kết với GitHub.

### Kiểm tra cấu hình

```bash
git config --global --list
```

→ Hiển thị các thông tin cấu hình Git toàn cục.

# II. Tải dự án về máy

## 1. Di chuyển đến ổ D

```powershell
Set-Location D:\
```

→ Chuyển vị trí làm việc của terminal về thư mục gốc ổ D.

## 2. Tải dự án từ GitHub

```bash
git clone https://github.com/ttranvannam124-stack/BTL-Phan-tich-thiet-ke-he-thong.git
```

→ Tải dự án và lịch sử Git về máy, tự động liên kết với kho GitHub.

## 3. Di chuyển vào thư mục dự án

```powershell
Set-Location D:\BTL-Phan-tich-thiet-ke-he-thong
```

→ Chuyển terminal vào thư mục dự án.

## 4. Mở dự án bằng VS Code

```bash
code .
```

→ Mở thư mục hiện tại bằng VS Code.

# III. Quản lý nhánh (Branch)

Nhánh giúp mỗi thành viên có thể thực hiện công việc độc lập trước khi hợp nhất vào dự án chung.

## 1. Xem danh sách nhánh

```bash
git branch
```

→ Hiển thị các nhánh trên máy. Dấu `*` thể hiện nhánh hiện tại.

```bash
git branch -a
```

→ Hiển thị cả nhánh trên máy và các nhánh từ xa mà Git đã cập nhật.

## 2. Tạo nhánh

```bash
git branch ten-nhanh
```

→ Tạo nhánh mới từ vị trí hiện tại.

## 3. Chuyển nhánh

```bash
git switch ten-nhanh
```

→ Chuyển sang nhánh được chỉ định.

## 4. Tạo và chuyển nhánh cùng lúc

```bash
git switch -c ten-nhanh
```

→ Tạo nhánh mới và chuyển sang nhánh đó ngay lập tức.

Ví dụ:

```bash
git switch -c nam-phan-tich-yeu-cau
```

## 5. Đổi tên nhánh hiện tại

```bash
git branch -m ten-nhanh-moi
```

→ Đổi tên nhánh hiện tại trên máy.

## 6. Xóa nhánh trên máy

```bash
git branch -d ten-nhanh
```

→ Xóa nhánh khi Git xác nhận các thay đổi đã được hợp nhất.

## 7. Xóa nhánh trên GitHub

```bash
git push origin --delete ten-nhanh
```

→ Xóa nhánh trên kho GitHub. Chỉ thực hiện khi nhóm đã hoàn thành công việc trên nhánh đó.

# IV. Cập nhật dữ liệu

## 1. Git Fetch

```bash
git fetch origin
```

→ Tải thông tin và commit mới từ GitHub, giữ nguyên nội dung nhánh đang làm việc.

## 2. Git Pull

```bash
git pull
```

→ Tải và tích hợp thay đổi từ nhánh từ xa đang được theo dõi.

## 3. Cập nhật nhánh chính

```bash
git switch main
git pull origin main
```

→ Chuyển về nhánh chính và cập nhật dữ liệu mới nhất.

## 4. Cập nhật nhánh cá nhân từ nhánh chính

```bash
git fetch origin
git merge origin/main
```

→ Hợp nhất những thay đổi mới nhất của nhánh chính vào nhánh đang làm việc.

# V. Đưa dữ liệu lên GitHub

## 1. Kiểm tra trạng thái

```bash
git status
```

→ Hiển thị các file mới tạo, đã sửa, đã xóa và các file đang chờ commit.

## 2. Thêm file vào vùng chờ commit

### Thêm toàn bộ thay đổi trong thư mục hiện tại

```bash
git add .
```

→ Đưa các thay đổi vào vùng chờ commit.

### Thêm một file cụ thể

```bash
git add ailog/ai-log.md
```

→ Đưa file `ai-log.md` vào vùng chờ commit.

### Thêm một thư mục

```bash
git add docs/
```

→ Đưa các thay đổi trong thư mục `docs` vào vùng chờ commit.

## 3. Lưu thay đổi

```bash
git commit -m "Bổ sung tài liệu phân tích yêu cầu"
```

→ Lưu các thay đổi đã được chọn vào lịch sử Git trên máy.

## 4. Đẩy nhánh lên GitHub lần đầu

```bash
git push -u origin ten-nhanh
```

→ Đưa nhánh lên GitHub và thiết lập liên kết theo dõi với nhánh từ xa.

## 5. Đẩy dữ liệu từ những lần tiếp theo

```bash
git push
```

→ Đưa các commit mới lên GitHub theo cấu hình nhánh hiện tại.

## 6. Quy trình hoạt động

```mermaid
flowchart TD
    A[Chỉnh sửa tài liệu] --> B[git status]
    B --> C[git add .]
    C --> D[Vùng chờ commit]
    D --> E[git commit]
    E --> F[Lịch sử Git trên máy]
    F --> G[git push]
    G --> H[Kho GitHub]
```

# VI. Hợp nhất nhánh (Merge)

## 1. Hợp nhất bằng câu lệnh

```bash
git switch main
git pull origin main
git merge ten-nhanh
git push origin main
```

| Lệnh                   | Tác động                               |
| ---------------------- | -------------------------------------- |
| `git switch main`      | Chuyển về nhánh chính                  |
| `git pull origin main` | Cập nhật nhánh chính                   |
| `git merge ten-nhanh`  | Hợp nhất nhánh cá nhân vào nhánh chính |
| `git push origin main` | Đưa kết quả hợp nhất lên GitHub        |

Cách này áp dụng khi người thực hiện có quyền đẩy trực tiếp lên `main`.

## 2. Hợp nhất bằng Pull Request

Đây là cách đề xuất cho dự án nhóm.

- **Bước 1.** Đẩy nhánh cá nhân lên GitHub.
- **Bước 2.** Truy cập kho GitHub của nhóm.
- **Bước 3.** Chọn Pull requests.
- **Bước 4.** Chọn New pull request.
- **Bước 5.** Chọn nhánh đích `main` và nhánh nguồn là nhánh cá nhân.
- **Bước 6.** Nhập tiêu đề và mô tả công việc.
- **Bước 7.** Chọn Create pull request.
- **Bước 8.** Trưởng nhóm kiểm tra và hợp nhất.

## 3. Xử lý xung đột (Conflict)

Xung đột có thể xảy ra khi hai thành viên chỉnh sửa cùng một phần nội dung trong một file.

Git sẽ hiển thị dạng:

```text
<<<<<<< HEAD
Nội dung của nhánh hiện tại
=======
Nội dung của nhánh được hợp nhất
>>>>>>> ten-nhanh
```

Trong VS Code có thể lựa chọn:

| Lựa chọn               | Tác động                         |
| ---------------------- | -------------------------------- |
| Accept Current Change  | Giữ nội dung nhánh hiện tại      |
| Accept Incoming Change | Giữ nội dung nhánh được hợp nhất |
| Accept Both Changes    | Giữ cả hai nội dung              |
| Compare Changes        | So sánh hai nội dung             |

Sau khi chỉnh sửa và kiểm tra kết quả hợp nhất:

```bash
git add .
git commit -m "Giải quyết xung đột tài liệu"
git push
```

# VII. Kiểm tra lịch sử thay đổi

## 1. Xem lịch sử commit

```bash
git log
```

→ Hiển thị thông tin commit, tác giả, thời gian và nội dung.

## 2. Xem lịch sử rút gọn

```bash
git log --oneline
```

→ Hiển thị mỗi commit trên một dòng.

## 3. Xem sơ đồ lịch sử nhánh

```bash
git log --oneline --graph --all
```

→ Hiển thị lịch sử phát triển và hợp nhất các nhánh.

## 4. Xem nội dung thay đổi

```bash
git diff
```

→ Hiển thị nội dung thay đổi của các file được Git theo dõi nhưng chưa được đưa vào vùng chờ.

```bash
git diff --staged
```

→ Hiển thị nội dung đã đưa vào vùng chờ commit.

# VIII. Khôi phục dữ liệu

## 1. Hủy thay đổi của một file

```bash
git restore README.md
```

→ Hủy các chỉnh sửa chưa đưa vào vùng chờ của file `README.md`.

**Lưu ý:** Các chỉnh sửa bị hủy có thể mất vĩnh viễn.

## 2. Đưa file ra khỏi vùng chờ

```bash
git restore --staged README.md
```

→ Hủy thao tác `git add` đối với file và giữ lại nội dung đã chỉnh sửa.

## 3. Hoàn tác một commit

```bash
git revert ma-commit
```

→ Tạo một commit mới để đảo ngược thay đổi của commit được chỉ định.

## 4. Tạm lưu công việc

```bash
git stash -u
```

→ Tạm lưu các thay đổi hiện tại, bao gồm file mới chưa được theo dõi.

## 5. Lấy lại công việc đã tạm lưu

```bash
git stash pop
```

→ Khôi phục thay đổi được tạm lưu gần nhất.

# IX. Quy trình làm việc nhóm

## 1. Quy ước đặt tên nhánh

Đề xuất đặt tên theo cấu trúc `tên-thành-viên-nội-dung-công-việc`.

| Nhánh            | Nhiệm vụ                 |
| ---------------- | ------------------------ |
| `main`           | Lưu phiên bản chính thức |
| `nam-kien-truc`  | Thiết kế kiến trúc       |
| `an-yeu-cau`     | Phân tích yêu cầu        |
| `binh-chuc-nang` | Phân tích chức năng      |
| `hung-du-lieu`   | Thiết kế dữ liệu         |
| `minh-bao-mat`   | Phân tích bảo mật        |
| `lan-tai-lieu`   | Tổng hợp tài liệu        |

## 2. Quy ước ghi commit

| Tiền tố    | Ý nghĩa                 | Ví dụ                            |
| ---------- | ----------------------- | -------------------------------- |
| `feat`     | Thêm chức năng          | `feat: thêm chức năng đăng nhập` |
| `fix`      | Sửa lỗi                 | `fix: sửa quan hệ giữa các bảng` |
| `docs`     | Cập nhật tài liệu       | `docs: bổ sung ADR-001`          |
| `test`     | Kiểm thử                | `test: thêm trường hợp kiểm thử` |
| `refactor` | Cấu trúc lại            | `refactor: tổ chức lại mã nguồn` |
| `chore`    | Công việc quản lý dự án | `chore: tạo cấu trúc thư mục`    |

## 3. Quy trình dành cho thành viên

### Bước 1. Tải dự án lần đầu

```powershell
Set-Location D:\
git clone https://github.com/ttranvannam124-stack/BTL-Phan-tich-thiet-ke-he-thong.git
Set-Location BTL-Phan-tich-thiet-ke-he-thong
```

### Bước 2. Cập nhật và tạo nhánh cá nhân

```bash
git switch main
git pull origin main
git switch -c nam-tai-lieu
```

### Bước 3. Thực hiện công việc

Chỉnh sửa các file thuộc nhiệm vụ được phân công.

### Bước 4. Đưa công việc lên GitHub

```bash
git status
git add .
git commit -m "docs: bổ sung tài liệu hướng dẫn Git"
git push -u origin nam-tai-lieu
```

### Bước 5. Tạo Pull Request

Gửi yêu cầu hợp nhất nhánh cá nhân vào `main` để trưởng nhóm kiểm tra.

## 4. Sơ đồ quy trình làm việc nhóm

```mermaid
flowchart TD
    A[Kho GitHub của nhóm] --> B[Clone dự án]
    B --> C[Cập nhật main]
    C --> D[Tạo nhánh cá nhân]
    D --> E[Thực hiện công việc]
    E --> F[Add và Commit]
    F --> G[Push lên GitHub]
    G --> H[Tạo Pull Request]
    H --> I{Trưởng nhóm kiểm tra}
    I -->|Cần chỉnh sửa| E
    I -->|Đạt yêu cầu| K[Merge vào main]
    K --> L[Thành viên cập nhật main]
    L --> D
```

# X. Bảng tổng hợp các lệnh thường dùng

| STT | Lệnh                       | Chức năng                           |
| --- | -------------------------- | ----------------------------------- |
| 1   | `git init`                 | Khởi tạo kho Git                    |
| 2   | `git clone URL`            | Tải dự án về máy                    |
| 3   | `git status`               | Kiểm tra trạng thái                 |
| 4   | `git branch`               | Xem danh sách nhánh                 |
| 5   | `git switch -c ten-nhanh`  | Tạo và chuyển nhánh                 |
| 6   | `git switch ten-nhanh`     | Chuyển nhánh                        |
| 7   | `git branch -d ten-nhanh`  | Xóa nhánh                           |
| 8   | `git fetch`                | Tải thông tin cập nhật              |
| 9   | `git pull`                 | Cập nhật dữ liệu                    |
| 10  | `git add .`                | Đưa thay đổi vào vùng chờ           |
| 11  | `git commit -m "Nội dung"` | Lưu thay đổi trên máy               |
| 12  | `git push`                 | Đưa commit lên GitHub               |
| 13  | `git merge ten-nhanh`      | Hợp nhất nhánh                      |
| 14  | `git log --oneline`        | Xem lịch sử                         |
| 15  | `git diff`                 | Xem thay đổi chưa đưa vào vùng chờ  |
| 16  | `git restore ten-file`     | Hủy chỉnh sửa chưa đưa vào vùng chờ |
| 17  | `git revert ma-commit`     | Hoàn tác commit                     |
| 18  | `git stash -u`             | Tạm lưu công việc                   |
| 19  | `git stash pop`            | Khôi phục công việc tạm lưu         |
| 20  | `git remote -v`            | Xem địa chỉ kho từ xa               |

---

**Vị trí đề xuất lưu tài liệu trong dự án:** `docs/huong-dan-git.md`.

Tài liệu sử dụng PowerShell trên Windows và giả định nhánh chính của nhóm có tên `main`. Các tên thành viên và nhánh cá nhân trong ví dụ có thể thay theo phân công thực tế.
