# QBC — Architectural reconstruction spec (Queenstown Baptist Church, 495 Margaret Drive, Singapore)

Nguồn dữ liệu: `refs/QBC-Interior-Map_20250509.pdf` (Interior Map, 09/05/2025) và 3 ảnh Street View 3/2025 trong `refs/` (photo1_street_front.jpeg, photo2_gate_canopy.jpeg, photo3_white_cross.jpeg).
Mọi chi tiết trong mục **A** và **B** là **FACT** (đọc trực tiếp từ ảnh/bản đồ). Mục **C** là **EST** (kích thước ước lượng theo tỷ lệ, không có trong tư liệu) — trong code, đặt constants EST ở đầu file.

---

## A. FACT — chương trình nội thất (từ Interior Map)

4 tầng nổi. 1 lõi thang máy (LIFTS) thông suốt 4 tầng ở góc trước-trái; 4 lõi thang bộ (STAIR ACCESS) ở 4 góc/cạnh; các cụm WC ở cạnh sau.

| Tầng | Chức năng chính | Chi tiết |
|---|---|---|
| 1st Floor | `FELLOWSHIP HALL / CARPARK` | 2 lối xe xuyên gầm: lối vào (mũi tên vào) ở nửa trái, lối ra ở nửa phải. `PLAYGROUND` dải sau-giữa, `PANTRY` + WC sau-phải, LIFTS trước-trái, 4 STAIR ACCESS. |
| 2nd Floor | Hành chính + lớp học | `OFFICE` (cánh phải, mảng lớn), `LIBRARY` (cánh trái), `CONFERENCE ROOM`, `Prayer Room 02-01`, `TREASURY 02-05`, `NURSERY 1`, `NURSERY 2`, `PANTRY`, lớp `02-02, 02-03A, 02-03B, 02-04, 02-06..02-09, 02-11`. |
| 3rd Floor | 2 hội trường | `AGAPE SANCTUARY` (nửa TRÁI, nhô ra trước), `HALL OF HOPE` (nửa phải), `NURSING ROOM`, `CRADLE ROOM`, `JAM ROOM`, lớp `03-01, 03-02, 03-04, 03-05`. |
| 4th Floor | | `FAITH SANCTUARY` (nửa phải-giữa), `OPEN COURTYARD` (nửa trái, LỘ THIÊN), `ROOF TERRACE` (dải nhô trước-trái), `CRADLE ROOM`, `04-01`. |

Trên bản đồ, cạnh trước (mặt phố) của tầng 3 và 4 **giật cấp**: nửa TRÁI nhô ra trước nhiều hơn nửa phải (tầng 3 là khối hội trường nhô, tầng 4 là ROOF TERRACE).

## B. FACT — ngoại thất (từ 3 ảnh Street View)

**Massing nhìn từ phố, trái → phải:**
1. **Cánh trái**: tường đặc xám xanh đậm; tầng 1 có cửa kính, các tầng trên ô cửa sổ đứng. Nằm bên trái lối xe.
2. **Khối giữa (rộng nhất)**:
   - Tầng 1: THOÁNG (lối vào + bãi đỗ xe bên trong), cột **vuông trắng**, chỉ ngang mặt trần **màu ĐỎ** chạy dọc mép trần.
   - Tầng 2: tường xám đậm + băng kính tối, **lùi vào** sau hàng **cột tròn trắng** (hành lang có mái hắt).
   - Tầng 3: **khối hộp kính nhô ra trước** (curtain wall tối, khung đen, lưới 4-5 hàng ô đứng), ngồi trên **diềm trắng dày**; diềm đỉnh màu trắng **uốn cong vểnh lên ở góc trái**.
   - Tầng 4: lùi nhẹ phía trên, có **băng kính/lan can thấp khung sáng màu** dưới mép mái bằng trắng.
3. **Khối lùi giữa–phải**: thụt sâu; tầng 1 thoáng (lối xe ra); tầng 2–3 băng cửa kính ngang; tầng 4 **tường đặc xám xanh đậm** cao không cửa sổ, có **diềm mái đua trắng** ở đỉnh.
4. **Khối tường trắng có thánh giá (ngoài cùng bên phải)**: tường phẳng TRẮNG đặc, **mép dọc bên trái bo tròn cong mượt**; cao xuyên 4 tầng, **vượt cao hơn diềm mái khối xám**. Trên tường: **thánh giá Latinh lớn, mảnh, cao gầy** (cánh ngang ngắn ở ~1/3 trên), viền mảnh xám đậm, lòng xám xanh nhạt (âm tường).

