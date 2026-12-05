# SaoLabs

Nguồn giao diện web: `resources/saola/web/themes/default/views/`; bootstrap và logic dùng chung giữ tại `web/app/`. `context.manifest.json` khai theme mặc định; `sao.config.json` giữ namespace `web.themes.default.views.*` và mapping tường minh với mode `published`, tương thích pipeline Vite/`dist:static` và dependency đang ghim. Assets công khai tại `public/assets/` giữ nguyên URL.

SaoLabs là nhóm phát triển phần mềm độc lập tại Việt Nam. Chúng tôi cùng nhau tạo dựng những nền tảng web hiện đại và các công cụ làm việc thông minh, hướng đến mục tiêu giản dị: giúp lập trình viên, người làm nội dung và các nhà sáng lập tiết kiệm thời gian, làm việc nhẹ nhàng mà hiệu quả hơn mỗi ngày.

## Tinh thần & Định hướng

Chúng tôi tin rằng phần mềm tốt phải bắt nguồn từ chính sự thấu hiểu công việc thực tế, có kiến trúc vững vàng, mã nguồn trong sáng và giao diện thân thiện với người dùng.

Tại SaoLabs, chúng tôi phát triển các sản phẩm bổ trợ lẫn nhau trong một hệ sinh thái gắn kết. Công nghệ AI được tích hợp một cách có chọn lọc và đúng chỗ — đóng vai trò trợ thủ đắc lực giúp xử lý việc nặng và tự động hóa những khâu lặp lại, trong khi con người luôn là người định hướng và đưa ra quyết định cuối cùng.

## Hệ sinh thái sản phẩm

- **Lam Sơn AI** — Nền tảng trợ lý AI chuyên môn và không gian làm việc đa ngành Lamson Work, tích hợp bộ văn phòng GenOffice, AI thiết kế luồng, Studio dựng web và bảo mật AI Server riêng.
- **Saola Framework** — Hệ sinh thái full-stack Web SPA dựa trên hợp đồng `RUNTIME_CONTRACT`: viết một nguồn `.sao` duy nhất, kết hợp tốc độ tải trang tức thì của SSR với trải nghiệm SPA Claim DOM Hydration mượt mà. Hiện có hai bản backend chính thức trên **Laravel PHP** và **Laravel for Rust** (`laravel-rust`), đồng thời sẵn sàng mở rộng sang **Go, Node.js** và các runtime khác. Xem chi tiết tại [`docs/MULTI_RUNTIME_ECOSYSTEM.md`](docs/MULTI_RUNTIME_ECOSYSTEM.md).
- **Gehihi** — Hệ thống AI agent để tạo agent không cần lập trình, thêm kỹ năng và tài liệu riêng, thiết lập quy trình, đặt lịch và theo dõi kết quả. [Giới thiệu Gehihi](https://gehihi.vn/) · [Kho agent](https://app.gehihi.vn/ai/agents).
- **NeverSEO** — Không gian làm việc chuyên sâu cho nội dung và SEO: từ nghiên cứu từ khóa, lập dàn ý, sản xuất bài viết chất lượng cho đến tự động xuất bản và theo dõi thứ hạng trên Google & công cụ tìm kiếm AI.
- **Crazify** — Công cụ thông minh giúp bạn bóc tách bài toán, đối chiếu dữ liệu thực tế và biến những ý tưởng còn sơ khai thành kế hoạch hành động từng bước rõ ràng.
- **VN 360plus** — Nền tảng blog cá nhân & mạng xã hội phong cách Yahoo! 360° / 360° Plus xây dựng trên Saola Framework (triển khai song hành trên cả bản Laravel PHP và Laravel Rust).
- **Buzz! Messenger** — Ứng dụng chat desktop cho Facebook Messenger mang trọn vẹn phong cách Yahoo Messenger hoài niệm: danh sách bạn bè, trọn bộ emoticon kinh điển, tiếng BUZZ rung màn hình và gửi file tiện lợi.
- **Activity Monitor Widget** — Tiện ích native (System Activity) dành riêng cho macOS, theo dõi nhanh CPU, GPU, RAM, nhiệt độ và pin ngay trên menu bar hoặc widget nổi trên màn hình.
- **Retro Browser (IE8)** — Trình duyệt desktop mô phỏng giao diện Internet Explorer 8 trên Windows XP, dựng bằng Tauri 2, Rust và TypeScript với WebView gốc của từng hệ điều hành.

Bên cạnh các sản phẩm cốt lõi, SaoLabs cũng nhận tư vấn, phát triển ứng dụng web theo yêu cầu và thiết kế giải pháp tự động hóa quy trình cho các cá nhân, đội ngũ và doanh nghiệp.

## Đội ngũ sáng lập

- Lê Ngọc Doãn
- Phạm Quang Linh
- Phùng Đức Thắng
- Vũ Minh Hiếu

## Liên hệ

- **Website:** [saolabs.org](https://saolabs.org)
- **Email:** [support@saolabs.org](mailto:support@saolabs.org)
- **Điện thoại:** [+84 382 434 682](tel:+84382434682)
- **Địa chỉ:** Số 172, đường Bà Triệu, phường Thống Nhất, tỉnh Phú Thọ, Việt Nam.

Chúng tôi luôn sẵn lòng trò chuyện, lắng nghe phản hồi về sản phẩm và thảo luận các cơ hội hợp tác phát triển.

## Phiên bản và triển khai

Bộ Saola đã nâng ngày 30/10/2026: Core 2.7.0, Compiler 3.0.0, Builder 1.3.3 và Client 1.5.1. Builder và Client dùng tag GitHub chính thức; các lockfile giữ phiên bản dùng để build. View dùng `trans('site.…')` cho bản dịch Laravel, tránh thay đổi ý nghĩa của `__()` trong Compiler 3.0.

Website có chín sản phẩm và hai ngôn ngữ: Lam Sơn AI, Saola Framework, Gehihi, NeverSEO, Crazify, VN 360plus, Buzz! Messenger, Activity Monitor Widget và Retro Browser. Danh mục `config/site.php` là nguồn chung cho route và sitemap; kiến trúc đa runtime của Saola xem thêm tại [`docs/MULTI_RUNTIME_ECOSYSTEM.md`](docs/MULTI_RUNTIME_ECOSYSTEM.md).

Chạy `npm run build`, `php artisan test` và `npm run dist:static` trước khi triển khai. Tạo `.deploy.env` từ `.deploy.env.example` để cấu hình SSH; tệp này không được commit. `npm run deploy` yêu cầu cây làm việc sạch, lấy commit mới, build và test, sao lưu production, đồng bộ bản tĩnh và kiểm tra mọi URL trong sitemap. Cấu hình Nginx và HTTPS hiện có được giữ nguyên.
