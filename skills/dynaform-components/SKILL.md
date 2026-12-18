---
name: dynaform-components
description: >-
  Danh mục component (type) của dynaform builder và cách chọn đúng type cho từng loại dữ liệu — input, tel, select, date-picker, file, table, container, tab, steps, dialog… Mô tả đầy đủ control layout (container, columns 2/3/4, grid, tab, steps, dialog/drawer/bottom-sheet, list, form-loop, sub-form: khoá cấu hình, cách đặt con, lỗi thường gặp). Dùng khi cần quyết định dùng component nào (ưu tiên control có sẵn; custom-embed chỉ là lựa chọn cuối, viết bằng React + Tailwind), cấu hình thuộc tính riêng của một component, hoặc khi gặp lỗi "type không có trong registry".
user-invocable: false
---

# Component dynaform

> Các ví dụ trong skill này dùng **khoá gọn** (ký hiệu tài liệu). Khi viết form JSON, đặt đúng vị trí theo [`form-json.md`](../dynaform-build-form/references/form-json.md) §10; tự kiểm theo [`checklist.md`](../dynaform-build-form/references/checklist.md).

Registry gốc: `src/config/component-groups.ts` (fe_dynaform). Chỉ dùng `type` có trong bảng dưới (cùng bảng registry ở `../dynaform-build-form/references/form-json.md` §3); type lạ thì loader không dựng được control.
Control tự định nghĩa của host (`defineControl`, tiền tố `x-`) cũng hợp lệ trong builder nhưng **không** có trong bảng registry của skill — chỉ dùng khi host đã đăng ký control đó và người dùng yêu cầu rõ; các trường định danh (`group_code`, `renderer_key`…) phải lấy từ host.

## Chọn type theo dữ liệu

| Cần | Dùng | Ghi chú |
|---|---|---|
| Văn bản 1 dòng (tên, mã) | `input` | `attributes.type`: `text` |
| Văn bản nhiều dòng | `textarea` | |
| Email | `email` | kèm validation `email` |
| Mật khẩu / nhập lại | `password` | nhập lại → `matchField` |
| Số điện thoại | `tel` | **không** có type `phone` |
| Số (tuổi, số lượng, tiền) | `number` | `dataType: "number"` |
| URL | `url` | |
| Chọn 1 trong danh sách dài / từ API | `select` | luôn có options hoặc dataSource |
| Chọn 1 trong ít lựa chọn, hiện sẵn | `radio-group` | cần `options` |
| Chọn nhiều | `checkbox-group` | cần `options` |
| Đồng ý / bật tắt 1 giá trị | `checkbox` (đồng ý điều khoản), `switch` (cài đặt) | |
| Chọn dạng cây | `tree-select` | |
| Ngày | `date-picker`; khoảng ngày → `range-picker`; lịch hiện sẵn → `calendar` | |
| Giờ | `time-picker` | |
| Thanh trượt | `range-slider` | |
| Tệp đính kèm | `file` | cấu hình qua `props.fileValidations`; xem mục "Tệp đính kèm (`file`)" (xem trước, `localOnly`, multipart) |
| Chữ ký | `signature` | |
| Soạn thảo văn bản định dạng | `wysiwyg-editor` | |
| Giá trị phải nằm trong payload submit mà không có nguồn hiển thị | `hidden` | **hạn chế** — không dùng làm cờ/tín hiệu giữa các event; xem "Ưu tiên action flow" ở `dynaform-logic-events` |
| Bảng khảo sát (hàng × cột chấm điểm) | `matrix` | |
| Hiển thị bảng dữ liệu | `table` | không dùng để thu 1 giá trị |
| Văn bản tĩnh / tiêu đề | `text` | `content` là HTML; không thu dữ liệu |
| Ảnh tĩnh, liên kết, đường kẻ | `image`, `link`, `divider` | `image` ≠ upload (`file`) |
| Nút | `submit-button` (gửi form), `button` (hành động phụ), `reset-button` | |

## Control layout (có con) — chọn đúng loại, cấu hình đúng khoá

Control layout chứa control khác. Con nằm trong `children_schema` của cha (+ `parent_tab_id` tuỳ loại cha — ở các ví dụ khoá gọn viết `parent: "<name cha>"` / `tabId`); **cha phải đứng trước con**. Bên trong mỗi vùng chứa là một lưới 12 cột riêng — số cột từng con chiếm xem `../dynaform-layout/SKILL.md`.

| Type | Dùng để | Con xác định vị trí bằng | Khoá cấu hình riêng (trong `properties`) |
|---|---|---|---|
| `container` | nhóm field thành 1 khối (có khung/không) | thứ tự mảng + `colSpan` | `container: { type, border, borderType }` |
| `columns` (2/3/4 cột) | chia vùng thành cột **rộng khác nhau** | `tabId: "col-0".."col-N"` | `columns: { count, spans, gap, stackOnMobile }` |
| `grid` | bảng ô đều hàng × cột, gộp ô | **thứ tự** (ô lấp dần: hàng trước, cột sau) | `grid: { cols, rows, columnWidths, gap, stackOnMobile, spans }` |
| `tab` | chia tab | `tabId` = id trong `tabs[]` | `tabs: [{ id, label }]` |
| `steps` | wizard nhiều bước | `tabId` = id trong `steps[]` | `steps: [{ id, label }]`, `stepsOptions` |
| `dialog` / `drawer` / `bottom-sheet` | overlay mở bằng action `dialog` | thứ tự mảng (chỉ variant `form`/`custom` có con) | `dialog: { variant, title, … }` |
| `list` / `nested-list` | thêm/xoá dòng lặp do người dùng | thứ tự mảng (con = cột của một dòng) | `list: { minRows, initialRows, maxRows, addButtonLabel }` |
| `form-loop` | lặp khối theo mảng dữ liệu có sẵn | thứ tự mảng | `loop: { mode, dataPath, itemAlias, … }` |
| `sub-form` | nhúng form khác (layout nhiều form) | — (không có con) | `props.subForm: { alias }` |

