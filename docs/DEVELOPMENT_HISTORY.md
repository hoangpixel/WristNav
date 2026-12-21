# WristNav v0.3.4.2

Các ghi chú từ README trước OSS1 được giữ theo từng giai đoạn. Xem [CHANGELOG](../CHANGELOG.md) để tra phiên bản, [kiểm thử](TESTING.md) để tái lập và [thiết lập](SETUP.md) để chạy trên iPhone.

## Nhánh nghiên cứu WristNav V0.4.0

Từ tab **Đồng hồ**, bật **Watch Lab** để xem giao diện dẫn đường mẫu và thử chẩn đoán BLE. Lab mặc định tắt. Expo Go chỉ dùng dữ liệu mô phỏng. Quét thật cần bản standalone có module CoreBluetooth, iPhone cấp quyền và lệnh quét do người dùng bấm. Luồng thông báo đang hoạt động vẫn dùng iOS và Mi Fitness. Xem [kết quả đối chiếu firmware 2.2.111 và kịch bản kiểm thử](REDMI_WATCH_RESEARCH.md).

Phase 2 thêm **Tra cứu FDAB**, tách riêng với quét quảng bá. Công cụ chỉ hỏi iOS về thiết bị đang kết nối có dịch vụ GATT khớp. Xem tài liệu nghiên cứu để hiểu vì sao lượt tra cứu có thể rỗng và vì sao kết quả khớp chưa chứng minh hỗ trợ dẫn đường native. IPA nghiên cứu chờ phê duyệt.

