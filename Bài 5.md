## **Phần 1 – Thiết kế API Spec**

Quy ước chung:

* **Base URL:** \[https://api.domain.com/api/v1\](https://api.domain.com/api/v1)  
* **Content-Type:** application/json

| HTTP Method | Endpoint URL | Mô tả | Request Body / Param | Response (Status Code) |
| :---- | :---- | :---- | :---- | :---- |
| **GET** | /trips | Lấy danh sách tất cả chuyến xe có sẵn. | *Query (Optional):* page, size, sort | **200 OK**: Mảng JSON chứa danh sách chuyến xe. |
| **GET** | /trips/{tripId} | Lấy thông tin chi tiết một chuyến xe. | *Path:* tripId (ID của chuyến xe) | **200 OK**: JSON object chi tiết chuyến xe. **404 Not Found**: Nếu ID không tồn tại. |
| **GET** | /trips | Tìm chuyến xe theo tuyến đường (điểm đi, điểm đến). | *Query:* departure, destination, date | **200 OK**: Mảng JSON các chuyến xe khớp điều kiện. |
| **POST** | /tickets | Đặt vé mới cho một chuyến xe cụ thể. | *Body:* {"tripId": 123, "passengerName": "Nguyen Van A", "phone": "0987654321"} | **201 Created**: JSON object vé vừa tạo. |
| **PATCH** | /tickets/{ticketId}/cancel | Hủy vé đã đặt. | *Path:* ticketId  *Body (Optional):* {"reason": "Thay đổi lịch trình"} | **200 OK**: JSON object vé với trạng thái đã hủy. |
| **PATCH** | /tickets/{ticketId} | Cập nhật thông tin hành khách (tên, SĐT). | *Path:* ticketId  *Body:* {"passengerName": "Nguyen Van B", "phone": "0123456789"} | **200 OK**: JSON object vé đã được cập nhật. |

## **Phần 2 – Giải thích quyết định thiết kế**

### **1\. Lấy và tìm kiếm dữ liệu (GET)**

* **GET /trips và GET /trips/{tripId}:** Dùng GET vì đây là hành động đọc dữ liệu (Read), an toàn (không làm thay đổi dữ liệu server) và có tính idempotent (gọi 1 lần hay 100 lần kết quả vẫn thế).  
* **Sự phân vân ở tính năng "Tìm chuyến xe theo tuyến đường":**  
  * *Cách 1:* Tạo endpoint mới POST /trips/search kèm body.  
  * *Cách 2:* Dùng lại GET /trips nhưng gắn thêm Query Parameters.  
  * *Quyết định:* Chọn **Cách 2** (GET /trips?departure=HaNoi\&destination=HCM). Trong chuẩn RESTful, việc tìm kiếm thực chất là **lọc (filtering)** một collection resource đã có sẵn. Việc dùng Query Param giúp URL rõ ràng, đúng chuẩn REST và có thể dễ dàng cache kết quả ở phía client hoặc CDN.

### **2\. Đặt vé mới (POST)**

* **POST /tickets:** Dùng POST vì hành động này tạo ra một resource hoàn toàn mới trên server (vé xe). POST không có tính idempotent — nếu bạn gửi request 2 lần, hệ thống sẽ tạo ra 2 vé khác nhau (trừ khi có cơ chế chống trùng lặp riêng ở backend).

### **3\. Cập nhật thông tin hành khách (PATCH vs PUT)**

* *Sự phân vân:* Khi cập nhật thông tin hành khách, nên dùng PUT /tickets/{ticketId} hay PATCH /tickets/{ticketId}?  
* *Quyết định:* Chọn **PATCH**. Theo lý thuyết, PUT yêu cầu gửi toàn bộ payload của resource để thay thế resource cũ (ví dụ phải gửi lại cả thông tin ghế ngồi, giá tiền, mã chuyến xe...). Trong khi đó, yêu cầu bài toán chỉ là cập nhật "họ tên, số điện thoại", tức là **cập nhật một phần (partial update)**. Dùng PATCH tối ưu băng thông và phản ánh đúng nghiệp vụ hơn.

### **4\. Hủy vé (DELETE vs PATCH)**

* *Sự phân vân:* Để hủy một vé, dùng DELETE /tickets/{ticketId} hay chuyển trạng thái bằng PATCH /tickets/{ticketId}/cancel?  
* *Quyết định:* Chọn **PATCH**. Nếu làm đúng lý thuyết REST một cách máy móc, DELETE được dùng để xóa resource. Tuy nhiên, trong các hệ thống tài chính và đặt chỗ thực tế, chúng ta **không bao giờ xóa cứng (hard delete)** dữ liệu vé để còn phục vụ việc đối soát doanh thu, lịch sử giao dịch và kiểm toán. Do đó, việc "hủy vé" thực chất là hành động cập nhật trạng thái của vé thành CANCELLED. Việc thiết kế endpoint như một sub-resource hành động (/cancel) giúp frontend gọi API trực quan và an toàn hơn.

