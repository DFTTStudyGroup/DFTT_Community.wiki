Spirit的音频输出分为Main输出和Monitor输出。Main输出是一路双通道AES，输出接口通过110Ω转75Ω阻抗转换器转为75Ω同轴电缆传输。Monitor是两路独立的模拟平衡XLR输出，直接通过XLR线缆传输。

<img src="https://github.com/user-attachments/assets/9ca284f8-2e15-4c68-867a-8727ac5d57d1" width="25%">

线路从Spirit直接连接到机房中控室，75Ω接入数字音频BNC跳线架，模拟XLR接入右侧XLR跳线架，如图所示。

<img src="https://github.com/user-attachments/assets/5e23fdae-68f0-4bcf-aeda-26c90ff9ab43" width="45%">

<img src="https://github.com/user-attachments/assets/5a0b0076-2af9-4ae8-83fe-43948bbfd04d" width="45%">

如果只是需要监听，可以直接把Monitor Out接到任意房间的XLR跳线架，或中控室的监听音箱。响度由Spirit的Analog Audio Out控制。

<img src="https://github.com/user-attachments/assets/eb004209-1105-41a6-85ad-0a166c2c7c24" width="30%">

如果需要录制，建议使用AES加嵌到SDI，避免多次ADDA导致的失真。加嵌方式是将跳线架上的BNC跳至对应房间，在对应房间使用75Ω转110Ω阻抗转换器反向转换，再通过XLR转6.35大三芯线缆连接至BMD加嵌器。

也可以通过最左侧机架上部的P5500录机加嵌，如图跳线即可。

<img src="https://github.com/user-attachments/assets/bc383d5f-2411-4e07-8e4b-3cc68f491ff3" width="30%">

---

注：Debug时可以将Spirit的Source设为千周，确认是链路问题还是Spirit的光学还音问题。相关设置在Spirit说明书第260页。