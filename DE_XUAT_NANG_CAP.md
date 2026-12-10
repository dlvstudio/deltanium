# Đề xuất nâng cấp toàn diện Deltanium và hệ sinh thái D

Ngày 2026-12-03. Dựa trên mã nguồn (App, API, Blocker, Store), TOKENOMICS_V2, LEGAL_CHECKLIST và số liệu mainnet đọc từ các endpoint công khai cùng ngày.

---

## 1. Hiện trạng: nhìn thẳng vào con số

| Chỉ số mainnet | Giá trị | Nhận xét |
|---|---|---|
| Khối | 60 khối trong 15 ngày (từ 2026-11-18) | Khoảng 4 khối/ngày, gần như chỉ có hoạt động của chính đội ngũ |
| Node | 2 Blocker + 2 Store, đều cùng một người vận hành, cùng một máy chủ | Phi tập trung mới có trên thiết kế, chưa có trong thực tế |
| D lưu hành | 194.000 D (≈ 194.000 VND), dự trữ 100% | Mô hình bảo chứng đang đúng, nhưng quy mô rất nhỏ |
| Quỹ mạng / quỹ vận hành | 0,56 D / 0,89 D | Phí thu được chưa đủ trả bất kỳ chi phí nào |
| Nạp tiền | Quét VietQR, sau đó admin duyệt tay từng lệnh | Người mới phải chờ admin mới đăng được bài đầu tiên |

**Phần làm tốt và đi trước nhiều dự án khác:**
- Không tự đúc D. Mỗi D lưu hành có 1 VND bảo chứng.
- Mọi khoản trừ tiền đều phải có chữ ký của chủ ví, và Blocker từ chối khoản nào thiếu chữ ký.
- Sổ cái được neo lên chuỗi (ledgerRoot, balancesRoot), và có Inspector để ai cũng kiểm tra lại được.
- Nội dung mã hoá đầu-cuối, chia sẻ bằng PRE. Store được trả tiền trực tiếp và Central không giữ tiền.

**Ba điểm nghẽn lớn nhất:**
1. **Người dùng mới phải nạp tiền và chờ duyệt tay** trước khi làm được bất cứ điều gì, vì không có gói miễn phí. Đây là lý do chính khiến mạng chưa có người dùng.
2. **Chưa có lý do để người dùng giữ hay kiếm D**, ngoài việc trả phí lưu trữ vài phần mười D. Phía cầu chưa có.
3. **Mọi thứ phụ thuộc vào Central và một máy chủ duy nhất.** Central cấp lượt tạo khối, ký top-up và đánh chỉ mục. Nếu máy chủ đó hỏng thì toàn mạng dừng.

### Về chữ "coin hấp dẫn"

D đang được thiết kế là **tín dụng dịch vụ neo 1 D = 1 VND**, và LEGAL_CHECKLIST tránh các chữ "token", "coin", "đầu tư". Thiết kế đó giúp Deltanium an toàn pháp lý, nhưng cũng có nghĩa là **D sẽ không bao giờ hấp dẫn vì tăng giá**.

Sức hút phải đến từ ba thứ:
- **Kiếm được D thật**: người sáng tạo, người chạy node và người giới thiệu, và rút ra được VND.
- **Dùng D rẻ và tiện** hơn lựa chọn khác: lưu trữ riêng tư, nội dung trả phí, không quảng cáo.
- **Minh bạch kiểm chứng được**: dự trữ, sổ cái và phí đều công khai.

Một token thả nổi để quản trị hoặc staking chỉ nên tính sau khi mạng đã phi tập trung thật và đã có ý kiến luật sư (xem mục 7). Em khuyên không truyền thông D như một khoản đầu tư.

---

## 2. Ưu tiên 1: tiếp nhận người dùng không ma sát (0–30 ngày)

Đây là đòn bẩy lớn nhất: mọi cải tiến khác vô nghĩa nếu người mới bỏ đi ở bước đầu.

