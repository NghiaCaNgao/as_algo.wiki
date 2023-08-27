# Iteration

**Iteration** bắt nguồn từ tiếng Latin, có nghĩa là lặp lại các thao tác tính toán nhiều lần, cho đến khi đạt được kết quả mong muốn. Nhìn chung sau mỗi bước lặp thì giá trị thu được sẽ tiến sát đến kết quả mong muốn.
Phương pháp này được sử dụng khi không có cách tính trực tiếp ra kết quả (Ví dụ giải phương trình bậc 5,...).

Các bài toán sử dụng vòng lặp yêu cầu có một giá trị làm điểm xuất phát, giá trị đó thông qua một (hoặc một tập) công thức để thu được một giá trị khác tốt hơn giá trị xuất phát. Lặp lại quá trình đến khi thu kết quả có độ chính xác mong muốn.

Sử dụng vòng lặp phụ thuộc vào công thức và giá trị xuất phát. Vì vậy, việc lựa chọn công thức và giá trị xuất phát hợp lý là điều rất quan trọng. Chúng ta không thể áp dụng máy móc, một kiểu cho các bài toán khác nhau hoặc thâm chí là gần như tương tự nhau.

### Test on "smaller than"

Thông thường chúng ta đặt điều kiện kết thúc khi kết quả của 2 lần lặp liền nhau là giống nhau. Tuy nhiên, đối với một số bài toán, tùy theo kiến trúc và ngôn ngữ lập trình mà kết quả không thể hội tụ, dù kết quả của 2 lần liên tiếp gần như bằng nhau.

Để giải quyết vấn đề này, thay vì đặt điều kiện dừng là **"khi 2 kết quả liên tiếp bằng nhau"**, chúng ta đổi thành **"khi 2 kết quả liên tiếp sai khác nhau một khoảng (rất nhỏ, ví dụ: 10^-10)"**.

### The binary search

Có một số hàm rất dễ chứng minh được nó luôn hội tụ trong một khoảng thời gian nhất định để đạt được độ chính xác mà ngôn ngôn lập trình cho phép. Chúng ta sử dụng **Binary search** để tìm đến kết quả chính xác thay vì lần lượt tìm được một giá trị tốt hơn giá trị cũ.