Chọn nhanh: field đứng cạnh nhau trong một nhóm → chỉ cần `colSpan` trên field. Cột có độ rộng khác nhau (8 + 4) hoặc nhiều control xếp dọc trong một cột → `columns`. Ô đều/gộp ô → `grid`. Tách phần độc lập → `tab`. Tuần tự có kiểm từng bước → `steps`.

### `container`
- Gom field; **không có** `colSpan` riêng cho con ngoài lưới 12 cột bên trong nó.
- `container.type`: `"div"` (mặc định), `"card"` (khung thẻ), `"fieldset"` (khung có `legend`). `container.border`: `true|false` (lib mặc định có viền liền); `container.borderType`: `solid|dashed|dotted`.
- **Tiêu đề container (`showTitle`/`title`) chưa lưu được vào JSON ở lib 4.7.0–4.8.0** (đọc mã: `properties.content.title` bị loại khỏi export). Làm tiêu đề bằng control `text` (`<h3>…</h3>`) đặt làm con đầu tiên.
- Hợp để đặt rule ẩn/hiện cả nhóm bằng một handler (`field_state` trên `container`).

### `columns` — `2 columns`, `3 columns`, `4 columns`
- Cùng một type `columns`; `columns.count` = 2–4 (`renderer_key` = DfsColumns2/3/4 theo `count`).
- `columns.spans` = độ rộng mỗi cột trên lưới **12**, tổng phải **12**: `[6,6]`, `[4,4,4]`, `[3,3,3,3]`, `[8,4]`, `[3,9]`, `[3,6,3]`. Thiếu `spans` thì chia đều.
- `columns.gap` (mặc định `"1rem"`), `columns.stackOnMobile: "yes"|"no"` (mặc định `yes`: dưới 768px các cột xếp chồng).
- Con của cột nào khai `tabId` đúng cột đó (`col-0` là cột đầu). **Bắt buộc** — thiếu `parent_tab_id` thì con rơi vào ngăn `default`, không hiện đúng cột.
- Trong mỗi cột, con lại dùng `colSpan` trên lưới 12 cột của chính cột đó (mặc định 12 = đầy cột).
- Khi nào dùng `columns` thay `colSpan`: cột rộng khác nhau; cột chứa **nhiều control dọc** (vd cột trái ảnh + chú thích); muốn tự xếp chồng cả cột trên mobile. (Từ lib ≥ 6.7.0 hỗ trợ tối đa 12 bucket cho form import cũ — tổng span > 12 tự xuống hàng; palette editor vẫn giữ 2–4 cột.)

```jsonc
{ "type": "columns", "name": "two", "columns": { "count": 2, "spans": [8, 4] } },
{ "type": "input", "name": "title", "parent": "two", "tabId": "col-0", "label": "Tiêu đề" },
{ "type": "image", "name": "cover", "parent": "two", "tabId": "col-1" }
```

### `grid`
- `grid.cols` (1–6), `grid.rows` (mặc định tự tính = ⌈số con / cols⌉), `grid.columnWidths` (mảng CSS, vd `["1fr","2fr","200px"]`, mặc định `1fr` đều), `grid.gap` (mặc định `"1rem"`), `grid.stackOnMobile` (`yes` mặc định).
- **Con lấp ô theo thứ tự** (slot = hàng × cols + cột), **không có `tabId`**, mỗi ô chứa đúng **1** control; muốn nhiều control trong một ô thì bọc bằng `container`. Điền con theo thứ tự nên không chừa ô trống ở giữa.
- Gộp ô: `grid.spans: { "<slot>": { "r": 1, "c": 2 } }` (ô `slot` trải `r` hàng × `c` cột; các ô bị phủ bị bỏ khỏi số ô khả dụng). Số con không được vượt số ô khả dụng.
- Dùng cho dashboard thẻ số liệu, bảng form dày. Form nhập liệu thường dùng `colSpan` / `columns` hợp hơn.

### `tab`
- `tabs: [{ "id": "tab-1", "label": "Thông tin" }, …]` (id duy nhất, ổn định — con tham chiếu id này). Mỗi con của tab khai `parent` + `tabId`. Panel trong tab là lưới 12 cột.
- **Ẩn tab theo điều kiện (lib ≥ 5.6.7)**: mỗi phần tử `tabs[]` có thể thêm `hideWhen: { "match": "AND" | "OR", "when": [{ "field": "<name>", "operator": "...", "value": "..." }] }` — tab và panel của nó bị bỏ khỏi thanh tab trong lúc điều kiện đúng. `match` mặc định `AND`; `when` rỗng = luôn hiện. `field` là `name` của field; `operator` dùng tên của **rule** (`equals` `notEquals` `isEmpty` `isNotEmpty` `greaterThan` `lessThan` `contains` `notContains`), **không** phải toán tử flow (`eq`/`neq`…); so sánh dạng chuỗi (số cho `greaterThan`/`lessThan`; `contains` không phân biệt hoa thường). Tab đang mở mà bị ẩn thì nhảy sang tab hiện đầu tiên. **Editor luôn hiện đủ mọi tab** nên chỉ thấy hiệu quả ở preview/release. Builder **không có UI** cho `hideWhen` (chỉ viết trong JSON; đổi nhãn/kéo thả tab trong builder giữ nguyên nó). Chưa kiểm: giá trị/validation của control nằm trong tab đang ẩn có còn được tính khi gửi form hay không — đừng giả định, thử ở preview.
  ```json
  "tabs": [
    { "id": "general", "label": "Thông tin chung" },
    { "id": "result", "label": "Kết quả", "hideWhen": { "match": "OR", "when": [
      { "field": "ui_state", "operator": "equals", "value": "pending" },
      { "field": "ui_state", "operator": "isEmpty" } ] } }
  ]
  ```
