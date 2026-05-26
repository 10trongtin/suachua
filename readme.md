# 🧠 ANTIGRAVITY — SCHEMA AUTOMATION, MIGRATION & RISK STRATEGY
> Thiết kế cho người dùng **không rành kỹ thuật** + AI tự động quản lý Supabase.
> Đây là phần mở rộng của `ANTIGRAVITY_SPEC.md`, đọc sau file đó.
> **Cập nhật:** Thêm phân tích rủi ro, bảo mật, pháp lý, danh sách phường TP.HCM 2025, hệ thống cấu hình động, quản lý sản phẩm, và module thông báo đa kênh.

---

## 🎯 BUSINESS CONTEXT — AI ĐỌC ĐỂ HIỂU TẠI SAO (KHÔNG CHỈ LÀM GÌ)

> **Quan trọng hơn tech stack.** AI không hiểu context business sẽ viết code đúng kỹ thuật nhưng sai chiến lược.
> Section này là "não" của dự án. Đọc trước mọi thứ khác.

### Mô hình kinh doanh thật

```
ANTIGRAVITY là gì?
  Shop sữa chua nhỏ, giao hàng tận nhà nội thành TP.HCM.
  Chủ shop: 1 người, không rành kỹ thuật, tự vận hành.
  Khách hàng: Người dùng cuối, đặt hàng qua web, thanh toán chuyển khoản.
  Quy mô hiện tại: ~10–50 đơn/ngày (ước tính giai đoạn đầu).
  Kênh bán hàng: Web duy nhất (không có app, không có Shopee/TikTok Shop).

MÔ HÌNH DOANH THU:
  Giá bán lẻ/hộp × số lượng đặt = tổng đơn.
  Không có subscription, không có freemium, không có B2B.
  Margin: thực phẩm tươi → margin thấp → volume quan trọng hơn upsell.

ĐIỂM KHÁC BIỆT SO VỚI E-COMMERCE THÔNG THƯỜNG:
  ✗ Không có giỏ hàng — 1 đơn = 1 sản phẩm (hiện tại)
  ✗ Không có tài khoản khách hàng — mỗi đơn là anonymous
  ✓ Thanh toán chuyển khoản (không qua cổng thanh toán) — phù hợp thị trường VN
  ✓ Xác nhận tự động qua SePay webhook — không cần xác nhận thủ công
  ✓ Admin = chủ shop, 1 người duy nhất, không có team
```

### Giai đoạn hiện tại & Roadmap tư duy ngược

```
GIAI ĐOẠN 0 — ĐANG BUILD (hiện tại)
  Mục tiêu: Có thể nhận đơn online, không lỗi, không mất đơn.
  Định nghĩa "thành công": 1 đơn thật được đặt → webhook trigger → admin thấy đơn.
  Rủi ro lớn nhất: Mất đơn (webhook fail, DB lỗi) → mất tiền thật.
  Không cần: Analytics, loyalty points, referral, A/B testing.

GIAI ĐOẠN 1 — VẬN HÀNH ỔN ĐỊNH (sau khi live)
  Mục tiêu: 20+ đơn/ngày, admin tự xử lý không cần hỏi dev.
  Thêm khi thật sự cần: Discount code (khi có chiến dịch marketing).
  Vẫn chưa cần: App mobile, multi-product phức tạp, analytics dashboard.

GIAI ĐOẠN 2 — MỞ RỘNG (chưa rõ thời điểm)
  Tùy chọn A: Thêm sản phẩm mới (lốc, thùng) → schema đã ready.
  Tùy chọn B: Mở thêm chi nhánh → cần đánh giá multi-tenant lúc đó.
  Tùy chọn C: Sell platform cho shop khác → đây là pivot, không phải feature.

⚠️ AI KHÔNG ĐƯỢC anticipate Giai đoạn 2 khi đang build Giai đoạn 0.
   "Build for scale" ở đây = over-engineering = lãng phí thời gian thật.
```

### Người dùng thật — Persona

```
PERSONA 1: KHÁCH HÀNG ĐẶT HÀNG
  Thiết bị: Điện thoại Android (70%+), iOS (30%)
  Hành vi: Vào web → xem giá → điền form → chuyển khoản → chờ giao hàng
  Pain point: Form phức tạp, không biết đơn đã được ghi nhận chưa
  Mục tiêu thiết kế: Đặt xong trong < 2 phút, không cần tạo tài khoản
  Ngôn ngữ: Tiếng Việt 100%

PERSONA 2: CHỦ SHOP (ADMIN)
  Kỹ thuật: Biết dùng điện thoại, copy-paste, nhưng KHÔNG biết code
  Hành vi: Mở admin buổi sáng → xem đơn mới → chuẩn bị giao hàng → đánh dấu delivered
  Pain point: Phải gọi dev mỗi khi muốn đổi giá, thêm khu vực giao hàng
  Mục tiêu thiết kế: Tự làm được mọi thứ qua UI, không cần terminal
  Thời gian sử dụng: ~15 phút/ngày để xử lý đơn hàng

AI CẦN NHỚ: Khi thiết kế UI admin, hỏi "Chủ shop 50 tuổi không biết Excel có dùng được không?"
```

### Định nghĩa thành công — Metric thật

```
KHÔNG thành công nếu:
  ✗ Mất bất kỳ 1 đơn đã thanh toán (payment_reference có nhưng status vẫn pending)
  ✗ Admin phải gọi dev để đổi giá bán
  ✗ Khách đặt xong không biết đơn đã ghi nhận chưa
  ✗ Webhook SePay fail silently (không có alert)

THÀNH CÔNG nếu:
  ✓ 0 đơn bị mất trong 30 ngày đầu
  ✓ Admin tự đổi giá, khu vực giao hàng không cần hỏi ai
  ✓ Khách thấy màn hình xác nhận với mã đơn hàng sau khi đặt
  ✓ Thời gian từ "đặt hàng" đến "admin nhận Zalo ZNS" < 30 giây

METRIC THEO DÕI (admin tự đọc, không cần dashboard):
  - Số đơn/ngày: Xem trực tiếp trong Admin → Đơn hàng
  - Tỷ lệ chuyển đổi: Không đo (quá sớm, cần traffic đáng kể)
  - Revenue/ngày: Tính tay hoặc export CSV (đủ cho quy mô hiện tại)
```

### Quyết định kiến trúc & Lý do business (KHÔNG ĐƯỢC XÓA)

```
QUYẾT ĐỊNH                     LÝ DO BUSINESS (không phải lý do kỹ thuật)
──────────────────────────────────────────────────────────────────────────────
Single-tenant (1 shop)         → Owner không muốn share data với shop khác.
                                 Multi-tenant = complexity, chưa có revenue justify.

Không có tài khoản khách hàng → Giảm friction: Mỗi bước đăng ký = -X% conversion.
                                 Shop nhỏ không cần CRM ở giai đoạn này.

SePay thay vì Stripe/VNPay     → Phí thấp hơn (0% so với 1.5-2.5%).
                                 VNPay/MoMo cần đăng ký doanh nghiệp phức tạp.
                                 SePay webhook đủ cho quy mô hiện tại.

Giá tính server-side           → Chống gian lận: Client có thể bị sửa.
                                 Mất 1 đơn vì sai giá = mất tiền thật.

Không có analytics dashboard   → Owner không dùng. Build mất 2 ngày, dùng 0 lần.
                                 "Measure what matters" — hiện tại chỉ cần: đơn đến không?

Web responsive thay vì app     → Time-to-market nhanh hơn 3-4 tháng.
                                 Không cần App Store review (critical cho food business mùa vụ).
                                 PWA đủ tốt cho hành vi đặt hàng 1 lần/tuần.
```

---

## 🔄 VÒNG ĐỜI ĐƠN HÀNG — STATE MACHINE & XỬ LÝ NGOẠI LỆ

> **Tại sao section này tồn tại:** `order_status` enum có 4 giá trị nhưng thực tế vận hành
> có nhiều edge case quan trọng hơn. AI session mới sẽ không biết xử lý thế nào nếu không đọc đây.

### State Machine đầy đủ

```
                    ┌─────────────────────────────────────────────┐
                    │           VÒNG ĐỜI ĐƠN HÀNG                │
                    └─────────────────────────────────────────────┘

  [Khách đặt hàng]
        │
        ▼
  ┌──────────┐    SePay webhook     ┌──────────┐    Admin bấm    ┌───────────┐
  │ PENDING  │ ──────────────────► │   PAID   │ ──────────────► │ DELIVERED │
  └──────────┘                     └──────────┘                  └───────────┘
        │                               │
        │ Auto-cancel sau               │ Admin bấm (hoàn tiền)
        │ order_auto_cancel_minutes     │
        ▼                               ▼
  ┌──────────────┐              ┌────────────────┐
  │  CANCELLED   │              │   CANCELLED    │
  │ (timeout)    │              │ (refund)       │
  └──────────────┘              └────────────────┘

  TRẠNG THÁI HIỆN TẠI trong schema: pending | paid | delivered | cancelled
  ─────────────────────────────────────────────────────────────────────────
  ⚠️ THIẾU (xem "Edge cases cần xử lý" bên dưới):
     failed_delivery — giao không thành công (khách không có nhà, sai địa chỉ)
     refunded        — đã hoàn tiền cho khách
```

### Mô tả chi tiết từng trạng thái

```
pending:
  Khi nào: Vừa được tạo qua POST /api/orders
  Nghĩa là: Đơn tồn tại trong DB, chưa xác nhận thanh toán
  Hành động tiếp theo: Chờ SePay webhook (→ paid) hoặc timeout (→ cancelled)
  Thời gian tối đa: order_auto_cancel_minutes (default: 30 phút)
  Admin thấy: Danh sách đơn chờ thanh toán — CÓ THỂ BỎ QUA nếu quá nhiều

paid:
  Khi nào: SePay webhook gọi đến, verify thành công, payment_reference khớp
  Nghĩa là: Tiền đã về tài khoản. Đơn CẦN được giao.
  Hành động tiếp theo: Admin chuẩn bị hàng → giao → bấm delivered
  Alert: Zalo ZNS / Email gửi ngay khi chuyển sang paid
  ⚠️ Đây là trạng thái quan trọng nhất — mất đơn ở đây = mất tiền thật

delivered:
  Khi nào: Admin bấm nút xác nhận giao hàng thành công
  Nghĩa là: Khách đã nhận hàng
  Hành động tiếp theo: Không có — đơn hoàn tất
  Note: Hiện tại không có xác nhận từ phía khách (số điện thoại là đủ)

cancelled:
  Khi nào:
    A. Tự động sau order_auto_cancel_minutes khi status vẫn là pending
    B. Admin bấm hủy thủ công (paid → cancelled = hoàn tiền)
  Lưu ý: cancelled vì timeout ≠ cancelled vì hoàn tiền.
    → Cần thêm cột cancel_reason để phân biệt (xem Future Schema)
```

### Edge cases thực tế — VẬN HÀNH SỮA CHUA Ở HCM

```
CASE 1: KHÁCH KHÔNG NGHE MÁY KHI GIAO HÀNG
  Tình huống: Shipper gọi 3 lần không bắt máy, đứng chờ 15 phút
  Hiện tại: Không có trạng thái nào phù hợp — admin thường để "paid" hoặc bấm "cancelled"
  Vấn đề: Nếu bấm "cancelled", hệ thống không biết đây là lỗi giao hàng hay hoàn tiền
  → Cần: status = 'failed_delivery' + delivery_attempts (int) + last_attempt_note (text)
  → Quyết định business: Giao lại lần 2? Hoàn tiền? Mất tiền ship? → Chủ shop quyết định

CASE 2: WEBHOOK DELAY (SePay gửi muộn hơn 30 phút)
  Tình huống: Ngân hàng chậm, webhook đến sau khi đơn đã bị auto-cancel
  Hiện tại: payment_reference unique sẽ cố INSERT → conflict → webhook return 200 nhưng
            không cập nhật status (vì đơn đã cancelled)
  Vấn đề: Tiền đã về nhưng đơn cancelled → admin không biết → không giao hàng
  → Cần: Webhook check: nếu order cancelled + có payment_reference → alert admin thủ công
  → Thêm vào webhook handler: log trường hợp này ra console.error rõ ràng

CASE 3: WEBHOOK ĐẾN 2 LẦN (duplicate)
  Tình huống: SePay gửi lại do network error từ phía họ
  Hiện tại: payment_reference unique → INSERT thứ 2 fail → webhook return 500
  Vấn đề: SePay có thể retry nếu nhận được 500 → loop vô hạn
  → Cần: Webhook phải return 200 kể cả khi đơn đã được xử lý rồi (idempotent response)

CASE 4: KHÁCH CHUYỂN SAI SỐ TIỀN
  Tình huống: Đơn 350.000đ nhưng khách chuyển 300.000đ
  Hiện tại: SePay match theo content/mã đơn, không verify số tiền
  Vấn đề: Webhook vẫn trigger, đơn vẫn chuyển sang paid dù thiếu tiền
  → Cần: Webhook verify amount: nếu webhookAmount < order.totalPrice → alert admin,
          KHÔNG auto-confirm, chờ admin xử lý thủ công

CASE 5: KHÁCH ĐẶT ĐƠN TRÙNG (nhấn submit 2 lần)
  Hiện tại: idempotency_key unique → chặn được nếu cùng key
  Vấn đề: idempotency_key được generate ở client → khách refresh trang = key mới = đơn mới
  → Cần: Generate idempotency_key từ phone + address + qty + timestamp/5min (server-side hash)
          Để 2 đơn giống hệt nhau trong 5 phút bị coi là trùng
```

### Future Schema — Khi nào cần thêm

```typescript
// Thêm vào orders.ts khi Giai đoạn 1 (sau khi live và gặp case thực tế):

// Phân biệt lý do cancel
cancelReason: text('cancel_reason'),  // 'timeout' | 'manual_refund' | 'fraud_suspected'
cancelledAt:  timestamp('cancelled_at', { withTimezone: true }),

// Xử lý giao hàng thất bại
deliveryAttempts: integer('delivery_attempts').default(0),
lastAttemptNote:  text('last_attempt_note'),   // "Khách không nghe máy lúc 14:30"
failedAt:         timestamp('failed_at', { withTimezone: true }),

// Verify số tiền từ webhook
paidAmount: integer('paid_amount'),  // Số tiền thực nhận (từ webhook)
// Nếu paidAmount !== totalPrice → flag để admin xem xét

// ⚠️ CHỈ THÊM KHI GẶP TRƯỜNG HỢP THỰC TẾ — không thêm vì "phòng khi"
```

### Quyết định về `order_auto_cancel_minutes = 30` — Tại sao 30?

```
Lý do chọn 30 phút (intentional design, không phải số ngẫu nhiên):
  - Chuyển khoản ngân hàng VN: Thường < 1 phút (Napas 247)
  - Chuyển khoản qua app buổi tối: < 5 phút kể cả khi bận
  - 30 phút = buffer đủ lớn cho mọi trường hợp bình thường
  - Quá ngắn (5 phút) → nhiều false cancellations
  - Quá dài (120 phút) → admin thấy "đơn pending" mãi → confusing

TRƯỜNG HỢP 30 PHÚT KHÔNG ĐỦ (cần handle):
  - Khách ăn tối, định chuyển sau → quên → đơn bị cancel → đặt lại
    → Đây là behavior bình thường, không phải bug
  - Webhook từ SePay delay > 30 phút
    → Hiếm nhưng có thể xảy ra → xem CASE 2 ở trên

ADMIN CÓ THỂ THAY ĐỔI: app_config → order_auto_cancel_minutes
  Nhưng cần cảnh báo trong UI: "Tăng thời gian = đơn pending lâu hơn trong danh sách"
```

### Manual Confirm Flow — Khi webhook không đến

```
Vấn đề: Webhook SePay fail hoàn toàn (server SePay downtime, hoặc misconfiguration)
Admin biết tiền về (qua app ngân hàng) nhưng hệ thống vẫn là "pending".

Giải pháp cần có (chưa implement, cần thêm vào Admin UI):
  Admin → Đơn hàng → [Đơn pending] → Nút "Xác nhận thanh toán thủ công"
  → Nhập số tiền thực nhận + mã giao dịch ngân hàng
  → Status chuyển paid, ghi thêm: confirmed_manually = true, confirmed_by = 'admin'

Schema cần thêm:
  confirmedManually: boolean('confirmed_manually').default(false),
  manualConfirmNote: text('manual_confirm_note'),  // Mã GD ngân hàng admin nhập tay

⚠️ KHÔNG implement ngay — chỉ khi webhook thật sự fail trong production.
   Implement trước = tạo ra backdoor có thể bị lạm dụng.
```

