# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đường ướt, sương nhẹ. Minibus CARLA đậu ngang chắn cả 2 làn, 1 người lớn đi bộ đứng trước thân xe, thấy toàn thân. Sai S-01: người không bước ra từ sau xe buýt mà đứng sẵn trước xe.
- Nhận xét nhãn: Box bus và person sát vật; box bus rộng thêm phần gương chiếu hậu nhưng chấp nhận được. Bus vis 0.99, person 1.00, giữ cả hai. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Đặt người ở sau xe (phía xa camera), cho người đi ra từ đầu xe; đỗ bus dọc lề đường thay vì chắn ngang làn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, đèn đường, mặt đường ướt. Bus đâm xuyên vào tán cây (cành cây lòi qua nóc xe) và đầu xe dí sát tường đá, trông không thật. Người đứng ở đầu xe, thấy toàn thân. Sai S-01.
- Nhận xét nhãn: Box sát; mask bus đã trừ phần cành cây che (vis 0.94). Person vis 1.00, giữ.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn bus (bỏ điểm spawn trùng cây/tường); dời người ra sau đầu xe, chỉ ló nửa người.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đêm, cột đèn đường, nhà xa, đường ướt nhẹ. Bus chắn ngang, người đứng giữa hai bánh, thấy toàn thân. Bối cảnh khá thật nhưng sai S-01 (không có che khuất).
- Nhận xét nhãn: Box bus và person sát; vis 0.99/1.00, giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe cộ đang chạy trên làn bên cạnh; cho người khuất sau thân bus rồi bước ra qua nhiều frame.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, nền tường đá có đèn hắt. Thân cây che một phần đuôi bus; người đứng sát thân cây trước bánh sau. Có 1 xe đỏ đỗ xa phía phải. Gần S-01 hơn các ảnh khác nhưng người vẫn thấy hết.
- Nhận xét nhãn: Bus vis 0.93 (cây che), box vẫn tính cả phần bị che nên hơi rộng hơn phần nhìn thấy nhưng ổn. Car 129×39 px nhãn đúng, giữ. Person vis 1.00.
- Cần cải thiện kịch bản: Giữ ca này làm ca che khuất bởi cây; thêm frame người bị cây + bus che 50–70%.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đêm, quảng trường lát gạch, chậu hoa. Bus bị nghiêng, đuôi xe nhô lên (không nằm phẳng trên mặt đường), trông không thật. Người đứng trước bus. Phía phải sau bus có một xe đỏ lấp ló.
- Nhận xét nhãn: Box bus lớn (713×316) nhưng sát. Một xe gần như khuất hoàn toàn sau bus (vệt xanh dưới gầm) đã bị lọc khỏi JSON, đúng. Xe đỏ phía sau bên phải chưa có nhãn – cần xác định là car/bus và gán nếu ≥20×20 px.
- Cần cải thiện kịch bản: Snap bus xuống mặt đường (kiểm tra pitch/roll khi spawn); cho người xuất hiện từ khe giữa bus và xe đỏ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, nhà mái đỏ, hàng rào. Bus chắn ngang, người đứng giữa hai bánh, thấy toàn thân. Cảnh trống, không có xe khác.
- Nhận xét nhãn: Box sát, vis 0.99/1.00, giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ giao thông (thêm 3–5 xe chạy và đỗ); đổi mẫu người đi bộ.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, nhà cao tầng gạch đỏ, Tesla xanh đỗ bên trái. Bus chắn ngang, người đứng trước đầu xe. Có ánh đèn đỏ phản chiếu trên mặt đường ướt khá thật.
- Nhận xét nhãn: Car (vis 0.94), bus, person đều sát. Một xe bị bus che gần hết (vis rất thấp) đã lọc khỏi JSON, đúng.
- Cần cải thiện kịch bản: Ảnh có xe đỗ hợp lý; nên để bus đỗ cùng hàng với Tesla bên lề và cho người bước ra giữa hai xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Hầm/garage có cột bê tông, đèn huỳnh quang, sàn ướt phản chiếu mạnh. Đầu bus dí sát tường gạch men. Người đứng cạnh cột, trước bánh sau.
- Nhận xét nhãn: Bus và person sát. Một mảnh xe vis 0.03 cạnh chân người đã lọc khỏi JSON, đúng.
- Cần cải thiện kịch bản: Giữ bối cảnh hầm (đa dạng ánh sáng); cho bus đỗ song song tường và người bước ra từ sau cột.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm, dãy nhà trắng có máy lạnh. Bus đặt chéo, choán làn ngược chiều; người đi bộ trước xe, thấy toàn thân.
- Nhận xét nhãn: Box sát, vis 0.99/1.00, giữ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đặt bus song song làn đường; thêm biến thể góc camera (lệch 15–30°) thay vì luôn nhìn ngang thân xe.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm, khu dân cư có cây, đường cong. Đầu bus lấn lên bãi cỏ; người đứng chồng lên bánh sau. Ánh sáng tối hơn, đỡ lặp hơn các ảnh khác.
- Nhận xét nhãn: Person nằm trong box bus nhưng mask tách bạch, box sát. Vis 0.98/1.00, giữ.
- Cần cải thiện kịch bản: Cho bus đỗ đúng làn trên đoạn đường cong; thêm người khuất sau đuôi xe.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đêm, đèn đường, tường gạch, cây khô. Bus chắn ngang, người đứng trước gần cửa xe. Mặt đường mờ sương.
- Nhận xét nhãn: Box sát; person nhỏ hơn (38×115) nhưng vẫn rõ, giữ.
- Cần cải thiện kịch bản: Thêm mưa thực sự (hạt mưa, vũng nước) vì hiện chỉ thấy đường ướt, không thấy mưa rơi.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đêm, chung cư nhiều tầng, đường rộng. Bus rất gần camera (rộng 680 px). Người đứng chồng lên bánh sau, thấy toàn thân.
- Nhận xét nhãn: Box sát; person vis 1.00, giữ.
- Cần cải thiện kịch bản: Đa dạng khoảng cách bus–camera (5–30 m) thay vì luôn ở cự ly gần cố định.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, đèn pha hắt lên tường đá tạo vệt sáng lóa bên phải. Bus chắn ngang, người đứng trước đầu xe.
- Nhận xét nhãn: Bus và person sát. Hai mảnh xe sau bus (vis thấp) đã lọc khỏi JSON, đúng.
- Cần cải thiện kịch bản: Giữ ca lóa đèn; dời các xe đang bị bus che ra cho lộ một nửa để có ca car bị che vừa phải.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, tường đá, cột đèn. Bus chắn ngang, người đi bộ trước xe; xe đỏ đỗ ở mép phải, bị cắt bởi biên ảnh.
- Nhận xét nhãn: Car vis 0.97 nhưng bị biên khung cắt (box chạm x=960) – vẫn giữ, nên đánh dấu truncated. Bus, person sát.
- Cần cải thiện kịch bản: Thêm ca xe ra khỏi khung một phần có chủ đích; cho người bước ra từ giữa bus và xe đỏ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, tường đá, đường hẹp. Đầu bus gần chạm tường; người đứng ngay đầu xe, sát bánh trước.
- Nhận xét nhãn: Box sát; person vis 1.00, giữ.
- Cần cải thiện kịch bản: Đây gần đúng vị trí 'bước ra từ đầu xe' – nên ghi thêm 2–3 frame trước đó khi người còn khuất sau đầu xe.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm, khu nhà có vườn, ghế đá. Có 2 người: người lớn mặc đồng phục trước bánh sau và 1 phụ nữ đứng trên vỉa hè. Ảnh duy nhất có mẫu người khác hẳn.
- Nhận xét nhãn: Cả 2 person đều có nhãn, box sát, vis 1.00. Bus vis 0.98.
- Cần cải thiện kịch bản: Tăng đa dạng người đi bộ như ảnh này (nữ, trẻ em, người mang đồ); thêm người ở xa trên vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đêm, đường rộng, tường gạch. Bus chắn ngang, người đi trước đuôi xe. Cảnh trống, sương nhẹ.
- Nhận xét nhãn: Box sát; vis 0.98/1.00, giữ.
- Cần cải thiện kịch bản: Thêm xe khác và tình huống người băng qua trước mũi xe ego ở khoảng cách gần.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, mũi tên rẽ trên đường, hàng rào gỗ, cây. Bus chắn ngang, người đi bộ trước giữa thân xe.
- Nhận xét nhãn: Box sát; person 52×163, giữ.
- Cần cải thiện kịch bản: Nền cảnh giống các ảnh khác (bus ngang + 1 người) – đổi vị trí người ngẫu nhiên hơn, kể cả phía sau bus.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đêm, ngã tư có đèn tín hiệu đỏ, nhà gạch. Bus chắn ngang giữa ngã tư; người đứng trước thân xe.
- Nhận xét nhãn: Person box hẹp (27×126) nhưng đúng vì người quay nghiêng. Bus box sát, giữ cả hai.
- Cần cải thiện kịch bản: Tận dụng ngã tư: thêm xe dừng đèn đỏ và người qua đường ở vạch sang đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đêm, dưới cầu cạn, nhà phố cũ. Đầu bus cắm vào cột bê tông bên phải (xuyên mô hình), trông không thật. Người đứng trước bánh trước.
- Nhận xét nhãn: Box bus sát phần thấy; person sát, vis 1.00.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn để bus không đè lên cột; cho người đứng khuất sau cột rồi bước ra.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, đường rộng, cầu cạn phía sau. Xe con màu xanh đen đỗ sau người, bị bus che một phần. Người đứng trước đuôi bus.
- Nhận xét nhãn: Box car trong JSON [21,217,185,111] rộng hơn phần xe nhìn thấy (overlay chỉ đến khoảng x≈177), lấn sang sau người → cần siết lại theo phần visible. Car vis 0.58, giữ (che vừa phải). Một xe vis 0.00 sau bus đã lọc, đúng.
- Cần cải thiện kịch bản: Giữ ca nhiều lớp che (người – xe – bus); thêm frame xe bị che 30–50%.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Hầm chui, đèn tường, cột lớn bên trái che đuôi bus. Người đứng trước bánh trước. Ánh sáng vàng, tương phản cao.
- Nhận xét nhãn: Bus vis 0.86, box gồm cả phần sau cột – chấp nhận. Person sát, giữ.
- Cần cải thiện kịch bản: Cho người đứng sau cột (vis 30–60%) để có ca che khuất người thật sự.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ngày/chiều dưới mái che, nhà kho, vỉa hè có cây bụi. Bus chắn ngang, người đứng trước gần cửa xe. Ánh sáng sáng hơn hẳn các ảnh khác.
- Nhận xét nhãn: LỖI NHÃN: box bus trong JSON là [9,0,951,395] gần như phủ cả khung hình, trong khi overlay cho thấy bus chỉ khoảng x 160–840, y 50–330. Cần sửa lại box bus theo mask trước khi train. Person đúng.
- Cần cải thiện kịch bản: Thêm bước kiểm tra tự động: box phải khớp bounding của mask (IoU ≥ 0.9), loại box chiếm >80% ảnh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Garage ngầm, cột bê tông cắt đôi thân bus; đầu bus hơi nổi khỏi mặt sàn. Người đứng trong bóng cột, rất tối, gần như hòa vào nền.
- Nhận xét nhãn: Bus vis 0.66, box nối qua cột – giữ. Person vis 1.00 về hình học nhưng độ tương phản cực thấp; giữ làm ca khó, nhưng nên gắn cờ 'tối/khó thấy' để không làm nhiễu tập train sớm.
- Cần cải thiện kịch bản: Thêm đèn hoặc tăng exposure nhẹ để ca này khó nhưng vẫn nhận ra được; sửa độ cao spawn bus.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm rất tối, vòng xuyến, vạch kẻ đường cho người đi bộ. Người đứng sau vạch kẻ, trước đầu bus; xe đỏ lấp ló sau bus.
- Nhận xét nhãn: Car 57×36 px vis 0.46 – nhỏ và bị che hơn nửa, sát ngưỡng; có thể giữ nhưng nên lọc nếu ngưỡng vis là 0.5. Person 33×117 tối nhưng vẫn rõ. Một xe vis 0.00 đã lọc.
- Cần cải thiện kịch bản: Giữ ca vạch sang đường – đúng tinh thần S-01; cho người bước ra trên vạch từ phía sau bus.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đêm, dưới cầu cạn có đèn vàng, cột bê tông. Bus chắn ngang, người đi trước xe. Có 1 xe rất nhỏ ở xa bên trái.
- Nhận xét nhãn: Bus và person sát. Xe xa (vis 1.00) nhỏ dưới 20×20 px nên lọc khỏi JSON là đúng.
- Cần cải thiện kịch bản: Thêm xe ở khoảng cách trung bình (đủ lớn để gán) thay vì chỉ xe rất xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đêm rất tối, nửa sau bus cắm vào tường tòa nhà bên trái (xuyên mô hình). Người đứng ở mép tường, bị bóng tối che nhiều.
- Nhận xét nhãn: Có thêm 1 person [499,219,23,65] vis 0.00 (người đứng hoàn toàn sau bus) – trên ảnh không thấy gì, cần lọc khỏi tập train. Bus vis 0.80, person chính vis 1.00 nhưng rất tối.
- Cần cải thiện kịch bản: Đây chính là ca 'người sau bus' của S-01 nhưng chụp quá sớm: ghi thêm frame khi người đã ló ra 30–60%. Bỏ điểm spawn bus đè vào tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, chung cư, đường rộng. Người lớn đứng sát đầu bus và 1 người khác (áo kẻ) đứng xa trên vỉa hè bên phải.
- Nhận xét nhãn: Cả 2 person có nhãn, box sát; người xa 40×92 vẫn đủ lớn, giữ. Bus sát.
- Cần cải thiện kịch bản: Tốt về đa dạng; thêm trẻ em và người đi xe máy/xe đạp (lớp person khi đang lái).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm, cột đèn sát đầu bus, cây phía sau. Người đứng trước bánh sau.
- Nhận xét nhãn: Box sát; vis 0.98/1.00, giữ.
- Cần cải thiện kịch bản: Lặp lại bố cục chung – đổi điều kiện thời tiết (mưa nặng, sương dày) cho cùng cảnh.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, đèn pha chiếu loá tường đá bên phải, cột đèn bên trái. Bus chắn ngang, người đứng trước đầu xe.
- Nhận xét nhãn: Bus và person sát. Một xe bị bus che gần hết đã lọc, đúng.
- Cần cải thiện kịch bản: Cho chiếc xe đang bị che lộ ra một phần; thêm ca người bị loá đèn pha ngược sáng.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Người đi bộ luôn đứng sẵn trước bus, thấy toàn thân (person vis = 1.00 ở mọi nhãn còn giữ), nên lô gần như không có ca 'bước ra từ sau xe buýt' của S-01. (2) Bus luôn là cùng một minibus CARLA, đặt chắn ngang làn, nhìn ngang thân xe ở cự ly gần; nhiều ảnh spawn lỗi: xuyên cây/tường/cột (02, 20, 27), nghiêng hoặc nổi khỏi mặt đường (05, 24). (3) Thiếu đa dạng: gần như cùng một mẫu người lớn mặc đồ nâu (chỉ 16 và 28 có người khác), 0–1 xe khác, luôn là ban đêm với đường ướt + sương nhẹ.
- Tình huống còn thiếu: trẻ em; người bị bus/cột che 30–70%; chuỗi frame người ló ra dần; mưa rơi thật (không chỉ đường ướt), sương dày, ban ngày/hoàng hôn; giao thông đông có xe đang chạy; người lái xe máy/xe đạp; góc camera lệch thay vì luôn vuông góc thân bus. Về nhãn: cần sửa box bus ảnh 23 (gần bằng cả khung), siết box car ảnh 21, lọc person vis 0.00 ở ảnh 27, cân nhắc lọc car vis 0.46 ở ảnh 25.
- Đề xuất kịch bản cho lần chạy sau: đỗ bus dọc lề (song song làn) với kiểm tra va chạm và snap xuống mặt đường; spawn người phía sau bus (xa camera) và cho đi ra ở đầu/đuôi xe, ghi 5–10 frame/lượt để có đủ mức che 100% → 0%; trộn ≥30% trẻ em và ≥5 mẫu người lớn; xoay vòng thời tiết (ngày nắng, mưa nặng, sương dày, đêm) và khoảng cách bus 5–30 m; thêm 3–8 xe đang chạy/đỗ. Bổ sung QC tự động: box phải khớp mask (IoU ≥ 0.9), loại nhãn vis < 0.3–0.5 và vật < 20×20 px.
