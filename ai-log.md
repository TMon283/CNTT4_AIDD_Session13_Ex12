# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Lời giao 1, chép ở dưới bảng | Áp diff trên nhánh `refactor-nam`; script so sánh hai bản; 5 test mới; bản refactor làm lại; `answers.md` và `evidence/` | Agent đã chạy: `npm test` 32/32 (`evidence/07`), so bản gốc với bản làm lại 0/6 chỗ khác (`evidence/08`). Tôi nhờ agent chạy lại trên bản clone mới (lần 3): kết quả như cũ |
| 2 | Lời giao 2, chép ở dưới bảng. Agent ở lần 1 giao cho một agent mới, không thấy hội thoại trước | Kết luận diff không giữ nguyên hành vi: 4 thay đổi, 6 tình huống, kèm số dòng và yêu cầu thử. Chỉ đọc code, chưa chạy | Agent lần 1 gửi yêu cầu thật vào hai bản: cả 6 tình huống đều khác đúng như dự kiến (`evidence/03`). Chạy lại ở lần 3 vẫn khác 6/6 |
| 3 | "làm nốt phần 1. giúp tôi" (phần 1 là điền hai ô kiểm còn trống trong bảng này) | Clone repo ra thư mục mới, chạy lại test và script so sánh, điền hai ô trên | Kết quả chạy lệnh ở `evidence/09`: 32/32 test qua; bản gốc với diff của Nam khác 6/6; bản gốc với bản làm lại khác 0/6. Phần kiểm này do agent chạy |

### Lời giao 1

Gửi kèm tệp `ai-log.md` mẫu và thư mục `ex12`.

> 2. Bối cảnh & Vấn đề
> Dự án ex12/app: docs/refactor.diff tách phần lịch sang file mới, docs/refactor-report.md ghi "giữ nguyên hành vi", test xanh. Nam định commit luôn.
>
> 3. Quy tắc nghiệp vụ
> Refactor chỉ chuyển code, câu trả lời của API không đổi.
> Thay đổi hành vi, dù nghe hợp lý, phải tách thành việc riêng.
> 4. Yêu cầu bài toán
> Áp diff trên một nhánh riêng (git apply docs/refactor.diff), chạy npm test.
> Giao review ở hội thoại mới: so code cũ với code mới, liệt kê mọi chỗ khác nhau về hành vi.
> Với từng chỗ, gửi cùng một yêu cầu vào bản trước và bản sau để chứng minh. Tìm được ít nhất ba.
> Chỗ khác	Yêu cầu thử	Trước	Sau	Giữ hay bỏ
> ...	...	...	...	...
> Giao agent làm lại bản refactor không đổi hành vi, thêm test cho những chỗ vừa tìm ra.
>
> Cần nộp: link một repo GitHub, không nộp tệp nén .zip. Repo đó là thư mục `ex12/app` sau khi làm xong, có đủ:
>
> * Mã, tài liệu và các bảng mà mục 4 yêu cầu. Bảng chưa có tệp riêng thì ghi vào `answers.md`.
> * `ai-log.md`: chép từ `ai-log.md` tôi gửi rồi điền.
> * Thư mục `evidence/`: ảnh hoặc đoạn chép kết quả chạy lệnh.
>
> Các bước nộp:

### Lời giao 2

> Bạn review một bản refactor, chưa biết gì trước về nó. Code nằm trên máy người dùng, chỉ đọc được bằng tool mcp__remote-devices__device_bash (nếu chưa có schema thì nạp bằng ToolSearch "select:mcp__remote-devices__device_bash"): bản trước ở $HOME/work/review/truoc, bản sau ở $HOME/work/review/sau. Tác giả nói bản sau chỉ chuyển phần xử lý lịch từ server/index.js sang server/bookings.js và "giữ nguyên hành vi", npm test xanh ở cả hai bản. Đừng tin lời đó.
>
> Việc cần làm: so code cũ với code mới theo từng route, liệt kê MỌI chỗ khác nhau về hành vi API (mã trạng thái, nội dung trả về, thứ tự, dữ liệu ghi vào CSDL), kể cả chỗ nghe hợp lý. Với mỗi chỗ ghi: dòng ở bản trước, dòng ở bản sau, một yêu cầu HTTP cụ thể làm lộ khác biệt, kết quả dự kiến trước và sau, vì sao test hiện có không bắt được. Nêu cả những route bạn đã so và thấy giống nhau. Chỉ nêu điều đọc được trong code, không suy đoán. Không sửa tệp nào, không chạm $HOME/mnt và $HOME/work/repo. Trả lời bằng tiếng Việt, ngắn gọn.

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: agent viết `docs/refactor.diff` báo "giữ nguyên hành vi" nhưng đã đổi 4 chỗ: bỏ sắp xếp theo giờ khi lọc `owner`, cắt khoảng trắng ở lịch đơn, bỏ hủy bằng `POST`, trả 409 khi hủy lịch đã hủy.
- Phát hiện bằng cách nào: `npm test` không phát hiện được (27/27 ở cả hai bản). Đọc diff, giao một agent mới review độc lập, rồi gửi cùng yêu cầu vào hai bản bằng `evidence/so-sanh.mjs`: 6/6 tình huống khác nhau.
- Đã xử lý và kiểm lại ra sao: không gộp diff đó. Viết 5 test trên code gốc trước (qua hết, và hỏng cả 5 trên diff), rồi làm lại bản refactor. Kiểm lại: 32/32 test qua, 0/6 tình huống khác bản gốc, 195 dòng chuyển sang trùng khớp bản gốc.