| # | Đề xuất | Cách làm | Giữ nguyên nguyên tắc nào |
|---|---|---|---|
| 1.1 | **Tự động ghi có top-up** | Nối webhook của dịch vụ đọc giao dịch tài khoản ngân hàng (loại dịch vụ đối soát nội dung chuyển khoản). Đối chiếu mã lệnh trong nội dung và số tiền. Khớp thì Central ký TopUp; chữ ký Super Admin chuyển sang một **khoá duyệt tự động có hạn mức** (ví dụ ≤ 2 triệu VND/lệnh, ≤ 20 triệu/ngày). Lệnh vượt hạn mức mới chờ duyệt tay | TopUp vẫn cần 2 chữ ký và `reserveDepositRef` khớp sao kê |
| 1.2 | **Tín dụng khởi đầu do công ty tài trợ** | Công ty nộp VND vào quỹ dự trữ. Issuance nhả ra một quỹ `grant:starter`, cấp mỗi người mới khoảng 2.000 D (≈ 20 bài viết): không chuyển được, không rút được, hết hạn sau 30 ngày. Chống spam bằng xác minh số điện thoại hoặc giới hạn theo thiết bị | Nguyên tắc 3: D chỉ rời issuance khi có VND nộp vào. Không mở lại "free tier" vô hạn |
| 1.3 | **Khôi phục ví dễ hơn** | Passkey (WebAuthn) để mở khoá khoá cục bộ. Sao lưu mã hoá lên Store của chính mình. Tuỳ chọn khôi phục xã hội (3 người bạn, cần 2) bằng chia sẻ bí mật | Khoá riêng vẫn không rời thiết bị ở dạng rõ |
| 1.4 | **Lần đầu dùng có hướng dẫn** | 3 bước: tạo ví → nhận tín dụng khởi đầu → đăng bài/theo dõi 5 người gợi ý. Hiện chi phí bằng VND ("≈ 100 đ") bên cạnh D | – |
| 1.5 | **Thông báo** | App hiện chưa có push. Thêm Web Push và FCM/APNs cho tin nhắn, bình luận, người theo dõi mới, nhắc gia hạn. Nội dung push không mang dữ liệu đã giải mã | Riêng tư: server chỉ biết "có sự kiện" |

**Mục tiêu đo được:** thời gian từ mở app đến bài đăng đầu tiên dưới 2 phút; tỷ lệ người mới còn quay lại sau 7 ngày.

---

## 3. Ưu tiên 2: tạo cầu thật cho D (1–3 tháng)

Phía cầu hiện chỉ có phí lưu trữ (quá nhỏ), tip và đăng ký theo tháng. Đề xuất các nguồn cầu sau, tận dụng điểm mạnh riêng là **mã hoá + PRE**, thứ mạng xã hội thường không có:

| # | Tính năng | Vì sao hợp với Deltanium |
|---|---|---|
| 2.1 | **Bài viết/tệp trả tiền mở khoá** (pay-per-view) | Người đọc ký thanh toán, creator cấp rekey PRE cho riêng người đó. Hạ tầng mã hoá đã có sẵn |
| 2.2 | **Bán tệp số** (ebook, khoá học, preset, ảnh gốc) | Đúng là "lưu trữ mã hoá + chia quyền đọc". Creator nhận 90% |
| 2.3 | **Nhóm/cộng đồng thu phí thành viên** | Mở rộng nhãn `subscribers:YYYY-MM` thành nhãn nhóm, có chat nhóm mã hoá |
| 2.4 | **Bảng thu nhập cho creator** | Doanh thu theo ngày, số người đăng ký, nút rút tiền (khi KYC bật). Thấy tiền thì người ta mới ở lại |
| 2.5 | **Thưởng giới thiệu** | Trả từ phần `protocol-ops` của chính giao dịch người được giới thiệu (ví dụ 20% phần ops trong 6 tháng). Không đúc thêm D |
| 2.6 | **Lưu trữ riêng tư cho mọi người ("Deltanium Drive")** | Bán dung lượng lưu trữ mã hoá theo tháng, tính bằng D, cho cá nhân và doanh nghiệp, kèm API kiểu S3 cho nhà phát triển. Đây là nguồn cầu D lớn nhất và ổn định nhất, không phụ thuộc mạng xã hội có bùng nổ hay không |
| 2.7 | **Trang công khai chia sẻ được** | `deltanium.com/@ten` và link bài công khai có ảnh xem trước, để bài lan ra Facebook/Zalo và kéo người mới vào |