**Tuyến phố / lối vào:**
- Tường rào thấp gạch block rãnh dọc màu xám + khung mái che đi bộ thấp màu xám chạy dọc (cao ~2.8 m), phía sau trồng **dải cây bụi lá đỏ tía**.
- **2 cổng xe** có **canopy nâng cao** (khung thép xám, trần trắng chia ô, vách chắn đứng 4 ô khung xám, cột trụ tròn/đế bê tông có 2 sọc vàng phản quang):
  - Cổng TRÁI (lối vào): biển **`4.5m`** (vuông nền trắng, vòng tròn đỏ, chữ đen) giữa dầm trước; trụ phải gắn số **`495`** màu đen; cổng sắt xám; trụ trái có biển xe lăn xanh; gờ giảm tốc vàng-đen; mũi tên trắng `↑` trên mặt đường.
  - Cổng PHẢI (lối ra): canopy tương tự, cổng sắt xám kèm biển vuông vàng chevron đen.
- **Biển tên nhà thờ SONG NGỮ (2 bảng ở 2 mặt phẳng vuông góc nhau, dạng chữ L quanh góc trái toà nhà)**:
  - **Tiếng Anh — nằm ngang** trên dải diềm trắng nhô ra (bản sàn dưới khối kính tầng 3, cao độ ~tầng 2/mezzanine, ngay trên hàng cột tầng trệt): chữ in hoa nổi màu trắng-xám kim loại **`QUEENSTOWN BAPTIST CHURCH`** (ghép từ nhiều ảnh: `QU…NSTOWN BA…`, `Q…EENSTOWN … CHURCH`, `…ST CHU…`, `QUEENSTOWN BAPTIST CHU…`).
  - **Tiếng Hoa — xếp DỌC (trên → dưới)** trên **mảng tường xám thẳng đứng ở góc TRÁI toà nhà** (cùng góc với chữ Anh, đỉnh chữ Hán cao hơn chữ Anh, đáy gần ngang dải diềm trắng): 5 ký tự nổi màu trắng-xám **`女皇鎮浸信會`**. (Trong ảnh bị tán cây che một phần, đọc rõ `鎮`, `浸`.)
  - Hai bảng không cùng mặt phẳng: chữ Hán trên tường bên trái (mặt hông), chữ Anh trên diềm mặt trước.
- Cây lớn thân xù xì (dương xỉ bám thân) trên dải cỏ trước hàng rào, tán che một phần biển hiệu.
- Mặt đường nhựa trước cổng có **mảng sơn ĐỎ** hai bên (ngắt ở lối cổng), vạch sơn trắng, vỉa hè lát bê tông.
- Sau ranh đất bên phải: nhà 2 tầng mái ngói đỏ, tường trắng, cửa khung xanh, tầng 1 ốp gạch đỏ cam.

Vật liệu/màu chủ đạo: tường xám xanh đậm (`#3c464d`), trắng phẳng (`#f2f1ec`), kính tối (`#2a3238`, kim loại khung `#1c2024`), chỉ đỏ (`#b2352c`), cột/diềm trắng (`#eceae4`), thép canopy xám (`#8d9296`).

## C. EST — hệ toạ độ & kích thước dùng để dựng (ước lượng theo tỷ lệ 4.5 m canopy và 4 tầng)

Three.js: **X** = dọc mặt phố (trái→phải khi đứng ngoài nhìn vào), **Y** = cao độ, **Z** = độ sâu (Z nhỏ = gần phố; site cao độ 0).

