# Design system của XiangBattle

Tài liệu này dành cho người viết giao diện mới. Đọc trước khi thêm trang hoặc
component, để trang mới trông giống phần còn lại của web.

Ba lớp, từ dưới lên:

1. **Token** — màu, font, cỡ chữ trong `src/index.css` (khối `@theme`).
2. **Class dùng chung** — `glass-panel`, `wood-shadow`… cũng trong `src/index.css`.
3. **Component** — `src/components/ui/`. Trang chỉ ghép các component này lại.

Quy tắc chung: **có component thì dùng component**, đừng chép lại chuỗi class.
Nếu component thiếu kiểu bạn cần, thêm kiểu vào component chứ không viết tay ở trang.

---

## 1. Token

Mọi màu và cỡ chữ đều là class Tailwind sinh ra từ `@theme` trong `src/index.css`.
**Không viết mã màu hex trong JSX.** Màu chỉ sửa ở một nơi là `src/index.css`.

| Nhóm | Ví dụ class | Dùng cho |
|---|---|---|
| Màu chính (nâu gỗ) | `bg-primary`, `text-primary`, `text-on-primary` | Nút chính, liên kết, tiêu đề nhấn |
| Màu phụ (xanh ngọc) | `text-secondary`, `bg-jade-light` | Thành công, thắng, "Tính điểm" |
| Lỗi | `text-error`, `bg-error`, `bg-error/10` | Lỗi, thua, hành động không hoàn tác |
| Nền | `bg-surface`, `bg-surface-container`, `bg-surface-container-high` | Nền trang, nền ô nhập, hover |
| Chữ | `text-on-surface`, `text-on-surface-variant` | Chữ chính, chữ phụ |
| Viền | `border-outline-variant`, `border-gold-shimmer/30` | Viền ô nhập, viền khung |
| Riêng của web | `gold-shimmer`, `wood-dark`, `onyx-ink`, `board-*`, `piece-*` | Nút vàng, bàn cờ, quân cờ |

Chữ dùng cặp `font-…` + `text-…` cùng tên:

```jsx
<h1 className="font-headline-lg text-headline-lg">…</h1>   // Noto Serif — tiêu đề
<p className="font-body-md text-body-md">…</p>             // Inter — đoạn văn
<span className="font-label-sm text-label-sm">…</span>     // Inter — nhãn, chữ nhỏ
```

Cần màu trong JavaScript (ví dụ `fill` của SVG)? Dùng thẳng biến CSS, không chép mã hex:

```jsx
<circle fill="var(--color-primary)" />
// hoặc khi cần giá trị thật:
getComputedStyle(document.documentElement).getPropertyValue('--color-primary')
```

(Trước đây có `src/config/theme.js` chép lại các mã màu này. File đã bị xóa vì
không ai dùng và dễ lệch với `index.css`.)

---

## 2. Component

Tất cả nằm trong `src/components/ui/`. Import kiểu:

```jsx
import Button from '../../components/ui/Button'
import { Field, Input } from '../../components/ui/Input'
```

### Button

```jsx
<Button>Chơi ngay</Button>
<Button variant="outline" size="sm">Xem lại ván đấu</Button>
<Button variant="icon" aria-label="Nước sau"><Icon name="chevron_right" /></Button>
<Button as={Link} to="/play" size="lg">Bắt đầu</Button>
```

| `variant` | Khi nào dùng |
|---|---|
| `primary` (mặc định) | Hành động chính của màn hình hoặc hộp thoại. Mỗi vùng chỉ một nút. |
| `outline` / `outline-sm` | Hành động thứ hai cạnh nút chính ("Đầu hàng", "Xem lại"). |
| `container` | Nút nổi trên nền tối hoặc nền ảnh. |
| `gold` | Lời mời lớn ở trang chủ. |
| `ghost` | Hủy, từ chối, công cụ phụ ("Hủy", "Hoàn tác", "Làm mới"). |
| `danger` | Xác nhận việc không hoàn tác được ("Đăng xuất", "Đầu hàng" trong hộp xác nhận). |
| `link` | Hành động dạng chữ trong câu hoặc đầu khung ("Thử lại", "Đánh dấu tất cả đã đọc"). |
| `quiet` | Chữ mờ, không tranh chú ý với nút khác ("Làm lại" dưới bài học). |
| `icon` | Nút chỉ có icon. **Bắt buộc có `aria-label`.** |

`size`: `sm` / `md` (mặc định) / `lg` / `xl`. Với `link`, `quiet` chỉ có `sm` / `md`;
với `icon` chỉ có `sm` / `md`.

Lưu ý:
- Button mặc định là `type="button"`. Nút gửi form phải ghi rõ `type="submit"`.
- Các kiểu `primary`, `outline`, `container`, `gold` **không tự mờ khi bị khóa**.
  Thêm `className="disabled:opacity-50"` nếu cần (để giữ đúng giao diện cũ của các nút trạng thái như "Đã gửi").

