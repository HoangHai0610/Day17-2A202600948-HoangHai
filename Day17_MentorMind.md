# Day 17 - Track 1 - Lab Final Submission

## Dự án: Mentor Mind

**Tên sản phẩm:** Mentor Mind
**Mô tả ngắn:** Mentor Mind là hệ thống AI hỗ trợ cố vấn học tập/phòng đào tạo phát hiện sớm sinh viên có nguy cơ bỏ học, giải thích nguyên nhân rủi ro và gợi ý hành động can thiệp phù hợp.

---

# 1. Checkpoint lại JTBD

| Câu hỏi                                          | Điền                                                                                                                                               |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Người dùng chính là ai?                          | Cố vấn học tập / cán bộ phòng đào tạo.                                                                                                             |
| Người dùng đang cố gắng hoàn thành việc gì?      | Xác định sớm sinh viên có nguy cơ bỏ học để đưa ra hành động can thiệp kịp thời.                                                                   |
| Job-To-Be-Done chính là gì?                      | Giúp cố vấn học tập phát hiện sinh viên có dấu hiệu rủi ro, hiểu nguyên nhân rủi ro và chọn cách hỗ trợ phù hợp trước khi sinh viên bỏ học.        |
| Người dùng hiện đang làm việc này bằng cách nào? | Xem dữ liệu thủ công qua bảng điểm, chuyên cần, học phí, ghi chú của giáo viên/cố vấn hoặc file Excel/Google Sheet.                                |
| Pain point lớn nhất là gì?                       | Dữ liệu rời rạc, mất thời gian tổng hợp, khó biết sinh viên nào cần ưu tiên trước và không rõ nguyên nhân chính khiến sinh viên có nguy cơ bỏ học. |
| Thành công đối với người dùng là gì?             | Cố vấn nhanh chóng biết sinh viên nào có rủi ro cao, hiểu vì sao sinh viên đó bị cảnh báo và biết nên làm gì tiếp theo.                            |
| Phần nào của dự án đang giải quyết JTBD này?     | Dashboard cảnh báo rủi ro, màn hình chi tiết sinh viên, phần giải thích nguyên nhân AI và gợi ý hành động can thiệp.                               |

---

# 2. Chọn đúng 1 Hypothesis

| Câu hỏi                                            | Điền                                                                                                                                                                                                                                                                                      |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hypothesis bạn chọn là gì?                         | Nếu Mentor Mind hiển thị **risk score** kèm **3 nguyên nhân chính** và **gợi ý can thiệp**, thì cố vấn học tập sẽ hiểu và tin tưởng cảnh báo hơn so với khi chỉ nhìn thấy phần trăm rủi ro.                                                                                               |
| Hypothesis này thuộc phần nào của dự án?           | Thuộc phần **AI output / màn hình chi tiết cảnh báo sinh viên**. Cụ thể là phần giải thích vì sao sinh viên có nguy cơ bỏ học và đề xuất hành động tiếp theo cho cố vấn.                                                                                                                  |
| Nếu nó sai thì chuyện gì sập / yếu đi?             | Nếu hypothesis này sai, phần cốt lõi của MVP sẽ yếu đi vì cố vấn có thể không tin kết quả AI, không hiểu vì sao sinh viên bị cảnh báo và không biết nên làm gì sau khi xem risk score. Khi đó hệ thống chỉ giống một bảng điểm rủi ro, chưa đủ giá trị để hỗ trợ quyết định can thiệp.    |
| Vì sao bạn chọn hypothesis này để làm bài hôm nay? | Vì đây là giả định quan trọng nhất của Mentor Mind. Dự án không chỉ cần dự đoán sinh viên có nguy cơ bỏ học, mà còn phải khiến cố vấn **hiểu, tin và hành động được**. Hypothesis này có thể test nhanh bằng prototype mà chưa cần hoàn thiện toàn bộ model, database hoặc hệ thống thật. |

---

# 3. Current Approach hiện tại của dự án