- Đường nhựa: z ∈ [-18, -4], mặt đường y = -0.15. Vỉa hè: z ∈ [-4, 0], y = 0.
- Đường ranh rào: z = 0. Tường block xám cao 1.7 m, trên có khung mái che đi bộ cao tới 2.8 m.
- Cổng vào: x ∈ [6, 13] (rộng 7 m), thông thuỷ canopy **4.5 m**, biển `4.5m` tại x = 9.5.
- Cổng ra: x ∈ [32, 39].
- Lùi so với rào: mặt kính tầng 3 (khối nhô) ở z = 6.0; thân nhà chính z ∈ [6, 30]; mặt phẳng sau nhà z = 30.
- Bề rộng nhà: X ∈ [0, 44]. Các khối theo X:
  - Cánh trái: x ∈ [0, 8], mặt tiền z = 12 (lùi).
  - Khối giữa: x ∈ [8, 30]; tầng 1 mở (cột vuông trắng 0.6×0.6 m, lưới cột bước ~6 m tại z = 9, 15, 21); tầng 2 lùi z = 10, hàng 4 cột tròn trắng Ø0.7 m tại z = 7.2; tầng 3 khối kính nhô: x ∈ [10, 28], z ∈ [6, 16]; tầng 4 lùi z = 8.5.
  - Khối lùi phải: x ∈ [30, 37], mặt tiền z = 11.
  - Tường thánh giá: x ∈ [37, 44], z ∈ [5, 28], mép trái bo tròn R = 1.5 m (trục trụ tròn tại x = 37, z = 6.5).

### C2. Phân chia mặt bằng tầng 3–4 (ĐO TỪ BẢN ĐỒ — đã sửa sau khi anh Đăng chỉ ra tỷ lệ sai)

**Đã LÀM PHẲNG (rectify) bản đồ trang 1** bằng phép nghịch đảo phối cảnh xiên (shear 4,417 px/đơn vị theo trục sâu; 6,057 px/đơn vị theo trục ngang — lấy khung sàn tầng 4 = 44×24 đơn vị làm chuẩn) → ảnh top-down `refs/f3_rect_grid.png` (có lưới đỏ u 0→65, lưới xanh v 0→30; v=0 mép SAU, v tăng ra TRƯỚC) và bảng đo `refs/f3_rect_measured.md`.

Quy đổi: **x = 0,6567·u ; z = 6 + 0,75·(32 − v)** (plate 44 m × 24 m).

### Bố cục tầng 3 ĐÚNG theo bản đồ (đã sửa — bản trước sai)

| Phòng | u (0..65) | v (0= sau) | x (m) | z (m) |
|---|---|---|---|---|
| AGAPE SANCTUARY | 8..34 | 1..32 | 5,0..22,3 | 6..29,25 |
| HALL OF HOPE | 42..67 | 7,5..24 | 27,6..44,0 | 12,0..24,4 |
| STAIR ACCESS (sau-trái) | 2..7,5 | 1..7,5 | 1,3..5,0 | 24,4..29,25 |
| STAIR ACCESS (trước-trái) | 2..7,5 | 26,5..32 | 1,3..5,0 | 6..10,1 |
| STAIR ACCESS (sau-phải) | 56..67 | 4,5..7 | 36,8..44,0 | 24,75..26,6 |
| WC ×3 (cụm sau-giữa) | 30,5..43 | 1..7,5 | 22,3..28,2 | 24,4..29,25 |
| 03-04 | 43..51,5 | 1..5 | 28,2..33,8 | 26,25..29,25 |
| 03-05 | 52..62 | 1..4,5 | 34,1..40,7 | 26,6..29,25 |
| NURSING ROOM | 34,5..38,5 | 9..13,5 | 22,7..25,3 | 19,9..23,25 |
| CRADLE ROOM | 34,5..38,5 | 19..30,5 | 22,7..25,3 | 7,1..15,75 |
| 03-01 | 42..48,5 | 24..28,5 | 27,6..31,8 | 8,6..12,0 |
| 03-02 | 49..55,5 | 24..28,5 | 32,2..36,4 | 8,6..12,0 |
| JAM ROOM | 55,5..67 | 24..31 | 36,4..44,0 | 6,75..12,0 |
| LOBBY / hành lang dọc | 38,5..42 | 7,5..31 | 25,3..27,6 | 6,75..24,4 |
| LOBBY mở rộng | 34..42 | 15,75..19 | 22,3..27,6 | 15,75..19,9 |
| Hành lang sau | 35..56 | 5..7,5 | 23,0..36,8 | 24,4..26,25 |
| Hành lang trước | 38,5..58,5 | 28,5..31 | 25,3..38,4 | 6,75..8,6 |

