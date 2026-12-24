# QBC 3D — Queenstown Baptist Church (495 Margaret Drive, Singapore)

Mô hình 3D web (Three.js 0.180, local bundle) dựng lại nhà thờ **Queenstown Baptist Church / 女皇鎮浸信會** từ tư liệu công khai:

- `QBC-Interior-Map_20250509.pdf` — bản đồ nội thất 4 tầng (Nhà thờ công bố công khai)
- 3 ảnh Google Street View (03/2025) mặt ngoài toà nhà
- 6 ảnh hiện trường + khung video nội thất tầng 3–4 (do chủ nhà cung cấp)

Xem tại: **https://dangnsh.github.io/qbc-3d/index.html**

## Nội dung

- **Ngoại thất**: 4 khối mặt đứng (cánh trái xám đậm lùi; khối giữa có L1 mở cột vuông trắng + chỉ trần đỏ, L2 lùi sau cột tròn trắng, L3 hộp kính nhô ra, L4 băng kính thấp; khối lùi phải tường xám đặc + diềm mái trắng; tường trắng có thánh giá, mép trái bo tròn), diềm chữ **QUEENSTOWN BAPTIST CHURCH**, chữ Hán dọc **女皇鎮浸信會**, 2 canopy cổng thông thuỷ **4.5m**, số **495**, hàng rào block xám + dải cây lá đỏ, cây lớn, nhà mái ngói đỏ bên phải.
- **Nội thất** theo bản đồ + ảnh hiện trường: L1 Fellowship Hall/Carpark + Playground; L2 Office/Library/Conference/Prayer Room/Treasury/Nursery + lớp 02-xx; L3 **Hall of Hope** (gạch đỏ để trần, trần đen lộ ống gió, 2 thánh giá, ghế rời xếp chồng) + **Agape Sanctuary** (trắng/trần thạch cao cong, thảm đen, ghế đệm cam, thánh giá backlit) + sảnh/vách kính/phòng nhóm; L4 **Faith Sanctuary** (tường hậu 3 mảng + 2 vùng chiếu đối xứng, thánh giá gỗ backlit, pews gỗ 2 dãy, grand piano + buồng trống kính bên trái sân khấu, thảm tấm xám).
- **UI**: 6 preset góc nhìn, toggle nhãn phòng / cắt mái + vỏ ngoài / grid, chọn tầng 1–4.

## Độ tin cậy

- Số tầng, tên/vị trí phòng, vật liệu & màu nội thất: **FACT** — đọc trực tiếp từ bản đồ và ảnh.
- Kích thước tuyệt đối, 3 mặt đứng còn lại (sau/hai hông), sức chứa: **EST** — ước lượng theo tỷ lệ (mốc duy nhất có số là thông thuỷ canopy 4.5 m).
- Chi tiết: xem `ARCH_SPEC.md` (các mục A–F).

## License / nguồn

Three.js: MIT. Tư liệu kiến trúc: Nhà thờ Queenstown Baptist (bản đồ nội thất công bố + ảnh Street View Google). Ảnh hiện trường có người được lưu trong thư mục gốc cùng `ARCH_SPEC.md`; repo chỉ chứa phần mô hình + spec.
