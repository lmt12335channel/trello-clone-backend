Trello Clone - Backend (Node.js & Express.js)

🚀 Kho lưu trữ Frontend: Link đến GitHub Frontend của bạn
✨ Tính năng nổi bật
•	API RESTful: Cung cấp các endpoints để thực hiện các thao tác CRUD (Tạo, Đọc, Cập nhật, Xóa) cho Bảng (Board), Cột (Column) và Thẻ (Card).
•	Logic kéo và thả: Xử lý các yêu cầu cập nhật vị trí của thẻ và cột để đảm bảo tính nhất quán của dữ liệu.
•	Xác thực và hợp lệ hóa dữ liệu: Đảm bảo dữ liệu đầu vào từ client là hợp lệ trước khi xử lý.
•	Kết nối cơ sở dữ liệu bền bỉ: Sử dụng Mongoose để tương tác với MongoDB, lưu trữ tất cả trạng thái của ứng dụng.
🛠️ Công nghệ sử dụng
•	Nền tảng: Node.js
•	Framework: Express.js
•	Cơ sở dữ liệu: MongoDB
•	ODM: Mongoose
•	Xử lý CORS: cors middleware
🏁 Bắt đầu
Làm theo các bước sau để chạy phần backend trên máy của bạn.
Yêu cầu
•	Node.js (phiên bản 14 trở lên)
•	npm hoặc yarn
•	Một instance của MongoDB (chạy cục bộ hoặc trên cloud như MongoDB Atlas).
Cài đặt
1.	Clone kho lưu trữ:
2.	git clone [https://github.com/lmt12335channel/trello-clone-backend.git](https://github.com/lmt12335channel/trello-clone-backend.git)
3.	cd trello-clone-backend
4.	Cài đặt các gói phụ thuộc:
5.	npm install
6.	Thiết lập biến môi trường: Tạo một tệp .env ở thư mục gốc và định cấu hình chuỗi kết nối MongoDB và cổng cho máy chủ.
7.	# .env
8.	MONGODB_URI=mongodb+srv://your-user:your-password@your-cluster.mongodb.net/your-database?retryWrites=true&w=majority
9.	PORT=8017
10.	Chạy máy chủ:
11.	npm start
Máy chủ backend sẽ bắt đầu chạy tại http://localhost:8017 (hoặc cổng bạn đã định cấu hình).