---

## 📅 DATA LIFECYCLE & PRIVACY — CHÍNH SÁCH DỮ LIỆU

> **Tại sao section này tồn tại:** NĐ13/2023/NĐ-CP đang có hiệu lực.
> Vi phạm có thể bị phạt hành chính. Chủ shop không cần hiểu luật —
> nhưng hệ thống phải được thiết kế đúng từ đầu.

### Dữ liệu đang thu thập & Mức độ nhạy cảm

```
Trường dữ liệu          Loại                  Mức độ nhạy cảm   Lý do thu thập
──────────────────────────────────────────────────────────────────────────────────
customer_name           Dữ liệu cá nhân        TRUNG BÌNH        Gọi tên khi giao hàng
customer_phone          Dữ liệu cá nhân        CAO               Liên hệ giao hàng
customer_street         Dữ liệu cá nhân        CAO               Địa chỉ giao hàng
customer_ward/district  Không nhạy cảm         THẤP              Tính phí ship / zone
total_price             Dữ liệu tài chính      TRUNG BÌNH        Xác nhận thanh toán
payment_reference       Dữ liệu tài chính      TRUNG BÌNH        Đối soát ngân hàng
privacy_consent         Bằng chứng pháp lý     QUAN TRỌNG        Tuân thủ NĐ13/2023

KHÔNG thu thập (và KHÔNG được thêm):
  ✗ Email khách hàng — không cần thiết cho giao hàng
  ✗ Ngày sinh, giới tính — không liên quan
  ✗ Lịch sử đặt hàng công khai — khách không có account
  ✗ Device fingerprint, IP address — không cần lưu
```

### Chính sách lưu trữ & Xóa dữ liệu

```
VÒNG ĐỜI DỮ LIỆU ĐƠN HÀNG:

  [Đặt hàng] → Lưu đầy đủ
       │
       ▼ 90 ngày sau delivered/cancelled
  [ARCHIVE] → Xóa customer_phone, customer_street (giữ lại ward/district cho thống kê)
       │
       ▼ 365 ngày sau ngày tạo đơn
  [DELETE] → Xóa toàn bộ đơn (giữ lại aggregate: doanh thu theo tháng)

LÝ DO CHỌN 90 NGÀY:
  - Đủ thời gian để xử lý khiếu nại, đổi trả
  - Đủ để đối soát ngân hàng cuối tháng/quý
  - Phù hợp với "không lưu lâu hơn cần thiết" theo NĐ13/2023

LÝ DO CHỌN 365 NGÀY:
  - Báo cáo thuế thu nhập cá nhân cần dữ liệu 1 năm
  - Sau 365 ngày không còn lý do hợp pháp để giữ dữ liệu cá nhân
```

### Script Archive & Delete — Chạy định kỳ

```typescript
// /src/db/maintenance.ts
// Chạy thủ công mỗi tháng 1 lần, hoặc set cron job trên Vercel
// npx tsx src/db/maintenance.ts

import { db } from './index'
import { orders } from './schema'
import { sql, lt, and, inArray } from 'drizzle-orm'

export async function archiveOldOrders() {
  const ninetyDaysAgo = new Date()
  ninetyDaysAgo.setDate(ninetyDaysAgo.getDate() - 90)

  // Bước 1: Xóa thông tin nhạy cảm của đơn cũ đã hoàn tất
  const result = await db
    .update(orders)
    .set({
      customerPhone:  '[ARCHIVED]',
      customerStreet: '[ARCHIVED]',
      // Giữ lại: customerName (để đối soát), customerWard/District (thống kê), totalPrice
    })
    .where(
      and(
        lt(orders.createdAt, ninetyDaysAgo),
        inArray(orders.status, ['delivered', 'cancelled']),
        sql`${orders.customerPhone} != '[ARCHIVED]'`  // Không archive 2 lần
      )
    )

  console.log(`[Archive] Đã ẩn dữ liệu nhạy cảm của các đơn cũ`)
  return result
}

export async function deleteExpiredOrders() {
  const oneYearAgo = new Date()
  oneYearAgo.setFullYear(oneYearAgo.getFullYear() - 1)

  // Bước 2: Xóa hoàn toàn đơn hàng > 1 năm
  // ⚠️ Trước khi xóa: export ra CSV để lưu trữ nội bộ
  const toDelete = await db
    .select({ id: orders.id, createdAt: orders.createdAt, totalPrice: orders.totalPrice })
    .from(orders)
    .where(lt(orders.createdAt, oneYearAgo))

  if (toDelete.length === 0) {
    console.log('[Delete] Không có đơn nào cần xóa.')
    return
  }

  // Log ra trước khi xóa (để chủ shop có thể export nếu cần)
  console.log(`[Delete] Sắp xóa ${toDelete.length} đơn hàng cũ hơn 1 năm:`)
  console.log(JSON.stringify(toDelete.slice(0, 5), null, 2), '...')

  await db
    .delete(orders)
    .where(lt(orders.createdAt, oneYearAgo))

  console.log(`[Delete] Đã xóa ${toDelete.length} đơn.`)
}

// Chạy cả 2 bước:
async function runMaintenance() {
  console.log('🧹 Bắt đầu maintenance...')
  await archiveOldOrders()
  await deleteExpiredOrders()
  console.log('✅ Maintenance hoàn tất.')
  process.exit(0)
}

runMaintenance()
```

Thêm vào `package.json`:
```json
"db:maintenance": "npx tsx src/db/maintenance.ts"
```

### Quyền xóa dữ liệu theo yêu cầu (Right to Erasure)

```
NĐ13/2023 Điều 9 — Chủ thể dữ liệu có quyền xóa dữ liệu cá nhân.
Thực tế: Khách hàng có thể liên hệ qua SĐT shop và yêu cầu xóa thông tin.

QUY TRÌNH XỬ LÝ (Admin tự làm, không cần code mới):
  1. Khách cung cấp SĐT và mã đơn
  2. Admin vào Supabase Dashboard → Table Editor → orders
  3. Tìm đơn theo customer_phone
  4. Xóa customer_name, customer_phone, customer_street (đặt = '[DELETED_ON_REQUEST]')
  5. Ghi chú: không xóa totalPrice và payment_reference (cần cho đối soát tài chính)

KHI NÀO CẦN THÊM UI:
  Nếu có > 5 yêu cầu xóa/tháng → build UI trong Admin → Đơn hàng → "Xóa thông tin KH"
  Hiện tại: quy mô nhỏ, làm tay qua Supabase Dashboard là đủ
```

### Trang Chính sách Bảo mật — Yêu cầu tối thiểu

```
File: /src/app/privacy/page.tsx — ĐÃ CÓ TRONG CẤU TRÚC THƯ MỤC

Nội dung tối thiểu theo NĐ13/2023 (không cần thuê luật sư, viết đơn giản):
  1. Chúng tôi thu thập gì: Tên, SĐT, địa chỉ giao hàng
  2. Thu thập để làm gì: Giao hàng và liên hệ khi cần
  3. Lưu trữ ở đâu: Server Supabase (Singapore)
  4. Giữ bao lâu: Tối đa 1 năm sau khi giao hàng xong
  5. Quyền của bạn: Liên hệ [SĐT shop] để yêu cầu xóa dữ liệu
  6. Liên hệ: [SĐT/email chủ shop]

⚠️ CHECKBOX Ở FORM ĐẶT HÀNG LÀ BẮT BUỘC:
  "Tôi đồng ý cho [Tên shop] sử dụng thông tin trên để giao hàng.
   Xem Chính sách bảo mật."
  → Đã có cột privacy_consent trong schema orders — PHẢI render checkbox thật trong UI.
  → Không được mặc định = 'yes' mà không có hành động của người dùng.
```

### Lưu trữ credentials & Môi trường — Quy tắc bảo mật vận hành

```
CHỦ SHOP CẦN BIẾT (viết cho người không kỹ thuật):

1. FILE .env.local
   → KHÔNG bao giờ upload lên GitHub
   → Lưu vào: Note trên điện thoại (mã hóa) HOẶC Google Keep (riêng tư) HOẶC in ra giấy cất tủ
   → Nếu mất: Vào Supabase Dashboard → tạo lại key mới → update lại Vercel

2. ADMIN PIN
   → Đây là mật khẩu vào trang quản lý đơn hàng
   → Đặt PIN ít nhất 6 số, không dùng ngày sinh
   → Đổi PIN: Chạy lại lệnh generate bcrypt hash → update ADMIN_PIN_HASH trên Vercel

3. ZALO ACCESS TOKEN
   → Hết hạn sau 90 ngày → phải refresh thủ công
   → Đặt nhắc nhở trên điện thoại: "Refresh Zalo Token" vào ngày 1 mỗi quý
   → Quên refresh = thông báo Zalo ngừng gửi (không crash app, chỉ mất notify)

4. SUPABASE
   → Bật Automatic Backups trong Supabase Dashboard (miễn phí cho Free plan: 7 ngày)
   → Không tự xóa bảng hoặc cột trong Supabase Dashboard — luôn để Antigravity xử lý qua migration

ĐỂ LỠ LỌT CREDENTIALS (checklist xử lý khẩn cấp):
  □ Ngay lập tức: Vào Supabase Dashboard → Settings → API → Regenerate keys
  □ Vào Vercel Dashboard → Environment Variables → Update keys mới
  □ Redeploy trên Vercel (tự động sau khi update env vars)
  □ Generate lại SESSION_SECRET → tất cả admin session hiện tại bị invalidate (OK)
```

---

## 🏗️ TECH STACK & KIẾN TRÚC — AI ĐỌC TRƯỚC KHI VIẾT CODE

> Section này là "bản đồ kỹ thuật" của dự án. AI phải đọc để viết code đúng pattern.

### Stack chính thức

| Layer | Công nghệ | Version | Ghi chú |
|---|---|---|---|
| **Framework** | Next.js | 14+ | **App Router** — KHÔNG dùng Pages Router |
| **Language** | TypeScript | 5+ | Strict mode bật |
| **Styling** | Tailwind CSS | 3+ | Utility-first, không dùng CSS modules |
| **Database** | PostgreSQL | via Supabase | |
| **ORM** | Drizzle ORM | latest | Type-safe, migrations-as-code |
| **Auth DB layer** | `postgres` (npm) | latest | Direct TCP, port 5432 |
| **Realtime** | Supabase JS Client | latest | WebSocket subscriptions |
| **Deployment** | Vercel | — | Serverless functions, Edge không dùng |
| **Node.js** | 18+ | — | Yêu cầu của Next.js 14 |

### Dependencies đầy đủ — `package.json`

```bash
# Runtime
npm install drizzle-orm postgres @supabase/supabase-js zod nanoid bcryptjs

# Dev
npm install --save-dev drizzle-kit tsx @types/bcryptjs
```

```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "drizzle-orm": "latest",
    "postgres": "latest",
    "@supabase/supabase-js": "latest",
    "zod": "latest",
    "nanoid": "latest",
    "bcryptjs": "latest"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "drizzle-kit": "latest",
    "tsx": "latest",
    "@types/node": "latest",
    "@types/react": "latest",
    "@types/bcryptjs": "latest",
    "tailwindcss": "^3.0.0",
    "autoprefixer": "latest",
    "postcss": "latest"
  }
}
```

---

### Next.js App Router — Quy tắc bắt buộc

#### Server Component vs Client Component

```
MẶC ĐỊNH: Mọi component là Server Component (không có 'use client')
CHỈ thêm 'use client' khi component cần:
  - useState / useEffect / useReducer
  - Event handlers (onClick, onChange, onSubmit)
  - Browser APIs (localStorage, window, navigator)
  - Third-party client libraries

KHÔNG dùng 'use client' cho:
  - Fetch data từ DB
  - Đọc environment variables (server-side)
  - Các component chỉ render tĩnh
```

#### Ví dụ đúng / sai

```tsx
// ✅ ĐÚNG — Server Component fetch DB trực tiếp
// /src/app/admin/orders/page.tsx (KHÔNG có 'use client')
import { db } from '@/db'
import { orders } from '@/db/schema'

export default async function OrdersPage() {
  const allOrders = await db.select().from(orders)
  return <OrderList orders={allOrders} />
}

// ✅ ĐÚNG — Client Component chỉ cho UI interactive
// /src/components/AddressSelect.tsx
'use client'
import { useState } from 'react'
// ...

// ❌ SAI — fetch DB trong Client Component
'use client'
import { db } from '@/db'  // db KHÔNG hoạt động ở client
```

#### Route Handlers (API Routes)

```
Vị trí: /src/app/api/[tên]/route.ts
Export: GET, POST, PUT, PATCH, DELETE (named exports)
KHÔNG dùng: /pages/api/ (Pages Router cũ)
```

```typescript
// ✅ ĐÚNG — App Router Route Handler
// /src/app/api/orders/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(req: NextRequest) { ... }
export async function POST(req: NextRequest) { ... }

// ❌ SAI — Pages Router (không dùng trong project này)
// /pages/api/orders.ts
export default function handler(req, res) { ... }
```

#### Server Actions — KHÔNG dùng trong project này

```
Lý do: Server Actions phức tạp hóa error handling và khó debug cho người không kỹ thuật.
Thay thế: Dùng Route Handlers + fetch() từ client.
```

#### Drizzle + Node.js Runtime (QUAN TRỌNG)

```typescript
// ⚠️ Drizzle với postgres driver KHÔNG chạy ở Edge Runtime
// Bắt buộc khai báo Node.js runtime cho mọi route dùng DB:

// /src/app/api/orders/route.ts
export const runtime = 'nodejs'   // ← PHẢI CÓ DÒNG NÀY

export async function POST(req: NextRequest) {
  // Dùng db ở đây được
}

// /src/app/api/admin/config/route.ts
export const runtime = 'nodejs'
// ...
```

#### Caching — Không cache dữ liệu đơn hàng

```typescript
// Trang admin, checkout: luôn fresh data
export const dynamic = 'force-dynamic'

// Hoặc dùng fetch với no-store:
const res = await fetch('/api/...', { cache: 'no-store' })
```

---

### Cấu trúc thư mục đầy đủ — Next.js App Router

```
antigravity/
├── src/
│   ├── app/                          ← Next.js App Router
│   │   ├── layout.tsx                ← Root layout
│   │   ├── page.tsx                  ← Trang chủ (hiển thị sản phẩm)
│   │   ├── checkout/
│   │   │   └── page.tsx              ← Form đặt hàng (Server Component)
│   │   ├── confirmation/
│   │   │   └── page.tsx              ← Màn hình xác nhận đơn
│   │   ├── admin/
│   │   │   ├── layout.tsx            ← Layout admin (check auth)
│   │   │   ├── page.tsx              ← Dashboard đơn hàng
│   │   │   ├── orders/
│   │   │   │   └── page.tsx          ← Danh sách đơn
│   │   │   ├── products/
│   │   │   │   └── page.tsx          ← Quản lý sản phẩm
│   │   │   └── settings/
│   │   │       └── page.tsx          ← Cài đặt shop (auto-render từ registry)
│   │   ├── api/
│   │   │   ├── orders/
│   │   │   │   └── route.ts          ← POST tạo đơn
│   │   │   ├── sepay-webhook/
│   │   │   │   └── route.ts          ← POST nhận webhook SePay
│   │   │   └── admin/
│   │   │       ├── config/
│   │   │       │   └── route.ts      ← GET/POST config
│   │   │       ├── products/
│   │   │       │   ├── route.ts      ← GET/POST/PATCH/DELETE sản phẩm
│   │   │       │   └── upload/
│   │   │       │       └── route.ts  ← POST upload ảnh
│   │   │       └── orders/
│   │   │           └── [id]/
│   │   │               └── route.ts  ← PATCH cập nhật trạng thái đơn
│   │   └── privacy/
│   │       └── page.tsx              ← Trang chính sách bảo mật (NĐ13/2023)
│   ├── components/
│   │   ├── AddressSelect.tsx         ← 'use client' — dropdown địa chỉ
│   │   ├── OrderForm.tsx             ← 'use client' — form đặt hàng
│   │   └── admin/
│   │       ├── ConfigField.tsx       ← 'use client'
│   │       ├── DeliveryZonesEditor.tsx ← 'use client'
│   │       └── ProductsManager.tsx   ← 'use client'
│   ├── config/
│   │   └── registry.ts               ← Config registry (không phải 'use client')
│   ├── data/
│   │   └── hcmc-wards.ts             ← Static data (không phải 'use client')
│   ├── db/
│   │   ├── index.ts                  ← Drizzle client
│   │   ├── seed.ts                   ← Seed script (chạy qua tsx)
│   │   ├── schema/
│   │   │   ├── index.ts
│   │   │   ├── orders.ts
│   │   │   ├── inventory.ts
│   │   │   ├── products.ts
│   │   │   └── appConfig.ts
│   │   └── migrations/               ← Auto-generated, KHÔNG sửa tay
│   └── lib/
│       ├── auth.ts                   ← Server-side admin auth
│       ├── config.ts                 ← Config service
│       ├── notifications.ts          ← Zalo ZNS + Email
│       ├── storage.ts                ← Supabase Storage
│       └── supabaseClient.ts         ← Supabase Realtime client
├── drizzle.config.ts
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── .env.local
```