**Xác nhận từ anh Đăng (24/12/2026) — hướng & lối đi tầng 3:**
- **Agape Sanctuary xoay mặt về bên TRÁI**: sân khấu ở mép **x nhỏ (~5.3)**, ghế nhìn về −x, thánh giá + 2 dải đèn trên **tường trái x=5.3**; vách hậu ở x=22.3.
- **Phòng em bé (CRADLE) ở cuối phòng** (sau lưng ghế, x 22.7..25.3) — vách kính nhìn vào hội trường, cửa đi từ hành lang.
- **Hành lang/sảnh chạy DỌC theo trục sâu** (x 25.3..27.6): **vách gỗ cong ở bên TRÁI** (mặt Agape/CRADLE), **vách kính khung đen ở bên PHẢI**. **Cửa vào Agape nằm ngay sau đường cong, giữa hành lang** (z ≈ 16.5..18.5, cạnh phòng em bé).
- **Lối đi từ thang máy**: thêm `HÀNH LANG LÕI TRÁI` x 0..5.3, z 20..24.4 nối thang máy (0..5 × 12..20) ra **HÀNH LANG SAU** (mở rộng thành x 5.3..36.8, z 24.4..26.25) → LOBBY → cửa Agape / Hall of Hope. **Agape KHÔNG chiếm hành lang.**

- **Agape 17,3 × 23,25 m ≈ 402 m²**; **Hall of Hope 16,4 × 12,4 m ≈ 203 m²** → tỷ lệ **≈ 2,0×** (đo trực tiếp trên bản đồ: 2,08–2,3×). Agape chiếm nửa trái & nhô ra trước; Hall of Hope là khối giữa–phải (không sát mép sau: sau nó là 03-04/03-05 + STAIR).
- **LIFTS không nằm ở tầng 3** (bản đồ không có biểu tượng thang máy trên mặt bằng tầng 3 — chỉ còn lại hành lang); giữ LIFTS ở lõi trái (x 0..7, z 8..14) như lối thông tầng.
- **L4 — ĐO LẠI từ ảnh làm phẳng `refs/f4_rect_grid2.png`** (u 0..65, v 0..41; x = 0,682·u ; z = 30 − 0,79·v):
  - **FAITH SANCTUARY** x 14,3..44,0, z 5,9..24,9 (43,5 × 24 đơn vị → 29,7 × 19 m = 564 m² — rộng hơn Hall of Hope 3F)
  - **OPEN COURTYARD** x 0..14,3, z 6,3..26,1 (lộ thiên)
  - **ROOF TERRACE** x 5,8..27,6, z −2,4..−0,4 (lộ thiên, dải mỏng nhô hẳn ra trước, trên khối kính tầng 3) + **SẢNH TRƯỚC** x 5,8..27,6, z −0,4..5,9; **THANG MÁY** x 0..5,8, z 0..4,7
  - **CRADLE ROOM** x 17,4..28,0, **04-01** x 28,3..36,5 (cả hai z 28,4..30)
  - WC ×3 sau-trái x 3,75..13,0 z 26,1..30 ; WC sau-phải x 41,3..44 z 25,3..26,8
  - STAIR: sau-trái 0..3,75 × 24,5..30 ; trước-trái 0..3,75 × 4,7..9,9 ; sau-phải 36,8..41,3 × 25,3..26,8 ; trước-phải 36,8..44 × 3,2..5,9
  - Hành lang sau x 13..40,6 z 28,4..30 ; lối nối sau-trái x 13..17,4 z 24,9..28,4
