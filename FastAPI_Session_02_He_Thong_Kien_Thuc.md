# HỆ THỐNG HÓA KIẾN THỨC: SESSION 02 - GIỚI THIỆU & CÀI ĐẶT FASTAPI CƠ BẢN (LÝ THUYẾT)

Tài liệu này hệ thống lại toàn bộ kiến thức lý thuyết của Session 02 theo dạng cây thư mục (Mindmap Outline) chi tiết, hỗ trợ sinh viên ôn tập và nắm vững các khái niệm nền tảng về Web Architecture, Môi trường ảo, Khởi tạo ứng dụng FastAPI, Routing và Swagger UI.

---

## MỤC LỤC TỔNG QUAN
1. **Lesson 01:** Tổng quan kiến trúc web và FastAPI
2. **Lesson 02:** Thiết lập môi trường và Virtual Environment
3. **Lesson 03:** Khởi tạo ứng dụng FastAPI
4. **Lesson 04:** API endpoint (routing)
5. **Lesson 05:** Swagger UI

---

## CHI TIẾT NỘI DUNG TỪNG BÀI HỌC

### 📌 Lesson 01: Tổng quan kiến trúc web và FastAPI
* **Kiến trúc Web cơ bản (Mô hình Client - Server)**
    * **Client (Phía khách):** Trình duyệt web (Chrome, Firefox), Ứng dụng di động (Mobile App), hoặc các công cụ gọi API (Postman, cURL). Nhiệm vụ gửi yêu cầu (Request) và hiển thị kết quả.
    * **Server (Phía máy chủ):** Nơi tiếp nhận yêu cầu, xử lý logic nghiệp vụ (Business Logic), tương tác với Cơ sở dữ liệu (Database) và trả về kết quả (Response).
* **Giao thức HTTP (Hypertext Transfer Protocol)**
    * Là phương thức truyền tải dữ liệu chuẩn trên nền tảng Web.
    * **Cấu trúc của một HTTP Request:**
        * *URL/Endpoint:* Địa chỉ của tài nguyên.
        * *HTTP Method:* Hành động muốn thực hiện (GET, POST, PUT, DELETE,...).
        * *Headers:* Chứa metadata (loại dữ liệu, thông tin xác thực, token,...).
        * *Body:* Dữ liệu gửi kèm lên server (thường dùng trong POST/PUT dưới dạng JSON).
    * **Cấu trúc của một HTTP Response:**
        * *Status Code:* Mã trạng thái phản hồi (200 OK, 201 Created, 400 Bad Request, 404 Not Found, 500 Internal Server Error).
        * *Headers:* Metadata từ server trả về.
        * *Body:* Nội dung kết quả (HTML, JSON, XML,...).
* **Giới thiệu về FastAPI**
    * **Định nghĩa:** Là một Web Framework hiện đại, hiệu năng cao dùng để xây dựng các API với Python (từ phiên bản 3.8+).
    * **Nền tảng cốt lõi:** Xây dựng dựa trên **Starlette** (cho phần web toolkit) và **Pydantic** (cho phần kiểm định và quản lý dữ liệu).
    * **Ưu điểm vượt trội:**
        * *Tốc độ (Performance):* Ngang ngửa với NodeJS và Go nhờ cơ chế xử lý bất đồng bộ (Asynchronous - `async/await`).
        * *Tốc độ code (Fast to code):* Tăng tốc độ phát triển tính năng từ 200% đến 300%.
        * *Ít lỗi hơn (Fewer bugs):* Giảm khoảng 40% các lỗi do lập trình viên tự gây ra nhờ cơ chế bắt lỗi kiểu dữ liệu nghiêm ngặt.
        * *Tài liệu tự động (Auto-docs):* Tự động sinh ra trang tài liệu tương tác (Interactive API Documentation).

---

### 📌 Lesson 02: Thiết lập môi trường và Virtual Environment
* **Khái niệm Môi trường ảo (Virtual Environment)**
    * Là một không gian độc lập, cô lập (isolated environment) dành riêng cho từng dự án Python cụ thể.
* **Tại sao bắt buộc phải sử dụng Môi trường ảo?**
    * Tránh xung đột phiên bản (Version Conflicts) giữa các thư viện của các dự án khác nhau trên cùng một máy tính.
    * Giữ cho môi trường Python gốc của hệ điều hành luôn sạch sẽ.
    * Dễ dàng đóng gói và chia sẻ danh sách thư viện thông qua file `requirements.txt`.
* **Các bước thiết lập và thao tác**
    1.  **Khởi tạo môi trường ảo:** Sử dụng module `venv` tích hợp sẵn trong Python.
        ```bash
        python -m venv venv_fastapi
        ```
    2.  **Kích hoạt môi trường ảo (Activation):**
        * *Trên Windows (Command Prompt):* `venv_fastapi\Scripts\activate.bat`
        * *Trên Windows (PowerShell):* `venv_fastapi\Scripts\Activate.ps1`
        * *Trên macOS / Linux:* `source venv_fastapi/bin/activate`
    3.  **Cài đặt các gói thư viện cốt lõi:**
        ```bash
        pip install fastapi uvicorn
        ```
        * *FastAPI:* Framework chính để viết code API.
        * *Uvicorn:* ASGI server giúp chạy ứng dụng FastAPI.