---

### Admin Auth — Server-side (thay thế NEXT_PUBLIC_ADMIN_PIN)

```typescript
// /src/lib/auth.ts
import { cookies } from 'next/headers'
import bcrypt from 'bcryptjs'

const ADMIN_PIN_HASH = process.env.ADMIN_PIN_HASH!
const SESSION_SECRET = process.env.SESSION_SECRET!

// Verify PIN khi login
export async function verifyPin(pin: string): Promise<boolean> {
  return bcrypt.compare(pin, ADMIN_PIN_HASH)
}

// Set session cookie sau khi login thành công
export async function setAdminSession() {
  const cookieStore = cookies()
  cookieStore.set('admin_session', SESSION_SECRET, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    maxAge: 60 * 60 * 8,  // 8 giờ
    path: '/',
  })
}

// Verify session cho Route Handlers
export async function verifyAdminSession(req: Request): Promise<boolean> {
  const cookieHeader = req.headers.get('cookie') ?? ''
  const match = cookieHeader.match(/admin_session=([^;]+)/)
  return match?.[1] === SESSION_SECRET
}

// Tạo PIN hash (chạy 1 lần khi setup)
// npx tsx -e "import bcrypt from 'bcryptjs'; console.log(await bcrypt.hash('YOUR_PIN', 10))"
```

Thêm vào `.env.local`:
```env
ADMIN_PIN_HASH=bcrypt_hash_here     # Generate bằng lệnh trên
SESSION_SECRET=random_long_string   # openssl rand -base64 32
```

---

### Deployment lên Vercel

#### Environment Variables cần set trên Vercel Dashboard

```
Settings → Environment Variables → Add các key sau:

NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
DATABASE_URL              ← port 5432 (direct)
DATABASE_URL_POOLER       ← port 6543 (pooler, dùng cho runtime)
ADMIN_PIN_HASH
SESSION_SECRET
SEPAY_WEBHOOK_SECRET
```

#### Quy trình deploy an toàn

```
⚠️ Migration KHÔNG tự chạy khi deploy lên Vercel.
Phải chạy tay TRƯỚC khi push code mới lên production:

Bước 1: Chạy migration trên local → kiểm tra OK
         npm run db:push

Bước 2: Commit code + migration files
         git add . && git commit -m "feat: ..."

Bước 3: Push → Vercel tự build + deploy
         git push origin main

Bước 4: Verify trên production
         Xem logs tại vercel.com → Functions tab
```

#### `next.config.js` khuyến nghị

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: '*.supabase.co',  // Cho phép ảnh từ Supabase Storage
      },
    ],
  },
  // Không cần config thêm — App Router hoạt động mặc định
}

module.exports = nextConfig
```

#### `tsconfig.json` path aliases

```json
{
  "compilerOptions": {
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]   // Cho phép import '@/db', '@/lib/config', v.v.
    }
  }
}
```

---

## ❌ NHỮNG GÌ CỐ TÌNH KHÔNG XÂY DỰNG (và lý do — AI KHÔNG ĐƯỢC XÓA PHẦN NÀY)

> Đây là "bộ nhớ thiết kế" của dự án. Khi AI thêm tính năng mới, **phải đọc section này trước**.

```
KHÔNG làm:                              LÝ DO:
──────────────────────────────────────────────────────────────────
❌ Tài khoản khách hàng                 → Shop nhỏ, giảm friction đặt hàng
❌ Giỏ hàng                             → Hiện tại 1 sản phẩm duy nhất
❌ Dashboard analytics phức tạp         → Owner không rành kỹ thuật
❌ Hệ thống multi-tenant                → 1 shop, 1 owner
❌ Payment gateway tích hợp trực tiếp   → Dùng SePay webhook đủ rồi
❌ App mobile native                    → Web responsive là đủ
```

**Nguyên tắc cốt lõi:** Nếu tính năng mới làm phức tạp hơn trải nghiệm của chủ shop hoặc khách hàng → KHÔNG làm, hoặc hỏi lại trước.

---

## VẤN ĐỀ CỐT LÕI CẦN GIẢI QUYẾT

### Tình huống thực tế (Người dùng không kỹ thuật)

```
Ngày 1:  Clone repo → Vào Supabase → Copy-paste SQL → Chạy tay → OK
Ngày 7:  Antigravity thêm "Mã giảm giá" → Cần ALTER TABLE orders ADD COLUMN discount_code TEXT
          → Bạn không biết phải làm gì → Hỏi Antigravity → Lại copy-paste SQL
          → Quên chạy một bảng → App lỗi → Không biết tại sao
Ngày 15: Thêm "Đánh giá sản phẩm" → Thêm bảng reviews
          → Database trên máy dev ≠ Database trên Vercel production
          → Không ai biết schema hiện tại đang ở trạng thái gì
Ngày 30: "Ủa cái cột này từ đâu ra vậy?" — Không ai nhớ
```

### Tên gọi của vấn đề này: **Schema Drift**

Schema trong code ≠ Schema trong database. Đây là nguyên nhân hàng đầu gây lỗi production.

---

## 🔴 PHÂN TÍCH RỦI RO TOÀN DIỆN

### Rủi ro 1: Rủi ro của chủ shop

| Rủi ro | Nguyên nhân | Giải pháp |
|---|---|---|
| **Mất trắng đơn hàng** | Schema drift khi AI thêm tính năng | Drizzle migration + backup Supabase hàng ngày |
| **Sai tồn kho** | Race condition 2 khách đặt cùng lúc | Transaction + `SELECT ... FOR UPDATE` |
| **Admin PIN lộ** | `NEXT_PUBLIC_ADMIN_PIN` lộ ra browser | ⚠️ **Chuyển sang server-side auth ngay** |
| **Webhook giả mạo** | Ai cũng gọi được `/api/sepay-webhook` | Bắt buộc verify `SEPAY_WEBHOOK_SECRET` |
| **Mất credentials** | Quên mật khẩu / mất `.env.local` | Lưu vào 1Password hoặc nơi an toàn |
| **AI làm phức tạp hóa** | AI thêm tính năng không cần thiết | AI phải đọc section "KHÔNG làm" ở trên |

### Rủi ro 2: Rủi ro của khách hàng khi thanh toán

| Rủi ro | Mô tả | Giải pháp |
|---|---|---|
| **Thanh toán xong không có đơn** | Webhook timeout hoặc DB lỗi tạm thời | Lưu `payment_reference` unique; retry queue |
| **Đặt trùng đơn** | Khách nhấn nút 2 lần | `idempotency_key` unique trên DB |
| **Địa chỉ giao hàng sai** | Text tự do, không validate | Dùng dropdown phường có sẵn (xem Section 3) |
| **Không biết đơn đã ghi nhận chưa** | Không có xác nhận sau đặt hàng | Hiển thị màn hình xác nhận + mã đơn hàng |
| **Sai giá** | `NEXT_PUBLIC_PRICE_PER_UNIT` client-side có thể bị sửa | Luôn tính giá ở server-side, không tin client |

### Rủi ro 3: Rủi ro pháp lý — Quyền riêng tư theo Nghị định 13/2023/NĐ-CP

Việt Nam có **Nghị định 13/2023/NĐ-CP** về bảo vệ dữ liệu cá nhân (hiệu lực 1/7/2023). Các vi phạm có thể bị phạt hành chính.

| Dữ liệu đang thu thập | Mức độ | Yêu cầu pháp lý |
|---|---|---|
| `customer_name`, `customer_phone`, `customer_address` | Dữ liệu cá nhân | Cần cơ sở pháp lý; phải có checkbox đồng ý |
| Không có cơ chế xóa dữ liệu | Vi phạm quyền xóa | Cần endpoint xóa theo yêu cầu |
| Lưu trên Supabase (server AWS nước ngoài) | Chuyển dữ liệu ra nước ngoài | Khuyến nghị dùng region Singapore |

**Tối thiểu cần làm:**
- Thêm checkbox đồng ý thu thập dữ liệu ở form đặt hàng
- Có trang Chính sách Bảo mật đơn giản
- Không lưu dữ liệu lâu hơn cần thiết

### Rủi ro 4: Rủi ro AI quên context khi nâng cấp

**Nguyên nhân:** Mỗi session mới, AI không nhớ lịch sử. Có thể:
- Overengineer tính năng vốn đơn giản
- Xóa/thay đổi logic cũ mà không biết lý do tại sao nó được viết vậy
- Thêm dependency nặng không cần thiết

**Giải pháp đã tích hợp:**
- Section "KHÔNG làm" ở đầu file này (AI phải đọc trước)
- Checklist bắt buộc trước khi thay đổi schema (Section 12)
- System Prompt convention (Section 10)

---

## GIẢI PHÁP: MIGRATIONS-AS-CODE

### Nguyên lý cốt lõi

```
Mỗi thay đổi schema = 1 file SQL riêng = được commit vào git
Database tự biết "đã chạy đến đâu"
Ai clone repo cũng có thể recreate đúng database chỉ bằng 1 lệnh
```

### Ba cách tiếp cận — So sánh

| Cách | Công cụ | Người dùng chạy | Phù hợp |
|---|---|---|---|
| **A. Manual SQL** | Supabase Dashboard | Copy-paste tay | ❌ Nguy hiểm |
| **B. Supabase CLI** | `supabase` CLI | `npm run db:push` | ✅ Đơn giản nhất |
| **C. Drizzle ORM** | `drizzle-kit` | `npm run db:push` | ✅ Type-safe nhất |

### Khuyến nghị: **B + C kết hợp**

- **Drizzle ORM** định nghĩa schema bằng TypeScript → Antigravity hiểu được schema
- **Drizzle-kit** generate migration files SQL tự động
- **1 lệnh** duy nhất người dùng cần biết: `npm run db:push`

---

## 1. CÀI ĐẶT HỆ THỐNG MIGRATION

### Dependencies cần thêm

```bash
npm install drizzle-orm postgres
npm install --save-dev drizzle-kit
```

### Thêm vào `.env.local`

```env
# Migration scripts, server-side queries (port 5432 - DIRECT)
DATABASE_URL=postgresql://postgres:[PASSWORD]@db.[REF].supabase.co:5432/postgres

# App runtime, serverless functions (port 6543 - POOLER)
DATABASE_URL_POOLER=postgresql://postgres.[REF]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:6543/postgres
```

> **Tìm Connection String:** Supabase Dashboard → Settings → Database → Connection string → URI

---

## 2. DRIZZLE SCHEMA

### Cấu trúc thư mục

```
/src
  /db
    /schema
      index.ts          ← Export tất cả schema
      inventory.ts      ← Bảng kho
      orders.ts         ← Bảng đơn hàng
      products.ts       ← Bảng sản phẩm
      appConfig.ts      ← Bảng cấu hình động
      [future].ts       ← Bảng tương lai
    /migrations         ← Auto-generated bởi drizzle-kit (KHÔNG sửa tay)
    index.ts            ← Drizzle client singleton
  /lib
    supabaseClient.ts   ← Giữ nguyên cho Realtime
    config.ts           ← Config service (đọc/ghi app_config)
    notifications.ts    ← Module thông báo đa kênh
    storage.ts          ← Supabase Storage (upload ảnh)
    auth.ts             ← Server-side admin auth
  /config
    registry.ts         ← Config registry (nguồn sự thật duy nhất)
  /data
    hcmc-wards.ts       ← Danh sách phường/xã TP.HCM 2025
  /components
    AddressSelect.tsx   ← Dropdown địa chỉ 2 cấp
    /admin
      ConfigField.tsx         ← Render input theo type
      DeliveryZonesEditor.tsx ← Editor khu vực giao hàng
```

---

### `/src/db/schema/orders.ts`

```typescript
import { pgTable, text, integer, timestamp, pgEnum } from 'drizzle-orm/pg-core'
import { products } from './products'

export const orderStatusEnum = pgEnum('order_status', ['pending', 'paid', 'delivered', 'cancelled'])

export const orders = pgTable('orders', {
  id: text('id').primaryKey(),

  // Thông tin khách hàng
  customerName: text('customer_name').notNull(),
  customerPhone: text('customer_phone').notNull(),

  // Địa chỉ chi tiết — cấu trúc mới theo phường TP.HCM 2025
  customerStreet:   text('customer_street').notNull(),    // Số nhà, tên đường
  customerWard:     text('customer_ward').notNull(),       // Phường/Xã (từ dropdown)
  customerDistrict: text('customer_district').notNull(),   // Quận/Huyện/TP Thủ Đức

  // Giữ lại customerAddress để backward compat (full string tổng hợp)
  customerAddress: text('customer_address').notNull(),    // = street + ward + district

  // Sản phẩm
  productId: text('product_id').references(() => products.id), // null = sản phẩm mặc định

  // Đơn hàng
  qty: integer('qty').notNull(),
  totalPrice: integer('total_price').notNull(),
  status: orderStatusEnum('status').default('pending').notNull(),

  // Chống trùng đơn
  idempotencyKey: text('idempotency_key').unique(),

  // Tracking thanh toán
  paymentReference: text('payment_reference').unique(), // Mã giao dịch SePay
  webhookReceivedAt: timestamp('webhook_received_at', { withTimezone: true }),

  // Khách đồng ý thu thập dữ liệu (pháp lý NĐ13/2023)
  privacyConsent:   text('privacy_consent').default('yes').notNull(), // 'yes' | 'no'
  privacyConsentAt: timestamp('privacy_consent_at', { withTimezone: true }),

  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
})

export type Order = typeof orders.$inferSelect
export type NewOrder = typeof orders.$inferInsert
```

---

### `/src/db/schema/inventory.ts`

```typescript
import { pgTable, text, integer, timestamp } from 'drizzle-orm/pg-core'
import { products } from './products'

export const inventory = pgTable('inventory', {
  id: text('id').primaryKey(),
  productId: text('product_id').notNull().references(() => products.id),
  stockQty: integer('stock_qty').notNull().default(0),
  alertThreshold: integer('alert_threshold').default(20),
  updatedAt: timestamp('updated_at', { withTimezone: true }).defaultNow().notNull(),
})

export type Inventory = typeof inventory.$inferSelect
```

---

### `/src/db/schema/products.ts`

```typescript
import { pgTable, text, integer, boolean, timestamp } from 'drizzle-orm/pg-core'

export const products = pgTable('products', {
  id: text('id').primaryKey(),                          // nanoid hoặc slug
  name: text('name').notNull(),                         // "Sữa Chua Nha Đam"
  description: text('description'),                    // Mô tả ngắn hiển thị trang chủ
  imageUrl: text('image_url'),                          // URL ảnh (Supabase Storage)
  price: integer('price').notNull(),                    // VNĐ
  unit: text('unit').default('hộp').notNull(),          // "hộp", "lốc", "thùng"
  isActive: boolean('is_active').default(true).notNull(),
  sortOrder: integer('sort_order').default(0).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).defaultNow().notNull(),
})

export type Product = typeof products.$inferSelect
export type NewProduct = typeof products.$inferInsert
```

---

### `/src/db/schema/appConfig.ts`

```typescript
import { pgTable, text, timestamp } from 'drizzle-orm/pg-core'

export const appConfig = pgTable('app_config', {
  key: text('key').primaryKey(),       // 'delivery_zones' | 'price_per_unit' | ...
  value: text('value').notNull(),      // JSON string — luôn serialize trước khi lưu
  updatedAt: timestamp('updated_at', { withTimezone: true }).defaultNow().notNull(),
  updatedBy: text('updated_by'),       // tên admin đã sửa lần cuối (audit trail)
})

export type AppConfig = typeof appConfig.$inferSelect
```

---

### `/src/db/schema/index.ts`

```typescript
export * from './orders'
export * from './inventory'
export * from './products'
export * from './appConfig'
// Khi thêm bảng mới: export * from './tên-bảng-mới'
```

---

### `/src/db/index.ts`

```typescript
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'
import * as schema from './schema'

