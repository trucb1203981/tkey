# Kế hoạch phát triển tkey - Bộ gõ tiếng Việt mã nguồn mở

Trạng thái: Draft v1
Ngày: 2026-07-18
Phạm vi: Windows, macOS, Linux. Engine viết mới hoàn toàn, tech stack nhỏ gọn và nhẹ.

## 1. Bối cảnh

EVKey (github.com/lamquangminh/EVKey) là bộ gõ tiếng Việt quen thuộc nhưng:

- Không còn được phát triển đều đặn - các commit gần đây chỉ là cập nhật website/quảng cáo, không phải sửa lỗi engine.
- Có nhiều lỗi cách gõ và tương thích chưa được xử lý, ví dụ (lấy từ issue tracker thật của repo):
  - `#44` gõ "moiw" không ra "mới" đúng.
  - `#18` lặp dấu accent khi dùng layout US International.
  - `#14` không gõ được tiếng Việt sau ký tự backtick.
  - `#26` dấu chấm xuất hiện ngẫu nhiên (macOS 3.3.5).
  - `#19` gửi phím qua clipboard làm sai ký tự.
  - `#73` mất ký tự đầu tiên khi gõ trên Telegram Web.
  - `#81`, `#80`, `#74` không phản hồi / treo popup trên macOS 26 - dấu hiệu engine dùng cơ chế cũ (event tap toàn cục) không theo kịp thay đổi API của Apple.
  - Xung đột với Bitwarden, 1Password, Typinator, JetBrains IDE (nhiều issue lặp lại nhóm lỗi "ứng dụng khác chặn phím").

## 2. Phát hiện quan trọng khi khảo sát repo EVKey

Đã kiểm tra trực tiếp repo bằng `gh api` trước khi lên kế hoạch:

- Repo public **không chứa mã nguồn engine xử lý gõ** (Telex/VNI/VIQR). Nội dung thực tế chỉ có: website quảng bá (`docs/`), và một app updater Windows nhỏ (`evkau/`, MFC C++). Phần lõi xử lý phím chưa từng được mở mã nguồn.
- Repo **không có file LICENSE** - nghĩa là không có giấy phép nào cho phép fork/phân phối lại kể cả nếu có mã nguồn.

Kết luận: không thể "fork EVKey" theo nghĩa đen. Quyết định đã thống nhất với người dùng: **tkey sẽ là engine viết mới hoàn toàn**, lấy EVKey làm tham chiếu về tính năng/UX và danh sách lỗi cần tránh, không tham chiếu hay sao chép mã nguồn của EVKey hay OpenKey.

## 3. Mục tiêu và phạm vi

**Mục tiêu v1.0:**
- Bộ gõ tiếng Việt chạy trên Windows, macOS, Linux, hỗ trợ Telex, VNI, VIQR.
- Sửa toàn bộ nhóm lỗi cách gõ đã biết của EVKey (danh sách ở mục 6).
- Tech stack nhỏ gọn, nhẹ: không Electron, không JVM/.NET runtime nặng, binary vài MB, khởi động tức thời, chiếm RAM tối thiểu.
- Mã nguồn mở, đón nhận contributor.

**Ngoài phạm vi v1.0 (để sau):** gõ tiếng dân tộc thiểu số, gõ tiên đoán từ (AI/prediction), bàn phím ảo mobile (Android/iOS).

## 4. Tech stack (nhỏ gọn, nhẹ)

| Thành phần | Lựa chọn | Lý do |
|---|---|---|
| Core engine | **Rust**, không phụ thuộc OS | Binary tĩnh vài MB, không GC/VM, an toàn bộ nhớ (loại bỏ hẳn nhóm lỗi buffer overflow/use-after-free từng gây lặp/mất ký tự kiểu `#18`, `#19`, `#26` ở EVKey). Một core logic dùng chung cho cả 3 nền tảng. |
| Windows shim | Rust + `windows-rs`, cài đặt **Text Services Framework (TSF)** | TSF là API chính thức hiện đại của Microsoft cho bộ gõ, ổn định hơn nhiều so với global keyboard hook (nguồn gốc các xung đột Bitwarden/1Password/Typinator/admin-process của EVKey). |
| macOS shim | Swift mỏng (IMKInputController) gọi Rust core qua FFI (`cbindgen`) | **Input Method Kit (IMK)** là API chính thức của Apple, được sandbox và theo kịp update hệ điều hành tốt hơn cơ chế event-tap toàn cục - trực tiếp giải quyết nhóm lỗi macOS 26 (`#80`, `#81`, `#74`) của EVKey. |
| Linux shim | Rust wrapper qua C ABI, đăng ký như **IBus** engine (`ibus-tkey`) | IBus là chuẩn phổ biến nhất trên GNOME/KDE hiện đại; Fcitx5 có thể thêm sau bằng cùng core. |
| Settings UI | **egui/eframe** (Rust, immediate-mode, không webview) dùng chung cho cả 3 nền tảng | Vài MB, không Chromium, giảm việc phải viết 3 UI riêng cho Windows/macOS/Linux. |
| Build | Cargo workspace nhiều crate | Cho phép build/test từng phần độc lập, dễ phân công contributor theo nền tảng. |
| CI | GitHub Actions matrix (windows-latest, macos-latest, ubuntu-latest) | Build + test tự động trên cả 3 OS mỗi PR. |