| Câu hỏi                                            | Điền                                                                                                                                                  |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dự án hiện tại đang tiếp cận bài toán như thế nào? | Dự án hiện đang tập trung vào MVP: nhập dữ liệu sinh viên thủ công, hệ thống xử lý dữ liệu và đưa ra dự đoán nguy cơ bỏ học cho từng sinh viên.       |
| Input hiện tại là gì?                              | Thông tin sinh viên như GPA, số buổi vắng, số môn trượt, tình trạng học phí, tiến độ tín chỉ và một số thông tin học tập liên quan.                   |
| Output hiện tại là gì?                             | Risk score hoặc mức cảnh báo cho biết sinh viên có nguy cơ bỏ học cao, trung bình hoặc thấp.                                                          |
| Điểm mạnh của approach hiện tại là gì?             | Có thể demo nhanh luồng chính của sản phẩm: nhập dữ liệu sinh viên → hệ thống dự đoán → hiển thị cảnh báo.                                            |
| Điểm yếu của approach hiện tại là gì?              | Nếu chỉ hiển thị risk score thì cố vấn có thể không hiểu vì sao sinh viên bị cảnh báo, không đủ tin tưởng AI và không biết hành động tiếp theo là gì. |
| Điều cần test trước khi build sâu hơn là gì?       | Cần test xem phần **giải thích nguyên nhân + gợi ý can thiệp** có giúp cố vấn hiểu, tin và hành động tốt hơn không.                                   |

---

# 4. Nghĩ ra ít nhất 3 cách rẻ hơn để test cùng hypothesis

## Cách A: Storyboard + Interview

| Câu hỏi                           | Điền                                                                                                                                                                           |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Cách test là gì?                  | Vẽ storyboard mô tả tình huống cố vấn sử dụng Mentor Mind để phát hiện một sinh viên có nguy cơ bỏ học. Sau đó phỏng vấn người test để xem họ có hiểu và tin luồng này không.  |
| Test cùng hypothesis như thế nào? | Storyboard sẽ cho thấy cố vấn nhìn thấy risk score, 3 nguyên nhân chính và gợi ý can thiệp. Người test sẽ được hỏi liệu thông tin đó có đủ giúp họ hiểu và tin cảnh báo không. |
| Vì sao cách này rẻ?               | Không cần code, không cần model thật, không cần database. Chỉ cần vẽ 4-5 khung tình huống trên giấy, Canva, Figma hoặc slide.                                                  |
| Người test là ai?                 | 3-5 người đóng vai cố vấn học tập hoặc người hiểu nghiệp vụ quản lý sinh viên.                                                                                                 |
| Cần chuẩn bị gì?                  | Một storyboard gồm 4-5 khung, 1 case sinh viên mẫu và bộ câu hỏi phỏng vấn.                                                                                                    |
| Điều muốn học được                | Người dùng có hiểu vấn đề, luồng xử lý và giá trị của phần giải thích AI hay không.                                                                                            |

---

## Cách B: Wizard-of-Oz

| Câu hỏi                           | Điền                                                                                                                                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cách test là gì?                  | Người test tưởng rằng hệ thống AI đang tạo kết quả, nhưng thực tế người làm dự án sẽ chuẩn bị sẵn hoặc tự trả lời thủ công phía sau.                                             |
| Test cùng hypothesis như thế nào? | Người test nhập hoặc chọn một sinh viên. Sau đó “AI” trả về risk score, 3 nguyên nhân chính và gợi ý can thiệp. Thực tế output được chuẩn bị thủ công để mô phỏng hệ thống thật. |
| Vì sao cách này rẻ?               | Không cần model thật hoạt động ổn định. Có thể mô phỏng output AI bằng Google Sheet, Notion, ChatGPT, hoặc người vận hành phía sau.                                              |
| Người test là ai?                 | 3-5 người đóng vai cố vấn học tập.                                                                                                                                               |
| Cần chuẩn bị gì?                  | 2-3 hồ sơ sinh viên giả lập, output AI mẫu, người đứng sau trả output và form ghi nhận phản hồi.                                                                                 |
| Điều muốn học được                | Người dùng có tin output AI không, có hiểu nguyên nhân rủi ro không và có biết chọn hành động can thiệp tiếp theo không.                                                         |

---

## Cách C: Clickable Prototype

