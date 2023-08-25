# Julian Day

## Tổng quan

Ngày Julian (**Julian Day number** or Julian Day or JD for short) là số ngày liên tục kể từ **giữa trưa năm `-4712` tại đảo Greenwich**. Ví dụ `1977-04-26.4 = 2443259.9`.

> Note: Lưu ý rằng **không tồn tại** ngày **1582-10-05** đến **1582-10-14** do có sự thay đổi từ [lịch Julian](https://en.wikipedia.org/wiki/Julian_calendar) được sử dụng trước đó sang [lịch Gregorian](https://en.wikipedia.org/wiki/Gregorian_calendar) cho tới hiện tại.

> Note: Lưu ý là năm -4712 là năm 4713 trước công nguyên (4713. B.C.)

## Cách tính JD

Cách tính sau đúng với cả năm âm và năm dương. Ở chiều ngược lại, JD âm là không hợp lệ.

### Cách tính JD từ ngày dương lịch

Ref p.61. in Astronomical Algorithms.

## Modified Julian Day

Thi thoảng ta vẫn sử dụng MJD khi đề cập đến những vấn đề như yếu tố quỹ đạo của vệ tinh nhân tạo. MJD lấy điểm bắt đầu tại nửa đêm ngày 1858-10-17 trên đảo Greenwich. Do đó: $MJD = JD-2400000.5$

## Năm nhuận

- **Năm nhuận trong lịch Julian** là năm có 366 ngày và năm đó chia hết cho 4
- **Năm nhuận trong lịch Gregorian** tương tự như trong lịch Julian, tuy nhiên, đối với những năm thế kỷ phải chia hết cho 400 mới là năm nhuận. VD. Năm 1600 là năm nhuận nhưng năm 1900 không phải năm nhuận
