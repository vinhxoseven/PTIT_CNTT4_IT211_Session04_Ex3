Phần 1 – Lý thuyết
| Tiêu chí        | @PathVariable              | @RequestParam          |
| --------------- | -------------------------- | ---------------------- |
| Vị trí trên URL | Trong đường dẫn URL        | Sau dấu `?`            |
| Mục đích        | Xác định tài nguyên cụ thể | Lọc, tìm kiếm dữ liệu  |
| Ví dụ           | `/movies/M001`             | `/movies?genre=Sci-Fi` |

@PathVariable dùng cho định danh tài nguyên vì M001 là ID duy nhất của phim.
@RequestParam dùng cho lọc/tìm kiếm vì genre chỉ là điều kiện truy vấn.
Không nên hoán đổi

Sai ví dụ:

/movies/Sci-Fi

→ Dễ hiểu nhầm Sci-Fi là ID phim.

Sai ví dụ:

/movies?id=M001

→ Không RESTful bằng /movies/M001.

URL chuẩn RESTful
Xem chi tiết:
GET /api/v1/movies/M001
Lọc dữ liệu:
GET /api/v1/movies?genre=Sci-Fi             