Về giá: 200 D/GB-tháng/bản sao (≈ 400 VND/GB-tháng với 2 bản sao) đã rẻ hơn các dịch vụ đám mây phổ biến. Đó là điểm bán hàng của 2.6.

---

## 4. Ưu tiên 3: phi tập trung thật (1–6 tháng)

Hiện mọi node cùng một chủ và cùng một máy. Lộ trình đề xuất:

| Bước | Việc | Kết quả |
|---|---|---|
| 3.1 | Tách Blocker/Store sang ít nhất 2–3 máy chủ khác nhà cung cấp và khác vị trí. Sao lưu MySQL định kỳ ra ngoài | Một máy hỏng không làm dừng mạng |
| 3.2 | Mời 3–5 node cộng đồng bằng voucher sẵn có. Quỹ mạng cho vay bond (TOKENOMICS §8) | Node đầu tiên không phải của đội ngũ |
| 3.3 | Bật `Bond:Enforce=true`, `LEDGER_BALANCE_CHECK=enforce`; chạy Inspector công khai liên tục | Các cơ chế đã viết xong bắt đầu có hiệu lực |
| 3.4 | **Đồng thuận không cần Central**: các Blocker có bond luân phiên đề xuất khối theo lịch xác định từ chiều cao khối, khối chỉ chốt khi có chữ ký của hơn 2/3 Blocker | Central rút về làm chỉ mục và cổng thanh toán; mất Central thì chuỗi vẫn chạy |
| 3.5 | Inspector làm proof-of-storage cho hợp đồng tháng, rồi mới bật phạt bond (cần điều khoản node đã ký) | Store mất dữ liệu sẽ bị phạt, người dùng được bồi hoàn |
| 3.6 | Bật thu phí đọc qua biên nhận do người đọc ký (`ReceiptMode=require`) khi đa số app đã ký biên nhận | Store có thêm thu nhập từ băng thông |
| 3.7 | Super Admin thành đa chữ ký 2-trên-3 (khoá phần cứng) cho top-up lớn và chi trả rút tiền | Không còn một khoá duy nhất quyết định tiền |

**Trang "Chạy node"** trên landing: máy tính thu nhập dự kiến theo dung lượng, bộ cài sẵn (installer đã có), bảng thu nhập của node.

---

## 5. Minh bạch làm điểm bán hàng (song song)

- **Explorer công khai** (web): khối, giao dịch, node, và trang **Dự trữ** hiện D lưu hành, VND dự trữ và tỷ lệ theo thời gian thực (dữ liệu đã có ở `/api/wallet/reserve`).
- **Báo cáo bằng chứng dự trữ hằng tháng**, có sao kê ngân hàng được bên thứ ba xác nhận (TOKENOMICS §11 đã hứa).
- **Trang trạng thái** (uptime từng node) và nhật ký sự cố.
- **Kiểm toán bảo mật độc lập** cho phần ký và kiểm tra sổ cái (`LedgerRowAuth`, `BalanceCheckService`), cộng chương trình bug bounty trả bằng D.

---

## 5b. Kháng máy tính lượng tử

### Hiện trạng mật mã

| Thành phần | Thuật toán | Trước máy tính lượng tử đủ mạnh |
|---|---|---|
| Khoá ví, chữ ký giao dịch và khối | secp256k1 ECDSA | **Bị phá** (Shor): lấy được khoá riêng từ khoá công khai |
| Chia sẻ nội dung (PRE) | Umbral trên secp256k1 | **Bị phá** |
| Bọc khoá tin nhắn và tệp | ECIES secp256k1 + HKDF | **Bị phá** |
| Mã hoá nội dung | ChaCha20 / AES-256 | An toàn (Grover chỉ giảm xuống khoảng 128 bit) |
| Băm, Merkle root | SHA-256 | An toàn |

