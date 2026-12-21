# Kiểm thử WristNav

Các bước từ README gốc phản ánh giao diện của từng phiên bản. Xem [kết quả thiết bị](REDMI_WATCH_RESEARCH.md) và [cách chạy](SETUP.md). Không công khai địa chỉ cá nhân hoặc khóa dịch vụ.

## Bản đồ và vòng đời phiên

### Kiểm thử Phase 4.1 bằng Expo Go

1. Chạy `npm.cmd ci` và `npm.cmd start -- --clear` trên Windows, rồi quét QR bằng iPhone. Tính tuyến có vài khúc cua, bật **Mô phỏng GPS**, chọn 36 km/h và bắt đầu dẫn đường.
2. Kiểm tra đoạn đã đi thành xám và phần còn lại xanh trong hai theme. Thử một tuyến có vòng xuyến hoặc tự giao nhau, rồi bật các chế độ mô phỏng GPS nhiễu và lệch tuyến để xem ranh giới không lùi và tuyến mới bắt đầu ở 0.
3. Khi đang mô phỏng, đưa Expo Go xuống nền vài giây rồi quay lại. Phiên phải tự tiếp tục với bước di chuyển bình thường, không nhảy vị trí hay dồn thông báo. Lặp lại vài lần. Sau **Tạm dừng** hoặc **Kết thúc**, quay lại ứng dụng và xác nhận phiên không tự chạy. Phiên mô phỏng giữ trong bộ nhớ khi iOS suspend, nên cần khởi tạo lại nếu iOS kết thúc tiến trình hoặc bạn buộc đóng Expo Go.
4. Kiểm tra hồi quy Watch Lab bằng dữ liệu mô phỏng trên Expo Go. Quét BLE, FDAB và GATT thật cần bản standalone. GPS nền thực tế chưa được xác minh đầy đủ ngoài thực địa.

Để kiểm tra trên iPhone, tính tuyến có hai hoặc ba phương án chung một đoạn đường. Chạm luân phiên trên bản đồ và danh sách, đổi giữa Sáng và Tối, rồi bắt đầu dẫn đường và thử mô phỏng lệch tuyến. Kiểm tra đường xanh liền mạch, tuyến đang chọn khớp với danh sách và tuyến tính lại xuất hiện khi hoàn tất.

Để kiểm tra hotfix, bắt đầu một tuyến, ghi lại thời gian còn lại, rồi mở **Cài đặt** và đổi lần lượt **Sáng**, **Tối**, **Hệ thống**. Chuyển qua **Đồng hồ** và trở lại **Bản đồ**. Xác nhận tuyến đã chọn vẫn còn, tiến độ tiếp tục cập nhật và chỉ dẫn không gửi lại từ đầu. Thử cả GPS thật và mô phỏng. Lặp lại sau khi bấm **Tạm dừng** để xác nhận cần thao tác **Tiếp tục**. Sau đó đưa Expo Go xuống nền và kiểm tra hành vi tạm dừng.

V0.3.3 và V0.3.4 đã được người dùng kiểm thử trên iPhone. Với hotfix, chạm ghim đỏ để mở callout, xoay và thu phóng bản đồ, kéo bảng ở cả ba mức, rồi kiểm tra nút định vị và attribution. Thử GPS đứng yên, GPS đang di chuyển, mô phỏng 12/36/60 km/h, tín hiệu nhiễu hoặc mất tín hiệu và tạm dừng/tiếp tục. Kiểm tra lại trên bản IPA đã ký sau khi có bản build đầu tiên.

Kiểm thử trên iPhone với cả **Tối** và **Sáng**. Đổi theme khi đang dẫn đường và kiểm tra tiến độ vẫn tiếp tục. Thử bàn phím, Dynamic Type lớn, Reduce Motion, ba mức bảng và vị trí nhãn Apple Maps/OpenStreetMap trên màn hình nhỏ. Khi dẫn đường, kiểm tra thông tin rẽ và nút tạm dừng/kết thúc. Trong tab **Đồng hồ**, chạy lại bài thử gửi sau 10 giây.

## Chọn tuyến và thông báo

