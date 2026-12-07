Trước khi sửa, chạy npm test cho kết quả # tests 0, # fail 0. Nguyên nhân là package.json tìm các file *.spec.js, trong khi ba file test thực tế có đuôi *.test.js. Vì vậy, không có test nào được chạy.

Sau lần sửa thứ nhất, đổi lệnh test trong package.json thành node --test test/*.test.js. Chạy lại npm test được # tests 4, # pass 3, # fail 1. Test kiểm tra tiêu đề thất bại vì renderTitle chưa truyền now vào hàm overdue.

Sau lần sửa thứ hai, chỉ sửa src/render.js để gọi overdue(tasks, now). Chạy lại npm test được # tests 4, # pass 4, # fail 0; tiêu đề lúc 09:00 ngày 07/12 là “Việc của nhóm · 1 quá hạn”.

Câu “không có test nào lỗi” của agent đúng vì số test thất bại là 0, nhưng chưa đủ để nhận bài vì thực tế cũng không có test nào được chạy (# tests 0). Chỉ khi chạy đủ 4 test và cả 4 đều qua mới có căn cứ xác nhận kết quả.