## 5. Kiến trúc tổng thể

```mermaid
flowchart TB
    subgraph Core["tkey-core (Rust, thuần logic, không phụ thuộc OS)"]
        A[Bộ đệm gõ / state machine]
        B[Bảng quy tắc Telex/VNI/VIQR]
        C[Xử lý dấu thanh]
        D[Gõ tắt / macro]
    end

    Core --> FFI[tkey-ffi: C ABI ổn định]

    FFI --> Win[tkey-win: TSF text service]
    FFI --> Mac[tkey-mac: Swift IMKInputController]
    FFI --> Lin[tkey-linux: IBus engine]

    UI[tkey-ui: egui settings panel] --> Win
    UI --> Mac
    UI --> Lin
```

Nguyên tắc: mọi logic ngôn ngữ (Telex/VNI/VIQR, dấu thanh, gõ tắt) nằm trong `tkey-core`, được unit-test độc lập, không phụ thuộc bất kỳ API hệ điều hành nào. Các shim theo từng nền tảng chỉ làm nhiệm vụ "ống dẫn" - nhận phím từ OS, gọi vào core, trả ký tự ra lại. Đây là điểm khác biệt lớn nhất so với EVKey (logic gõ và logic OS-integration bị trộn lẫn trong C++, rất khó test và khó sửa lỗi cách gõ mà không đụng vỡ phần khác).

### 5.1 Nguyên tắc thiết kế lõi: recompute-from-raw (theo tư vấn advisor-max)

Quyết định kiến trúc quan trọng nhất của `tkey-core`: **buffer chỉ lưu chuỗi phím thô (raw keystrokes) của từ đang gõ, không lưu chuỗi đã ghép dấu.** Mỗi lần nhấn phím, engine tính lại toàn bộ chữ đã ghép từ đầu bằng một hàm thuần `compose(raw_keys, config) -> String`, rồi so sánh với lần trước để tính ra "diff" cần gửi cho hệ điều hành (`{backspace_count, insert_str}`).

- **Vì sao không mutate buffer đã ghép dần dần** (cách làm truyền thống của C++ IME cũ): đây chính là nguồn gốc nhóm lỗi state-desync như `#44`, `#26` của EVKey - buffer đã ghép và trạng thái thật trên màn hình lệch nhau khi có sự kiện bất thường (focus đổi, phím đến trễ). Recompute-from-raw loại bỏ hẳn lớp trạng thái trung gian dễ lệch này.
- Hệ quả tốt: chế độ "double-key escape/undo" (mục 6.7) trở nên đơn giản - chỉ cần bỏ/thay phím trong chuỗi raw rồi compose lại, không cần logic undo riêng.
- Core không bao giờ tự gửi phím ("bắn và quên") - chỉ trả về `Action::Replace { backspaces, text }` hoặc `Action::PassThrough`; shim của từng OS chịu trách nhiệm áp dụng diff này qua API composition tương ứng (TSF/IMK). Đây là cách chặn nhóm lỗi race-condition mất ký tự đầu (`#73`) và lỗi gửi phím qua clipboard (`#19`).
- Buffer thao tác trên `char` (Unicode), không phải mã phím OS - việc dịch từ layout bàn phím (kể cả US International) sang `char` là việc của shim, không phải của core. Điều này triệt tiêu lỗi `#18` ngay từ ranh giới kiến trúc thay vì phải vá trong logic gõ.

## 6. Danh sách lỗi cách gõ cần khắc phục ngay từ thiết kế

Rút ra từ issue tracker EVKey + kiến thức chung về các lỗi kinh điển của bộ gõ tiếng Việt:

1. Đặt dấu thanh sai khi gõ nhanh liên tiếp nhiều từ (root cause của `#44 moiw`).
2. Lặp dấu khi bàn phím dùng layout US International (`#18`).
3. Không nhận phím sau một số ký tự đặc biệt như backtick (`#14`).
4. Ký tự ngẫu nhiên/nhiễu xuất hiện do đồng bộ trạng thái sai giữa app và bộ gõ (`#26`, `#19`).
5. Mất ký tự đầu tiên khi ứng dụng đích xử lý sự kiện phím chậm hơn bộ gõ (`#73`) - cần cơ chế chờ xác nhận thay vì gửi phím "bắn và quên".
6. Tùy chọn kiểu đặt dấu cũ/mới (hoà/hòa, thuý/thúy) - phải cấu hình được, không hardcode một kiểu.
7. Chế độ "gõ tự do"/undo dấu (double-key để giữ nguyên ký tự gốc, ví dụ gõ "s" hai lần liền để ra chữ "s" thường thay vì dấu sắc).
8. Ranh giới từ (word boundary) phải xử lý đúng dấu câu, số, ký tự Unicode ngoài bảng chữ cái Latin để tránh việc dấu "tràn" sang từ tiếp theo.
9. Chuẩn hoá Unicode đầu ra về NFC để tránh lỗi hiển thị/tìm kiếm ở một số ứng dụng.
10. Danh sách ứng dụng loại trừ (excluded apps) và cấu hình riêng theo từng ứng dụng - nhóm lỗi xung đột với Bitwarden/1Password/JetBrains phần lớn xảy ra vì bộ gõ can thiệp vào các app này theo cùng một cách như mọi app khác.

## 6a. Thiết kế module engine lõi (theo tư vấn advisor-max)

Cấu trúc module bên trong `tkey-core`, thiết kế data-driven để một kiểu gõ mới (hoặc sửa một kiểu gõ có sẵn) chỉ cần đổi bảng dữ liệu, không đụng vào logic engine:

- `syllable.rs`: phân tích một từ ASCII thành onset/nucleus/coda theo ngữ âm tiếng Việt, hoặc trả về "không phải tiếng Việt" (âm tiết không hợp lệ -> passthrough).
- `vowel.rs`: bảng hằng số nguyên âm x thanh điệu x dấu phụ -> ký tự Unicode NFC.
- `tone.rs`: thuật toán đặt dấu thanh, có tham số kiểu cũ/mới (`hoà`/`hòa`, `thuý`/`thúy`).
- `methods/{telex,vni,viqr}.rs`: mỗi file chỉ là một hằng `MethodDef { tone_keys, mark_keys, remove_key, .. }` khai báo ánh xạ phím -> hành động. Engine đọc `MethodDef` chứ không hardcode if-else riêng cho từng kiểu gõ - đây chính là yêu cầu "data-driven, không if-else lồng nhau" để tránh lặp lại tình trạng khó sửa lỗi của EVKey.
- `engine.rs`: buffer raw-keystroke + tính diff theo nguyên tắc recompute-from-raw ở mục 5.1.
- `macros.rs`: lớp gõ tắt tách biệt hoàn toàn khỏi logic transform - chỉ kích hoạt khi một từ được "chốt" (gặp dấu cách/dấu câu), tra bảng macro rồi phát thêm một `Action::Replace`.

**API công khai của `tkey-core`** (đóng băng sớm, phải FFI-friendly - không dùng generic/lifetime ở biên API):

```
Engine::new(Config) -> Engine
Engine::process_char(&mut self, c: char) -> Action
Engine::process_control(&mut self, k: ControlKey) -> Action   // Backspace/Space/Enter/Arrow = flush
Engine::reset(&mut self)                                       // shim gọi khi đổi focus, chặn lỗi kiểu #26
enum Action { PassThrough, Replace { backspaces: usize, text: String } }
struct Config { method: Telex | Vni | Viqr, tone_style: Old | New, double_key_escape: bool, enabled: bool }
```

Core không bao giờ panic; input không hợp lệ luôn trả `PassThrough`.

## 7. Testing/QA - vì đây là gốc rễ vấn đề của EVKey

Thứ tự xây dựng test harness (theo tư vấn advisor-max, làm lần lượt, không nhảy bước):

