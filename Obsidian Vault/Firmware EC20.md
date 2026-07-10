[RM520NGLAP-M20-SS Linux下的驱动和固件升级方法 - 功能分类 / 升级与调试 - 移远支持社区](https://forumschinese.quectel.com/t/topic/3580/10)

QFirehose_Linux_and_Android_V1.4.21 已经发送。

Ubuntu laptop T460 (cắm cổng usb bên hông cạnh phải) lệnh:
```
cd /QFirehose_Linux_Android_V1.4/QFirehose_Linux_Android_V1.4.17$

```
Nạp
```
sudo ./QFirehose -f ./firmware -u /dev/bus/usb/001/004

```
`./QFirehose -p /dev/mhi_BHI -f xxx-firmware/`

https://www.openvoxtech.com/pub/firmwares/Wireless_Gateway/module-firmware/EC20/
[How to upgrade module thru Linux QFirehose - Technical Video Demo / General Tool - Quectel Forums](https://forums.quectel.com/t/how-to-upgrade-module-thru-linux-qfirehose/15556/13?u=majid_alzahrani)

https://edatec.cn/docs/errata/er1-update-4g-firmware/#_2-usage-guide

https://docs.eseye.com/Content/Quectel/UpgradingFirmware.htm

flash bằng windows: https://forums.quectel.com/t/ec20ce-fag-firmware/15733/11
![[Pasted image 20250918102418.png]]


ec25: https://drive.google.com/drive/folders/1v_i9eeNiyD-WPBdugkdqs7roolLZojd6