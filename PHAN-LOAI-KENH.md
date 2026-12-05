# Bảng phân loại video mẫu theo kênh

Dùng bảng này để chọn mẫu khi làm video cho 5 kênh. Mọi mẫu trong repo chỉ dài **11–55 giây**, nên mẫu không thay được cả video dài. Mẫu dùng cho ba việc: **chèn một đoạn** vào video dài (bản đồ, số liệu, hình vẽ), **làm Shorts/Reels** từ video dài, và **làm intro hoặc trailer**.

Bấm tên mẫu để xem câu lệnh và dự án nguồn. Bấm **▶** để xem video mẫu (Release `v1` của repo này).

## Các kênh

| Kênh | Định dạng | Độ dài | Cần gì ở mẫu |
|---|---|---|---|
| **HMTP** – Hạt Mầm Tâm Phật | Lời Phật dạy đêm khuya, ảnh + giọng đọc, nhịp chậm | 30–45 phút | Không khí tĩnh, đêm, câu trích, Shorts có phụ đề |
| **P2P** – Perma to Plate | Whiteboard tiếng Anh, kể chuyện kiểu phim tài liệu | 8–9 phút | Nét vẽ tự hiện, bản đồ, sơ đồ |
| **MDS** – Mốc Đọc Sách | Phân tích sách kiểu podcast, ảnh nền + giọng đọc | 25–30 phút | Thẻ câu trích, bìa sách, Shorts có phụ đề |
| **MTC** – Mốc Tài Chính | Phim tài liệu tài chính 2D | 15–20 phút | Số liệu, biểu đồ, bản đồ, so sánh |
| **MTM** – Mốc Tò Mò | Giải thích 2D người que | 8–10 phút | Hoạt hình giải thích, so sánh quy mô, câu hỏi tò mò |

**Ký hiệu:** ●●● rất hợp, dùng gần như nguyên mẫu · ●● dùng được, phải đổi phong cách · ● chỉ để làm Shorts hoặc teaser · — không hợp

## Mẫu nên dùng nhất cho từng kênh

| Kênh | Mẫu | Dùng vào đâu |
|---|---|---|
| **HMTP** | [cap-phu-de](recipes/cap-phu-de/README.md) | Cắt 30–60 giây hay nhất thành Shorts, phụ đề chạy theo từng chữ |
| | [3d-dao](recipes/3d-dao/README.md), [voxel](recipes/voxel/README.md) | Intro hoặc cảnh nền tĩnh: hải đăng từ hoàng hôn sang đêm, chùa nổi giữa hoa anh đào |
| | [code-chu](recipes/code-chu/README.md) | Thẻ câu trích chữ động (đổi sang tông trầm, chậm) |
| **P2P** | [bds-ban-ve](recipes/bds-ban-ve/README.md) | Biến một ảnh thật thành nét bút chì tự vẽ ra: rất gần phong cách whiteboard |
| | [ve-phan-bang-den](recipes/ve-phan-bang-den/README.md) | Sơ đồ vẽ từng nét; đổi bảng đen thành nền trắng, phấn thành bút dạ |
| | [alaska](recipes/alaska/README.md) | Đoạn bản đồ: vùng đất sáng lên, máy quay bay giữa các địa điểm |
| **MDS** | [cap-phu-de](recipes/cap-phu-de/README.md) | Shorts từ phần giọng đọc phân tích sách |
| | [giay-xoay-3d](recipes/giay-xoay-3d/README.md), [review-3d](recipes/review-3d/README.md) | Băng chuyền bìa sách ("5 cuốn nên đọc"), lật thẻ ảnh minh họa theo lời nói |
| | [ca-phe-hay-tra](recipes/ca-phe-hay-tra/README.md) | So sánh hai cuốn sách hoặc hai quan điểm |
| **MTC** | [tin-indonesia](recipes/tin-indonesia/README.md) | Đoạn tin tức: số liệu vẽ bằng code, thanh chạy chữ, phụ đề |
| | [alaska](recipes/alaska/README.md), [bds-vi-tri](recipes/bds-vi-tri/README.md) | Bản đồ kinh tế, ghim địa điểm |
| | [gd-vu-tru](recipes/gd-vu-tru/README.md) | So sánh quy mô (một tỷ đô to cỡ nào) |
| **MTM** | [gd-hoat-hinh](recipes/gd-hoat-hinh/README.md) | Hoạt hình giải thích vẽ hoàn toàn bằng code, gần với phong cách 2D |
| | [gd-vu-tru](recipes/gd-vu-tru/README.md), [alaska](recipes/alaska/README.md) | Mở bằng câu hỏi, so sánh quy mô, kể chuyện bằng bản đồ |
| | [ve-phan-bang-den](recipes/ve-phan-bang-den/README.md) | Sơ đồ vẽ từng nét cho đoạn giải thích |

