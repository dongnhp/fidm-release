# FIDM Download Helper — Privacy Policy

Effective date: 2026-11-27

FIDM Download Helper ("the extension") connects your browser to FIDM, a download manager that runs on your own computer.

## What the extension accesses

To hand a download over to FIDM, the extension reads:

- the address (URL) of files you download, video/audio streams (HLS `.m3u8`, DASH `.mpd`) on the page you are viewing, and links you choose with "Download with FIDM" / "Download all links with FIDM";
- the address and title of the current tab (used as the referrer and file name);
- the website's cookies for the download address, and the request headers/form data of downloads started by a form (so downloads that need you to be logged in keep working);
- the capture settings it receives from FIDM (file types to capture, excluded sites, minimum size), plus the last FIDM connection status and a short diagnostic log of the last 40 events, all kept in the browser's local extension storage on your computer.

## Where the data goes

This data is sent **only** to the FIDM application installed on the same computer, through the browser's native messaging channel (`org.freeidm.host`). The extension does not send any data to the developer or to any other server, does not use analytics or advertising, and does not sell or share data with anyone.

The FIDM application then downloads the file directly from the website you chose, exactly as the browser would. FIDM stores its settings and download history only on your computer. It contacts other servers only to download what you asked for, and, if enabled, to check for FIDM updates and to download/update its helper tools (ffmpeg, yt-dlp).

If FIDM is not running or not installed, the browser downloads the file itself and nothing is sent anywhere.

## Your choices

You can choose which file types are captured and exclude websites in FIDM's Options, hold the Alt key while clicking a link to let the browser download it instead, or remove the extension at any time. FIDM keeps its settings and history in `%APPDATA%\FIDM` (and helper tools in `%LOCALAPPDATA%\FIDM`); you can delete these folders after uninstalling FIDM.

## Contact

Questions about this policy: open an issue at https://github.com/dongnhp/fidm-release/issues

---

# FIDM Download Helper — Chính sách quyền riêng tư

Ngày hiệu lực: 2026-11-27

FIDM Download Helper ("tiện ích") kết nối trình duyệt với FIDM, trình quản lý tải chạy trên chính máy tính của bạn.

## Tiện ích truy cập những gì

Để chuyển lượt tải sang FIDM, tiện ích đọc:

- địa chỉ (URL) của tệp bạn tải, luồng video/âm thanh (HLS `.m3u8`, DASH `.mpd`) trên trang đang xem, và các link bạn chọn bằng "Tải bằng FIDM" / "Tải tất cả link bằng FIDM";
- địa chỉ và tiêu đề của tab hiện tại (dùng làm trang giới thiệu và tên tệp);
- cookie của trang web cho địa chỉ tải, cùng header/dữ liệu form của lượt tải bắt đầu từ một form (để các lượt tải cần đăng nhập vẫn chạy);
- cài đặt bắt link nhận từ FIDM (loại tệp cần bắt, trang loại trừ, kích thước tối thiểu), cùng trạng thái kết nối FIDM gần nhất và nhật ký chẩn đoán 40 sự kiện gần nhất, tất cả lưu trong bộ nhớ tiện ích của trình duyệt trên máy bạn.

## Dữ liệu được gửi đi đâu

Dữ liệu trên **chỉ** được gửi tới ứng dụng FIDM cài trên cùng máy tính, qua kênh native messaging của trình duyệt (`org.freeidm.host`). Tiện ích không gửi dữ liệu cho nhà phát triển hay bất kỳ máy chủ nào khác, không dùng công cụ thống kê hay quảng cáo, không bán hay chia sẻ dữ liệu với ai.

Sau đó FIDM tải tệp trực tiếp từ trang web bạn chọn, giống như trình duyệt. FIDM chỉ lưu cài đặt và lịch sử tải trên máy của bạn. FIDM chỉ kết nối tới máy chủ khác để tải thứ bạn yêu cầu và, nếu được bật, để kiểm tra bản cập nhật FIDM và tải/cập nhật công cụ hỗ trợ (ffmpeg, yt-dlp).

Nếu FIDM không chạy hoặc chưa cài, trình duyệt tự tải tệp và không có dữ liệu nào được gửi đi.

## Lựa chọn của bạn

Bạn có thể chọn loại tệp cần bắt và loại trừ trang web trong Options của FIDM, giữ phím Alt khi bấm link để trình duyệt tự tải, hoặc gỡ tiện ích bất cứ lúc nào. FIDM lưu cài đặt và lịch sử trong `%APPDATA%\FIDM` (công cụ hỗ trợ trong `%LOCALAPPDATA%\FIDM`); có thể xóa các thư mục này sau khi gỡ FIDM.

## Liên hệ

Câu hỏi về chính sách này: tạo issue tại https://github.com/dongnhp/fidm-release/issues