Phase 4 ghi nhận **Tra cứu FDAB** đã trả đúng tên Redmi Watch 5 Active hai lần trên iPhone thật, khi Mi Fitness kết nối. Watch Lab bổ sung **GATT Discovery** theo lựa chọn và xác nhận của người dùng, chỉ liệt kê metadata. Bản chứa thay đổi này chưa build IPA. Xem [kịch bản thử và cách dừng discovery](REDMI_WATCH_RESEARCH.md#thao-tác-gatt-discovery).

## Hiển thị tuyến và bản đồ

Tuyến được chọn trên Apple Maps hiển thị màu xanh với nét 8 pt và viền theo theme. Tuyến thay thế hiện màu xám với nét 5 pt ở phần đường riêng. Các đoạn đường chung chỉ tô xanh theo tuyến đã chọn. Chạm phần đường riêng hoặc chọn trong danh sách để đổi tuyến. Khi dẫn đường, bản đồ chỉ hiển thị tuyến đang dùng.

Từ V0.3.4.1, WristNav giữ phiên dẫn đường, GPS hoặc mô phỏng, ETA và thông báo khi chuyển giữa **Bản đồ**, **Đồng hồ** và **Cài đặt**, kể cả lúc đổi giao diện. Phiên GPS thật ở tiền cảnh cần bấm **Tiếp tục** nếu Expo Go xuống nền. Từ Phase 4.1, phiên mô phỏng đang chạy tự tiếp tục khi trở lại ứng dụng. Bản iOS độc lập tiếp tục dẫn đường GPS thật trong nền nếu phiên đã bật GPS nền và được cấp quyền **Luôn luôn**.

Màn hình **Cài đặt** hiển thị `0.3.4.2`. Metadata iOS dùng phiên bản `0.3.4` và build `7`. [Định dạng phiên bản iOS](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleshortversionstring)

Trên bản đồ, vòng xanh đánh dấu vị trí GPS. Mũi tên chỉ xuất hiện khi mẫu GPS còn mới, đủ chính xác và cho thấy người dùng đang di chuyển với hướng hợp lệ. Khi đứng yên, marker là chấm xanh. Nếu vị trí cuối vẫn còn khi tín hiệu yếu, marker mờ đi. Ghim đỏ mở tên và địa chỉ khi chạm. Ghim cam đánh dấu điểm trung gian.

Bảng dẫn đường giữ quãng đường, thời gian còn lại dự kiến và tốc độ ngay cả ở mức thu gọn. Có giờ đến dự kiến khi engine có dự báo đáng tin cậy. Khi tạm dừng, bảng ghi rõ quãng đường và thời gian là số liệu lúc tạm dừng. Tốc độ để trống bằng dấu gạch ngang cho đến khi có mẫu GPS mới sau khi tiếp tục. GPS đứng yên hiển thị `0 km/h`.

WristNav mở ở chế độ **Tối** khi cài mới. Trong **Cài đặt → Giao diện**, chọn **Tối**, **Sáng** hoặc **Hệ thống**. Lựa chọn lưu trên iPhone và áp dụng ngay trong phiên dẫn đường.

Kéo tay nắm bảng lộ trình để thu gọn, mở ở mức trung bình hoặc mở rộng. Có thể bấm tay nắm hoặc dùng thao tác tăng/giảm của VoiceOver. Chạm tuyến trên bản đồ hoặc thẻ tuyến để chọn. Nút **Bắt đầu dẫn đường** nằm ở chân bảng. Xem bước, xem lại tuyến, điểm trung gian và tính lại nằm trong **Tùy chọn tuyến**. Bản độc lập cho chọn tiền cảnh hoặc GPS nền khi bắt đầu. Tab **Đồng hồ** có xem trước chỉ dẫn và nhật ký mở rộng.

## GPS nền và bản độc lập

V0.3.2 bổ sung cấu hình bản iOS độc lập và dẫn đường nền từ v0.3.1. Người dùng đã thử v0.3.0.1 tại commit `94b9911` trên iPhone với Redmi Watch 5 Active M2351W1, Xiaomi HyperOS V2.2.111. Bản độc lập mới cần kiểm thử riêng sau khi ký bằng AltStore.

**Tình trạng xác minh.** Kiểm thử mã bao gồm khôi phục checkpoint, sắp xếp lô GPS theo timestamp, chống gửi trùng, từ chối hoặc thu hồi quyền và kết thúc giữa lúc tính lại tuyến. Cấu hình Expo có bundle ID đúng, `UIBackgroundModes` chứa `location` và entitlement rỗng. Cấu hình dùng thông báo cục bộ, không thêm entitlement APNs. Chưa chạy build native vì workflow mới chỉ nằm trên nhánh PR và hạn mức chưa được xác nhận. Chưa có IPA hay kết quả thử AltStore, quyền Always, GPS nền và nhận thông báo sau khi ký trên iPhone thật. Nếu quyền Luôn luôn không khả dụng sau khi ký, dùng chế độ tiền cảnh trong lúc chẩn đoán. [Apple về GPS nền](https://developer.apple.com/documentation/corelocation/handling-location-updates-in-the-background) · [Apple Personal Team](https://developer.apple.com/help/account/basics/about-your-developer-account/)

## V0.3.0 và dẫn đường tiền cảnh

V0.3.0 dẫn đường khi iPhone đang mở WristNav ở tab Bản đồ. Engine chiếu GPS lên từng đoạn tuyến để tính tiến độ, khoảng cách đến thao tác và ETA. Khi GPS cũ, sai số lớn hoặc chưa đủ tin cậy, ứng dụng ẩn chỉ dẫn và chờ GPS. Khi lệch tuyến đủ lâu, WristNav yêu cầu Valhalla tính lại với profile xe máy. Điểm khởi hành cho lần tính lại là GPS hiện tại và điểm đích giữ theo lựa chọn ban đầu. Cooldown tối thiểu 15 giây, có thể tăng bằng `EXPO_PUBLIC_REROUTE_COOLDOWN_MS`. Khi máy chủ giới hạn hoặc lỗi, ứng dụng chờ theo thời gian máy chủ yêu cầu và tăng thời gian giữa các lần thử.

Expo Go hỗ trợ dẫn đường tiền cảnh và giữ phiên khi chuyển tab trong WristNav. Phiên GPS thật tạm dừng khi Expo Go xuống nền. Mô phỏng tiếp tục khi trở lại tiền cảnh theo hành vi Phase 4.1. Ước tính tiến độ và phân biệt đường song song cần được thử ngoài đường trên thiết bị thật. [Tài liệu Expo Location](https://docs.expo.dev/versions/v58.0.0/sdk/location/)

### Phiên GPS nền trên iOS

Tác vụ vị trí ở cấp module cấp nguồn tọa độ duy nhất trong phiên nền. Giao diện theo dõi tiến độ từ cùng phiên. Checkpoint cục bộ chứa tuyến, tiến độ, điểm trung gian chưa qua, phiên bản tuyến, trạng thái tính lại và khóa thông báo đã xử lý. Sau khi khôi phục, engine chờ GPS đáng tin cậy trước khi tiếp tục. Ứng dụng không lưu lịch sử GPS. Khi tạm dừng, đến đích hoặc kết thúc, subscription nền được dừng.

## V0.2.1 và tìm địa chỉ

V0.2.1 bổ sung gợi ý Geoapify sau 3 ký tự với debounce 400 ms, tối đa 6 kết quả trong Việt Nam. Tên và địa chỉ hiển thị lấy từ kết quả API. Bấm chọn một kết quả để xác nhận điểm đến. Nút Tìm cũng hiển thị danh sách. Bật **Cho phép ưu tiên tìm gần tôi** nếu bạn đồng ý gửi GPS hiện tại tới Geoapify để xếp hạng kết quả.

Khi thiếu key, nút Tìm dùng geocoding iOS rồi reverse geocode từng kết quả để xác minh mã quốc gia VN. Bạn cũng có thể nhấn giữ bản đồ để chọn tọa độ. Điểm ghim thủ công hiển thị tọa độ để người dùng kiểm tra. Điểm đến cách GPS hơn 50 km cần xác nhận trước mỗi lần tính tuyến. Độ lệch điểm đầu/cuối tuyến trên 150 m được cảnh báo trên màn hình.

Các nút **Vị trí của tôi**, **Xem điểm đến** và **Xem toàn tuyến** giúp điều chỉnh camera. Toàn tuyến bao gồm hình học Valhalla cùng hai tọa độ đã yêu cầu. Quyền và các bài thử thông báo nằm trong tab Kiểm tra đồng hồ.

Các test tự động dùng dữ liệu kiểm thử để kiểm tra debounce, request cũ, lọc quốc gia, tọa độ, xác nhận khoảng cách, đổi/xóa điểm đến và route, camera và độ lệch endpoint. Kiểm thử native cần xác nhận ghim đỏ ngay sau khi chọn, callout tên/địa chỉ, ghim còn hiển thị sau cập nhật GPS, kéo/zoom, tính tuyến và chuyển tab.

WristNav lập lộ trình xe máy trên iPhone và gửi thử từng bước dưới dạng thông báo cục bộ để iOS có thể chuyển tiếp qua Bluetooth sang Redmi Watch 5 Active. Giao diện dùng tiếng Việt và tự chuyển sáng/tối theo iOS.

Dự án dùng Expo SDK 58, React Native và TypeScript. Trên iPhone, `react-native-maps` hiển thị Apple Maps mặc định trong Expo Go. Quyền vị trí và thông báo thuộc về **Expo Go**. V0.2 dùng Valhalla để tính tuyến và chỉ theo dõi GPS khi ứng dụng ở tiền cảnh và tab Bản đồ đang mở. [React Native Maps trong Expo SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/map-view/)

V0.2 chưa theo dõi GPS nền, chưa tự gửi thông báo khi đến ngã rẽ và chưa tự tính lại lộ trình khi lệch tuyến.

## Thông báo trên đồng hồ thật

**Kết quả V0.1 trên thiết bị thật, ngày 17/12/2026.** Redmi Watch 5 Active M2351W1, Xiaomi HyperOS V2.2.111 và iPhone chạy Expo Go đã nhận thông báo cục bộ cả khi iPhone khóa màn hình. Đồng hồ rung, tự sáng màn hình và hiển thị tiếng Việt chính xác. Ký tự mũi tên `↱` có thể bị lỗi font. Gửi thử bước lộ trình V0.2 dùng chữ và dấu câu thông thường. [Commit V0.1](https://github.com/hoangpixel/WristNav/commit/f536a05357f6a1b0c79fcda8917ceb85a5e6bb35)

## Cấu trúc

| Đường dẫn | Vai trò |
| --- | --- |
| `index.ts`, `app.json` | Điểm vào và cấu hình Expo |
| `src/App.tsx`, `src/screens/`, `src/ui/` | Điều hướng, màn hình, bản đồ, bảng lộ trình và màu sắc |
| `src/data/scenarios.ts` | Nội dung các bài thử |
| `src/hooks/` | GPS tiền cảnh, tìm địa chỉ, lộ trình và nhật ký thông báo |
| `src/services/location.ts`, `src/services/geocoding.ts` | Quyền, GPS và tìm địa chỉ iOS |
| `src/services/routing/`, `src/types/route.ts` | Provider Valhalla, parser polyline6 và kiểu dữ liệu lộ trình |
| `src/services/notifications.ts` | Gọi API quyền và thông báo cục bộ của Expo |
| `tests/` | Kiểm thử parser, nội dung gửi và các lỗi của provider |