- Muốn chặn người dùng sang phần sau khi phần trước chưa hợp lệ → dùng `steps` + `validateOnNext`, không dùng `tab`.
- Chuyển tab bằng code (`switch_tab`) **chưa có tác dụng**; người dùng tự bấm.

### `steps`
- `steps: [{ "id": "step-1", "label": "…" }, …]`; con khai `parent` + `tabId` = id bước.
- `stepsOptions`: `showPrevious`, `showProgress`, `validateOnNext` (kiểm bước hiện tại trước khi sang bước sau), `defaultPreviousLabel`, `defaultNextLabel`, `finishLabel`, `progressVariant`: `pills` (mặc định) | `numbered` | `dots` | `tabs` | `wizard`.
- `progressVariant: "wizard"` + `stepsOptions.valueField` (tên field điều khiển bước hiện tại) cho wizard do flow điều khiển (`set_values` ghi vào field đó — một trong số ít trường hợp field ẩn là hợp lý); các variant còn lại tự điều hướng bằng nút Trước/Sau.
- Bước cuối hiện nút `finishLabel`. Nút gửi form (`submit-button`) tuỳ ý đặt ngay sau `steps`.

### `dialog` / `drawer` / `bottom-sheet`
- Overlay **không chiếm chỗ** trong lưới; đứng trước nút mở trong mảng. Mở/đóng bằng action `dialog` (`openModal`/`closeModal`/`toggleModal` hoặc step `dialog`), sự kiện `open`/`close`.
- `dialog.variant`: `confirmation` | `delete` | `form` | `info` | `success` | `warning` | `custom`. **Chỉ `form` / `custom` có con**; các variant còn lại hiển thị `title` + `description`.
- Khoá hay dùng: `title`, `description`, `size` (`xs|sm|md|lg|xl|2xl|3xl|4xl|full`), `showHeader`, `showCloseButton`, `closeOnEsc`, `closeOnOverlayClick`, `openByDefault`, `footer: { show, buttons: [{ id, label, action: "close"|"submit"|"confirm"|"logic"|"event", variant, color }] }`, `trigger: { type: "button"|"logic", buttonLabel, … }` (`logic` = không có nút riêng, mở bằng flow).
- Cấu hình nằm ở `properties.dialog` (dialog), `properties.drawer` (drawer, thêm `side`: `left|right|top|bottom`), `properties.bottomSheet` (bottom-sheet: `minHeight`, `maxHeight`, `dragHandle`). Trong ví dụ khoá gọn luôn viết dưới khoá `dialog`; khi viết JSON, đặt đúng khoá theo type (`form-json.md` §5).
- Field bên trong dialog được đăng ký dưới tiền tố của dialog nhưng flow vẫn gọi chúng bằng `name`. Tên có thể trùng tên field gốc (flow tìm từ trong dialog ra ngoài) — tuy nhiên **nên đặt tên duy nhất toàn form**.
- `load` của control trong dialog chạy lại mỗi lần dialog mở (con được mount lại).

### `list` / `nested-list`
- Người dùng bấm "+ thêm" để thêm dòng. `list`: mỗi dòng **1 control** (mảng giá trị đơn); `nested-list`: mỗi dòng **nhiều control** (mảng object). Con khai báo các control của một dòng.
- `list: { minRows, initialRows, maxRows?, addButtonLabel }`.

### `form-loop`
- Lặp khối con theo **mảng có sẵn**: `loop.mode: "variable"` (mảng nằm ở một field/biến, `loop.dataPath` = đường dẫn) hoặc `"dynamic"` (lấy từ Data Source — cấu hình trong builder). `loop.itemAlias` (tên gợi nhớ), `loop.emptyText`, `loop.allowAdd`/`allowRemove`, `loop.submitFields` (liệt kê field của dòng được gửi lên; bỏ trống = tất cả).
- Trong dòng, flow đọc dữ liệu dòng bằng `$row.data.<field>`; điều kiện chỉ theo dòng dùng `change` trong dòng, không dùng `condition` (xem `dynaform-logic-events`).

### `sub-form`
- Nhúng một form khác thành instance riêng (màn hình nhiều form, layout runtime). Chỉ dựng khung; cấu hình alias/mapping làm trong builder. Không có con.

### Lỗi thường gặp với control layout
| Lỗi | Cách đúng |
|---|---|
| Quên `tabId` cho con của `tab`/`steps`/`columns` | luôn khai `tabId` đúng id/`col-N` |
| Con đứng trước cha trong mảng | cha trước con |
| `columns.spans` không tổng 12 | `[6,6]`, `[4,4,4]`, `[8,4]`… |
| Dùng `grid` rồi cố đặt 2 control vào 1 ô | bọc bằng `container` |
| Đặt `tabId` cho con của `grid`/`container` | chỉ `tab`/`steps`/`columns` mới có `tabId` |
| Muốn tiêu đề cho `container` bằng `container.title` | dùng `text` làm tiêu đề |
| Dialog `confirmation`/`info` có con | nội dung ở `dialog.title/description`; chỉ `form`/`custom` có con |
| Nghĩ `colSpan: 6` tự xuống hàng trên mobile | lib tính desktop trước; tự thêm `overrides.sm` (xem `dynaform-layout`) |