const connectionString = process.env.DATABASE_URL!
const client = postgres(connectionString, { prepare: false })
export const db = drizzle(client, { schema })
export * from './schema'
```

---

## 3. DANH SÁCH PHƯỜNG/XÃ TP.HCM 2025 — DÙNG CHO FORM CHECKOUT

> **Nguồn:** Nghị quyết 1685/NQ-UBTVQH15 ngày 16/6/2025, hiệu lực từ 01/7/2025.
> TP.HCM giảm từ 273 xuống còn **102 đơn vị hành chính** (phường + xã + đặc khu).

### `/src/data/hcmc-wards.ts`

```typescript
// Danh sách phường/xã TP.HCM sau sáp nhập hành chính 2025
// Nghị quyết 1685/NQ-UBTVQH15, hiệu lực 01/07/2025

export interface Ward {
  ward: string
  district: string
}

export const HCMC_WARDS: Ward[] = [
  // ── TP. THỦ ĐỨC (12 phường) ──────────────────────────────
  { ward: 'Phường Hiệp Bình',         district: 'TP. Thủ Đức' },
  { ward: 'Phường Tam Bình',          district: 'TP. Thủ Đức' },
  { ward: 'Phường Thủ Đức',           district: 'TP. Thủ Đức' },
  { ward: 'Phường Linh Xuân',         district: 'TP. Thủ Đức' },
  { ward: 'Phường Long Bình',         district: 'TP. Thủ Đức' },
  { ward: 'Phường Tăng Nhơn Phú',     district: 'TP. Thủ Đức' },
  { ward: 'Phường Phước Long',        district: 'TP. Thủ Đức' },
  { ward: 'Phường Long Phước',        district: 'TP. Thủ Đức' },
  { ward: 'Phường Long Trường',       district: 'TP. Thủ Đức' },
  { ward: 'Phường An Khánh',          district: 'TP. Thủ Đức' },
  { ward: 'Phường Bình Trưng',        district: 'TP. Thủ Đức' },
  { ward: 'Phường Cát Lái',           district: 'TP. Thủ Đức' },

  // ── QUẬN 1 (4 phường) ────────────────────────────────────
  { ward: 'Phường Tân Định',          district: 'Quận 1' },
  { ward: 'Phường Bến Thành',         district: 'Quận 1' },
  { ward: 'Phường Sài Gòn',           district: 'Quận 1' },
  { ward: 'Phường Cầu Ông Lãnh',      district: 'Quận 1' },

  // ── QUẬN 3 (3 phường) ────────────────────────────────────
  { ward: 'Phường Bàn Cờ',            district: 'Quận 3' },
  { ward: 'Phường Xuân Hòa',          district: 'Quận 3' },
  { ward: 'Phường Nhiêu Lộc',         district: 'Quận 3' },

  // ── QUẬN 4 (3 phường) ────────────────────────────────────
  { ward: 'Phường Vĩnh Hội',          district: 'Quận 4' },
  { ward: 'Phường Khánh Hội',         district: 'Quận 4' },
  { ward: 'Phường Xóm Chiếu',         district: 'Quận 4' },

  // ── QUẬN 5 (3 phường) ────────────────────────────────────
  { ward: 'Phường Chợ Quán',          district: 'Quận 5' },
  { ward: 'Phường An Đông',           district: 'Quận 5' },
  { ward: 'Phường Chợ Lớn',           district: 'Quận 5' },

  // ── QUẬN 6 (4 phường) ────────────────────────────────────
  { ward: 'Phường Bình Tiên',         district: 'Quận 6' },
  { ward: 'Phường Phú Lâm',           district: 'Quận 6' },
  { ward: 'Phường Bình Phú',          district: 'Quận 6' },
  { ward: 'Phường Hậu Giang',         district: 'Quận 6' },

  // ── QUẬN 7 (4 phường) ────────────────────────────────────
  { ward: 'Phường Tân Thuận',         district: 'Quận 7' },
  { ward: 'Phường Tân Quy',           district: 'Quận 7' },
  { ward: 'Phường Phú Mỹ Hưng',       district: 'Quận 7' },
  { ward: 'Phường Phước Kiển',        district: 'Quận 7' },

  // ── QUẬN 8 (3 phường) ────────────────────────────────────
  { ward: 'Phường Bình Đông',         district: 'Quận 8' },
  { ward: 'Phường Bình An',           district: 'Quận 8' },
  { ward: 'Phường Rạch Ông',          district: 'Quận 8' },

  // ── QUẬN 10 (3 phường) ───────────────────────────────────
  { ward: 'Phường Tô Hiến Thành',     district: 'Quận 10' },
  { ward: 'Phường Thành Thái',        district: 'Quận 10' },
  { ward: 'Phường Nguyễn Tri Phương', district: 'Quận 10' },

  // ── QUẬN 11 (4 phường) ───────────────────────────────────
  { ward: 'Phường Phú Thọ',           district: 'Quận 11' },
  { ward: 'Phường Bình Thới',         district: 'Quận 11' },
  { ward: 'Phường Chợ Thiếc',         district: 'Quận 11' },
  { ward: 'Phường Phú Thọ Hòa',       district: 'Quận 11' },

  // ── QUẬN 12 (5 phường) ───────────────────────────────────
  { ward: 'Phường Thạnh Xuân',        district: 'Quận 12' },
  { ward: 'Phường Tân Chánh Hiệp',    district: 'Quận 12' },
  { ward: 'Phường An Phú Đông',       district: 'Quận 12' },
  { ward: 'Phường Thạnh Lộc',         district: 'Quận 12' },
  { ward: 'Phường Hiệp Thành',        district: 'Quận 12' },

  // ── QUẬN BÌNH THẠNH (5 phường) ───────────────────────────
  { ward: 'Phường Bình Quới',         district: 'Quận Bình Thạnh' },
  { ward: 'Phường Bình Lợi',          district: 'Quận Bình Thạnh' },
  { ward: 'Phường Thị Nghè',          district: 'Quận Bình Thạnh' },
  { ward: 'Phường Bình Hòa',          district: 'Quận Bình Thạnh' },
  { ward: 'Phường Nơ Trang Long',     district: 'Quận Bình Thạnh' },

  // ── QUẬN BÌNH TÂN (5 phường) ─────────────────────────────
  { ward: 'Phường Bình Trị Đông',     district: 'Quận Bình Tân' },
  { ward: 'Phường Tân Tạo',           district: 'Quận Bình Tân' },
  { ward: 'Phường An Lạc',            district: 'Quận Bình Tân' },
  { ward: 'Phường Bình Hưng Hòa',     district: 'Quận Bình Tân' },
  { ward: 'Phường Tân Tạo A',         district: 'Quận Bình Tân' },

  // ── QUẬN GÒ VẤP (6 phường) ───────────────────────────────
  { ward: 'Phường Gò Vấp',            district: 'Quận Gò Vấp' },
  { ward: 'Phường Hạnh Thông',        district: 'Quận Gò Vấp' },
  { ward: 'Phường Bình Thạnh',        district: 'Quận Gò Vấp' },
  { ward: 'Phường Thông Tây Hội',     district: 'Quận Gò Vấp' },
  { ward: 'Phường Quang Trung',       district: 'Quận Gò Vấp' },
  { ward: 'Phường An Nhơn',           district: 'Quận Gò Vấp' },

  // ── QUẬN PHÚ NHUẬN (3 phường) ────────────────────────────
  { ward: 'Phường Phú Nhuận',            district: 'Quận Phú Nhuận' },
  { ward: 'Phường Nguyễn Đình Chiểu',    district: 'Quận Phú Nhuận' },
  { ward: 'Phường Phan Đình Phùng',      district: 'Quận Phú Nhuận' },

  // ── QUẬN TÂN BÌNH (6 phường) ─────────────────────────────
  { ward: 'Phường Tân Bình',          district: 'Quận Tân Bình' },
  { ward: 'Phường Bảy Hiền',          district: 'Quận Tân Bình' },
  { ward: 'Phường Hoàng Văn Thụ',     district: 'Quận Tân Bình' },
  { ward: 'Phường Lãnh Binh Thăng',   district: 'Quận Tân Bình' },
  { ward: 'Phường Ông Tạ',            district: 'Quận Tân Bình' },
  { ward: 'Phường Tây Thạnh',         district: 'Quận Tân Bình' },

  // ── QUẬN TÂN PHÚ (5 phường) ──────────────────────────────
  { ward: 'Phường Tân Phú',           district: 'Quận Tân Phú' },
  { ward: 'Phường Hiệp Tân',          district: 'Quận Tân Phú' },
  { ward: 'Phường Tân Thành',         district: 'Quận Tân Phú' },
  { ward: 'Phường Sơn Kỳ',            district: 'Quận Tân Phú' },
  { ward: 'Phường Tân Quý',           district: 'Quận Tân Phú' },

  // ── HUYỆN BÌNH CHÁNH (7 xã) ──────────────────────────────
  { ward: 'Xã Bình Chánh',            district: 'Huyện Bình Chánh' },
  { ward: 'Xã Bình Hưng',             district: 'Huyện Bình Chánh' },
  { ward: 'Xã Phong Phú',             district: 'Huyện Bình Chánh' },
  { ward: 'Xã Tân Túc',               district: 'Huyện Bình Chánh' },
  { ward: 'Xã Vĩnh Lộc',              district: 'Huyện Bình Chánh' },
  { ward: 'Xã Lê Minh Xuân',          district: 'Huyện Bình Chánh' },
  { ward: 'Xã Tân Nhựt',              district: 'Huyện Bình Chánh' },

  // ── HUYỆN CỦ CHI (7 xã) ──────────────────────────────────
  { ward: 'Xã Củ Chi',                district: 'Huyện Củ Chi' },
  { ward: 'Xã Trung An',              district: 'Huyện Củ Chi' },
  { ward: 'Xã Tân Thạnh Đông',        district: 'Huyện Củ Chi' },
  { ward: 'Xã Phú Hòa Đông',          district: 'Huyện Củ Chi' },
  { ward: 'Xã Phước Hiệp',            district: 'Huyện Củ Chi' },
  { ward: 'Xã An Nhơn Tây',           district: 'Huyện Củ Chi' },
  { ward: 'Xã Nhuận Đức',             district: 'Huyện Củ Chi' },

  // ── HUYỆN CẦN GIỜ (4 xã) ─────────────────────────────────
  { ward: 'Xã Cần Thạnh',             district: 'Huyện Cần Giờ' },
  { ward: 'Xã Bình Khánh',            district: 'Huyện Cần Giờ' },
  { ward: 'Xã Tam Thôn Hiệp',         district: 'Huyện Cần Giờ' },
  { ward: 'Xã Long Hòa',              district: 'Huyện Cần Giờ' },

  // ── HUYỆN HÓC MÔN (4 xã) ─────────────────────────────────
  { ward: 'Xã Hóc Môn',               district: 'Huyện Hóc Môn' },
  { ward: 'Xã Tân Hiệp',              district: 'Huyện Hóc Môn' },
  { ward: 'Xã Bà Điểm',               district: 'Huyện Hóc Môn' },
  { ward: 'Xã Xuân Thới Thượng',      district: 'Huyện Hóc Môn' },

  // ── HUYỆN NHÀ BÈ (2 xã) ──────────────────────────────────
  { ward: 'Xã Nhà Bè',                district: 'Huyện Nhà Bè' },
  { ward: 'Xã Hiệp Phước',            district: 'Huyện Nhà Bè' },
]

// Lấy danh sách quận/huyện unique (để render dropdown cấp 1)
export const HCMC_DISTRICTS = [...new Set(HCMC_WARDS.map(w => w.district))]

// Lấy phường theo quận (để render dropdown cấp 2)
export function getWardsByDistrict(district: string): string[] {
  return HCMC_WARDS
    .filter(w => w.district === district)
    .map(w => w.ward)
}
```

---

### `/src/components/AddressSelect.tsx` — Dropdown 2 cấp cho checkout

```tsx
'use client'
import { useState } from 'react'
import { HCMC_DISTRICTS, getWardsByDistrict } from '@/data/hcmc-wards'

interface AddressSelectProps {
  onAddressChange: (street: string, ward: string, district: string) => void
}

export function AddressSelect({ onAddressChange }: AddressSelectProps) {
  const [district, setDistrict] = useState('')
  const [ward, setWard] = useState('')
  const [street, setStreet] = useState('')

  const wards = district ? getWardsByDistrict(district) : []

  const handleDistrictChange = (d: string) => {
    setDistrict(d)
    setWard('')
    onAddressChange(street, '', d)
  }

  const handleWardChange = (w: string) => {
    setWard(w)
    onAddressChange(street, w, district)
  }

  return (
    <div className="space-y-3">
      <select
        value={district}
        onChange={e => handleDistrictChange(e.target.value)}
        className="w-full border rounded p-2"
        required
      >
        <option value="">— Chọn Quận/Huyện —</option>
        {HCMC_DISTRICTS.map(d => (
          <option key={d} value={d}>{d}</option>
        ))}
      </select>

      {district && (
        <select
          value={ward}
          onChange={e => handleWardChange(e.target.value)}
          className="w-full border rounded p-2"
          required
        >
          <option value="">— Chọn Phường/Xã —</option>
          {wards.map(w => (
            <option key={w} value={w}>{w}</option>
          ))}
        </select>
      )}

      <input
        type="text"
        placeholder="Số nhà, tên đường (VD: 123 Nguyễn Văn Linh)"
        value={street}
        onChange={e => {
          setStreet(e.target.value)
          onAddressChange(e.target.value, ward, district)
        }}
        className="w-full border rounded p-2"
        required
      />
    </div>
  )
}
```

---

## 4. DRIZZLE CONFIG

### `drizzle.config.ts` (ở root project)

```typescript
import type { Config } from 'drizzle-kit'

export default {
  schema: './src/db/schema/index.ts',
  out: './src/db/migrations',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
  verbose: true,
  strict: true,   // Hỏi confirm trước khi drop column/table
} satisfies Config
```

---

## 5. NPM SCRIPTS

### Thêm vào `package.json`

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "db:generate": "drizzle-kit generate",
    "db:push": "drizzle-kit push",
    "db:migrate": "drizzle-kit migrate",
    "db:studio": "drizzle-kit studio",
    "db:setup": "npm run db:migrate && npm run db:seed",
    "db:seed": "npx tsx src/db/seed.ts"
  }
}
```

### Người dùng không kỹ thuật chỉ cần nhớ 2 lệnh:
- Lần đầu: `npm run db:setup`
- Khi Antigravity bảo: `npm run db:push`

---

## 6. SEED FILE

### `/src/db/seed.ts`

```typescript
import { db } from './index'
import { inventory, products, appConfig } from './schema'
import { CONFIG_REGISTRY, type ConfigKey } from '@/config/registry'
import { nanoid } from 'nanoid'

async function seed() {
  console.log('🌱 Seeding database...')

  try {
    // Seed sản phẩm mặc định
    const defaultProductId = 'default-product'
    await db
      .insert(products)
      .values({
        id: defaultProductId,
        name: 'Sữa Chua Antigravity',
        description: 'Sữa chua ngon, giao tận nhà',
        price: 35000,
        unit: 'hộp',
        isActive: true,
        sortOrder: 0,
      })
      .onConflictDoNothing()

    // Seed kho
    await db
      .insert(inventory)
      .values({
        id: nanoid(10),
        productId: defaultProductId,
        stockQty: 100,
        alertThreshold: 20,
      })
      .onConflictDoNothing()

    // Seed tất cả config với giá trị default (không ghi đè nếu admin đã sửa)
    const configKeys = Object.keys(CONFIG_REGISTRY) as ConfigKey[]
    for (const key of configKeys) {
      await db
        .insert(appConfig)
        .values({
          key,
          value: JSON.stringify(CONFIG_REGISTRY[key].default),
          updatedBy: 'seed',
        })
        .onConflictDoNothing()
    }

    console.log(`✅ Seed completed! (${configKeys.length} config keys)`)
  } catch (error) {
    console.error('❌ Seed failed:', error)
    process.exit(1)
  }

  process.exit(0)
}

seed()
```

---

## 7. WORKFLOW ĐẦY ĐỦ — LẦN ĐẦU TIÊN SETUP

```bash
# Bước 1: Clone và cài dependencies
git clone [repo]
cd antigravity
npm install

# Bước 2: Điền thông tin vào .env.local
cp .env.example .env.local
# → Mở file .env.local, điền các giá trị

# Bước 3: Setup database hoàn toàn tự động
npm run db:setup

# Bước 4: Chạy app
npm run dev
```

---

## 8. WORKFLOW KHI ANTIGRAVITY THÊM TÍNH NĂNG MỚI