- **Chế độ xem mặt bằng (chọn 1 tầng / "Cắt mái + vỏ ngoài")**: PHẢI ẩn toàn bộ trần (trần đen Hall of Hope, trần cong Agape, trần L4, trần sảnh) để nhìn thấy nội thất bên trong.
- **Preset**: phải có cả `Nhập Agape Sanctuary` và `Nhập Hall of Hope` (hiện thiếu nút Hall of Hope).
- Cao độ tầng: L1 y ∈ [0, 4.6]; L2 [4.6, 8.6]; L3 [8.6, 15.2] (hội trường cao); L4 [15.2, 19.4]; diềm chữ trắng (bản sàn dưới khối kính) y ∈ [8.0, 8.9]; diềm đỉnh khối kính (cong góc trái) y ∈ [15.2, 15.8]; đỉnh tường thánh giá 20.6 m (cao hơn parapet khối xám 19.4).
- Thánh giá trên tường trắng (mặt z = 5.0): trục đứng x = 40.5, bề rộng nét 1.1 m, từ y = 8.5 → 20.0; cánh ngang y = 15.6, dài 6.0 m. Viền khung 0.12 m màu `#33383c`, lòng xám nhạt `#c9d0d4`.
- Hàng cây lá đỏ: dải x ∈ [0, 44], z = 0.9, cao 1.2 m, màu `#6b2f3a`.
- Cây lớn: thân tại (5, 0, -1.8), tán che tới y ≈ 9 m, bán kính tán 6 m.
- Bảng màu mặt đường đỏ: hai mảng trên lòng đường tại khe cổng vào/ra, `#8c3b34`.
- Nhà mái ngói đỏ phía sau-phải: x ∈ [46, 62], z ∈ [10, 30], 2 tầng, mái dốc ngói đỏ `#b0563f`, tường `#f0ece2`.

## D. Phân tầng chức năng (phục vụ dựng mặt sàn + nhãn phòng)

- L1: FELLOWSHIP HALL / CARPARK (giữa), PLAYGROUND (sau-giữa), PANTRY (sau-phải), LIFTS (trước-trái), 4 STAIR ACCESS, 3 cụm WC.
- L2: OFFICE (phải, lớn nhất), LIBRARY (trái), CONFERENCE ROOM, 02-01 Prayer Room, 02-05 TREASURY, NURSERY 1-2, PANTRY, 02-02, 02-03A, 02-03B, 02-04, 02-06, 02-07, 02-08, 02-09, 02-11.
- L3: AGAPE SANCTUARY (trái, nhô trước), HALL OF HOPE (phải), NURSING ROOM, CRADLE ROOM, JAM ROOM, 03-01, 03-02, 03-04, 03-05.
- L4: FAITH SANCTUARY (phải-giữa), OPEN COURTYARD (trái, lộ thiên), ROOF TERRACE (dải trước-trái), CRADLE ROOM, 04-01.

## E. Ẩn số (ghi trong code là EST, KHÔNG được bịa thêm chi tiết kiến trúc)

Kích thước tuyệt đối, 3 mặt đứng còn lại (sau/hai hông), cấu tạo bên trong sanctuary, sức chứa, vật liệu chính xác của lòng thánh giá.

---

## F. FACT — NỘI THẤT THẬT (nguồn: 6 ảnh hiện trường + video tầng 4, ngày 24/12/2026)

Nguồn: `refs/int_p01..p06*.jpeg` (6 ảnh: lối vào tầng 3, Hall of Hope, Agape Sanctuary) + `refs/int_vid_f1..f5.png` (khung video phòng tầng 4). Không suy đoán ngoài những gì thấy.

### F1. Lối vào / sảnh tầng 3 (trước các phòng nhóm)
- Sảnh dài, thoáng, chạy dọc **vách kính khung đen** sát sàn→trần ở mặt phải và cuối (nhìn ra cây xanh + chung cư).
- **Tường cong bên trái ốp panel gỗ nâu sáng** (vân ngang), ôm cong vào góc.
- **Sàn gạch/đá bóng màu xám sáng** (phản chiếu rõ vách kính).
- Trần phẳng trắng: **3 hốc tròn giật cấp**, mỗi hốc gắn **1 quạt trần 5 cánh màu trắng**; xen đèn downlight tròn.
- **Cột trụ tròn màu trắng** sát vách kính (≥2 cột).
- Đồ đạc: bàn vuông mặt xám + **ghế kiểu café nhựa màu kem-bê** (~3–4 bàn, ~10–12 ghế, xếp quanh bàn); 2 đôn gỗ cao; giá vẽ tranh đen trắng; quạt điều hòa di động; khung lưới treo poster dọc vách kính.

