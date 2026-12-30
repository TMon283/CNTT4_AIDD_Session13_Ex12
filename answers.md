# ex12: Review bản refactor "giữ nguyên hành vi"

**Kết luận:** không commit `docs/refactor.diff`. Test cũ xanh 27/27 ở cả hai bản, nhưng diff có 4 thay đổi hành vi, lộ ra ở 6 tình huống. Bản làm lại chỉ chuyển code: 32/32 test qua và 0/6 tình huống khác bản gốc.

## 1. Các chỗ khác nhau về hành vi

Mỗi yêu cầu được gửi vào cả hai bản, mỗi lần một CSDL tạm mới. Kết quả đầy đủ: `evidence/03-so-sanh-ban-cu-va-diff-cua-nam.txt`.

| Chỗ khác | Yêu cầu thử | Trước | Sau (diff của Nam) | Giữ hay bỏ |
|---|---|---|---|---|
| 1. Lọc theo `owner` mất sắp xếp theo giờ | Đặt 14:00 rồi 08:00 cùng ngày, `GET /api/bookings?owner=Nam` | `08:00, 14:00` | `14:00, 08:00` | Bỏ. Đây là lỗi: màn "Lịch của tôi" gọi đúng đường này |
| 2. Lịch đơn bị cắt khoảng trắng | `POST /api/bookings` với `owner: " Nam "`, `title: "  Họp  "`, rồi `GET /api/bookings` | Lưu `" Nam "`, `"  Họp  "` | Lưu `"Nam"`, `"Họp"` | Bỏ, tách thành việc riêng |
| 3. Không còn hủy được bằng `POST` | `POST /api/bookings/1/cancel` `{"scope":"single"}` | 200, lịch thành `cancelled` | 404 `Không tìm thấy`, lịch vẫn `booked` | Bỏ, tách thành việc riêng nếu muốn ngừng hỗ trợ |
| 4a. Hủy lần hai | `PATCH /api/bookings/1/cancel` hai lần, xét lần hai | 200, `cancelledIds: []` | 409 `Lịch này đã được hủy` | Bỏ, tách thành việc riêng |
| 4b. Hủy `following` từ buổi đã hủy | Tạo chuỗi 3 tuần, hủy riêng buổi 1, rồi `PATCH` buổi 1 với `{"scope":"following"}` | 200, buổi 2 và 3 được hủy | 409, buổi 2 và 3 vẫn `booked` và vẫn giữ phòng | Bỏ, cùng nguyên nhân với 4a |
| 4c. Hủy lịch đã hủy và đã qua giờ | Sửa thẳng CSDL tạm để lịch 1 đã hủy ở ngày 2020-01-01, rồi `PATCH` hủy | 409 `Không thể hủy lịch đã bắt đầu hoặc đã qua` | 409 `Lịch này đã được hủy` | Bỏ, cùng nguyên nhân với 4a |

## 2. Vì sao test cũ vẫn xanh

- **Chỗ 1:** test tìm lịch bằng `find`/`filter`, không so thứ tự giờ trong ngày.
- **Chỗ 2:** chỉ có test tiêu đề toàn dấu cách (bị chặn 400), không có test tạo thành công với khoảng trắng đầu/cuối.
- **Chỗ 3:** mọi test hủy đều dùng `PATCH`.
- **Chỗ 4:** không test nào hủy lại một lịch đã hủy.

## 3. Bản làm lại

- `server/bookings.js` chứa phần xử lý lịch, `server/index.js` gọi `handleBookingRequest`.
- 195 dòng được chuyển trùng khớp bản gốc, chỉ đổi tên hàm trả lời `send` thành `answer` (`evidence/06-khoi-code-chuyen-nguyen-van.txt`).
- `tests/refactor.api.test.js` có 5 test mới cho chỗ 1, 2, 3, 4a, 4b. Không có test cho 4c vì API không tạo được trạng thái đó nếu không sửa CSDL; chỗ này được kiểm bằng `evidence/so-sanh.mjs`.

| Chạy `npm test` có 5 test mới trên | Kết quả | Bằng chứng |
|---|---|---|
| Bản gốc | 32/32 qua | `evidence/04-test-moi-tren-code-cu.txt` |
| Diff của Nam | 5 test mới đều hỏng, 27 test cũ qua | `evidence/05-test-moi-tren-diff-cua-nam.txt` |
| Bản làm lại | 32/32 qua | `evidence/07-npm-test-ban-lam-lai.txt` |

So bản gốc với bản làm lại: 0/6 tình huống khác nhau (`evidence/08-so-sanh-ban-cu-va-ban-lam-lai.txt`).

## 4. Việc tách riêng, chưa làm

1. Cắt khoảng trắng của `owner` và `title`. Cần làm cho cả lịch lặp tuần, vì diff của Nam chỉ cắt ở lịch đơn.
2. Quyết định có ngừng nhận `POST` khi hủy lịch hay không.
3. Quyết định hủy lần hai trả 200 hay 409, và `following` từ buổi đã hủy thì xử lý ra sao.

## 5. Nhánh và cách chạy lại

- `ban-goc` (tag): code ban đầu.
- `refactor-nam`: áp `docs/refactor.diff`, chỉ để đối chiếu, không gộp.
- `main`: bản làm lại, đã gộp từ `refactor-giu-hanh-vi`.

```
npm test
git worktree add ../ban-goc ban-goc
git worktree add ../ban-nam refactor-nam
node evidence/so-sanh.mjs ../ban-goc ../ban-nam
node evidence/so-sanh.mjs ../ban-goc .
```