| Câu hỏi                           | Điền                                                                                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cách test là gì?                  | Tạo prototype có thể bấm được gồm 3 màn hình: dashboard tổng quan, danh sách sinh viên rủi ro và màn hình chi tiết sinh viên.                                 |
| Test cùng hypothesis như thế nào? | Người test sẽ đi qua luồng dashboard → chọn sinh viên → xem risk score + 3 nguyên nhân + gợi ý can thiệp. Sau đó họ trả lời xem có hiểu và tin kết quả không. |
| Vì sao cách này rẻ?               | Chưa cần code thật, chưa cần backend thật. Có thể làm bằng Figma, Canva, Google Slides hoặc ảnh mockup.                                                       |
| Người test là ai?                 | 3-5 người đóng vai cố vấn học tập hoặc cán bộ đào tạo.                                                                                                        |
| Cần chuẩn bị gì?                  | 3 màn hình prototype, 2 output AI mẫu và checklist quan sát khi test.                                                                                         |
| Điều muốn học được                | Flow có dễ hiểu không, thông tin có đủ để cố vấn hành động không, người dùng có tin cảnh báo hơn không.                                                       |

---

# 5. Artifact cho cả 3 cách

## Artifact A: Storyboard + Interview

| Khung   | Nội dung                                                                                                                         |
| ------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Khung 1 | Cố vấn mở Mentor Mind vì cần kiểm tra danh sách sinh viên có nguy cơ bỏ học trong học kỳ này.                                    |
| Khung 2 | Dashboard hiển thị 12 sinh viên rủi ro cao, 25 sinh viên rủi ro trung bình và 80 sinh viên rủi ro thấp.                          |
| Khung 3 | Cố vấn chọn sinh viên Nguyễn Văn A vì risk score là 82%.                                                                         |
| Khung 4 | Hệ thống hiển thị 3 nguyên nhân chính: GPA giảm mạnh, vắng học nhiều, chưa hoàn thành học phí.                                   |
| Khung 5 | Hệ thống gợi ý cố vấn đặt lịch gặp sinh viên, hỏi nguyên nhân vắng học và chuyển thông tin tới bộ phận hỗ trợ tài chính nếu cần. |

### Câu hỏi interview cho Artifact A

| Câu hỏi                                                      | Mục đích                     |
| ------------------------------------------------------------ | ---------------------------- |
| Bạn có hiểu vấn đề mà cố vấn đang gặp phải không?            | Kiểm tra comprehension.      |
| Bạn có hiểu vì sao sinh viên Nguyễn Văn A bị cảnh báo không? | Kiểm tra phần giải thích AI. |
| Nếu bạn là cố vấn, bạn có tin cảnh báo này không? Vì sao?    | Kiểm tra trust.              |
| Gợi ý can thiệp có hợp lý không?                             | Kiểm tra usefulness.         |
| Bạn muốn thêm thông tin gì trước khi ra quyết định?          | Tìm điểm cần cải thiện.      |

---

## Artifact B: Wizard-of-Oz

### Hồ sơ sinh viên giả lập

| Trường dữ liệu       | Sinh viên 1     | Sinh viên 2     |
| -------------------- | --------------- | --------------- |
| Họ tên               | Nguyễn Văn A    | Trần Thị B      |
| GPA                  | 1.9             | 2.3             |
| Số buổi vắng         | 7 buổi / 4 tuần | 3 buổi / 4 tuần |
| Số môn trượt         | 4 môn           | 3 môn           |
| Học phí              | Chưa hoàn thành | Đã hoàn thành   |
| Tương tác với cố vấn | Thấp            | Thấp            |
| Risk score           | 82%             | 64%             |
| Mức rủi ro           | Cao             | Trung bình      |

### Output AI mô phỏng

| Câu hỏi                 | Điền                                                                                                                                                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Output cho Nguyễn Văn A | Sinh viên Nguyễn Văn A có risk score 82%, mức rủi ro cao. Nguyên nhân chính gồm GPA giảm mạnh, vắng học nhiều và chưa hoàn thành học phí. Gợi ý can thiệp là đặt lịch gặp trong tuần này, hỏi rõ nguyên nhân vắng học và chuyển thông tin tới bộ phận hỗ trợ tài chính nếu cần.            |
| Output cho Trần Thị B   | Sinh viên Trần Thị B có risk score 64%, mức rủi ro trung bình. Nguyên nhân chính gồm GPA giảm nhẹ trong 2 học kỳ liên tiếp, có 3 môn chưa đạt và ít tương tác với cố vấn. Gợi ý can thiệp là gửi email nhắc lịch tư vấn, đề xuất kế hoạch học lại môn chưa đạt và theo dõi lại sau 2 tuần. |
| Ghi chú an toàn         | Kết quả AI chỉ dùng để hỗ trợ tham khảo. Quyết định cuối cùng vẫn thuộc về cố vấn học tập hoặc phòng đào tạo.                                                                                                                                                                              |

