# Khả năng truy cập

Rozumari (ローズマリー) là hệ thống hộp thuốc IoT và quản lý lịch uống thuốc, được thiết kế để hỗ trợ người cao tuổi, bệnh nhân và người chăm sóc. Khả năng truy cập là một phần trong yêu cầu về tính dễ sử dụng và an toàn: người dùng cần hiểu được lịch uống thuốc, trạng thái thiết bị và cảnh báo nhả thuốc mà không phải phụ thuộc vào duy nhất một phương thức tương tác hoặc một giác quan.

Tài liệu này nêu các yêu cầu về khả năng truy cập đối với ứng dụng web, ứng dụng di động, firmware nhúng, thao tác trên thiết bị, thông báo và tài liệu dự án. Đây là hướng dẫn phát triển, không phải tuyên bố rằng mọi giao diện hiện tại đều đã đáp ứng đầy đủ tất cả yêu cầu.

## Phạm vi

Áp dụng các nguyên tắc này cho:

- Ứng dụng web trong `apps/web`
- Ứng dụng di động trong `apps/mobile`
- Các thành phần giao diện dùng chung trong `packages/ui`
- Firmware và thao tác trên thiết bị, bao gồm màn hình LCD, nút nhấn, còi buzzer, cảm biến và các ngăn chứa vật lý
- Nội dung thông báo và các thông điệp hiển thị cho người dùng
- Tài liệu, sơ đồ, ảnh chụp màn hình và video minh họa dự án

## Nguyên tắc cốt lõi

- **Có thể nhận biết:** Trình bày thông tin quan trọng bằng nhiều cách khi khả thi. Không chỉ dùng màu sắc hoặc âm thanh để truyền đạt trạng thái thuốc và thiết bị.
- **Có thể thao tác:** Cho phép sử dụng các điều khiển số bằng những phương thức nhập liệu và công nghệ hỗ trợ mà nền tảng hỗ trợ. Tránh yêu cầu thao tác chuyển động chính xác.
- **Dễ hiểu:** Sử dụng ngôn ngữ quen thuộc và nhất quán khi nói về thuốc, ngăn chứa, lịch trình và trạng thái thiết bị. Giải thích lỗi và hành động tiếp theo phù hợp.
- **Tương thích:** Sử dụng ngữ nghĩa và API hỗ trợ của nền tảng để công nghệ hỗ trợ có thể nhận biết tên, vai trò, giá trị và trạng thái của các điều khiển.

## Yêu cầu đối với giao diện

### Cấu trúc, điều hướng và tiêu điểm

- Sử dụng HTML ngữ nghĩa cho các vùng nội dung chính, tiêu đề, danh sách, bảng, biểu mẫu và hộp thoại.
- Cung cấp tên truy cập mô tả cùng vai trò và trạng thái chính xác cho mọi điều khiển tương tác.
- Duy trì thứ tự đọc và thứ tự điều hướng bằng bàn phím hợp lý.
- Không để chức năng web phụ thuộc vào thao tác di chuột, kéo thả hoặc điều khiển con trỏ chính xác.
- Giữ tiêu điểm bàn phím luôn hiển thị. Khi mở hộp thoại, menu hoặc popover, chuyển tiêu điểm phù hợp; khi đóng, đưa tiêu điểm về một điều khiển có thể dự đoán.
- Tránh giá trị `tabindex` dương và không xóa đường viền tiêu điểm nếu không có chỉ báo hiển thị tương đương.
- Không chỉ sử dụng biểu tượng khi ý nghĩa hoặc hành động của biểu tượng có thể không rõ ràng đối với người dùng trình đọc màn hình.

### Biểu mẫu và thông tin thuốc

- Cung cấp nhãn hiển thị cố định; không dùng văn bản giữ chỗ làm nhãn duy nhất.
- Liên kết hướng dẫn, lỗi xác thực và thông báo trạng thái với điều khiển biểu mẫu tương ứng.
- Thông báo các cập nhật động quan trọng bằng vùng thông báo trực tiếp phù hợp, tránh phát sinh quá nhiều thông báo.
- Nêu rõ thuốc, ngăn chứa, số lượng, lịch trình, ngày và giờ tại những nơi thông tin này ảnh hưởng đến thao tác.
- Sử dụng ngôn ngữ đơn giản và nhất quán. Không chỉ dùng chữ viết tắt hoặc nhãn phân biệt bằng màu sắc mà không giải thích.
- Giữ lại dữ liệu người dùng đã nhập khi xác thực thất bại.
- Yêu cầu xác nhận trước các thao tác có hậu quả hoặc mang tính phá hủy, đồng thời mô tả rõ điều sẽ xảy ra trước khi người dùng xác nhận.

### Trình bày trực quan

