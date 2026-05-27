Phần 1 – Lý thuyết
So sánh @PathVariable và @RequestParam
Tiêu chí	        @PathVariable	               @RequestParam
Vị trí trên URL	    Nằm trong path URL	            Nằm sau dấu ?
Mục đích	        Định danh tài nguyên cụ thể 	Lọc, tìm kiếm, phân trang
Bắt buộc	        Thường bắt buộc	                Có thể optional
RESTful	            Đại diện resource	            Đại diện điều kiện query
Ví dụ	            /movies/M001	            /movies?genre=Sci-Fi

Tình huống nào dùng gì?
Tình huống A — Xem chi tiết phim
GET /api/v1/movies/M001

Dùng:

@PathVariable

Vì:

M001 là định danh duy nhất của resource Movie
URL đang trỏ trực tiếp tới một tài nguyên cụ thể

RESTful coi:

/movies/M001

là:

resource movie có id = M001

Tình huống B — Lọc theo thể loại
GET /api/v1/movies?genre=Sci-Fi

Dùng:

@RequestParam

Vì:

genre không định danh 1 resource cụ thể
nó chỉ là điều kiện lọc dữ liệu

Query parameter thường dùng cho:

filter
search
sort
pagination
Vì sao không nên hoán đổi?
 Không nên:
/movies/Sci-Fi

vì:

hệ thống sẽ hiểu Sci-Fi là movieId
không rõ đang xem chi tiết hay lọc
 Cũng không nên:
/movies?id=M001

vì:

ID chính là định danh resource
RESTful chuẩn nên đặt trực tiếp trên path
Thiết kế RESTful chuẩn hơn
Xem chi tiết resource
GET /movies/M001

→ dùng path

Lọc/search resource
GET /movies?genre=Sci-Fi

→ dùng query param