```
Bước 0: Đọc section "KHÔNG làm" → Xác nhận tính năng phù hợp
Bước 1: Đọc /src/db/schema/index.ts để hiểu current schema
Bước 2: Thêm/sửa schema trong /src/db/schema/[tên-bảng].ts
Bước 3: Export từ /src/db/schema/index.ts (nếu bảng mới)
Bước 4: Chạy: npm run db:generate
Bước 5: Báo người dùng: "Chạy npm run db:push"
Bước 6: Cập nhật TypeScript types trong components liên quan
Bước 7: Kiểm tra UI có phức tạp hơn trước không? Nếu có, đơn giản hóa.
```

---

## 9. SUPABASE REALTIME — VẪN DÙNG SUPABASE CLIENT

```
┌─────────────────────────────────────────────────────┐
│                   ANTIGRAVITY APP                   │
├────────────────────┬────────────────────────────────┤
│    DATA LAYER      │    REALTIME LAYER              │
│                    │                                │
│  Drizzle ORM       │  Supabase Client               │
│  ─────────────     │  ────────────────              │
│  • INSERT orders   │  • Subscribe changes           │
│  • UPDATE status   │  • Broadcast events            │
│  • SELECT data     │  • WebSocket connection         │
│  • Migrations      │                                │
│                    │                                │
│  DATABASE_URL      │  NEXT_PUBLIC_SUPABASE_URL       │
│  (Direct TCP)      │  (REST API)                    │
└────────────────────┴────────────────────────────────┘
```

---

## 10. ANTIGRAVITY PROMPT CONVENTION — SYSTEM PROMPT

Paste đoạn này vào đầu System Prompt khi làm việc với Antigravity:

```
## DATABASE RULES — ĐỌC TRƯỚC KHI CODE

1. Schema được định nghĩa trong /src/db/schema/*.ts (Drizzle ORM)
2. Khi cần thay đổi database, KHÔNG bao giờ viết SQL raw
3. Luôn sửa schema TypeScript → generate migration → báo user chạy db:push
4. Bảng mới: tạo file mới trong /src/db/schema/, export từ index.ts
5. Cột mới: thêm field vào pgTable() tương ứng
6. TypeScript types được infer tự động từ schema — không define tay
7. Sau khi thay đổi schema: cập nhật tất cả component sử dụng type đó

## DESIGN RULES — ĐỌC TRƯỚC KHI THÊM TÍNH NĂNG

1. Đọc section "NHỮNG GÌ CỐ TÌNH KHÔNG XÂY DỰNG" trong ANTIGRAVITY_SCHEMA_AUTOMATION.md
2. UI phải đơn giản nhất cho khách hàng — ít bước nhất có thể
3. Form checkout phải dùng component AddressSelect với dropdown phường TP.HCM
4. Không thêm dependency nặng nếu có thể làm bằng code đơn giản hơn
5. Mọi tính toán giá tiền phải ở server-side, không tin client

## QUY TRÌNH THÊM TÍNH NĂNG CÓ DATABASE:
Step 0: Kiểm tra "KHÔNG làm" list
Step 1: Sửa /src/db/schema/
Step 2: npm run db:generate
Step 3: Báo user: "Chạy npm run db:push"
Step 4: Cập nhật logic trong components/api routes
```

---

## 11. MAPPING: TÍNH NĂNG TƯƠNG LAI → THAY ĐỔI SCHEMA

### Mã giảm giá
```typescript
// Cột thêm vào orders: discount_code TEXT, discount_amount INTEGER
// Bảng mới: discount_codes
```

### Đánh giá / Review sản phẩm
```typescript
export const reviews = pgTable('reviews', {
  id: text('id').primaryKey(),
  orderId: text('order_id').notNull().references(() => orders.id),
  rating: integer('rating').notNull(),
  comment: text('comment'),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow(),
})
```

### Lịch sử nhập kho
```typescript
export const stockLogs = pgTable('stock_logs', {
  id: text('id').primaryKey(),
  actionType: text('action_type').notNull(), // 'restock' | 'sold' | 'manual_adjust'
  qty: integer('qty').notNull(),
  previousQty: integer('previous_qty').notNull(),
  newQty: integer('new_qty').notNull(),
  orderId: text('order_id'),
  note: text('note'),
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow(),
})
```

### Thông báo Zalo/SMS
```typescript
// Không cần thêm bảng — thêm webhook logic trong /api/sepay-webhook/route.ts
```

### Giờ giao hàng
```typescript
deliverySlot: text('delivery_slot'),        // "08:00-10:00"
deliveryDate: timestamp('delivery_date', { withTimezone: true }),
```

### Nhiều admin / phân quyền
```typescript
export const admins = pgTable('admins', {
  id: text('id').primaryKey(),
  name: text('name').notNull(),
  pinHash: text('pin_hash').notNull(), // Bcrypt hash — KHÔNG lưu plain text
  role: text('role').default('staff'), // 'owner' | 'staff'
  createdAt: timestamp('created_at', { withTimezone: true }).defaultNow(),
})
```

---

## 12. CHECKLIST KHI ANTIGRAVITY THÊM BẤT KỲ TÍNH NĂNG NÀO

```
□ 0. Đọc section "NHỮNG GÌ CỐ TÌNH KHÔNG XÂY DỰNG" — tính năng có phù hợp không?
□ 1. Đọc toàn bộ /src/db/schema/index.ts để hiểu current schema
□ 2. Xác định: cần thêm bảng, thêm cột, hay chỉ logic?
□ 3. Nếu cần thay đổi schema:
     □ 3a. Sửa file schema TypeScript tương ứng
     □ 3b. Cập nhật index.ts nếu bảng mới
     □ 3c. Chạy: npm run db:generate
     □ 3d. Kiểm tra migration file được tạo ra
     □ 3e. KHÔNG commit migration chưa test
□ 4. Cập nhật TypeScript types trong components
□ 5. Cập nhật seed.ts nếu bảng mới cần dữ liệu mẫu
□ 6. Báo người dùng: "Chạy npm run db:push"
□ 7. Cập nhật ANTIGRAVITY_SPEC.md phần Database Schema
□ 8. Kiểm tra: UI có phức tạp hơn trước không? Nếu có, đơn giản hóa.
```

---

## 13. ROLLBACK — KHI CÓ LỖI

```bash
# Xem migrations đã chạy
npm run db:studio
# Vào tab "Migrations" trong Drizzle Studio
```

```typescript
// /src/db/rollback.ts — Ví dụ rollback discount feature
import { db } from './index'
import { sql } from 'drizzle-orm'

async function rollback() {
  await db.execute(sql`ALTER TABLE orders DROP COLUMN IF EXISTS discount_code`)
  await db.execute(sql`ALTER TABLE orders DROP COLUMN IF EXISTS discount_amount`)
  await db.execute(sql`DROP TABLE IF EXISTS discount_codes`)
  console.log('Rollback complete')
  process.exit(0)
}
rollback()
```

---

## 14. PHÒNG NGỪA LỖI THƯỜNG GẶP

### "column does not exist"
```
Nguyên nhân: Code đã sửa nhưng chưa chạy db:push
Giải pháp:   npm run db:push
```

### Migration conflict (nhiều người dev)
```
Nguyên nhân: 2 người generate migration cùng lúc
Giải pháp:   Merge code → xóa 1 migration trùng → merge SQL → generate lại
```

### Enum không thể ALTER trong PostgreSQL
```sql
-- Chạy NGOÀI transaction
ALTER TYPE order_status ADD VALUE 'cancelled' AFTER 'pending';
```

### Connection timeout khi chạy migration
```
Nguyên nhân: DATABASE_URL dùng port 6543 (pooler)
Giải pháp:   Migration phải dùng port 5432 (direct connection)
```

### Race condition khi trừ kho
```typescript
// Dùng transaction để tránh oversell
await db.transaction(async (tx) => {
  const inv = await tx
    .select()
    .from(inventory)
    .where(eq(inventory.productId, productId))
    .for('update')  // SELECT FOR UPDATE — lock row

  if (inv[0].stockQty < qty) throw new Error('Hết hàng')

  await tx
    .update(inventory)
    .set({ stockQty: inv[0].stockQty - qty })
    .where(eq(inventory.productId, productId))
})
```

---

## 15. `.ENV.EXAMPLE`

```env
# .env.example — Copy thành .env.local và điền giá trị thật

# ============================
# SUPABASE (Dashboard → Settings → API)
# ============================
NEXT_PUBLIC_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...

# CẢNH BÁO: Chỉ dùng server-side, KHÔNG prefix NEXT_PUBLIC_
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# ============================
# DATABASE (Dashboard → Settings → Database → Connection string)
# ============================
# Port 5432: Dùng cho Migration scripts
DATABASE_URL=postgresql://postgres:[PASSWORD]@db.[REF].supabase.co:5432/postgres

# Port 6543: Dùng cho App runtime / serverless
DATABASE_URL_POOLER=postgresql://postgres.[REF]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:6543/postgres

# ============================
# ADMIN AUTH
# ============================
# ⚠️ KHÔNG dùng NEXT_PUBLIC_ cho PIN — sẽ lộ ra browser
# Chuyển sang server-side auth
ADMIN_PIN_HASH=bcrypt_hash_here   # Dùng bcrypt, KHÔNG lưu plain text

# ============================
# SEPAY (Bắt buộc để verify webhook)
# ============================
SEPAY_WEBHOOK_SECRET=your_secret_here  # KHÔNG để trống

# ============================
# THÔNG TIN NGÂN HÀNG (nay quản lý qua app_config — xem Section 17)
# Giữ lại đây như fallback nếu DB chưa có config
# ============================
NEXT_PUBLIC_BANK_BIN=970415
NEXT_PUBLIC_BANK_ACCOUNT=1234567890
# Giá chỉ để hiển thị fallback — tính giá thật ở server qua app_config
NEXT_PUBLIC_PRICE_PER_UNIT=35000
```

---

## 16. TÓM TẮT CHO NGƯỜI DÙNG KHÔNG KỸ THUẬT

```
1. LẦN ĐẦU SETUP:
   npm run db:setup

2. KHI ANTIGRAVITY THÊM TÍNH NĂNG:
   npm run db:push

3. KHI MUỐN XEM DATABASE:
   npm run db:studio
```

### Antigravity tự làm:
```
✅ Đọc "KHÔNG làm" list trước khi code
✅ Sửa schema TypeScript
✅ Generate migration file
✅ Cập nhật TypeScript types
✅ Cập nhật component code
✅ Nhắc bạn chạy db:push
✅ Giữ UI đơn giản nhất có thể
```

### Bạn không bao giờ cần làm:
```
❌ Vào Supabase Dashboard để chạy SQL
❌ Copy-paste SQL tay
❌ Tự viết migration files
❌ Cập nhật danh sách phường thủ công (đã có trong /src/data/hcmc-wards.ts)
```

---

## 17. HỆ THỐNG CẤU HÌNH ĐỘNG — `app_config`

> **Triết lý:** Mọi giá trị mà chủ shop có thể muốn thay đổi sau này → lưu vào DB, không hardcode.
> Admin tự cập nhật qua UI. Dev chỉ cần thêm 1 dòng vào registry khi có loại config mới.

---

### 17.1 Config Registry — Nguồn sự thật duy nhất

> File DUY NHẤT phải sửa code khi thêm loại config mới.
> Giá trị thực tế do admin tự cập nhật qua UI — không cần deploy lại.

