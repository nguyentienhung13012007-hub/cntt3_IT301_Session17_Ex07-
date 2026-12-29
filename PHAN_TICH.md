# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại


Các lần trộn của mã hiện tại:

Lần 1: FT108 (290) và FT102 (310) → FT108, FT102.

Lần 2: FT101 (250) và kết quả trên → FT101, FT108, FT102.

Lần 3: FT110 (275) và FT105 (290) → FT110, FT105.

Lần 4: FT103 (250) và kết quả trên → FT103, FT110, FT105.

Lần 5: Trộn hai nửa:

FT101, FT108, FT102 và FT103, FT110, FT105.

Kết quả: FT103, FT101, FT110, FT105, FT108, FT102.

Nguyên nhân là khi hai chuyến có giá bằng nhau, chương trình lại lấy phần tử bên phải trước.
## 2. Lần trộn đưa FT103 lên trước
FT103 bị đưa lên trước FT101 ở lần trộn cuối cùng.

Tại thời điểm này:

Bên trái: FT101 có giá 250.

Bên phải: FT103 có giá 250.

Mã hiện tại sử dụng phép so sánh:

if key(left[i]) < key(right[j]):

Vì 250 < 250 là False nên chương trình chạy vào nhánh else và lấy FT103 ở bên phải trước.

Do đó, FT103 (09:15) đứng trước FT101 (05:30), trái với yêu cầu đề bài.
## 3. Tính ổn định và dấu so sánh
Tính ổn định của thuật toán sắp xếp là: nếu hai phần tử có cùng khóa sắp xếp thì thứ tự ban đầu của chúng phải được giữ nguyên sau khi sắp xếp.

Trong bài này, khóa sắp xếp là giá vé.

Vì danh sách ban đầu đã được sắp xếp theo giờ khởi hành nên khi hai chuyến có cùng giá, chuyến xuất hiện trước trong danh sách ban đầu phải đứng trước.

Để Merge Sort ổn định, tại vòng trộn cần lấy phần tử bên trái khi hai khóa bằng nhau.

Sửa dấu < thành <=:

if key(left[i]) <= key(right[j]):

Như vậy, khi giá bằng nhau, chương trình luôn lấy chuyến bên trái trước, giúp giữ nguyên thứ tự giờ khởi hành.
## 4. Vì sao lỗi không lộ khi giá khác nhau
Khi tất cả các chuyến có giá khác nhau, không xảy ra trường hợp hai khóa bằng nhau.

Vì vậy, phép so sánh < vẫn xác định đúng chuyến có giá thấp hơn và không làm thay đổi kết quả mong muốn.

Lỗi chỉ xuất hiện khi có ít nhất hai chuyến cùng giá, vì chương trình lấy phần tử bên phải trước khi hai giá bằng nhau.
## 5. Lát cắt với k âm và cách sửa
Trong Python, lát cắt a[:k] với k âm không trả về danh sách rỗng.
Cách sửa là kiểm tra k trước khi thực hiện sắp xếp và lấy lát cắt:

if k <= 0:
    return []

Như vậy, mọi trường hợp k nhỏ hơn hoặc bằng 0 đều trả về danh sách rỗng.

## 6. Dùng sorted thay thế
Nếu sử dụng:

sorted(trips, key=lambda t: t[1])

thì kết quả vẫn giữ được quy định cùng giá thì chuyến sớm hơn đứng trước.

Lý do là hàm sorted() có sẵn trong Python là thuật toán sắp xếp ổn định.

Tuy nhiên, đề bài yêu cầu tự cài đặt Merge Sort và không sử dụng sorted() hoặc sort() nên cần sửa hàm merge_sort_by thay vì thay thế bằng hàm có sẵn.


## 7. Độ phức tạp và ý tưởng khi k nhỏ
Gọi n là số chuyến xe.

Hàm merge_sort_by có độ phức tạp thời gian là O(n log n).

Hàm cheapest cần duyệt kết quả để lấy mã chuyến, có độ phức tạp O(k), với k không vượt quá n.

Tổng độ phức tạp thời gian là O(n log n).

Bộ nhớ phụ là O(n) để lưu các danh sách trong quá trình trộn, ngoài ra có O(log n) bộ nhớ cho ngăn xếp đệ quy.

Khi k rất nhỏ, ví dụ k = 3 và n rất lớn, có thể sử dụng một cấu trúc dữ liệu Heap để chỉ giữ lại k chuyến có giá thấp nhất.

Cách này giúp giảm lượng công việc so với việc sắp xếp toàn bộ danh sách.
## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
|k = 0, danh sách có 6 chuyến |[] |[] |
|k = 10, danh sách có 6 chuyến |['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] |['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] |
|Danh sách rỗng, k = 3 |[] |[] |
