# Levels (nguồn dữ liệu duy nhất)

Thư mục JSON, mỗi màn một file — xem `docs/Unity-Architecture-Fish-Draw.md` mục 15.8.

- `catalog.json` — danh sách màn theo thứ tự chơi + schemaVersion / generatorVersion / packVersion
- `tiers.json` — 4 preset mức (Dễ / Trung bình / Khó / Rất khó)
- `levels/*.json` — mỗi file là một màn. Thứ tự lấy theo `catalog.json`, có thể khác tên file.
- `openingBubbles` trong file màn — tùy chọn ghim bóng hoặc xếp hàng đợi. `linkGroup > 0` nhóm 2–4 bóng thường cùng lõi nằm kề nhau.
- `hiddenItems` trong file màn — tùy chọn đặt khoang và vật phẩm Tìm kho báu.
- `models/<ten>.json` — model voxel (dims, layers[y][z*W+x], colorMap), cùng định dạng prototype web

Level Editor đọc/ghi thẳng các file này. Trên Android đọc bằng UnityWebRequest (StreamingAssets nằm trong APK).
