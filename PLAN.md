# PLAN: Xây dựng chatbot embed hoàn toàn bằng Flutter

Ngày phân tích: **13/10/2026**.

Tham khảo PLAN React Native người dùng cung cấp; đối chiếu mã nguồn tại `../chat.antt.tech` và project Flutter hiện tại. Tài liệu này chỉ phân tích và lập kế hoạch, chưa triển khai UI, cài dependency, sửa backend hoặc gọi API thật. Những nhận xét về hiệu năng là giả thuyết/tiêu chí đo, chưa phải kết quả benchmark. Đường dẫn nguồn tương đối tính từ thư mục chứa tài liệu này.

## 1. Kết luận và phạm vi “embed hoàn toàn bằng Flutter”

**Khả thi và phù hợp với app chủ đang viết bằng Flutter:** xây một widget chat bằng Dart/Flutter, gọi trực tiếp backend hiện có, dùng Flutter để quản lý launcher, popup/fullscreen, danh sách tin nhắn, nhập liệu, Markdown và attachment. Đề xuất thêm **V3 — Flutter UI** trong project này, giữ V1/V2 để đối chiếu và rollout.

Ở đây, “embed” là **nhúng widget chat vào app Flutter**, thay phần giao diện `/embed` hiện được tải trong WebView. Flutter tự dựng và vẽ UI; không có nghĩa mỗi bubble là một view UIKit/Android riêng. File picker, mở liên kết và tích hợp nền tảng vẫn có thể dùng plugin. Không cần viết toàn bộ chat bằng Swift/Kotlin.

| Phương án | Phù hợp khi | Quyết định đề xuất |
| --- | --- | --- |
| Widget Flutter trong app Flutter | App hiện tại, cần tương tác/keyboard/scroll nhất quán | **Phạm vi chính của V3**; không có WebView/iframe trong luồng chat V3 |
| Flutter add-to-app trong app Swift/Kotlin | App chủ không dùng Flutter | Nhánh tích hợp riêng; cần tính engine startup, lifecycle, binary size và giao tiếp host |
| Flutter Web nhúng website | Muốn thay widget.js/iframe trên các website | Ngoài MVP; cần phân tích loading, renderer, CORS, browser networking và tích hợp JS riêng |
| Tiếp tục WebView V2 | Ưu tiên cập nhật giao diện từ server, đồng bộ với web | Giữ làm phương án chuyển tiếp/rollback |

