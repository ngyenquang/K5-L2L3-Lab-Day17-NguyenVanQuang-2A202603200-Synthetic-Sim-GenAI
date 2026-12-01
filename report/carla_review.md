# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ảnh chụp đường phố rộng có vạch vàng đôi, ánh sáng chập tối nhưng còn khá sáng (độ sáng trung bình ~93), mặt đường có độ bóng ướt nhẹ và phản chiếu đèn đường nhưng hầu như không thấy hạt mưa hay sương mù rõ như kịch bản S-01 (mưa 42, sương 12). Xe buýt Mitsubishi Fuso Rosa chắn ngang hoàn toàn vuông góc với tim đường — tư thế rất phi thực tế; chỉ có 1 người đi bộ (`person#3`, mặc đồ bảo hộ màu be) đi ngay phía trước thân xe, không có ô tô hay người nào khác hiển thị (dù kịch bản đặt tối đa 40 xe, 20 người và 1 xe con phía trước).
- Nhận xét nhãn: Chỉ có 2 vật thể hiển thị là `bus#1` (579×242 px, `vis=0.99`) và `person#3` (42×128 px, `vis=1.00`); cả mask và bounding box đều ôm rất sát vật thể (box xe buýt bao cả gương chiếu hậu bên phải), không bỏ sót vật nào nhìn thấy được. 14 vật thể khác có `bbox=null` (`vis=0.00`) do bị che hoàn toàn sau xe buýt hoặc ngoài khung hình.
- Cần cải thiện kịch bản: Đổi góc xoay xe buýt từ vuông góc 90° sang đỗ song song lề đường hoặc hơi chéo 15–30° (tình huống xe buýt dừng trạm/chuyển làn), giảm góc mặt trời xuống −10° đến −12° hoặc tăng mưa lên 60–75 kèm hiệu ứng hạt mưa rơi, và bổ sung xe cộ/người đi bộ ở các làn xung quanh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi đặt vật thể nghiêm trọng: một thân cây lớn trên vỉa hè đâm xuyên trực tiếp qua phần thân sau của xe buýt, đồng thời đầu xe buýt áp sát vào tường đá chắn bên phải. Người đi bộ (`person#3`) đứng gần bánh trước bên phải, vẫn đúng nhân vật đồ be lặp lại; mặt đường bóng ướt nhưng không thấy mưa rơi rõ và không có xe con nào trong khung hình dù có tới 39 đối tượng bị ẩn sau xe buýt.
- Nhận xét nhãn: `bus#1` (659×271 px, `vis=0.94`) bị thân cây và tán lá che cắt ngang một mảng ở đuôi xe, mask tách đúng phần thân cây nên không tô đè lên cây nhưng vẫn tạo cảm giác nhãn gắn lên vật thể lỗi vật lý; `person#3` (48×145 px, `vis=1.00`) sát và chính xác. Do lỗi xuyên vật thể nặng, nên loại ảnh này khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm (collision check) và khoảng lùi tối thiểu so với lề đường, cây xanh, tường chắn trước khi spawn xe buýt; chỉ chọn các đoạn đường đủ rộng trong Town03.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đoạn đường nhiều làn có cột đèn hai bên, ánh sáng nền khá sáng (~96), mặt đường hơi ướt nhưng không thấy rõ mưa hay sương mù. Xe buýt tiếp tục nằm ngang vuông góc giữa đường, `person#3` đi qua phần giữa-sau thân xe; khung cảnh hoàn toàn trống trơn không có ô tô khác (chỉ 2 vật thể hiển thị), trái với mật độ 40 xe/20 người của kịch bản S-01.
- Nhận xét nhãn: `bus#1` (569×240 px, `vis=0.99`) và `person#3` (40×120 px, `vis=1.00`) có mask và box ôm sát, rõ ràng; không có nhãn nhiễu visibility thấp hay vật bị bỏ sót.
- Cần cải thiện kịch bản: Đa dạng hóa tư thế và ngoại hình người đi bộ (thay đổi blueprint nhân vật, quần áo, hướng di chuyển) và đặt thêm xe lưu thông ở làn đối diện hoặc phía trước để đúng mật độ kịch bản.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ánh sáng tối hơn (~70), gần với cảm giác chập tối hơn các ảnh trước, mặt đường phản chiếu ánh đèn tốt nhưng vẫn thiếu vệt mưa rõ. Có một thân cây lớn ở tiền cảnh bên trái che một phần đuôi xe buýt, `person#3` đứng sát gốc cây gần bánh sau xe buýt; điểm cộng là có thêm 1 ô tô màu đỏ sẫm (`car#16`) chạy ở làn bên phải, gần sát kịch bản hơn.
- Nhận xét nhãn: `bus#1` (533×230 px, `vis=0.93`) bị thân cây che rìa trái nhưng box và mask vẫn bám sát phần nhìn thấy; `person#3` (44×123 px, `vis=1.00`) và `car#16` (129×39 px, `vis=1.00`) đều chính xác, đủ kích thước để giữ lại huấn luyện.
- Cần cải thiện kịch bản: Giữ tình huống có xe con xuất hiện bên cạnh xe buýt, nhưng tăng khoảng cách xe buýt khỏi vỉa hè/cây cối bên trái và bổ sung thêm người đi bộ đang ló dần ra từ sau đầu hoặc đuôi xe buýt (thay vì luôn đứng trước mặt xe buýt với `vis=1.00`).

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm rất gần camera (chiếm 713×316 px, gần kín bề ngang ảnh), bánh trước bên phải leo sát lên mép vỉa hè có bồn hoa — vị trí phi thực tế. `person#3` đứng ở khoảng giữa thân xe; ánh sáng vẫn hơi sáng (~86), mặt đường bóng nhẹ nhưng không thấy rõ mưa. Phía sau đầu xe buýt bên phải thấp thoáng một vật thể đỏ rất xa ngoài nền.
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) sát vật. Tuy nhiên `car#4` (77×5 px, `vis=0.01`, chỉ 55 pixel) là một dải mảnh xíu lộ ra dưới gầm xe buýt, mắt thường gần như không thể nhận ra là ô tô — **cần lọc bỏ** bằng ngưỡng `min_visible` (ví dụ `< 0.15`) và `min_area_px2`.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt đúng dải 10–12 m (tránh quá gần như ảnh này), tránh spawn xe buýt đè lên vỉa hè/bồn cây, và áp dụng bộ lọc hậu xử lý loại bỏ các box `car` lộ dưới gầm xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bối cảnh khu dân cư chập tối (~72), đèn đường bật sáng, mặt đường hơi ẩm nhưng không thấy mưa rơi rõ và không có sương mù. Xe buýt nằm chắn ngang cả lòng đường trước nhà dân, `person#3` đi gần bánh trước; không có ô tô hay người đi bộ nào khác xuất hiện.
- Nhận xét nhãn: Chỉ có `bus#1` (628×255 px, `vis=0.98`) và `person#3` (44×138 px, `vis=1.00`), cả hai đều có box và mask rất chuẩn, không thiếu nhãn và không có box nhiễu.
- Cần cải thiện kịch bản: Tăng mật độ giao thông quanh khu vực ego-vehicle (spawn xe/người trong bán kính 15–50 m thay vì rải ngẫu nhiên toàn bản đồ Town03 khiến khung hình trống), và bật hiệu ứng giọt mưa trên kính hoặc vệt mưa trong không khí.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường rộng có vạch kẻ rõ, ánh sáng trung bình (~89), có ánh phản chiếu đèn phanh màu đỏ dưới gầm xe buýt lên mặt đường ướt nhưng vẫn không thấy mưa rơi rõ. Điểm tốt là có 1 xe sedan đen (`car#12`) xuất hiện ở rìa trái khung hình, tăng tính tự nhiên so với các frame trống; tuy nhiên xe buýt vẫn nằm ngang cứng nhắc và `person#3` đứng ngay trước xe buýt.
- Nhận xét nhãn: `bus#1` (`vis=0.99`), `person#3` (`vis=1.00`) và `car#12` (207×71 px, `vis=0.94`, hơi bị cắt ở mép trái) đều chuẩn xác và đáng giữ lại. Riêng `car#7` (82×18 px, `vis=0.18`, 885 px) chỉ lộ phần gầm và bánh xe phía dưới gầm xe buýt — rất khó nhận diện nếu không nhìn ánh đèn đỏ, nên cân nhắc lọc hoặc gán cờ `occluded`/xem xét ngưỡng `min_visible >= 0.20`.
- Cần cải thiện kịch bản: Cho xe con phía sau xe buýt lệch sang làn bên cạnh hoặc thò rõ đầu/đuôi xe thay vì bị thân xe buýt che gần hết chỉ còn gầm, và bổ sung kịch bản người đi bộ bị xe buýt che một phần (`vis` khoảng 0.3–0.7).

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh bị đặt **bên trong hầm đường bộ** tường ốp gạch sáng bóng: xe buýt nằm ngang chắn kín gần chạm hai vách hầm, hoàn toàn phi lý về mặt giao thông. Ánh đèn trần hầm làm ảnh rất sáng (~98), không còn cảm giác đêm tối, và mặt đường trong hầm lại phản chiếu ướt sũng như ngoài trời mưa (lỗi tính chân thực). `person#3` đứng gần bánh sau bên trái.
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) sát vật. `car#2` (38×9 px, `vis=0.03`, 185 px) chỉ là một vệt rất nhỏ dưới gầm đuôi xe buýt — **bắt buộc phải lọc bỏ** vì không thể nhận dạng.
- Cần cải thiện kịch bản: Loại trừ các waypoint nằm trong hầm (tunnel) hoặc cầu kín khi chọn vị trí spawn cho kịch bản mưa đêm ngoài trời S-01.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước khu chung cư trắng, độ sáng nền cao (~100), trông gần như chiều muộn có mây hơn là đêm mưa; không thấy hạt mưa hay sương mù rõ. Đầu xe buýt áp sát sát vỉa hè bên phải, `person#3` đi gần bánh trước; không có bất kỳ ô tô hay người đi bộ nào khác xuất hiện.
- Nhận xét nhãn: `bus#1` (614×275 px, `vis=0.99`) và `person#3` (43×133 px, `vis=1.00`) có box và mask sạch, ôm sát vật, không có nhãn rác.
- Cần cải thiện kịch bản: Hạ độ cao mặt trời xuống sâu hơn (`sun_altitude_angle` từ −8° xuống −12° đến −15°) để thực sự ra bối cảnh đêm tối, bật đèn pha/đèn hậu các xe và bổ sung mật độ phương tiện xung quanh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư tối hơn (~68), hợp với cảm giác chập tối hơn nhưng vẫn thiếu vệt mưa và vũng nước đặc trưng. Xe buýt nằm ngang giữa khúc cua với bánh trước chạm sát mép cỏ vỉa hè bên phải; `person#3` đi gần bánh sau, khung hình vắng tanh không có xe khác.
- Nhận xét nhãn: `bus#1` (604×255 px, `vis=0.98`) và `person#3` (45×129 px, `vis=1.00`) đều bám sát và chính xác, không có vật bị bỏ sót.
- Cần cải thiện kịch bản: Giữ độ sáng tối ở mức tương đương ảnh này hoặc tối hơn nhẹ, đặt xe buýt theo hướng lưu thông dọc đường cong thay vì chắn ngang, và thêm 1–2 xe con đang tiến tới ở làn đối diện.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng hai chiều có tường gạch và cây lá vàng bên phải, ánh sáng trung bình (~85), mặt đường hơi bóng nhưng không thấy mưa rơi hay sương. Bố cục lặp lại y hệt các ảnh trước: cùng 1 chiếc xe buýt chắn ngang đường ở chính giữa và cùng 1 người đi bộ mặc đồ be (`person#3`) đi trước thân xe, không có xe nào khác.
- Nhận xét nhãn: `bus#1` (544×239 px, `vis=0.99`) và `person#3` (38×115 px, `vis=1.00`) có box và mask chính xác, không nhiễu.
- Cần cải thiện kịch bản: Phá vỡ sự lặp lại bố cục bằng cách thay đổi vị trí tương đối của camera (lệch trái/phải, khoảng cách 8–20 m), đổi loại/màu xe buýt và tạo thêm nhiều tình huống che khuất thực sự (người bước ra từ đầu/đuôi xe buýt).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố trước tòa nhà cao tầng, ảnh sáng (~100), thiếu hẳn không khí đêm mưa. Xe buýt đứng rất gần camera (680×302 px), đầu xe sát vỉa hè bên phải còn `person#3` đi gần bánh sau bên trái trên vạch vàng đôi; hoàn toàn vắng xe cộ khác dù có 34 đối tượng ẩn trong metadata.
- Nhận xét nhãn: `bus#1` (`vis=0.98`) và `person#3` (52×146 px, `vis=1.00`) sát vật, sạch sẽ, không có lỗi mask.
- Cần cải thiện kịch bản: Giảm độ sáng tổng thể (tăng mây/giảm ánh sáng môi trường), tăng độ dày mưa và sương, đồng thời điều chỉnh logic spawn để các xe nền xuất hiện trong tầm nhìn camera thay vì bị khuất hoàn toàn sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đoạn đường hẹp kẹp giữa tường đá chắn bên phải và dãy nhà bên trái (lặp lại bối cảnh giống ảnh 02 và 15), ánh sáng tối vừa (~72). Đầu xe buýt rọi đèn pha sáng lòa thẳng vào bức tường đá bên phải — rất bất hợp lý. Tuy nhiên có 1 xe con phía sau đuôi xe buýt bên trái (`car#17`) đang bật đèn pha ló ra, tạo thêm chiều sâu bối cảnh.
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) chuẩn. `car#17` (23×29 px, `vis=0.27`, 410 px) lộ phần đèn pha và mũi xe phía sau đuôi xe buýt — có thể giữ làm ca che khuất khó hoặc gắn cờ `occluded`. Ngược lại, `car#2` (80×6 px, `vis=0.03`, 144 px) chỉ là dải gầm xe siêu mảnh dưới đuôi xe buýt — **nên lọc bỏ**.
- Cần cải thiện kịch bản: Không đặt xe buýt chắn ngang sát tường chắn, và đặt ngưỡng lọc `min_visible >= 0.15` kết hợp `min_area_px2` để loại các mảnh xe lộ dưới gầm.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường nhiều làn chập tối (~72), mặt đường bóng loáng phản chiếu đèn đường khá tốt nhưng vẫn chưa thấy hạt mưa rõ. Có một xe thể thao màu đỏ sẫm (`car#14`) ở rìa phải khung hình, giúp cảnh đỡ đơn điệu hơn; xe buýt vẫn nằm ngang chắn đường và `person#3` đi ở nửa sau thân xe.
- Nhận xét nhãn: `bus#1` (`vis=0.99`), `person#3` (`vis=1.00`) và `car#14` (181×59 px, `vis=0.97`, hơi bị cắt ở mép phải) đều có box và mask chuẩn, kích thước đủ lớn nên giữ toàn bộ để huấn luyện.
- Cần cải thiện kịch bản: Giữ tông ánh sáng tối và có xe con đi kèm như ảnh này, nhưng xoay xe buýt về tư thế giao thông hợp lý hơn và đặt thêm ít nhất 1 người đi bộ khác đang bị xe buýt che một phần.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lặp lại đoạn đường có tường đá chắn bên phải (tương tự ảnh 02, 13, 30), ánh sáng hơi sáng (~86), mưa và sương mờ nhạt. Xe buýt nằm ngang với đầu xe gần sát tường đá, `person#3` đứng ngay sát bánh trước bên phải; dù metadata ghi tới 41 đối tượng ẩn nhưng khung hình không thấy thêm bất kỳ xe hay người nào.
- Nhận xét nhãn: `bus#1` (564×230 px, `vis=0.98`) và `person#3` (38×122 px, `vis=1.00`) ôm sát, chính xác, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Phân bổ đều vị trí chụp trên nhiều tuyến phố khác nhau của Town03 (hoặc thêm Town05/Town10HD) để tránh lặp nền tường đá, và cho xe chạy tự do đi vào đúng đoạn đường trước mặt ego-vehicle.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh sáng (~93), đường phố có vỉa hè, ghế đá và thùng rác bên phải. Đây là một trong số rất ít ảnh (2/30 ảnh) có thêm người đi bộ thứ hai: một phụ nữ áo xanh (`person#7`) đứng trên vỉa hè bên phải, giúp đa dạng hơn về lớp `person`. Tuy nhiên đầu xe buýt vẫn áp sát lề phải và `person#3` đứng ngay trước bánh trước; chưa thấy rõ mưa hay ô tô khác.
- Nhận xét nhãn: `bus#1` (`vis=0.98`), `person#3` (48×145 px, `vis=1.00`) và `person#7` (53×187 px, `vis=1.00`) đều có mask và box sát vật, rõ nét, xứng đáng giữ lại toàn bộ.
- Cần cải thiện kịch bản: Tăng xác suất xuất hiện người đi bộ trên vỉa hè và băng qua đường với ngoại hình đa dạng như `person#7`, đồng thời chỉnh ánh sáng tối hơn và tăng cường độ mưa cho đúng kịch bản đêm mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố chập tối (~86) có tường gạch phía bên phải, mặt đường ẩm nhẹ nhưng thiếu hiệu ứng mưa rơi. Xe buýt nằm rất gần camera (656×298 px) chắn ngang cả hai chiều đường, `person#3` đi qua ngay phía sau bánh sau bên trái; không có xe khác hay người khác.
- Nhận xét nhãn: `bus#1` (`vis=0.98`) và `person#3` (53×148 px, `vis=1.00`) có nhãn sạch và ôm sát, không bỏ sót vật thể.
- Cần cải thiện kịch bản: Thêm xe đang di chuyển ở các làn bên cạnh, đa dạng hóa khoảng cách từ camera đến xe buýt (không chỉ 10–12 m mà mở rộng 8–25 m) và thay đổi tư thế xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Ảnh khá sáng (~94), mặt đường có mũi tên rẽ phải và hàng rào trắng trên vỉa hè bên phải. Xe buýt ở rất gần (726×292 px), chắn ngang trực tiếp lên làn rẽ phải, `person#3` đi ở khoảng giữa-trước thân xe; không thấy hạt mưa, không có ô tô khác.
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (52×163 px, `vis=1.00`) có box và mask rất khớp, không có nhãn thừa hoặc thiếu.
- Cần cải thiện kịch bản: Đưa xe buýt chạy đúng chiều mũi tên làn đường hoặc dừng đón khách sát lề phải thay vì chắn ngang, và tăng độ tối + mưa rơi để khớp với yêu cầu đêm mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh ngã tư có đèn tín hiệu giao thông và dãy nhà gạch phía sau, độ sáng tối vừa (~71), mặt đường ướt có vũng nước phản chiếu ánh đèn khá chân thực hơn nhiều ảnh khác. Tuy vậy vẫn không thấy mưa rơi trong không khí, không có xe con nào tại ngã tư, và `person#3` vẫn đứng đúng mẫu cũ trước thân xe buýt chắn ngang.
- Nhận xét nhãn: `bus#1` (582×237 px, `vis=0.99`) và `person#3` (27×126 px, `vis=1.00`, dáng nghiêng mảnh) đều có box và mask chính xác, sạch sẽ.
- Cần cải thiện kịch bản: Tận dụng bối cảnh ngã tư đèn đỏ này để dựng tình huống tự nhiên hơn: xe buýt đang rẽ hoặc dừng chờ đèn, có thêm xe con dừng cạnh làn và người đi bộ băng qua đúng vạch kẻ đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh ngay dưới gầm cầu vượt/đường sắt trên cao, ánh sáng khá sáng (~88). Lỗi vị trí nghiêm trọng: đầu xe buýt áp sát, gần như đâm thẳng vào trụ cầu bê tông lớn bên phải, còn mặt đường ngay dưới mái cầu vượt vẫn bóng ướt đều như ngoài trời mưa. `person#3` đi gần bánh trước, không có xe khác.
- Nhận xét nhãn: `bus#1` (594×258 px, `vis=0.99`) và `person#3` (41×128 px, `vis=1.00`) có mask và box bám sát vật; tuy nhiên gương chiếu hậu bên phải của xe buýt hơi chồng lên vùng trụ cầu.
- Cần cải thiện kịch bản: Kiểm tra khoảng trống xung quanh trụ cầu vượt khi chọn điểm đặt xe buýt (hoặc đặt xe buýt chạy dọc theo làn dưới gầm cầu), tránh lỗi xe buýt đâm vào trụ cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường phố gần cầu vượt, ánh sáng hơi sáng (~92), mưa mờ nhạt. Điểm tốt là có 1 ô tô tối màu (`car#4`) đang chạy tới phía sau đuôi xe buýt ở bên trái, tạo tình huống che khuất một phần rất có ích; `person#3` đứng gần bánh sau bên trái.
- Nhận xét nhãn: `bus#1` (`vis=0.98`), `person#3` (`vis=1.00`) và `car#4` (129×77 px, `vis=0.58`) đều chính xác và nên giữ lại (đặc biệt `car#4` là mẫu che khuất tốt). Tuy nhiên `car#2` (6×2 px, `vis=0.00`, chỉ đúng 9 pixel) là một chấm nhiễu siêu nhỏ dưới gầm bánh sau xe buýt — **bắt buộc lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc diện tích (`min_area_px2 >= 200–400 px²`) và `min_visible >= 0.15` để loại triệt để các box vài pixel như `car#2`, đồng thời giữ/mở rộng các ca xe con bị che một phần như `car#4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại là cảnh **trong đường hầm** (lặp lỗi giống ảnh 08 và 24), nhưng nặng hơn: bức tường/dải phân cách bê tông bên trái **che cắt và đâm sát vào đuôi xe buýt**, trong khi xe buýt chắn ngang hết lòng hầm. Mặt đường trong hầm vẫn bóng ướt bất hợp lý; ánh sáng tối hơn ảnh 08 (~68), `person#3` đi gần bánh trước.
- Nhận xét nhãn: `bus#1` (552×249 px, `vis=0.86`) bị tường bê tông che mất phần đuôi bên trái, mask cắt đúng theo mép tường nhưng tình huống vật lý sai nặng; `person#3` (`vis=1.00`) sát vật. Nên loại ảnh này khỏi dữ liệu huấn luyện kịch bản ngoài trời.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ các waypoint trong hầm khỏi danh sách vị trí sinh ảnh của kịch bản S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đây là ảnh **sáng nhất toàn lô** (độ sáng trung bình ~110), trông giống ban ngày trời âm u hoàn toàn chứ không phải mặt trời −8° đêm mưa như kịch bản S-01; không thấy mưa hay sương. Xe buýt nằm ngang chắn cả đường ngay trước cửa hàng kính và ghế đá vỉa hè, bánh trước sát mép vỉa hè; `person#3` đi ở chính giữa, không có ô tô khác.
- Nhận xét nhãn: `bus#1` (683×282 px, `vis=0.98`) và `person#3` (49×153 px, `vis=1.00`) có box và mask rất sát, sạch, không thiếu hay thừa nhãn.
- Cần cải thiện kịch bản: Kiểm tra lại cài đặt ánh sáng/auto-exposure của camera RGB trong CARLA (tắt hoặc giới hạn `enable_postprocess_effects` / `exposure_compensation` để camera không tự kéo sáng cảnh đêm thành như ban ngày).

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nghiêm trọng nhất cả lô: ảnh chụp **trong hầm tối** (~49), một cột bê tông lớn giữa hầm **đâm xuyên cắt đôi thân xe buýt**! Đồng thời `person#3` đứng ẩn ngay trong vùng bóng đen của cột bê tông nên rất tối và khó nhìn bằng mắt thường. Cảnh hoàn toàn phi thực tế và sai kịch bản mưa đêm ngoài trời.
- Nhận xét nhãn: Do bị cột bê tông xuyên qua giữa thân, mask của `bus#1` (628×274 px, `vis=0.66`) bị tách làm 2 mảnh rời nhưng 1 bounding box lớn vẫn bao trùm cả phần cột bê tông ở giữa — gây nhiễu rất nặng cho mô hình detection. `person#3` (`vis=1.00`) đúng vị trí nhưng quá tối. **Phải loại bỏ ảnh này**.
- Cần cải thiện kịch bản: Cấm spawn trong hầm và bắt buộc kiểm tra va chạm 3D (bounding box collision) giữa xe buýt với toàn bộ vật thể tĩnh (cột, tường, cây) trước khi chụp frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Là một trong số ít ảnh có độ tối thực sự giống đêm (~40) và có vạch kẻ người đi bộ (crosswalk) ngay phía trước xe buýt, đúng tinh thần kịch bản S-01 nhất về ánh sáng và bối cảnh. Có thêm 1 ô tô đỏ (`car#6`) ló ra phía sau đầu xe buýt bên phải; tuy vậy vẫn ít thấy hạt mưa và xe buýt vẫn nằm ngang cứng.
- Nhận xét nhãn: `bus#1` (`vis=0.99`), `person#3` (33×117 px, `vis=1.00`) và `car#6` (57×36 px, `vis=0.46`, 1334 px) đều chính xác và rất có giá trị huấn luyện (ca đêm tối + xe bị che một nửa). Tuy nhiên `car#2` (3×3 px, `vis=0.00`, chỉ 7 pixel) dưới gầm đuôi xe buýt là nhãn rác hoàn toàn — **bắt buộc lọc bỏ**.
- Cần cải thiện kịch bản: Lấy mức ánh sáng tối và bố cục vạch sang đường của ảnh này làm chuẩn cho cả lô, thêm hiệu ứng mưa rõ hơn, và áp dụng bộ lọc loại box siêu nhỏ (`< 20×20 px` hoặc `vis < 0.15`).

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại bối cảnh dưới gầm cầu vượt (tương tự ảnh 20), ảnh quá sáng (~95) so với kịch bản đêm mưa, mặt đường bóng ướt ngay dưới gầm cầu. Xe buýt nằm ngang chiếm gần hết mặt đường, `person#3` đứng ngay trước thân xe; phía xa bên trái dưới gầm cầu có một chấm xe con rất nhỏ.
- Nhận xét nhãn: `bus#1` (`vis=0.99`) và `person#3` (`vis=1.00`) sát vật. Riêng `car#4` (9×4 px, `vis=1.00`, chỉ 27 pixel) ở rất xa bên trái là quá nhỏ để mô hình học (dưới ngưỡng 20×20 px), dù `vis=1.00` nhưng **vẫn cần lọc bỏ theo diện tích** (`min_area_px2`).
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc diện tích tối thiểu song song với ngưỡng visibility, giảm độ sáng phơi sáng camera và tránh lặp lại bối cảnh gầm cầu vượt khô ráo.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất toàn lô (~31), đặt ngay cửa hầm/hẻm tường cao: bức tường tối bên trái che khuất khoảng 20% đuôi xe buýt và đè sát lên vị trí `person#3` khiến người đi bộ gần như chìm vào bóng tối, còn đèn pha xe buýt chiếu sáng rực thẳng vào tường đá bên phải. Tư thế xe buýt bị kẹt ngang giữa hai bức tường rất phi thực tế.
- Nhận xét nhãn: `bus#1` (492×243 px, `vis=0.80`) bị tường bên trái cắt cụt phần đuôi; `person#3` (29×131 px, `vis=1.00`) có box chính xác nhưng độ tương phản cực thấp gần như lẫn vào tường đen. Không có xe nào khác.
- Cần cải thiện kịch bản: Tránh spawn xe buýt ở cửa hầm/đoạn đường kẹp tường hẹp; nếu muốn giữ mẫu người đi bộ trong điều kiện tối, nên đặt ở không gian đường phố mở có đèn pha xe ego chiếu tới.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố khu nhà cao tầng, ánh sáng khá sáng (~94), mặt đường ẩm nhẹ nhưng không thấy mưa rơi. Đây là ảnh thứ 2/30 có thêm người đi bộ khác: một người đàn ông mặc áo sơ mi kẻ (`person#29`) đứng trên vỉa hè rìa phải. Xe buýt nằm rất gần (670×274 px) chắn ngang vạch vàng đôi, `person#3` đứng ngay trước mũi bánh trước; không có ô tô nào hiển thị dù có 35 vật bị ẩn.
- Nhận xét nhãn: `bus#1` (`vis=0.98`), `person#3` (53×152 px, `vis=1.00`) và `person#29` (40×92 px, `vis=1.00`) đều bám sát và chính xác, không có box nhiễu.
- Cần cải thiện kịch bản: Tăng số lượng người đi bộ đa dạng xuất hiện cùng lúc (kể cả người đang bước ra từ phía sau xe buýt), giảm độ sáng cảnh đêm và bổ sung phương tiện lưu thông ở làn đối diện.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đoạn đường rộng gần giao lộ có đèn tín hiệu giao thông phía sau, ánh sáng trung bình (~84), mặt đường phản chiếu ánh đèn nhưng vẫn không thấy mưa rơi hay sương rõ. Bố cục tiếp tục lặp lại: xe buýt chắn ngang đường, `person#3` đi gần bánh sau bên trái, đường hoàn toàn vắng bóng ô tô khác.
- Nhận xét nhãn: `bus#1` (598×245 px, `vis=0.98`) và `person#3` (40×131 px, `vis=1.00`) có box và mask sạch sẽ, khớp sát đối tượng.
- Cần cải thiện kịch bản: Đa dạng hóa góc quay và vị trí xe buýt (ví dụ xe buýt đỗ sát lề, chạy cùng chiều hoặc cắt chéo nhẹ ở ngã tư), tăng mật độ xe lưu thông và bật mưa nặng hạt hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường tường đá chắn bên phải (như ảnh 02, 13, 15), ánh sáng hơi sáng (~84), đèn pha xe buýt chiếu chói thẳng vào tường đá bên phải. `person#3` đứng ngay trước bánh trước xe buýt; không thấy mưa rơi rõ và mặt đường gần như trống (34 vật thể bị ẩn sau xe buýt hoặc ngoài khung hình).
- Nhận xét nhãn: `bus#1` (`vis=0.98`) và `person#3` (38×117 px, `vis=1.00`) sát vật. Riêng `car#2` (81×11 px, `vis=0.09`, 428 px) chỉ là một dải mỏng phần gầm xe phía sau ló dưới gầm đuôi xe buýt — mắt thường rất khó nhận ra ô tô, **nên lọc bỏ** bằng ngưỡng `min_visible >= 0.15`.
- Cần cải thiện kịch bản: Tránh lặp lại các điểm spawn kẹp tường đá, đổi tư thế xe buýt cho tự nhiên và áp dụng bộ lọc hậu xử lý loại bỏ các nhãn `car` có `visibility < 0.15` ló dưới gầm xe buýt.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. **Bố cục rập khuôn và lỗi vật lý/vị trí xe buýt nghiêm trọng:** Trong cả 30/30 ảnh, chỉ dùng đúng 1 mẫu xe buýt (Mitsubishi Fuso Rosa trắng sọc xanh) đặt chắn ngang gần như vuông góc 90° giữa đường và đúng 1 nhân vật người đi bộ chính (`person#3`, mặc đồ bảo hộ màu be) luôn đứng hoàn toàn phía trước xe buýt (`vis = 1.00` ở 30/30 ảnh — không có khung hình nào người đi bộ thực sự bị xe buýt che khuất một phần!). Nhiều ảnh bị lỗi xuyên/đụng vật thể nặng: cây đâm xuyên thân xe buýt (ảnh 02), cột hầm cắt đôi thân xe (ảnh 24), xe buýt chắn ngang trong hầm tối hoặc đâm sát tường/trụ cầu (ảnh 08, 20, 22, 27), bánh xe leo vỉa hè (ảnh 05, 10, 18, 23).
  2. **Thời tiết và ánh sáng không đạt kịch bản S-01 "đêm mưa":** Dù kịch bản yêu cầu mặt trời −8°, mưa 42, mây 66, sương 12, nhưng phần lớn ảnh (27/30 ảnh có độ sáng trung bình 68–110, cao nhất ảnh 23 tới 110) trông sáng như chiều muộn/ban ngày âm u do auto-exposure của camera; chỉ 3/30 ảnh (24, 25, 27) thực sự tối. Hiệu ứng mưa chỉ thể hiện qua mặt đường hơi bóng ướt (kể cả trong hầm và dưới gầm cầu!), hầu như không thấy hạt mưa rơi hay sương mù.
  3. **Mật độ giao thông cực thưa và có nhãn nhiễu dưới gầm xe/quá nhỏ:** Dù kịch bản đặt tối đa 40 xe và 20 người, nhưng 19/30 ảnh chỉ hiển thị đúng 2 vật thể (`bus#1` và `person#3`), chỉ 8/30 ảnh có thêm ô tô và chỉ 2/30 ảnh (ảnh 16, 28) có thêm người đi bộ thứ hai — phần lớn xe/người nền đều bị ẩn sau xe buýt hoặc nằm xa ngoài khung hình. Về nhãn, có 7 nhãn `car` nhiễu cần lọc bỏ: 6 box chỉ lộ dải mảnh dưới gầm xe buýt với `visibility` từ 0.00 đến 0.09 (ảnh 05, 08, 13, 21, 25, 30, cá biệt `car#2` chỉ 3×3 px và 6×2 px) và 1 box ở quá xa (`car#4` chỉ 9×4 px dù `vis=1.00` ở ảnh 26).