## Toàn bộ 41 mẫu

Chi phí "Miễn phí" là chỉ cần gói Claude, mọi công cụ chạy trên máy. "Có nguồn" là repo có sẵn dự án HyperFrames (`source/`) để sửa lại. Mẫu không có nguồn chỉ có câu lệnh, Claude phải dựng lại từ đầu.

### Giáo dục

| Mẫu | Nội dung | Độ dài, khổ | Đầu vào | Chi phí | Có nguồn | HMTP | P2P | MDS | MTC | MTM |
|---|---|---|---|---|---|---|---|---|---|---|
| [gd-hoat-hinh](recipes/gd-hoat-hinh/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/gd-hoat-hinh.mp4) | Hoạt hình vòng tuần hoàn nước, vẽ bằng SVG | 19s, 9:16 | Câu lệnh | Miễn phí | Có | — | ●● | — | ● | ●●● |
| [gd-vu-tru](recipes/gd-vu-tru/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/gd-vu-tru.mp4) | Mặt Trời to cỡ nào: so sánh quy mô | 17s, 9:16 | Câu lệnh | Miễn phí | Có | — | ● | — | ●● | ●●● |
| [gd-thuc-te](recipes/gd-thuc-te/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/gd-thuc-te.mp4) | Ong làm mật: footage thật, nhãn bám theo vật | 19s, 9:16 | Câu lệnh | Miễn phí | Có | — | ● | — | ● | ●● |
| [ve-phan-bang-den](recipes/ve-phan-bang-den/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/ve-phan-bang-den.mp4) | Vẽ phấn bảng đen từng nét | 23s, 9:16 | Câu lệnh | Miễn phí | Không | — | ●●● | — | ● | ●● |
| [viet-chu-han](recipes/viet-chu-han/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/viet-chu-han.mp4) | Viết chữ Hán theo thứ tự nét | 14s, 9:16 | Câu lệnh | Miễn phí | Không | ● | ● | — | — | — |
| [heygen-tren-duoi](recipes/heygen-tren-duoi/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/heygen-tren-duoi.mp4) | Ảnh trên, avatar HeyGen nói bên dưới | 55s, 9:16 | Câu lệnh | HeyGen + ảnh AI | Không | ● | — | ●● | ● | — |
| [ngu-du-van-met](recipes/ngu-du-van-met/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/ngu-du-van-met.mp4) | Chuyên gia nói, chia đôi màn hình, phụ đề | 35s, 9:16 | Video quay | HeyGen + Vbee | Không | ● | — | ●● | ● | — |
| [ca-phe-hay-tra](recipes/ca-phe-hay-tra/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/ca-phe-hay-tra.mp4) | Chọn A hay B: hai thẻ so sánh | 23s, 9:16 | Tài liệu | Giọng đọc AI | Không | — | ● | ●● | ●● | ●● |
| [tu-vung-anh](recipes/tu-vung-anh/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tu-vung-anh.mp4) | Từ vựng kèm ảnh thật | 19s, 9:16 | Tài liệu | Miễn phí | Không | — | ● | — | — | — |
| [noi-sang-hon](recipes/noi-sang-hon/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/noi-sang-hon.mp4) | Từ cơ bản đổi thành từ nâng cao | 32s, 9:16 | Tài liệu | Giọng đọc AI | Không | — | — | — | — | — |
| [tu-vung-quan-ca-phe](recipes/tu-vung-quan-ca-phe/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tu-vung-quan-ca-phe.mp4) | Bảng từ vựng quán cà phê | 25s, 9:16 | Tài liệu | Giọng đọc AI | Không | — | — | — | — | — |
| [tu-long-gen-z](recipes/tu-long-gen-z/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tu-long-gen-z.mp4) | Hai nhân vật hoạt hình dạy từ lóng | 26s, 9:16 | Tài liệu | Giọng đọc AI | Không | — | — | — | — | ● |
| [luyen-noi-theo-phim](recipes/luyen-noi-theo-phim/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/luyen-noi-theo-phim.mp4) | Luyện ngữ điệu theo câu thoại phim | 41s, 9:16 | Video quay | Miễn phí | Không | — | — | — | — | — |
| [hoat-hinh-phu-de](recipes/hoat-hinh-phu-de/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/hoat-hinh-phu-de.mp4) | Học tiếng Anh từ phim hoạt hình | 21s, 9:16 | Video quay | Miễn phí | Không | — | — | — | — | — |

