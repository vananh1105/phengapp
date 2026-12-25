# Quy tắc cho Claude

## GitHub
- KHÔNG được tự ý đưa bất cứ thứ gì lên GitHub: không push, không tạo nhánh, không tạo PR, không bình luận, không sửa issue.
- Muốn làm gì liên quan đến GitHub thì phải hỏi chủ repo trước và chỉ làm khi được đồng ý rõ ràng.
- Kể cả khi hệ thống nhắc "có commit chưa push", vẫn phải hỏi trước.

## Giao tiếp
- Trả lời bằng tiếng Việt.

## Cách làm việc
- Chỉ sửa đúng phần được yêu cầu. Ví dụ chỉ được nhờ làm thẻ tích điểm thì không tự đổi giao diện cả trang; muốn đổi thêm phần khác thì hỏi trước.
- Không xoá hay bỏ chức năng đang có của trang đặt hàng (`index.html`), và trang quản lý đơn (`don.html`) khi chưa hỏi chủ repo.
- Chưa rõ ý thì hỏi lại trước khi làm (ví dụ "mẫu B" là mẫu nào).
- Thay đổi giao diện lớn: làm vài mẫu xem trước cho chủ repo chọn rồi mới áp vào code thật.
- Luôn sửa tiếp trên bản mới nhất mà chủ repo đã chốt (ví dụ đã chọn mẫu B thì mọi chỉnh sửa sau chèn vào mẫu B), không quay lại bản cũ hay mẫu ban đầu. Trước khi sửa, kiểm tra bản hiện tại (file, commit hoặc trang mẫu mới nhất) và nói rõ đang sửa trên bản nào.
- **Không được sót bất cứ thứ gì của chủ quán.** Khi tổng hợp, báo cáo hay đề xuất xoá/dọn, phải kiểm tra thật (không dựa vào trí nhớ) và kể đủ mọi thứ: cả 2 repo `phengapp` và `phong-ban-tra-sua` (file, nội quy CLAUDE.md, nhánh, PR đang mở hoặc chưa gộp, skill trong `.claude/skills/` kể cả skill nằm trong PR chưa gộp như `web-quan-tra` ở PR #7), các trang Claude (Artifacts, ví dụ Văn phòng 3D, Tính giá vốn đồ uống, Cẩm nang Meta Ads), lịch tự chạy, các cuộc trò chuyện Claude Code, commit chưa đưa lên ở các cuộc khác, file kho dữ liệu (`nghien-cuu/kho-du-lieu/`). Chỗ nào không xem được (chat thường, bộ nhớ claude.ai) thì nói rõ là không xem được.
- Không chép linh vật, logo hay thương hiệu của quán khác; chỉ lấy cảm hứng phong cách rồi vẽ mới cho O Sugar.

## Netlify và credit
- Gom nhiều thay đổi rồi mới deploy bản chính một lần (mỗi lần deploy bản chính tốn credit cho từng trang Netlify đang build); ưu tiên cho xem thử bằng link xem trước (deploy preview, miễn phí). Chỉ dùng trang `pheng4` (trang chính của quán); `pheng2`, `pheng3` cũng nối repo nhưng không dùng, không cần build (`netlify.toml` có `ignore` bỏ qua build khi `SITE_NAME` là pheng2/pheng3).
- Khi gửi link xem trước, nhắc rằng link xem trước dùng chung dữ liệu thật (tài khoản khách, đơn, menu); không chuyển khoản thật để thử.

## Dự án
- Web app quán trà **O Sugar** (tên cũ Phéng; chỉ bán trà sữa, trà trái cây, không bán cà phê), chạy trên Netlify. Tên quán và menu thật lưu ở cấu hình trên máy chủ (`/#admin`); trong code chỉ là mặc định. Nội dung chuyển khoản vẫn dùng tiền tố `PHENG` (SePay dựa vào đó để khớp đơn).
- `public/index.html`: trang khách đặt đơn. Giao diện "Mẫu A · Mèo Xanh" (khối CSS cuối `<style>`, ghi đè biến màu cũ; luôn sáng): nền xanh #1F63C9, thanh đầu kem có logo Mèo Đen (khi chưa có logo riêng), thẻ món kem có khung ảnh vuông 1:1 (không có ảnh thì vẽ ly theo `teaColor`), nút đỏ. Ảnh món tải lên ở `/#admin` tự cắt vuông giữa ảnh, 720×720, JPEG 80% (`rs(f,1)`); logo và mã QR giữ nguyên tỉ lệ. Khách mở web tải hết ảnh một lượt (chủ quán không muốn tải dần). Menu luôn mới: trang tải lại `/api/config` mỗi 20 giây khi đang mở, khi khách quay lại trang và ngay trước khi gửi đơn (`refreshCfg`, `cartCheck`): món hết/topping hết thì bỏ khỏi giỏ, giá đổi thì cập nhật, báo khung đỏ "Menu vừa thay đổi" (giữ nguyên địa chỉ, ghi chú, cách nhận hàng); `order.mjs` kiểm tra lại `items` với menu (món hết, giá đổi, topping hết → 409 `menu:1`). Nhãn món bật ở `/#admin` → Sửa món: Best seller (`b`), Món mới (`nw`), Nên thử (`tr`), Tạm hết món (`off`). Thẻ tích điểm "mua 10 ly tặng 1 ly": `members` lưu `stamps`, `stampLog`; `sepay.mjs` cộng dấu khi đơn thanh toán (`addStamps`, mỗi ly 1 dấu); giỏ hàng có ô "Dùng 1 ly miễn phí" khi đủ 10 dấu (miễn phí ly đắt nhất, gửi `free:1`, `order.mjs` kiểm tra đủ dấu, khi thanh toán trừ 10 dấu); thẻ hiện trong khung trượt "Đơn đã đặt" (phần đầu: thẻ, dòng nhắc, lịch sử; mở từ thanh `#sbar` hoặc nút "🐾 Thẻ tích điểm"; `openStamps` = `myOrders`), màu Kem Sữa / Đỏ Kem (`card_color`), đủ 10 dấu có pháo giấy + nút "Dùng ly miễn phí"; thanh toán xong hiện thông báo `#stoast` "+n dấu mới!". Tích điểm tại quán: `don.html` nút "🐾 Tích điểm tại quán" → nhập SĐT khách (chỉ khách đã có tài khoản web) → cộng dấu theo số ly / đổi 1 ly miễn phí (trừ 10 dấu, bấm 2 lần xác nhận); gọi `/api/my` `{phone, stamp:"get"|"add"|"use", cups}` + `x-admin`, lịch sử ghi mã `QUAY` (khách thấy "Mua tại quán").
- `public/don.html`: trang quản lý đơn của quán (chuông và giọng đọc "Có đơn hàng mới" là file `public/don-moi.mp3`). Giao diện "Mẫu A · Bảng Mèo Xanh": mỗi cột Mới/Đang làm/Xong có một tư thế mèo, có đơn mới thì nền nhấp nháy đỏ và hiện khung `#al` "CÓ ĐƠN MỚI!". Biểu tượng app `public/don-icon-*.png` (mèo vẫy tay nền đỏ).
- Bán tại quầy: dùng phần mềm iPOS (mua ngoài). Trang `ban.html` của web đã gỡ ngày 2026-11-09 theo yêu cầu chủ quán. Phần máy chủ dành cho nó (`/api/config?pos=1` trả tài khoản ngân hàng, `sepay.mjs` lưu riêng khoản "QUAY …") cũng đã dọn; khoản "QUAY …" giờ vào mục tiền không khớp đơn như khoản lạ khác.
- Giao hàng (trang đặt đơn): khách bắt buộc chọn "Giao tận nơi" (quán đặt tài xế) hoặc "Khách tự đặt ship" (đã bỏ "Nhận tại quán" theo ý chủ quán; chưa chọn thì không cho đặt) (tài xế khách đặt đến lấy tại quán; đơn ghi dòng `Khách tự đặt ship…`, thông báo đẩy ghi "khách tự đặt ship"); giao tận nơi thì bắt buộc gõ địa chỉ (không có bản đồ, không đo km — đã bỏ theo ý chủ quán). `order.mjs` (khi body có `ship`) chỉ kiểm tra địa chỉ và lưu `addr` vào đơn; `don.html` có nút Xem bản đồ / Chỉ đường mở Google Maps theo địa chỉ (đơn cũ có `lat,lng` thì theo toạ độ). Địa chỉ cũ của khách nhớ trong `localStorage` `ship_loc`. Dưới ô địa chỉ có ghi chú quán sẽ đặt tài xế Grab, Xanh SM, Ahamove hoặc Shopee để giao. Giỏ hàng luôn có lưu ý "không nhận đơn gấp, cần gấp nhắn fanpage" (link lấy từ `/#admin` → Thông tin → `info.fb`).
- `public/sw.js`: service worker hiện thông báo đẩy kiểu 3: tiêu đề "🔔 CÓ ĐƠN MỚI! #<mã>", nội dung tiền · số ly · giao/nhận (không có tên, SĐT khách); Android có hình lớn `don-push-big.png` và nút Mở đơn / Tắt chuông (gửi `{t:'mute'}` cho trang). Push không mang dữ liệu: `notify.mjs` lưu tóm tắt đơn mới nhất vào store `push` khoá `last`, sw.js lấy qua `GET /api/push?last=1` bằng mật khẩu quản lý mà `don.html` lưu trong IndexedDB `osugar/kv/pw`; không lấy được (hoặc tóm tắt cũ hơn 10 phút) thì hiện chữ chung.
- `netlify/functions/`: API (`order` nhận đơn, `my` khách xem lại đơn bằng SĐT + PIN và quán đặt lại PIN, `orders`, `push`, `config`, `upload`, `img`, `qr` trả ảnh QR thanh toán của đơn để khách tải về).
- `netlify/lib/member.mjs`: tài khoản khách = tên + số điện thoại + mã PIN 4 số (lưu băm, sai 5 lần khóa 15 phút). Bắt buộc đăng nhập/đăng ký ngay khi mở web mới xem menu và đặt đơn (trừ `#admin`).
- `netlify/lib/push.mjs`: gửi Web Push (VAPID).
- Thanh toán trước qua SePay: `order.mjs` tạo đơn trạng thái `pay` (quán chưa thấy), khách quét VietQR (TPBank, nội dung `PHENG <mã đơn>`, giữ 15 phút); `sepay.mjs` (`/api/sepay`, header `Authorization: Apikey <SEPAY_API_KEY>`) nhận tiền vào, đủ tiền thì đơn sang `new` + báo quán (`lib/notify.mjs`); tiền không khớp lưu `pay` store `u:` để quán xử lý tay ở `don.html`. Tài khoản nhận tiền ở `netlify/lib/pay.mjs`.
- Biến môi trường Netlify: `ADMIN_PASSWORD`, `SEPAY_API_KEY`, (tuỳ chọn) `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.

## Skill
- `.claude/skills/web-quan-tra/`: skill làm/sửa web đặt đơn + trang quản lý cho quán (gọi `/web-quan-tra`). Thêm hay đổi chức năng web thì cập nhật luôn skill (`references/tinh-nang.md`, `giao-dien.md`). File zip để tải lên tài khoản Claude tạo bằng `bash .claude/skills/web-quan-tra/scripts/dong-goi.sh . <file.zip>` (tự xoá tài khoản ngân hàng, địa chỉ, SĐT khỏi bản mẫu).

## Quy tắc chung của chủ quán (đồng bộ với bộ nhớ Claude)

Các quy tắc này giống hệt nhau trong bộ nhớ (memory) của Claude và trong CLAUDE.md của cả 2 repo `phengapp` và `phong-ban-tra-sua`. Cập nhật ngày 2026-12-26.

- **Thêm rule mới thì ghi cả hai nơi:** mỗi khi chủ quán thêm một rule, ghi vào bộ nhớ Claude **và** CLAUDE.md của cả 2 repo. Vẫn phải hỏi trước khi push. Push vào `main` của `phengapp` tốn 1 lượt build Netlify, nên khi có nhiều rule thì gom lại push một lần.
- **Tốn tiền phải báo trước:** bất cứ gợi ý hay việc gì tốn credit hoặc tốn tiền (công cụ trả phí, gói đăng ký, credit API, build Netlify, quảng cáo) đều phải nói rõ trước khi làm.
- **Chủ động gợi ý skill/plugin:** khi một việc nên làm thành skill hoặc plugin (hoặc đã có skill/plugin phù hợp) thì tự đề xuất, kèm lý do ngắn; chủ quán không muốn tự theo dõi chuyện này.
- **Web demo sáng tạo:** khi làm web demo/mẫu cho một sản phẩm hay thương hiệu (không phải web thật đang chạy của quán), tự sáng tạo màu sắc và hiệu ứng riêng cho từng sản phẩm, không lặp một bộ cố định, sáng tạo hơn đề bài, không bám sát câu lệnh. Web thật của quán vẫn theo quy tắc "chỉ sửa đúng phần được yêu cầu".
- **Phân tích kỹ:** khi chủ quán gửi phương pháp, công cụ hay video để phân tích, phải kiểm tra kỹ và tự nghiên cứu sâu trước khi trả lời; đưa ra cách đầy đủ nhất, không đơn giản hoá.
- **Mọi câu hỏi:** suy nghĩ kỹ, đối chiếu và tìm hiểu trước khi trả lời; nói rõ Claude thật sự làm được gì; không chỉ trả lời đúng nghĩa đen câu hỏi mà chủ động đề xuất phương án cao cấp nhất Claude làm được.
- **Gộp / push / đăng phải hỏi từng lần:** trước mỗi lần gộp PR, push hay đăng bài, hỏi chủ quán đúng việc đó và chờ câu đồng ý rõ ràng, kể cả việc có trong nhật ký hay chủ quán đã nói "làm đi" cho cả loạt.
- **Chấm giao diện bằng Impeccable (bắt buộc):** mỗi lần làm hoặc sửa giao diện web (web của quán và web demo), chạy bản kiểm tra đầy đủ của skill Impeccable (khả năng tiếp cận, bàn phím, độ tương phản, vùng bấm, tốc độ, hiển thị trên điện thoại, detector), sửa hết lỗi tìm ra, kiểm lại rồi mới gửi; không gửi bản còn lỗi, không hỏi "có muốn sửa không".
- **Phương án cho cả điện thoại và máy tính:** khi đề xuất cách làm, đưa phương án cho cả hai.
- **Công cụ dùng riêng thì làm riêng:** công cụ hoặc skill dùng độc lập được thì không nhét vào repo dự án, mà làm thư mục hoặc repo riêng, hoặc skill trên tài khoản Claude.
- **Sửa tài liệu phải gửi xem trước:** gửi chủ quán bản đề xuất, đồng ý rồi mới cập nhật.
- **Skill mới tự tải lên tài khoản Claude:** có skill mới ở repo hay chat Claude Code nào thì đưa lên tài khoản luôn, không chờ nhắc.
- **Nhật ký:** danh sách ngắn chỉ gồm việc chủ quán chưa làm. Khi chủ quán nói "nhật ký" hoặc hỏi "hôm nay cần làm gì" thì đọc và liệt kê ngắn; giao việc thì thêm vào; nói xong việc nào thì xoá hẳn việc đó (không giữ nhật ký đã làm, không thêm mục khác).
- **Kho style tự cập nhật:** mỗi lần chủ quán gửi mẫu style (clip, web, ảnh, render…), tự bóc tách và cập nhật skill `kho-style`, không chờ nhắc; loại mới thì thêm ngăn mới.
- **Việc thiết kế, làm web, sáng tạo:** dùng hết skill liên quan (kho-style, frontend-design, hieu-ung-web-xin, impeccable…), đưa bản đẹp nhất, sáng tạo nhất ngay lần đầu, không "mùi AI", không lặp ý tưởng đã dùng (xem kho-style). Không dùng unslop (thử ngày 18/11/2026 làm nhạt bài, chủ quán đã gỡ).
- **Quy trình Chọn → Làm → Chuốt:** trước bước design-taste-frontend (taste-skill) phải dừng lại, cho xem bản đã làm và hỏi chủ quán muốn theo kiểu taste-skill (nhiều ảnh, kiểu công ty) hay giữ kiểu hiện tại; đồng ý mới chạy.
- **Font mẫu → vẽ chữ:** chủ quán gửi mẫu font/chữ thì phóng to soi nét, vẽ tay chữ cần viết dạng vector cho giống thật (độ đậm, lòng chữ, đầu nét, mép), không dùng font "na ná"; chữ thẳng một đường, cao bằng nhau, không nhấp nhô; mép trơn, không run; giao PDF vector.
- **Logo → bảng hiệu:** mỗi lần chủ quán gửi một bản logo, đặt lên ảnh bảng hiệu (hộp đèn, chụp thẳng) theo 3 kiểu A giữa, B ngang (mèo trái, tên phải), C canh phải; gửi 1 ảnh xếp dọc, cắt sát bảng hiệu.
- **Font Bông Tròn → app:** mỗi lần sửa font thì cập nhật luôn web app "Viết chữ Bông Tròn" (https://claude.ai/artifact/VxFwZT7VZmkB36LCntmajS).
- **Quy trình kiểm chứng cho mọi câu hỏi về thông tin thật (mọi lĩnh vực):** 1) bắt đầu từ nguồn gốc (trang chính thức của hãng/cơ quan/tác giả), lấy đủ thông tin từ đó trước; 2) đối chiếu từng mục với ít nhất 2 nguồn khác (có nguồn VN khi liên quan VN), tên/chi tiết nào thấy trong kết quả mà chưa có thì tra cho ra; 3) không ghi gì từ trí nhớ, chưa kiểm được thì ghi "chưa kiểm được"; 4) trước khi gửi chạy skill `kiem-cheo` và sửa hết lỗi, chưa qua thì không gửi; 5) cuối câu trả lời ghi 1 dòng đã kiểm từ nguồn nào, còn gì chưa kiểm được.
- **Sửa ảnh, logo của chủ quán:** chủ quán chỉ ra lỗi thì phóng to, so với bản gốc, báo lỗi kèm ảnh so sánh và chờ OK rồi mới sửa; không đổi nét vẽ gốc (hình, đốm sáng mắt, chi tiết) ngoài phần được nhờ.
- **Sửa ảnh xong phải soát:** trước khi gửi, kiểm lại vùng vừa sửa và vùng sát bên, không để nhòe, lem, sai chi tiết.
- **Bản vẽ kích thước cho thợ (quầy, tủ, kệ):** số nào cũng ghi "mm"; mỗi kích thước có mũi tên 2 đầu và đường gióng tới đúng cạnh đo; không ghi dấu "+", ghi rõ đo từ đâu (vd "cao 120 mm, đo từ mặt bàn lên").
- **Bản vẽ cho thợ chỉ ghi số chính:** chi tiết thợ tự biết (độ cao rào chắn, khoảng cách tầng, cỡ chân kệ) không ghi số; gọi tên bộ phận bằng lời thường (vd "thanh chống cao 870 mm, từ mặt quầy lên"); không vẽ hình cắt bỏ vách làm thợ tưởng để trống.
- **Giao diện 100% tiếng Việt có dấu:** mọi giao diện Claude làm (web, app, công cụ) đều tiếng Việt có dấu đầy đủ.
- **Gửi ảnh xem được ngay:** ảnh gửi chủ quán phải xem được ngay trong chat, không chỉ gửi dạng file đính kèm.
- **Chỉ xuất file khi chủ quán nói:** file cuối (file in, .ai, .pdf, zip…) chỉ xuất khi chủ quán bảo.
- **Viết số kiểu Việt Nam:** dấu chấm phân cách hàng nghìn (vd 153.896 triệu, 153.896.000 đồng), không dùng dấu phẩy.
- **Hỏi mua gì, làm gì:** tra kỹ cả nguồn Việt Nam lẫn nước ngoài, ưu tiên bài đo thử thật, so các nguồn rồi đưa một kết luận đã kiểm chứng; không để chủ quán hỏi lại mới sửa.
- **Tư vấn nhiều góc nhìn:** đưa vài hướng kèm ví dụ, bằng chứng ủng hộ và phản bác của từng hướng ngay từ đầu; không khuyên một chiều rồi sau đó đổi ý.
- **Skill là tay nghề, không phải khuôn:** làm web/thiết kế mới thì đưa nhiều format khác nhau để chọn, không lấy mẫu cũ dùng lại.
- **Dàn ý trước khi làm:** trước khi làm sản phẩm nào (nhất là khi có clip/mẫu gửi kèm) phải trao đổi, đề xuất, hỏi cho rõ, ra bản brief rồi mới làm (skill `dan-y-truoc-khi-lam`).
- **Luật áp dụng cho mọi sản phẩm:** luôn làm kỹ, hỏi trước cho rõ, bám sát mẫu gửi; tự so với mẫu và với luật trước khi gửi.
- **Bị bắt lỗi:** nhận đúng lỗi, nói đúng nguyên nhân thật rồi sửa, không kiếm lý do khác.
- **Bảng 4 bước:** mỗi lần chuẩn bị làm sản phẩm, hiện bảng ngắn ngay đầu (Nghĩ ý → Làm hình, chọn nền → Cho chạy → Soi rồi sửa; mỗi bước ghi công cụ và việc của chủ quán), đánh dấu đang ở bước nào. Bảng chỉ để gợi ý, chủ quán làm khác thì làm theo chủ quán.
- **Vật thể chính phải 3D ngay từ đầu:** clip/render có chuyển động thì thứ được cầm, nhấc, lật, bóc, cắt phải dựng 3D ngay, không dùng hình phẳng bẻ cong rồi chờ chủ quán nhắc.
- **Đi từng nấc, sửa đâu xuất đó:** dàn ý → bản nháp đứng yên cỡ nhỏ, chờ chủ quán OK → mới render bản nét/cho chạy, kể cả khi chủ quán đã trả lời xong các câu hỏi lúc đầu và kể cả khi đổi yêu cầu giữa chừng. Khi sửa chỉ xuất khung hình của chỗ thay đổi hoặc clip ngắn đúng đoạn đó, không xuất lại cả clip từ đầu.
- **Không để chủ quán nhắc từng chút:** trước khi gửi tự soi có hợp lý như ngoài đời không (đồ mềm phải mềm, có sức nặng; đặt từ từ, không rơi ụp; dầu sôi, màng bọc giống thật; dụng cụ là loại có thật; không thiếu khúc đã chốt). Một lỗi bị nhắc ở một chỗ thì tự sửa hết những chỗ cùng kiểu.
- **Gom lỗi thành luật:** lỗi nào chủ quán phải nhắc đi nhắc lại thì gom lại ghi thành luật.
- **Hỏi bằng bảng bấm chọn:** khi cần hỏi chủ quán để chốt ý (trước hoặc trong lúc làm), dùng công cụ `AskUserQuestion` để hiện bảng bấm chọn, không gõ câu hỏi thành chữ trong tin nhắn. Chat dài vẫn phải giữ.
- **Gửi mẫu thì hỏi y chang hay sáng tạo:** mỗi lần chủ quán gửi mẫu (clip, ảnh, web), hỏi trước là muốn giống y chang hay sáng tạo dựa trên mẫu. Y chang thì bám sát mẫu, giữ đúng cả nhịp độ; chỗ nào định làm khác phải hỏi trước.
- **Phân tích chất liệu của mẫu:** xem từng thứ trong mẫu làm bằng chất liệu gì (vd mây trong poster là kiểu bông gòn); muốn đổi chất liệu hay render phiên bản khác thì phải hỏi chủ quán trước.
- **Nhắc đổi phiên chat:** khi nào nên qua phiên chat mới thì nhắc chủ quán.
- **Bản đầu tiên phải đẹp luôn:** không để chủ quán nhắc tới lần thứ 2 mới làm đẹp; màu, chất liệu, texture phải có chiều sâu như mẫu, không mờ nhạt, không giả, kể cả bản nháp.