1. **Unit test thuần** cho `syllable.rs` và `tone.rs`.
2. **Golden TSV harness** (`crates/tkey-core/tests/golden.rs`): đọc file `tests/data/*.tsv` dạng `chuỗi_phím<TAB>kết_quả_mong_muốn`, gõ từng ký tự vào engine, assert kết quả cuối đúng và assert việc "replay" từng diff trung gian cũng cho cùng kết quả. Có một file riêng `evkey-regressions.tsv` chứa toàn bộ 10 case ở mục 6, đặt tên theo issue gốc (vd `issue_evkey_44_moiw`) để dễ truy vết khi có người báo lại lỗi tương tự.
3. **Corpus lớn**: subcommand `tkey-cli gen-corpus` đọc từ điển Hunspell tiếng Việt (`vi_VN.dic`), với mỗi từ sinh ngược ra các chuỗi phím Telex/VNI hợp lệ (có nhiều cách gõ hợp lệ cho cùng một từ - dấu thanh ở cuối hoặc giữa nguyên âm), ghi ra TSV. CI chạy toàn bộ corpus (~7 nghìn âm tiết, vài giây) mỗi lần build - không được phép regression. Lưu ý: từ điển Hunspell dùng làm input test, không đóng gói vào binary phát hành, để không ảnh hưởng license MIT/Apache-2.0 của code (ghi chú nguồn/attribution nếu commit file TSV đã sinh).
4. **Property-based test** (`proptest`): chuỗi ASCII ngẫu nhiên không bao giờ làm engine panic, output luôn ở dạng NFC, và gõ-rồi-undo bằng double-key trả lại đúng input gốc.
5. **Fuzz test** (`cargo-fuzz`): để sau, không chặn tiến độ Phase 1 (cần nightly toolchain).

Ngoài ra:
- **Checklist QA thủ công theo ứng dụng** hay gây xung đột: trình duyệt (thanh địa chỉ, ô tìm kiếm), Office, JetBrains IDE, Terminal, 1Password/Bitwarden, ứng dụng chạy quyền admin, game overlay.
- **CI đa nền tảng**: mọi PR build + chạy test trên windows-latest/macos-latest/ubuntu-latest trước khi merge (`cargo fmt --check`, `clippy -D warnings`, `cargo test` là 3 bước riêng biệt, không gộp).

## 8. License và tổ chức mã nguồn mở

- Vì engine viết mới hoàn toàn (không dựa trên code GPL nào), nhóm được tự do chọn license. Khuyến nghị **MIT hoặc Apache-2.0** (permissive) thay vì GPL - dễ thu hút người dùng cá nhân đóng góp, không tạo rào cản copyleft, khác biệt tích cực so với OpenKey (GPLv3).
- Cấu trúc repo đề xuất (Cargo workspace):
  ```
  tkey/
    crates/
      tkey-core/       # logic thuần, không phụ thuộc OS
      tkey-ffi/         # C ABI cho các shim
      tkey-win/         # TSF text service (Windows)
      tkey-mac/         # cầu nối FFI cho phần Swift
      tkey-linux/       # IBus engine
      tkey-ui/          # egui settings panel dùng chung
      tkey-cli/         # công cụ test nhanh engine qua terminal, không cần cài OS-level
    platform/
      macos/            # Xcode project cho IMKInputController (Swift)
    docs/
    .github/workflows/
  ```
- Cần `CONTRIBUTING.md` rõ ràng, issue template phân loại theo nền tảng (Windows/macOS/Linux/core-engine) để contributor mới dễ nhận việc.

## 9. Rủi ro và giảm thiểu

