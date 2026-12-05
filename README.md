# Anode Background Computer Use — Multi-tasking & Live Observability

> **Research + reference architecture** for operating AI computer-use agents in a separate Windows child session, keeping the human's desktop usable while exposing live previews, action timelines and safe takeover controls.
>
> **Status:** design/documentation repository (not a completed executable integration). **Updated:** 2026-12-05.
>
> **Tiếng Việt:** Đây là repository nghiên cứu và thiết kế, **chưa phải phần mềm đã triển khai và kiểm thử**.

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

## 3. Điểm mạnh / Strengths

| Ưu điểm | Giá trị | Điều kiện / caveat |
| --- | --- | --- |
| Chuột và focus riêng | Người dùng tiếp tục làm việc trên desktop chính | Phụ thuộc ứng dụng và khả năng input trong seat |
| GUI thật | Điều khiển ứng dụng Windows và headed browser | Không phải mọi UI/game/protected surface đều hỗ trợ |
| Quan sát theo nhu cầu | Viewer của Anode có thể mở bằng `anode show`; observer nâng cao là **đề xuất** | Chưa có dashboard/timeline hoàn chỉnh trong repo này |
| MCP/CLI | Dễ gắn với agent orchestration có sẵn | Agent phải sử dụng công cụ Anode; không tự động chuyển built-in computer use |
| Không nhất thiết dùng VM | Có thể nhẹ hơn VM đầy đủ trong vài cấu hình | Cần đo CPU/RAM, chưa có benchmark của repo này |
| Quyền can thiệp | Có thể thiết kế pause, takeover, handback | Phải xây state machine và cơ chế khoá thao tác |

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

## 9. Related projects & attribution

- [Anode](https://github.com/skulitom/Anode) — independent background Windows child session and MCP/CLI; **dependency/reference, not part of this repository**.
- [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) — alternative computer-use tools; see Anode integration report.
- [BgDesk / background-computer-use](https://github.com/enwong93-sketch/background-computer-use) — alternative separate-session approach and monitoring UX reference; **not Anode-based**.

This project is **not affiliated with** Anode maintainers. Source conclusions and tested-vs-proposed claims are documented in [references](docs/REFERENCES.md).

## License

Documentation and original reference material: [MIT](LICENSE). Third-party projects retain their own licenses.