### Cách chạy test Wizard-of-Oz

| Bước   | Nội dung                                                        |
| ------ | --------------------------------------------------------------- |
| Bước 1 | Cho người test xem danh sách sinh viên giả lập.                 |
| Bước 2 | Người test chọn một sinh viên muốn kiểm tra.                    |
| Bước 3 | Người làm dự án trả output AI đã chuẩn bị sẵn.                  |
| Bước 4 | Người test đọc output và chọn hành động tiếp theo.              |
| Bước 5 | Phỏng vấn người test về mức độ hiểu, tin tưởng và tính hữu ích. |

---

## Artifact C: Clickable Prototype

### Screen 1: Dashboard tổng quan

| Thành phần     | Nội dung hiển thị                                                              |
| -------------- | ------------------------------------------------------------------------------ |
| Tiêu đề        | Tổng quan rủi ro sinh viên                                                     |
| Bộ lọc         | Học kỳ, ngành, lớp, mức rủi ro                                                 |
| Thống kê chính | Tổng số sinh viên, số sinh viên rủi ro cao, trung bình, thấp                   |
| CTA chính      | Xem danh sách sinh viên rủi ro cao                                             |
| Mục tiêu       | Giúp cố vấn biết tình hình tổng quan và bắt đầu từ nhóm sinh viên cần ưu tiên. |

### Screen 2: Danh sách sinh viên rủi ro

| Thành phần     | Nội dung hiển thị                                                            |
| -------------- | ---------------------------------------------------------------------------- |
| Bảng sinh viên | Họ tên, mã sinh viên, lớp, GPA, số buổi vắng, trạng thái học phí, risk score |
| Badge rủi ro   | Cao / Trung bình / Thấp                                                      |
| Tìm kiếm       | Tìm theo tên hoặc mã sinh viên                                               |
| CTA chính      | Xem chi tiết                                                                 |
| Mục tiêu       | Giúp cố vấn chọn một sinh viên cụ thể để xem lý do cảnh báo.                 |

### Screen 3: Chi tiết sinh viên và gợi ý can thiệp

| Thành phần          | Nội dung hiển thị                                                              |
| ------------------- | ------------------------------------------------------------------------------ |
| Thông tin sinh viên | Họ tên, mã sinh viên, lớp, học kỳ                                              |
| Risk score          | Ví dụ: 82% - Rủi ro cao                                                        |
| 3 nguyên nhân chính | GPA giảm, vắng học nhiều, chưa hoàn thành học phí                              |
| Giải thích AI       | Mô tả ngắn vì sao hệ thống đưa ra cảnh báo                                     |
| Gợi ý can thiệp     | Gửi email, đặt lịch gặp, chuyển phòng hỗ trợ tài chính                         |
| CTA chính           | Đánh dấu đã liên hệ / Tạo lịch follow-up                                       |
| Ghi chú an toàn     | Kết quả AI chỉ dùng để hỗ trợ tham khảo. Quyết định cuối cùng thuộc về cố vấn. |

---

# 6. Test Plan chung

| Câu hỏi                        | Điền                                                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Sẽ test với ai?                | 3-5 người đóng vai cố vấn học tập, cán bộ đào tạo hoặc người hiểu nghiệp vụ quản lý sinh viên.                                              |
| Mỗi buổi test kéo dài bao lâu? | 10-15 phút cho mỗi người.                                                                                                                   |
| Người test sẽ làm gì?          | Xem artifact, tìm sinh viên rủi ro cao, đọc phần giải thích AI và chọn hành động can thiệp tiếp theo.                                       |
| Quan sát điều gì?              | Người test có hiểu risk score không, có hiểu 3 nguyên nhân chính không, có tin kết quả AI không và có biết bước tiếp theo cần làm gì không. |
| Ghi nhận phản hồi như thế nào? | Ghi lại câu trả lời, điểm gây khó hiểu, phần người test tin/không tin và đề xuất cải thiện.                                                 |

