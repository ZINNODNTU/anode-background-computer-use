# Anode Background Computer Use — Multi-tasking & Live Observability

> **Research + reference architecture** for operating AI computer-use agents in a separate Windows child session, keeping the human's desktop usable while exposing live previews, action timelines and safe takeover controls.
>
> **Status:** design/documentation repository (not a completed executable integration). **Updated:** 2026-12-05.
>
> **Tiếng Việt:** Đây là repository nghiên cứu và thiết kế, **chưa phải phần mềm đã triển khai và kiểm thử**.

### Infographic ? Research concept (minh h?a ki?n tr?c ?? xu?t)

![Anode + AI Computer Use ? concept architecture, separate human desktop and AI Windows child session, monitoring, strengths and limitations](assets/anode-ai-computer-use-research-concept.webp)

> **Note:** Concept infographic for community discussion, **not** an actual screenshot of a finished application. Live monitoring, agent orchestration and takeover are proposed features; Anode already provides a built-in viewer.

## 1. Vấn đề / Problem

Một computer-use agent thường cần click, gõ phím, chuyển focus và chụp màn hình. Khi chạy trên desktop chính, người dùng và agent có thể tranh nhau chuột/bàn phím, mất focus, sai mục tiêu thao tác hoặc gây gián đoạn công việc. Mục tiêu là **phân tách bề mặt điều khiển**, nhưng vẫn **quan sát và can thiệp được**.

## 2. Giải pháp / Proposed approach