### F2. Hall of Hope — tầng 3 (phòng nhóm đa năng, ~6–7 hàng ghế khi bày)
- **Phong cách** thô mộc/công nghiệp. **Sàn gỗ thanh ghép nâu vàng** bán bóng.
- **Tường bên + tường sau: gạch đỏ để trần** có trụ gạch nhô (pilaster); **tường sân khấu: panel/nan ngang màu trắng có ron đen**.
- **Trần kỹ thuật sơn đen** lộ ống gió, đèn thả chụp vòm đen ánh sáng trắng (~12–16 bóng), miệng gió tròn đen, **2 cụm loa treo**, 1 máy chiếu trắng treo trần.
- **2 thánh giá**: (1) thánh giá **đen mảnh, không phát sáng**, đặt **lệch phải** tường trắng sân khấu; (2) thánh giá âm trong **trụ gạch đỏ bên phải**, khung gỗ nâu, lòng **phát sáng xanh dương** (bật/tắt được).
- **Sân khấu**: bục gỗ sáng thấp (~40–50 cm, 2 bậc), chạy ngang tường trắng; **1 màn chiếu lớn** giữa tường trắng (lệch trái so với thánh giá 1); bục giảng gỗ sáng (đổi chỗ được), loa kiểm âm sàn, chân micro.
- **Ghế**: ghế rời xếp chồng, khung 4 chân kim loại đen, mặt ngồi gỗ ép vàng, lưng tựa **xám đậm** xen **gỗ nâu sáng**; bày **6–7 hàng** chia 2 khối, lối đi giữa; khi trống/tập hát thì **không bày ghế**, có 9–10 chồng ghế dự phòng sát tường trái. → **ghế là biến động**.
- **Cửa**: cửa đôi trắng viền đen có thanh đẩy (push bar) ở tường gạch trái + **biển đèn `EXIT` xanh lá** phía trên.
- Gương lớn áp tường phải phía sau; 3 rèm cuốn trắng trên tường gạch; nhạc cụ đặt dưới sàn bên phải (piano điện, trống điện tử YAMAHA, trống cơ Pearl/Zildjian, amp Roland/Ibanez) — **nhạc cụ là biến động**.

### F3. Agape Sanctuary — tầng 3 (hội trường hiện đại, ~10–11 hàng ghế)
- **Tường sơn trắng/trắng kem**; tường hậu sân khấu có mảng gờ cong lượn sóng + **2 dải đèn đứng phát sáng trắng** hai bên thánh giá.
- **Sàn**: khu ngồi **trải thảm đen/xám đen**; **sân khấu gỗ sáng**.
- **Trần thạch cao trắng giật cấp uốn cong lớn**, đèn downlight tròn, **giàn đèn sân khấu đen (~10–12 spotlight)** treo trước sân khấu, 2 máy chiếu trắng treo trần, loa đen treo trần + loa cột trắng gắn tường.
- **1 thánh giá lớn màu nâu đậm/đen** ở **trung tâm** sân khấu (giữa 2 dải đèn dọc), **đèn LED hắt sáng trắng viền sau (backlit)**, cao gần chạm trần.
- **Sân khấu**: bục gỗ sáng cao ~1–2 bậc; **bàn gỗ nâu sẫm** chính giữa; **bục giảng gỗ sáng**; kệ 4 chân đen bên trái; 4 loa kiểm âm sàn; **buồng kính/mica đựng bộ trống** ở **bên phải** sân khấu; keyboard + đàn phủ bạt dưới sàn phải.
- **Ghế**: ghế rời xếp chồng, khung đen, **lưng gỗ nâu sáng**, **đệm vải màu CAM**, xếp **~10–11 hàng** chia 2 khối, lối đi giữa.
- **Cửa/sổ**: cửa đơn trắng viền đen có thanh đẩy ở góc phải xa (+ đèn báo sáng); **dãy cửa sổ cao có rèm cuốn trắng** kéo kín, trên có lam ngang. Không thấy màn chiếu (có 2 máy chiếu treo trần).