- Duy trì độ tương phản đủ cho văn bản, điều khiển, biểu tượng, đường viền và chỉ báo trạng thái.
- Hỗ trợ phóng to văn bản và thu phóng trình duyệt mà không cắt nội dung hoặc làm mất chức năng.
- Cho phép bố cục tự điều chỉnh trên màn hình hẹp và khi kích thước văn bản hệ thống tăng.
- Sử dụng cỡ chữ dễ đọc, khoảng cách phù hợp và vùng chạm đủ lớn cho người dùng hạn chế khả năng vận động tinh.
- Không sử dụng nội dung nhấp nháy hoặc chuyển động không cần thiết. Tôn trọng tùy chọn giảm chuyển động của hệ điều hành và cung cấp trải nghiệm ít chuyển động.
- Không chỉ dùng màu sắc để biểu thị thành công, cảnh báo, lỗi hoặc trạng thái nhả thuốc; kết hợp màu với văn bản, hình dạng hoặc biểu tượng có ý nghĩa.

### Điều khiển và thao tác vật lý trên thiết bị

- Khi khả thi, giúp người dùng phân biệt các nút và điều khiển vật lý bằng vị trí, hình dạng, nhãn hoặc dấu hiệu nhất quán khác.
- Tránh yêu cầu người dùng nhấn giữ, thực hiện chuỗi thao tác nhanh hoặc vận động tinh, trừ khi điều đó cần thiết cho vận hành an toàn.
- Cung cấp phản hồi rõ ràng khi thao tác vật lý được chấp nhận, bị từ chối hoặc không khả dụng.
- Đảm bảo nhãn và hướng dẫn của ngăn chứa dễ hiểu và luôn gắn với đúng ngăn.
- Xem xét tầm với, góc nhìn, điều kiện chiếu sáng và khả năng người dùng bị hạn chế thị lực, thính lực hoặc khả năng vận động.
- Không diễn đạt theo cách khiến người dùng hiểu rằng cảm biến ngăn chứa hoặc sự kiện nhả thuốc xác nhận người dùng đã nuốt thuốc.

### Cảnh báo bằng âm thanh và trên thiết bị

- Không bao giờ chỉ dùng âm thanh để truyền đạt lời nhắc, cảnh báo hoặc lỗi.
- Khi được hỗ trợ, kết hợp lời nhắc bằng âm thanh với thông tin hiển thị trên thiết bị hoặc trong ứng dụng.
- Làm cho các mẫu còi dễ phân biệt và ghi rõ ý nghĩa của chúng. Tránh mẫu âm thanh quá dài, gây giật mình hoặc khó dừng.
- Giữ nội dung trên LCD ngắn gọn, có độ tương phản cao và dễ đọc ở khoảng cách quan sát dự kiến.
- Khi nền tảng hỗ trợ, cung cấp khả năng cấu hình âm lượng cảnh báo, cách hiển thị thông báo hoặc phương án rung thay thế.
- Đảm bảo thông tin quan trọng vẫn có thể xem được sau khi cảnh báo kết thúc, thay vì biến mất trước khi người dùng kịp đọc.

### Thông báo và thông điệp

- Sử dụng tiêu đề và nội dung thông báo ngắn gọn, cụ thể.
- Khi phù hợp và an toàn về quyền riêng tư, nêu rõ thuốc, ngăn chứa, thời gian dự kiến, thiết bị và hành động cần thực hiện.
- Phân biệt rõ lời nhắc, sự kiện thiết bị đã được ghi nhận, lỗi nhả thuốc và sự cố đồng bộ.
- Cung cấp nội dung văn bản tương đương cho thông tin được truyền đạt bằng hình ảnh, biểu tượng hoặc âm thanh.
- Tránh cách diễn đạt khiến người dùng hiểu rằng thuốc đã được uống trong khi hệ thống chỉ ghi nhận sự kiện nhả thuốc hoặc thao tác liên quan đến việc lấy thuốc.
- Không hiển thị thông tin thuốc nhạy cảm trên màn hình khóa trừ khi sản phẩm có cài đặt quyền riêng tư phù hợp cho người dùng.

## Danh sách kiểm tra triển khai

Trước khi hợp nhất thay đổi ảnh hưởng đến giao diện hoặc thao tác thiết bị dành cho người dùng:

- [ ] Kiểm tra cấu trúc ngữ nghĩa, tên truy cập, vai trò, giá trị và trạng thái.
- [ ] Kiểm tra luồng web chỉ bằng bàn phím và xác minh tiêu điểm hiển thị.
- [ ] Kiểm tra khả năng phóng to văn bản và thu phóng trình duyệt, bao gồm mức 200%.
- [ ] Kiểm tra bằng trình đọc màn hình có sẵn trên các nền tảng được hỗ trợ.
- [ ] Xác minh lỗi và cập nhật trạng thái động được liên kết với điều khiển liên quan và thông báo phù hợp.
- [ ] Xác minh trạng thái không chỉ được truyền đạt bằng màu sắc hoặc âm thanh.
- [ ] Kiểm tra cách quản lý tiêu điểm của hộp thoại, menu và popover.
- [ ] Kiểm tra chế độ giảm chuyển động và tránh hoạt ảnh không cần thiết.
- [ ] Xác minh cảnh báo trên thiết bị có nội dung hiển thị tương đương và vẫn dễ hiểu sau khi âm thanh kết thúc.
- [ ] Rà soát văn bản LCD, nút vật lý, dấu hiệu nhận biết ngăn chứa và mẫu còi trong điều kiện ánh sáng, tiếng ồn thực tế.
- [ ] Kiểm tra ảnh, sơ đồ và video trong tài liệu có văn bản thay thế, phụ đề hoặc bản chép lời hữu ích.

