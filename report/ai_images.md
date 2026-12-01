# Ảnh sinh bằng AI

- **Model / công cụ:**
  - **Google Gemini Image Generation (Imagen):** Sinh 16 ảnh chính (`g1_01`–`g1_03`, `g2_01`–`g2_03`, `g3_01`–`g3_04`, `g4_01`–`g4_03`, `g5_01`–`g5_03`), độ phân giải gốc 1376×768 sau đó chuẩn hóa về 960×540 PNG (cùng kích thước với ảnh CARLA).
  - **ICBINP — I Can't Believe It's Not Photography (mô hình tinh chỉnh từ Stable Diffusion 1.5, chạy qua AI Horde):** Sinh bổ sung 3 ảnh (`g2_04`, `g4_04`, `g5_04`), chuẩn hóa về 960×540 PNG.
  - **Stable Diffusion v1.5 (`stable-diffusion-v1-5`, từ gói dữ liệu fallback của môn học `candidate-02.png`):** Sử dụng 1 ảnh (`g1_04`) sau khi nhiều lần sinh bằng SD1.5 trên AI Horde không đồng thời xuất hiện cả trẻ em lẫn xe buýt/xe khách. Các ảnh sinh từ mô hình nền Stable Diffusion 1.5 tuân thủ giấy phép **CreativeML OpenRAIL-M**.
  - **Công cụ gán nhãn & kiểm tra:** Khởi tạo đề xuất box bằng YOLO11m rồi rà soát, chỉnh sửa, loại bỏ box thừa/nhiễu (tài xế/hành khách ngồi trong xe, phản chiếu trụ A/gạt mưa xe ego, box trùng lớp giữa `car` và `bus`), gắn cờ `occluded` và kiểm tra định dạng CVAT 1.1 bằng `scripts/label_ai.py --resume ai_images/boxes.xml`.