### Modal, ModalIcon

Khung hộp thoại duy nhất của web: nền mờ, thẻ ở giữa, render vào `<body>`.

```jsx
const titleId = useId()
<Modal onDismiss={close} onClose={close} labelledBy={titleId} padding="lg">
  <ModalIcon name="emoji_events" tone="success" size="lg" filled />
  <h2 id={titleId}>Bạn thắng!</h2>
  …
</Modal>
```

- `onDismiss`: có thì Esc và bấm ra ngoài sẽ đóng. **Bỏ đi** với hộp thoại bắt buộc trả lời
  (lời mời hòa, kết quả ván) hoặc khi đang gửi yêu cầu.
- `onClose`: có thì hiện nút X "Đóng" góc phải.
- `labelledBy`: id của tiêu đề, để trình đọc màn hình và test tìm được hộp thoại theo tên.
- `ModalIcon`: `tone="danger" | "success"`, `size="md" | "lg"`.

### ConfirmDialog

Câu hỏi có/không. Dùng cho đăng xuất, đầu hàng, lời mời hòa. Đừng tự dựng lại bằng `Modal`.

```jsx
<ConfirmDialog
  icon="flag"
  message="Bạn chắc chắn muốn đầu hàng?"
  confirmLabel="Đầu hàng"
  onConfirm={resign}
  onCancel={() => setOpen(false)}
  busy={sending}
/>
```

| Prop | Ý nghĩa |
|---|---|
| `tone` | `danger` (mặc định, nút đỏ) hoặc `success` (nút chính, cho việc chấp nhận). |
| `detail`, `error` | Dòng giải thích phụ, dòng lỗi (đọc to ngay). |
| `cancelLabel` | Mặc định "Hủy". |
| `busy` | Đang gửi: khóa cả hai nút, không đóng được. |
| `dismissible` | Mặc định `true`. Tắt khi bấm hủy có hậu quả riêng (từ chối hòa). |
| `focusCancel` | Mặc định `true`. Tắt với hộp thoại tự bật lên, để không cướp focus khi người chơi đang gõ chat. |

`LogoutConfirmModal` là `ConfirmDialog` đã điền sẵn cho đăng xuất.

### Icon

```jsx
<Icon name="search" />            // 24px mặc định
<Icon name="check" size="sm" />
<Icon name="star" filled />
```

| `size` | Cỡ | Dùng cho |
|---|---|---|
| `xs` | 14px | Trong Badge |
| `sm` | 16px | Trong Button `size="sm"` |
| `md` | 18px | Trong Button thường, cạnh chữ thường |
| (bỏ trống) | 24px | Mặc định |
| `lg` | 30px | Minh họa tính năng, đầu mục |
| `xl` | 36px | Ô icon đầu hộp thoại |
| `2xl` | 48px | Trạng thái trống, trang lỗi |

Không dùng `text-[20px]`, `text-3xl`… cho icon. Chọn cỡ gần nhất trong thang trên.

### Badge

Nhãn nhỏ bo tròn, **không bấm được**. Thứ bấm được là Button, tab hoặc công tắc.

```jsx
<Badge tone="success" icon="verified">Tính điểm</Badge>
<Badge size="sm">Cơ bản</Badge>
```

| `tone` | Dùng cho |
|---|---|
| `neutral` (mặc định) | Nhãn thường: cấp độ, "Chưa học", "Giao hữu" |
| `success` | Đã xong, tốt: "Đã hoàn thành", "Tính điểm" |
| `warning` | Đang làm, cần chú ý: "Đang học" |
| `glass` | Trên nền ảnh hoặc nền màu (trang chủ) |

`size`: `sm` / `md` (mặc định).

### Card

Khung kính mờ viền vàng cho form, danh sách, khối nội dung.

```jsx
<Card padding="md">…</Card>
<Card as="form" padding="lg" radius="2xl" className="space-y-4" onSubmit={submit}>…</Card>
<Card as={Link} to={`/academy/${id}`} tone="subtle" interactive>…</Card>
```

| Prop | Giá trị |
|---|---|
| `tone` | `default` (viền vàng), `subtle` (viền xám, cho thẻ nằm trong khung khác hoặc danh sách dài), `highlight` (viền nâu, "hạng của bạn") |
| `padding` | `none` (mặc định), `sm` 16px, `md` 24px, `lg` 32px |
| `radius` | `xl` (mặc định), `2xl` |
| `interactive` | Cả thẻ bấm được: hover thì viền đậm và bóng nổi |
| `as` | Render thành `form`, `section`, `li`, `Link`… |

Class bố cục (`flex`, `gap-*`, `space-y-*`, `text-center`, `overflow-hidden`) đặt vào `className`.

### Field, Input, Textarea