## Hướng dẫn kiểm thử

### Web

Sử dụng công cụ kiểm tra khả năng truy cập của trình duyệt để kiểm tra tự động, sau đó kiểm thử thủ công bằng bàn phím và trình đọc màn hình. Công cụ tự động có thể phát hiện một số vấn đề về cấu trúc và tên điều khiển, nhưng không thể chứng minh một quy trình dễ hiểu hoặc dễ sử dụng.

Ưu tiên kiểm tra các luồng sau:

1. Đăng nhập và khôi phục tài khoản
2. Tạo và chỉnh sửa lịch uống thuốc
3. Cấu hình thiết bị và ngăn chứa
4. Xem trạng thái nhả thuốc và tiến trình lịch
5. Đọc thông báo và lịch sử thông báo
6. Xử lý hộp thoại xác nhận, xác thực và lỗi

### Di động

Kiểm tra bằng VoiceOver và TalkBack trên các thiết bị được hỗ trợ. Xác minh thứ tự đọc của trình đọc màn hình, nhãn điều khiển, khả năng thay đổi cỡ chữ động, kích thước vùng chạm, hành vi tiêu điểm và khả năng truy cập nội dung cũng như thao tác của thông báo.

### Firmware và phần cứng

Thực hiện kiểm tra trực tiếp đối với:

- Khả năng đọc LCD trong điều kiện thiếu sáng và ánh nắng trực tiếp
- Cỡ chữ, độ tương phản và góc quan sát
- Khả năng nhận biết và thao tác với nút nhấn
- Khả năng nghe còi và phân biệt các mẫu âm thanh
- Khả năng nhận biết rõ ràng các ngăn chứa bằng hình ảnh và thao tác vật lý
- Phản hồi khi nhả thuốc, lấy thuốc hoặc đồng bộ thất bại
- Hành vi an toàn và dễ hiểu khi người dùng bỏ lỡ lời nhắc

Khi khả thi, hãy kiểm thử với người đại diện cho nhóm người dùng dự kiến. Việc chỉ đánh giá trên bàn làm việc không thể phản ánh đầy đủ khả năng tiếp cận về mặt vật lý.

## Nội dung và phương tiện

- Sử dụng văn bản liên kết mô tả rõ mục đích thay vì các cụm từ như “bấm vào đây”.
- Cung cấp văn bản thay thế ngắn gọn cho hình ảnh mang thông tin; dùng văn bản thay thế rỗng cho hình ảnh chỉ có tính trang trí.
- Thêm phụ đề và bản chép lời cho video hướng dẫn hoặc video minh họa khi có lời nói hay âm thanh mang thông tin.
- Không chỉ dựa vào sơ đồ, ảnh chụp màn hình hoặc mã màu để giải thích cách thiết lập, sử dụng thuốc hoặc hành vi an toàn.
- Viết hướng dẫn bằng câu ngắn, trực tiếp và giải thích thuật ngữ kỹ thuật khi cần thiết.
- Khi báo cáo rào cản về khả năng truy cập, hãy nêu ứng dụng hoặc thiết bị bị ảnh hưởng, nền tảng và phiên bản, công nghệ hỗ trợ (nếu sử dụng), các bước tái hiện và hành vi mong đợi so với thực tế. Không đưa thông tin thuốc cá nhân hoặc nhạy cảm vào báo cáo.

## Tiêu chuẩn và giới hạn

Đối với nội dung web, dự án sử dụng **WCAG 2.2 cấp độ AA** làm mục tiêu thiết kế và kiểm thử. Giao diện di động cũng cần tuân theo hướng dẫn về khả năng truy cập tương ứng của Android và iOS. Yêu cầu đối với thiết bị nhúng cần được đánh giá trong bối cảnh màn hình và bộ điều khiển vật lý.

Các mục tiêu này không có nghĩa Rozumari đã được chứng nhận hoặc tuân thủ đầy đủ. Khả năng truy cập cần được rà soát liên tục khi giao diện và phần cứng thay đổi. Vì hệ thống phục vụ các tác vụ liên quan đến thuốc, hành vi quan trọng đối với an toàn cũng cần được đánh giá cùng người dùng dự kiến và người chăm sóc. Giao diện dễ tiếp cận tự nó không đảm bảo việc nhả thuốc chính xác, tuân thủ lịch uống thuốc hoặc sử dụng lâm sàng an toàn.
