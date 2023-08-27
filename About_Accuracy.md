# About Accuracy

## Độ chính xác trong các bài toán

Độ chính xác trong tính toán **phụ thuộc vào mục đích của bài toán** đó là gì.

- Ví dụ, sai số 0.001 hoặc 0.01 độ là đủ để tính vị trí của một hành tinh nhằm xét thời gian mọc hoặc lăn của hành tinh đó tại một vị trí cho trước. (Chỉ dẫn đễn sai số 2.4s)
- Ví dụ, sai số nhỏ hơn 1 độ giây lại rất quan trọng nếu nó được dùng đề tính toán sự che khuất (occultation) của một ngôi sao nhỏ bé.

Việc phải tính toán để có được độ chính xác cao mất nhiều thời gian và tốn tài nguyên. Thậm chí phải thay đổi cả công thức tính, dẫn tới chương trình trở nên phức tạp hơn. Vì vậy, nó là vô nghĩa với ứng dụng chỉ yêu cầu tính toán xấp xỉ.

## Độ chính xác của máy tính

Độ chính xác của máy tính là một vấn đề phức tạp. Ngôn ngữ lập trình làm việc với một hữu hạn các số có nghĩa (không phải số thập phân), nếu biểu diễn của số đó nằm ngoài giới hạn, nó sẽ bị làm tròn để phù hợp với khả năng lưu trữ.

Điều này không phải là một vấn đề lớn khi tính toán thông thường, song đối với tính toán thiên văn, các con số tham gia vào quá trình tính toán thường rất lớn hoặc rất nhỏ, dẫn đễn sai sót trong kết quả cuối cùng.

- Ví dụ, xét công thức:
  $$L' = 218.3164477 + 481267.88123421.T - 0.0015786 T^2 + 0.0000019 T^3$$

  Nếu $T=0.4 \rightarrow L' =  192725\rlap{.}^\circ469 \rightarrow L' = 125\rlap{.}^\circ469$. Đây là kết quả đúng khi máy tính sử dụng 9 chữ số có nghĩa.

  Nếu $T=0.4 \rightarrow L' =  192725\degree \rightarrow L' = 125\degree$. Đây là kết quả sai khi máy tính sử dụng 6 chữ số có nghĩa.

Đô chính xác mà chúng ta tính được bằng hàm **`internalAccuracy`** chỉ áp dụng với các phép toán thông thường, đối với hàm lượng giác, chúng ta cần sử dụng hàm **`trigonometricAccuracy`**

Có hai hình thức để biểu diến số trong máy tính: **BCD Binary Coded Decimal** và **Binary**:

- BCD: Mỗi chữ số của một số được lưu trữ độc lập, vì vậy nó có thể biểu diễn được chính xác con số.
- Binary: Biểu diễn các con số bằng sự kết hợp của lũy thừa 2, tuy nhiên nó không thể biểu diễn các con số mà không có cách kết hợp thỏa mãn.

Nhìn chung thì Binary được cài đặt trong máy tính hiện nay hoạt động nhanh hơn nhưng thiếu sự chính xác hơn so với BCD.

Sự sắp xếp các phép toán cũng ảnh hưởng đến sự chính xác. Ví dụ
$$2 + 0.2 + 0.2 + 0.2 + 0.2 + 0.2 - 3 = 8,88.10^{16}$$
Nhưng trong cùng máy tính đó:
$$0.2 + 0.2 + 0.2 + 0.2 + 0.2 +2 - 3 = 0$$

## Làm tròn kết quả cuối cùng

Kết quả nên được làm tròn đúng cách và có ý nghĩa rõ ràng. Thông thường ta làm tròn đến giá trị gần nó nhất. Ví dụ 15.88 được làm tròn thành 16.

Tuy nhiên với ngày tháng là một ngoại lệ. Ví dụ: ngày 15.88 tháng Ba thuộc ngày 15 tháng Ba, nên khi làm tròn, nó phải làm tròn xuống ngày 15 tháng Ba.

Cũng chỉ nên giữ lại các chữ số thể hiện rõ ý nghĩa. Ví dụ ta có công thức:
$$ m = -8.93 + 5 log_r\Delta$$
Giả sử, tại một thời điểm, ta có $r = 5.417149$ và $\Delta = 5.125382$, do đó $m = -1.712514898$. Rõ ràng, việc giữ tất cả các số thập phân là không cần thiết và thậm chí gây nên hiểu nhầm về độ chính xác của kết quả này. Do hằng số $-8.93$ có sai số là $0.01$ nên kết quả cũng có sai số $0.01$.

Quá trìn làm tròn nên là bước cuối cùng sau khi tính toán chứ không phải thực hiện ngay khi bắt đầu hoặc trong quá trình tính toán.

_Right ascensions and declinations_:
$$24h \sim 360\degree; 1h \sim 15\degree; 1m \sim 15'; 1s \sim 15''$$

> Note: **Số không cuối cùng có thể rất quan trọng**, nó thể hiện mức độ chính xác của con số. Ví dụ: 18.0 thực tế là một số nào đó tong khoảng 17.95 đến 18.05, trong khi đó 18 thực tế là một số nào đó trong khoảng 17.5 đến 18.5