```jsx
<Field label="Email" error={errors.email}>
  <Input type="email" value={email} onChange={…} autoComplete="email" />
</Field>

<Field label="Mật khẩu mới" hint="Ít nhất 8 ký tự.">
  <Input type="password" … />
</Field>

<Field label="Tiểu sử" aside={`${bio.length}/300`}>
  <Textarea rows={4} … />
</Field>

<Input variant="search" icon="search" placeholder="Tìm kiếm bạn bè" aria-label="Tìm kiếm bạn bè" />
```

- `Field` tự nối nhãn với ô (bấm nhãn thì vào ô), tự đọc `hint` và `error` cùng ô,
  và đánh dấu ô không hợp lệ khi có `error`. Không cần tự đặt `id`.
- `aside`: nội dung ở cuối dòng nhãn (bộ đếm ký tự).
- `Input variant`: `default` (ô form) hoặc `search` (ô tìm kiếm trên danh sách).
- `icon`: icon bên trái ô.
- Ô **không** nằm trong `Field` (ô tìm kiếm, ô mã phòng) phải có `aria-label`.

### Alert

Khung báo lỗi hoặc thành công ở đầu form hoặc trang.

```jsx
<Alert>{formError}</Alert>                              // đỏ, đọc to ngay (role="alert")
<Alert tone="success">Đã gửi email.</Alert>             // xanh, đọc nhẹ (role="status")
<Alert size="sm">Đối thủ mất kết nối…</Alert>
```

Lỗi của **một ô** thì dùng `error` của `Field`, không dùng Alert.

### Avatar

```jsx
<Avatar src={user.avatarUrl} name={user.username} size={40} />
```

Không có ảnh hoặc ảnh lỗi thì hiện chữ cái đầu trên nền tròn.

---

## 3. Quy tắc cần nhớ

1. **Không truyền `className` trùng loại với class của component.** Dự án không có
   `tailwind-merge`: `cn()` chỉ nối chuỗi, nên `<Button className="px-2">` sẽ có cả
   `px-6` lẫn `px-2`, và class nào thắng tùy thứ tự trong file CSS chứ không theo thứ tự
   bạn viết. Cần cỡ khác thì dùng `size`, cần kiểu khác thì thêm `variant` vào component.
   Thêm class bố cục (`w-full`, `flex-1`, `mt-4`) thì không sao.
2. **Nhãn trong `Field` phải để inline** (không thêm `block`). Đổi thành `block` làm
   khoảng cách nhãn–ô của mọi form lệch 4–6px.
3. **Tiếng Việt cho mọi chữ người chơi thấy**, kể cả `aria-label`.
4. **Không viết mã màu hex trong JSX.** Dùng class token hoặc `var(--color-…)`.
5. Nút chỉ có icon và ô nhập không có nhãn hiển thị **luôn có `aria-label`**.

---

## 4. Những chỗ cố ý tự viết

Những phần sau **không** dùng component chung vì chúng khác hẳn về hình dáng hoặc
hành vi. Đừng ép chúng vào Card hay Button:

| Phần | File | Lý do |
|---|---|---|
| Bàn cờ, quân cờ, dấu nước đi | `XiangqiBoard.jsx`, các class `.piece`, `.grid-*` trong `index.css` | Đồ họa riêng, có màu gỗ cố định |
| Thẻ người chơi trong ván | `ChessGame/sections/PlayerCard.jsx` | Class đổi theo lượt đi |
| Bục top 3 | `Leaderboard/sections/TopThreePodium.jsx` | Class đổi theo hạng |
| Trạng thái ván, lượt AI | `MatchStatus.jsx`, `AiTurnStatus.jsx` | Thanh trạng thái, không phải khối nội dung |
| Menu bật ra ở thanh bên | `layout/AppSidebar.jsx` | Menu nổi, không phải khung |
| Tooltip biểu đồ | `game/RatingChart.jsx` | Nổi theo con trỏ |
| Ô quảng bá trang chủ | `Home/sections/FeaturesBento.jsx`, `WhatIsXiangqi.jsx` | Bố cục marketing riêng |
| Tab, công tắc, ô chọn, ô chat, nhãn trạng thái bo tròn | nhiều nơi | Là control riêng, không phải Button hay Badge |

Nếu một mẫu tự viết bắt đầu xuất hiện ở ba nơi trở lên, đó là lúc tách thành component.

---

## 5. Thêm hoặc sửa component

1. Sửa trong `src/components/ui/`, giữ kiểu viết sẵn có: bảng `VARIANTS` / `SIZES` / `TONES`
   ở đầu file, ghi chú tiếng Anh ngắn cho từng kiểu nói *khi nào dùng*.
2. Kiểu mới không được làm đổi giao diện của kiểu cũ.
3. Cập nhật tài liệu này.
4. Chạy `npm test`, `npm run test:e2e`, `npm run lint`, `npm run build`. Test e2e tìm
   phần tử theo vai trò, nhãn và chữ, nên đổi class không làm hỏng test. Đổi nhãn hoặc
   `aria-label` thì có thể làm hỏng.