NIST đã chuẩn hoá ML-KEM (FIPS 203), ML-DSA (FIPS 204) và SLH-DSA (FIPS 205) vào năm 2024. Dự thảo NIST IR 8547 đặt lộ trình bỏ ECC vào khoảng 2030 và cấm hẳn vào khoảng 2035. Không ai biết chắc khi nào máy đủ mạnh xuất hiện.

### Hai rủi ro

1. **Thu thập trước, giải mã sau** (rủi ro ngay bây giờ): bản mã trên Store có thể bị lưu lại hôm nay. Khi lớp bọc khoá ECIES hoặc Umbral bị phá, kẻ tấn công đọc được nội dung riêng tư, kể cả tin nhắn.
2. **Giả chữ ký** (từ ngày máy xuất hiện): khoá công khai chính là địa chỉ ví và luôn công khai trên chuỗi, nên mọi ví chưa chuyển sang khoá mới đều có thể bị chiếm.

### Lộ trình

| # | Việc | Khi nào | Ghi chú |
|---|---|---|---|
| Q1 | **Linh hoạt mật mã**: thêm trường phiên bản thuật toán vào giao dịch, hợp đồng lưu trữ, đầu bản mã và gói tin chat | 0–30 ngày | Rẻ. Tránh phải chia tách chuỗi (fork) mỗi lần đổi thuật toán |
| Q2 | **Bọc khoá lai** ECIES + ML-KEM-768 cho tin nhắn và tệp riêng tư | 3–6 tháng | Kẻ tấn công phải phá cả hai lớp. Làm ở tầng native qua FFI như `umbral_pre` (crate `ml-kem` của RustCrypto hoặc liboqs) |
| Q3 | **Thay PRE bằng khoá nhóm theo kỳ** (mainnet 2026-12-07, App 1.4.9) cho người theo dõi và người đăng ký: thiết bị creator phát khoá kỳ cho từng người qua ML-KEM | 3–6 tháng | Chưa có PRE kháng lượng tử đủ chín cho production. Đổi lại, creator (hoặc dịch vụ được uỷ quyền) phải online định kỳ |
| Q4 | **Chữ ký lai** ECDSA + ML-DSA trên giao dịch và khối. SLH-DSA cho Super Admin, Central và khoá Blocker | Cùng đợt đồng thuận mới (3.4) | Chữ ký khoảng 2,4 KB và khoá khoảng 1,3 KB, nên khối và phí lưu trữ tăng. Blocker phải nâng .NET 8 lên .NET 10 để có API ML-DSA |
| Q5 | **Giao dịch xoay khoá**: ví ký bằng khoá cũ để gắn khoá kháng lượng tử mới, cả hai sinh từ cùng một seed. Có hạn chót; sau hạn, ví chỉ có ECDSA bị khoá cho đến khi chuyển xong | Sau Q4 | App tự chuyển khi người dùng đăng nhập |
| Q6 | **TLS lai** X25519MLKEM768 ở reverse proxy | Khi máy chủ hỗ trợ | Chưa kiểm tra IIS hiện tại có hỗ trợ không |

Q4 và Q5 nên đi cùng đợt đồng thuận mới, để chỉ đổi định dạng chuỗi một lần.

### Tiến độ (cập nhật 03/12/2026)