---

### 📌 Lesson 03: Khởi tạo ứng dụng FastAPI
* **Cấu trúc mã nguồn tối giản (`main.py`)**
    ```python
    from fastapi import FastAPI

    # Khởi tạo instance của FastAPI
    app = FastAPI()

    # Định nghĩa một route cơ bản
    @app.get("/")
    def read_root():
        return {"message": "Chào mừng bạn đến với FastAPI!"}
    ```
* **Phân tích các thành phần trong mã nguồn:**
    * `from fastapi import FastAPI`: Import class `FastAPI` từ thư viện.
    * `app = FastAPI()`: Khởi tạo đối tượng ứng dụng chính. Đây là điểm mấu chốt để cấu hình toàn bộ ứng dụng.
    * `@app.get("/")`: Sử dụng Python Decorator để khai báo một endpoint xử lý phương thức GET tại đường dẫn gốc `/`.
    * `return {"message": ...}`: FastAPI tự động chuyển đổi Dictionary của Python thành định dạng dữ liệu chuẩn JSON để trả về cho Client.
* **Cách khởi chạy ứng dụng thông qua Uvicorn CLI:**
    ```bash
    uvicorn main:app --reload
    ```
    * *Giải thích tham số:*
        * `main`: Tên file Python chứa mã nguồn (`main.py`).
        * `app`: Tên của biến thực thể `FastAPI()` được khai báo bên trong file.
        * `--reload`: Chế độ tự động tải lại server khi phát hiện có sự thay đổi trong mã nguồn (Cực kỳ hữu ích trong quá trình Development).

---

### 📌 Lesson 04: API endpoint (routing)
* **Khái niệm về Routing**
    * Là quá trình định tuyến đường đi của HTTP Request dựa trên URL và HTTP Method để dẫn tới đúng hàm (Function) xử lý tương ứng.
* **Các HTTP Methods phổ biến trong RESTful API:**
    * `@app.get()`: Đọc/Lấy dữ liệu.
    * `@app.post()`: Tạo mới dữ liệu.
    * `@app.put()`: Cập nhật toàn bộ hoặc một phần dữ liệu đã tồn tại.
    * `@app.delete()`: Xóa dữ liệu.
* **Tham số đường dẫn (Path Parameters)**
    * Biến được nhúng trực tiếp vào cấu trúc URL. Dùng khi muốn xác định một tài nguyên cụ thể duy nhất.
    * *Ví dụ:*
        ```python
        @app.get("/items/{item_id}")
        def get_item(item_id: int):
            return {"item_id": item_id}
        ```
    * FastAPI sẽ tự động ép kiểu (Data validation) `item_id` sang kiểu số nguyên (`int`). Nếu truyền vào chuỗi chữ, hệ thống tự động báo lỗi `422 Unprocessable Entity`.
* **Tham số truy vấn (Query Parameters)**
    * Các cặp key-value xuất hiện sau dấu chấm hỏi `?` trên đường dẫn URL, ngăn cách nhau bởi dấu `&`. Thường dùng để lọc, sắp xếp, phân trang dữ liệu.
    * *Ví dụ:*
        ```python
        @app.get("/items/")
        def list_items(skip: int = 0, limit: int = 10):
            return {"skip": skip, "limit": limit}
        ```
    * Khi gọi URL: `/items/?skip=20&limit=50`, giá trị mặc định sẽ được ghi đè bằng giá trị mới truyền vào.

---

### 📌 Lesson 05: Swagger UI
* **Tính năng Tự động hóa Tài liệu (Auto-generated Documentation)**
    * FastAPI tự động tạo đặc tả kỹ thuật dựa trên chuẩn **OpenAPI**. Nhờ đó, lập trình viên không cần phải viết tài liệu API bằng tay (như dùng Word, Excel hay cấu hình Postman thủ công).
* **Swagger UI (`/docs`)**
    * **Đường dẫn truy cập:** `http://127.0.0.1:8000/docs`
    * **Đặc điểm:**
        * Giao diện trực quan dưới dạng danh sách các Route được phân loại theo màu sắc tương ứng với HTTP Method.
        * Cho phép kiểm thử API trực tiếp (Tính năng **"Try it out"**). Bạn có thể điền Path Parameter, Query Parameter, bấm **Execute** và xem trực tiếp kết quả trả về (Response body, Status code, Headers).
* **ReDoc (`/redoc`)**
    * **Đường dẫn truy cập:** `http://127.0.0.1:8000/redoc`
    * **Đặc điểm:** Giao diện dạng cấu trúc tài liệu phân tầng, sạch sẽ, chuyên nghiệp, tối ưu cho việc đọc hiểu kiến trúc hệ thống lớn nhưng không hỗ trợ test tương tác trực tiếp như Swagger UI.
* **Ý nghĩa thực tiễn:** Giúp chuẩn hóa giao tiếp giữa đội ngũ Backend và Frontend, giảm thiểu sai sót, tăng năng suất tối đa khi làm việc nhóm.

---
*Tài liệu được biên soạn dựa trên nội dung đào tạo của khóa học FastAPI cơ bản - Session 02.*
