# Hệ sinh thái Saola Đa Runtime (PHP · Rust · Lộ trình Go / Node.js)

Tài liệu này mô tả kiến trúc mở rộng đa nền tảng backend của **Saola Framework** trong hệ sinh thái **SaoLabs**: một nguồn giao diện `.sao` và một hợp đồng runtime thống nhất, vận hành trên nhiều ngôn ngữ máy chủ khác nhau.

---

## 1. Triết lý Thiết kế: Contract-First, Đa Backend

Ngay từ đầu, Saola tách biệt rõ **tầng giao diện & hợp đồng hiển thị** khỏi **ngôn ngữ thực thi phía máy chủ**:

- **Một nguồn giao diện duy nhất (`.sao`)**: Lập trình viên viết `<template>`, `@props`, `@states`, `<script setup lang="ts">` và `<style scoped>` trong một file `.sao`.
- **Một Runtime phía trình duyệt (`@saolabs/client`)**: Chịu trách nhiệm nhận lại DOM SSR (Claim DOM Hydration), quản lý vòng đời component, reactivity, PageCache LRU và điều hướng SPA liên context.
- **Một Hợp đồng Giao tiếp (`RUNTIME_CONTRACT`)**: Mọi backend chỉ cần tuân thủ đúng đặc tả đầu ra — từ marker HTML SSR, phong bì JSON `{ data, view?, auth? }`, cấu hình khởi động `window.APP_CONFIGS`, định tuyến đa context (`web`, `admin`, `api`, `mobile`), header đa ngôn ngữ `X-Saola-Language`, biến hệ thống `__site` cho đến mã băm phân quyền `scope_key` SHA-256.

Nhờ kiến trúc dựa trên hợp đồng tường minh này, giao diện `.sao` và các gói context/theme hoàn toàn không bị khóa chặt vào một ngôn ngữ backend duy nhất.

---

## 2. Hai Phiên bản Backend Chính thức Hiện tại: PHP & Rust

Hiện tại, hệ sinh thái Saola vận hành song song trên hai nền tảng backend xoay quanh triết lý phát triển của Laravel:

| Thành phần | Bản PHP (**Laravel 13** / Composer) | Bản Rust (**Laravel for Rust** / Cargo) |
|---|---|---|
| **Hạt nhân & Đa Context** | `saola/core` (`System::context()`, `SiteProvider`, `ViewStorageManager`, `BaseRepository`, `Mask`) | `saola-kit` (`ContextSpec`, `SharedRouteIndex`, `Envelope`, `SanctumGuard`, `ClientCatalogs`, `Mask`, runtime SMTP) |
| **Trình biên dịch `.sao`** | `saola/compiler` (`saoc` — xuất Blade + TS/JS) | `saola-compiler` (`rust-saoc` — một AST/IR xuất MiniJinja SSR + TS/JS) |
| **Engine SSR phía Server** | Laravel **Blade** | **MiniJinja** (kèm bộ hàm chuẩn `SSR_HELPERS`: `trans`, `text`, `route`, `truthy`, `empty`…) |
| **Phân quyền RBAC** | `saola/permission` | `saola-permission` (cùng schema 4 bảng, cùng thuật toán băm `scope_key` SHA-256) |
| **Quản trị & Cài đặt** | `saola/admin` | `saola-admin` (`SettingsRegistry`, `SettingsStore` đa ngôn ngữ, Resource/Media/Language admin) |
| **Client & Bundler** | `@saolabs/client` + `@saolabs/builder` + Vite | `@saolabs/client` + `rust-saoc` + Vite Plus (`vp`) |
| **Thế mạnh triển khai** | Tốc độ phát triển tính năng cực nhanh, hệ sinh thái gói PHP phong phú, hỗ trợ Laravel Octane | Đóng gói **một binary tĩnh duy nhất**, hiệu năng cao trên Axum + Tokio, mức tiêu thụ bộ nhớ cực thấp |

### Tương thích dữ liệu & Chạy song song PHP ↔ Rust

Các thư viện Rust (`saola-kit`, `saola-permission`, `saola-admin`) được thiết kế tương thích trực tiếp ở cấp cơ sở dữ liệu và giao thức xác thực với bản PHP:

- Dùng chung định dạng mật khẩu bcrypt (`$2y$`), token API Laravel Sanctum (`personal_access_tokens` dạng `id|token`) và cấu trúc 4 bảng quyền (`roles`, `permissions`, `permission_role`, `role_assignments`).
- Cho phép một sản phẩm khởi đầu nhanh trên Laravel PHP rồi chuyển đổi từng phần hoặc toàn bộ sang Laravel Rust khi cần tối ưu tài nguyên máy chủ và độ trễ (đã kiểm chứng thực tế qua cặp dự án `vn360plus` và `vn360plus-rust`).

---

## 3. Lộ trình Mở rộng sang Go, Node.js và các Runtime Khác

Vì trình biên dịch **`saola-compiler` (`rust-saoc`)** được viết bằng Rust độc lập (có thể phân phối dạng binary đa nền tảng hoặc WebAssembly qua npm) và `@saolabs/client` chỉ làm việc với `RUNTIME_CONTRACT`, việc mở rộng Saola sang **Go**, **Node.js / TypeScript** hoặc bất kỳ nền tảng backend nào trong tương lai không đòi hỏi viết lại compiler hay client runtime.

Một bản cài đặt Saola cho ngôn ngữ backend mới chỉ cần cung cấp 4 mảnh ghép gọn nhẹ:

1. **Emitter / Helper SSR cho Template Engine đích**: Ánh xạ IR của `saola-compiler` sang template engine bản địa (hoặc dùng chuẩn Jinja/HTML template) cùng bộ hàm helper cố định (`SSR_HELPERS`) để sinh đúng comment marker hydration.
2. **Context Router & Shared Route Index**: Khai báo các context (`web`, `admin`, `api`, `mobile`), tiền tố route theo module và xuất bảng định tuyến SPA + liên kết `href()` liên host.
3. **Envelope & Boot Payload Responder**: Thương lượng nội dung theo request — trả tài liệu HTML SSR kèm `window.APP_CONFIGS` ở lần tải đầu, hoặc trả phong bì JSON `{ data, view, auth }` cho các lần chuyển trang SPA (`X-Saola-Client: 2`).
4. **Adapter I18n, Settings & Permission tùy chọn**: Đọc từ điển `lang/<locale>.json` (hoặc DB), phát biến hệ thống `__site` và kiểm tra quyền theo chuẩn băm `scope_key` SHA-256 dùng chung.

Nhờ vậy, các đội ngũ sản phẩm trong và ngoài SaoLabs có thể giữ nguyên một ngôn ngữ giao diện `.sao`, một chuẩn tổ chức dự án `resources/saola/{_common,web,admin,app,mobile}` và tự do chọn runtime backend (**PHP, Rust, Go, Node.js…**) phù hợp nhất với từng bài toán kỹ thuật.
