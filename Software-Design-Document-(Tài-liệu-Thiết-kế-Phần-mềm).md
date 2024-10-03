Tài liệu thiết kế phần mềm (Software Design Document - SDD) là một phần quan trọng trong quy trình phát triển phần mềm, giúp định nghĩa cấu trúc và thiết kế của hệ thống trước khi triển khai mã nguồn. Nó cung cấp hướng dẫn chi tiết về cách hệ thống phần mềm sẽ được phát triển và tổ chức. Dưới đây là chi tiết về các phần chính trong tài liệu này.

# 1. Định nghĩa
Tài liệu thiết kế phần mềm (Software Design Document - SDD) là tài liệu mô tả chi tiết cách phần mềm sẽ được xây dựng để đáp ứng các yêu cầu đã được đưa ra trong tài liệu yêu cầu phần mềm (Requirements Document). Nó bao gồm các khía cạnh về kiến trúc, mô đun, giao diện, và dữ liệu, giúp định hướng quá trình phát triển phần mềm.

# 2. Mục đích của tài liệu thiết kế phần mềm
Hướng dẫn phát triển: Giúp các lập trình viên hiểu rõ về cách thức và cấu trúc của hệ thống phần mềm cần phát triển.
Giảm thiểu rủi ro: Xác định trước các quyết định về thiết kế và cấu trúc hệ thống để tránh các vấn đề phát sinh trong quá trình phát triển.
Kiểm tra và bảo trì dễ dàng: Tài liệu thiết kế cung cấp nền tảng cho việc kiểm thử và bảo trì phần mềm, đảm bảo rằng hệ thống có thể dễ dàng được sửa chữa và mở rộng.
# 3. Các loại thiết kế trong tài liệu thiết kế phần mềm
Tài liệu thiết kế phần mềm thường được chia thành hai cấp độ chính:

## 3.1. Thiết kế cấp cao (High-Level Design)
Thiết kế cấp cao mô tả cấu trúc tổng thể của hệ thống, cách các thành phần chính tương tác với nhau. Các yếu tố trong thiết kế cấp cao bao gồm:

* Kiến trúc hệ thống: Mô tả kiến trúc tổng quát của phần mềm, bao gồm các thành phần chính và cách chúng tương tác với nhau.
* Phân hệ: Xác định các mô-đun chính của hệ thống và mô tả vai trò của mỗi mô-đun.
* Giao diện giữa các thành phần: Cách các thành phần chính tương tác và trao đổi dữ liệu với nhau.
## 3.2. Thiết kế chi tiết (Low-Level Design)
Thiết kế chi tiết mô tả từng thành phần nhỏ của hệ thống. Nó bao gồm:

* Cấu trúc dữ liệu: Mô tả các loại dữ liệu sẽ được sử dụng trong hệ thống.
* Thuật toán: Các thuật toán sẽ được sử dụng để giải quyết các vấn đề cụ thể trong hệ thống.
* Giao diện người dùng: Thiết kế chi tiết về cách người dùng sẽ tương tác với hệ thống, bao gồm giao diện đồ họa và các chức năng tương tác.
# 4. Các thành phần chính trong tài liệu thiết kế phần mềm
Tài liệu thiết kế phần mềm bao gồm nhiều thành phần để đảm bảo rằng hệ thống được xây dựng đúng theo yêu cầu và có thể dễ dàng mở rộng hoặc bảo trì sau này. Các phần chính bao gồm:

## 4.1. Giới thiệu
Phần này cung cấp một cái nhìn tổng quan về tài liệu, bao gồm mục đích, phạm vi, và đối tượng người dùng của tài liệu. Nó cũng cung cấp một tóm tắt ngắn gọn về hệ thống phần mềm sẽ được thiết kế.

## 4.2. Kiến trúc hệ thống
Phần này mô tả chi tiết kiến trúc tổng thể của hệ thống, bao gồm:

* Sơ đồ kiến trúc: Sơ đồ thể hiện cách các thành phần hệ thống tương tác với nhau.
* Mô tả các thành phần chính: Mỗi thành phần chính của hệ thống sẽ được mô tả rõ ràng, bao gồm chức năng và vai trò của nó.
## 4.3. Mô đun và phân hệ
Phần này mô tả cách hệ thống được chia thành các mô đun hoặc phân hệ nhỏ hơn. Mỗi mô đun sẽ được mô tả về chức năng, trách nhiệm và cách nó tương tác với các mô đun khác.

## 4.4. Giao diện hệ thống
Mô tả các giao diện chính của hệ thống, bao gồm:

* Giao diện giữa các mô đun: Cách các mô đun trao đổi thông tin với nhau.
* Giao diện với các hệ thống bên ngoài: Cách hệ thống tương tác với các hệ thống khác hoặc cơ sở dữ liệu bên ngoài.
## 4.5. Lưu đồ và sơ đồ
Bao gồm các sơ đồ như:

* Lưu đồ xử lý: Mô tả các bước chính của quy trình xử lý dữ liệu trong hệ thống.
* Sơ đồ lớp: Mô tả các đối tượng và lớp trong hệ thống và cách chúng tương tác với nhau.
* Sơ đồ tuần tự: Mô tả cách các đối tượng tương tác theo thời gian để hoàn thành một chức năng cụ thể.
# 5. Quá trình phát triển tài liệu thiết kế phần mềm
Tài liệu thiết kế phần mềm thường được phát triển qua các bước sau:

## 5.1. Phân tích yêu cầu
Tài liệu yêu cầu phần mềm được sử dụng làm cơ sở để phát triển thiết kế. Các yêu cầu sẽ được phân tích chi tiết để xác định những yếu tố nào ảnh hưởng đến thiết kế phần mềm.

## 5.2. Thiết kế kiến trúc
Kiến trúc hệ thống được xác định trước tiên. Đây là phần mô tả cấu trúc tổng quát của hệ thống, bao gồm cách các thành phần lớn tương tác với nhau.

## 5.3. Thiết kế chi tiết
Sau khi kiến trúc hệ thống được xác định, các chi tiết về từng thành phần của hệ thống sẽ được phát triển. Quá trình này bao gồm việc mô tả cách thức hoạt động cụ thể của từng thành phần và cách chúng tương tác với nhau.

## 5.4. Xác nhận và phê duyệt
Tài liệu thiết kế phần mềm phải được các bên liên quan đánh giá và phê duyệt để đảm bảo rằng nó phản ánh đúng yêu cầu và đáp ứng các mục tiêu kỹ thuật của dự án.

# 6. Quy ước thiết kế phần mềm
Truyền tải được nhiều thông tin về phần mềm đến cho người đọc hơn là dùng những dữ liệu thô như văn bản mô tả phần mềm.
Mô hình giúp chúng ta tổ chức, trình bày trực quan, thấu hiểu và tạo nên các hệ thống phức tạp
Tất cả mọi người cùng hiểu được phần mềm được xây dựng và hoạt động như thế nào.
Các loại ký hiệu được sử dụng trong thiết kế phần mềm:
* Ký hiệu dùng trong thiết kế kiến trúc, tổ chức của phần mềm (static view).
* Ký hiệu dùng cho quá trình thiết kế chi tiết, hành vi của phần mềm (dynamic view).
## 6.1. Mô hình tĩnh (Static view)
* Ngôn ngữ đặc tả kiến trúc (Architecture description languages - ADLs): được sử dụng để mô tả một kiến trúc phần mềm.
* Biểu đồ lớp (Class and object diagrams): mô tả quan sát tĩnh của hệ thống thông qua các lớp và các mối quan hệ của chúng
* Biểu đồ thành phần (Component diagrams): biểu đồ mô tả các thành phần và sự phụ thuộc của chúng trong hệ thống. Các thành phần của hệ thống có thể là mã nguồn, thành phần mã nhị phân (tệp mã đích, thư viện,...) và thành phần thực thi.
* Class responsibility collaborator cards (CRCs): được dùng trong thiết kế hướng đối tượng, sử dụng để biểu thị tên của các thành phần (class) cùng với trách nhiệm và các thành phần hợp tác với nó
* Biểu đồ triển khai (Deployment diagrams): chỉ ra cấu hình các phần tử xử lý lúc chương trình chạy, các nút trên mạng và các tiến trình phần mềm thực hiện trên những phần tử đó. Nó chỉ ra mối quan hệ giữa các phần cứng và phần mềm của hệ thống.
* Sơ đồ thực thể quan hệ (Entity-relationship diagrams - ERD): được sử dụng để đại diện cho mô hình khái niệm dữ liệu lưu trữ trong kho thông tin.
* Ngôn ngữ mô tả giao diện (Interface description languages - IDLs): ngôn ngữ lập trình được sử dụng để xác định các giao diện (tên và các loại xuất khẩu hoạt động) của các thành phần phần mềm
* Biểu đồ cấu trúc (Structure charts): Chúng được sử dụng trong lập trình có cấu trúc để sắp xếp module của chương trình vào một cái cây. Mỗi mô-đun được đại diện bởi một cái hộp, trong đó có tên của module. Cấu trúc cây biểu thị mối quan hệ giữa các module.
## 6.2. Mô hình động (Dynamic view)
* Sơ đồ hoạt động (Activity diagram): Biểu đồ hoạt động tập trung vào công việc được thực hiện trong khi thực thi một thủ tục (hàm).
* Biểu đồ giao tiếp (Communication diagram): được sử dụng để hiển thị sự tương tác xảy ra trong một nhóm của các đối tượng; trọng tâm là về đối tượng, các liên kết và những trao đổi giữa chúng.
* Sơ đồ luồng dữ liệu (Data flow diagrams - DFDs): một công cụ mô tả mối quan hệ thông tin giữa các đối tượng, cung cấp bức tranh tổng thế của hệ thống và một thiết kế sơ bộ về thực hiện các chức năng.
* Bảng và biểu đồ quyết định (Decision tables and diagrams): mô tả đầy đủ nhất đầu ra và dòng chảy của quá trình, tạo điều kiện cho việc điều tra các cơ hội cải tiến bằng việc hiểu biết chi tiết về quá trình làm việc của nó.
* Biểu đồ tuần tự (Sequence diagrams): minh họa các đối tượng tương tác với nhau ra sao. Chúng tập trung vào các chuỗi thông điệp được gửi và nhận giữa các đối tượng.
* Biểu đồ trạng thái (State transition and state chart diagrams): nắm bắt vòng đời của các đối tượng, các hệ thống con (Subsystem) và các hệ thống.
* Ngôn ngữ đặc tả chính thức (Formal specification languages): ngôn ngữ văn bản mà sử dụng các khái niệm cơ bản từ toán học (ví dụ, logic, thiết lập, trình tự) để xác định một cách chặt chẽ và trừu tượng phần mềm giao diện thành phần và hành vi.
* Mã giả và ngôn ngữ thiết kế chương trình (Pseudo code and program design languages - PDLs): cấu trúc ngữ lập trình như ngôn được sử dụng để mô tả, thiết kế chi tiết, hành vi của một phần mềm hoặc phương pháp.
# 7. Chiến lược và phương pháp thiết kế phần mềm
## 7.1 Thiết kế hướng chức năng
* Thiết kế hướng chức năng là một cách tiếp cận thiết kế phần mềm trong đó bản thiết kế được phân giải thành một bộ các mô-đun được tác động lẫn nhau, mà mỗi mô-đun có một chức năng được xác định rõ ràng.
* Thiết kế hướng chức năng gắn với các chi tiết của một thuật toán của chức năng nhưng các thông tin trạng thái của hệ thống không bị che dấu. Điều này có thể gây ra vấn đề khi một chức năng thay đổi trạng thái theo cách mà các chức năng khác không ngờ tới thì hệ thống sẽ trục trặc. Do đó cách tiếp cận chức năng để thiết kế là thắng lợi nhất khi mà khối lượng thông tin trạng thái của hệ thống là nhỏ nhất và thông tin dùng chung nhau là rõ ràng nhất.
## 7.2. Thiết kế hướng đối tượng.
Thiết kế hướng đối tượng là dựa trên việc che dấu thông tin do dữ liệu dùng chung bị loại bỏ. Các đối tượng liên lạc với nhau bằng cách trao đổi thông báo. Các đối tượng là các thực thể độc lập, sẵn sàng thay đổi mà không ảnh hưởng tới các đối tượng khác. Các đối tượng có thể phân tán và hành động tuần tự hoặc song song. Ưu điểm:

* Dễ bảo trì và các đối tượng là độc lập.
* Có thể dùng lại một số thành phần của đối tượng đã được thiết kế trước đó.
* Thiết kế dễ hiểu: nhìn rõ được mối quan hệ giữa các thực thể Nhược điểm:
* Cách nhìn tự nhiên nhiều hệ thống là cách nhìn chức năng nên việc thích nghi với cách nhìn đối tượng đôi khi là khó khăn. Làm sao để tìm ra các đối tượng thích hợp trong một hệ thống cũng là một vấn đề khó khăn.
## 7.3. Thiết kế lấy cấu trúc dữ liệu làm trung tâm
Các kỹ sư phần mềm cần mô tả các đầu vào và đầu ra cấu trúc dữ liệu và sau đó phát triển cấu trúc điều kiển của chương trình dự trên các sơ đồ cấu trúc dữ liệu.
## 7.4. Thiết kế hướng thành phần
Một thành phần của phần mềm là một đơn vị độc lập,có giao diện và có thể được triển khai một cách độc lập. Chiến lược thiết kế hướng thành phần dựa trên các vấn đề liên quan đến việc cung cấp, phát triển, và tích hợp các thành phần như vậy để cải thiện, tái sử dụng. Một phần mềm tái sử dụng những thành phần khác hay sử dụng phần mềm đã được dựng sẵn phải đáp ứng các yêu cầu bảo mật tương tự như phần mềm mới.
# 8. Công cụ thiết kế phần mềm
Công cụ thiết kế phần mềm có thể được sử dụng để hỗ trợ tạo ra các mô hình phần mềm trong quá trình phát triển phần mềm. Nó có thể giúp việc thiết kế phần mềm trở lên rõ ràng, linh hoạt và hiệu quả hơn.

* Chuyển các yêu cầu phần mềm thành một mô hình thiết kế trực quan.
* Cung cấp mô tả từ tổng quan đến chi tiết từng thành phần của phần mềm và giao diện của nó
* Trợ giúp cho quá trình đánh giá chất lượng phần mềm. Một số công cụ thiết kế phần mềm đang được sử dụng nhiều hiện nay ở Việt Nam: StarUML, Rational Rose, ...