### Edit

| Mẫu | Nội dung | Độ dài, khổ | Đầu vào | Chi phí | Có nguồn | HMTP | P2P | MDS | MTC | MTM |
|---|---|---|---|---|---|---|---|---|---|---|
| [cap-phu-de](recipes/cap-phu-de/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/cap-phu-de.mp4) | Phụ đề chạy theo từng chữ (faster-whisper) | 20s, 9:16 | Video quay | Miễn phí | Có | ●●● | ●● | ●●● | ●● | ●● |
| [alaska](recipes/alaska/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/alaska.mp4) | Kể chuyện bằng bản đồ vệ tinh | 41s, 9:16 | Câu lệnh | Miễn phí | Không | — | ●●● | ● | ●●● | ●●● |
| [tin-indonesia](recipes/tin-indonesia/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tin-indonesia.mp4) | Tin tức: footage, số liệu vẽ bằng code, thanh chạy chữ | 51s, 16:9 | Tài liệu | Giọng đọc AI | Không | — | ● | ● | ●●● | ● |
| [nhip-bong-ro](recipes/nhip-bong-ro/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/nhip-bong-ro.mp4) | Cắt theo nhịp nhạc (librosa) | 17s, 9:16 | Video quay | Miễn phí | Có | ● | ● | ● | ● | ● |

### Bất động sản

| Mẫu | Nội dung | Độ dài, khổ | Đầu vào | Chi phí | Có nguồn | HMTP | P2P | MDS | MTC | MTM |
|---|---|---|---|---|---|---|---|---|---|---|
| [bds-ban-ve](recipes/bds-ban-ve/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/bds-ban-ve.mp4) | Ảnh thật thành nét bút chì tự vẽ (OpenCV) | 15s, 16:9 | Video quay | Miễn phí | Có | — | ●●● | — | ● | ●● |
| [bds-dung-3d](recipes/bds-dung-3d/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/bds-dung-3d.mp4) | Bản đồ thành khối 3D rồi thành nhà thật | 17s, 16:9 | Câu lệnh | Miễn phí | Có | — | ● | — | ●● | — |
| [bds-tour-map](recipes/bds-tour-map/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/bds-tour-map.mp4) | Mặt bằng nét mảnh tự vẽ, điểm máy quay di chuyển | 18s, 16:9 | Video quay | Miễn phí | Có | — | ●● | — | ● | ● |
| [bds-vi-tri](recipes/bds-vi-tri/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/bds-vi-tri.mp4) | Ghim vị trí trên footage flycam | 16s, 9:16 | Video quay | Miễn phí | Có | — | ● | — | ●● | ● |
| [bds-noi-that](recipes/bds-noi-that/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/bds-noi-that.mp4) | Tin đăng kiểu tạp chí | 17s, 9:16 | Video quay | Miễn phí | Có | — | — | ● | — | — |

### Sản phẩm

