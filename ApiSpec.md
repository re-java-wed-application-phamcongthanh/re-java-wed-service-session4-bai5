# Thiết kế REST API Hệ thống Đặt Vé Xe Khách (v1)

## 1. Bảng thiết kế API Specification

| HTTP Method | Endpoint URL | Mô tả | Request (Body/Param) | Response |
| --- | --- | --- | --- | --- |
| **GET** | `/api/v1/trips` | Lấy danh sách tất cả các chuyến xe có sẵn. | *Không có* | `200 OK`: Trả về mảng (danh sách) các đối tượng `Trip`. |
| **GET** | `/api/v1/trips/{tripId}` | Lấy thông tin chi tiết của một chuyến xe cụ thể. | **Param:** `@PathVariable tripId` (ID chuyến xe) | `200 OK`: Trả về đối tượng `Trip`. <br/> `404 Not Found`: Không tìm thấy. |
| **GET** | `/api/v1/trips` | Tìm chuyến xe theo tuyến đường. | **Param:** `@RequestParam origin` (điểm đi), `@RequestParam destination` (điểm đến). <br/>*(VD: `?origin=HaNoi&destination=HCM`)* | `200 OK`: Trả về mảng (danh sách) `Trip` thoả mãn điều kiện. |
| **POST** | `/api/v1/tickets` | Đặt vé mới cho một chuyến xe. | **Body:** `{ "tripId": "T001", "passengerName": "Nguyen Van A", "phone": "0901234567" }` | `201 Created`: Trả về đối tượng `Ticket` kèm `ticketId` vừa sinh ra. |
| **DELETE** | `/api/v1/tickets/{ticketId}` | Hủy vé đã đặt. | **Param:** `@PathVariable ticketId` | `200 OK` hoặc `204 No Content`: Xóa thành công. |
| **PATCH** | `/api/v1/tickets/{ticketId}` | Cập nhật thông tin hành khách (tên, số điện thoại) trên vé đã đặt. | **Body:** `{ "passengerName": "Nguyen Van B", "phone": "0987654321" }` | `200 OK`: Trả về đối tượng `Ticket` đã được cập nhật. |

---

## 2. Giải thích quyết định thiết kế

1. **Lấy danh sách và Tìm kiếm chuyến xe (`GET /api/v1/trips`):**
   - **Lý do chọn GET:** Thao tác này chỉ lấy dữ liệu về (Read), không làm thay đổi trạng thái của server, hoàn toàn tuân thủ tính an toàn (safe) và luỹ đẳng (idempotent) của GET.
   - **Tích hợp tìm kiếm:** Thay vì tạo đường dẫn mới như `/api/v1/trips/search`, việc sử dụng chung endpoint `/api/v1/trips` nhưng đi kèm **Query Parameters** (như `?origin=HaNoi&destination=HCM`) là thiết kế RESTful tiêu chuẩn nhất.

2. **Lấy chi tiết chuyến xe (`GET /api/v1/trips/{tripId}`):**
   - **Lý do:** Định danh chính xác tài nguyên cần lấy thông qua đường dẫn phân cấp (ID đóng vai trò là một Path Variable).

3. **Đặt vé mới (`POST /api/v1/tickets`):**
   - **Lý do chọn POST:** Hành động "đặt vé" đồng nghĩa với việc "tạo mới" một resource là `Ticket`. Vì ID của vé sẽ do hệ thống (Database) tự động sinh ra nên ta phải dùng `POST`.
   - **Phân vân thiết kế (Alternative):** Có thể thiết kế URL dạng `/api/v1/trips/{tripId}/tickets` (coi ticket là tài nguyên con của trip). Tuy nhiên, sử dụng `/api/v1/tickets` sẽ làm URL phẳng và dễ quản lý hơn, ta chỉ cần truyền `tripId` vào Payload (Body) là đủ để định danh chuyến xe.

4. **Huỷ vé (`DELETE /api/v1/tickets/{ticketId}`):**
   - **Lý do chọn DELETE:** HTTP cung cấp sẵn phương thức DELETE để xoá tài nguyên. Hành động này là luỹ đẳng (xoá nhiều lần 1 vé đã bị xoá thì kết quả vẫn là vé không tồn tại). 
   - **Phân vân thiết kế:** Trên thực tế, nghiệp vụ "huỷ vé" thường không xoá cứng (hard delete) dữ liệu khỏi database mà chỉ đổi trạng thái (status = CANCELLED). Nếu làm theo cách soft-delete, có thể đổi thành `PUT /api/v1/tickets/{ticketId}/cancel`, tuy nhiên dùng `DELETE` vẫn được chấp nhận rộng rãi về mặt ngữ nghĩa (semantic) khi client coi resource đó bị loại bỏ khỏi danh sách vé hợp lệ.

5. **Cập nhật thông tin vé (`PATCH /api/v1/tickets/{ticketId}`):**
   - **Lý do chọn PATCH (so với PUT):** 
     - `PUT`: Dùng để **thay thế toàn bộ** tài nguyên. Nếu dùng PUT, client phải gửi lên đầy đủ mọi thuộc tính của vé (mã ghế, giá tiền, ngày đặt, tên, sđt,...).
     - `PATCH`: Dùng để **cập nhật một phần** tài nguyên. Vì yêu cầu nghiệp vụ chỉ là *"cập nhật thông tin hành khách (tên, sđt)"*, nên `PATCH` là lựa chọn chính xác và tối ưu băng thông nhất. Payload gửi lên chỉ cần chứa các trường dữ liệu muốn thay đổi.
