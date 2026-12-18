# Changelog

Phiên bản plugin (`version` trong manifest) tăng mỗi khi nội dung skill đổi — Claude Code chỉ cập nhật khi `version` tăng.
Cách cập nhật: xem [README → Cài đặt & cập nhật](README.md#cài-đặt--cập-nhật).

## 0.17.0 — 2026-12-18 (khớp lib v6.10.1: biến ENV theo project, table selection, idForms, activeOnly, nguồn database, Define batching, 14 MCP tool)

Đồng bộ skill từ lib `v6.6.0` lên `v6.10.1` (`fe_dynaform` tag `v6.10.1`, commit `4289473`), `dynaform-service`, `mfe-dynaform` và schema 14 MCP server tool ngày 2026-12-18. Host: `mfe-dynaform` và `mfe-workflow` ghim `#v6.10.1`, `mfe-shell-app` nạp `vendor/dnu-dynaform-builder-6.10.1.tgz`.

- **`dynaform-embed-lib`** (+ `references/examples.md`): tag mẫu `#v6.10.1`, mẹo lockfile pnpm (tag object `3ea7c25…` → commit `4289473…`), trạng thái ba host; bổ sung mục Từ `6.7.0`, `6.8.0 → 6.8.2`, `6.9.0 → 6.9.3`, `6.10.0 → 6.10.1`; thêm prop `idForms`, `activeOnly`, `DynamicFormBuilderHandle.getFormHandle`, `config.define` + `setGlobalDefineConfig` / `clearDefineBatchCache`, `docs/DEFINE_BATCHING.md`.
- **`dynaform-data-source`**: biến môi trường `@{NAME}` theo `project_id` (`scope: "project"`, thắng biến global cũ, thiếu giá trị thì không rơi về global); `GET /v1/form-designs/:id` trả sẵn `env_values` (hỗ trợ form public), `REF_KEYS` đủ `authConfig`/`linkUrl`/`uploadApiUrl`/`uploadHeaders`/`uploadAuth`, `navigate.download` thay trong `headers`/`body`; thêm mục **Danh mục Define gom request (`properties.define`, 6.10.0)**, **Nguồn `database` (6.9.3)** và **Ngữ cảnh người dùng `@{runtime.user.*}` (6.7.0)**.
- **`dynaform-components`**: `columns` tới 12 bucket khi import; `table` bật `rowSelection` publish mảng dòng chọn thành giá trị field + bắn `change`, thêm `props.table.rowSelectionDisabledWhen` (6.8.2); sửa `file` `localOnly` (6.9.1); ghi chú `image.urlField`, `visibleWhen`/`readonlyWhen` cho form import (6.7.0).
- **`dynaform-logic-events`**: thêm `table` vào event `change` (6.8.2); `$runtime.user.<path>` (6.7.0); `navigate.download` hỗ trợ `POST` kèm body/headers và thay `@{NAME}` (6.7.0 / 6.10.1); `RequestFieldMapping.omitEmpty` (6.7.0).
- **`dynaform-mfe-module`**: cập nhật `CreateFormDialog` ("Tạo form mới" gắn project), đánh dấu & khoá form workflow (`bpm_process_id`, `detach_bpm_process` khi clone), `is_public`, `publish-all`, `use_draft_on_dev`; bỏ `useEnvValues`; trang Biến môi trường có cột/lọc Project (`include_projects=true`); tag `#v6.10.1` + `@dnu/mfe-shell-runtime` `#shell-runtime-v0.1.3`.
- **`dynaform-build-form`** (`SKILL.md`, `references/form-json.md`, `references/checklist.md`): cập nhật cách tạo form ở `mfe-dynaform`, biến ENV theo project, Define batching (`properties.define`), `table.rowSelectionDisabledWhen`, `image.urlField`, `visibleWhen`/`readonlyWhen`.
- **`dynaform-agent-tools`** (`SKILL.md`, `references/server-tools.md`): nâng từ 9 lên **14 server tool** (bổ sung `list_env_variables`, `create_env_variable`, `update_env_variable`, `delete_form_design`, `promote_form_design`), ghi chú `project_id` chưa có trên schema connector cho `create_env_variable` so với backend mới.
- **`.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `README.md`**: tăng `version` lên `0.17.0`, sửa chữ "kiểm tra bằng script" cũ trong `longDescription`, cập nhật bảng version và số MCP tool.
- **Không đổi skill**: các sửa lỗi nội bộ (overlay z-index, dialog width ở `mfe-dynaform`, timeout RPC `variable-resolver`, log lỗi variable dispatcher, CORS `x-tenant-domain` với workflow API).
- **Chưa làm / chưa kiểm**: nội dung mới đối chiếu từ mã nguồn, tài liệu và unit test trong `fe_dynaform` / `dynaform-service` / `mfe-dynaform`; chưa dựng form thử chạy trực tiếp trên trình duyệt cho Define batching (`properties.define`), nguồn `database`, `idForms`, `rowSelectionDisabledWhen`; schema MCP connector `create_env_variable` hiện chưa khai báo `project_id` khớp backend mới (`CreateEnvVariableDto`).

## 0.16.2 — 2026-12-09 (bổ sung: chuyển trang SPA trong mfe-shell-app)

Chỉ thêm tài liệu. Đối chiếu `mfe-shell-app/src/App.tsx` (nhận `mfe:shell:navigate` / `shell:navigate`, `resolveNavigateTarget`, `isReachablePath`) và `src/components/ModuleRuntime.tsx` (form thường theo menu item `id_form`, `dataUserFill`, remount theo `pathname`).

- **`dynaform-logic-events`** §7.17: thay ví dụ chung `app:navigate` bằng cách chạy thật trong shell — `emit_event` `mfe:shell:navigate`, hình dạng payload (`path` kèm `:param` / `?query`, khoá phẳng thành tham số route), điều kiện đích với tới được, `dataUserFill` ở form đích, cấu hình menu item `id_form`, và lưu ý `emit_event` không có `delayMs`.

## 0.16.1 — 2026-12-08 (bổ sung: `navigate` chạy SPA hay tải lại trang)

Chỉ thêm tài liệu, không đổi theo tag lib. Nội dung đối chiếu mã nguồn `fe_dynaform` (`lib/action-flow/runtime/form-adapter.ts`, `layout-bridge.ts`, `runtime/LayoutRenderer.tsx`, `engine/executors.ts`); cơ chế cầu nối router có từ lib 3.1.6.

- **`dynaform-logic-events`**: mục §7.17 "Chuyển trang giữa các form" — bảng `navigate` chạy ở đâu thì làm gì (form thường: `window.location.href` tải lại cả trang; layout + `adapter.navigate`: router host, SPA; `newTab`), quy ước đường dẫn tuyệt đối kèm tiền tố mfe và gom tiền tố vào một chỗ khi sinh form bằng script, việc host phải làm (route → form + `dataUserFill`, remount theo route, `adapter` ổn định có `http`), ví dụ `RuntimeAdapter.navigate`, và cách đổi route SPA với form thường bằng `emit_event` + `window` listener. Thêm dòng cảnh báo ở §8 và ở bảng step.

## 0.16.0 — 2026-12-02 (khớp lib v6.6.0: chiều cao control tính bằng px)

Lib `v6.6.0` (2026-12-02) đã push tag; bản này đồng bộ skill từ `v6.5.0` lên `v6.6.0`. Lib thêm khoá JSON `editable_props.styles.height` (chuỗi số px, áp làm `min-height`, đổi được theo viewport) cho 6 loại control; 5 loại đã có ô chiều cao riêng giữ nguyên chỗ cũ. Thuần thêm khoá, lib cũ bỏ qua. Host: `mfe-dynaform` và `mfe-workflow` ghim `#v6.6.0` (đã push ngày 2026-12-02), `mfe-shell-app` vẫn nạp tgz 6.5.0 (đọc `package.json` cùng ngày).

- **`dynaform-layout`**: mục `height` ở §1 cạnh `alignSelf` (6 loại dùng `styles.height`, nghĩa `min-height`, riêng `stat-cards` / `table`, 5 loại giữ khoá riêng, `overrides.sm.height`).
- **`dynaform-build-form`** (`SKILL.md`, `references/form-json.md` §7 và §10, `references/checklist.md`): `height` là chuỗi số px không kèm `px`, danh sách loại hỗ trợ, ví dụ `overrides.sm.properties.style.height`, một dòng kiểm.
- **`dynaform-components`**: một dòng "Chiều cao control" liệt kê khoá theo từng loại.
- **`dynaform-embed-lib`** (+ `references/examples.md`): tag mẫu `#v6.6.0`, mẹo lockfile pnpm (tag object `16a93f3…` → commit `2786d00…`), trạng thái ba host, mục "Từ 6.6.0".
- **`dynaform-mfe-module`**: mfe-dynaform ghim `#v6.6.0`.
- **`dynaform-agent-tools`** (`references/client-tools.md`): ghi chú `update_component` không có khoá `height`.
- **`README.md`**: dòng "khớp lib" `v6.6.0`, thêm yêu cầu tag `v6.6.0` cho `styles.height`.
- **Không đổi skill**: tay kéo ở góc dưới trái canvas và ô "Chiều cao" ở sidebar (chỉ giao diện người dựng tay).
- **Chưa làm / chưa kiểm**: chưa dựng form có `styles.height` rồi lưu qua MCP dynaform-service để xem server giữ khoá này; chỉ đối chiếu ở lib (`toGroupJSON` ghi mọi khoá `properties.style` khác mặc định ra `editable_props.styles`). Mới thử trên canvas với `textarea`, `stat-cards`, `table`; `container`, `signature`, `json-tree`, `chart`, `code`, `image`, `custom-embed`, `wysiwyg-editor` chưa thử bằng trình duyệt. Chưa thử `overrides` tablet / mobile, chưa chạy thử code React xuất ra. Việc `update_component` không có `height` chỉ dựa trên tìm `height` trong `tools.ts`, chưa chạy tool.

## 0.15.0 — 2026-12-02 (khớp lib v6.5.0: chart ECharts, gauge gộp vào chart, dataset_mapping, biến môi trường ở thêm chỗ)

Lib `v6.2.0` (2026-11-30) → `v6.5.0` (2026-12-02) đã push tag; bản này đồng bộ skill từ `v6.1.0` lên `v6.5.0`, gộp luôn phần "chưa phát hành" về chart đã viết trước đó (nay đã có tag `v6.4.0`). Host: `mfe-dynaform` và `mfe-workflow` ghim `#v6.5.0`, `mfe-shell-app` nạp tgz 6.5.0 (đọc `package.json` ngày 2026-12-02).

- **`dynaform-components`**: chart vẽ bằng ECharts từ lib 6.4.0 (tuỳ chọn dashboard, combo `series[].mark`, `interactions`, `headerControl`, `@{field}`, `advanced.option`); kiểu mới radar / scatter / heatmap / funnel / treemap / candlestick / vòng đồng tâm qua `properties.chart.spec`; **gauge là kind của `chart`** (không còn `type: "gauge"` cho lib mới); sửa câu "chưa có giao diện chỉnh `dataset_mapping`" (nay có card Dataset mapping); `custom-embed` thêm `inputs.from.dataset`.
- **`dynaform-data-source`**: mục mới "Bảng dữ liệu của nguồn — `dataset_mapping`" (các `shape`, `fields`, `reshape`, cách chart đọc qua mapping); `@{NAME}` dùng thêm ở `navigate` (kể cả download), upload file, Link, Image từ lib 6.3.0, kèm các chỗ vẫn là chuỗi thường.
- **`dynaform-logic-events`**: step `navigate` nhận `@{NAME}` (lib ≥ 6.3.0).
- **`dynaform-embed-lib`**: tag mẫu `#v6.5.0`, mẹo lockfile pnpm (tag object `a45d9bd…` → commit `69c6174…`), trạng thái ba host, các mục "Từ 6.3.0 / 6.4.0 / 6.5.0" (ECharts và kiểu chart mới thay cho mục "chưa phát hành"; bảng dữ liệu chung; Data Source làm lại giao diện, không đổi props).
- **`dynaform-mfe-module`** (+ `references/examples.md`): tag pin `v6.5.0`; hai backend (`REACT_APP_BACKEND_DYNAFORM_URL` riêng, `resolveDynaformBackendUrl()` cho Provider; `REACT_APP_BACKEND_URL` chỉ còn cho Shell), `StandaloneShellProvider` (`@dnu/mfe-shell-runtime`), header `x-tenant-domain`.
- **`dynaform-layout`, `dynaform-build-form`** (`SKILL.md`, `form-json.md`, `custom-embed.md`): dòng gauge ghi rõ "lib ≥ 6.4.0 là kind của `chart`"; `custom-embed` thêm `dataset`.
- **`README.md`**: dòng "khớp lib" `v6.5.0`, thêm yêu cầu tag cho `@{NAME}` mới (`v6.3.0`) và chart / `dataset_mapping` (`v6.4.0`).
- **Không đổi skill**: json viewer của tab JSON (6.2.0), panel `custom-embed` dựng lại (6.3.0, chỉ giao diện), ẩn panel khi xem trước (6.3.1), giao diện Data Source mới (6.5.0). Tính năng kéo giãn chiều cao control đang làm dở trong lib, chưa có tag nên chưa ghi.
- **Chưa làm / chưa kiểm**: chưa dựng thử form có chart kiểu mới, `headerControl` hay `dataset_mapping` rồi lưu qua MCP; khoá JSON lấy từ tài liệu và mã lib (đối chiếu với `src/lib/ai/schemas/chart.ts` và `core/data-source/dataset-mapping.ts`), không phải từ bản chạy thật. Nguồn `api` thật với `dataset_mapping` / `from.dataset` chưa thử. `dynaform-agent-tools` chưa đối chiếu: lib thêm `ChartAISchema` cho agent nhưng chưa xem cách agent dùng. Chưa kiểm `@{NAME}` ở `queries` của layout runtime. Con số kích thước chunk ECharts lấy từ ghi chú của lib, chưa đo lại ở 6.5.0.
## 0.14.1 — 2026-11-27 (ẩn skill phụ khỏi menu `/`)

Chỉ để `bpm-skills:dynaform-build-form` hiện trong gợi ý khi gõ `/`. 9 skill phụ (`dynaform-agent-tools`, `-components`, `-data-source`, `-embed-lib`, `-form-design`, `-layout`, `-logic-events`, `-mfe-module`, `-validation`) thêm `user-invocable: false` vào frontmatter: người dùng không gọi trực tiếp nữa, nhưng Claude vẫn tự nạp khi skill chính hoặc ngữ cảnh cần. Không đổi nội dung hướng dẫn.

## 0.14.0 — 2026-11-27 (khớp lib v6.1.0: control dashboard `chart`, `gauge`, thẻ KPI)

Lib `@dnu/dynaform-builder` v6.1.0 (tag đã push 2026-11-27) thêm control hiển thị cho màn dashboard; không đổi API cũ. Đối chiếu với `docs/DASHBOARD_CHARTS.md` và các mẫu `chart` / `gauge` trong `src/config/component-groups.ts` của lib.

- **`dynaform-components`**: bảng "Control chuyên dụng" thêm `chart` và `gauge`, dòng `stat-cards` ghi các trường KPI mới; thêm mục "Dashboard — `chart`, `gauge`, thẻ KPI" (khoá `properties.chart` / `properties.gauge`, 4 nguồn dữ liệu của chart kể cả `request`, `aggregate`/`topN`, ngưỡng màu của gauge, các điều chưa có).
- **`dynaform-build-form`**: `form-json.md` thêm `chart` (`DfsFormChart`) và `gauge` (`DfsFormGauge`) vào bảng type, `SKILL.md` thêm vào thang chọn control chuyên dụng.
- **`dynaform-layout`**: colSpan mẫu `chart` = 12, `gauge` = 4.
- **`dynaform-embed-lib`**: tag mẫu `#v6.1.0`; mã tag object / commit của `v6.1.0` trong mẹo lockfile pnpm (`9348704…` → `4ea089d…`); mục "Từ 6.1.0" (recharts nằm trong chunk riêng, host không phải cài thêm gói).
- **`dynaform-mfe-module`**: mfe-dynaform ghim `#v6.1.0`. README: dòng "khớp lib" → `v6.1.0`.
- **Chưa làm / chưa kiểm**: chưa dựng thử form có `chart` / `gauge` rồi lưu qua MCP và mở editor để xem chạy thật (chỉ đối chiếu với tài liệu và mẫu mặc định của lib); chưa đối chiếu `docs/` khác của lib 6.0.0 → 6.1.0 (mapping-builder đổi nhưng không thuộc việc dựng form nên chưa đưa vào skill).

## 0.13.0 — 2026-11-26 (khớp lib v6.0.0: tên component mới, bỏ `shellUrl`)

Lib `@dnu/dynaform-builder` v6.0.0 (tag đã push 2026-11-26) là bản breaking: core `DynamicFormBuilder` → `DynamicCoreBuilder` (+ `Props`/`Mode`/`Handle`), host `DynaformBuilder` → `DynamicFormBuilder` (+ `Props`/`Error`), `DynaformBuilderProvider` → `DynamicFormBuilderProvider`; bỏ `shellUrl` và `bootstrapStandaloneAuth` (lib không chuyển trang khi 401, chỉ ném `ApiError`). `DynamicFormBuilderHandle` vẫn export, là alias của `DynamicCoreBuilderHandle`.

- **Mọi skill** đổi sang tên v6 (theo đúng thứ tự: core trước, host sau, vì tên `DynamicFormBuilder` đổi nghĩa từ core sang host): `dynaform-embed-lib`, `dynaform-agent-tools`, `dynaform-build-form`, `dynaform-data-source`, `dynaform-mfe-module`, ví dụ prompt trong `.codex-plugin/plugin.json`, `AGENTS.md`. Đường dẫn docs của lib đổi theo: `docs/DYNAMIC_FORM_BUILDER_INTEGRATION.md` (host), `docs/DYNAMIC_CORE_BUILDER_INTEGRATION.md` (core).
- **`dynaform-embed-lib`**: thêm bảng "Đổi tên ở v6.0.0" và cách nâng host; Provider chỉ còn `backendUrl` (tuỳ chọn `queryUrl`/`commandUrl`), đăng nhập là việc của host; tag mẫu `#v6.0.0`; mẹo lockfile pnpm (mã tag object → mã commit); `environment` của host ghi là tuỳ chọn và bỏ khỏi ví dụ editor; dòng phiên bản 5.9.0 và 6.0.0; hai lỗi thường gặp mới (tên cũ / `shellUrl` lỗi typecheck, `--frozen-lockfile` lỗi); trạng thái các host: mfe-dynaform, mfe-workflow ghim `#v6.0.0`, mfe-shell-app nạp tgz 6.0.0.
- **`dynaform-mfe-module`**: Provider không còn `shellUrl`; ghi tag `#v6.0.0` của mfe-dynaform.
- README: dòng "khớp lib" chuyển sang `v6.0.0`.

## 0.12.2 — 2026-11-20 (`form-json.md`: lưu form qua MCP và khoá style của container)

- **`dynaform-build-form/references/form-json.md` §13 (lưu qua MCP `save_form_design`)**: dữ liệu đọc lại khác dữ liệu gửi lên (control gốc **có con** như `container`, `columns`, `tab` trả dạng flat; control gốc không có con và mọi con trong `children_schema` trả dạng wrapper); quy trình **cập nhật form nháp** (`get_form_design` lấy `draft_revision` → `save_form_design` với `id` + `expected_revision` + toàn bộ `form_components`, giữ `id` control cũ; lệch → `409 DRAFT_CONFLICT`; `create_form_draft` trên nháp trả `existed: true`); danh sách đã kiểm khi lưu qua MCP (container/columns/tab có con, `parent_tab_id`, `tabs[].hideWhen`, `select` và `radio-group` có data source tĩnh, `dialog` confirmation, `eventHandlers` click/load/condition + branch, các step, validation); mục "chưa kiểm" cập nhật (`steps`, `grid`, `dialog` form có con, `select` từ API, `custom-embed`, xoá control bằng cách bỏ khỏi `form_components`). Đây là thay đổi chưa commit có từ trước trong repo, được đưa lên theo yêu cầu của người dùng; các mốc "đã kiểm 2026-11-09" là của lần kiểm trước, **không kiểm lại trong đợt này**.
- **§5 và §10**: khoá style của container thêm `showShadow` (lib ≥ v5.9.0) và `paddingTop`/`paddingRight`/`paddingBottom`/`paddingLeft`, khớp với `dynaform-form-design` 0.12.1.

## 0.12.1 — 2026-11-20 (card không bóng bằng `showShadow`)

Nguyên nhân gốc tìm được ở lib `fe_dynaform`: container kiểu card được vẽ bằng shadcn `Card` (`src/components/ui/card.tsx:10` có sẵn `shadow-sm`), mà `cardBorderReset` chỉ gỡ bóng khi tắt viền, nên card có viền luôn đổ bóng nhẹ. Lib đã thêm khoá style `showShadow` (có từ lib **v5.9.0**, tag đã push 2026-11-20): thiếu khoá hoặc `"yes"` thì có bóng như cũ, `"no"` giữ viền bỏ bóng.

- **`dynaform-form-design`**: card đặt `styles.showShadow: "no"` (`SKILL.md` quy tắc 2; `references/design-rules.md` §2 có ví dụ và lưu ý tương thích, §12 thêm hai dòng kiểm chứng; `review-rubric.md` thêm lỗi chết "card có viền không `showShadow: "no"`", chỉ tính khi lib có khoá này; `references/example-before-after.md`).
- **`dynaform-build-form`**: `references/checklist.md` mục I thêm `showShadow: "no"` cho container có viền.
- **Chưa làm / chưa kiểm**: lib cũ (≤ v5.8.6) bỏ qua khoá nên card vẫn có bóng (vô hại); chưa mở editor host với lib v5.9.0 đã cài để xem `showShadow: "no"` bỏ bóng thật (mfe-dynaform đã cài 5.9.0; hiện chỉ có test đơn vị 19/19 và phép đo của phiên làm lib). `skills/dynaform-build-form/references/form-json.md` §5, §10 vẫn chưa liệt kê khoá `showShadow` vì file đang có thay đổi chưa commit khác; thêm khi gộp.

## 0.12.0 — 2026-11-20 (skill mới `dynaform-form-design`: gu thiết kế form)

Nguồn: form thử do Agent dựng khi chưa có skill này (`01a1eced`, chấm 11/20 theo rubric mới) được dựng lại theo quy tắc (bản nháp DEV `01a1f6ec`, 19/20 chấm tĩnh) và soi trên Chrome ở trang preview của `mfe-dynaform`. Các điều ghi dưới đây về hiển thị đều là điều đã thấy trên màn hình hoặc đọc từ mã lib `fe_dynaform`.

- **Skill mới `dynaform-form-design`** — quyết định form *trông thế nào* trước khi viết JSON. Quy trình: brief → gom nhóm → chọn cấu trúc theo ngưỡng (≤ 6 field một card; 7–20 card theo nhóm nghĩa; > 20 `steps`; phần độc lập `tab`) → xuất outline cho người dùng duyệt → viết JSON → tự chấm. Gồm 10 quy tắc cốt lõi, 5 khuôn mẫu (đơn đề nghị, đăng ký, khảo sát, bộ lọc, hồ sơ nhiều bước), thang chấm 20 điểm kèm lỗi chết, ví dụ form thật trước/sau với hai phương án.
- **Ràng buộc dữ liệu của card**: `container`, `tab`, `steps`, `columns`, `grid` lồng dữ liệu khi có `variables.name` (`fe_dynaform/src/lib/nest-form-values.ts`), nên chia thêm card làm đổi `key_path`. Skill bắt hỏi người dùng trước khi tách card ở form workflow / host nạp sẵn dữ liệu, và có phương án giữ một cấp dữ liệu (một card + `divider`).
- **Bẫy hiển thị đã kiểm trên Chrome, thành quy tắc**: container có viền **không có padding mặc định** → đặt `styles.paddingTop/Right/Bottom/Left`; `<h3>`/`<h4>` trong `text` render như chữ thường → kèm `custom.css`; callout dùng `custom.css` (`color-mix`), **không** `custom.className` Tailwind vì class chỉ có CSS sau khi builder biên dịch lúc lưu (`CUSTOM_STYLE.md` §4); `checkbox` cam kết cần `showLabel: "no"` kẻo hiện nhãn hai lần.
- **`dynaform-build-form`**: bước 3 thêm thiết kế + outline, bước 5 chấm thẩm mỹ, bảng "Khi cần chi tiết hơn" trỏ sang skill mới; `references/checklist.md` mục **I. Thẩm mỹ**.
- **`dynaform-layout`**: bỏ câu "Form ≤ ~8 field: phẳng 2 cột" (chính câu này khiến Agent rải control), thay bằng ngưỡng của skill mới và lưu ý layout có tên là một cấp dữ liệu.
- **README, AGENTS.md**: thêm dòng skill mới và ví dụ.
- **Chưa làm / chưa kiểm**: hiển thị của callout cảnh báo (`warn_budget`, "Ý kiến trả lại") chưa thấy vì cần dữ liệu host nạp; `columns`/`tab` không tên có lưu được qua `save_form_design` hay không; dòng `nested-list` vẫn giữ nhiều cột trên khung hẹp dù có `overrides.sm` (quan sát, chưa có cách ép); `slug: "divider-field"` của `divider` là suy ra theo quy ước (server nhận và đọc lại được, chưa đối chiếu registry lib). Skill chưa được thử bằng một Agent dựng form từ đầu — mới thử bằng cách dựng lại một form có sẵn.

## 0.11.0 — 2026-11-13 (biến môi trường `@{NAME}` cho địa chỉ API)

Bám lib `@dnu/dynaform-builder` `v5.8.0` → `v5.8.3`, `mfe-dynaform` (trang Biến môi trường) và `dynaform-service` (`/env-variables`, `env_values` ở render, chặn publish khi biến thiếu giá trị).

- **`dynaform-data-source`**: mục mới **"Địa chỉ API theo môi trường — `@{NAME}`"**: cú pháp (`@{NAME}` / `${NAME}`, ghép đường dẫn, cú pháp cũ vẫn chạy), luật tên, biến là `constant` ở Variable Service với `value_per_env { dev, stg, prod }` (chỉ ba môi trường), cách tạo (trang Biến môi trường, nút "Tạo biến" trong Data Source), các khoá JSON được thay biến, cách lib/server chọn giá trị lúc chạy, chặn publish khi thiếu giá trị, giới hạn (hằng không bí mật; chỗ chưa thay biến). Lưu ý 3 đổi từ "không hardcode URL nội bộ" thành "dùng `@{NAME}`". `references/examples.md` §4b: ví dụ select + `call_api`.
- **`dynaform-build-form`**: `SKILL.md` (mục Data source + bẫy "ghi cứng địa chỉ một môi trường") và `references/checklist.md` mục C (địa chỉ nội bộ dùng `@{NAME}`, tên biến lấy từ người dùng, nhắc điền đủ giá trị).
- **`dynaform-logic-events`**: dòng `url` của `call_api` nhắc `@{NAME}` và việc `continueOnError: true` nuốt lỗi thiếu giá trị biến.
- **`dynaform-embed-lib`**: prop `envValues`; mục **"Từ 5.8.0 → 5.8.3"** (5.8.0 thay biến + `envValues` + ô chọn biến, 5.8.1 URL của `call_api`, 5.8.2 sửa `call_api` bị chặn nhầm vì `{NAME}`, 5.8.3 tự gọi `env-variables` khi mở theo `idForm`) và hệ quả khi host mở theo `idForm` (lộ giá trị cả ba môi trường cho trình duyệt, cần quyền gọi endpoint).
- **`dynaform-mfe-module`**: mô tả trang Biến môi trường, `useEnvValues`, nơi truyền `envValues`; bỏ câu "đang ghim `v5.6.7`" (đã lỗi thời).
- **`docs/security/form-json-safety.md`**: địa chỉ nội bộ dùng `@{NAME}`, không ghi IP/host thật vào JSON; hằng không bí mật.
- **README**: dòng "khớp lib" nêu thêm `v5.8.3` cho biến môi trường.
- **Chưa làm / chưa kiểm**: các thay đổi lib 5.7.x và các phần khác của 5.8.x ngoài biến môi trường chưa đối chiếu nên tag mẫu `#v5.6.7` ở `dynaform-embed-lib` giữ nguyên; agent chưa có tool tạo/đọc biến môi trường (connector MCP `dynaform-service` hiện không có); các chỗ còn gọi `fetch` thẳng (nút submit cũ, `navigate.download`, upload, bảng tải từ xa) và `queries` của layout runtime chưa thay biến — ghi trong skill là "chưa thay / chưa kiểm hết".

## 0.10.1 — 2026-11-10 (tối ưu token cho tool đọc của agent)

- **`dynaform-agent-tools`** `references/server-tools.md`: thêm mục **"Chế độ gọn `view=agent`"** và tham số `view` (+ `limit`, `include_data`) vào bảng của 5 tool đọc. Bám `dynaform-service` commit `0eb3ada` (thêm `?view=agent`; mặc định `full`, UI không đổi). Số đo thật trên DEV: `list_item_controls` 102.010 → 4.432 ký tự (mapper thật chạy trên response thật); `get_form_design` ~19K, `list_form_designs` 20 form ~35–45K là **ước tính**, chưa đo lại sau tối ưu.
- **`dynaform-agent-tools`** `SKILL.md`: quy tắc dùng `view=agent` (tra cứu) so với `full` (sửa qua `save_form_design`, vì outline không round-trip), ưu tiên `get_form_state`/`get_component` cho form đang mở, không gọi `list_item_controls` bản `full`.
- **Điều kiện**: `view` chỉ dùng được qua MCP khi connector `dynaform-service` khai báo tham số này (chưa có ở schema hiện tại) và `dynaform-service` đã deploy `0eb3ada`; nếu chưa, tool vẫn trả bản `full`. Connector còn in JSON thụt lề (`null, 2`), cần sửa riêng.

## 0.10.0 — 2026-11-09 (khớp `@dnu/dynaform-builder` v5.6.7)

Đối chiếu tag `v5.6.7` (annotated tag → commit `4c47fe2d`, `package.json` ghi `5.6.7`) với skill đang đồng bộ tới 5.6.5. Repo lib chỉ có tag `v5.2.0` rồi `v5.6.7`; các bản 5.3.0–5.6.6 không có tag riêng.

- **`dynaform-embed-lib`**: tag mẫu `#v5.6.7`; bỏ các câu "chưa gắn tag" cho 5.3.0 → 5.6.5 (nay đã nằm trong tag); thêm mục 5.6.6 → 5.6.7 (không tách được từng bản vì git chỉ có một commit release); thêm ghi chú **cache theo `mode`** của `DynaformBuilder` (preview/release giữ cache 60 giây, editor luôn tải mới — vừa lưu mà mở `release` ngay có thể thấy bản cũ); ghi host nào ghim tag nào (`mfe-dynaform` `v5.6.7`, `mfe-shell-app` tgz 5.6.7, `mfe-workflow` `v4.8.2`).
- **`dynaform-components`**: mục `tab` thêm **`tabs[].hideWhen`** (ẩn tab theo điều kiện, lib ≥ 5.6.7): `match` AND/OR, `when[]` với toán tử kiểu rule (`equals`, `isEmpty`…, khác toán tử flow), editor luôn hiện đủ tab, builder chưa có UI. Ghi rõ điều **chưa kiểm**: control trong tab đang ẩn có tham gia validation/submit hay không.
- **`dynaform-build-form`** `references/form-json.md` §5: dòng `tab` nhắc `hideWhen`.
- **`dynaform-mfe-module`**: tag mới nhất `v5.6.7`; Runner dùng lib theo tag trong `package.json`.
- **`README.md`**: dòng "khớp lib" → `v5.6.7`.
- **Đã có sẵn từ lần đồng bộ 5.6.5, không phải sửa**: `rowClickActionKey`, `bodyEncoding: "multipart"`, `localOnly`, ô `lines`, `buttonWidth`/`buttonAlign`, `reset-button`, xem trước file, `select` bị khoá — đối chiếu với diff commit release cho thấy khớp.
- **`docs/` của lib không đổi** giữa `v5.2.0` và `v5.6.7`, nên không có gì phải chuyển từ tài liệu tích hợp.
- **Agent bridge vẫn chưa có tag**: `createSseRunAgentTurn` không có trong `v5.6.7` (chỉ là thay đổi chưa commit ở working tree của `fe_dynaform`). `dynaform-agent-tools` giữ nguyên yêu cầu "cần bản lib có bridge".

## 0.9.1 — 2026-11-09 (sửa: lưu form qua MCP `save_form_design` bị 400 thiếu `data_lang`)

- **Lỗi**: agent làm theo `form-json.md` §2 và gửi `form_components: [{ "item_control": {…} }]` vào `save_form_design` ⇒ server trả `400 form_components.N.data_lang should not be empty`. Nguyên nhân: `SaveFormDesignDto` của `dynaform-service` xếp phần tử có `item_control` (không có `slug`/`renderer_key` ở cấp ngoài) vào `ComponentInputDto`, bắt buộc `data_lang` ở **vỏ ngoài**.
- **`dynaform-build-form`**: `references/form-json.md` thêm §13 (vỏ ngoài `{ kind, data_lang, sort_order, variable_name, item_control }`, tham số cấp form, trường server tự thêm, phạm vi đã kiểm / chưa kiểm); `SKILL.md` bước 6 + bảng "Bẫy hay gặp"; `references/checklist.md` mục H.
- **`dynaform-agent-tools`**: `SKILL.md` và `references/server-tools.md` ghi chú vỏ ngoài cho `form_components`.
- Đã kiểm thực tế trên DEV (tạo mới → `get_form_design`): form login 5 control phẳng; form có `container` + 2 con trong `children_schema` (con cũng cần vỏ ngoài) và nút `click` có `eventHandlers` (`validate_form` → `show_message`). Dữ liệu đọc lại trả container gốc dạng flat. **Chưa kiểm** `tab`/`steps`/`columns`, `grid`, `dialog`, `select` có `data_source`, `custom-embed`.
- `CORE`: ghi chú sửa lại cho khớp backend — môi trường đã bỏ, source hiện tại từ chối `CORE`; mô tả tool trên connector có thể vẫn liệt kê `CORE`, không truyền.

## 0.9.0 — 2026-11-09 (bỏ toàn bộ script: skill chỉ còn tài liệu markdown)

- **Xoá `skills/dynaform-build-form/scripts/`** (`dynaform.mjs`, `stream-server.mjs`) và 12 file `assets/*.spec.json`: repo không còn file thực thi nào, giảm bề mặt tấn công khi cài skill (xem `SECURITY.md`). Bỏ luôn chế độ "build dần" (`stream-preview.md`).
- **`dynaform-build-form` viết lại**: agent **viết thẳng form JSON** thay vì spec → script. Tài liệu mới: `references/form-json.md` (khung, mẫu control, bảng registry type → 5 trường định danh, cây cha–con, `properties`, data source, bố cục, validation/sự kiện/logic, `custom-embed`, bảng quy đổi khoá gọn → JSON), `references/checklist.md` (tự kiểm thay cho `validate` của script), `references/example-contact-json.md` (form JSON hoàn chỉnh). Định dạng JSON rút gọn đã **kiểm chứng**: nạp qua `transformFormComponents` của lib cho model giống hệt bản đầy đủ trên cả 12 form mẫu cũ. `spec-format.md` và `output-format.md` được gộp vào `form-json.md`.
- **Ví dụ** chuyển thành markdown: 11 spec cũ thành `references/example-*.md` (khoá gọn, quy đổi theo `form-json.md` §10); form liên hệ có bản JSON đầy đủ. Các skill con (`components`, `validation`, `logic-events`, `layout`, `data-source`, `embed-lib`, `mfe-module`) bỏ mọi tham chiếu script/`assets`/`validate`; ghi chú `push_table.tableId` phải là `item_control.id` khi viết JSON.
- **Bảo mật**: `SECURITY.md`, `docs/security/using-skills.md`, `form-json-safety.md`, `review-checklist.md` viết lại — cam kết "không có mã thực thi", không còn allowlist lệnh `node`; checklist review thêm mục kiểm không có file thực thi. `AGENTS.md`, `README.md` cập nhật.
- Bỏ bullet pipeline `scripts/scholarship-forms` trong `dynaform-mfe-module` (thư mục đó trong mfe-dynaform chỉ còn `.out/`).
- **Hệ quả cần biết**: không còn bước kiểm tự động; chất lượng JSON phụ thuộc agent làm đúng checklist, người dùng nên mở form trong builder/preview trước khi dùng.

## 0.8.0 — 2026-11-09 (skill mới `dynaform-agent-tools`: tool cho AI agent)

- **Skill mới `dynaform-agent-tools`** — tích hợp AI agent/hệ thống AI khác với dynaform. `SKILL.md` + 4 file tham chiếu:
  - `references/server-tools.md`: 9 server tool của `dynaform-service` (đọc: `list_form_designs`, `get_form_design`, `list_form_versions`, `list_item_controls`, `list_form_submissions`; ghi: `save_form_design`, `clone_form_design`, `create_form_draft`, `publish_form_draft`) — tham số, ràng buộc, REST tương ứng, annotations; **sinh từ `dynaform-service/docs/dynaform-mcp-tools.json`**. Luồng draft → save → publish, `expected_revision`, `409 VERSION_CONFLICT`, auth của MCP multi-tenant.
  - `references/client-tools.md`: client tool chạy trong editor (đọc, ghi, `set_event_flow`, `load_form_json`, `validate_form`, `confirm_action`), tool của host, quy tắc và mẫu thao tác.
  - `references/bridge-protocol.md`: giao thức SSE v1 giữa agent gateway và editor (request, event `text` / `tool_use` / `server_tool` / `stop` / `error`, quy tắc cho gateway, cách host nối).
  - `references/examples.md`: transcript SSE, khung gateway, host TSX, chat UI ngoài qua ref handle, luồng sửa form có lưu.
- Quy tắc vàng: client tool sửa form **đang mở**, server tool đọc/ghi dữ liệu **đã lưu**; lưu/phát hành đi qua `draftFlow` của editor, agent không đẩy JSON của form đang mở lên server.
- Khớp lib `fe_dynaform` (agent bridge: `createSseRunAgentTurn`, `defineClientTool`, props `runAgentTurn` / `agentClientTools` / `onAgentConfirm` / `agentContext`, ref `getAgentTools` / `runAgentTool` / `beginAgentRun` / `endAgentRun`) và mfe-dynaform (`REACT_APP_AGENT_GATEWAY_URL`, `window.DynaformAgentBridge`). Lib chưa có tag cho phần này tại thời điểm viết — kiểm `git ls-remote --tags`.
- `dynaform-embed-lib` và `dynaform-mfe-module` có thêm mục trỏ sang skill mới. `AGENTS.md`, `README.md` cập nhật bảng skill.

## 0.7.0 — 2026-11-03 (khớp `@dnu/dynaform-builder` v5.2.0 + bản chưa tag 5.3.0 → 5.6.5)

Đồng bộ với các thay đổi lib làm khi dựng module học bổng bằng JSON thuần (Rule → Cấu hình học bổng → Chiến dịch).

- **`dynaform-embed-lib`**: tag mẫu `v5.2.0`; peer dependencies mới từ **5.0.0** (host phải tự cài `lucide-react`, `@sth87/shadcn-design-system`, `@tanstack/react-query`, `@dnd-kit/*`, `zod`, `react-hook-form`); tóm tắt 4.8.1 → 5.2.0; mục "Từ 5.3.0" liệt kê từng bản 5.3.0 → 5.6.5 và cách dùng bản chưa tag qua tgz của shell (cài khi dev server chạy làm shell lỗi `ENOENT style.css` → phải restart).
- **`dynaform-components`**: `table.rowClickActionKey` (bấm dòng), cột `cellType: "lines"` + `linesExpression` (kèm giới hạn phạm vi toàn cục của biểu thức); mục **Nút** (icon, `variant`/`color`, màu riêng qua `custom.control.css` — không dùng `attributes.style`, `buttonWidth`/`buttonAlign`, lỗi `reset-button` thành submit < 5.6.4); mục **Tệp đính kèm** (xem trước PDF/Office, `localOnly`, giá trị có sẵn hiện vào danh sách, nút file không còn submit); mục khoá/ẩn control bằng logic (`select` nhận `disabled` từ 5.6.2, control ẩn giải phóng ô lưới).
- **`dynaform-layout`**: công thức "cụm nút sát nhau" (container + CSS flex cho lưới trong) và `styles.buttonWidth` cho nút.
- **`dynaform-logic-events`**: `call_api.bodyEncoding: "multipart"` + công thức §7.12b gửi file `localOnly`.
- **`dynaform-build-form`** (`references/spec-format.md`): khoá `styles` / `props` mới cho nút, bảng, file.
- **`dynaform-mfe-module`**: mục "Màn hình dựng bằng JSON thuần" (Runner, cầu điều hướng `mfe:shell:navigate`, pipeline `scripts/scholarship-forms`: `push.mjs`, `button-style.mjs`, `breadcrumb.mjs`); tag lib `v5.2.0`.
- Không đổi `dynaform.mjs`.

## 0.6.2 — 2026-10-23 (ví dụ đầy đủ cho từng skill + control `text` không in tên biến)

- **Ví dụ đầy đủ cho cả 8 skill**: mỗi skill có `references/examples.md`; 12 spec mới chạy được (build + validate sạch bằng `dynaform.mjs`): `dynaform-build-form` (`example-contact`, `example-wizard`), `dynaform-components` (`example-input-catalog`, `example-layout-controls`), `dynaform-validation` (`example-validation`), `dynaform-logic-events` (`example-rules`, `example-flows`, `example-table-row-actions`), `dynaform-layout` (`example-layout-recipes`), `dynaform-data-source` (`example-data-source`). `dynaform-embed-lib` có 13 ví dụ TSX bám export thật của lib; `dynaform-mfe-module` có ví dụ thêm domain mới từ endpoint tới route (mô phỏng domain `application` của mfe-dynaform). Mỗi `SKILL.md` link tới ví dụ; `AGENTS.md` + `README.md` ghi lệnh build toàn bộ spec ví dụ.
- Ví dụ ẩn/hiện field dùng `load` + `field_state: hide` rồi rule hiện lại (không dùng `hidden: true` tĩnh — theo `docs/ACTION_ENGINE.md` không bật lại được bằng logic).
- **`dynaform.mjs`**: `text` không còn tự gán `label` = tên biến (nhãn rỗng khi spec không đặt `label`) và mặc định `styles.showLabel: "no"`. Trước đây dòng tên biến (`form_title`, `sec_info_title`…) hiện phía trên nội dung Text. Muốn hiện nhãn: `label` + `styles: { "showLabel": "yes" }`.
- Lib `fe_dynaform`: Text có nhãn trùng tên biến của chính nó thì không in nhãn (form đã lưu trước đó hết hiện `form_title`…; nhãn đặt chủ ý vẫn hiện). `spec-format.md` ghi chú lại.

## 0.6.1 — 2026-10-22 (khớp `@dnu/dynaform-builder` v4.8.0)

- Lib đã phát hành tag **`v4.8.0`** (gồm `alignSelf`, step `confirm`, `dialog.fillFromRow` / `awaitSubmit`, hành động hàng của table chạy flow, sửa grid và CSS button): tag mẫu `v4.8.0` ở `dynaform-embed-lib` (kèm mục "Từ 4.8.0"), `dynaform-mfe-module`, README; ghi chú "lib mới hơn v4.7.0 / chưa có tag" đổi thành "lib ≥ 4.8.0". `dynaform-mfe-module` nêu rõ module có thể còn ở tag cũ — kiểm `package.json` của mfe-dynaform.

## 0.6.0 — 2026-10-22 (alignSelf, step confirm, row flow của table — lib `@dnu/dynaform-builder` v4.8.0)

Đồng bộ với các thay đổi mới của lib `fe_dynaform` (xem `.claude/memory-logs/2026-10-22.md` của lib).

- **`alignSelf`** (`start` mặc định | `center` | `end` | `stretch`, theo viewport): căn dọc control trong hàng lưới. Spec có khoá `alignSelf` → `styles.alignSelf` (`start` không ghi ra); script kiểm giá trị. `dynaform-layout`: mục giải thích, công thức "ô nhập + nút" dùng `alignSelf: "end"`, công thức "hàng bộ lọc", checklist.
- **Step `confirm`** (`message`, `title`, `confirmLabel`, `cancelLabel`, `destructive`) và **`dialog.fillFromRow` / `dialog.awaitSubmit`**: bảng step trong `dynaform-logic-events`; ngữ nghĩa **huỷ** (Hủy / đóng dialog đang chờ → flow dừng lặng lẽ, `catch` không chạy, `continueOnError` không cứu). `dynaform.mjs`: nhận `confirm`, kiểm `message`, kiểu của `fillFromRow` / `awaitSubmit`, cảnh báo `awaitSubmit` thiếu nút xác nhận.
- **Hành động từng dòng của `table` chạy action flow** (`props.table.actionColumn.actions[].flow`, `$row.data.<cột>` / `$row.key` / `$row.index`): `dynaform-logic-events` §7.16 (xoá có xác nhận + tải lại bảng, sửa bằng dialog chờ xác nhận, xem chi tiết), `dynaform-components` mục "Hành động từng dòng của table"; sửa mục giới hạn "action hàng chưa đi qua eventHandlers". `dynaform.mjs` kiểm flow trong hành động hàng (id step, tham chiếu, `confirm`…), cảnh báo khi còn trường cũ (`confirm` / `dialogTarget` / `dataSourceId` / `redirectUrl`) cạnh `flow`, và đổi `push_table.tableId` (name → id) cả trong flow của hành động hàng.

## 0.5.0 — 2026-10-22 (khớp `@dnu/dynaform-builder` v4.7.0)

Bổ sung kiến thức cho Agent Build Form: bố cục, control layout và toàn bộ event/action.

- **`dynaform-layout` viết lại**: mô hình lưới 12 cột (mỗi vùng chứa là một lưới riêng), `colSpan` + `colStart`, **bảng số cột cho từng loại control**, quy tắc xếp hàng, thang chọn container / columns / grid / tab / steps, 8 công thức (2-3-4 cột, 9+3, nút căn phải, 8+4, nhóm có khung, grid gộp ô), checklist. Ghi rõ lib tính **desktop trước** (`colSpan` gốc áp mọi cỡ; `md` < 1024px, `sm` < 768px theo container query).
- **Sửa lỗi sai trong skill cũ**: `overrides: { sm: { styles: {…} } }` bị lib bỏ qua — dạng đúng là `overrides.<vp>.properties.style`. Script nay nhận dạng gọn `{ sm: { colSpan: 12 } }` (và dạng cũ) rồi xuất đúng dạng của lib. Ví dụ Tỉnh/Quận trong `example-spec.json` 4+4 sửa thành 6+6.
- **Script `dynaform.mjs`**: mặc định `mobile: "stack"` (control colSpan < 12 tự xuống 12 cột khi < 768px; `"keep"` để tắt); `colStart`; type `grid` (con lấp ô theo thứ tự, `rows` tự tính, kiểm số ô), `list`/`nested-list`/`form-loop` nhận con; khoá spec `grid`, `list`, `loop`, `container`; overlay ghi đúng khoá theo type (`properties.dialog` / `drawer` + `side` / `bottomSheet`); cảnh báo hàng chưa đủ 12 cột; `overrides.lg` cảnh báo vô tác dụng.
- **`dynaform-components`**: mục "Control layout" mô tả từng control (container, columns 2/3/4, grid, tab, steps, dialog/drawer/bottom-sheet, list/nested-list, form-loop, sub-form): khoá cấu hình, cách đặt con (`tabId`, theo thứ tự, theo ô), giá trị hợp lệ, lỗi thường gặp. Ghi chú: tiêu đề `container` chưa lưu được vào JSON ở lib 4.7.0 (dùng control `text`).
- **`dynaform-logic-events` viết lại**: bảng event theo từng loại control (và event nào mang `$event.payload`), `condition`, `embed:*`, `menu:*`; tham chiếu đầy đủ 23 step với trường bắt buộc; `ValueSource` (literal/ref/template/map), mọi root đường dẫn (`$form`, `$steps`, `$row`, `$event`, `$error`, `$runtime`), điều kiện lồng `all`/`any`, `call_api` (auth, mapping, bodyMode, CORS), `push_table`, `for_each`, `parallel`, `try`; 15 công thức (submit, chọn → điền, nạp khi mở, dialog, xoá + làm mới bảng, tìm kiếm, for_each, tải file, embed → flow…); giới hạn đã biết (nút có flow `click` bỏ qua submit mặc định, export code bỏ `load`/flow phức tạp…). Mọi ví dụ được chạy qua script kiểm tra.
- **Script kiểm flow tự viết**: `events[].flow` được kiểm step type, id trùng, `branch.then` là một step, condition, `set_values`/`field_state`/`dialog` trỏ đúng `name`, `$steps.<id>` có trong flow, `call_api` thiếu `url`/`apiRef`, `navigate` bị `javascript:`…; event không hợp với type cảnh báo. `push_table.tableId` viết bằng name, script đổi sang id lúc build. Thêm toán tử `greaterThanOrEqual`/`lessThanOrEqual`, event `condition`.
- `stream-server.mjs`: không cảnh báo hàng chưa đủ 12 cột khi đang ghi dở.

## 0.4.0 — 2026-10-22 (khớp `@dnu/dynaform-builder` v4.7.0)

- **Control có sẵn trước, `custom-embed` là lựa chọn cuối**: `dynaform-build-form` (bước chọn component) và `dynaform-components` có thang chọn 4 bước và bảng "nhu cầu → control chuyên dụng" (`table`, `timeline`, `descriptions`, `record-*`, `stat-cards`, `sortable-list`, `matrix`, `form-loop`, `sub-form`…). Spec `custom-embed` **bắt buộc** có `reason`; thiếu thì script báo lỗi.
- **Embed ưu tiên React (TSX) + Tailwind**: spec có khoá `embed` (`code`, `inputs`, `outputs`, `events`, `valueType`, `height`, `sampleData`) → `properties.embed` (mặc định `mode: "sandbox"`, `framework: "react"`, `tailwind: true`; `code` ghi vào cả `source` và `js`). Script kiểm `inputs.field` / `outputs.to` / event đã khai báo, bắt lỗi cú pháp của `code` (JSX thô, `import`), cảnh báo class ghép lúc chạy, CSS thuần, Template/JS thuần. Tài liệu mới `references/custom-embed.md`. **Giới hạn**: script không biên dịch TSX và không sinh `tailwindCss` — người dùng phải mở form trong builder → Mã nhúng → Lưu.
- **Ưu tiên action flow, hạn chế `hidden`**: `dynaform-logic-events` có mục riêng (truyền dữ liệu bằng `$steps.<id>.output` / `$event.payload` / `set_values` trong một flow, không cất tín hiệu vào field ẩn); control `hidden` chỉ giữ cho payload submit / `dataUserFill`. Script cảnh báo mỗi control `hidden` và mỗi `customScript`.
- `dynaform.mjs`: registry thêm `custom-embed`, `timeline`, `descriptions`, `json-tree`, `code`, `form-loop`, `sub-form`, `record-picker`, `record-gallery`, `stat-cards`, `sortable-list` (trước đây bị từ chối "không có trong registry"). Dùng thêm `node:vm` **chỉ để biên dịch** (`new Script`) kiểm cú pháp — không chạy mã; cập nhật `SECURITY.md`, `AGENTS.md`, `docs/security/review-checklist.md` cho khớp.
- Lib v4.7.0: kéo mép trái của control để resize (ghi `colStart` + `colSpan`); `dynaform-layout` ghi chú `colStart`. Tag mẫu `v4.7.0` ở `dynaform-embed-lib`, `dynaform-mfe-module`, README.
- `dynaform-logic-events`: ghi chú theo `docs/ACTION_ENGINE.md` rằng field ẩn tĩnh (`hidden: true`) không bật lại được bằng logic — ví dụ "Cách 1" chưa được kiểm trên runtime thật.

## 0.3.0 — 2026-10-19 (khớp `@dnu/dynaform-builder` v4.6.0)

- **Style tuỳ chỉnh**: spec có khoá `custom` (`className` Tailwind + `css` thuần cho khung ngoài, `control` cho chính ô nhập, `label` cho nhãn) → `properties.custom`; `dynaform.mjs` ghi thẳng vào `editable_props.properties`. `dynaform-components` có mục "Style tuỳ chỉnh" (không tự điền `tailwindCss`/`twHash`, builder sinh khi nạp form).
- `dynaform-embed-lib`: tag mẫu `v4.6.0`; `loadFormJson` và hiệu ứng build dần (4.6.0), `embedPolicy.allowCustomCss`, control `table-filter` đã gỡ; thêm dòng vào bảng lỗi. `dynaform-mfe-module` / README: module dùng lib `v4.6.0`.
- `dynaform-components`: bỏ `docs/TABLE_FILTER.md` khỏi danh sách tài liệu (file đã xoá), thêm `docs/CUSTOM_STYLE.md`.
- `dynaform-build-form`: chế độ **build dần** — `scripts/stream-server.mjs` theo dõi file spec và đẩy snapshot qua SSE (chỉ `127.0.0.1`) để trang `/form-manager/stream` của mfe-dynaform vẽ form lớn lên theo từng đợt; quy trình ở `references/stream-preview.md`.
- Trang xem trước có thêm tab **Editor** (canvas builder cập nhật dần qua `loadFormJson` của lib ≥ 4.6.0); `stream-server.mjs` đọc được file spec có BOM.
- `dynaform.mjs`: `buildForm(spec, { stableIds })` sinh id tất định theo `name` (build lặp lại giữ nguyên id). Hành vi build thường không đổi.
- `SECURITY.md` / `docs/security/review-checklist.md` / `AGENTS.md`: ghi cam kết riêng cho `stream-server.mjs`.

## 0.2.0 — 2026-10-19 (khớp `@dnu/dynaform-builder` v4.5.2)

- `dynaform-embed-lib`: tag mẫu lên `v4.5.2`; `DynaformBuilder` có `ref` (forwardRef), `form`, `dataUserFill`, `hideSubmitButton` (4.5.0), `isolatedState` (4.5.1), `onError` (4.4.0); bảng lỗi thường gặp theo phiên bản lib; ghi chú thư mục nguồn `builder-core` / `builder-host` (đổi tên ở 4.4.1).
- `dynaform-build-form`: bước nạp form dùng được `DynaformBuilder form={…}`; mfe-dynaform không còn dialog tạo form (tạo trong workspace BPM); đường dẫn nguồn mới `src/lib/builder-core`.
- `dynaform-mfe-module`: bỏ `CreateFormDialog`, thêm nút "Đi tới workspace để tạo form" + biến `REACT_APP_BPM_URL`; module đang dùng lib `v4.5.2`.
- README: hướng dẫn cài đặt, cập nhật, kiểm tra version và quy trình phát hành.

## 0.1.0 — 2026-10-14

- Bản đầu: 8 skill dynaform (`build-form`, `components`, `validation`, `logic-events`, `layout`, `data-source`, `embed-lib`, `mfe-module`) cho Claude Code và Codex.