Để kiểm tra trên iPhone và Redmi Watch 5 Active, chọn một tuyến thay thế rồi chạy mô phỏng ở 12, 36 và 60 km/h. Chọn một tuyến có hai ngã rẽ gần nhau để xem nội dung gộp, rồi thử lệch tuyến hoặc kết thúc trong lúc có thông báo chờ. Kiểm tra lại cả hình học đang hiển thị trên Apple Maps, nội dung xuất hiện trên đồng hồ và nhật ký yêu cầu iOS. Màn hình Cài đặt hiển thị bản V0.3.0.1. Metadata iOS dùng phiên bản `0.3.0` và build `1`. [Định dạng phiên bản iOS](https://developer.apple.com/help/glossary/version-number/)

### Kiểm thử V0.3.0 trên Windows và iPhone

1. Chạy `npm.cmd ci` rồi `npm.cmd start -- --clear`. Mở URL Expo Go trên iPhone, cấp quyền thông báo trong tab Kiểm tra đồng hồ và thử gửi ngay trước khi thử dẫn đường.
2. Tính tuyến như V0.2.1. Bấm **Bắt đầu dẫn đường**. Xem tốc độ, hướng GPS, chỉ dẫn và thời gian đến. Kéo bản đồ để tắt theo vị trí. Bấm **Vị trí của tôi** để tiếp tục theo vị trí. Kiểm tra tạm dừng, tiếp tục và kết thúc.
3. Để thử tại nhà, bật **Mô phỏng GPS** trong Cài đặt rồi quay lại tuyến đã tính. Chọn tốc độ và bấm bắt đầu. Chế độ mô phỏng dùng tuyến đã chọn, bỏ qua GPS thật trong phiên mô phỏng và tính lại tuyến bằng provider cục bộ. Đổi chế độ sang lệch tuyến, GPS nhiễu hoặc mất GPS trong Cài đặt, rồi quay lại Bản đồ và bấm **Tiếp tục**. Chọn lại **Dọc tuyến** sau khi thử lệch tuyến. Thông báo mô phỏng có tiền tố **MÔ PHỎNG**.
4. Kiểm tra nhật ký cho sự kiện bắt đầu, tới gần ngã rẽ, tính lại và tới đích. Trạng thái trong nhật ký xác nhận kết quả từ iOS. Quan sát riêng Redmi Watch 5 Active để xác nhận chuyển tiếp. Thử khóa máy rồi mở lại, dùng **Tiếp tục** để khôi phục dẫn đường. Có thể bật **Giữ màn hình sáng** trong Cài đặt.

## Tìm địa chỉ

Kiểm thử thực tế còn cần chạy trên iPhone với key riêng cho các truy vấn `đại học sài gòn`, `dai hoc sai gon`, `đại học sài gòn an dương vương`, `273 An Dương Vương, Phường Chợ Quán, TP.HCM`, `Chợ Bến Thành`, `Landmark 81`. Kiểm tra địa chỉ cơ sở chính Đại học Sài Gòn là 273 An Dương Vương, Phường Chợ Quán, TP.HCM. Môi trường triển khai chưa có Geoapify key và iPhone để xác minh chất lượng các kết quả này.

## Thử trên iPhone và Redmi Watch 5 Active

1. Ghép đôi đồng hồ bằng Mi Fitness. Trong Mi Fitness, bật **Thông báo ứng dụng** và cho phép Expo Go nếu có mục chọn từng ứng dụng.
2. Trong **Cài đặt > Bluetooth** trên iPhone, bấm **ⓘ** cạnh đồng hồ và bật **Chia sẻ thông báo hệ thống**. Tắt chế độ Không làm phiền trên đồng hồ, và tạm tắt chế độ Tập trung trên iPhone trong lúc thử.
3. Mở tab **Kiểm tra đồng hồ**, bấm **Xin quyền** rồi chọn **Cho phép**. Nếu trước đó đã từ chối, bấm **Mở Cài đặt**. Trong **Cài đặt > Thông báo > Expo Go**, kiểm tra các mục Màn hình khóa, Trung tâm thông báo và Biểu ngữ. Xiaomi hướng dẫn đặt **Hiển thị bản xem trước** thành **Luôn luôn** trong lúc kiểm tra. [Hướng dẫn thông báo cho Redmi Watch 5 Active của Xiaomi](https://www.mi.com/global/support/faq/details/KA-484864/)
4. Khi WristNav đang mở, bấm lần lượt **Rẽ trái**, **Rẽ phải**, **Đi thẳng**, **Quay đầu** và **Đã đến điểm đến**. Đối chiếu nội dung từng thông báo trên iPhone.
5. Bấm **Gửi sau 10 giây** rồi khóa iPhone ngay. Sau khoảng 10 giây, kiểm tra thông báo trên màn hình khóa iPhone và mở danh sách thông báo của đồng hồ để đối chiếu nội dung. Nếu chỉ iPhone hiển thị, ghi lại kết quả đó. Có thể thử một thông báo thông thường từ ứng dụng khác đã bật trong Mi Fitness để kiểm tra đường chuyển tiếp.

**Cách đọc nhật ký.** Mỗi mục thành công ghi thời điểm iOS chấp nhận yêu cầu và mã thông báo. Với bài thử trễ, iOS giữ lịch gửi khi iPhone khóa màn hình. Hãy quan sát riêng iPhone và đồng hồ để xác nhận thông báo thực sự xuất hiện. Nhật ký giữ 30 mục gần nhất trong phiên và được đặt lại khi khởi động lại dự án. [Tài liệu thông báo cục bộ của Expo SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/notifications/)

## Kiểm tra mã nguồn

```powershell
npm.cmd run typecheck
npm.cmd run lint
npm.cmd test
npm.cmd run check:deps
npx.cmd expo-doctor
npm.cmd run bundle:ios
```

`bundle:ios` kiểm tra bước đóng gói JavaScript cho iOS bằng Metro trên Windows. Bài thử hiển thị và chuyển tiếp thông báo cần iPhone và Redmi Watch 5 Active thật.
