# CLAUDE.md – CVCEC: sự thật chung và quy tắc phối hợp (cập nhật 17/12/2026)

Đọc trước khi sửa. Trả lời và viết commit bằng tiếng Việt; tài liệu chính thức bằng tiếng Anh. Mọi con số/chức danh dưới đây do Chủ tịch (Phan Thị Quỳnh Trang) xác nhận hoặc lấy từ By-law v5; muốn đổi → hỏi Chủ tịch rồi sửa file này ở MỌI repo có bản sao.

## Sự thật chung (một nguồn)
- CVCEC = Canada Vietnam Cultural & Educational Council, tổ chức phi lợi nhuận liên bang (CNCA, số 1657486-6), Toronto. **KHÔNG phải tổ chức từ thiện đăng ký**: không biên lai thuế, không dùng chữ "charitable"/"tax receipt". Được nhận quyên góp để vận hành (Chủ tịch quyết 17/12/2026), nhưng website không kêu gọi quyên góp, không có nút Donate và không dùng hình cờ Việt Nam (Chủ tịch duyệt 25/12/2026); tài trợ doanh nghiệp bằng hợp đồng riêng.
- Giám đốc (theo By-law v5 / sổ đăng ký): Phan Thị Quỳnh Trang (President, Secretary); Nguyễn Thị Thúy Nga (Director, Global Engagement); Ngô Thu Hà, **EdD** – Tiến sĩ Giáo dục (Independent Director); Phạm Thanh Huyền (Director, Academic Programs). Không dùng "Chief … Officer", không ghi PhD cho chị Hà.
- Trường Tiếng Việt Của Em: **508 bài học và hoạt động, 11 góc** (đếm lại từ mã nguồn 25/12/2026 theo yêu cầu của Chủ tịch: Luyện nói 30, Tiếng Việt cơ bản 80 + 12 bài ôn, Văn hoá truyền thống 64, Tiếng Việt theo bậc 62 + 10 đọc viết, Ngữ pháp 37, Khám phá Việt Nam 31, Hát 24, Kho báu 60, Cổ tích 30, Bài học cuộc sống 50, Ẩm thực 18; số 436 và "70 bài" là cũ). Chỉ một phần là lộ trình theo bậc, tham chiếu Khung năng lực tiếng Việt 6 bậc cho người nước ngoài; KHÔNG viết là theo chương trình quốc gia Việt Nam.
- PEI Branch: **31 em** (5–14 tuổi) ở mọi trang (24 học trực tiếp, 7 trực tuyến); cô giáo ở Manitoba dạy trực tuyến cho nhóm học sinh PEI, không ghi "30 học sinh tại Manitoba" (Chủ tịch 25/12/2026).
- **Toronto CHƯA có lớp tiếng Việt nào** (chỉ vận động chính sách + Viet Youth Readiness Hub, ra mắt 4/2026). Lớp North York Central Library: **thứ Bảy hằng tuần, 2 giờ chiều**, đúng như đơn CRRF (Chủ tịch quyết 25/12/2026). Website chưa công bố ngày bắt đầu; không viết số học viên khoá đầu.
- Leading Urban Change 2026 (U of T): ghi **1 trong 16 dự án**, theo trang của School of Cities và đơn CRRF (Chủ tịch quyết 25/12/2026, thay quyết định 17/12).
- Tin báo chí (Chủ tịch yêu cầu cập nhật 23/12/2026): 57 bài + 10 video, tính từ 5/2025 (28/12/2026 thêm podcast VTC News “Vietnamese EP2”, ngày ghi tạm 12/2026); riêng 2026: 54 bài (28/12/2026 thêm bản Việt Nam News của bài “learning tradition”) (khớp trang News; gồm cả bản đăng lại ở các báo khác nhau). CBC News đã đăng bài về lớp PEI 20/12/2026, đã đưa lên web.
- Workshop Hà Nội 6/12/2026: **miễn phí**, đã kết thúc; không đăng số tài khoản cá nhân.
- CLB cho người học nước ngoài: dự kiến 2027, chưa có ngày. Giới thiệu chị Nga "University of Oxford" (trang safety) đã được Chủ tịch xác nhận đúng.
- Henry (con trai) và Anna (cháu gái) của Chủ tịch được gia đình cho phép công khai. Trẻ khác: cần đồng ý bằng văn bản.
- vietclass-app: TẠM DỪNG từ 29/11/2026.

## Quy tắc phối hợp
1. `git pull` và xem `git log -5` trước khi sửa; một phiên một repo tại một thời điểm; không force-push.
2. Web chính (cvcec-website): sửa `src/` + `src/i18n/vi/` cùng lúc, chạy `python3 build.py` (KHÔNG `PREVIEW=1`), kiểm tra `docs/robots.txt` là `Allow: /` và `docs/CNAME` còn, rồi commit `docs/`. Không sửa trực tiếp `docs/`.
3. Không gửi/nộp gì ra ngoài (thư, đơn, báo chí, cơ quan nhà nước) khi chưa có Chủ tịch đồng ý rõ ràng cho việc đó. Chi tiêu > $500 cần Chủ tịch + Thủ quỹ. Không ghi bịa số liệu; chỗ thiếu ghi "[Cần xác nhận: …]".
4. Sau mỗi thay đổi: thêm một dòng vào nhật ký (So_nho_viec.md / bảng "Nhật ký" của tài liệu tổng quan).