Chi tiết bố cục (số cột từng control, responsive, công thức): skill `dynaform-layout`.

## Control chuyên dụng — tra trước khi nghĩ tới custom-embed

| Nhu cầu | Dùng | Ghi chú |
|---|---|---|
| Bảng dữ liệu từ API (phân trang, hành động từng dòng, cột HTML/ngày) | `table` | `docs/DATA_TABLE.md` |
| Dòng thời gian / lịch sử | `timeline` | `docs/TIMELINE.md` |
| Cặp nhãn–giá trị chỉ đọc (chi tiết hồ sơ) | `descriptions` | |
| Chọn bản ghi từ API dạng thẻ (lọc, tìm kiếm, xem chi tiết) | `record-picker` | `docs/COLLECTION_CONTROLS.md` |
| Thư viện thẻ/ảnh chọn nhiều, sắp xếp, phân trang, thanh hành động | `record-gallery` | |
| Thẻ KPI bấm được để lọc (từ 6.1.0: định dạng số, chip tăng/giảm, đường xu hướng) | `stat-cards` | `docs/DASHBOARD_CHARTS.md` |
| Biểu đồ cột / đường / vùng / tròn / donut (lib ≥ 6.1.0); radar, scatter, heatmap, funnel, treemap, candlestick, vòng đồng tâm (lib ≥ 6.4.0) | `chart` | `docs/DASHBOARD_CHARTS.md` |
| Đồng hồ đo một chỉ số, dải màu theo ngưỡng (lib 6.1.0 → 6.3.1: `gauge`; **từ 6.4.0: kind gauge của `chart`**, đừng dùng `type: "gauge"`) | `gauge` / `chart` | `docs/DASHBOARD_CHARTS.md` |
| Danh sách kéo thả đổi thứ tự | `sortable-list` | |
| Bảng khảo sát hàng × cột / chấm điểm | `matrix` | |
| Chọn dạng cây | `tree-select` | |
| Lặp một khối control theo mảng dữ liệu | `form-loop`, `list`, `nested-list` | `list` = 1 control/dòng, `nested-list` = nhiều control/dòng |
| Nhúng form khác vào màn hình nhiều form | `sub-form` | layout runtime |
| Hiện JSON / mã | `json-tree`, `code` | |
| Chữ ký, soạn thảo định dạng, lịch, thanh trượt, tệp | `signature`, `wysiwyg-editor`, `calendar`, `range-slider`, `file` | |

### Dashboard — `chart`, `gauge`, thẻ KPI (lib ≥ 6.1.0)

Chỉ để **hiển thị** (category `content`, không có giá trị, không phải gắn Variable). Dựng khung rồi người dùng chỉnh tiếp trong builder (palette **Advanced**: "Biểu đồ", "Đồng hồ đo").

- **`chart`** — `properties.chart` = `{ options, data }`. `options.kind`: `bar` | `line` | `area` | `pie` | `donut`; thêm `title`, `showHeader`, `showLegend`, `showGrid`, `showTooltip`, `height` (mẫu 280). `data.mode`: `static` (`rows` gõ sẵn) | `variable` (`variableName` + `dataPath`: field hoặc khoá `dataUserFill` chứa mảng; rỗng thì hiện `rows` mẫu) | `dynamic` (DataSource gắn ở `variables.data_source`, mảng ở `dataPath`) | `request` (chart tự gọi API: `data.request` + `data.filters` lấy từ field của form, tự gọi lại khi field đổi, debounce 400 ms). `categoryKey` là trục x / tên lát; `series: [{ key, label, color? }]` (biểu đồ tròn chỉ vẽ series đầu); `aggregate`: `none` | `sum` | `count` | `avg` | `min` | `max`; `topN` + `othersLabel` gộp phần còn lại thành "Khác". colSpan mẫu **12**.
- **`gauge`** (lib ≤ v6.3.1; từ lib v6.4.0 control này **bị gộp vào `chart`** — xem khối "Thêm kiểu chart & gauge" bên dưới, form cũ vẫn mở được) — `properties.gauge` = `{ options, data }`. `options.variant`: `ring` | `half` | `bar`; `min`/`max`, `unit` hoặc `showPercent`, `size`, `label`, `thresholds: [{ from, color }]` (dải có `from` lớn nhất mà ≤ giá trị thì thắng). `data`: `{ mode: "static", value }` hoặc `{ mode: "variable", variableName, valuePath? }`. colSpan mẫu **4**.
- **Thẻ KPI (`stat-cards`)** — mỗi item thêm được (đều tuỳ chọn, form cũ không đổi): `format` (`number` | `compact` | `percent`), `unit`, `deltaPath` (% thay đổi → chip ▲/▼), `deltaInverted` (giảm là tốt), `sparklinePath` (mảng số → đường xu hướng). Các `*Path` đọc từ object của `sourceField`, giống `valuePath`.
- **Chiều cao control (lib ≥ 6.6.0)** — `textarea`, `container`, `signature`, `json-tree`, `table`, `stat-cards` nhận `styles.height` (chuỗi số px, `min-height`; `stat-cards` thì hàng thẻ giãn cho đầy, `table` thì phần dư nằm dưới phân trang); `chart` dùng `options.height`, `code` dùng `code.height`, `image` dùng `image.height`, `custom-embed` dùng `embed.height`, `wysiwyg-editor` dùng `editor.minHeight`. Chi tiết và ví dụ viewport: `dynaform-layout` §1.
- **Từ lib v6.4.0** (có tag, 2026-12-01): chart vẽ bằng **ECharts** (không còn recharts). Mọi khoá dưới đây đều tuỳ chọn, form cũ không đổi, lib cũ bỏ qua khoá lạ:
  - `properties.chart.options`: `subtitle`, `footer` + `footerIcon` (tên icon lucide), `legendPosition` (`bottom` | `top` | `top-left` | `top-right`), `showXAxis` / `showYAxis`, `xLabelFormat: "initial"` (J F M…), `yMin` / `yMax`, `gradient` (area tô mờ dần), `showDots` / `lastDotOnly`, `barWidth`, `highlight` (`none` | `max` | `min`) + `highlightColor`, `mini` (card nhỏ không trục), `showTotal` (donut), `sliceColors` (`{ "CNTT": "#6366f1" }`), `headerControl` (`{ variant: "tabs" | "select", field, items: [{ value, label }] }` — tab / dropdown ở đầu thẻ, ghi vào field `field`).
  - `data.series[].mark` (`bar` | `line` | `area`): mỗi series một dạng vẽ → biểu đồ kết hợp cột + đường.
  - `properties.chart.interactions`: `[{ on: "click", field, value?, toggle? }]` — bấm cột / lát ghi vào field (`value` là mẫu `{name}` `{value}` `{series}`, mặc định `{name}`) và chạy sự kiện `change` của field đó.
  - `@{field}` trong `options.title` / `subtitle` / `footer`, `data.categoryKey`, `data.series[].key` / `label`: chart đọc giá trị hiện tại của field và vẽ lại khi đổi. Ghép với `headerControl` (tab ghi `metric`, series key là `@{metric}`) để chuyển Thu / Chi.
  - Bảng dữ liệu chung: `BaseConnection.dataset_mapping` (mapping payload → bảng, tách khỏi `response_mapping`, có trên cả bốn loại connection) chỉnh được ở card **Dataset mapping** trong dialog Data Source; chart `dynamic` có nguồn mang `dataset_mapping` thì `categoryKey` và `series[].key` là **tên field của mapping** (`dataPath` bị bỏ qua). Xem `dynaform-data-source`. `properties.chart.spec` (series theo từng dạng, trục, màu từng lát…) viết bằng JSON; chọn kind mới trong panel "Chart → Giao diện" thì builder tự ghi spec mặc định.
