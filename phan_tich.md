Việc chèn thủ công `System.currentTimeMillis()` vi phạm các nguyên tắc thiết kế sau:
1. Nguyên tắc đơn nhiệm (Single Responsibility Principle - SRP):
   `TransactionService` vừa phải xử lý nghiệp vụ thanh toán, vừa phải lo thêm việc đo lường hiệu năng và 
ghi log. Một class đang gánh quá nhiều trách nhiệm.

2. Code Tangling (Rối rắm mã nguồn):
   Mã nguồn đo hiệu năng bị trộn lẫn với mã nghiệp vụ chính, làm code trở nên khó đọc và khó hiểu.

3. Code Scattering (Phân tán mã nguồn)
   Nếu hệ thống có 100 service, đoạn code tính thời gian này sẽ phải copy-paste lại 100 lần. Khi muốn 
đổi cách log, sẽ phải sửa thủ công ở cả 100 nơi, cực kỳ khó bảo trì.