```typescript
// /src/config/registry.ts
import { z } from 'zod'

const ZoneSchema = z.object({
  district: z.string().min(1),
  ward: z.string().min(1),
  isActive: z.boolean(),
  sortOrder: z.number().default(0),
})

const OpenHoursSchema = z.object({
  mon: z.string(), tue: z.string(), wed: z.string(),
  thu: z.string(), fri: z.string(), sat: z.string(), sun: z.string(),
})

export type ConfigType = 'number' | 'text' | 'boolean' | 'json_list' | 'json_object'

export interface ConfigMeta<T = unknown> {
  label: string
  description?: string
  type: ConfigType
  schema: z.ZodType<T>
  default: T
  group?: string
  dangerous?: boolean
}

export const CONFIG_REGISTRY = {

  // ── Nhóm: Giao hàng ───────────────────────────────────────────────────────
  delivery_zones: {
    label: 'Khu vực giao hàng',
    description: 'Danh sách phường/xã nhận giao hàng. Tắt để tạm dừng một khu vực.',
    type: 'json_list',
    schema: z.array(ZoneSchema),
    group: 'Giao hàng',
    default: [
      // 102 phường TP.HCM 2025 — tất cả mặc định isActive: true
      { district: 'TP. Thủ Đức',      ward: 'Phường Hiệp Bình',         isActive: true, sortOrder: 0 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Tam Bình',          isActive: true, sortOrder: 1 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Thủ Đức',           isActive: true, sortOrder: 2 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Linh Xuân',         isActive: true, sortOrder: 3 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Long Bình',         isActive: true, sortOrder: 4 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Tăng Nhơn Phú',     isActive: true, sortOrder: 5 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Phước Long',        isActive: true, sortOrder: 6 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Long Phước',        isActive: true, sortOrder: 7 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Long Trường',       isActive: true, sortOrder: 8 },
      { district: 'TP. Thủ Đức',      ward: 'Phường An Khánh',          isActive: true, sortOrder: 9 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Bình Trưng',        isActive: true, sortOrder: 10 },
      { district: 'TP. Thủ Đức',      ward: 'Phường Cát Lái',           isActive: true, sortOrder: 11 },
      { district: 'Quận 1',           ward: 'Phường Tân Định',          isActive: true, sortOrder: 12 },
      { district: 'Quận 1',           ward: 'Phường Bến Thành',         isActive: true, sortOrder: 13 },
      { district: 'Quận 1',           ward: 'Phường Sài Gòn',           isActive: true, sortOrder: 14 },
      { district: 'Quận 1',           ward: 'Phường Cầu Ông Lãnh',      isActive: true, sortOrder: 15 },
      { district: 'Quận 3',           ward: 'Phường Bàn Cờ',            isActive: true, sortOrder: 16 },
      { district: 'Quận 3',           ward: 'Phường Xuân Hòa',          isActive: true, sortOrder: 17 },
      { district: 'Quận 3',           ward: 'Phường Nhiêu Lộc',         isActive: true, sortOrder: 18 },
      { district: 'Quận 4',           ward: 'Phường Vĩnh Hội',          isActive: true, sortOrder: 19 },
      { district: 'Quận 4',           ward: 'Phường Khánh Hội',         isActive: true, sortOrder: 20 },
      { district: 'Quận 4',           ward: 'Phường Xóm Chiếu',         isActive: true, sortOrder: 21 },
      { district: 'Quận 5',           ward: 'Phường Chợ Quán',          isActive: true, sortOrder: 22 },
      { district: 'Quận 5',           ward: 'Phường An Đông',           isActive: true, sortOrder: 23 },
      { district: 'Quận 5',           ward: 'Phường Chợ Lớn',           isActive: true, sortOrder: 24 },
      { district: 'Quận 6',           ward: 'Phường Bình Tiên',         isActive: true, sortOrder: 25 },
      { district: 'Quận 6',           ward: 'Phường Phú Lâm',           isActive: true, sortOrder: 26 },
      { district: 'Quận 6',           ward: 'Phường Bình Phú',          isActive: true, sortOrder: 27 },
      { district: 'Quận 6',           ward: 'Phường Hậu Giang',         isActive: true, sortOrder: 28 },
      { district: 'Quận 7',           ward: 'Phường Tân Thuận',         isActive: true, sortOrder: 29 },
      { district: 'Quận 7',           ward: 'Phường Tân Quy',           isActive: true, sortOrder: 30 },
      { district: 'Quận 7',           ward: 'Phường Phú Mỹ Hưng',       isActive: true, sortOrder: 31 },
      { district: 'Quận 7',           ward: 'Phường Phước Kiển',        isActive: true, sortOrder: 32 },
      { district: 'Quận 8',           ward: 'Phường Bình Đông',         isActive: true, sortOrder: 33 },
      { district: 'Quận 8',           ward: 'Phường Bình An',           isActive: true, sortOrder: 34 },
      { district: 'Quận 8',           ward: 'Phường Rạch Ông',          isActive: true, sortOrder: 35 },
      { district: 'Quận 10',          ward: 'Phường Tô Hiến Thành',     isActive: true, sortOrder: 36 },
      { district: 'Quận 10',          ward: 'Phường Thành Thái',        isActive: true, sortOrder: 37 },
      { district: 'Quận 10',          ward: 'Phường Nguyễn Tri Phương', isActive: true, sortOrder: 38 },
      { district: 'Quận 11',          ward: 'Phường Phú Thọ',           isActive: true, sortOrder: 39 },
      { district: 'Quận 11',          ward: 'Phường Bình Thới',         isActive: true, sortOrder: 40 },
      { district: 'Quận 11',          ward: 'Phường Chợ Thiếc',         isActive: true, sortOrder: 41 },
      { district: 'Quận 11',          ward: 'Phường Phú Thọ Hòa',       isActive: true, sortOrder: 42 },
      { district: 'Quận 12',          ward: 'Phường Thạnh Xuân',        isActive: true, sortOrder: 43 },
      { district: 'Quận 12',          ward: 'Phường Tân Chánh Hiệp',    isActive: true, sortOrder: 44 },
      { district: 'Quận 12',          ward: 'Phường An Phú Đông',       isActive: true, sortOrder: 45 },
      { district: 'Quận 12',          ward: 'Phường Thạnh Lộc',         isActive: true, sortOrder: 46 },
      { district: 'Quận 12',          ward: 'Phường Hiệp Thành',        isActive: true, sortOrder: 47 },
      { district: 'Quận Bình Thạnh',  ward: 'Phường Bình Quới',         isActive: true, sortOrder: 48 },
      { district: 'Quận Bình Thạnh',  ward: 'Phường Bình Lợi',          isActive: true, sortOrder: 49 },
      { district: 'Quận Bình Thạnh',  ward: 'Phường Thị Nghè',          isActive: true, sortOrder: 50 },
      { district: 'Quận Bình Thạnh',  ward: 'Phường Bình Hòa',          isActive: true, sortOrder: 51 },
      { district: 'Quận Bình Thạnh',  ward: 'Phường Nơ Trang Long',     isActive: true, sortOrder: 52 },
      { district: 'Quận Bình Tân',    ward: 'Phường Bình Trị Đông',     isActive: true, sortOrder: 53 },
      { district: 'Quận Bình Tân',    ward: 'Phường Tân Tạo',           isActive: true, sortOrder: 54 },
      { district: 'Quận Bình Tân',    ward: 'Phường An Lạc',            isActive: true, sortOrder: 55 },
      { district: 'Quận Bình Tân',    ward: 'Phường Bình Hưng Hòa',     isActive: true, sortOrder: 56 },
      { district: 'Quận Bình Tân',    ward: 'Phường Tân Tạo A',         isActive: true, sortOrder: 57 },
      { district: 'Quận Gò Vấp',      ward: 'Phường Gò Vấp',            isActive: true, sortOrder: 58 },
      { district: 'Quận Gò Vấp',      ward: 'Phường Hạnh Thông',        isActive: true, sortOrder: 59 },
      { district: 'Quận Gò Vấp',      ward: 'Phường Bình Thạnh',        isActive: true, sortOrder: 60 },
      { district: 'Quận Gò Vấp',      ward: 'Phường Thông Tây Hội',     isActive: true, sortOrder: 61 },
      { district: 'Quận Gò Vấp',      ward: 'Phường Quang Trung',       isActive: true, sortOrder: 62 },
      { district: 'Quận Gò Vấp',      ward: 'Phường An Nhơn',           isActive: true, sortOrder: 63 },
      { district: 'Quận Phú Nhuận',   ward: 'Phường Phú Nhuận',            isActive: true, sortOrder: 64 },
      { district: 'Quận Phú Nhuận',   ward: 'Phường Nguyễn Đình Chiểu',    isActive: true, sortOrder: 65 },
      { district: 'Quận Phú Nhuận',   ward: 'Phường Phan Đình Phùng',      isActive: true, sortOrder: 66 },
      { district: 'Quận Tân Bình',    ward: 'Phường Tân Bình',          isActive: true, sortOrder: 67 },
      { district: 'Quận Tân Bình',    ward: 'Phường Bảy Hiền',          isActive: true, sortOrder: 68 },
      { district: 'Quận Tân Bình',    ward: 'Phường Hoàng Văn Thụ',     isActive: true, sortOrder: 69 },
      { district: 'Quận Tân Bình',    ward: 'Phường Lãnh Binh Thăng',   isActive: true, sortOrder: 70 },
      { district: 'Quận Tân Bình',    ward: 'Phường Ông Tạ',            isActive: true, sortOrder: 71 },
      { district: 'Quận Tân Bình',    ward: 'Phường Tây Thạnh',         isActive: true, sortOrder: 72 },
      { district: 'Quận Tân Phú',     ward: 'Phường Tân Phú',           isActive: true, sortOrder: 73 },
      { district: 'Quận Tân Phú',     ward: 'Phường Hiệp Tân',          isActive: true, sortOrder: 74 },
      { district: 'Quận Tân Phú',     ward: 'Phường Tân Thành',         isActive: true, sortOrder: 75 },
      { district: 'Quận Tân Phú',     ward: 'Phường Sơn Kỳ',            isActive: true, sortOrder: 76 },
      { district: 'Quận Tân Phú',     ward: 'Phường Tân Quý',           isActive: true, sortOrder: 77 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Bình Chánh',            isActive: true, sortOrder: 78 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Bình Hưng',             isActive: true, sortOrder: 79 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Phong Phú',             isActive: true, sortOrder: 80 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Tân Túc',               isActive: true, sortOrder: 81 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Vĩnh Lộc',              isActive: true, sortOrder: 82 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Lê Minh Xuân',          isActive: true, sortOrder: 83 },
      { district: 'Huyện Bình Chánh', ward: 'Xã Tân Nhựt',              isActive: true, sortOrder: 84 },
      { district: 'Huyện Củ Chi',     ward: 'Xã Củ Chi',                isActive: true, sortOrder: 85 },
      { district: 'Huyện Củ Chi',     ward: 'Xã Trung An',              isActive: true, sortOrder: 86 },
      { district: 'Huyện Củ Chi',     ward: 'Xã Tân Thạnh Đông',        isActive: true, sortOrder: 87 },
      { district: 'Huyện Củ Chi',     ward: 'Xã Phú Hòa Đông',          isActive: true, sortOrder: 88 },
      { district: 'Huyện Củ Chi',     ward: 'Xã Phước Hiệp',            isActive: true, sortOrder: 89 },
      { district: 'Huyện Củ Chi',     ward: 'Xã An Nhơn Tây',           isActive: true, sortOrder: 90 },
      { district: 'Huyện Củ Chi',     ward: 'Xã Nhuận Đức',             isActive: true, sortOrder: 91 },
      { district: 'Huyện Cần Giờ',    ward: 'Xã Cần Thạnh',             isActive: true, sortOrder: 92 },
      { district: 'Huyện Cần Giờ',    ward: 'Xã Bình Khánh',            isActive: true, sortOrder: 93 },
      { district: 'Huyện Cần Giờ',    ward: 'Xã Tam Thôn Hiệp',         isActive: true, sortOrder: 94 },
      { district: 'Huyện Cần Giờ',    ward: 'Xã Long Hòa',              isActive: true, sortOrder: 95 },
      { district: 'Huyện Hóc Môn',    ward: 'Xã Hóc Môn',               isActive: true, sortOrder: 96 },
      { district: 'Huyện Hóc Môn',    ward: 'Xã Tân Hiệp',              isActive: true, sortOrder: 97 },
      { district: 'Huyện Hóc Môn',    ward: 'Xã Bà Điểm',               isActive: true, sortOrder: 98 },
      { district: 'Huyện Hóc Môn',    ward: 'Xã Xuân Thới Thượng',      isActive: true, sortOrder: 99 },
      { district: 'Huyện Nhà Bè',     ward: 'Xã Nhà Bè',                isActive: true, sortOrder: 100 },
      { district: 'Huyện Nhà Bè',     ward: 'Xã Hiệp Phước',            isActive: true, sortOrder: 101 },
    ],
  } satisfies ConfigMeta<z.infer<typeof ZoneSchema>[]>,

  free_shipping_threshold: {
    label: 'Freeship từ (VNĐ)',
    description: 'Giá trị đơn hàng tối thiểu để miễn phí vận chuyển. 0 = luôn freeship.',
    type: 'number',
    schema: z.number().min(0),
    group: 'Giao hàng',
    default: 0,
  } satisfies ConfigMeta<number>,

  delivery_note: {
    label: 'Ghi chú giao hàng',
    description: 'Hiển thị ở trang checkout. Ví dụ: thời gian giao, lưu ý đặt hàng.',
    type: 'text',
    schema: z.string().max(500),
    group: 'Giao hàng',
    default: 'Giao hàng trong ngày với đơn đặt trước 15:00.',
  } satisfies ConfigMeta<string>,

  // ── Nhóm: Sản phẩm & Giá ──────────────────────────────────────────────────
  price_per_unit: {
    label: 'Giá mỗi hộp (VNĐ)',
    description: 'Giá bán lẻ 1 hộp sữa chua. Thay đổi có hiệu lực ngay với đơn mới.',
    type: 'number',
    schema: z.number().min(1000).max(1000000),
    group: 'Sản phẩm & Giá',
    dangerous: true,
    default: 35000,
  } satisfies ConfigMeta<number>,

  min_order_qty: {
    label: 'Số lượng đặt tối thiểu',
    description: 'Số hộp ít nhất mỗi đơn hàng.',
    type: 'number',
    schema: z.number().min(1).max(100),
    group: 'Sản phẩm & Giá',
    default: 1,
  } satisfies ConfigMeta<number>,

  max_order_qty: {
    label: 'Số lượng đặt tối đa',
    description: 'Số hộp nhiều nhất mỗi đơn hàng. 0 = không giới hạn.',
    type: 'number',
    schema: z.number().min(0).max(9999),
    group: 'Sản phẩm & Giá',
    default: 0,
  } satisfies ConfigMeta<number>,

  // ── Nhóm: Thanh toán ──────────────────────────────────────────────────────
  bank_info: {
    label: 'Thông tin ngân hàng',
    description: 'Tài khoản nhận tiền. Thay đổi có hiệu lực ngay trên trang thanh toán.',
    type: 'json_object',
    schema: z.object({
      bankBin: z.string().min(6).max(10),
      accountNumber: z.string().min(6).max(20),
      accountName: z.string().min(1).max(100),
      bankName: z.string().min(1).max(100),
    }),
    group: 'Thanh toán',
    dangerous: true,
    default: {
      bankBin: '970415',
      accountNumber: '',
      accountName: '',
      bankName: 'Vietinbank',
    },
  } satisfies ConfigMeta,

  // ── Nhóm: Vận hành shop ───────────────────────────────────────────────────
  shop_open: {
    label: 'Shop đang mở / đóng',
    description: 'Tắt để tạm dừng nhận đơn toàn bộ (ví dụ: hết hàng, nghỉ lễ).',
    type: 'boolean',
    schema: z.boolean(),
    group: 'Vận hành',
    dangerous: true,
    default: true,
  } satisfies ConfigMeta<boolean>,

  shop_closed_message: {
    label: 'Thông báo khi đóng cửa',
    description: 'Hiển thị cho khách khi shop_open = false.',
    type: 'text',
    schema: z.string().max(300),
    group: 'Vận hành',
    default: 'Shop tạm nghỉ, sẽ mở lại sớm. Cảm ơn bạn đã ủng hộ! 🙏',
  } satisfies ConfigMeta<string>,

  open_hours: {
    label: 'Giờ nhận đơn',
    description: 'Thứ 2–CN. Định dạng "HH:MM-HH:MM". Để trống = cả ngày.',
    type: 'json_object',
    schema: OpenHoursSchema,
    group: 'Vận hành',
    default: {
      mon: '07:00-21:00', tue: '07:00-21:00', wed: '07:00-21:00',
      thu: '07:00-21:00', fri: '07:00-21:00', sat: '07:00-21:00',
      sun: '08:00-20:00',
    },
  } satisfies ConfigMeta<z.infer<typeof OpenHoursSchema>>,

  order_auto_cancel_minutes: {
    label: 'Tự hủy đơn chưa thanh toán sau (phút)',
    description: 'Đơn pending quá thời gian này sẽ tự động hủy. 0 = không tự hủy.',
    type: 'number',
    schema: z.number().min(0).max(1440),
    group: 'Vận hành',
    default: 30,
  } satisfies ConfigMeta<number>,

  // ── Nhóm: Thông tin shop ──────────────────────────────────────────────────
  shop_name: {
    label: 'Tên shop',
    type: 'text',
    schema: z.string().min(1).max(100),
    group: 'Thông tin shop',
    default: 'Sữa Chua Antigravity',
  } satisfies ConfigMeta<string>,

  shop_phone: {
    label: 'Số điện thoại shop',
    description: 'Hiển thị cho khách liên hệ.',
    type: 'text',
    schema: z.string().max(20),
    group: 'Thông tin shop',
    default: '',
  } satisfies ConfigMeta<string>,

  shop_logo_url: {
    label: 'Logo shop (URL)',
    description: 'URL ảnh logo. Upload lên Supabase Storage rồi paste URL vào đây.',
    type: 'text',
    schema: z.string().url().or(z.literal('')),
    group: 'Thông tin shop',
    default: '',
  } satisfies ConfigMeta<string>,

  shop_tagline: {
    label: 'Slogan / Tagline',
    description: 'Hiển thị dưới tên shop ở trang chủ.',
    type: 'text',
    schema: z.string().max(150),
    group: 'Thông tin shop',
    default: 'Sữa chua ngon, giao tận nhà',
  } satisfies ConfigMeta<string>,

  homepage_banner: {
    label: 'Banner thông báo trang chủ',
    description: 'Dải thông báo nổi bật đầu trang. Để trống = ẩn banner.',
    type: 'json_object',
    schema: z.object({
      text: z.string().max(200),
      color: z.enum(['blue', 'green', 'yellow', 'red']).default('green'),
      isActive: z.boolean(),
    }),
    group: 'Thông tin shop',
    default: {
      text: '🎉 Freeship nội thành HCM cho đơn từ 10 hộp!',
      color: 'green',
      isActive: false,
    },
  } satisfies ConfigMeta,

  // ── Nhóm: Thông báo ───────────────────────────────────────────────────────
  zalo_zns_enabled: {
    label: 'Bật thông báo Zalo ZNS',
    description: 'Gửi ZNS cho chủ shop khi có đơn mới, đơn được thanh toán.',
    type: 'boolean',
    schema: z.boolean(),
    group: 'Thông báo',
    default: false,
  } satisfies ConfigMeta<boolean>,

  zalo_zns_config: {
    label: 'Cấu hình Zalo ZNS',
    description: 'Lấy tại: OA Zalo → Công cụ → ZNS → Tạo template.',
    type: 'json_object',
    schema: z.object({
      accessToken: z.string(),
      oaId: z.string(),
      phoneOwner: z.string(),
      templateNewOrder: z.string(),
      templateOrderPaid: z.string(),
    }),
    group: 'Thông báo',
    default: {
      accessToken: '',
      oaId: '',
      phoneOwner: '',
      templateNewOrder: '',
      templateOrderPaid: '',
    },
  } satisfies ConfigMeta,

  email_enabled: {
    label: 'Bật thông báo Email',
    description: 'Gửi email cho chủ shop và/hoặc khách hàng khi có đơn.',
    type: 'boolean',
    schema: z.boolean(),
    group: 'Thông báo',
    default: false,
  } satisfies ConfigMeta<boolean>,

  email_config: {
    label: 'Cấu hình Email (Resend)',
    description: 'Dùng Resend.com — miễn phí 3000 email/tháng. Lấy API key tại resend.com.',
    type: 'json_object',
    schema: z.object({
      apiKey: z.string(),
      fromEmail: z.string().email(),
      ownerEmail: z.string().email(),
      notifyOwner: z.boolean(),
      notifyCustomer: z.boolean(),
    }),
    group: 'Thông báo',
    default: {
      apiKey: '',
      fromEmail: '',
      ownerEmail: '',
      notifyOwner: true,
      notifyCustomer: false,
    },
  } satisfies ConfigMeta,

} as const

export type ConfigKey = keyof typeof CONFIG_REGISTRY
```

---

### 17.2 Config Service