---

# 7. Success Metrics

| Metric        | Cách đo                                                                       | Mục tiêu                                                   |
| ------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Comprehension | Người test giải thích đúng vì sao sinh viên bị cảnh báo.                      | Ít nhất 4/5 người giải thích đúng 2/3 nguyên nhân chính.   |
| Trust         | Người test chấm mức độ tin tưởng từ 1-5.                                      | Điểm trung bình từ 4/5 trở lên.                            |
| Flow          | Người test tự tìm được sinh viên rủi ro cao và chọn được hành động tiếp theo. | Ít nhất 4/5 người hoàn thành mà không cần hướng dẫn nhiều. |
| Usefulness    | Người test thấy hệ thống hữu ích cho cố vấn.                                  | Điểm trung bình từ 4/5 trở lên.                            |
| Confusion     | Số điểm gây khó hiểu trong prototype.                                         | Không quá 2 điểm gây khó hiểu nghiêm trọng.                |

---

# 8. Present Board

## Board Title

**Mentor Mind - Test AI Explanation Before Building Full Product**

---

## Section 1: JTBD

| Nội dung        | Điền                                                                |
| --------------- | ------------------------------------------------------------------- |
| User            | Cố vấn học tập / cán bộ phòng đào tạo                               |
| Job             | Xác định sớm sinh viên có nguy cơ bỏ học để can thiệp kịp thời      |
| Pain point      | Dữ liệu rời rạc, khó ưu tiên sinh viên, không rõ nguyên nhân rủi ro |
| Desired outcome | Biết ai rủi ro cao, vì sao rủi ro và nên làm gì tiếp theo           |

---

## Section 2: Hypothesis

| Nội dung          | Điền                                                                                                                                                               |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Hypothesis        | Nếu Mentor Mind hiển thị risk score kèm 3 nguyên nhân chính và gợi ý can thiệp, thì cố vấn sẽ hiểu và tin tưởng cảnh báo hơn so với khi chỉ thấy phần trăm rủi ro. |
| Vì sao quan trọng | Đây là phần quyết định liệu cố vấn có dùng cảnh báo AI để hành động hay không.                                                                                     |
| Nếu sai           | MVP sẽ yếu vì AI output không đủ tin cậy hoặc không đủ actionable.                                                                                                 |

---

## Section 3: Current Approach

| Nội dung          | Điền                                                                           |
| ----------------- | ------------------------------------------------------------------------------ |
| Approach hiện tại | Nhập dữ liệu sinh viên thủ công, hệ thống đưa ra risk score hoặc mức cảnh báo. |
| Điểm yếu          | Risk score một mình chưa đủ giúp cố vấn hiểu và hành động.                     |
| Điều cần test     | Phần giải thích nguyên nhân và gợi ý can thiệp.                                |

---

## Section 4: 3 Cheap Tests

| Cách test              | Artifact                                     | Test điều gì?                                                      |
| ---------------------- | -------------------------------------------- | ------------------------------------------------------------------ |
| Storyboard + Interview | 5 khung mô tả cố vấn dùng Mentor Mind        | Test người dùng có hiểu vấn đề và giá trị của AI explanation không |
| Wizard-of-Oz           | Hồ sơ sinh viên giả lập + output AI thủ công | Test trust và actionability khi nhận output giống AI thật          |
| Clickable Prototype    | 3 màn hình prototype + 2 output mẫu          | Test flow, comprehension và trust                                  |

---

## Section 5: Decision

| Câu hỏi                 | Điền                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| Nên làm cách nào trước? | Storyboard + Interview trước vì rẻ nhất và nhanh nhất.                                     |
| Sau đó làm gì?          | Nếu storyboard cho tín hiệu tốt, tiếp tục test bằng Wizard-of-Oz hoặc Clickable Prototype. |
| Build thật khi nào?     | Chỉ build sâu hơn khi người test hiểu, tin và thấy output đủ hữu ích để hành động.         |

---

