# Thiết lập WristNav trên iPhone

Hướng dẫn lưu từ README trước OSS1. Các hạn mức, giá và thời hạn ký dưới đây là thông tin tại thời điểm viết. Kiểm tra điều khoản hiện hành trước khi dùng dịch vụ. Chạy bằng Expo Go không cần build IPA hoặc chạy GitHub Actions. Xem [README](../README.md) và [hướng dẫn kiểm thử](TESTING.md).

## Chạy trên Windows bằng VS Code

1. Cài Node.js 24 LTS (từ 24.3), Git và VS Code. Cài hoặc cập nhật [Expo Go từ App Store](https://apps.apple.com/vn/app/expo-go/id982107779) trên iPhone để có bản hỗ trợ SDK 58.
2. Mở thư mục repository trong VS Code. Trong terminal PowerShell, chạy các lệnh bên dưới. Dùng `npm.cmd` và `npx.cmd` để chạy trên Windows kể cả khi PowerShell chặn script `.ps1`.

   ```powershell
   npm.cmd ci
   npx.cmd expo login
   npm.cmd start
   ```

3. Dùng cùng một tài khoản Expo miễn phí trên terminal và Expo Go. Kết nối iPhone và máy Windows vào cùng mạng Wi‑Fi rồi dùng Camera trên iPhone quét mã QR hiện trong terminal. Nếu mạng chặn kết nối giữa hai thiết bị, dừng Metro bằng Ctrl+C rồi chạy `npm.cmd start -- --tunnel`. [Yêu cầu đăng nhập của Expo Go trên iOS](https://expo.dev/changelog/expo-go-57-login)

## Geoapify và biến môi trường

Đăng ký tài khoản miễn phí tại [Geoapify](https://myprojects.geoapify.com/), tạo project và lấy key trong API keys. Sao chép `.env.example` thành `.env.local`, điền `EXPO_PUBLIC_GEOAPIFY_API_KEY`, rồi chạy `npm.cmd start -- --clear`. `EXPO_PUBLIC` là cấu hình công khai trong bundle. Giữ file chứa key trong gitignore, theo dõi Usage & statistics và cấu hình restrictions phù hợp trong dashboard. Gói miễn phí có hạn mức 3.000 credits/ngày, mỗi yêu cầu autocomplete dùng 1 credit. [Hướng dẫn Geoapify](https://www.geoapify.com/get-started-with-maps-api/)

## Lập lộ trình trên iPhone

1. Mở **Bản đồ**, bấm **Cho phép vị trí** và chọn **Cho phép khi dùng ứng dụng**. Đợi GPS cập nhật. Nút hình vòng tròn đưa bản đồ về vị trí iPhone. Nếu đã từ chối quyền hoặc đã tắt Dịch vụ định vị, mở Cài đặt iOS và kiểm tra lại.
2. Nhập địa chỉ tiếng Việt, thêm quận hoặc thành phố để phân biệt, rồi bấm **Tìm** và chọn kết quả. Nếu địa chỉ không tìm được, nhấn giữ trên bản đồ để đặt điểm đến trực tiếp. Tìm địa chỉ dùng geocoding của iOS, chỉ chạy khi bấm **Tìm** hoặc gửi từ bàn phím. [Expo Location](https://docs.expo.dev/versions/v58.0.0/sdk/location/)
3. Bấm **Tính lộ trình** để lấy tuyến từ vị trí iPhone lúc đó. Kiểm tra đường đi, quãng đường và thời gian dự kiến bên dưới bản đồ. Để đổi điểm đến, chọn kết quả khác hoặc ghim vị trí khác. Dùng **Tính lại tuyến** để lấy lại lộ trình từ GPS hiện tại.
4. Mở danh sách bước và bấm **Gửi thử bước này**. Ví dụ, thông báo hiện `RẼ PHẢI - 200 m` rồi đến tên đường trên dòng tiếp theo. Khoảng cách đến thao tác được tính từ bước trước đó. Nhật ký chung nằm trong **Kiểm tra đồng hồ**.

## Chọn tuyến và chế độ thông báo

Sau khi tính đường, các tuyến hợp lệ do Valhalla trả về xuất hiện trên bản đồ và trong danh sách có quãng đường, thời gian dự kiến. Chạm đường màu xám hoặc chọn mục trong danh sách để đổi sang tuyến đó. Đường màu xanh là tuyến được dùng khi bấm **Bắt đầu dẫn đường**, kể cả trong chế độ mô phỏng. Valhalla có thể trả từ một đến ba tuyến cho một chuyến đi giữa hai điểm. [Tài liệu Valhalla về tuyến thay thế](https://valhalla.github.io/valhalla/api/route/api-reference/#directions-options)

Để đi qua một địa điểm, chọn điểm đến trước, bấm **Chọn điểm trung gian**, rồi nhấn giữ vị trí trên bản đồ. Bấm **Tính lộ trình** để tính một tuyến qua ba điểm. Khi cần tính lại, WristNav giữ điểm trung gian nếu phiên dẫn đường chưa ghi nhận đã đi qua.

Trong **Cài đặt**, chọn **Ít**, **Tiêu chuẩn** hoặc **Chi tiết**. Mức Tiêu chuẩn giãn cách 6 giây khi còn đủ thời gian trước ngã rẽ. Thông báo khẩn có thể đến sớm hơn tùy tốc độ và khoảng cách. Hai ngã rẽ đủ gần có thể nằm trong một thông báo, với khoảng cách giữa chúng tính dọc tuyến. Các chỉ dẫn chờ được kiểm tra lại theo GPS, tuyến và thao tác hiện tại trước khi gửi tới iOS.

## Valhalla và máy chủ thử nghiệm

- Ứng dụng gửi `costing: motorcycle` với `exclude_highways: true`, `use_highways: 0` và `use_trails: 0`. Cả hai đầu tuyến lọc điểm bám đường để loại lớp `motorway`. Nếu Valhalla không tính được tuyến xe máy, ứng dụng hiển thị lỗi. Dữ liệu bản đồ có thể thiếu hoặc cũ, nên tuyến và thời gian ước tính không đảm bảo phản ánh đầy đủ hạn chế xe máy hoặc giao thông. Hãy tuân thủ biển báo và điều kiện thực tế. [Valhalla Route API](https://valhalla.github.io/valhalla/api/route/api-reference/)
- Máy chủ mặc định `https://valhalla1.openstreetmap.de/route` của FOSSGIS dành cho thử nghiệm cá nhân. Mỗi lần bấm tính tuyến gửi một yêu cầu chứa tọa độ điểm đi và điểm đến. Ứng dụng giãn cách yêu cầu ít nhất hai giây, chờ theo `Retry-After` khi bị giới hạn và không tự gửi lại. Dùng endpoint riêng cho bản phân phối hoặc tải lớn. [Chính sách máy chủ demo Valhalla](https://valhalla.github.io/valhalla/#demo-server)
- Để đổi máy chủ, sao chép `.env.example` thành `.env.local`, bỏ dấu chú thích ở dòng `EXPO_PUBLIC_VALHALLA_ROUTE_URL`, thay bằng URL HTTPS đầy đủ tới `/route` và khởi động lại Metro. Giá trị `EXPO_PUBLIC_*` xuất hiện trong bundle, vì vậy hãy dùng URL không chứa thông tin xác thực.

## Tạo IPA miễn phí bằng GitHub Actions

1. Mở **Billing & licensing** trên GitHub. Kiểm tra còn ít nhất **3 USD hạn mức compute đã bao gồm** và **200 MB dung lượng artifact đã bao gồm**. Với repo riêng tư, kiểm tra ngân sách Actions chặn mọi khoản vượt hạn mức. Chỉ chạy khi đủ hai loại hạn mức và đã chặn phí phát sinh. Runner chuẩn `macos-26` có timeout 45 phút, tương đương khoảng 2,79 USD hạn mức compute theo giá hiện tại. Workflow dựa vào xác nhận của người chạy vì token của repository không đọc được số dư tài khoản. [Hạn mức Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) · [Ngân sách GitHub](https://docs.github.com/en/billing/how-tos/set-up-budgets)
2. Khi file workflow đã được đưa vào nhánh mặc định qua review, mở **Actions → Build unsigned iPhone IPA → Run workflow**. Chọn nhánh chứa bản cần build, bật xác nhận ngân sách và nhập hạn mức compute còn lại. GitHub yêu cầu workflow có trên nhánh mặc định để nhận `workflow_dispatch`. [Chạy workflow thủ công](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
3. Mở run thành công, tải artifact **WristNav-unsigned-ipa** và giải nén để lấy `WristNav.ipa`. Artifact giữ một ngày. Workflow dùng Node 24, Xcode từ 26.4, CocoaPods và build Release cho `iphoneos`. Nó kiểm tra executable ARM64, bundle ID, cấu hình GPS nền và `main.jsbundle` trước khi đóng gói IPA chưa ký. Nếu build lỗi, xem bước lỗi trong run. Nếu hết hạn mức, đợi chu kỳ mới hoặc dọn artifact. [Yêu cầu Expo SDK 58](https://docs.expo.dev/versions/v58.0.0/) · [Runner macOS 26](https://github.com/actions/runner-images/blob/main/images/macos/macos-26-arm64-Readme.md)

## Cài bằng AltStore Classic trên Windows

1. Cài iTunes và iCloud từ Apple, rồi cài AltServer theo hướng dẫn Windows. Cắm iPhone qua USB, bấm Trust trên iPhone, bật đồng bộ Wi‑Fi trong iTunes nếu muốn gia hạn không dây, rồi dùng **AltServer → Install AltStore**. Dùng Apple ID miễn phí trên máy của bạn. Nếu iOS yêu cầu, tin cậy Apple ID trong **Cài đặt → Cài đặt chung → VPN & Quản lý thiết bị**, bật **Developer Mode** trong **Quyền riêng tư & Bảo mật**, rồi xác nhận sau khi khởi động lại. [Cài AltStore Classic trên Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows)
2. Chép `WristNav.ipa` vào ứng dụng **Tệp** trên iPhone. Trong AltStore Classic, mở **My Apps → +**, chọn IPA và chờ AltServer ký rồi cài. Giữ kết nối USB hoặc để iPhone và Windows cùng mạng Wi‑Fi với AltServer trong lúc cài. Khi mở được WristNav, tắt Metro và thử tính tuyến qua kết nối Internet của iPhone. Bản Release mang theo JavaScript. Valhalla và Geoapify cần Internet khi gọi dịch vụ. [AltServer](https://faq.altstore.io/altstore-classic/altserver)
3. Trong **Bản đồ**, cấp **Khi dùng ứng dụng**, tính tuyến rồi chọn **Bắt đầu với GPS nền**. Khi iOS hỏi, cấp **Luôn luôn**. Nếu chỉ thấy tùy chọn Khi dùng, kiểm tra **Cài đặt iOS → WristNav → Vị trí**. Chọn **Bắt đầu dẫn đường** để chạy tiền cảnh. Expo Go hỗ trợ chế độ tiền cảnh. Khi vuốt buộc đóng ứng dụng, iOS dừng GPS nền. Mở lại WristNav để kiểm tra và tiếp tục phiên đã lưu. [Expo Location SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/location/)
4. Mở **Đồng hồ**, cấp quyền thông báo cho WristNav và thử gửi ngay. Bật chia sẻ thông báo hệ thống trong cài đặt Bluetooth của đồng hồ và bật thông báo trong Mi Fitness theo hướng dẫn bên dưới. Khóa iPhone trong phiên GPS nền và kiểm tra chỉ dẫn trên đồng hồ. Mở lại ứng dụng để đối chiếu tiến độ. Thử tạm dừng, kết thúc và tới đích để xác nhận GPS ngừng chạy. Nhật ký iOS chỉ xác nhận yêu cầu gửi trên điện thoại.
5. Trước khi hết **7 ngày**, kết nối iPhone với AltServer và bấm **My Apps → Refresh All**. Nếu chữ ký hết hạn, thử gia hạn hoặc cài lại qua AltServer bằng cùng Apple ID. [Thời hạn và gia hạn AltStore](https://faq.altstore.io/altstore-classic/your-altstore)

Trong **Cài đặt → Geoapify**, nhập key gói miễn phí hoặc xóa key để quay về tìm địa chỉ iOS. Bản độc lập lưu key trong Keychain của iPhone. Workflow tắt tải `.env` và kiểm tra biến key trước khi build. Tài khoản Apple dùng cục bộ với AltServer.