- **Prompt (ghi các prompt đã dùng):**
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01.png`–`g1_04.png`):**
    - `g1_01`: `photorealistic 16:9 dashcam photo, daytime Vietnamese residential street in Hanoi, a blue-and-white city bus parked along the right curb, a young schoolchild wearing a backpack stepping out into the road from behind the front of the parked bus, a white sedan car in the oncoming lane`
    - `g1_02`: `photorealistic 16:9 dashcam photo, late afternoon Vietnamese suburban street with tube houses and trees, a yellow-and-red city bus stopped at the right roadside, a child stepping out from behind the rear of the parked bus onto the asphalt, a silver hatchback car parked further ahead`
    - `g1_03`: `photorealistic 16:9 dashcam photo, overcast morning on a Vietnamese neighborhood street, a green-and-white bus parked on the right side, a small child in a school uniform emerging from behind the bus into the lane, a dark SUV car approaching in the opposite lane`
    - `g1_04`: `Realistic forward-facing dashcam photograph on a residential street in Vietnam, one stationary city bus at the curb and one child stepping out from behind the bus, natural proportions, documentary road safety dataset, clear silhouettes, sunlit late afternoon` (SD1.5)
  - **G2 — Đêm mưa, người băng qua đường (`g2_01.png`–`g2_04.png`):**
    - `g2_01`: `dashcam photo of a Hanoi city street at night in heavy rain, bright reflections of streetlights and car headlights on wet asphalt, a pedestrian in a raincoat carrying an umbrella crossing a crosswalk in front of the camera, two cars with headlights on nearby, rain streaks visible in the air`
    - `g2_02`: `dashcam photo of a Vietnamese urban avenue at night during a downpour, a pedestrian crossing the wet street in front of a stopped city bus on the right, glowing red brake lights of a sedan car ahead reflected on wet pavement, realistic rain droplets and streaks`
    - `g2_03`: `dashcam photo of a Ho Chi Minh City street at night in heavy rain, two pedestrians hurrying across the wet road under umbrellas, oncoming car headlights glaring on the wet surface, a white car parked on the right`
    - `g2_04`: `sharp dashcam road view of a Vietnamese city street at night in pouring rain, two pedestrians in raincoats walking across the wet road in front of headlights, glowing car taillights reflected on wet asphalt`
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01.png`–`g3_04.png`):**
    - `g3_01`: `dashcam photo looking down a narrow Vietnamese urban alley (ngõ) in Hanoi during daytime, a silver sedan and a white car parked tightly along the right edge, three local pedestrians walking along the alley, narrow tube houses and utility wires overhead`
    - `g3_02`: `dashcam photo of a tight Vietnamese residential alley in bright daylight, a black SUV parked on the left side and a white hatchback ahead, two people walking toward the camera and a person standing near a shop doorway`
    - `g3_03`: `dashcam photo of a narrow Vietnamese neighborhood lane during overcast daytime, a parked delivery van/car on the right blocking half the lane, a woman carrying shopping bags and a man walking past the parked vehicle`
    - `g3_04`: `dashcam photo of a sunlit narrow Vietnamese alley lined with small cafes and houses, two parked compact cars along the curb, two pedestrians walking along the edge of the lane and one person crossing ahead`
  - **G4 — Sương mù hoặc ngược sáng (`g4_01.png`–`g4_04.png`):**
    - `g4_01`: `dashcam photo of a Vietnamese provincial highway in dense morning fog, low visibility with misty trees, a white-and-blue passenger bus driving ahead with taillights glowing, a silver car in the adjacent lane, and a pedestrian walking along the right roadside shoulder`
    - `g4_02`: `dashcam photo of a northern Vietnamese road in thick winter fog, a city bus and a dark sedan car partially obscured by mist ahead, a person wearing a jacket standing on the right roadside waiting, muted low-contrast colors`
    - `g4_03`: `dashcam photo of a Vietnamese suburban road shrouded in heavy fog, a yellow bus moving ahead with headlights on, two cars visible through the haze, a pedestrian walking near the right edge of the road`
    - `g4_04`: `candid dashcam photo from car windshield, Vietnamese road in harsh low afternoon sun backlighting with strong golden sun glare and lens flare directly ahead, city bus and sedan car driving ahead, pedestrian walking on right roadside in bright backlight`
  - **G5 — Giờ tan tầm đông đúc (`g5_01.png`–`g5_04.png`):**
    - `g5_01`: `dashcam photo of a busy Hanoi main street during afternoon rush hour, a blue-and-yellow city bus in the right lane, three sedan/SUV cars packed in traffic ahead, several pedestrians walking along the sidewalk and crossing near an intersection`
    - `g5_02`: `dashcam photo of a crowded Ho Chi Minh City boulevard at evening rush hour with glowing traffic lights, a green city bus ahead on the left, multiple cars waiting in traffic, pedestrians crossing a crosswalk in the foreground`
    - `g5_03`: `dashcam photo of a congested Vietnamese urban intersection at morning rush hour, two city buses and three cars moving slowly in heavy traffic, several pedestrians and motorbike riders around the intersection`
    - `g5_04`: `candid dashcam photo from car windshield, crowded Vietnamese city street at afternoon rush hour, large passenger bus in right lane, three cars in traffic ahead, pedestrians walking along sidewalks and crossing, realistic Hanoi street photography`

- **Số ảnh sinh ra:** 27 ảnh (16 ảnh từ Gemini Imagen + 10 ảnh thử nghiệm từ AI Horde ICBINP/SD1.5 + 1 ảnh chọn lọc từ bộ SD1.5 fallback). **Số ảnh giữ lại:** 20 ảnh (đã loại 7 ảnh lỗi từ quá trình thử nghiệm SD1.5).
  - Phân bổ đủ 5 nhóm, mỗi nhóm 4 ảnh (`g1_01`–`g1_04`, `g2_01`–`g2_04`, `g3_01`–`g3_04`, `g4_01`–`g4_04`, `g5_01`–`g5_04`).
  - Thống kê nhãn trong `ai_images/boxes.xml`: tổng cộng **150 bounding box** hợp lệ, gồm **89 `person`**, **50 `car`**, **11 `bus`** (trong đó 79 box được bật cờ `occluded="1"`).

