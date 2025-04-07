# Flash
**Flash** là loại bộ nhớ không bay hơi, thường được dùng là cơ sở hệ thống khởi động (chứa firmware và bootloader - nếu có)

Tương tự flash cũng như các bộ nhớ không bay hơi khác như EEPROM, ... nhưng cơ chế của Flash là lưu trữ dữ liệu theo từng block, phù hợp cho việc lưu các đoạn mã, chương trình mặc định của hệ thống
## Flash trong STM32F1
*Flash sẽ được chia thành các Page để dễ dàng quản lý.
* Mỗi page có kích thước là 1KB.
* Trước khi ghi phải xoá. Mỗi lần xoá, cả page sẽ bị xoá trắng (0xFF).
* Khi ghi dữ liệu, chỉ có thể ghi từ Halfword (16-bit) đến 1 word (32-bit) tại một thời điểm.
* Flash có giới hạn về số lần xóa/ghi
## Flash Function (STM32)
* Các hàm LOCK, UNLOCK Flash:
```
void FLASH_Unlock(void): Hàm này Unlock cho tất cả vùng nhớ trong Flash.
void FLASH_UnlockBank1(void): Hàm này chỉ Unlock cho Bank đầu tiên.
void FLASH_UnlockBank2(void): Unlock cho Bank thứ 2.
void FLASH_Lock(void): Lock bộ điều khiển xóa Flash cho toàn bộ vùng nhớ Flash.
void FLASH_LockBank1(void) và void FLASH_LockBank2(void): Lock bộ điều khiển xóa Flash cho Bank 1 hoặc 2.
```
* Các Hàm xóa Flash:
~~~
FLASH_Status FLASH_EraseAllBank1Pages(void): Xóa tất cả các Page trong Bank 1 của Flash. 
FLASH_Status FLASH_EraseAllBank2Pages(void): Xóa tất cả các Page trong Bank 2 của Flash. 
FLASH_Status FLASH_EraseAllPages(void): Xóa toàn bộ Flash.
FLASH_Status FLASH_ErasePage(uint32_t Page_Address): Xóa 1 page cụ
thể trong Flash, cụ thể là Page bắt đầu bằng địa chỉ Page_Address
~~~
# Bootloader
**Bootloader** là phần mềm nhỏ khởi động đầu tiên khi hệ thống bật nguồn, đóng vai trò tải hệ điều hành hoặc firmware vào bộ nhớ để thực thi. Nó có mặt trong cả hệ thống máy tính và vi điều khiển. 
## Chức năng chính của Bootloader
1. **Kiểm tra phần cứng ban đầu**
    - Kiểm tra và khởi tạo bộ nhớ RAM, bộ nhớ lưu trữ, các thiết bị ngoại vi cần thiết.
2. **Nạp hệ điều hành hoặc firmware**
    - Trong máy tính: Nạp hệ điều hành từ ổ cứng, SSD hoặc thiết bị lưu trữ khác vào RAM.
    - Trong vi điều khiển: Nạp firmware từ bộ nhớ Flash vào RAM và khởi chạy.
3. **Cung cấp chế độ cập nhật firmware**
    - Bootloader trong vi điều khiển thường có chế độ để cập nhật firmware mới qua UART, USB, SPI, I2C hoặc OTA (Over-the-Air).
4. **Bảo mật hệ thống**
    - Một số bootloader có tính năng xác thực chữ ký số để đảm bảo chỉ chạy phần mềm đáng tin cậy (Secure Boot).
## Cách hoạt động của Bootloader
* Sau khi Reset thì vi điều khiển nhảy đến Reset_Handler() mặc định nhảy đến hàm main() của chương trình Boot. 
* Chương trình Boot sẽ khởi tạo lại MSP bằng cách lấy dữ liệu từ ô nhớ đầu tiên của nơi lưu chương trình Application.
 * Gọi hàm Bootloader(), hàm này sẽ set thanh ghi SCB_VTOR theo địa chỉ App muốn nhảy đến, SCB➔VTOR = Firmware address. 
* Nhảy đến ô nhớ tiếp theo, chính là Reset_Handler của chương trình Application.
 * Bây giờ Firmware mới bắt đầu chạy và Vi xử lý đã nhận diện Reset_Handler() ở địa chỉ mới nên dù có nhấn nút Reset thì nó vẫn chạy trong Application