- **Thêm kiểu chart & gauge (cũng từ lib v6.4.0)**: các kiểu dưới đây **không** nằm trong `options.kind` mà vẽ bằng `properties.chart.spec` (một `family`); `options` chỉ giữ `title`, `subtitle`, `height`, `showHeader`…; `data` dùng `mode: "static"` + `rows` là mảng object phẳng có khoá trùng tên field trong spec, field giá trị phải là SỐ. Chart cũ không có `spec` vẽ như trước. Khoá chung của mọi spec: `legend`, `legendPosition`, `tooltip`, `labels`, `mini`, `valueFormat`, `unit`.
  - radar: `{ "family": "radar", "indicatorField": "skill", "max": 100, "series": [{ "field": "cntt", "label": "CNTT" }] }` — mỗi hàng là một trục, mỗi series một đa giác; tuỳ chọn `maxField`, `shape: "polygon" | "circle"`, `fill`.
  - scatter / bubble: `{ "family": "scatter", "type": "scatter" | "bubble", "xField", "yField", "sizeField"?, "groupField"?, "nameField"?, "sizeRange"?: [10, 48], "hollow"?, "axes"?: { "x": { "name" }, "y": { "name" } } }` — bubble có diện tích điểm theo `sizeField`; `groupField` tách series + legend; `hollow` là chấm rỗng.
  - heatmap: `{ "family": "matrix", "xField", "yField", "valueField", "colors"?: ["#e0f2fe", "#2563eb"], "min"?, "max"?, "scale"?, "gap"?, "labels"? }` — mỗi hàng một ô, hàng y đầu tiên ở trên cùng.
  - funnel: `{ "family": "slice", "type": "funnel", "nameField", "valueField", "funnel"?: { "sort", "align", "gap" } }`.
  - treemap: `{ "family": "hierarchy", "type": "treemap", "nameField", "valueField", "parentField"?, "idField"?, "breadcrumb"? }` — dữ liệu phẳng, `parentField` chứa TÊN của hàng cha (rỗng = gốc), chỉ nút lá có giá trị; kết quả của `dataset_mapping.shape: "tree"` (`name` / `parent` / `value`) dùng thẳng được.
  - candlestick: `{ "family": "ohlc", "xField", "openField", "closeField", "lowField", "highField", "upColor"?, "downColor"? }` — nến tăng màu xanh, giảm màu đỏ.
  - vòng đồng tâm: `{ "family": "radial", "type": "rings", "nameField", "valueField", "max"?: 100, "centerValue"?: "average", "centerLabel"?, "round"?, "trackColor"? }` — mỗi hàng một vòng, phần tô là `value / max`.
  - **gauge là một kind của `chart`** (không còn control `gauge` riêng; luôn dùng `type: "chart"`): `{ "family": "gauge", "valueField": "value", "min"?: 0, "max"?: 100, "shape"?: "ring" | "half" | "arc" | "bar", "bands"?: [{ "from": 0, "color": "#ef4444" }, …], "bandStyle"?: "value" | "segments", "color"?, "thickness"? (px), "round"?, "trackColor"?, "ticks"?, "splitNumber"?, "big"?, "centerLabel"?, "unit"?, "showPercent"? }`. Số lấy từ HÀNG ĐẦU của `data.rows` (`[{ "value": 72 }]`), hoặc `data.mode: "variable"` + `variableName` (+ `dataPath` nếu biến là object, như `valuePath` cũ) giữ một số. `bands` = `thresholds` cũ; `bandStyle: "value"` (mặc định) tô vòng theo dải của giá trị, `"segments"` tô cả mặt đồng hồ nhiều đoạn màu và hiện kim. Khung (`options.title`, `subtitle`, `footer`, `headerControl`, `@{field}`) dùng chung với các kind khác; `options.height` ~220, colSpan mẫu 4. `shape: "bar"` là thanh ngang dựng bằng một cột chart (ECharts không có gauge ngang). Form cũ `type: "gauge"` + `properties.gauge` tự đổi sang kind này khi lib đọc. Vòng đồng tâm nhiều giá trị: kind `rings` ở trên.
  - Muốn vẽ thứ mà các khoá trên không có (sunburst, boxplot, dataZoom, markPoint…): `properties.chart.advanced.option` (JSON gộp vào option ECharts) — không cần `custom-embed`.