| Rủi ro | Giảm thiểu |
|---|---|
| Tên "tkey" trùng với dự án khác đã có: `MetaMask/tkey` (Web3Auth, quản lý khoá crypto), `tillitis/tkey-*` (khoá bảo mật phần cứng khá nổi trong giới security), gói npm `tkey` đã tồn tại | Chỉ chặn việc publish crates.io/package manager và launch công khai - không chặn việc code. Quyết định đổi tên để cuối Phase 1, không cần chốt trước khi bắt đầu viết code. |
| macOS: Apple liên tục siết sandbox/notarization, đổi API mỗi năm - đây chính là nguyên nhân EVKey lỗi trên macOS 26 | Chỉ dùng Input Method Kit chính thức (không dùng hack event-tap toàn cục); CI test trên macOS beta khi Apple phát hành. |
| Windows TSF nổi tiếng phức tạp, tài liệu chính thức sơ sài. Advisor-max đánh giá ước tính 4-6 tuần trong roadmap gốc là **lạc quan** - với người mới học Rust lẫn TSF, thực tế thường rơi vào 8-12 tuần (COM interface, registry, DLL registration đều là khái niệm mới) | Tham khảo kiến trúc (không sao chép code) từ các dự án mã nguồn mở đã triển khai TSF thành công (vd khiin, mozc, Weasel/RIME) để rút kinh nghiệm thiết kế; **không làm Windows trước** - xem điều chỉnh thứ tự nền tảng ở mục 10. |
| Xung đột với app bên thứ 3 (Bitwarden, 1Password, JetBrains, terminal) là rủi ro cố hữu của mọi bộ gõ system-wide | Danh sách loại trừ + cấu hình riêng theo app (mục 6.10) nằm ở tầng shim, không phải core; test matrix cố định gồm các app đã từng gây lỗi cho EVKey. |
| Rủi ro "bus factor" - dự án cộng đồng dễ chững lại nếu ít người bảo trì | Ranh giới crate rõ ràng (mục 8) để mỗi contributor có thể nhận riêng một nền tảng mà không cần hiểu toàn bộ hệ thống; public beta ngay sau nền tảng đầu tiên (mục 10) để thu hút contributor sớm thay vì chờ cả 3 nền tảng xong. |
| `tkey-ui` (egui) không thể chạy chung tiến trình với TSF DLL hay IMK bundle (các thành phần này không sở hữu event loop riêng để nhúng UI) | Thiết kế egui settings UI là **một process riêng biệt**, ghi cấu hình ra file TOML ở thư mục config chuẩn của OS; engine (qua shim) theo dõi/reload file này. Quyết định này cần chốt trong Phase 1 (bước 6), không để tới Phase 5 mới phát hiện. |
| macOS cần Apple Developer ID ($99/năm) để notarize; Windows installer chưa ký sẽ bị SmartScreen cảnh báo | Đưa chi phí và quy trình ký/notarize vào ngân sách Phase 6 (đóng gói & public launch) ngay từ đầu, không phát sinh bất ngờ ở cuối dự án. |
| Linux: một số app (Electron, ứng dụng dùng `text-input-v3` trên Wayland) không đi qua IBus | Giới hạn phạm vi v1 cho Linux là "môi trường có IBus hoạt động bình thường"; Fcitx5 addon để làm sau, không gộp vào v1. |
| `tkey-core` vô tình bị kéo thêm dependency phụ thuộc OS theo thời gian, phá vỡ nguyên tắc "core thuần logic" ở mục 5 | Thêm bước kiểm tra trong CI: `Cargo.toml` của `tkey-core` chỉ được nằm trong danh sách dependency cho phép rất nhỏ (vd `unicode-normalization`), build fail nếu có dependency lạ. |

## 10. Roadmap theo giai đoạn

Cập nhật theo tư vấn advisor-max: **đổi thứ tự - làm macOS trước Windows**, vì máy phát triển hiện tại là macOS (dogfood được hàng ngày = vòng QA tốt nhất), và IMK đơn giản hơn TSF đáng kể cho người mới học native/systems programming (TSF cần hiểu COM, registry, DLL registration). Ngoài ra, **public beta ngay sau khi xong nền tảng đầu tiên** thay vì chờ cả 3 nền tảng xong - dự án cộng đồng cần có bản chạy được sớm để thu hút contributor tự nhận làm các nền tảng còn lại.

