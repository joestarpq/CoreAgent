# Core AI Agent

Bộ khung dùng chung để triển khai một trợ lý AI cho từng doanh nghiệp. Core giữ cơ chế (phiên, phân quyền, kiểm soát dữ liệu), còn nghiệp vụ riêng của mỗi doanh nghiệp nằm trong cấu hình và Pack.

## Language

### Bên liên quan

**Doanh nghiệp**:
Tổ chức mua và dùng một bản triển khai riêng của Core. Mọi dữ liệu mang `tenant_id` của nó.
_Avoid_: Khách (đứng một mình), khách hàng (khi nói về bên mua), client

**Khách hàng cuối**:
Người ngoài **Doanh nghiệp** chat với trợ lý qua widget trên website của doanh nghiệp.
_Avoid_: Khách (đứng một mình), end-user (trong văn bản tiếng Việt), customer

### Cấu hình và nghiệp vụ

**Pack**:
Gói nghiệp vụ độc lập của một nhóm kịch bản, định nghĩa **Intent**, Slot, CTA, luật chuyển tiếp và ánh xạ dữ liệu. Tên thư mục của Pack (ví dụ `pack_sales`) là tên Pack.
_Avoid_: Solution Pack (viết tắt được), plugin

**Intent**:
Một nhu cầu mà **Khách hàng cuối** hoặc nhân viên có thể nêu, do **Pack** khai báo. Pack viết tên ngắn (`track_order`), Core gắn tiền tố tên Pack khi nạp (`pack_sales.track_order`).
_Avoid_: Tình huống, kịch bản

**Công cụ**:
Một hàm nghiệp vụ do **Pack** khai báo mà AI có thể gọi (ví dụ `search_item`, `search_remain`). Tên đầy đủ có tiền tố Pack (`pack_sales.search_item`).
_Avoid_: Tool (trong văn bản tiếng Việt), chức năng, hàm

**Bật công cụ**:
Trạng thái một **Công cụ** đang được agent dùng. Người dùng **Portal** có quyền `tools.manage` bật hoặc tắt nó. Công cụ tắt thì không ai dùng được, kể cả nhân viên.
_Avoid_: Kích hoạt, enable (trong văn bản tiếng Việt)

**Mở công cụ**:
Việc cho **Khách hàng cuối** gọi một **Công cụ** đang bật. Chỉ có ở công cụ mà **Pack** khai báo là phục vụ khách, và không bao giờ vượt trần quyền của Pack.
_Avoid_: Cấp quyền công cụ, phân quyền công cụ (dễ nhầm với vai trò của nhân viên)

**Portal**:
Web app quản trị và vận hành dành cho nhân viên và quản trị viên của **Doanh nghiệp**.
_Avoid_: Cổng quản trị, trang admin
