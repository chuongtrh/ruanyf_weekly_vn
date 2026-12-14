# Tuần san 421 — Cơn sốt làm giàu nhờ AI

- Số: 421
- Tên gốc: 科技爱好者周刊（第 421 期）：AI 的疯狂造富
- Phát hành: 27/11/2026
- Tổng hợp: 14/12/2026
- Nguồn: [Blog chính thức](https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html) · [Markdown gốc](https://github.com/ruanyf/weekly/blob/master/docs/issue-421.md)

## Mục lục
- [Tổng quan và luận điểm](#tổng-quan-và-luận-điểm)
- [Tin nổi bật](#tin-nổi-bật)
- [Bài đọc và AI](#bài-đọc-và-ai)
- [Công cụ và tài nguyên](#công-cụ-và-tài-nguyên)
- [Hình ảnh và bài trích đọc](#hình-ảnh-và-bài-trích-đọc)
- [Nhận định và kết luận](#nhận-định-và-kết-luận)

## Tổng quan và luận điểm

Tác giả lấy câu chuyện Anthropic và quyền chọn của nhân viên làm ví dụ về sức mạnh của tăng trưởng doanh nghiệp. Ông dẫn [ước tính Andrew Benson](https://x.com/AndrewBenson/status/2123030711489773996) và [bình luận Noah Smith](https://www.noahpinion.blog/p/ai-people-are-very-very-very-very). Các số liệu định giá, niêm yết và tài sản trong bài chưa được xác minh qua hồ sơ tài chính độc lập; không coi là sự kiện đã kiểm chứng.

**Phân tích bổ sung:** Quyền chọn cho phép mua cổ phần ở mức giá xác định, nhưng giá trị thực nhận phụ thuộc vesting, pha loãng, thuế và thanh khoản. Ví dụ giả định 20.000 quyền mua giá 2 USD, giá thị trường 80 USD, chênh lệch trước thuế là 1,56 triệu USD. Nếu giá thị trường thấp hơn giá thực hiện, quyền chọn có thể vô giá trị. Lựa chọn công ty tăng trưởng có thể đem lại lợi ích phi tuyến, nhưng chọn đúng doanh nghiệp trước khi thành công khó hơn nhiều so với nhìn lại. Không thể suy ra quy luật gia nhập hai năm trước IPO từ một trường hợp.

[Wikimedia](https://diff.wikimedia.org/2026/11/19/the-new-era-of-wikimedia-traffic-thinking-beyond-pageviews/) được dẫn về lượng truy cập của người thật. Phân tích: trợ lý trả lời trực tiếp có thể làm giảm lượt nhấp vào nguồn; website vẫn có giá trị xây dựng uy tín, cộng đồng và quan hệ khách hàng. Cần đo người đọc quay lại và chuyển đổi, không chỉ lượt xem.

[Bảng MEI](https://git-aarvin.github.io/mei/) tổng hợp 17 bộ đánh giá lập trình. Thứ hạng chỉ có ý nghĩa trong phạm vi phương pháp và thời điểm đo. Với kho mã thực tế, nên đo tỷ lệ nhiệm vụ được nghiệm thu, lỗi hồi quy, chi phí và thời gian review thay vì chọn mô hình chỉ theo thứ hạng.

## Tin nổi bật

- [Signal](https://signal.org/blog/protecting-your-privacy/): bảo vệ nội dung khỏi một số cơ chế chụp màn hình. Mã hóa đường truyền không ngăn mọi hành vi thu thập tại thiết bị đầu cuối; không suy rộng tính năng cho mọi hệ điều hành.
- [Truyền thông hấp dẫn](https://news.uq.edu.au/2026-11-uq-researchers-send-unblockable-message-using-gravity): thí nghiệm truyền tín hiệu bằng thay đổi phân bố khối lượng. Tốc độ và độ nhạy thiết bị là giới hạn lớn, chưa phải giải pháp mạng thực dụng.
- [Chuột đeo ngón tay](https://www.kocpc.com.tw/archives/704257): thiết kế nhỏ gọn; cần thử độ chính xác, sự thoải mái và khả năng thao tác lâu.

## Bài đọc và AI

1. [Scott Aaronson](https://scottaaronson.blog/?p=10379): phản ứng trước tiến bộ AI trong toán học. Phân biệt lời giải, chứng minh kiểm tra được và hiểu biết của con người. Tin đồn phá RSA chưa phải bằng chứng.
2. [Giao dịch Polymarket](https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/): bài phân tích giao dịch liên quan Jensen Huang. Dữ liệu công khai giúp truy vết nhưng không chứng minh động cơ hay thông tin nội bộ.
3. [SSH và Bitwarden](https://jola.dev/posts/you-cant-afford-ssh-keys-disk): giảm số bản sao khóa riêng trên đĩa. Vẫn cần bảo vệ phiên agent, kho mật khẩu và giới hạn quyền truy cập.
4. [Unsloth và Qwen](https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth): chạy mô hình cục bộ với tối ưu bộ nhớ. Ví dụ lý thuyết mô hình 8 tỷ tham số cần khoảng 16 GB trọng số FP16 hoặc 4 GB ở 4 bit, chưa tính bộ nhớ đệm và dữ liệu trung gian.
5. [CSS Mixin](https://patrickbrosset.com/articles/2026-11-25-the-beauty-of-css-mixins/): tái sử dụng nhóm quy tắc giao diện. Kiểm tra trạng thái tiêu chuẩn và hỗ trợ trình duyệt trước khi triển khai.
6. [Gọi hàm JS không ngoặc](https://blog.ikaes.de/yet-another-way-to-invoke-functions-without-parentheses/): khám phá cú pháp ngôn ngữ; ưu tiên khả năng đọc trong mã nghiệp vụ.

## Công cụ và tài nguyên

| Công cụ | Ứng dụng |
| --- | --- |
| [Ladybird](https://ladybird.org/) | Trình duyệt có bộ máy độc lập, cần theo dõi độ tương thích. |
| [PenGPT](https://greydanus.github.io/2026/11/12/pengpt/) | Sinh chữ viết tay và phác thảo. |
| [ScreenPlay](https://gitlab.com/kelteseth/ScreenPlay) | Hình nền động. |
| [Plasmo](https://github.com/PlasmoHQ/plasmo) | Khung xây tiện ích trình duyệt. |
| [Trace](https://github.com/lxyeternal/Trace) | Theo dõi sử dụng ứng dụng Mac; lưu ý dữ liệu riêng tư. |
| [Uptime Polaris](https://github.com/XingLingQAQ/UptimePolaris) | Giám sát dịch vụ, cảnh báo. |
| [GuestPass](https://github.com/fengyiqicoder/guestpass) | Chia sẻ phiên coding agent; cần kiểm soát xác thực và quyền thực thi. |
| [vl](https://github.com/foursmith/vl) | Trải nghiệm IDE trong terminal. |
| [Locus](https://github.com/sao-coding/locus) | Quản trị cơ sở dữ liệu Windows. |
| [TabRetake](https://github.com/gnawbit/tabretake) | Tự động quay video thao tác web, hữu ích khi cập nhật sản phẩm. |
| [AllInOneIME](https://github.com/MicroZ-LLC/AllInOneIME) | Bộ gõ Mac tích hợp AI. |

Tài nguyên: [phục dựng Viên Minh Viên](https://github.com/Ivan666jjj/yuanmingyuan-restoration), [Ohmwork](https://github.com/linjiejim/ohmwork) học điện tử, [Deflate X-Ray](https://hrih.si/projects/deflate-xray/) trực quan hóa nén dữ liệu, [Small San Francisco](https://smallsf.com/) bản đồ điểm ảnh.

## Hình ảnh và bài trích đọc

[SpaceX](https://www.kadoa.com/companies/insights/spacex-europe-payload): cần tách tải trọng nội bộ Starlink khỏi thị trường thương mại. [Phân loại kiểm thử](https://alperenkeles.com/posts/vocab-for-testing/): kiểm thử chức năng không thay thế hiệu năng, bảo mật và tương thích. Ví dụ API thanh toán tính tiền đúng vẫn có thể thất bại dưới tải cao. [A321XLR](https://simpleflying.com/airbus-a321xlr-often-stuck-climbing-1st-few-hours-flight/): thay đổi độ cao hành trình theo trọng lượng và nhiên liệu; không suy ra bay thấp luôn tiết kiệm hơn.

## Nhận định và kết luận

Diễn giải các ý được dẫn: [3Blue1Brown](https://www.youtube.com/watch?v=zqzk43bSdDI) đặt câu hỏi về chứng minh máy kiểm tra được nhưng người khó hiểu; [Situational Awareness](https://situational-awareness.ai/) nói về lợi thế tiếp cận xu hướng; [Smart People Use Tools](https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools) phân biệt khuếch đại năng lực và giao phó tư duy; [Hardware Is Software](https://unchartedterritories.tomaspueyo.com/p/hardware-is-software) bàn về nguyên liệu khi chi phí trí tuệ giảm; [AI as a Lifestyle Choice](https://grahamdumpleton.me/posts/2026/11/ai-as-a-lifestyle-choice/) nhấn mạnh cải tiến và kiểm chứng mã.

**Bình luận:** Ưu tiên thử TabRetake để giảm công việc giới thiệu sản phẩm lặp lại, Uptime Polaris để giám sát, và thẩm định bảo mật GuestPass trước khi cấp quyền. Giá trị dài hạn của kỹ sư là hiểu nhu cầu, kiểm chứng kết quả và vận hành đáng tin cậy. Không đánh đồng tốc độ tạo mã với giá trị kinh tế.

**Giới hạn:** Đọc Markdown gốc và truy cập blog chính thức; các nguồn phụ chưa được kiểm chứng độc lập toàn bộ. Đây là ghi chú tổng hợp và phân tích, không phải bản dịch toàn văn.