| Giai đoạn | Nội dung | Ước tính |
|---|---|---|
| 0 - Khởi tạo | Setup repo (Cargo workspace chỉ gồm `tkey-core` + `tkey-cli`, chưa tạo crate OS nào để tránh "crate rỗng mục rữa"), license MIT+Apache-2.0 dual, CI 3-OS matrix, viết `docs/spec-typing-rules.md` đặc tả đầy đủ quy tắc Telex/VNI/VIQR kể cả trường hợp biên | 2-4 tuần |
| 1 - Core engine | `tkey-core` + `tkey-cli` theo thiết kế mục 6a, chạy full test corpus xanh trên terminal (chưa tích hợp OS), kết thúc bằng khung `tkey-ffi` (cdylib + cbindgen) để xác nhận API sạch cho C ABI trước khi bước sang Phase 2 | 4-8 tuần (chi tiết theo tuần bên dưới) |
| 2 - macOS | `tkey-mac` qua IMK (Swift IMKInputController + FFI), quyết định ngay việc `tkey-ui` chạy process riêng ghi TOML, dogfood hàng ngày trên máy phát triển | 4-6 tuần |
| 3 - Windows | `tkey-win` qua TSF - ước tính thực tế 8-12 tuần cho người mới (không phải 4-6 tuần như ước tính ban đầu), tham khảo kiến trúc từ các dự án TSF mã nguồn mở khác | 8-12 tuần |
| 4 - Linux | `tkey-linux` qua IBus, giới hạn phạm vi v1 cho môi trường IBus chuẩn (chưa hỗ trợ Wayland text-input-v3/Fcitx5) | 3-5 tuần |
| 5 - Settings UI hoàn chỉnh | `tkey-ui` (egui, process riêng): bật/tắt, đổi kiểu gõ, bảng gõ tắt, danh sách loại trừ app, kiểu dấu cũ/mới | 2-3 tuần |
| 6 - Public v1.0 | Tài liệu, CONTRIBUTING, đóng gói + ký/notarize (Apple Developer ID $99/năm cho macOS; ký code cho Windows để tránh SmartScreen; .deb/AUR cho Linux), công bố cộng đồng | 2-4 tuần |
| Liên tục | Mở rộng test corpus theo báo lỗi thật từ người dùng, theo dõi thay đổi API của Windows/macOS/Linux | ongoing |

### 10.1 Milestone chi tiết Phase 0-1 (định nghĩa "xong" rõ ràng cho từng bước)

Hiệu chỉnh cho người mới bắt đầu với Rust, tổng ~11 tuần:

| Milestone | Tuần | Nội dung | Định nghĩa "xong" |
|---|---|---|---|
| P0-M1 | 1 | Làm quen Rust (rustlings/Rust Book chương 1-10) + scaffold workspace, CI | CI xanh trên cả 3 OS với project "hello world" |
| P0-M2 | 2-3 | Viết `docs/spec-typing-rules.md`, thống nhất định dạng test TSV | Spec bao phủ đủ 10 case ở mục 6, có ví dụ cụ thể |
| P1-M1 | 4 | `syllable.rs` + `tone.rs`, unit test | Case "hoa" kiểu cũ/mới đều đúng |
| P1-M2 | 5-6 | Telex end-to-end qua REPL của `tkey-cli` | Gõ "xin chaof" ra "xin chào" |
| P1-M3 | 7 | Word boundary + Backspace + bất biến "replay diff cho cùng kết quả" | 3 case liên quan trong `evkey-regressions.tsv` xanh |
| P1-M4 | 8 | VNI + VIQR chỉ bằng cách thêm `MethodDef` mới (không sửa engine) - đây là phép thử "engine có thực sự data-driven hay không" | File test vàng của VNI/VIQR xanh |
| P1-M5 | 9 | Double-key escape, phím xoá dấu, toggle kiểu cũ/mới, `Config` | 2 case còn lại trong `evkey-regressions.tsv` xanh |
| P1-M6 | 10 | Module `macros.rs` + corpus generator từ Hunspell + proptest | CI chạy full corpus (~7 nghìn âm tiết), 0 lỗi |
| P1-M7 | 11 | Khung `tkey-ffi` + đóng băng API + cập nhật doc | Sinh được C header, một chương trình C nhỏ link và gọi được |

## 11. Việc cần làm ngay tiếp theo

1. `git init`, tạo `LICENSE-MIT` + `LICENSE-APACHE` (dual license theo convention của Rust), Cargo workspace **chỉ gồm** `crates/tkey-core` + `crates/tkey-cli` (chưa tạo crate cho Windows/macOS/Linux/UI - crate rỗng dễ bị bỏ quên/mục rữa).
2. `.github/workflows/ci.yml`: matrix 3 OS, chạy `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` như 3 bước riêng biệt. Checkpoint P0-M1: CI xanh với project "hello world".
3. Viết `docs/spec-typing-rules.md` (bảng phím Telex/VNI/VIQR, thuật toán đặt dấu cũ/mới, ngữ âm hợp lệ, quy tắc ranh giới từ, ngữ nghĩa double-key escape) - làm nguồn cho cả code lẫn test, bao phủ đủ 10 case ở mục 6.
4. Việc chốt tên dự án chính thức (mục 9) chỉ cần xong trước khi publish crates.io/launch công khai - không chặn việc bắt đầu code, có thể để tới cuối Phase 1.
5. Theo dõi chi tiết milestone Phase 0-1 ở mục 10.1 - đây là phần có đòn bẩy cao nhất: làm đúng core engine thì Windows/macOS/Linux integration ở các phase sau chỉ còn là "shim mỏng".