Flutter có hỗ trợ [add-to-app](https://docs.flutter.dev/add-to-app), nhưng hướng đó không cần thiết cho app Flutter hiện tại. Flutter Web là [target triển khai riêng](https://docs.flutter.dev/platform-integration/web); không suy ra rằng transport `dart:io` hay ngân sách tải trên mobile sẽ áp dụng nguyên vẹn cho trình duyệt.

**Lợi ích có cơ sở kiến trúc:** bỏ chuỗi tải HTML → widget.js → iframe → FE và bridge auth/điều khiển; Flutter trực tiếp kiểm soát focus, layout, scroll và trạng thái request. **Chưa thể kết luận:** nhanh hơn bao nhiêu, giảm bao nhiêu RAM hoặc luôn mượt hơn RN/WebView. Thời gian LLM suy luận, mạng và proxy buffering không tự giảm khi đổi UI.

## 2. Hiện trạng đã xác nhận

### 2.1. Nguồn web và nghiệp vụ cần giữ

| Nguồn | Hiện trạng | Hướng chuyển sang Flutter |
| --- | --- | --- |
| [`package.json`](../chat.antt.tech/package.json) | Preact, signals, query, react-markdown/GFM, Day.js, OIDC web | Dùng làm nguồn contract/nghiệp vụ; không tái sử dụng component TSX hoặc dependency DOM |
| [`Embed`](../chat.antt.tech/src/pages/Embed/index.tsx) | URL config, tải bot, runtime avatar/greeting, language, mode mobile | Thay bằng config typed và dữ liệu host truyền trực tiếp |
| [`ChatWidget`](../chat.antt.tech/src/components/ChatWidget/index.tsx), [`ChatApp`](../chat.antt.tech/src/components/ChatApp/index.tsx) | Header/list/composer, greeting, close/fullscreen, offline, clear | Viết widget Flutter tương ứng và callback Dart |
| [`useChat`](../chat.antt.tech/src/hooks/useChat.ts) | History, optimistic user message, POST streaming bật mặc định | Viết controller Dart, giữ contract, bổ sung cancel và cô lập phiên |
| [`chatService`](../chat.antt.tech/src/services/chatService.ts), [`apiClient`](../chat.antt.tech/src/services/apiClient.ts) | Bot/history/send/upload/SSE, Bearer/context, retry 401 một lần | Viết API adapter Dart; tách auth/lifecycle khỏi UI |
| [`MessageInput`](../chat.antt.tech/src/components/MessageInput/index.tsx) | Một file/lần, 1 MiB, text tối đa 2.000 theo HTML maxlength; compose/send feature | Picker hệ thống, validation thống nhất, giữ selection/tweak đúng |
| [`MessageBubble`](../chat.antt.tech/src/components/MessageBubble/index.tsx) | Markdown GFM, link, file/ảnh, thời gian tương đối, read cục bộ | Renderer Flutter, chọn/copy text, mở file/link có kiểm soát |
| [`quickReplies`](../chat.antt.tech/src/utils/quickReplies.ts), [`features`](../chat.antt.tech/src/utils/features.ts), [`translations`](../chat.antt.tech/src/utils/translations.ts) | Tool arguments, nhãn feature và `vi/en/cn` | Port quy tắc sang Dart, kiểm chứng bằng cùng fixture với web |

Source hiện tại là căn cứ chính, không coi mọi checklist trong PLAN RN/web là lỗi vẫn tồn tại. Ví dụ query bot đã chứa bot ID; history đã có cờ bỏ kết quả sau cleanup. Tuy vậy history vẫn có thể thay nguyên mảng tin nếu gửi trong lúc tải cùng phiên; `clearChat` chỉ xóa UI; controller chưa khóa mọi đường gửi đồng thời và chưa có cancellation stream rõ ràng.

### 2.2. Project Flutter hiện tại

- [`lib/main.dart`](lib/main.dart): app demo, launcher GIF, chọn V1/V2; V2 là mặc định. App đã chạy Flutter nên V3 không cần khởi tạo thêm engine riêng.
- [`chatbot_popup.dart`](lib/chatbot_popup.dart): WebView tải trực tiếp `/embed`; [`chatbot_popup_v2.dart`](lib/chatbot_popup_v2.dart) và [`chatbot_widget_host.dart`](lib/chatbot_widget_host.dart): HTML host/widget.js/iframe và JavaScript handlers.
- V2 cung cấp `getToken`, `onTokenRefresh`, `getLanguage`, `getEmployeeCode`; token/refresh hiện là dữ liệu giả. Đây là **contract mẫu**, chưa phải auth provider độc lập hoặc chứng cứ API thật hoạt động.
- Shell hiện có Dialog, giới hạn rộng 480, chiều cao 85%, fullscreen, lỗi/retry/đóng. Có thể giữ quy tắc trình bày nhưng trạng thái ready của V3 phải dựa vào auth/bot/history, thay cho trạng thái tải trang/khởi tạo script.
- [`chatbot_config.dart`](lib/chatbot_config.dart) chỉ khai báo frontend origin `https://chat.antt.tech`; V3 cần `apiBaseUrl` riêng, cùng `assetBaseUrl` khi asset dùng đường dẫn tương đối.
- [`pubspec.yaml`](pubspec.yaml): Dart constraint `^3.13.5`, `flutter_inappwebview ^6.1.5`, bản Android plugin override local cho AGP 9; chưa khai báo trực tiếp HTTP client, Markdown hay file picker cho V3.
- [`android/settings.gradle.kts`](android/settings.gradle.kts) dùng AGP 9.1.0/Kotlin 2.4.0; [`ios/Podfile`](ios/Podfile) đặt iOS 15.0. Dependency mới cần kiểm tra với cấu hình thực tế. Không tự nâng/hạ toolchain để phục vụ kế hoạch.
- [`test/widget_test.dart`](test/widget_test.dart) theo README kiểm tra WebView giả/bridge; không thay thế kiểm chứng SSE, token thật hoặc parity Flutter UI. Lần lập PLAN này không chạy build/test.

## 3. Phạm vi chức năng và trải nghiệm

Đích là phần chat end user của `/embed`, không phải dashboard quản trị bot.

| Nhóm | Text MVP | Đủ điều kiện thay V2 |
| --- | --- | --- |
| Launcher, popup, fullscreen, close | Có; callback trực tiếp | Keyboard, safe area, landscape/tablet, Back và focus nhất quán |
| Bot metadata/theme/avatar/greeting | Có | Precedence/fallback thống nhất, URL asset tương đối đúng |
| History/text/typing/error | Có | History dài, race, reopen/đối soát, trạng thái gửi không rõ kết quả |
| Streaming/Stop | Bắt buộc kiểm chứng sớm | POST SSE progressive, cancel và lỗi giữa luồng trên iOS/Android |
| Auth/context | Có | Public/protected, renew đồng thời, đổi user/tenant/session |
| Quick replies/tool actions | Có | Compose rồi sửa, send ngay, arguments và timezone đúng |
| Ngôn ngữ | `vi/en/cn` | UI, feature, thời gian, accessibility đổi reactive |
| Markdown | Đoạn, list, emphasis, link, code | GFM table, code dài, ảnh, nội dung dang dở khi stream |
| Attachment | Sau text MVP | Chọn/upload/preview/mở file và file trong history |
| Read indicator | Chỉ state cục bộ | Không diễn giải thành server read receipt |

Ngoài phạm vi mặc định: voice, camera, push, offline chat queue, lưu history nhạy cảm xuống máy, tiếp tục sinh trong background, quản trị bot và thay backend LLM. Không đưa các mục này vào estimate parity.

Quy tắc UX đề xuất:

- Mở shell ngay, hiển thị loading tại khu vực cần dữ liệu; close luôn hoạt động, lỗi bot/history có retry riêng. `onReady` chỉ báo khi auth/bot/history đã có trạng thái xác định; history lỗi cho phép tiếp tục chỉ bằng lựa chọn rõ ràng.
- Giữ bấm ngoài popup và Android Back không tự đóng như V1/V2 trong MVP. Kiểm thử riêng việc Back đóng bàn phím và predictive Back; nút close Flutter luôn tồn tại kể cả lỗi.
- Composer multiline có chiều cao tối đa, không bị IME che; không gửi khi người dùng đang ghép dấu tiếng Việt/Trung. Quy định Enter/Shift+Enter nếu hỗ trợ bàn phím vật lý.
- Khi đang gần cuối hoặc vừa gửi, cuộn theo câu trả lời; khi đang đọc phía trên, giữ vị trí và hiện nút về cuối/số tin mới. Không animate scroll cho từng token.
- Hiển thị pending/streaming/completed/failed/cancelled riêng; Stop giữ phần trả lời đã nhận. Lỗi kỹ thuật hiển thị như lỗi thao tác, tránh trông như nội dung trả lời của bot.
- Cho chọn/copy nội dung, mở link, font lớn, dark theme theo host và nhãn Semantics. Screen reader chỉ thông báo bắt đầu/kết thúc hoặc đoạn có tiết chế, không đọc từng token.

## 4. Kiến trúc đề xuất

```mermaid
flowchart LR
    H[App chủ: auth, identity, config] --> W[ChatbotView / ChatbotPopupV3]
    W --> C[ChatController]
    C --> R[ChatRepository]
    R --> A[API client + POST stream transport]
    A --> B[Backend hiện có]
    A --> P[SSE parser Dart]
    P --> C
    C --> D[Adapters: picker, link, lifecycle]
```

| Lớp | Trách nhiệm | Hướng ban đầu |
| --- | --- | --- |
| Host integration | Auth, user/tenant key, config reactive, callbacks | Dart interface/typed config; không dùng JS bridge |
| Presentation | Header, message list/bubble, composer, quick replies, file preview | Flutter widgets; có `ChatbotView` nhúng inline và shell popup V3 |
| Controller | Readiness, send gate, state machine, cancel, version phiên | Controller thuần Dart; UI subscribe theo phần state cần dùng |
| Domain | Model bot/message/attachment, language, config, feature/tweak | Port từ TS với fixture; không phụ thuộc `BuildContext` |
| Repository/API | Mapping DTO, URI/headers, JSON/multipart, lỗi, renew/retry | Dependency injection, transport thay được để test |
| Stream transport/parser | Bytes → UTF-8 → SSE frame → typed event | Tách parser thuần Dart khỏi mạng và tần suất render |
| Platform adapters | Picker/file URI, mở link, lifecycle, connectivity tùy nhu cầu | Plugin tối thiểu; kiểm chứng Android/iOS |

Tên module dự kiến: `ChatbotConfig`, `ChatbotAuthProvider`, `ChatContext`, `ChatController`, `ChatRepository`, `ChatApiClient`, `SseParser`, `ChatbotView`, `ChatbotPopupV3`, `MessageList`, `MessageBubble`, `MessageComposer`. Đây là ranh giới thiết kế, chưa tạo implementation.

Khởi đầu bằng controller và `ValueNotifier`/`ChangeNotifier` hoặc công cụ state management sẵn có ở app chủ; tách thông báo cho danh sách, bubble đang stream và composer. Không cần thêm Riverpod/BLoC chỉ để làm demo. State immutable với structural sharing, tránh copy toàn bộ history cho từng chunk. Sau khi contract ổn định mới tách thành Flutter package nội bộ có example và adapter host.

### Contract nhúng dự kiến

- Config: `apiBaseUrl`, `assetBaseUrl`, `botId`, `sessionId`, `clientId`, mode public/protected, language, theme và override title/avatar/greeting.
- Auth: `getToken`, `onTokenRefresh` trả access token; host sở hữu đăng nhập/secure storage. Không chuyển refresh token vào widget.
- Context: khóa identity ổn định gồm user/tenant và employee code nếu có. Không dùng employee code làm bằng chứng quyền truy cập. Language/context nên là dữ liệu reactive thay vì chỉ getter không có thông báo cập nhật.
- Callbacks: close, fullscreen change, ready, auth required, open link/deep link và lỗi kỹ thuật đã loại dữ liệu nhạy cảm.
- Lifecycle: widget sở hữu controller hay host sở hữu phải khai báo rõ. MVP popup sở hữu controller, close/dispose hủy tác vụ; reopen lấy history. Injected HTTP client do host sở hữu không được bị widget tự đóng.

## 5. API, auth và quản lý phiên

### 5.1. Contract frontend đang sử dụng

| API | Request/response quan sát | Yêu cầu V3 |
| --- | --- | --- |
| `GET /api/bots/{id}` | Bot metadata/configuration/configJson/features/toolingEnabled | Model tối thiểu, encode ID và xác nhận access policy |
| `GET /api/chat/messages?sessionId=…` | `Message[]`, sender/id/text/timestamp, `files?: string` | Encode URI, normalize một lần; chưa thấy pagination ở service này |
| `POST /api/chat/stream` | JSON `session_id`, `message`, `files: string[]`, `tweak?`; `Accept: text/event-stream` | POST body và custom headers; đọc response tăng dần |
| `POST /api/chat/send` | Cùng payload, trả text/sender/session/provider message ID | Chỉ chế độ non-stream được chọn trước request |
| `POST /api/v1/files/upload` | Multipart field `file`, trả `{ file_path }` | Composer web đang gọi V1; lấy làm baseline sau xác nhận backend |
| `POST /api/v2/files/upload` | Service cũng export | Không tự đổi sang V2 khi chưa rõ khác biệt |

Headers hiện tại: `Authorization: Bearer …`, `x-bot-id`, `Accept-Language`, `x-language`, `EmployeeCode`, `x-employee-code`. `clientId` bắt buộc trong config Embed nhưng chưa thấy được gửi bởi chat API client; không tự thêm vào body/header khi chưa có contract. Web lấy API host từ `VITE_API_ENDPOINT`; không dùng frontend host thay thế theo suy đoán.

Đây là hành vi client, **chưa xác nhận backend thực tế**. Cần kiểm tra Bearer có đủ hay external auth còn phụ thuộc cookie (`credentials: include` ở web). HTTP client Dart không tự dùng cookie store của WebView; nếu cookie bắt buộc phải có giải pháp cấp/duy trì phiên riêng được backend xác nhận.

### 5.2. Luồng auth và isolation

1. Validate config, chụp context phiên; public theo policy đã chốt, protected chờ access token hợp lệ trước request cần auth.
2. Tải bot/history bằng context nhất quán. Cache nếu có phải scope theo user/tenant/bot/session, có invalidate; không bê `staleTime: Infinity` sang mobile mặc định.
3. HTTP 401 trước khi nhận nội dung: chia sẻ một Future renew trong cùng identity; retry tối đa một lần/request sau khi backend xác nhận request bị từ chối chưa thực thi. Multipart retry phải tạo lại body từ nguồn file còn đọc được.
4. Renew thất bại hoặc vẫn 401: chuyển auth error và báo host đăng nhập lại. 403 báo thiếu quyền, 429 xử lý rate limit; không renew/retry vòng lặp.
5. Logout/đổi user, tenant, bot hoặc session: tăng generation ID, hủy history/upload/stream, xóa dữ liệu phiên và bỏ mọi kết quả cũ, kể cả token renew trả về muộn.

Không tự suy ra endpoint refresh từ web. Host có thể tái xác thực hoặc yêu cầu login khi không có refresh token. Không log token, nội dung chat/file, không đưa token vào URL. Backend phải kiểm tra ownership history/session/bot theo user/tenant/token; session ID và employee headers do client cấp không đủ để phân quyền.

### 5.3. State và race cần giải quyết

- Chỉ controller nhận send từ mọi nguồn; một send/stream đang hoạt động mỗi phiên trong MVP. Khóa gửi trong lúc nạp history ban đầu và upload chưa ready.
- Tách trạng thái init/history, upload và send. History lỗi không được âm thầm trở thành history rỗng; retry history không ghi đè optimistic message mới.
- ID ổn định cho message; lưu server/provider ID nếu có. Không sinh ID trong build; không coi client ID là idempotency key backend.
- Lỗi mạng sau POST có thể là trạng thái **chưa rõ backend đã xử lý hay chưa**. Đối soát history trước, không tự resend; user chủ động gửi lại vẫn cần cảnh báo ngắn theo tình huống nếu thao tác có side effect.
- Clear hiện chỉ xóa nội dung hiển thị, không xóa history server. V3 phải đặt nhãn đúng; “hội thoại mới” cần session rotation được backend hỗ trợ. Chưa thấy API xóa history end user trong service này.
- Reopen đối soát theo ID server; không deduplicate chỉ bằng text. Nếu thiếu pagination/ID/message status, ghi rõ giới hạn và yêu cầu backend bổ sung khi cần.

## 6. Streaming bằng Dart/Flutter

### 6.1. Khác biệt quan trọng với PLAN RN

Dart mobile có [`HttpClientResponse` dạng `Stream<List<int>>`](https://api.dart.dev/dart-io/HttpClientResponse-class.html). Vì vậy không cần mặc định đi qua XHR, polyfill Fetch hoặc native bridge như các nhánh khảo sát RN. Tuy nhiên byte chunk không tương đương SSE event/token; phải có parser và test gateway production.

**Ưu tiên spike `package:http` với `Client.send`/`StreamedResponse`**, dùng request có cancellation được hỗ trợ bởi client đã chọn. Tài liệu [http](https://pub.dev/packages/http) mô tả streamed response, client injection và `AbortableRequest`; phải xác minh hủy được cả trước response lẫn khi đọc body. Không dùng helper gom toàn bộ response để dựng streaming UI.

| Lựa chọn | Vai trò |
| --- | --- |
| `package:http` + parser Dart | Ưu tiên cho project hiện chưa có HTTP stack; nhỏ, đủ để spike POST stream/JSON/multipart |
| [Dio](https://pub.dev/packages/dio), stream response/CancelToken | Thay thế nếu app chủ đã dùng hoặc cần interceptor/upload progress; tránh thêm song song hai HTTP stack |
| `dart:io HttpClient` trực tiếp | Đường kiểm chứng/adapter thấp hơn nếu cần kiểm soát request; tự chịu nhiều logic auth/error/multipart hơn |
| Swift/Kotlin transport qua platform channel | Chỉ mở sau khi có lỗi/thiếu khả năng được chứng minh; chưa có lý do để mặc định cần |

Chưa pin phiên bản trong PLAN; lúc triển khai kiểm tra SDK, license, bảo trì và hành vi cancel. Không chọn package SSE chỉ hỗ trợ GET hoặc tự reconnect làm mặc định. Không giả định backend có WebSocket.

### 6.2. Parser, timeout và lifecycle

- Pipeline: bytes → UTF-8 decoder incremental → frame SSE → schema event → tích lũy câu trả lời → cập nhật UI có gom nhịp. Không decode từng byte chunk độc lập gây hỏng tiếng Việt/Trung/emoji.
- Parser xử lý frame bị chia, nhiều frame/chunk, LF/CRLF, comment/heartbeat, nhiều dòng `data:`, event/control fields và buffer cuối. Giới hạn buffer/frame, response và tần suất update để tránh dữ liệu lỗi làm tăng RAM vô hạn.
- Web hiện đọc JSON string, object có `type/text/message/session_id/provider_message_id`, hoặc plain text; cộng text theo delta, bỏ `[DONE]`. Cần fixture thật để xác nhận delta/snapshot, completion, error và metadata. Không lấy EOF hoặc `[DONE]` hiện bị bỏ qua làm bằng chứng completion contract đã đủ.
- Chỉ content event trở thành text; heartbeat/metadata không được lọt vào bubble. Lỗi giữa stream giữ phần đã nhận, đánh dấu chưa hoàn tất, không báo thành công.
- Có connect/header timeout, first-content timeout và idle timeout; heartbeat có thể reset timeout kết nối nhưng không nên che việc quá lâu chưa có nội dung. Giá trị chốt sau đo cùng backend, không dùng một số timeout chung cho mọi giai đoạn.
- `Future.timeout` chỉ giới hạn chờ không đủ làm chiến lược hủy mạng. Stop/close/dispose phải abort request, cancel subscription, dọn timer và bỏ callback cũ; không force-close shared client của app.
- Đề xuất hủy stream khi app thực sự vào background/paused trong MVP, resume tải history đối soát. Phân biệt inactive tạm thời do picker/system overlay để tránh hủy nhầm. Không tự nối tiếp generation nếu backend chưa có resume contract.
- Abort client không đảm bảo backend ngừng sinh/tool execution. Stop UI cần tên/giải thích phù hợp; backend cancellation là yêu cầu bổ sung nếu cần dừng tác vụ server thực sự.
- **Không tự reconnect POST, đổi sang `/send` hoặc replay sau khi request có thể đã được nhận.** Chưa thấy idempotency/resume contract; có thể tạo tin/tool action trùng. Lỗi auth nằm trong body sau chunk không được tự replay.

Spike đạt khi iOS/Android thật nhận nhiều content events trước khi kết thúc qua gateway dự kiến, Unicode đúng, Stop/close giải phóng tác vụ, không có listener/request cũ ghi state. Backend/proxy cần flush phù hợp; đổi Flutter không sửa được buffering phía server.

## 7. UI, Markdown, file và quy tắc nghiệp vụ

### 7.1. Flutter UI và hiệu năng render

- `ListView.builder` hoặc slivers lazy, stable keys, bubble chiều cao biến đổi; không dựng tất cả history bằng `Column`/`SingleChildScrollView`. Không dùng `shrinkWrap`/intrinsic sizing cho toàn bộ list dài.
- Tách header, composer và message đã hoàn tất khỏi bubble streaming. Gom update ban đầu khoảng 30–60 ms để thử, flush ngay khi complete/stop/error; đo rồi điều chỉnh. Đây là thông số thí nghiệm.
- Không reparse toàn bộ lịch sử hoặc toàn bộ Markdown dài mỗi token. Ưu tiên cache AST/kết quả các tin đã hoàn tất; với tin đang stream thử parse theo nhịp hoặc tách block hoàn tất và phần cuối đang gõ, đảm bảo sau complete render đúng toàn bộ.
- Chỉ cân nhắc isolate cho parse/normalize nặng khi profiling chỉ ra UI isolate bị chặn; không chuyển widget sang isolate và không tạo isolate cho từng chunk.
- Decode ảnh theo kích thước hiển thị, có placeholder/fallback; hạn chế nhiều GIF/ảnh lớn cùng lúc. `RepaintBoundary` áp dụng tại subtree có lợi sau đo, không bọc mọi bubble mặc định.
- Controller, focus/scroll/text editing controllers, stream subscription, timer và cache phải có owner/dispose rõ ràng. Không giữ toàn bộ cây UI sống sau close chỉ để mở lại nhanh khi chưa đo lợi ích/bộ nhớ.

Các nguyên tắc lazy build, giới hạn rebuild và tránh layout tốn kém dựa trên [Flutter performance best practices](https://docs.flutter.dev/perf/best-practices); không đảm bảo FPS nếu renderer Markdown/list vẫn được thiết kế kém.

### 7.2. Markdown và liên kết

Khảo sát renderer Markdown sinh widget Flutter, parser Dart/AST và hỗ trợ GFM bằng corpus câu trả lời thật; chưa chốt dependency. Chấp nhận khi có list lồng, link, bảng, code block dài, ảnh và cú pháp dở giữa stream. Bảng/code rộng được cuộn ngang, font lớn không làm composer hoặc bubble overflow; selection/copy không mất sau mỗi delta.

Không render bằng WebView để đạt bảng/HTML nếu mục tiêu là UI Flutter hoàn toàn. HTML/script từ model không được thực thi. Link mở qua allowlist scheme và callback host cho deep link; ảnh/file private cần authenticated download hoặc signed URL đúng scope, không nhét Bearer vào URL công khai. Asset path tương đối resolve theo `assetBaseUrl` đã chốt, không mặc định API host.

### 7.3. Attachment

- System document picker, một file/lần, 1 MiB và danh sách loại file web làm baseline; backend phải xác nhận MIME/size. Không tự xin quyền camera/microphone/storage rộng cho luồng chọn tài liệu.
- Model gồm local handle/path/URI, tên, MIME, size, remote path và trạng thái. Xử lý file cloud chưa tải, cancel picker, URI Android, tên Unicode, MIME thiếu; không giả định mọi picker đều trả path filesystem đọc trực tiếp được.
- Chọn → validate → upload multipart → ready → gửi `file_path` trong `files[]`. Send bị khóa khi upload; lỗi có retry/remove. Không tự đặt boundary sai hoặc gửi path rỗng.
- Thay file/đổi phiên phải abort hoặc bỏ upload cũ; retry phải đọc lại nguồn file hợp lệ. File tạm có owner/cleanup; không đọc file lớn toàn bộ vào RAM nếu có thể stream.
- Preview bitmap phù hợp; SVG hoặc loại chưa hỗ trợ hiện file tile nếu chưa có renderer an toàn. Mở file private kiểm tra auth, tải tạm và cleanup; không mặc định remote path là public URL.
- `files?: string` của history chưa đủ để khẳng định schema attachment. Cần mẫu thật, URL resolution, tên/MIME và thời hạn truy cập trước parity. Chưa thấy API xóa upload bỏ dở; retention/cleanup server là việc cần backend xác nhận.

### 7.4. Config, localization, quick replies

- Precedence đề xuất: override host → bot field tương ứng → default. Avatar web đang dùng runtime/URL rồi `icon`, `avatar`; greeting dùng runtime/URL rồi `configuration.greeting`, `configJson.greeting`. Không tự thêm `welcomeMessage` vào precedence khi chưa chốt.
- Web ChatWidget hiện seed tin bằng `defaultGreeting`, chưa dùng resolved greeting đó. V3 đề xuất dùng greeting đã resolve **chỉ sau khi history tải thành công và rỗng**; không chèn vào lịch sử có sẵn hoặc gửi lên backend như user message. Đây là điều chỉnh hành vi có chủ đích cần acceptance.
- API language giữ `vi/en/cn`; locale Flutter cho tiếng Trung ánh xạ sang `zh` phù hợp. UI strings có thể dùng ARB/gen-l10n hoặc localization được host inject, theo [hướng dẫn Flutter](https://docs.flutter.dev/ui/internationalization). Đổi language cập nhật nhãn/feature/request mới, không dịch lại history; mỗi request giữ context snapshot.
- Feature label giữ thứ tự đã lưu theo language → built-in → bản dịch khả dụng → intent; legacy string giữ quy tắc web. Không hardcode locale `vi` cho thời gian mọi ngôn ngữ như bubble web hiện tại.
- Giữ `tweak.type = tool_call`, intent và arguments theo helper web: lương là tháng hoàn tất trước, phép là năm/ngày hiện tại, giải trình là đầu/cuối tháng; arguments cấu hình ghi đè default. Không gắn tweak cho mọi intent tùy ý.
- Compose feature rồi sửa text phải bỏ selected feature như web. Chốt timezone nghiệp vụ, thử giao tháng/năm; không mặc định timezone thiết bị luôn đúng.
- Chốt cách đếm giới hạn 2.000: HTML maxlength và Dart `String.length` theo UTF-16 khác bộ đếm grapheme của TextField. Dùng cùng quy tắc với backend/web đã thống nhất, kiểm tra emoji và ký tự tổ hợp thay vì chỉ copy `maxLength: 2000`.

## 8. Kế hoạch đo trải nghiệm, độ mượt và hiệu suất

Tách hai câu hỏi: **V3 có đạt ngân sách UI?** và **V3 có tốt hơn V2 ở tình huống người dùng gặp?** Dùng profile mode trên thiết bị thật để phân tích frame; dùng release để xác nhận hành vi và latency. Debug không làm căn cứ kết luận hiệu năng. Tham khảo [Flutter performance profiling](https://docs.flutter.dev/perf/ui-performance).

### Phương pháp

- So sánh V2/V3 cùng thiết bị, OS, bot/session fixture, auth hợp lệ và cấu hình mạng. Tách cold open/warm open, cache, history rỗng/100/1.000 tin, message dài 10–20 nghìn ký tự và ảnh/bảng/code. Không coi 1.000 tin là backend đã hỗ trợ pagination.
- Đo hai lớp: server/fixture stream kiểm soát để tách chi phí client; API thật qua gateway để đánh giá end-to-end. Mỗi kịch bản latency có ít nhất khoảng 30 lần chạy, ghi p50/p95 và điều kiện đo, không chọn một lần nhanh nhất.
- Ma trận tối thiểu: Android cấu hình thấp và tầm trung trong phạm vi hỗ trợ; iPhone thấp nhất được sản phẩm hỗ trợ; thêm màn hình 120 Hz nếu thuộc target. Chốt model thiết bị trong giai đoạn 0.

| Chỉ số | Điểm đo | Mục tiêu thử nghiệm/điều kiện |
| --- | --- | --- |
| Mở shell | Tap launcher → frame chat đầu tiên | p95 ≤ 300 ms trên máy chuẩn; không phụ thuộc API |
| Chat ready | Tap → composer sẵn sàng sau auth/bot/history | Ghi riêng thời gian từng bước; đặt mục tiêu sau baseline, không ép một SLA cho mọi mạng |
| Nội dung đầu tiên | Tap send → text đầu tiên; đồng thời bytes/event → paint | Tách backend/network khỏi client; overhead event → paint p95 ≤ 100 ms trên fixture |
| Frame khi scroll + stream | DevTools UI/raster, frame bị quá ngân sách | Ngân sách khoảng 16,7 ms ở 60 Hz, 8,3 ms ở 120 Hz; mục tiêu frame trễ < 1% trên bài đo chuẩn |
| Memory | Process RSS + Dart heap trước/sau history và open/close | Không có xu hướng tăng liên tục qua 20 vòng sau warm-up/GC; đặt trần MB theo máy và baseline |
| Keyboard/typing | Nhập khi stream, resize/fullscreen | Không mất ký tự/composition, focus hoặc caret; composer luôn nhìn thấy |
| Startup/binary/CPU | App launch, artifact và phiên chat dài | Ghi tác động; V3 dùng engine app có sẵn, WebView plugin vẫn còn khi giữ V2 |

Các ngưỡng trên là **mục tiêu nghiệm thu ban đầu**, điều chỉnh có ghi lý do sau spike/baseline. Với V2, dùng thêm công cụ nền tảng/WebView cho CPU/memory/frame; Flutter DevTools không phản ánh đầy đủ việc render bên trong WebView. Không so Dart heap V3 với toàn bộ RSS V2 rồi kết luận tiết kiệm RAM.

Nếu V3 đạt parity nhưng không cải thiện chỉ số đang gây khó chịu, chưa chuyển mặc định; phân tích bottleneck Markdown/list/layout/network trước. Không đặt cam kết “Flutter nhanh hơn X%” trong kế hoạch.

## 9. Lộ trình và ước lượng

Ước lượng **ngày công kỹ thuật cho một người quen Flutter/Dart**, có hỗ trợ backend và thiết bị iOS/Android; chưa gồm chờ API/token, duyệt thiết kế, phát hành store hoặc add-to-app/web. Các giai đoạn sau phụ thuộc kết quả giai đoạn 0.

| Giai đoạn | Công việc | Đầu ra/điều kiện hoàn tất | Ngày công |
| --- | --- | --- | --- |
| 0. Contract, baseline, spike | API/auth/session, SSE fixture, POST stream/cancel hai nền tảng, khảo sát Markdown/picker và đo V2 | Chốt transport, completion/error schema, ma trận parity, máy chuẩn; ghi blocker | 2–4 |
| 1. Domain và dữ liệu | Model/config/context, repository/API, renew, session isolation, controller/parser | Test contract/race/cancel; không phụ thuộc UI để chạy nghiệp vụ | 3–5 |
| 2. Text MVP Flutter | View/shell/header/list/composer, stream/Stop, quick replies, language, Markdown cơ bản | Chat bằng token thật trên iOS/Android, xử lý lifecycle và keyboard | 4–6 |
| 3. Hoàn thiện parity | File upload/history preview/open, GFM, scroll/selection, theme/accessibility | Checklist chức năng đối chiếu V2 đạt, corpus Markdown không lỗi layout | 3–5 |
| 4. Đo, ổn định, rollout | Race/network/device tests, profile/release, so V2/V3, docs tích hợp và fallback | Báo cáo chỉ số, nghiệm thu, có chọn V2/V3 và rollback | 3–5 |

**Text MVP: 9–15 ngày công. Bản đủ phạm vi thay V2: 15–25 ngày công.** Đây là ước lượng ban đầu, không phải benchmark hay cam kết lịch. Nếu cần backend idempotency/pagination/cancel hoặc auth cookie mới, estimate riêng. Nếu phải viết transport nền tảng, dự trù thêm 4–8 ngày công để khảo sát/triển khai rồi ước lượng lại; không coi đó là bước bắt buộc.

Đầu ra mỗi giai đoạn phải review được: contract/fixtures → controller và test → demo text → checklist parity → báo cáo đo và hướng dẫn nhúng. Chỉ tách package tái sử dụng sau khi API host integration ổn định; estimate phát hành SDK cho nhiều app là hạng mục bổ sung.

## 10. Kiểm thử, nghiệm thu và rollout

### Kiểm thử khi triển khai

- Unit: mapping sender/file/config, language/features, tool date boundaries/timezone; parser byte split/Unicode/CRLF/heartbeat/multiline/metadata/error/completion/EOF theo contract, giới hạn buffer.
- Controller: double send từ composer/quick replies, history về muộn, upload thay file, Stop/close, logout trong lúc renew, đổi session/bot; request cũ không ghi vào phiên mới.
- Auth/API: public/protected, nhiều 401 chỉ renew một lần, 403/429, renew fail, cookie nếu có; SSE progressive qua gateway và upload V1, private download, history ownership giữa hai user/tenant.
- Widget: loading/error/retry, composer không gửi khi IME composing, scroll không giật khi đọc tin cũ, font lớn, theme, Semantics, selection và Markdown dang dở.
- Thiết bị/profile/release: iOS/Android, background/resume/system picker, bàn phím Việt/Trung, landscape/safe area/edge-to-edge, TalkBack/VoiceOver, mạng chậm/mất mạng/lỗi giữa stream, mở đóng lặp và file cloud.
- Lúc triển khai chạy `flutter analyze`, test liên quan, integration test và build release hai nền tảng theo môi trường ký của app. Test mock không chứng minh gateway streaming hoặc phân quyền thật.

### Điều kiện chuyển V3 thành mặc định

1. Auth/session/ownership được backend xác nhận; không rò state/dữ liệu giữa tài khoản.
2. Streaming, Stop/lifecycle và attachment trong phạm vi parity hoạt động trên cả hai nền tảng. Nếu chọn chỉ `/send`, phải chốt lại phạm vi sản phẩm, không gọi là tương đương streaming.
3. UI/Markdown/quick replies/language có acceptance checklist, không còn lỗi chặn sử dụng; có số đo so V2 và ngân sách hiệu năng đã chốt.
4. Host chọn V2/V3 **trước khi mở phiên**; rollout nội bộ → nhóm nhỏ → mở rộng theo crash/error/latency đã loại PII. Có tài liệu nhúng/config/auth/lifecycle.
5. Rollback hủy V3 và chọn V2 ở lần mở tiếp theo; chỉ dùng lại session khi contract hỗ trợ, không replay thao tác đang gửi. Theo dõi lỗi render, auth, upload, stream theo loại lỗi thay vì log nội dung chat.

Giữ V1/V2 và local plugin patch trong quá trình chuyển tiếp. Chỉ đề xuất loại WebView/dependency/patch sau khi không còn consumer cần và có quyết định riêng; khi còn fallback, không hứa APK/IPA sẽ giảm kích thước.

## 11. Điểm cần xác nhận trước khi triển khai

Những câu hỏi này không chặn lập PLAN, nhưng là đầu vào của giai đoạn 0:

| Cần xác nhận | Tác động |
| --- | --- |
| Chỉ app Flutter mobile, hay còn native host/website? | Widget trực tiếp, add-to-app và Flutter Web là ba phạm vi khác nhau |
| API/asset host dev-UAT-prod; Bearer hay cookie? | Transport, auth và URL resolution; tránh gọi nhầm frontend |
| Public/restricted policy, host auth/renew thật và identity updates? | Ready, retry, logout và isolation |
| Session cấp bởi ai, scope user/tenant/bot, tạo mới/xóa? | Ownership, clear/new conversation, reopen |
| SSE delta/snapshot/completion/error/heartbeat; idempotency/resume/server cancel? | Parser, Stop và ngăn gửi/tool trùng |
| History pagination/ID/schema file, provider ID có đối soát được không? | List dài, unknown outcome, file cũ |
| Header context/client ID/language và timezone nghiệp vụ? | Tương thích API và tool arguments |
| Upload V1/V2, size/MIME, signed URL/private file, retention? | Attachment end-to-end và cleanup |
| Mức parity Markdown/selection/accessibility; máy thấp nhất, 60/120 Hz? | Acceptance, performance budget và effort |
| Có cần server cập nhật UI ngay không? | V3 UI thay đổi theo release app; remote config chỉ nên điều khiển schema có hỗ trợ, không thay được code mới |

**Quyết định đề xuất:** triển khai V3 bằng Flutter widgets và Dart controller/API/parser, ưu tiên spike POST SSE cùng auth/session và baseline V2. Giữ backend contract đã xác minh, đo lợi ích UX/hiệu năng trên thiết bị thật trước khi chuyển mặc định. Flutter giúp kiểm soát trải nghiệm trực tiếp hơn; mức cải thiện thực tế là kết quả cần chứng minh trong triển khai.