- **Chưa có**: trục Y kép; gauge và thẻ KPI chưa đọc bảng dữ liệu chung. Chart `request` không chạy lại theo `push_table` — dùng một field form mà bộ lọc đọc. Xuất code React (từ 6.4.0): option ECharts + component nhỏ `DfbEChart`; hàm định dạng tooltip / nhãn không xuất, icon chân thẻ không xuất. Trước đó chart xuất JSX `recharts` với điểm dữ liệu cố định.

### Hành động từng dòng của `table`

Cột hành động nằm ở `props.table.actionColumn` (`enabled`, `title`, `iconOnly`, `actions[]`). Mỗi hành động: `id`, `label`, `actionKey`, `type` (`edit` | `delete` | `view` | `custom`), `variant` (`outline` | `ghost` | `filled` | `danger`), `icon?`, `tooltip?`, `placement` (`inline` | `menu`), `hiddenWhen` / `disabledWhen` (biểu thức JS theo `row`) và **`flow`** — action flow chạy khi bấm với `$row.data.<cột>`, `$row.key`, `$row.index`.
Hỏi xác nhận, gọi API, mở dialog (điền sẵn từ dòng, chờ xác nhận), điều hướng, tải lại bảng đều là **step trong flow** — không dùng trường cũ `confirm` / `dialogTarget` / `dataSourceId` / `redirectUrl` cho form mới. Công thức và ví dụ chạy được: `../dynaform-logic-events/SKILL.md` §7.16.

**Bấm cả dòng (lib ≥ 5.3.0)**: `props.table.rowClickActionKey` = `actionKey` của một hành động trong `actionColumn.actions` → bấm vào dòng chạy đúng flow của hành động đó (chỉ ở preview/release; nút, link, ô nhập trong dòng giữ hành vi riêng; hành động đang `hiddenWhen`/`disabledWhen` cho dòng thì không chạy). Dùng cho "bấm dòng → xem chi tiết".

**Cột nhiều dòng (lib ≥ 5.5.0)**: `cellType: "lines"` + `linesExpression` — mẫu `template` không ghép được từng phần tử của mảng, cột này thì có. `linesExpression` là biểu thức JS (biến `value`, `row`, `get(path)`), trả **mảng**; mỗi phần tử là chuỗi hoặc `{ prefix?, text, tone? }` (`tone`: `green` | `red` | `amber`…, tô màu phần `text`; `prefix` giữ màu thường). Ví dụ "tiến trình duyệt theo từng phòng ban":

```jsonc
{ "key": "approval", "title": "Tiến trình duyệt", "cellType": "lines", "ellipsis": false,
  "linesExpression": "get('payload_json.approval_workflow.departments').map(d => ({ prefix: d.department + ' -', text: d.status === 'approved' ? 'Đã duyệt' : 'Chờ duyệt', tone: d.status === 'approved' ? 'green' : 'amber' }))" }
```

Biểu thức chạy bằng `new Function` ở **phạm vi toàn cục** — chỉ thấy `value`, `row`, `get`, không thấy field của form. Cần dữ liệu ngoài (vd bảng tra mã → tên) thì để một step `run_script` gán vào `window.<tên>` rồi `push_table` làm mới bảng; biểu thức lỗi → ô trống + cảnh báo console.

**Chọn dòng làm giá trị bảng & khoá chọn dòng (lib ≥ 6.8.2)**: khi `props.table.rowSelection` là `"checkbox"` hoặc `"radio"` (preview/release), danh sách các dòng đang chọn được ghi vào giá trị form của chính bảng (`form.setValue`) và bắn event `change` (dùng để bật/tắt nút thao tác hàng loạt hoặc đưa vào `for_each`). Thêm `props.table.rowSelectionDisabledWhen` — biểu thức JS (biến `row`, `get`) trả truthy để khoá checkbox của dòng đó.

Ngoài ra, nhiều nhu cầu chỉ là **diện mạo**: dùng `custom` (class Tailwind / CSS cho khung ngoài, ô nhập, nhãn) trước khi nghĩ tới viết control mới.

## Nút (`button`, `submit-button`, `reset-button`)

