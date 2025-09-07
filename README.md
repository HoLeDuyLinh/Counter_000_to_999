# Counter 000 to 999

## Mô tả dự án
Đây là một mô phỏng bộ đếm kỹ thuật số từ 000 đến 999, được thực hiện bằng phần mềm Proteus 8 Professional. Mạch cho phép đếm tăng hoặc giảm dần, điều khiển thông qua một công tắc.

## Các thành phần chính
*   **IC 555 Timer**: Tạo xung clock.
*   **IC 74LS190 (Up/Down Counter)**: Bộ đếm BCD đồng bộ lên/xuống.
*   **IC 74LS47 (BCD to 7-Segment Decoder)**: Giải mã tín hiệu BCD sang tín hiệu điều khiển LED 7 đoạn.
*   **LED 7 đoạn (Common Anode)**: Hiển thị giá trị đếm.
*   **Công tắc (SW-SPOT)**: Điều khiển chế độ đếm (tăng/giảm).
*   **Điện trở (Resistors), Tụ điện (Capacitors)**: Các linh kiện phụ trợ khác.

## Hướng dẫn sử dụng
Mạch được thiết kế để mô phỏng hoạt động của một bộ đếm ba chữ số.
*   **Chế độ đếm tăng dần**: Khi công tắc ở **vị trí 1**, bộ đếm sẽ tăng dần từ 000 lên 999.
*   **Chế độ đếm giảm dần**: Khi công tắc ở **vị trí 2**, bộ đếm sẽ giảm dần từ 999 xuống 000.

## Phần mềm yêu cầu
*   **Proteus 8 Professional**: Để mở và chạy mô phỏng mạch điện tử này.
