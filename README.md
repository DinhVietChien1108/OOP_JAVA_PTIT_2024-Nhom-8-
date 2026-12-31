# PTIT Group 8 · Java coursework and requirements survey

The Java coursework is a **Swing desktop application for airline reservations**. The default branch also holds a separate Vietnamese questionnaire about matching students for mock interviews. Use the branch links below to open the project you need.

| Branch | Contents |
| --- | --- |
| [main](https://github.com/DinhVietChien1108/OOP_JAVA_PTIT_2024-Nhom-8-/tree/main) | NetBeans project at the repository root, with Java source, Ant build and MySQL schema |
| [codemoi](https://github.com/DinhVietChien1108/OOP_JAVA_PTIT_2024-Nhom-8-/tree/codemoi/AirlineTickets) | Alternate copy under `AirlineTickets/` |
| [nhom-8](https://github.com/DinhVietChien1108/OOP_JAVA_PTIT_2024-Nhom-8-/tree/nhom-8) | This guide and the original M2 questionnaire |

## Airline reservation workflow

Start with [the Swing screens](https://github.com/DinhVietChien1108/OOP_JAVA_PTIT_2024-Nhom-8-/tree/main/src/airlinereservation). `Login` opens the main window after authentication. The customer forms register and search passengers. The flight and ticket forms connect a passenger to a flight, while `ticketreport` lists saved tickets.

### Local setup

1. Check out the branch with the runnable project using `git switch main` after a standard clone. Open the root folder as a NetBeans Ant project.
2. Select a JDK compatible with the project's Java 19 target. Check that the MySQL JDBC driver is on the project classpath.
3. Review [adb.sql](https://github.com/DinhVietChien1108/OOP_JAVA_PTIT_2024-Nhom-8-/blob/main/adb.sql) before importing. **It drops and recreates the database.** Use a disposable MySQL instance with no existing data.
4. Update the JDBC settings in the Swing forms for your own local instance of `airlinedatabase`. Keep connection credentials out of commits.
5. Run `airlinereservation.Login`. To check the workflow, create a test customer and flight, issue a ticket and look up the same ticket in the report.

## M2 · Matching and scheduling

The questionnaire below explores how students choose a mock interview partner and arrange a time to practice. The original Vietnamese wording and response options are preserved for reuse.

<details>
<summary>Bộ câu hỏi khảo sát gốc bằng tiếng Việt</summary>

```text
BỘ CÂU HỎI KHẢO SÁT - MODULE M2 (Matching & Scheduling)
Mục đích
Khảo sát nhu cầu, thói quen và mong muốn của sinh viên IT về việc ghép cặp luyện mock interview và đặt lịch hẹn.

PHẦN 1: THÔNG TIN CHUNG
Câu 1: Sinh viên đang học năm mấy?

[ ] Năm 2
[ ] Năm 3
[ ] Năm 4
[ ] Đã tốt nghiệp
Câu 2: Chuyên ngành/hướng phát triển chính?

[ ] Backend Development
[ ] Frontend Development
[ ] Fullstack Development
[ ] Mobile Development
[ ] Data Science/AI
[ ] DevOps/Cloud
[ ] Khác: _______
Câu 3: Mức độ kinh nghiệm lập trình?

[ ] Mới bắt đầu (< 6 tháng)
[ ] Cơ bản (6 tháng - 1 năm)
[ ] Trung bình (1 - 3 năm)
[ ] Nâng cao (> 3 năm)
PHẦN 2: NHU CẦU PHỎNG VẤN
Câu 4: Bạn đang chuẩn bị cho?

[ ] Thực tập sinh (Internship)
[ ] Fresher/Junior position
[ ] Senior position
[ ] Chỉ luyện tập tham khảo
[ ] Chưa xác định
Câu 5: Loại phỏng vấn bạn quan tâm nhất? (Chọn nhiều)

[ ] Technical Interview (Câu hỏi kỹ thuật)
[ ] Coding Challenge (Thuật toán, lập trình)
[ ] System Design
[ ] Behavioral Interview (Hành vi, văn hóa)
[ ] Project Discussion (Thảo luận dự án)
[ ] Khác: _______
Câu 6: Bạn thường cảm thấy khó khăn nhất ở phần nào?

[ ] Không biết sẽ bị hỏi gì
[ ] Áp lực thời gian trả lời
[ ] Trình bày dự án chưa rõ ràng
[ ] Thiếu tự tin khi trả lời
[ ] Không có người góp ý
[ ] Khác: _______
PHẦN 3: THÓI QUEN LUYỆN TẬP
Câu 7: Bạn đã từng tham gia mock interview chưa?

[ ] Chưa bao giờ
[ ] 1-2 lần
[ ] 3-5 lần
[ ] Trên 5 lần
Câu 8: Nếu có, bạn thường luyện tập với ai?

[ ] Bạn cùng lớp/nhóm
[ ] Anh chị khóa trên
[ ] Mentor/Manager
[ ] AI/Website online
[ ] Không tham gia (nếu chọn thì skip)
Câu 9: Tần suất bạn mong muốn luyện mock interview?

[ ] Hàng tuần
[ ] 2 lần/tháng
[ ] 1 lần/tháng
[ ] Chỉ khi cần thiết (gần phỏng vấn)
Câu 10: Thời lượng mỗi buổi phỏng vấn lý tưởng?

[ ] 30 phút
[ ] 45 phút
[ ] 60 phút
[ ] 90 phút
PHẦN 4: GHÉP CẶP & ĐẶT LỊCH
Câu 11: Yếu tố nào quan trọng nhất khi ghép cặp? (Xếp hạng 1-5, 1 = quan trọng nhất)

___ Trình độ tương đương
___ Cùng chuyên ngành/hướng phát triển
___ Cùng mục tiêu (intern/fresher/senior)
___ Giờ giấc phù hợp
___ Kinh nghiệm của người phỏng vấn
Câu 12: Bạn sẵn sàng phỏng vấn vào khung giờ nào? (Chọn nhiều)

[ ] Sáng (7h - 11h)
[ ] Chiều (13h - 17h)
[ ] Tối (18h - 21h)
[ ] Cuối tuần
[ ] Linh hoạt
Câu 13: Bạn mong muốn đặt lịch trước bao lâu?

[ ] Cùng ngày
[ ] 1-2 ngày trước
[ ] 3-7 ngày trước
[ ] 1 tuần trở lên
Câu 14: Bạn có sẵn sàng ghi âm/quay video buổi phỏng vấn để AI đánh giá không?

[ ] Có, hoàn toàn sẵn sàng
[ ] Có, nhưng chỉ âm thanh
[ ] Có, nhưng chỉ văn bản transcript
[ ] Không
Câu 15: Điều gì khiến bạn KHÔNG muốn tham gia ghép cặp?

[ ] Ngại làm quen người lạ
[ ] Thiếu thời gian
[ ] Không tin tưởng chất lượng
[ ] Sợ bị đánh giá
[ ] Khác: _______
PHẦN 5: ĐÁNH GIÁ & MONG ĐỢI
Câu 16: Mức độ quan trọng của các tính năng? (1 = không quan trọng, 5 = rất quan trọng)

Tính năng	1	2	3	4	5
Ghép cặp nhanh chóng	☐	☐	☐	☐	☐
Chọn chủ đề phỏng vấn	☐	☐	☐	☐	☐
Câu hỏi gợi ý trong quá trình	☐	☐	☐	☐	☐
AI đánh giá sau phỏng vấn	☐	☐	☐	☐	☐
Lịch sử & tiến bộ theo thời gian	☐	☐	☐	☐	☐
Đánh giá/experience của người ghép	☐	☐	☐	☐	☐
Câu 17: Bạn có muốn nhận thông báo nhắc lịch phỏng vấn không?

[ ] Có, qua email
[ ] Có, qua Zalo/Telegram
[ ] Có, qua SMS
[ ] Không cần
Câu 18: Bạn sẵn sàng trở thành người phỏng vấn (interviewer) sau khi đã được phỏng vấn chưa?

[ ] Có, sẵn sàng
[ ] Có, nhưng cần hướng dẫn trước
[ ] Không chắc
[ ] Không
Câu 19: Bạn mong đợi gì nhất từ hệ thống? (Câu mở)

Câu 20: Ý kiến đóng góp khác? (Câu mở)

HẾT BỘ CÂU HỎI
Cảm ơn bạn đã tham gia khảo sát!
```

</details>