- **Biểu tượng**: `styles.icon` (tên icon lucide, vd `"Search"`, `"Plus"`, `"Save"`, `"ArrowRight"`), `styles.iconPosition` (`"left"` mặc định | `"right"`).
- **Kiểu / màu**: `props.variant` (`"solid"` | `"outline"`…) và `props.color` (`primary`, `secondary`, `accent`, `destructive`, `muted`, `success`, `error`, `warning`). Màu theo theme của host — **không có xanh dương** trong design system, và theme thường có `primary` đen, `secondary` xám nhạt (nút `outline` + `secondary` gần như vô hình trên nền trắng → dùng `outline` + `primary`).
- **Màu riêng** (vd xanh dương): `props.custom.control.css` — CSS thuần nhắm **chính nút**, `&` là nút, có `:hover`: `"&{background-color:#2563eb;border-color:#2563eb;color:#fff}&:hover{background-color:#1d4ed8}"`. **Đừng** dùng `attributes.style`: lib áp nó cả lên ô lưới chứa nút nên nguyên ô bị tô màu.
- **Độ rộng (lib ≥ 5.6.0)**: mặc định nút **đầy ô lưới** (`w-full`). `styles.buttonWidth: "auto"` → nút chỉ rộng vừa nhãn (tối thiểu `min-w-28`); kèm `styles.buttonAlign: "start"` | `"center"` | `"end"` để căn nút trong ô (cần lib ≥ 5.6.1 để `end`/`center` căn đúng). Bố cục nhiều nút cạnh nhau: xem công thức "cụm nút" ở `dynaform-layout`.
- **`reset-button` không có `attributes.type`** (JSON/builder không ghi): lib < 5.6.4 render `<button>` không type nên trình duyệt coi là **submit** → bấm "Xoá bộ lọc" vừa chạy flow vừa gửi form (hiện modal "Dữ liệu form đã gửi"). Lib ≥ 5.6.4 mặc định `reset`. Với lib cũ, đặt `attributes: { "type": "reset" }` (hoặc dùng `button` + step `reset_form`).
- Nút chạy flow `click` (`events: [{ event: "click", flow }]`) bỏ qua đường submit/validate mặc định của lib — validate, gọi API, thông báo đều là step trong flow.

## Tệp đính kèm (`file`)

`props.fileValidations`: `maxFileSize` (MB), `maxFiles`, `allowedExtensions`, `uploadApiUrl`, `uploadMethod`, `uploadFieldName`, `uploadAuth` (`{ "type": "bearer", "token_source": "system" }`), `responseDataPath` (đường dẫn giá trị lưu trong response upload, vd `data.file_upload`), `previewDomain` (ghép với tên/đường dẫn file ra URL tuyệt đối), **`localOnly`**.

- **Xem trước (lib ≥ 5.6.3)**: bấm biểu tượng mắt trên file đã tải mở dialog — **PDF** và ảnh trong `iframe` (PDF được tải về thành blob `application/pdf` rồi nhúng, vì server file hay trả `Content-Disposition`/`X-Frame-Options` làm iframe hiện trang "buồn"; không tải được do CORS thì nhúng thẳng URL), **DOC/DOCX, XLS/XLSX, PPT/PPTX** qua `https://view.officeapps.live.com/op/view.aspx?src=<URL mã hoá>` (**URL file phải truy cập công khai**), định dạng khác → liên kết "Mở trong tab mới". Dialog luôn có liên kết mở tab mới. File `localOnly` xem được PDF/ảnh (blob nội bộ), file Office báo "chưa được tải lên".
- **Giá trị có sẵn hiện vào danh sách** (lib ≥ 5.6.3): giá trị đặt từ ngoài (`default`, `set_values` ở flow nạp bản ghi) hiện thành file trong danh sách (để xem/xoá); chỉ điền khi danh sách đang trống. Tên file lấy từ đoạn cuối của URL.
- Nút xem / tải / xoá trong danh sách file không còn gửi form (lib ≥ 5.6.5; trước đó chúng là `<button>` không type nên bấm vào kích hoạt submit + toast "Vui lòng sửa N lỗi").
- **`localOnly` (lib ≥ 5.4.0)**: không upload, lib giữ `File` trong trình duyệt và form chỉ lưu chuỗi `local-file://<id>` (validation, reset, `set_values`, submit vẫn là chuỗi thường). Gửi file thật bằng step `call_api` có `bodyEncoding: "multipart"` (xem `dynaform-logic-events`). Mất file (tải lại trang) → bước gửi báo lỗi, chọn lại. (Lib ≥ 6.9.1 sửa lỗi `localOnly` làm mất file ngay sau khi chọn.)

## Hiện/ẩn và khoá control bằng logic

- `disable` / `enable` (rule `then`, step `field_state`) đặt `attributes.disabled` lúc chạy. **`select` chỉ nhận được từ lib ≥ 5.6.2** — trước đó select bỏ qua `attributes.disabled` (chỉ nhìn `validations.readOnly`, trạng thái tải, select cha) nên rule khoá không có tác dụng, còn `input`/`checkbox`/`radio`/`date-picker` thì khoá bình thường. Select đang khoá hiện mờ 50%, không mở được.
- Control bị `field_state hide` / rule ẩn **giải phóng cả ô lưới** của nó (lib ≥ 5.3.0): trước đây control tự không vẽ gì nhưng ô chứa vẫn chiếm chỗ, để hở một khoảng trong hàng.

## Khi nào mới dùng `custom-embed`

`custom-embed` (một control, tự viết giao diện bằng code) là **lựa chọn cuối cùng**. Đi hết các bước sau mà vẫn không đủ mới dùng:

1. Có control cơ bản/chuyên dụng ở hai bảng trên làm được không?
2. Ghép được bằng `custom` (Tailwind) + `props` + action flow không?
3. Phần "thiếu" có phải chỉ là giao diện hiển thị dữ liệu *chỉ đọc*? → thử `descriptions` / `timeline` / `table` / `stat-cards` trước.

