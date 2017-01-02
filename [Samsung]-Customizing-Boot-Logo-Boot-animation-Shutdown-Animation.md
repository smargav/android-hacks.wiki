1. Boot animation can be customized replacing bootanimation.qmg file under /system/media/
* Boot animation loop in Samsung can be customized replacing bootanimationloop.qmg file under /system/media/
* Shutdown animation can be customized replacing bootanimation.qmg file under /system/media/

In order to customize Boot logo, which is also known as Manufacturer logo or Brand logo, follow the below steps:

### Changing boot logo Extract-Pull-Unpack-Modify-Push-Update:
1. dd if=/dev/block/platform/13540000.dwmmc0/by-name/PARAM of=/sdcard/stock.bin bs=4096
* adb pull /sdcard/stock.bin ~/...
* tar xf stock.bin
....Make changes and push the directory to the /sdcard/. 

* tar cf - `ls | sort -t.` > ../logo.bin [note: backticks are overridden by wiki]
* mount -o remount,rw /system
* dd if=/sdcard/logo.bin of=/dev/block/platform/13540000.dwmmc0/by-name/PARAM bs=4096

Boot logo for Samsung devices is located at: /dev/block/platform/13540000.dwmmc0/by-name/PARAM