- **Q1, Q2 — đã chạy trên mainnet (App 1.4.2).** Khoá nội dung được bọc theo định dạng `DQH2` (secp256k1 + **ML-KEM-1024**, nâng từ 768 lên 1024 sau các báo cáo tấn công lưới mới cuối 11/2026). Đầu bản mã mang tên định dạng (`BIE1`, `DQH1`, `DQH2`) nên đổi thuật toán không cần fork. Khoá công khai ML-KEM nằm ở trường `kem` của hồ sơ trên chuỗi.
- **Q4 (phần người dùng) — đã chạy trên mainnet (App 1.4.3).** Mỗi yêu cầu làm thay đổi trạng thái gửi lên Central được ký hai lần: ECDSA secp256k1 (`X-Signature`) và **ML-DSA-87** (FIPS 204, `X-PQ-Signature`) trên cùng nội dung, context `deltanium/request v1`. Khoá ML-DSA sinh từ cụm từ khôi phục và được gắn một lần vào hồ sơ (trường `dsa`; lần gắn phải có chữ ký ML-DSA của chính khoá đó, sau đó không thay được). Từ 10 phút sau thời điểm ký của lần gắn, Central và mọi Blocker từ chối dòng sổ cái, giao dịch xã hội và giao dịch giá trị của khoá đó nếu thiếu chữ ký ML-DSA hợp lệ. Chữ ký đi kèm trong `auth.pqSignature` nên ai cũng kiểm lại được từ chuỗi. Không cần nâng .NET: dùng BouncyCastle 2.6.2; cả hai thư viện (BouncyCastle và pqcrypto trong App) đã khớp bộ vector ACVP chính thức của NIST.
- **Bắt buộc gắn khoá (App 1.4.4; testnet từ 2026-12-04 06:00Z, mainnet từ 2026-12-08 12:00Z).** Từ `PQ_REQUIRED_SINCE`, khoá chưa gắn `dsa` chỉ được nhận D: không chuyển, tip, đăng ký, trả phí lưu trữ, rút, ký quỹ, theo dõi hay sửa hồ sơ, trừ chính yêu cầu gắn khoá. Ở chế độ này không có 10 phút ân hạn. Lần gắn đầu tiên miễn phí (mỗi khoá một lần, kèm một bằng chứng công việc nhỏ khoảng 65 000 phép SHA-256, tối đa 30 lần mỗi giờ mỗi địa chỉ IPv4 hoặc mỗi khối IPv6 /64, và 3000 lần mỗi giờ toàn mạng; quá giới hạn thì trả phí thường hoặc App thử lại sau), nên tài khoản mới 0 D vẫn gắn được. App tự công bố khoá ngay khi tạo tài khoản và sau mỗi lần đăng nhập, thử lại mỗi 5 phút đến khi xong. Central lưu các lần gắn đã chuyển tiếp nên khởi động lại không làm gián đoạn; `/api/version` của Central và mọi Blocker hiện thời điểm bắt buộc để kiểm tra khớp nhau trước khi luật có hiệu lực. Vì mainnet chưa có người dùng thật, mọi ví từ nay đều có chữ ký lai: không cần di chuyển.
- **Khoá hệ thống và khối ký lai (App 1.4.5; testnet bắt buộc từ 2026-12-04 16:00Z, mainnet từ 2026-12-08 12:00Z).** Central, Super Admin và mỗi Block Creator ký hai lần: ECDSA và ML-DSA-87. Khoá ML-DSA sinh từ chính khoá riêng secp256k1 (HKDF, salt `deltanium/pq-system`), nên không có bí mật mới cần cất. Context `deltanium/system v1` khác context của người dùng, nên hai loại chữ ký không thay được cho nhau. Khoá ML-DSA công khai của Central và Super Admin được ghim trong code của Central, mọi Blocker và mọi Store. Có chữ ký ML-DSA: khối (của Block Creator trên mã khối, và của Central trên slot kèm mã băm khoá ML-DSA của Block Creator), TopUp, LedgerRows, StorageTerm, hợp đồng lưu trữ tháng, lệnh trả tiền rút, lệnh Central gửi Store, và mọi chữ ký Super Admin gửi Central (duyệt nạp, trả rút, duyệt node, lệnh admin). Block Creator gắn khoá ML-DSA ở lần xin slot đầu tiên; sau đó không đổi được. Khi một khối trong chuỗi đã cần chữ ký ML-DSA thì mọi khối sau cũng cần, nên lùi giờ của khối không né được luật.
- **Yêu cầu khác của người dùng (chat, Store).** Cũng từ 16:00Z, khoá đã gắn `dsa` phải kèm `X-PQ-Signature` trên mọi yêu cầu làm thay đổi trạng thái (POST, PUT, PATCH, DELETE) tới các endpoint khác của Central (chat, gọi, đổi khoá) và tới mọi Store (tải lên, bài đăng, hợp đồng, xoá, cảm xúc). Store đọc khoá đã gắn từ Blocker. Yêu cầu đọc (GET) vẫn chỉ cần ECDSA.
- **Q5 xoay khoá (App 1.4.6).** Một khoá chuyển hẳn tài khoản sang cặp khoá mới bằng giao dịch `KeyRotation`: khoá cũ ký bằng ECDSA và ML-DSA đã gắn (kẻ chỉ phá được secp256k1 không làm được), khoá mới đồng ý bằng chữ ký ECDSA và ML-DSA của nó trên `deltanium/rotate v1`. Sau đó khoá cũ không ký được gì nữa ở Central, Blocker và Store; Central chuyển toàn bộ D sang khoá mới trong một dòng sổ cái `rotate`; chuỗi chuyển hồ sơ, người theo dõi và người được theo dõi sang khoá mới. D gửi tới khoá cũ bị từ chối kèm tên khoá mới. Miễn phí. Khoá mới gia hạn các tệp khoá cũ đã lưu (Store liệt kê và gia hạn bằng hợp đồng của khoá mới). Phải rút tiền ký quỹ node trước khi xoay.
- **Khoá node.** Blocker và Store tự gắn khoá ML-DSA-87 lên chuỗi như người dùng (sinh từ khoá node, miễn phí). Sau đó yêu cầu node gửi Central có `X-PQ-Signature`; HELLO của DLTP có `X-Node-PQ-Proof`; chứng thực phiên bản trên mỗi giao dịch (của API, Blocker, Store) và chữ ký hợp đồng của Store có thêm nửa ML-DSA. Từ giờ bắt buộc, thiếu nửa ML-DSA bị từ chối.
- **Q3 thay PRE (App 1.4.9).** Đã gỡ hẳn Umbral PRE khỏi App, Central và Store; bài cho người theo dõi tạo được cả trên web. Bài cho người theo dõi và người đăng ký dùng khoá nhóm theo tháng (`followers-v3`, `subscribers-v3`, scheme `CPQ3`): khoá nhóm sinh từ cụm từ khôi phục của tác giả, khoá bài được bọc bằng AES-GCM dưới khoá nhóm, và mỗi người theo dõi nhận khoá nhóm bọc DQH2 (ML-KEM-1024) cho khoá ML-KEM họ đã công bố. Central giữ các gói này ở chỗ trước giữ rekey PRE, cùng luật truy cập, và chỉ thấy bản mã. Người chưa công bố khoá ML-KEM chưa được cấp. Bài PRE cũ không còn đọc được.
- **Gọi 1-1 (mainnet 2026-12-08).** Gọi thoại và video trực tiếp P2P qua WebRTC. Lời mời và trả lời ký hai lần (ECDSA + ML-DSA-87); mỗi cuộc gọi có khoá riêng từ **ML-KEM-1024** + ECDH, tách theo chiều, đổi mỗi 5 phút; khung hình mã hoá đầu-cuối nằm trong DTLS-SRTP. Hai bên so 4 emoji để chắc không có ai ở giữa. **Không lưu cuộc gọi**: Central chỉ chuyển tín hiệu trong bộ nhớ (tối đa 60 giây, không ghi log, không lên chuỗi), app không có lịch sử. Chưa có TURN riêng.
- **Còn lại:** thêm một lớp KEM không dựa trên lưới (HQC, chờ FIPS 207); TLS lai (cần proxy trước IIS 8.5 hoặc nâng Windows Server).

