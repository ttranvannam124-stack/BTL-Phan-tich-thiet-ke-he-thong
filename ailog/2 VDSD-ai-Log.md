Trong một dự án, **AI Log (nhật ký sử dụng AI)** được sử dụng để ghi lại quá trình nhóm sử dụng AI trong từng công việc, từ lúc phân tích yêu cầu đến khi thiết kế và kiểm thử hệ thống.

Mỗi lần sử dụng AI để giải quyết một vấn đề của dự án, bạn ghi lại một mục nhật ký.

## 1. Cấu trúc của AI Log

| Thành phần          | Nội dung cần ghi                                                |
| ------------------- | --------------------------------------------------------------- |
| Prompt đã dùng      | Câu lệnh thực tế mà bạn gửi cho AI.                             |
| Phương án AI đưa ra | Các giải pháp, đề xuất hoặc kết quả mà AI cung cấp.             |
| Phần bạn sửa        | Những gì bạn chỉnh sửa, bổ sung, loại bỏ hoặc giữ lại và lý do. |

## 2. Ví dụ thực tế trong một dự án

Giả sử nhóm thực hiện đề tài **Hệ thống quản lý bán hàng**.

### AI Log 001 – Lựa chọn mô hình phát triển

**Prompt đã dùng**

> Nhóm tôi gồm 6 sinh viên, có 15 tuần để xây dựng hệ thống quản lý bán hàng. Yêu cầu có thể thay đổi trong quá trình phát triển. Hãy so sánh và đề xuất mô hình phát triển phần mềm phù hợp.

**Phương án AI đưa ra**

- Waterfall – Dễ quản lý nhưng khó thay đổi yêu cầu.
- Scrum – Chia nhỏ công việc, dễ thích nghi với thay đổi.
- RAD – Phát triển nhanh nhưng phụ thuộc vào kinh nghiệm.
- AI đề xuất Scrum với mỗi Sprint kéo dài 2 tuần.

**Phần bạn sửa**

- Đồng ý lựa chọn Scrum.
- Điều chỉnh thời gian Sprint từ 2 tuần xuống 1 tuần để phù hợp với lịch học.
- Bổ sung hoạt động đánh giá tiến độ vào cuối mỗi tuần.
- Ghi nhận quyết định vào ADR-001.

### AI Log 002 – Phân tích yêu cầu chức năng

**Prompt đã dùng**

> Hãy liệt kê các yêu cầu chức năng của hệ thống quản lý bán hàng tại một cửa hàng quần áo.

**Phương án AI đưa ra**

- Quản lý sản phẩm.
- Quản lý nhân viên.
- Quản lý khách hàng.
- Quản lý hóa đơn.
- Quản lý kho.
- Thanh toán trực tuyến.
- Báo cáo doanh thu.

**Phần bạn sửa**

- Loại bỏ thanh toán trực tuyến vì cửa hàng chỉ bán trực tiếp.
- Bổ sung chức năng đổi trả sản phẩm.
- Bổ sung quản lý kích thước và màu sắc quần áo.
- Phân quyền giữa quản lý và nhân viên bán hàng.

### AI Log 003 – Thiết kế cơ sở dữ liệu

**Prompt đã dùng**

> Hãy đề xuất các bảng cơ sở dữ liệu cho hệ thống quản lý bán hàng quần áo và xác định quan hệ giữa các bảng.

**Phương án AI đưa ra**

- SanPham
- KhachHang
- NhanVien
- HoaDon
- ChiTietHoaDon
- DanhMuc

**Phần bạn sửa**

- Bổ sung bảng `BienTheSanPham` để quản lý màu sắc, kích thước và tồn kho.
- Bổ sung bảng `PhieuDoiTra` để quản lý nghiệp vụ đổi trả.
- Bổ sung trường `DonGiaBan` trong bảng `ChiTietHoaDon` để lưu giá tại thời điểm bán.

## 3. Cách tổ chức trong GitHub

Với dự án môn học của bạn, có thể tổ chức như sau:

```text
ailog/
├── ai-log.md
├── AI-LOG-001.md
├── AI-LOG-002.md
├── AI-LOG-003.md
└── AI-LOG-004.md
```

Trong đó `ai-log.md` là bảng tổng hợp nhật ký.

| Mã         | Công việc               | Người thực hiện | Ngày thực hiện |
| ---------- | ----------------------- | --------------- | -------------- |
| AI-LOG-001 | Chọn mô hình phát triển | Nguyễn Văn A    | 27/12/2026     |
| AI-LOG-002 | Phân tích yêu cầu       | Nguyễn Văn B    | 28/12/2026     |
| AI-LOG-003 | Thiết kế CSDL           | Nguyễn Văn C    | 29/12/2026     |
| AI-LOG-004 | Xây dựng sơ đồ Use Case | Nguyễn Văn D    | 30/12/2026     |

Đây là cách tổ chức đề xuất. Nhóm cũng có thể ghi tất cả vào một file `ai-log.md` theo yêu cầu bài giảng.

## 4. Mẫu chuẩn để cả nhóm sử dụng

```markdown
# AI-LOG-001 - Tên công việc

## Thông tin chung

- Ngày thực hiện:
- Người thực hiện:
- Công cụ AI:
- Giai đoạn dự án:

## 1. Prompt đã dùng

> Nội dung câu lệnh gửi cho AI.

## 2. Phương án AI đưa ra

- Phương án 1:
- Phương án 2:
- Đề xuất của AI:

## 3. Phần bạn sửa

- Nội dung giữ lại:
- Nội dung chỉnh sửa:
- Nội dung bổ sung:
- Nội dung loại bỏ:
- Lý do chỉnh sửa:

## 4. Kết quả cuối cùng

- Quyết định của nhóm:
- Tài liệu liên quan:
```

**Quan trọng nhất là phần 3**, vì đây là phần thể hiện khả năng thẩm định, phản biện và ra quyết định của sinh viên.

Nếu AI đưa ra kết quả đúng hoàn toàn, bạn có thể ghi rõ đã kiểm chứng bằng cách nào và lý do giữ nguyên. Các ví dụ trên mang tính minh họa, khi làm dự án hãy ghi lại đúng quá trình sử dụng AI thực tế của nhóm.