Dùng [Anode](https://github.com/skulitom/Anode) làm **execution seat** (Windows child session riêng); kết nối AI qua Anode MCP/CLI hoặc chạy một engine computer use tương thích **bên trong seat**; bổ sung **observer** để xem live preview và activity log, **session manager** để phân phối công việc và **lease manager** để ngăn agent/nguời dùng thao tác đồng thời trong cùng seat.

```mermaid
flowchart LR
  Human[Human on main desktop] --> UI[Observer UI]
  AgentA[AI Agent A] --> Scheduler[Task scheduler]
  AgentB[AI Agent B] --> Scheduler
  Scheduler --> Lease[Exclusive seat lease / queue]
  Lease --> Adapter[Anode MCP / CLI adapter]
  Adapter --> Seat[Windows child session / seat]
  Seat --> Apps[GUI apps and headed browser]
  Seat --> Capture[Capture + accessibility]
  Capture --> Observer[Preview / events / action timeline]
  Observer --> UI
  UI --> Takeover[Pause / Take over / Resume]
  Takeover --> Lease
```

**Phân biệt quan trọng:** Anode hiện tại giới hạn **một seat trên mỗi PC**, nhiều agent **thay phiên** thông qua lease; không thể suy ra mỗi agent có một desktop độc lập và chạy GUI đồng thời. Đa nhiệm có thể là (a) người dùng + một agent hoạt động đồng thời ở hai session; (b) nhiều tác vụ AI được xếp hàng/chuyển lượt; (c) các tác vụ không cần GUI chạy song song ngoài seat. Muốn nhiều GUI agent đồng thời thực sự cần thêm VM/remote host hoặc giải pháp khác.

### Những lợi thế nổi bật cần phân biệt rõ

**1. Không cần máy ảo Windows.** Anode sử dụng Windows Child Session trên hệ điều hành hiện tại, không phải cài thêm Windows khách, tạo ổ đĩa VM hoặc quản trị một máy ảo riêng. Các ứng dụng bên trong seat vẫn tiêu thụ tài nguyên; mức tiết kiệm CPU/RAM so với VM là **giả thuyết cần benchmark**, không phải kết quả đã đo trong repo này.

**2. Tận dụng tài khoản Windows đang sử dụng.** Child Session chạy với tài khoản của người dùng, không phải tạo tài khoản Windows thứ hai. Windows cố gắng tái sử dụng thông tin xác thực, **nhưng vẫn có thể yêu cầu nhập lại mật khẩu qua hộp thoại đăng nhập của Windows** (chẳng hạn khi đăng nhập bằng PIN/Windows Hello hoặc reconnect thất bại). Vì vậy không nên quảng bá là “luôn luôn không cần đăng nhập lại”.

**3. Duy trì phiên đăng nhập trình duyệt Anode.** Chrome/Edge trong Anode sử dụng **profile riêng** và có thể giữ cookie, trạng thái đăng nhập qua những lần chạy sau. Người dùng thường chỉ cần đăng nhập ban đầu trong profile đó, trừ khi dịch vụ yêu cầu xác thực lại. **Không tự thừa hưởng phiên Chrome/Edge trên desktop chính.**

**4. Độc lập chuột, bàn phím và focus.** AI thao tác trong seat, còn người dùng tiếp tục làm việc trên desktop chính. Điều kiện là Computer Use Engine phải gửi đúng phiên Windows; không được âm thầm chuyển thao tác sang desktop chính khi seat gặp lỗi.

**5. Có khả năng quan sát và tích hợp.** Anode cung cấp Viewer, ảnh chụp và giao diện MCP/CLI. Dashboard giám sát, action timeline, cơ chế bàn giao quyền điều khiển và quản lý nhiều agent trong repository này **mới là kiến trúc đề xuất**.

**Nguồn:** [Anode README](https://github.com/skulitom/Anode), [USAGE](https://github.com/skulitom/Anode/blob/main/docs/USAGE.md), [SECURITY](https://github.com/skulitom/Anode/blob/main/docs/SECURITY.md).


## 3. Điểm mạnh / Strengths

| Ưu điểm | Giá trị | Điều kiện / caveat |
| --- | --- | --- |
| Chuột và focus riêng | Người dùng tiếp tục làm việc trên desktop chính | Phụ thuộc ứng dụng và khả năng input trong seat |
| GUI thật | Điều khiển ứng dụng Windows và headed browser | Không phải mọi UI/game/protected surface đều hỗ trợ |
| Quan sát theo nhu cầu | Viewer của Anode có thể mở bằng `anode show`; observer nâng cao là **đề xuất** | Chưa có dashboard/timeline hoàn chỉnh trong repo này |
| MCP/CLI | Dễ gắn với agent orchestration có sẵn | Agent phải sử dụng công cụ Anode; không tự động chuyển built-in computer use |
| Không nhất thiết dùng VM | Có thể nhẹ hơn VM đầy đủ trong vài cấu hình | Cần đo CPU/RAM, chưa có benchmark của repo này |
| Quyền can thiệp | Có thể thiết kế pause, takeover, handback | Phải xây state machine và cơ chế khoá thao tác |

### Giới hạn quan trọng: một seat không có nghĩa một ứng dụng

**Anode hiện hỗ trợ một Child Session (seat) đang hoạt động trên mỗi PC.** Một seat **có thể mở nhiều ứng dụng**; tuy nhiên tất cả ứng dụng trong seat dùng chung focus, con trỏ và hàng đợi input của seat. Vì vậy **hai AI Agent không được đồng thời nhập liệu/click độc lập trong cùng seat**; cần chia lượt bằng lease và task queue.

Một hạn chế **khác** là **single-instance application**: một số ứng dụng Windows chỉ cho phép một instance trên một tài khoản, dẫn đến việc không mở được bản sao trong Anode nếu desktop chính đã chạy ứng dụng đó. Đây là vấn đề của **ứng dụng**, không phải quy tắc “mỗi seat chỉ chạy một ứng dụng”.

Để chạy nhiều AI điều khiển những desktop GUI **thật sự độc lập cùng lúc**, cần backend bổ sung như nhiều VM, remote machines hoặc các môi trường có phiên độc lập khác. Anode cũng **không phải sandbox** vì chia sẻ tài khoản, file và quyền truy cập với máy chính.


## 4. Điểm yếu & rủi ro / Limitations

| Giới hạn | Hệ quả | Hướng xử lý |
| --- | --- | --- |
| Một Anode seat/PC | Không có nhiều GUI agents độc lập chạy song song trên cùng seat | Lease + queue; VM/remote Windows cho true parallelism |
| Windows Pro/Enterprise/Education/Server x64 | Không phù hợp Windows Home, macOS, Linux | Capability check và lựa chọn backend khác |
| Seat chạy cùng tài khoản Windows | Chia sẻ file, quyền, mạng; **không phải security sandbox** | Least privilege, secrets redaction, hạn chế quyền, VM khi cần isolation |
| Ứng dụng single-instance | Có thể quay lại phiên chính thay vì mở trong seat | Phát hiện session/window PID và fail closed |
| Focus/capture đặc biệt | Protected video/exclusive fullscreen/GPU/game có thể lỗi | Preflight screenshot + click + type + verify |
| Đăng nhập seat | Có thể yêu cầu mật khẩu Windows qua dialog của Windows; reconnect có thể yêu cầu lại | Người dùng tự nhập, không lưu/auto-fill mật khẩu |
| Viewer & streaming | Có thể tăng CPU/RAM/băng thông, lộ thông tin nhạy cảm | On-demand, adaptive FPS, access control, retention |
| Nhiều engine cùng điều khiển | Click/type chồng lấn, trạng thái không xác định | **Một control owner mỗi seat**, lease TTL và handoff |
| Không đồng nghĩa background mọi engine | Engine có thể vẫn nhắm desktop chính | Validate process/session targeting; không tự fallback sang main desktop |

## 5. Chế độ quan sát đề xuất / Observability modes

| Chế độ | Hành vi đề xuất | Mục tiêu |
| --- | --- | --- |
| Hidden | Không stream liên tục; ảnh chụp khi agent cần | Giảm overhead |
| Thumbnail | 1–2 FPS, tuỳ tải | Xem nhanh trạng thái |
| Focused live view | Khoảng 8–15 FPS, điều chỉnh theo máy | Giám sát trực tiếp |
| Takeover | Dừng hành động của agent; người dùng được quyền thao tác trong seat | Sửa lỗi, đăng nhập, trợ giúp |

**Lưu ý:** FPS là **mục tiêu thiết kế**, không phải số đo/khả năng bảo đảm của Anode. Preview hình ảnh ≠ action log: timeline đáng tin cần được tạo từ các tool calls, kết quả và bằng chứng sau thao tác; không suy luận hành động từ video đơn thuần.

### Ví dụ action event (schema đề xuất)

```json
{
  "timestamp": "2026-12-05T13:31:15Z",
  "task_id": "task-123",
  "agent_id": "agent-a",
  "seat_id": "anode-primary",
  "action": "click",
  "target": "search-field",
  "status": "verified",
  "screenshot_ref": "local://redacted/task-123/0015.png",
  "duration_ms": 420
}
```

**Không log** mật khẩu, cookie, token, thông tin nhạy cảm; ảnh chụp phải được bảo vệ và có thời hạn lưu.

## 6. Tích hợp Computer Use Engine — 2 hướng

**A. Native Anode path (ưu tiên cho MVP):** `Agent → Anode MCP/CLI → seat input/capture/UI accessibility → target app`.

**B. Hosted engine in seat (thí nghiệm):** `Agent → external computer-use MCP engine running inside Anode seat → target app`. Tài liệu Anode có thử nghiệm với **Windows-MCP** trong seat (22/10/2026, 13 tool calls không báo lỗi, không thay đổi pointer/foreground máy chính; **không có người thao tác đồng thời trong phép thử**). Đừng suy diễn rằng mọi engine hỗ trợ phương án B mà không cần chỉnh sửa.

## 7. Định nghĩa hoàn thành / Acceptance criteria

- [ ] Agent không di chuyển chuột vật lý, không lấy focus của desktop chính trong bài test tương tác song song.
- [ ] Tất cả screenshot, click, keyboard events được xác minh thuộc **đúng Windows session**.
- [ ] Live viewer đóng/mở không làm chết task đang chạy.
- [ ] Task timeline phản ánh tool invocation, result, verification, error.
- [ ] Pause/takeover/resume không gây thao tác trùng hay replay lệnh không chắc chắn.
- [ ] Hai agent tranh seat được xếp hàng, không click cùng lúc.
- [ ] Không tự chuyển sang desktop chính khi seat lỗi.
- [ ] Có đo RAM, CPU, FPS, latency, disk và memory retention.
- [ ] Credentials được người dùng nhập vào Windows dialog, không AI capture/lưu.

## 8. Tài liệu trong repo

- [Architecture & lifecycle](docs/ARCHITECTURE.md)
- [Ưu/nhược điểm và so sánh](docs/TRADEOFFS.md)
- [Kế hoạch và test matrix](docs/ROADMAP-AND-TESTS.md)
- [Security, privacy & observability](docs/SECURITY-AND-OBSERVABILITY.md)
- [Nguồn và mức độ xác minh](docs/REFERENCES.md)
- [Event mẫu](examples/action-event.json)

### Open research: mong muốn đóng góp thêm giải pháp cho cộng đồng

Repository được xây dựng để **chia sẻ nghiên cứu công khai**, ghi nhận ưu/nhược điểm của Anode và trao đổi các giải pháp khả thi cùng cộng đồng AI/Windows Automation. Đây **không phải bản thương mại, không phải sản phẩm đã hoàn thiện**.

Rất hoan nghênh Issues/Pull Requests về **Windows-MCP / Claude Code / Codex integration**, quan sát màn hình và action log, xử lý ứng dụng single-instance, tối ưu RAM/CPU/FPS, cơ chế điều phối nhiều agent và benchmark có thể tái hiện. Khi chia sẻ kết quả, hãy phân biệt tính năng Anode đã hỗ trợ với ý tưởng/giải pháp đang đề xuất.

Đọc [Hướng dẫn đóng góp và đề tài mở](docs/COMMUNITY-CONTRIBUTIONS.md). Mọi đóng góp về tài liệu, thử nghiệm hoặc cách tiếp cận thay thế đều hữu ích.


## 9. Related projects & attribution

- [Anode](https://github.com/skulitom/Anode) — independent background Windows child session and MCP/CLI; **dependency/reference, not part of this repository**.
- [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) — alternative computer-use tools; see Anode integration report.
- [BgDesk / background-computer-use](https://github.com/enwong93-sketch/background-computer-use) — alternative separate-session approach and monitoring UX reference; **not Anode-based**.

This project is **not affiliated with** Anode maintainers. Source conclusions and tested-vs-proposed claims are documented in [references](docs/REFERENCES.md).

## License

Documentation and original reference material: [MIT](LICENSE). Third-party projects retain their own licenses.
