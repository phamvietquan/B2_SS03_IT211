# BTTH2: HTTP Request / Response và các thành phần

## 1. Các thành phần trong HTTP Request

HTTP Request gồm các thành phần sau:

### a. Method
Ví dụ:

```http
POST
```

- Xác định hành động mà client muốn thực hiện với server.
- Một số method phổ biến:
    - GET: Lấy dữ liệu
    - POST: Gửi dữ liệu mới
    - PUT: Cập nhật dữ liệu
    - DELETE: Xóa dữ liệu

---

### b. URL
Ví dụ:

```http
/api/sanpham
```

- Là địa chỉ tài nguyên mà client muốn truy cập trên server.

---

### c. Headers
Ví dụ:

```http
Content-Type: application/json
Authorization: Bearer token123
```

#### Ý nghĩa:
- `Content-Type: application/json`
    - Cho biết dữ liệu gửi lên server có định dạng JSON.

- `Authorization: Bearer token123`
    - Chứa thông tin xác thực người dùng bằng token.

---

### d. Body
Ví dụ:

```json
{
  "tenSanPham": "Laptop",
  "gia": 1500
}
```

- Chứa dữ liệu client gửi lên server.
- Thường dùng trong POST hoặc PUT request.

---

## 2. Các thành phần trong HTTP Response

HTTP Response gồm:

### a. Status Line
Ví dụ:

```http
HTTP/1.1 201 Created
```

#### Ý nghĩa:
- `HTTP/1.1`: Phiên bản giao thức HTTP.
- `201`: Mã trạng thái.
- `Created`: Mô tả trạng thái.

---

### b. Headers
Ví dụ:

```http
Content-Type: application/json
```

#### Ý nghĩa:
- Cho biết dữ liệu trả về có định dạng JSON.

---

### c. Body
Ví dụ:

```json
{
  "message": "Tạo sản phẩm thành công"
}
```

- Chứa dữ liệu server trả về cho client.

---

### d. Ý nghĩa của mã trạng thái 201 Created

- Thuộc nhóm `2xx` (Successful responses).
- Ý nghĩa:
    - Request đã được xử lý thành công.
    - Server đã tạo mới tài nguyên thành công.

---

## 3. Request GET /api/sanpham/999 nhưng sản phẩm không tồn tại

Server sẽ trả về:

```http
404 Not Found
```

### Giải thích:
- Client gửi yêu cầu lấy sản phẩm có ID = 999.
- Nhưng server không tìm thấy tài nguyên tương ứng.
- Vì vậy sử dụng mã trạng thái `404 Not Found`.

---

## 4. Mã trạng thái dùng khi server gặp lỗi không xác định

Server thường trả về:

```http
500 Internal Server Error
```

### Giải thích:
- Thuộc nhóm `5xx` (Server Error).
- Cho biết server gặp lỗi trong quá trình xử lý request.
- Lỗi này không xác định cụ thể nguyên nhân từ phía server.