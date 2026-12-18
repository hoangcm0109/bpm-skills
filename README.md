# bpm-skills

Agent skills cho hệ sinh thái BPM của Dai Nam University — hiện tập trung vào **form dynaform**:

- thư viện `@dnu/dynaform-builder` (repo `fe_dynaform`)
- module sử dụng thư viện: `mfe-dynaform`

Một repo, một plugin, dùng được cho **Claude Code** và **Codex**.

## Skill

| Skill | Cụm chức năng |
|---|---|
| [`dynaform-build-form`](skills/dynaform-build-form/SKILL.md) | Điểm vào: yêu cầu → viết thẳng form JSON → tự kiểm theo checklist → nạp. Chỉ tài liệu, không script |
| [`dynaform-form-design`](skills/dynaform-form-design/SKILL.md) | Thiết kế form đẹp trước khi viết JSON: brief, outline duyệt, card/nhóm, tiêu đề, callout, nhịp cột, thang chấm thẩm mỹ |
| [`dynaform-components`](skills/dynaform-components/SKILL.md) | Danh mục component & chọn type |
| [`dynaform-validation`](skills/dynaform-validation/SKILL.md) | Validation, matchField, thông báo lỗi |
| [`dynaform-logic-events`](skills/dynaform-logic-events/SKILL.md) | Event theo từng control, rule điều kiện, action engine đầy đủ, công thức flow (submit, chọn → điền, dialog, bảng…) |
| [`dynaform-layout`](skills/dynaform-layout/SKILL.md) | Lưới 12 cột, số cột từng control, responsive, container/columns/grid/tab/steps, công thức bố cục, theme |
| [`dynaform-data-source`](skills/dynaform-data-source/SKILL.md) | Option tĩnh/API/phụ thuộc, giá trị điền sẵn |
| [`dynaform-embed-lib`](skills/dynaform-embed-lib/SKILL.md) | Cài đặt & nhúng lib vào app/MFE |
| [`dynaform-mfe-module`](skills/dynaform-mfe-module/SKILL.md) | Quy ước trong repo mfe-dynaform |
| [`dynaform-agent-tools`](skills/dynaform-agent-tools/SKILL.md) | Tool cho AI agent: 14 server tool (MCP dynaform-service), client tool trong editor, giao thức SSE gateway ⇄ editor, nối host / chat UI ngoài |

## Cài đặt & cập nhật

Phiên bản hiện tại: **0.17.0** (xem [`CHANGELOG.md`](CHANGELOG.md)) — khớp lib `@dnu/dynaform-builder` tag `v6.10.1` (tên component mới: host `DynamicFormBuilder`, core `DynamicCoreBuilder`, không còn `shellUrl`; lib < 6 dùng tên cũ, xem bảng đổi tên trong `dynaform-embed-lib`); các tính năng 5.3.0–5.6.6 nằm trong tag `v5.6.7` (không có tag riêng); **biến môi trường** `@{NAME}` cần tag `v5.8.3` trở lên (theo project của form cần `v6.8.0`+, `form.env_values` từ `GET /form-designs/:id` và `REF_KEYS` đầy đủ cần `v6.9.3`+, `navigate.download` thay trong `headers`/`body` cần `v6.10.1`); khoá `showShadow` cần `v5.9.0`+; `@{NAME}` ở `navigate`/upload/Link/Image cần `v6.3.0`+; chart ECharts, kiểu chart mới (gauge gộp vào `chart`), `dataset_mapping` và `inputs.from.dataset` cần `v6.4.0`+; chiều cao control (`styles.height`) cần `v6.6.0`+; `$runtime.user.*`, `navigate.download` POST, `visibleWhen`/`readonlyWhen`, `image.urlField` cần `v6.7.0`+; `table` selected rows và `rowSelectionDisabledWhen` cần `v6.8.2`+; `idForms` cần `v6.9.0`+; `activeOnly` cần `v6.9.2`+; nguồn `database` cần `v6.9.3`+; Define batching (`properties.define`) cần `v6.10.0`+; riêng `dynaform-agent-tools` cần bản lib có agent bridge (export `createSseRunAgentTurn`) — **không có trong `v5.6.7`**, kiểm tag bằng `git ls-remote --tags` trước khi ghi version.

### Claude Code

**Cài lần đầu** (gõ trong Claude Code, hoặc dùng CLI tương ứng):

```text
/plugin marketplace add hoangcm0109/bpm-skills
/plugin install bpm-skills@bpm-skills
```

```bash
claude plugin marketplace add hoangcm0109/bpm-skills
claude plugin install bpm-skills@bpm-skills
```

**Cập nhật lên bản mới nhất** — hai bước (kéo marketplace về, rồi cập nhật plugin), sau đó khởi động lại Claude Code:

```bash
claude plugin marketplace update bpm-skills
claude plugin update bpm-skills@bpm-skills
```

Hai lệnh trên cũng có trong menu `/plugin` của Claude Code. Skill mới chỉ có hiệu lực ở phiên mở **sau** khi cập nhật.

Kiểm tra đã lên đúng bản:

```bash
claude plugin list        # dòng bpm-skills@bpm-skills phải hiện Version: 0.17.0
```

Lưu ý:

- Claude Code chỉ nhận bản mới khi `version` trong `.claude-plugin/plugin.json` **tăng**. Nếu `update` báo đã là bản mới nhất mà repo vừa có commit mới, nghĩa là commit đó chưa bump version.
- Đã clone repo về máy thì thay `hoangcm0109/bpm-skills` bằng đường dẫn thư mục clone khi `marketplace add`.
- Auto-update của marketplace chỉnh trong menu `/plugin`. Muốn xem diff trước khi lên bản mới thì để tắt và cập nhật tay — xem [`docs/security/using-skills.md`](docs/security/using-skills.md).
- Skill xuất hiện dạng `bpm-skills:dynaform-build-form`, … Gỡ bản cũ nếu lỗi cache: `claude plugin uninstall bpm-skills@bpm-skills` rồi cài lại.

### Codex

Manifest: `.codex-plugin/plugin.json` (skills ở `./skills/`) và marketplace `.agents/plugins/marketplace.json`.
Thêm marketplace từ git trong `~/.codex/config.toml`:

```toml
[marketplaces.bpm-skills]
source_type = "git"
source = "https://github.com/hoangcm0109/bpm-skills.git"

[plugins."bpm-skills@bpm-skills"]
enabled = true
```

Cập nhật: để Codex kéo lại marketplace từ git (dùng lệnh `marketplace` trong CLI Codex của bạn — chưa kiểm chứng ở repo này), rồi mở phiên Codex mới. Nếu không có lệnh cập nhật, xoá thư mục cache của marketplace `bpm-skills` trong `~/.codex/` để Codex clone lại.

### Dùng trực tiếp không qua plugin

Chép (hoặc symlink) thư mục `skills/<tên>` vào `.claude/skills/` hoặc `.agents/skills/` của dự án. Cập nhật = `git pull` repo rồi chép lại (symlink thì chỉ cần `git pull`).

### Người bảo trì: phát hành bản mới

1. Sửa skill theo quy tắc trong [`AGENTS.md`](AGENTS.md) và đi hết [checklist review](docs/security/review-checklist.md) (đặc biệt: không có mã thực thi).
2. Bump `version` đồng bộ ở `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`; ghi vào `CHANGELOG.md`.
3. Commit + push `main`. Người dùng chạy hai lệnh cập nhật ở trên.

### Ví dụ của từng skill

Mỗi skill có `references/examples.md` (giải thích) và các ví dụ dài ở `references/example-*.md`. **Không có file nào chạy được**: `example-contact-json.md` là form JSON hoàn chỉnh; các ví dụ khác viết bằng *khoá gọn* (ký hiệu tài liệu) và quy đổi theo `skills/dynaform-build-form/references/form-json.md` §10.

| Skill | Ví dụ | Giải thích |
|---|---|---|
| `dynaform-build-form` | `example-contact-json` (JSON đầy đủ), `example-spec`, `example-layout`, `example-wizard` | `references/examples.md` |
| `dynaform-form-design` | `example-before-after` (form thật trước/sau + chấm điểm), `patterns` (5 khuôn mẫu) | `references/examples.md` |
| `dynaform-components` | `example-input-catalog`, `example-layout-controls` | `references/examples.md` |
| `dynaform-validation` | `example-validation` | `references/examples.md` |
| `dynaform-logic-events` | `example-rules`, `example-flows`, `example-table-row-actions` | `references/examples.md` |
| `dynaform-layout` | `example-layout-recipes` | `references/examples.md` |
| `dynaform-data-source` | `example-data-source` | `references/examples.md` |
| `dynaform-embed-lib` | — (13 ví dụ TSX) | `references/examples.md` |
| `dynaform-mfe-module` | — (domain mới từ endpoint tới route) | `references/examples.md` |
| `dynaform-agent-tools` | — (stream SSE, gateway, host TSX, chat UI ngoài) | `references/examples.md` |

## Bảo mật

Skill điều khiển hành vi của agent (bộ này chỉ gồm tài liệu markdown, không có script) và form JSON có thể chứa script/URL — đọc [`SECURITY.md`](SECURITY.md) trước khi dùng:
[dùng skill an toàn](docs/security/using-skills.md) · [an toàn form JSON](docs/security/form-json-safety.md) · [checklist review](docs/security/review-checklist.md).

## Cấu trúc

```text
.claude-plugin/    plugin.json + marketplace.json (Claude Code)
.codex-plugin/     plugin.json (Codex)
.agents/plugins/   marketplace.json (Codex)
skills/            mỗi thư mục = một skill (SKILL.md + references/, chỉ markdown)
AGENTS.md          quy tắc khi sửa repo này
SECURITY.md        chính sách bảo mật; docs/security/ chứa hướng dẫn chi tiết
```

## Nguồn sự thật

Skill được viết từ code thật: `fe_dynaform` (`src/models/FormComponent.ts`, `src/lib/builder-core` + `src/lib/builder-host`, `src/lib/ai`, `docs/`)
và `mfe-dynaform` (`.skills/`, `src/pages/formManager`). Khi lib đổi (đặc biệt shape JSON, action engine, registry component),
cập nhật `skills/dynaform-build-form/references/form-json.md`, `checklist.md` và các skill tương ứng.