---

## 6. Sản phẩm và trải nghiệm (liên tục)

- **Ứng dụng di động** trên App Store/Google Play (đã có thư mục iOS/Android), với nạp tiền in-app theo bậc giá cửa hàng.
- **Bảng tin "Khám phá"** xếp hạng theo tương tác thật thay vì chỉ "người dùng mới".
- **Video và album**: tải lên theo khối, phát trực tuyến từ Store.
- **Tìm kiếm** người dùng và bài công khai.
- **Tip công khai theo bài (mainnet 2026-12-08)**: dưới mỗi bài có số lượt ủng hộ, tổng tiền và danh sách người ủng hộ kèm số tiền (cùng dữ liệu đã công khai trên chuỗi dưới dạng giao dịch `Donate`).
- **Ví rõ ràng hơn**: lịch sử theo loại (lưu trữ, tip, đăng ký), dự báo chi phí tháng tới, gia hạn hàng loạt một lần ký.
- **Tự động gia hạn có chữ ký trước**: người dùng ký một "hạn mức gia hạn" (ví dụ ≤ 5.000 D/tháng trong 12 tháng). App hoặc Store gia hạn trong hạn mức đó mà vẫn đúng nguyên tắc "không trừ tiền khi chưa có chữ ký". Việc này giải quyết rủi ro người dùng quên gia hạn và mất dữ liệu.

