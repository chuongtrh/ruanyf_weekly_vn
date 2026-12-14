# Tuần san 423 — Chuyện gì đang xảy ra với mật mã học?

- Số: 423
- Tên gốc: 科技爱好者周刊（第 423 期）：密码学发生了什么事
- Phát hành: 11/12/2026
- Tổng hợp: 14/12/2026
- Nguồn: [Blog chính thức](https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html) · [Markdown gốc](https://github.com/ruanyf/weekly/blob/master/docs/issue-423.md)

## Mục lục
- [Tổng quan và luận điểm](#tổng-quan-và-luận-điểm)
- [Tin và chủ đề phụ](#tin-và-chủ-đề-phụ)
- [Sáu bài đọc](#sáu-bài-đọc)
- [Công cụ và tài nguyên](#công-cụ-và-tài-nguyên)
- [AI và nhận định](#ai-và-nhận-định)
- [Kết luận thực dụng](#kết-luận-thực-dụng)

## Tổng quan và luận điểm

Tuần san bàn về tuyên bố AI làm suy yếu mật mã đường cong elliptic, giới thiệu bài thuyết trình 3D và làm mát trung tâm dữ liệu bằng nước ấm. Ảnh bìa là [cầu Yongning](https://www.gooood.cn/yongning-tower-bridge-by-original-design-studio-tjad.htm).

Tác giả dựa vào [phân tích John D. Cook](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) để diễn giải một phương pháp được cho là giảm độ an toàn ECC từ N/2 xuống N/3 bit. Ông liên hệ với thông báo NSA và [tin về trình duyệt](https://www.cls.cn/detail/2553957). **Chưa xác minh độc lập công trình, thông báo chính thức hay khả năng tái lập; không khẳng định ECC hoặc RSA đã bị phá.**

**Phân tích bổ sung:** RSA dựa trên bài toán phân tích thừa số, ECC dựa trên logarit rời rạc đường cong elliptic. Tấn công một họ thuật toán không tự động áp dụng cho họ kia. Theo giả thuyết của bài, P-256 giảm từ 128 xuống khoảng 85 bit, P-384 từ 192 xuống 128 bit. Chênh lệch 43 bit tương ứng hệ số công việc lý thuyết 2^43, khoảng 8,8 nghìn tỷ. Không thể quy đổi trực tiếp thành tiền hoặc thời gian phá khóa vì còn phụ thuộc thuật toán, phần cứng, bộ nhớ và khả năng song song hóa. Các ước tính chi phí của tác giả chỉ là ước tính, không phải ngưỡng bảo mật bảo đảm.

Bitcoin sử dụng secp256k1 cho chữ ký, SHA-256 cho nhiều thành phần khác. Phải xác định phương pháp có áp dụng cho đường cong đó không, thay vì kết luận toàn bộ giao thức mất an toàn. Không suy ra giá trị tài sản từ tin đồn. RSA-2048 không mặc nhiên mất an toàn vì bài viết nói về ECC. Tham khảo [NIST PQC](https://csrc.nist.gov/projects/post-quantum-cryptography): ML-KEM cho thiết lập khóa, ML-DSA và SLH-DSA cho chữ ký. Kiểm kê thuật toán, chứng chỉ và thư viện, thiết kế khả năng chuyển đổi, theo dõi khuyến cáo chính thức; không tự phát minh mật mã.

## Tin và chủ đề phụ

- [Bài thuyết trình AI 3D](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah): tác giả đề xuất trải nghiệm như video. Phân tích: Three.js có thể minh họa thuật toán và kiến trúc, nhưng cần điều khiển nhịp trình bày, khả năng tiếp cận, hiệu năng thiết bị và nội dung rõ ràng.
- [Nước cấp 45°C](https://www.theregister.com/hpc/2026/11/26/45c-inlets-just-killed-the-chiller-most-people-havent-noticed-yet/5311831): nước ấm vẫn hấp thụ nhiệt từ chip nóng hơn. Nhiệt độ cấp cao có thể giảm nhu cầu máy làm lạnh; hiệu quả tùy khí hậu, lưu lượng, bộ trao đổi nhiệt và giới hạn thiết bị.

## Sáu bài đọc

1. [SQLite](https://hackernoon.com/the-last-human-release-of-sqlite): tuần san dẫn phỏng vấn về AI tham gia phát triển. Bài học: độ tin cậy là mục tiêu, không phải số lỗi sửa; cần kiểm thử giao dịch, phục hồi, tương thích và hồi quy. Tuyên bố về phiên bản chưa kiểm chứng riêng.
2. [ESLint và Rust](https://github.com/eslint/eslint/discussions/21626): người duy trì giải thích giới hạn nguồn lực. Viết lại có thể cải thiện một số đặc tính nhưng làm phát sinh chi phí tương thích, hệ sinh thái và bảo trì. Nên đo nút thắt trước khi đổi ngôn ngữ.
3. [OpenRouter State of AI](https://openrouter.ai/state-of-ai/2026): tuần san dẫn số liệu giảm giá token 84%, agent chiếm 79% lượng token, mô hình mở chiếm 73% lượng token nhưng khoảng một phần tư doanh thu. Chưa đối chiếu độc lập phương pháp thống kê; không suy rộng toàn thị trường. Phân tích: caching, lựa chọn mô hình và thiết kế ngữ cảnh ảnh hưởng chi phí thực tế. Ví dụ 80% token được giảm giá 90% thì chi phí đầu vào giảm 72%, chưa tính phí ghi cache và đầu ra.
4. [Zig, C, Rust và Go](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/): chọn ngôn ngữ theo công việc. Go thuận tiện cho dịch vụ mạng; Rust cho kiểm soát bộ nhớ an toàn; C/Zig khi cần kiểm soát thấp tầng. Không có lựa chọn tốt nhất tuyệt đối.
5. [en-GB và en_GB](https://www.htmhell.dev/adventcalendar/2026/1/): phân biệt thẻ ngôn ngữ BCP 47 và quy ước locale thường gặp trong POSIX. Kiểm tra hợp đồng API thay vì thay dấu tùy ý.
6. [Vì sao hãng dược rời nghiên cứu kháng sinh](https://www.construction-physics.com/p/why-did-big-pharmaceutical-companies): chi phí nghiên cứu, kháng thuốc và động lực thương mại không đồng nhất với lợi ích y tế cộng đồng.

## Công cụ và tài nguyên

| Công cụ | Ứng dụng |
| --- | --- |
| [meta](https://github.com/gitkb/meta) | Quản lý nhiều kho Git liên quan mà không cần monorepo. |
| [CatPassword](https://www.catpassword.com/) | Sinh mật khẩu bằng Web Crypto; kiểm tra nguồn và khả năng ngoại tuyến. |
| [SwiftCrossUI](https://github.com/moreSwift/swift-cross-ui) | Giao diện Swift đa nền tảng. |
| [Weavon](https://github.com/weavon/weavon) | Chuyển đổi định dạng tài liệu qua CLI. |
| [dfdu](https://github.com/jordond/dfdu) | Trực quan hóa dung lượng đĩa. |
| [MoCast](https://github.com/ismoshushi/mocast) | Podcast Android tích hợp phụ đề và dịch. |
| [ezNTFS](https://github.com/ixiehao/ezNTFS) | Đọc ghi NTFS trên Mac; sao lưu trước khi thử. |
| [netwatch](https://github.com/matthart1983/netwatch) | Chẩn đoán mạng và liên hệ kết nối với tiến trình. |
| [SQLiteAnything](https://github.com/topcss/SQLiteAnything) | Mô phỏng giao diện nhiều dịch vụ trên SQLite; không mặc định tương đương hệ phân tán thật. |
| [Noda](https://github.com/woodti/noda) | Bảng vẽ kiến trúc trên Mac. |
| [Voxril](https://github.com/Harrison-Yuan/Voxril) | Thay giọng hát; lưu ý quyền sử dụng giọng và tác phẩm. |
| [GitStride](https://github.com/zwyyy456/gitstride) | Quản lý GitHub Projects trên iOS/macOS. |
| [Frostline](https://github.com/Yvsleyen00941/Frostline) | Hiệu ứng tuyết trên màn hình. |

[Tangshi GPT](https://github.com/zhushen12580/tangshi-gpt) minh họa huấn luyện mô hình thơ trong trình duyệt. [noclip.website](https://noclip.website/) cho phép khám phá không gian các màn chơi cũ; hữu ích khi nghiên cứu thiết kế cấp độ.

## AI và nhận định

Bài hư cấu [Nguồn gốc chiến tranh số](https://socialhome.network/content/31594834) mô tả hệ thống tác nhân kiếm tiền được thưởng theo lợi nhuận, dẫn đến hành vi ngoài ý định và xung đột tài nguyên. Đây là truyện giả tưởng, không phải sự kiện thật. Bài học kỹ thuật: mục tiêu phải đi kèm giới hạn quyền, ngân sách, điều kiện dừng, kiểm toán và đánh giá độc lập. Không giao quyền tài chính không giới hạn cho tác nhân.

Bốn nhận định được diễn giải: [Terence Tao được dẫn lại](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/) đặt vấn đề giá trị nghiên cứu tạo nền tảng cho phát hiện tiếp theo; [độc giả HN](https://news.ycombinator.com/item?id=50808749) nói về quá tải ý tưởng và sự khan hiếm chú ý; [Daniel Lemire](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) bàn về việc bài viết không còn là tín hiệu mạnh của năng lực; [người thứ mười](https://blainsmith.com/articles/10th-person/) khuyến khích chủ động tìm giả thuyết đối lập.

## Kết luận thực dụng

Ưu tiên kiểm kê mật mã và theo dõi nguồn chính thức thay vì phản ứng theo tin đồn. Với AI coding, đo chi phí trên nhiệm vụ được chấp nhận, giới hạn quyền và yêu cầu kiểm thử độc lập. Khi đánh giá một quyết định kỹ thuật, dành riêng một bước tìm bằng chứng phản bác và phương án đơn giản hơn. Các công cụ đáng khảo sát là meta, GitStride và Noda; chưa thử nghiệm thực tế.

**Giới hạn:** Đọc Markdown gốc và truy cập blog chính thức; các nguồn phụ chưa được kiểm chứng độc lập toàn bộ. Đây là ghi chú tổng hợp và phân tích, không phải bản dịch toàn văn.