Nếu vẫn phải dùng:
- Nêu **lý do** trong báo cáo (đã thử control nào, thiếu gì) — thiếu lý do là chưa đạt checklist.
- **React 19 + Tailwind** (`mode: "sandbox"`, `framework: "react"`, `tailwind: true`) — cấu hình chuẩn. Template (HTML + `{{ }}`) / JS thuần / CSS thuần chỉ cho khối tĩnh rất đơn giản; trong builder, hộp "Mã nhúng" cũng đặt React + Tailwind làm lựa chọn khuyến nghị.
- Viết đủ tên class Tailwind, màu theo token theme (`bg-card border-border text-foreground`…), `dark:` chạy được.
- Giao tiếp qua `inputs` (field → embed; từ lib 6.4.0 còn `from: { dataset: { source: "<id DataSource>", transforms?, shape?: "dataset" | "rows" } }` — nhận bảng dữ liệu của nguồn đã qua `dataset_mapping`, giá trị `{ fields, rows, loading, error }` hoặc chỉ mảng hàng khi `shape: "rows"`; nguồn `api` chỉ GET/POST đơn giản, không path params), `outputs` (embed → field qua `dfb.publish`), `events` (`dfb.emit` → handler `embed:<tên>` chạy action flow). Không dùng field `hidden` làm cầu nối.
- Cú pháp, ví dụ, bước "mở builder → Lưu" để sinh Tailwind: `../dynaform-build-form/references/custom-embed.md`; tài liệu lib: `docs/CUSTOM_EMBED.md` §19–21.

## Quy tắc cho mọi component

- `name` snake_case duy nhất; nên có tiền tố nhóm khi form lớn (`addr_province`).
- Component thu dữ liệu phải có `name`; `text`/`image`/`divider` không cần ràng buộc nhưng vẫn cần `name` duy nhất trong form.
- Cấu hình riêng của một type nằm ở `props` (passthrough vào `editable_props.properties`). Chỉ truyền khoá bạn **đã xác nhận** từ docs/builder; khoá lạ vẫn được lưu nhưng có thể không có tác dụng.
- Gặp control cấu hình phức tạp (table, matrix, file, record-*, custom-embed): dựng khung bằng JSON, sau đó mở builder để cấu hình chi tiết và Save. Riêng `custom-embed` còn cần Lưu trong hộp "Mã nhúng" để sinh Tailwind.
- Hỗ trợ form import (lib ≥ 6.7.0): `properties.image.urlField` (đọc URL ảnh từ một field của form, rỗng hiện "Chưa có ảnh") và `properties.visibleWhen` / `properties.readonlyWhen` (biểu thức AST an toàn theo `$Field`, không `eval`).

## Style tuỳ chỉnh — CSS thuần / class Tailwind (lib ≥ 4.6.0)

Mọi control (nhập liệu, content, layout, overlay) nhận `custom` → `properties.custom`:

```jsonc
{ "type": "input", "name": "email", "custom": {
  "className": "rounded-xl border p-4 hover:bg-muted",        // khung ngoài (label + ô nhập + lỗi): Tailwind
  "css": "background: #f8fafc; &:hover { box-shadow: 0 2px 8px #0002 }",  // khung ngoài: CSS thuần
  "control": { "className": "border-2 border-rose-500 rounded-xl" },     // CHÍNH ô nhập (chỉ control nhập liệu)
  "label":   { "className": "font-bold uppercase text-rose-600" }        // nhãn của field (chỉ control nhập liệu)
} }
```

- Phần **`control`** = input / textarea / select / checkbox / switch (Button thì là chính nút); **`label`** = nhãn của field. Container / content / layout chỉ có khung ngoài; Dialog / Drawer / Bottom sheet áp lên panel khi mở.
- Class viết Tailwind thường (`p-4`, `hover:`, `dark:`, `w-[37px]`, `@max-3xl:`); phải **viết đủ tên class** (không ghép `p-${n}`). CSS thuần: khai báo trực tiếp hoặc rule lồng (`&:hover {…}`, `& input {…}`); `@import`, `expression()`, `url()` ngoài `https:` bị lọc.
- **Đừng tự điền `tailwindCss` / `twHash`**: builder tự sinh khi form được nạp vào editor (`loadFormJson` / Open JSON / mở editor). Form chưa qua editor chỉ hiện CSS thuần cho tới khi được lưu từ builder — nên sau khi viết JSON tay, mở form trong builder một lần và Save.
- Host tắt được bằng `embedPolicy.allowCustomCss: false`. Chi tiết: `docs/CUSTOM_STYLE.md` trong fe_dynaform.

## Ví dụ chạy được

- `references/example-input-catalog.md` — mỗi control nhập liệu/hiển thị một lần (khoá gọn; quy đổi sang JSON theo `form-json.md` §10).
- `references/example-layout-controls.md` — container card + `custom`, `list`, `nested-list`, `form-loop`, `dialog` (confirmation/form), `drawer`, `bottom-sheet`.
- `references/examples.md` — giải thích từng ví dụ, cách đặt con theo loại cha, lỗi hay gặp.

## Tài liệu sâu trong fe_dynaform (đọc khi cần)

`docs/DATA_TABLE.md`, `docs/CUSTOM_STYLE.md`, `docs/COLLECTION_CONTROLS.md`, `docs/FILE_UPLOAD_CONFIG_GUIDE.md`, `docs/CUSTOM_EMBED.md`, `docs/CONTROL_OVERRIDES.md`, `docs/TIMELINE.md`, `docs/WYSIWYG_EDITOR_GUIDE.md`.