- **Tình huống còn thiếu:**
  - **Người đi bộ thực sự bị xe buýt che khuất một phần (`vis` 0.25–0.75):** Toàn lô đều có `person#3` với `vis = 1.00` đứng trước xe buýt; hoàn toàn thiếu ca nguy hiểm nhất là người (đặc biệt trẻ em) mới ló nửa người ra từ sau đầu/đuôi xe buýt đang đỗ.
  - **Đa dạng đối tượng và bối cảnh thực tế (đặc biệt bối cảnh Việt Nam):** Thiếu sự đa dạng về người đi bộ (trẻ em, người mặc áo mưa, cầm ô, đi thành nhóm, người lái xe máy), thiếu các loại xe buýt/xe khách/xe tải/xe con khác nhau, thiếu ngõ hẹp, giờ tan tầm đông đúc.
  - **Điều kiện thời tiết và tầm nhìn bất lợi thực sự:** Thiếu mưa lớn có vệt mưa và nước bắn, thiếu sương mù dày làm giảm tầm nhìn xa, thiếu tình huống ngược sáng đèn pha/mặt trời buổi chiều.

- **Đề xuất kịch bản cho lần chạy sau:**
  - **Sửa vị trí và tư thế xe buýt (Collision-free & Realistic):** Chỉ spawn tại các waypoint đường phố mở (loại bỏ toàn bộ hầm, gầm cầu hẹp, khúc cua sát tường đá), bật kiểm tra va chạm 3D với cây/tường/cột. Đổi góc xe buýt sang đỗ song song sát lề đường hoặc lệch 10–25° đang tấp/rời trạm, đa dạng khoảng cách camera từ 8 m đến 25 m và đổi nhiều blueprint/màu xe buýt khác nhau.
  - **Dựng đúng ca che khuất người đi bộ:** Thay đổi ngẫu nhiên blueprint người đi bộ (bao gồm cả trẻ em, nhiều màu áo tối/sáng) và cho người đi bộ xuất phát từ phía sau đầu/đuôi xe buýt bước dần ra đường để thu được chuỗi frame có `visibility` trải đều từ 0.2 đến 1.0.
  - **Chỉnh ánh sáng, thời tiết và camera:** Giảm `sun_altitude_angle` xuống −12° đến −15°, tắt/hạn chế auto-exposure (`exposure_mode = manual` hoặc giảm `exposure_compensation`) để ảnh đêm tối thực sự; tăng `precipitation` lên 65–85, `precipitation_deposits` 60–80, `fog_density` 25–45 (và thêm biến thể sương mù dày 60–80, ngược sáng +5° đến +10°).
  - **Tăng mật độ trong tầm nhìn và lọc nhãn tự động:** Spawn 6–12 xe và 4–8 người đi bộ tập trung trong bán kính 15–60 m quanh ego-vehicle (làn đối diện, vỉa hè, ngã tư) thay vì rải đều toàn bản đồ. Ở bước xuất nhãn, áp dụng bộ lọc `min_area_px2 >= 400` (tương đương ~20×20 px ở 960×540) và `min_visible >= 0.15` (gắn cờ `occluded` cho khoảng `0.15–0.75`) để loại sạch các nhãn nhiễu lộ dưới gầm xe hoặc quá xa.