- **Lỗi thường gặp ở ảnh AI:**
  - **Bỏ sót hoặc không ghép được đúng hai đối tượng chính theo prompt (prompt adherence):** Với các mô hình nền SD1.5 (`ICBINP`), khi yêu cầu đồng thời "trẻ em bước ra từ sau xe buýt đang đỗ", mô hình rất hay chỉ vẽ xe buýt mà không có trẻ em (4/5 lần thử cho `g1_04` bị loại vì lý do này) hoặc chỉ vẽ người đeo ba lô mà mất xe buýt.
  - **Lấy nét sai vào bảng đồng hồ/kính chắn gió:** Khi prompt nhấn mạnh `from car windshield`, một số ảnh (như bản thử đầu của `g2_04`) bị lấy nét sắc vào đồng hồ taplô bên trong xe còn toàn bộ đường phố và người đi bộ phía trước bị xóa phông mờ mịt, phải loại bỏ và bỏ từ khóa nội thất xe.
  - **Lỗi chi tiết chữ viết và biển số xe:** Chữ trên biển hiệu cửa hàng, bảng tuyến xe buýt (`GIẤT CHÚT` ở `g1_02`, ký tự biển số ở `g1_04`, `g5_04`) đôi lúc bị sai chính tả tiếng Việt hoặc biến dạng nhẹ.
  - **Biến dạng nhẹ ở đối tượng xa hoặc đám đông:** Ở các cảnh giờ tan tầm đông đúc (`g5_03`, `g5_04`), người đi xe máy hoặc người đi bộ ở xa có chi tiết tay chân/khuôn mặt bị mờ hoặc dính liền nhau, đòi hỏi phải tuân thủ chặt ngưỡng bỏ qua vật thể dưới ~20×20 px khi gán nhãn.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn CARLA ở điểm nào:**
    - **Tính chân thực thị giác và bối cảnh Việt Nam vượt trội:** Ảnh AI tái hiện rất tự nhiên nhà ống, ngõ hẹp, dây điện, biển hiệu tiếng Việt, xe buýt Hà Nội/TP.HCM, áo mưa, nón lá, xe máy chen chúc giờ tan tầm — những yếu tố gần như không có trong bản đồ Town03 kiểu Âu/Mỹ của CARLA.
    - **Thời tiết và ánh sáng thuyết phục hơn hẳn:** Vệt mưa rơi, giọt nước trên kính chắn gió, phản chiếu ánh đèn đêm rực rỡ (`g2_01`–`g2_04`), sương mù dày làm mờ hậu cảnh (`g4_01`–`g4_03`) và ngược sáng chói lòa (`g4_04`) đều trông thật hơn rất nhiều so với lô CARLA S-01 (vốn bị sáng như ban ngày và thiếu hạt mưa).
    - **Đa dạng đối tượng và tình huống che khuất tự nhiên:** Có đủ trẻ em, người lớn, người đi xe máy, nhiều dòng xe con/xe van/xe buýt với tư thế đỗ/lưu thông hợp lý thay vì 1 mẫu xe buýt nằm chắn ngang 90° và 1 nhân vật đồ be lặp lại cả 30 ảnh như CARLA.
  - **Ảnh AI kém CARLA ở điểm nào:**
    - **Không có nhãn tự động (ground truth):** CARLA xuất ngay lập tức bounding box 2D, instance segmentation, semantic segmentation và chỉ số `visibility` chính xác tới từng pixel; trong khi ảnh AI phải tốn công gán nhãn thủ công/bán tự động từng box, dễ sai sót chủ quan ở các ca đông đúc hoặc che khuất nặng.
    - **Khó kiểm soát chính xác hình học, tham số camera và tính nhất quán theo chuỗi thời gian:** CARLA cho phép cố định chính xác độ cao camera (1,6 m), góc pitch (−5°), FOV (90°), khoảng cách vật thể (10–12 m) và sinh chuỗi frame liên tiếp (video/tracking); còn ảnh AI chỉ sinh từng ảnh rời rạc, khó điều khiển chính xác góc nhìn hay khoảng cách mét thực tế.
    - **Cần khâu lọc thủ công để loại ảnh lỗi:** Ảnh AI dễ phát sinh lỗi hình học/sai prompt/mờ nét (trong bài phải loại 7/27 ảnh thử nghiệm), trong khi CARLA ổn định về cấu trúc 3D (chỉ cần sửa logic spawn tránh va chạm cây/cột/hầm).