```typescript
// /src/lib/config.ts
import { db } from '@/db'
import { appConfig } from '@/db/schema'
import { eq, inArray } from 'drizzle-orm'
import { CONFIG_REGISTRY, type ConfigKey } from '@/config/registry'

export async function getConfig<K extends ConfigKey>(
  key: K
): Promise<typeof CONFIG_REGISTRY[K]['default']> {
  try {
    const row = await db
      .select()
      .from(appConfig)
      .where(eq(appConfig.key, key))
      .limit(1)
    if (!row[0]) return CONFIG_REGISTRY[key].default as any
    return JSON.parse(row[0].value)
  } catch {
    return CONFIG_REGISTRY[key].default as any
  }
}

export async function setConfig<K extends ConfigKey>(
  key: K,
  value: typeof CONFIG_REGISTRY[K]['default'],
  updatedBy?: string
): Promise<{ success: boolean; error?: string }> {
  const meta = CONFIG_REGISTRY[key]
  const result = meta.schema.safeParse(value)
  if (!result.success) return { success: false, error: result.error.message }

  await db
    .insert(appConfig)
    .values({ key, value: JSON.stringify(value), updatedAt: new Date(), updatedBy })
    .onConflictDoUpdate({
      target: appConfig.key,
      set: { value: JSON.stringify(value), updatedAt: new Date(), updatedBy },
    })

  return { success: true }
}

export async function getConfigs<K extends ConfigKey>(
  keys: K[]
): Promise<{ [key in K]: typeof CONFIG_REGISTRY[key]['default'] }> {
  const rows = await db
    .select()
    .from(appConfig)
    .where(keys.length === 1 ? eq(appConfig.key, keys[0]) : inArray(appConfig.key, keys as string[]))

  const result = {} as any
  for (const key of keys) {
    const row = rows.find(r => r.key === key)
    result[key] = row ? JSON.parse(row.value) : CONFIG_REGISTRY[key].default
  }
  return result
}
```

---

### 17.3 API Routes — Admin đọc/ghi config

```typescript
// /src/app/api/admin/config/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { getConfig, setConfig } from '@/lib/config'
import { CONFIG_REGISTRY, type ConfigKey } from '@/config/registry'
import { verifyAdminSession } from '@/lib/auth'

export async function GET(req: NextRequest) {
  if (!await verifyAdminSession(req)) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }
  const key = req.nextUrl.searchParams.get('key') as ConfigKey | null
  if (key) {
    if (!(key in CONFIG_REGISTRY)) return NextResponse.json({ error: 'Unknown config key' }, { status: 400 })
    const value = await getConfig(key)
    return NextResponse.json({ key, value, meta: CONFIG_REGISTRY[key] })
  }
  const allKeys = Object.keys(CONFIG_REGISTRY) as ConfigKey[]
  const configs = await Promise.all(
    allKeys.map(async k => ({ key: k, value: await getConfig(k), meta: CONFIG_REGISTRY[k] }))
  )
  return NextResponse.json(configs)
}

export async function POST(req: NextRequest) {
  if (!await verifyAdminSession(req)) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }
  const { key, value } = await req.json()
  if (!(key in CONFIG_REGISTRY)) return NextResponse.json({ error: 'Unknown config key' }, { status: 400 })
  const result = await setConfig(key as ConfigKey, value, 'admin')
  if (!result.success) return NextResponse.json({ error: result.error }, { status: 422 })
  return NextResponse.json({ success: true })
}
```

---

### 17.4 Dùng config trong checkout

```typescript
// /src/app/checkout/page.tsx (Server Component)
import { getConfigs } from '@/lib/config'
import { CheckoutForm } from '@/components/CheckoutForm'

export default async function CheckoutPage() {
  const config = await getConfigs([
    'delivery_zones', 'price_per_unit', 'min_order_qty',
    'max_order_qty', 'shop_open', 'shop_closed_message', 'delivery_note',
  ])

  if (!config.shop_open) {
    return (
      <div className="text-center py-20">
        <p className="text-xl">😴 {config.shop_closed_message}</p>
      </div>
    )
  }

  const activeZones = config.delivery_zones.filter(z => z.isActive)

  return (
    <CheckoutForm
      zones={activeZones}
      pricePerUnit={config.price_per_unit}
      minQty={config.min_order_qty}
      maxQty={config.max_order_qty || 999}
      deliveryNote={config.delivery_note}
    />
  )
}
```

---

### 17.5 Khi muốn thêm config mới — Chỉ 1 bước

```
Ví dụ: Thêm config "Phí giao hàng"

Mở /src/config/registry.ts → thêm vào CONFIG_REGISTRY:

  delivery_fee: {
    label: 'Phí giao hàng (VNĐ)',
    description: '0 = miễn phí giao hàng',
    type: 'number',
    schema: z.number().min(0),
    group: 'Giao hàng',
    default: 0,
  } satisfies ConfigMeta<number>,

→ Xong. Admin thấy ngay trong UI. Không cần migration. Không cần deploy lại.
```

---

## 18. QUẢN LÝ SẢN PHẨM ĐỘNG — Admin tự thêm/sửa/xóa sản phẩm

### 18.1 Supabase Storage — Upload ảnh sản phẩm

```typescript
// /src/lib/storage.ts
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
)

export async function uploadProductImage(
  file: File,
  productId: string
): Promise<{ url: string | null; error: string | null }> {
  const ext = file.name.split('.').pop()
  const path = `products/${productId}.${ext}`

  const { error } = await supabase.storage
    .from('product-images')   // Tạo bucket này: Supabase Dashboard → Storage → New bucket (Public: ✅)
    .upload(path, file, { upsert: true })

  if (error) return { url: null, error: error.message }

  const { data } = supabase.storage.from('product-images').getPublicUrl(path)
  return { url: data.publicUrl, error: null }
}

export async function deleteProductImage(productId: string) {
  await supabase.storage
    .from('product-images')
    .remove([`products/${productId}.jpg`, `products/${productId}.png`, `products/${productId}.webp`])
}
```

### 18.2 API Routes sản phẩm

```typescript
// /src/app/api/admin/products/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { db } from '@/db'
import { products } from '@/db/schema'
import { eq } from 'drizzle-orm'
import { verifyAdminSession } from '@/lib/auth'
import { nanoid } from 'nanoid'

export async function GET(req: NextRequest) {
  if (!await verifyAdminSession(req)) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  const all = await db.select().from(products).orderBy(products.sortOrder)
  return NextResponse.json(all)
}

export async function POST(req: NextRequest) {
  if (!await verifyAdminSession(req)) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  const body = await req.json()
  const id = nanoid(10)
  const product = await db.insert(products).values({ id, ...body }).returning()
  return NextResponse.json(product[0])
}

export async function PATCH(req: NextRequest) {
  if (!await verifyAdminSession(req)) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  const { id, ...updates } = await req.json()
  await db.update(products).set({ ...updates, updatedAt: new Date() }).where(eq(products.id, id))
  return NextResponse.json({ success: true })
}

export async function DELETE(req: NextRequest) {
  if (!await verifyAdminSession(req)) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  const { id } = await req.json()
  await db.delete(products).where(eq(products.id, id))
  return NextResponse.json({ success: true })
}
```

---

## 19. MODULE THÔNG BÁO ĐƠN HÀNG — Zalo ZNS & Email

> **Thiết kế:** Module-based — bật/tắt từng kênh độc lập qua `app_config`.
> Admin tự cấu hình token/template mà không cần sửa code.

### 19.1 Notification Service

```typescript
// /src/lib/notifications.ts
import { getConfigs } from '@/lib/config'
import type { Order } from '@/db/schema'

export async function notifyOrderPaid(order: Order) {
  const config = await getConfigs([
    'zalo_zns_enabled', 'zalo_zns_config',
    'email_enabled', 'email_config',
  ])
  await Promise.allSettled([
    config.zalo_zns_enabled && sendZaloZns(order, config.zalo_zns_config, 'paid'),
    config.email_enabled    && sendEmail(order, config.email_config, 'paid'),
  ])
}

export async function notifyNewOrder(order: Order) {
  const config = await getConfigs([
    'zalo_zns_enabled', 'zalo_zns_config',
    'email_enabled', 'email_config',
  ])
  await Promise.allSettled([
    config.zalo_zns_enabled && sendZaloZns(order, config.zalo_zns_config, 'new'),
    config.email_enabled    && sendEmail(order, config.email_config, 'new'),
  ])
}

async function sendZaloZns(
  order: Order,
  cfg: { accessToken: string; oaId: string; phoneOwner: string; templateNewOrder: string; templateOrderPaid: string },
  event: 'new' | 'paid'
) {
  if (!cfg.accessToken || !cfg.phoneOwner) return
  const templateId = event === 'paid' ? cfg.templateOrderPaid : cfg.templateNewOrder
  if (!templateId) return

  const templateData = {
    order_id: order.id,
    customer_name: order.customerName,
    customer_phone: order.customerPhone,
    address: `${order.customerStreet}, ${order.customerWard}, ${order.customerDistrict}`,
    qty: String(order.qty),
    total_price: order.totalPrice.toLocaleString('vi-VN') + 'đ',
    status: event === 'paid' ? 'Đã thanh toán ✅' : 'Đơn mới 🛍️',
  }

  try {
    const res = await fetch('https://business.openapi.zalo.me/message/template', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'access_token': cfg.accessToken },
      body: JSON.stringify({
        phone: cfg.phoneOwner,
        template_id: templateId,
        template_data: templateData,
        tracking_id: order.id,
      }),
    })
    const data = await res.json()
    if (data.error !== 0) console.error('[Zalo ZNS] Error:', data.message)
  } catch (err) {
    console.error('[Zalo ZNS] Network error:', err)
  }
}

async function sendEmail(
  order: Order,
  cfg: { apiKey: string; fromEmail: string; ownerEmail: string; notifyOwner: boolean; notifyCustomer: boolean },
  event: 'new' | 'paid'
) {
  if (!cfg.apiKey || !cfg.ownerEmail || !cfg.notifyOwner) return

  try {
    const res = await fetch('https://api.resend.com/emails', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${cfg.apiKey}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        from: cfg.fromEmail || 'onboarding@resend.dev',
        to: cfg.ownerEmail,
        subject: event === 'paid'
          ? `✅ Đơn #${order.id} đã thanh toán — ${order.totalPrice.toLocaleString('vi-VN')}đ`
          : `🛍️ Đơn mới #${order.id} từ ${order.customerName}`,
        html: `
          <div style="font-family: sans-serif; max-width: 500px; margin: 0 auto; padding: 24px;">
            <h2>${event === 'paid' ? '✅ Đã thanh toán' : '🛍️ Đơn mới'}</h2>
            <table style="width:100%; border-collapse: collapse;">
              <tr><td style="padding:8px 0; color:#666;">Mã đơn</td><td style="font-weight:bold;">#${order.id}</td></tr>
              <tr><td style="padding:8px 0; color:#666;">Khách hàng</td><td>${order.customerName}</td></tr>
              <tr><td style="padding:8px 0; color:#666;">SĐT</td><td>${order.customerPhone}</td></tr>
              <tr><td style="padding:8px 0; color:#666;">Địa chỉ</td><td>${order.customerStreet}, ${order.customerWard}, ${order.customerDistrict}</td></tr>
              <tr><td style="padding:8px 0; color:#666;">Số lượng</td><td>${order.qty} hộp</td></tr>
              <tr><td style="padding:8px 0; color:#666;">Tổng tiền</td><td style="font-weight:bold; color:#16a34a;">${order.totalPrice.toLocaleString('vi-VN')}đ</td></tr>
            </table>
            <p style="color:#999; font-size:12px; margin-top:24px;">Antigravity Shop · ${new Date().toLocaleString('vi-VN')}</p>
          </div>
        `,
      }),
    })
    if (!res.ok) console.error('[Email] Resend error:', await res.text())
  } catch (err) {
    console.error('[Email] Network error:', err)
  }
}
```

### 19.2 Tích hợp vào SePay Webhook và Orders API

```typescript
// /src/app/api/sepay-webhook/route.ts — Thêm sau khi update status = 'paid'
import { notifyOrderPaid } from '@/lib/notifications'
// ... (code verify webhook) ...
await notifyOrderPaid(order)

// /src/app/api/orders/route.ts — Thêm sau khi tạo đơn thành công
import { notifyNewOrder } from '@/lib/notifications'
await notifyNewOrder(newOrder)
```

### 19.3 Hướng dẫn setup Zalo ZNS — Từng bước cho người không kỹ thuật

> **Thời gian cần:** ~30–45 phút lần đầu.
> **Yêu cầu:** Có tài khoản Zalo cá nhân, có số điện thoại đăng ký doanh nghiệp (hoặc cá nhân cũng được).
> **Kết quả:** Mỗi khi có đơn mới / đơn được thanh toán → Zalo nhắn tin vào điện thoại bạn ngay lập tức.

---

#### BƯỚC 1 — Tạo Zalo Official Account (OA)

```
1. Truy cập: https://oa.zalo.me/create
2. Chọn loại tài khoản: "Doanh nghiệp" hoặc "Cá nhân kinh doanh"
   → Chọn "Cá nhân kinh doanh" nếu bạn chưa có giấy phép doanh nghiệp
3. Điền thông tin:
   - Tên OA: "Sữa Chua Antigravity" (hoặc tên shop của bạn)
   - Lĩnh vực: Thực phẩm & Đồ uống
   - Số điện thoại: SĐT cá nhân của bạn
4. Upload ảnh đại diện (logo shop hoặc ảnh sản phẩm)
5. Chờ duyệt: Thường 1–3 ngày làm việc

⚠️ QUAN TRỌNG: Sau khi tạo OA, Zalo sẽ gửi OA ID vào email đăng ký.
   OA ID trông như thế này: 579745307087032294
   Lưu lại ngay — cần dùng ở Bước 4.
```

---

#### BƯỚC 2 — Lấy Access Token (để app gọi được API Zalo)

```
1. Truy cập: https://developers.zalo.me
2. Đăng nhập bằng tài khoản Zalo cá nhân của bạn
3. Chọn "Tạo ứng dụng mới" (My Apps → Create App)
4. Điền:
   - Tên app: "Antigravity Notifications"
   - Loại: Chọn "Official Account" 
5. Sau khi tạo, vào app → "Cài đặt" → copy 2 thứ:
   - App ID  (ví dụ: 3927463518)  ← đây KHÔNG phải OA ID
   - Secret Key (ví dụ: abcdef1234567890abcdef)

6. Liên kết app với OA của bạn:
   App → "Official Account" → "Liên kết OA" → Chọn OA vừa tạo ở Bước 1

7. Lấy Access Token:
   - Vào: https://developers.zalo.me/tools/explorer
   - Chọn app vừa tạo
   - Click "Get Access Token" → Copy token

   Token trông như thế này:
   V1mJ7zBdF2K8....(chuỗi dài ~200 ký tự)

⚠️ Access Token hết hạn sau 90 ngày.
   Ghi chú vào lịch: "Refresh Zalo Token" vào ngày bạn tạo + 85 ngày.
   Xem Bước 5 để biết cách refresh.
```

---

#### BƯỚC 3 — Tạo ZNS Template (mẫu tin nhắn)

ZNS cần template được Zalo duyệt trước. Bạn cần tạo **2 template**: một cho "đơn mới" và một cho "đơn đã thanh toán".

```
1. Truy cập: https://business.zalo.me
2. Đăng nhập → chọn OA của bạn
3. Vào: Công cụ → ZNS → Quản lý Template → Tạo Template
```

**Template 1: Đơn hàng mới** (`templateNewOrder`)

```
Tên template:  Thông báo đơn hàng mới
Loại:          Thông báo giao dịch   ← PHẢI chọn đúng loại này
Nội dung mẫu:

🛍️ ĐƠN HÀNG MỚI

Mã đơn:     {{order_id}}
Khách:      {{customer_name}}
SĐT:        {{customer_phone}}
Địa chỉ:    {{address}}
Số lượng:   {{qty}} hộp
Tổng tiền:  {{total_price}}
Trạng thái: {{status}}

Vào Admin để xem chi tiết.

Danh sách params cần khai báo khi tạo template:
  - order_id       (text)
  - customer_name  (text)
  - customer_phone (text)
  - address        (text)
  - qty            (text)
  - total_price    (text)
  - status         (text)
```

**Template 2: Đơn đã thanh toán** (`templateOrderPaid`)

```
Tên template:  Xác nhận thanh toán đơn hàng
Loại:          Thông báo giao dịch
Nội dung mẫu:

✅ ĐÃ THANH TOÁN

Mã đơn:     {{order_id}}
Khách:      {{customer_name}}
SĐT:        {{customer_phone}}
Địa chỉ:    {{address}}
Số lượng:   {{qty}} hộp
Tổng tiền:  {{total_price}}
Trạng thái: {{status}}

Chuẩn bị hàng để giao nhé! 🚀

Params: (giống Template 1)
```

```
4. Submit để Zalo duyệt
5. Chờ duyệt: Thường 30 phút – 2 ngày làm việc
6. Sau khi duyệt, vào template → copy Template ID

   Template ID trông như thế này: 246584
   → Bạn sẽ có 2 Template ID: 1 cho "đơn mới", 1 cho "đã thanh toán"
```

> **Nếu Zalo từ chối template:** Thường do nội dung không đúng loại "Thông báo giao dịch".
> Xóa các ký tự emoji trong nội dung, submit lại. Zalo ZNS nghiêm ngặt hơn tin nhắn thường.

---

#### BƯỚC 4 — Điền thông tin vào Admin

```
Mở trình duyệt → vào trang Admin của shop → Cài đặt → Thông báo → Zalo ZNS