---

## 7. Pháp lý: điều kiện để mở các tính năng "kiếm tiền"

Những phần làm D hấp dẫn nhất (rút tiền cho creator/node, chuyển P2P, thưởng giới thiệu) đều nằm trong LEGAL_CHECKLIST và **cần luật sư Việt Nam trả lời trước khi bật**. Các câu hỏi chính:
- D có phải ví điện tử hoặc trung gian thanh toán không.
- D có rơi vào khung tài sản số hoặc tài sản mã hoá không.
- Nghĩa vụ KYC/AML và thuế khấu trừ khi chi trả cho creator và node.

Em không đánh giá được các điểm này. Đề xuất: đặt lịch tư vấn ngay, vì kết quả quyết định thứ tự của mục 3 và 4.

Token thả nổi (TOKENOMICS §12) chỉ nên cân nhắc khi cả ba điều kiện sau đã có: bước 3.4 xong, có node cộng đồng thật, và có ý kiến pháp lý bằng văn bản.

---

## 8. Lộ trình tóm tắt

| Giai đoạn | Trọng tâm | Việc chính |
|---|---|---|
| **0–30 ngày** | Người dùng vào được và ở lại | 1.1 top-up tự động, 1.2 tín dụng khởi đầu, 1.4 hướng dẫn, 1.5 thông báo, 2.7 link chia sẻ, 3.1 tách máy chủ, Q1 linh hoạt mật mã, đặt lịch luật sư |
| **1–3 tháng** | Có lý do dùng và kiếm D | 2.1 mở khoá trả phí, 2.4 bảng thu nhập, 2.5 giới thiệu, explorer + trang dự trữ, app di động, 3.2–3.3 node cộng đồng và bật bond |
| **3–6 tháng** | Phi tập trung thật | 3.4 đồng thuận không cần Central, 3.5 Inspector + proof-of-storage, 3.7 đa chữ ký, 2.6 Deltanium Drive + API, kiểm toán bảo mật, Q2–Q3 bọc khoá lai và khoá nhóm theo kỳ |
| **6–12 tháng** | Mở rộng hệ sinh thái | Rút tiền (sau pháp lý), 2.2–2.3 bán tệp và nhóm trả phí, phí đọc theo biên nhận, SDK cho bên thứ ba, Q4–Q5 chữ ký lai và xoay khoá ví, cân nhắc token quản trị |

### Chỉ số theo dõi
- Người dùng hoạt động hằng tuần.
- Tỷ lệ người mới đăng bài đầu tiên trong ngày đầu.
- D chi tiêu mỗi tháng, tách theo lưu trữ, creator và Drive.
- Số creator có thu nhập, số node độc lập.
- Thời gian ghi có top-up (mục tiêu dưới 1 phút).
- Tỷ lệ dự trữ (luôn ≥ 100%).