| Mẫu | Nội dung | Độ dài, khổ | Đầu vào | Chi phí | Có nguồn | HMTP | P2P | MDS | MTC | MTM |
|---|---|---|---|---|---|---|---|---|---|---|
| [giay-xoay-3d](recipes/giay-xoay-3d/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/giay-xoay-3d.mp4) | Băng chuyền 3D từ ảnh sản phẩm | 11s, 9:16 | Ảnh | Miễn phí | Không | — | — | ●● | ● | — |
| [review-3d](recipes/review-3d/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/review-3d.mp4) | Review: ảnh lật thẻ 3D theo lời nói | 32s, 16:9 | Video quay | Miễn phí | Không | — | — | ●● | ● | — |
| [dong-ho-3d](recipes/dong-ho-3d/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/dong-ho-3d.mp4) | Tách lớp sản phẩm 3D (Three.js) | 27s, 16:9 | Câu lệnh | Miễn phí | Không | — | — | — | ● | ● |
| [tai-nghe-hush](recipes/tai-nghe-hush/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tai-nghe-hush.mp4) | Chữ lớn nằm sau sản phẩm (rembg) | 16s, 9:16 | Video quay | Miễn phí | Có | ● | — | ● | — | — |
| [tennis-ace](recipes/tennis-ace/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tennis-ace.mp4) | Dừng hình, người tách nền viền trắng | 16s, 9:16 | Video quay | Miễn phí | Có | — | — | — | — | — |
| [nuoc-hoa-noir](recipes/nuoc-hoa-noir/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/nuoc-hoa-noir.mp4) | Quảng cáo nước hoa kiểu tạp chí | 16s, 9:16 | Video quay | Miễn phí | Có | — | — | — | — | — |
| [gimbal-axis](recipes/gimbal-axis/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/gimbal-axis.mp4) | Đường chú thích HUD bám theo sản phẩm | 16s, 9:16 | Video quay | Miễn phí | Có | — | — | — | — | — |
| [drone-skyline](recipes/drone-skyline/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/drone-skyline.mp4) | Quảng cáo flycam | 16s, 9:16 | Video quay | Miễn phí | Có | — | — | — | — | — |
| [xe-vanta](recipes/xe-vanta/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/xe-vanta.mp4) | Teaser xe hơi trong bóng tối | 16s, 16:9 | Video quay | Miễn phí | Có | — | — | — | — | — |
| [tai-nghe](recipes/tai-nghe/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/tai-nghe.mp4) | Quảng cáo tai nghe, cắt nhanh | 24s, 16:9 | Video quay | Miễn phí | Không | — | — | — | — | — |

### 3D & code

| Mẫu | Nội dung | Độ dài, khổ | Đầu vào | Chi phí | Có nguồn | HMTP | P2P | MDS | MTC | MTM |
|---|---|---|---|---|---|---|---|---|---|---|
| [3d-dao](recipes/3d-dao/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/3d-dao.mp4) | Hải đăng từ hoàng hôn sang đêm | 16s, 9:16 | Câu lệnh | Miễn phí | Có | ●● | — | ● | — | — |
| [voxel](recipes/voxel/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/voxel.mp4) | Đảo voxel có chùa và hoa anh đào | 12s, 9:16 | Câu lệnh | Miễn phí | Không | ●● | — | — | — | — |
| [code-hat](recipes/code-hat/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/code-hat.mp4) | Hạt sáng biến hình | 18s, 9:16 | Câu lệnh | Miễn phí | Có | ●● | — | ● | — | — |
| [code-chu](recipes/code-chu/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/code-chu.mp4) | Chữ động kiểu Swiss | 17s, 9:16 | Câu lệnh | Miễn phí | Có | ●● | ● | ●● | ●● | ● |
| [3d-phong](recipes/3d-phong/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/3d-phong.mp4) | Căn phòng nhỏ từ ngày sang đêm | 17s, 9:16 | Câu lệnh | Miễn phí | Có | ● | — | ●● | — | — |
| [3d-hinh-khoi](recipes/3d-hinh-khoi/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/3d-hinh-khoi.mp4) | Chuỗi domino màu pastel | 17s, 9:16 | Câu lệnh | Miễn phí | Có | — | — | — | ● | ● |
| [nhan-vat-3d](recipes/nhan-vat-3d/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/nhan-vat-3d.mp4) | Hai nhân vật 3D xem bóng nảy | 26s, 9:16 | Câu lệnh | Miễn phí | Không | — | — | — | — | ● |
| [pixel-art](recipes/pixel-art/README.md) [▶](https://github.com/anhbaydaugo/edit-video/releases/download/v1/pixel-art.mp4) | Hoàng hôn pixel art | 12s, 9:16 | Câu lệnh | Miễn phí | Không | ● | — | — | — | — |

## Lưu ý khi dùng cho video dài

- **Khổ hình:** phần lớn mẫu là 9:16. Khi chèn vào video dài 16:9, hãy dặn Claude "làm bản 1920x1080".
- **Thời lượng:** HyperFrames xuất từng khung hình nên render rất chậm với video dài. Hãy dựng từng đoạn 15–90 giây rồi ghép vào video chính.
- **Footage trong mẫu** (Pexels, nhạc) không có trong repo. Xem file `source/MEDIA.md` của từng mẫu để biết cần những file nào, rồi thay bằng tư liệu của kênh.
- **Chi phí:** chỉ các mẫu ghi HeyGen, Vbee hoặc giọng đọc AI mới tốn tiền. Các kênh vốn đã có giọng đọc riêng thì nên thay bằng file giọng của mình.