### F4. Faith Sanctuary — tầng 4 (phòng thờ chính, lớn nhất)
- **Tường hậu chia 3 mảng**: mảng giữa **xám ghi** (có dải đèn hắt trắng dọc 2 mép) + **2 mảng trắng kem hai bên làm vùng chiếu**. Hai **tường bên ốp panel phẳng màu kem/be**.
- **Sàn**: khu ngồi **thảm tấm xám trung tính vân caro mờ**; **sân khấu gỗ sáng**.
- **Trần phẳng trắng/be giật cấp nhẹ**, **2–3 dải đèn LED thẳng dài** chạy ngang, **giàn truss kim loại treo đèn sân khấu đen**, **8 loa đen treo trần**, 2 máy chiếu đen treo trần, camera PTZ.
- **1 thánh giá gỗ nâu lớn chính giữa** mảng tường xám, **đèn LED hắt sáng trắng viền sau**, cao gấp ~1,5–2 lần người.
- **Sân khấu**: bục gỗ sáng rộng toàn chiều ngang, cao **~60–80 cm (3–4 bậc)**; **2 vùng chiếu lớn đối xứng** trái & phải kẹp thánh giá (2 máy chiếu); 2 loa kiểm âm sàn; 3 giá nhạc; hàng rào trụ inox dây đỏ.
- **Góc trái sân khấu**: **grand piano đen + keyboard** trên chân X, **buồng kính/mica đựng bộ trống (vỏ đỏ)**.
- **Ghế**: **ghế băng gỗ dài (pews)** màu nâu gỗ ấm, **2 khối lớn hai bên 1 lối đi giữa** (mỗi khối ghép 2 băng đơn đầu sát nhau ⇒ **4 băng/hàng ngang**), **10 hàng mỗi bên** (ảnh hiện trường 24/12/2026 — sửa lại từ ước lượng 8–10 cũ), sau lưng mỗi băng dán tem 3 mã QR + lỗ cắm ly Tiệc Thánh.
- **Bàn**: **bàn Tiệc Thánh gỗ nâu** ở giữa trước sân khấu (dưới sàn chính, sát đầu khối ghế trái), trên có lẵng hoa tươi trắng–hồng; **bàn nhỏ góc phải sân khấu** (dưới màn chiếu phải) khăn trắng + khăn nâu hình thoi, **cụm 5 cây nến Mùa Vọng** + hoa đỏ.
- **Sân khấu (bổ sung theo ảnh)**: **không có bục giảng gỗ cố định** — diễn giả đứng sau **giá nhạc/bục đứng mảnh màu đen** giữa sân khấu (có 1 giá nhạc đen thứ hai bên phải). Mép trước sân khấu căng dây đèn + hoa trang trí trên trụ inox. Trần: **2 dải đèn LED ngang song song + 1 máng đèn hắt rộng phía sau**; giàn truss có **4 spotlight đen**; 3 đèn tường viền vòng nguyệt quế Giáng Sinh ở tường phải (tường phải ốp tấm tiêu âm be).
- **Cửa**: **5 cửa trắng khung đen dọc tường trái** (cửa đầu có bảng mờ `04-01`; cửa thứ 3 có đèn xanh dương sáng) + **1 cửa thoát hiểm có biển EXIT xanh** ở góc trước bên phải.
- **2 màn chiếu đối xứng** hiển thị **cùng 1 slide** hai thứ tiếng (ví dụ: `Bình an Cho Thế Nhân / Peace to Mankind`, `Lu-ca 2:10-14 / Luke 2:10-14`).

### F4b. Phòng phụ huynh + em bé (crying / parents room) — theo anh Đăng cung cấp 24/12/2026
- **Tầng 4 (Faith Sanctuary)**: ở **cuối bên TRÁI hội trường** có **phòng cho phụ huynh + em bé nhỏ**, **vách kính nhìn xuyên ra hội trường nhưng CÁCH ÂM (không ồn)** → trong mô hình đặt nó tại `CRADLE ROOM` tầng 4 (x 17,4–28,0, z 28,4–30) — vách hướng vào hội trường là vách kính, có ghi chú cách âm.
- **Tầng 3 (Agape Sanctuary)**: cũng có **phòng tương tự ở cuối phòng** → dựng tại `CRADLE ROOM` tầng 3 (x 22,7–25,3, z 7,1–15,75) với vách kính hướng vào hội trường Agape.
- Vật liệu: vách kính 2 lớp (khung tối), cửa kính; nội thất tối thiểu: 2–3 ghế + bàn nhỏ, màn/chắn tiêu âm.

### F5. Ghi chú chung cho mô hình 3D
- Ba hội trường **không cùng kiểu hoàn thiện nội thất** (Hall of Hope: gạch đỏ + trần đen lộ ống gió; Agape: trắng + trần thạch cao cong; Faith: panel kem + trần phẳng LED + pews).
- Điểm chung: hướng dọc về sân khấu gỗ có thánh giá, máy chiếu + loa treo trần.
- Biến động (không vẽ cố định): ghế xếp dự phòng, nhạc cụ, người, slide chiếu.