Điền đầy đủ các ô sau:

┌─────────────────────────────────────────────────────────────────┐
│ Access Token   │ Dán chuỗi token dài từ Bước 2               │
│ OA ID          │ Số ID của Official Account (từ Bước 1)      │
│ SĐT nhận tin   │ Số điện thoại BẠN muốn nhận thông báo       │
│                │ (không nhất thiết phải là SĐT OA)           │
│ Template ID    │ ID template "Đơn mới" (từ Bước 3)           │
│  — Đơn mới     │ Ví dụ: 246584                               │
│ Template ID    │ ID template "Đã thanh toán" (từ Bước 3)     │
│  — Thanh toán  │ Ví dụ: 246591                               │
└─────────────────────────────────────────────────────────────────┘

→ Nhấn Lưu
→ Bật toggle "Bật thông báo Zalo ZNS"
```

---

#### BƯỚC 5 — Test thử trước khi dùng thật

```
Cách test nhanh nhất (không cần đặt đơn thật):

1. Vào Drizzle Studio: npm run db:studio
2. Tìm bảng "orders" → Insert 1 row test với status = 'pending'
3. Dùng Postman hoặc curl gọi thẳng webhook test:

curl -X POST https://your-site.vercel.app/api/sepay-webhook \
  -H "Content-Type: application/json" \
  -d '{
    "id": 123,
    "gateway": "Vietinbank",
    "transactionDate": "2024-01-15 10:30:00",
    "content": "DH test-order-id",
    "transferAmount": 350000,
    "referenceCode": "FT24015123456"
  }'

→ Nếu Zalo nhắn tin vào điện thoại = thành công ✅
→ Nếu không nhận được: Xem Bước 6 (xử lý lỗi)
```

---

#### BƯỚC 6 — Xử lý lỗi thường gặp

```
LỖI: Không nhận được tin Zalo dù đã bật

Kiểm tra lần lượt:
  □ Access Token còn hạn chưa? (hết hạn sau 90 ngày)
     → Vào developers.zalo.me → Explorer → Get Access Token → update lại trong Admin
  □ SĐT nhận tin có đang theo dõi OA không?
     → Mở Zalo → Tìm tên OA của bạn → Nhấn "Quan tâm" (Follow)
     → ZNS CHỈ gửi được cho số điện thoại đã Follow OA
  □ Template đã được duyệt chưa?
     → business.zalo.me → ZNS → Template → Xem cột "Trạng thái"
  □ Xem log lỗi trong Vercel:
     → vercel.com → Project → Functions → xem log của /api/sepay-webhook
     → Tìm dòng "[Zalo ZNS] Error:" hoặc "[Zalo ZNS] Network error:"

LỖI: "Invalid access token"
  → Token đã hết hạn hoặc copy thiếu ký tự
  → Lấy lại token mới tại developers.zalo.me → Tools → Explorer

LỖI: "Template not found" hoặc "Invalid template"
  → Template ID sai hoặc template chưa được duyệt
  → Kiểm tra lại Template ID tại business.zalo.me → ZNS → Template

LỖI: "Quota exceeded"
  → Tài khoản ZNS miễn phí có giới hạn ~100 tin/ngày
  → Nếu shop > 100 đơn/ngày: mua thêm quota tại business.zalo.me → ZNS → Nạp tiền

LỖI: Token hết hạn định kỳ (sau 90 ngày)
  → developers.zalo.me → Tools → Explorer → Get Access Token
  → Copy token mới → Admin → Cài đặt → Thông báo → Zalo ZNS → Cập nhật Access Token → Lưu
```

---

#### BƯỚC 7 — Refresh Token khi sắp hết hạn (làm mỗi 3 tháng)

```
Token ZNS hết hạn sau 90 ngày — nếu không refresh, thông báo ngừng hoạt động
nhưng app vẫn chạy bình thường (không crash).

Quy trình refresh (mỗi quý):
  1. Vào: https://developers.zalo.me/tools/explorer
  2. Chọn app "Antigravity Notifications"
  3. Click "Get Access Token" → Copy token mới
  4. Vào Admin shop → Cài đặt → Thông báo → Zalo ZNS
  5. Xóa token cũ → paste token mới → Lưu

Đặt nhắc nhở lịch: Thêm sự kiện lặp lại mỗi 85 ngày với nội dung
"Refresh Zalo ZNS Token — vào developers.zalo.me"
```

---

#### Tóm tắt — Những thứ cần lưu lại sau khi setup

```
Lưu vào nơi an toàn (ghi chú điện thoại, Google Keep riêng tư):

✅ OA ID:               ___________________________  (từ oa.zalo.me)
✅ App ID:              ___________________________  (từ developers.zalo.me)
✅ Access Token:        ___________________________  (hết hạn: __ / __ / ____)
✅ Template ID đơn mới: ___________________________
✅ Template ID thanh toán: ________________________
✅ SĐT nhận thông báo:  ___________________________

Ngày tạo token: __ / __ / ____  →  Refresh trước: __ / __ / ____  (cộng thêm 85 ngày)
```

---

**Email (Resend):**
```
1. Đăng ký: resend.com (miễn phí 3000 email/tháng)
2. API Keys → Create API Key → Copy key
3. (Tuỳ chọn) Thêm domain để gửi từ email riêng thay vì @resend.dev
4. Admin → Cài đặt → Thông báo → Email → Điền API key + email nhận → Bật toggle
```

### 19.4 Mở rộng thêm kênh thông báo

```typescript
// Thêm Telegram Bot — chỉ cần:
// 1. Thêm 2 key vào CONFIG_REGISTRY: telegram_enabled + telegram_config
// 2. Viết function sendTelegram() trong notifications.ts
// 3. Thêm vào Promise.allSettled() trong notifyOrderPaid/notifyNewOrder
// Tương tự cho: SMS (eSMS / VIETGUYS), Push notification (Firebase), v.v.
```

---

## 20. ADMIN UI — CÁC COMPONENT CHÍNH

### `ConfigField` — Tự động render đúng UI theo type

```tsx
// /src/components/admin/ConfigField.tsx
'use client'
import { useState } from 'react'
import type { ConfigMeta } from '@/config/registry'

interface Props {
  configKey: string
  meta: ConfigMeta
  value: unknown
  onSave: (value: unknown) => void
  saving: boolean
  saved: boolean
}

export function ConfigField({ configKey, meta, value, onSave, saving, saved }: Props) {
  const [local, setLocal] = useState(value)
  const isDirty = JSON.stringify(local) !== JSON.stringify(value)

  return (
    <div className="space-y-1">
      <div className="flex items-center gap-2">
        <label className="font-medium text-sm">{meta.label}</label>
        {meta.dangerous && (
          <span className="text-xs bg-yellow-100 text-yellow-800 px-2 py-0.5 rounded">⚠️ Ảnh hưởng ngay</span>
        )}
      </div>
      {meta.description && <p className="text-xs text-gray-500">{meta.description}</p>}

      {meta.type === 'boolean' && (
        <button
          onClick={() => { setLocal(!local); onSave(!local) }}
          className={`px-4 py-2 rounded text-sm font-medium ${local ? 'bg-green-500 text-white' : 'bg-gray-200 text-gray-700'}`}
        >
          {local ? '✅ Đang bật' : '⏸️ Đang tắt'}
        </button>
      )}

      {meta.type === 'number' && (
        <div className="flex gap-2">
          <input type="number" value={local as number}
            onChange={e => setLocal(Number(e.target.value))}
            className="border rounded px-3 py-2 w-40 text-sm" />
          {isDirty && (
            <button onClick={() => onSave(local)} disabled={saving}
              className="bg-blue-500 text-white px-4 py-2 rounded text-sm disabled:opacity-50">
              {saving ? 'Đang lưu...' : 'Lưu'}
            </button>
          )}
        </div>
      )}

      {meta.type === 'text' && (
        <div className="flex gap-2">
          <input type="text" value={local as string}
            onChange={e => setLocal(e.target.value)}
            className="border rounded px-3 py-2 flex-1 text-sm" />
          {isDirty && (
            <button onClick={() => onSave(local)} disabled={saving}
              className="bg-blue-500 text-white px-4 py-2 rounded text-sm disabled:opacity-50">
              {saving ? 'Đang lưu...' : 'Lưu'}
            </button>
          )}
        </div>
      )}

      {saved && <p className="text-xs text-green-600">✅ Đã lưu</p>}
    </div>
  )
}
```

### `DeliveryZonesEditor` — Quản lý phường/xã

```tsx
// /src/components/admin/DeliveryZonesEditor.tsx
'use client'
import { useState } from 'react'

interface Zone { district: string; ward: string; isActive: boolean; sortOrder: number }

interface Props {
  value: Zone[]
  onChange: (zones: Zone[]) => void
  saving: boolean
  saved: boolean
}

export function DeliveryZonesEditor({ value, onChange, saving, saved }: Props) {
  const [zones, setZones] = useState<Zone[]>(value)
  const [newDistrict, setNewDistrict] = useState('')
  const [newWard, setNewWard] = useState('')
  const [search, setSearch] = useState('')
  const [isDirty, setIsDirty] = useState(false)

  const update = (updated: Zone[]) => { setZones(updated); setIsDirty(true) }

  const toggleZone = (idx: number) => update(zones.map((z, i) => i === idx ? { ...z, isActive: !z.isActive } : z))
  const removeZone = (idx: number) => update(zones.filter((_, i) => i !== idx))

  const addZone = () => {
    if (!newDistrict.trim() || !newWard.trim()) return
    if (zones.some(z => z.district === newDistrict.trim() && z.ward === newWard.trim())) {
      return alert('Phường/xã này đã có trong danh sách!')
    }
    update([...zones, { district: newDistrict.trim(), ward: newWard.trim(), isActive: true, sortOrder: zones.length }])
    setNewDistrict(''); setNewWard('')
  }

  const filtered = zones.filter(z =>
    z.district.toLowerCase().includes(search.toLowerCase()) ||
    z.ward.toLowerCase().includes(search.toLowerCase())
  )

  return (
    <div className="space-y-3">
      <div className="flex items-center justify-between">
        <div>
          <label className="font-medium text-sm">Khu vực giao hàng</label>
          <p className="text-xs text-gray-500 mt-0.5">
            {zones.filter(z => z.isActive).length}/{zones.length} khu vực đang mở
          </p>
        </div>
        {isDirty && (
          <button onClick={() => { onChange(zones); setIsDirty(false) }} disabled={saving}
            className="bg-blue-500 text-white px-4 py-2 rounded text-sm disabled:opacity-50">
            {saving ? 'Đang lưu...' : '💾 Lưu thay đổi'}
          </button>
        )}
        {saved && !isDirty && <span className="text-xs text-green-600">✅ Đã lưu</span>}
      </div>

      <input type="text" placeholder="Tìm phường, quận..." value={search}
        onChange={e => setSearch(e.target.value)}
        className="border rounded px-3 py-2 w-full text-sm" />

      <div className="border rounded divide-y max-h-80 overflow-y-auto">
        {filtered.map((zone) => (
          <div key={`${zone.district}-${zone.ward}`}
            className={`flex items-center justify-between px-3 py-2 text-sm ${!zone.isActive ? 'bg-gray-50 opacity-60' : ''}`}>
            <div>
              <span className="font-medium">{zone.ward}</span>
              <span className="text-gray-400 ml-2 text-xs">{zone.district}</span>
            </div>
            <div className="flex gap-2">
              <button onClick={() => toggleZone(zones.indexOf(zone))}
                className={`text-xs px-2 py-1 rounded ${zone.isActive ? 'bg-green-100 text-green-700' : 'bg-gray-200 text-gray-500'}`}>
                {zone.isActive ? 'Đang mở' : 'Tắt'}
              </button>
              <button onClick={() => removeZone(zones.indexOf(zone))}
                className="text-xs px-2 py-1 rounded bg-red-50 text-red-500">Xóa</button>
            </div>
          </div>
        ))}
      </div>

      <div className="flex gap-2 pt-1">
        <input type="text" placeholder="Quận/Huyện" value={newDistrict}
          onChange={e => setNewDistrict(e.target.value)}
          className="border rounded px-3 py-2 text-sm flex-1" />
        <input type="text" placeholder="Phường/Xã" value={newWard}
          onChange={e => setNewWard(e.target.value)}
          className="border rounded px-3 py-2 text-sm flex-1"
          onKeyDown={e => e.key === 'Enter' && addZone()} />
        <button onClick={addZone} disabled={!newDistrict.trim() || !newWard.trim()}
          className="bg-green-500 text-white px-4 py-2 rounded text-sm disabled:opacity-40">
          + Thêm
        </button>
      </div>
    </div>
  )
}
```

---

## 21. BẢNG TỔNG HỢP — NHỮNG GÌ ADMIN CÓ THỂ TỰ CẬP NHẬT KHÔNG CẦN DEV

| Hạng mục | Cơ chế | Trạng thái |
|---|---|---|
| Danh sách phường/xã giao hàng | `app_config` → `delivery_zones` | ✅ |
| Giá bán mỗi hộp | `app_config` → `price_per_unit` | ✅ |
| Số lượng đặt tối thiểu/tối đa | `app_config` → `min/max_order_qty` | ✅ |
| Bật/tắt shop | `app_config` → `shop_open` | ✅ |
| Thông báo khi đóng cửa | `app_config` → `shop_closed_message` | ✅ |
| Giờ nhận đơn | `app_config` → `open_hours` | ✅ |
| Ghi chú giao hàng | `app_config` → `delivery_note` | ✅ |
| Tên & SĐT shop | `app_config` → `shop_name/phone` | ✅ |
| Logo & Slogan | `app_config` → `shop_logo_url/tagline` | ✅ |
| Banner trang chủ | `app_config` → `homepage_banner` | ✅ |
| Số tài khoản ngân hàng | `app_config` → `bank_info` | ✅ |
| Freeship từ bao nhiêu | `app_config` → `free_shipping_threshold` | ✅ |
| Tự hủy đơn chưa thanh toán | `app_config` → `order_auto_cancel_minutes` | ✅ |
| Sản phẩm (tên, giá, ảnh, mô tả) | Bảng `products` | ✅ |
| Bật/tắt Zalo ZNS | `app_config` → `zalo_zns_enabled/config` | ✅ |
| Bật/tắt Email | `app_config` → `email_enabled/config` | ✅ |

---

## 22. CHECKLIST ADMIN — IN RA DÁN TƯỜNG

```
📦 SẢN PHẨM
  □ Thêm sản phẩm mới (tên, giá, ảnh, mô tả)    → Admin → Sản phẩm
  □ Sửa giá / ẩn / hiện sản phẩm                → Admin → Sản phẩm
  □ Đổi ảnh sản phẩm                             → Admin → Sản phẩm → Sửa

💰 GIÁ & ĐƠN HÀNG
  □ Giá bán mỗi hộp                              → Cài đặt → Sản phẩm & Giá
  □ Số lượng tối thiểu/tối đa                    → Cài đặt → Sản phẩm & Giá
  □ Số tài khoản ngân hàng                       → Cài đặt → Thanh toán

🚚 GIAO HÀNG
  □ Thêm/bỏ khu vực giao hàng                    → Cài đặt → Giao hàng
  □ Tắt tạm khu vực (mưa, ngập)                  → Cài đặt → Giao hàng
  □ Freeship từ bao nhiêu tiền                    → Cài đặt → Giao hàng
  □ Ghi chú giao hàng                            → Cài đặt → Giao hàng

⏰ VẬN HÀNH
  □ Đóng/mở shop                                 → Cài đặt → Vận hành (toggle lớn)
  □ Thông báo khi đóng cửa                       → Cài đặt → Vận hành
  □ Giờ nhận đơn                                 → Cài đặt → Vận hành
  □ Tự hủy đơn chưa thanh toán                   → Cài đặt → Vận hành

📣 THÔNG BÁO & MARKETING
  □ Banner trang chủ                             → Cài đặt → Thông tin shop
  □ Bật/tắt Zalo ZNS                             → Cài đặt → Thông báo
  □ Bật/tắt Email                                → Cài đặt → Thông báo
  □ Slogan / Tagline                             → Cài đặt → Thông tin shop
  □ Logo shop                                    → Cài đặt → Thông tin shop
```

---

*Với cấu trúc này, toàn bộ database schema là code TypeScript trong git.
Antigravity đọc được, hiểu được, và tự động evolve cùng với tính năng mới.
Danh sách phường TP.HCM (102 đơn vị, hiệu lực 01/07/2025) đã được tích hợp sẵn.
Người dùng chỉ cần tin tưởng vào quy trình và chạy đúng 1 lệnh.*
