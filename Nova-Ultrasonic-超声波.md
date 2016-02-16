![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E8%B6%85%E5%A3%B0%E6%B3%A2.png)

NOVA超声波模块有效探测距离范围为3-200cm，模拟量输出。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E8%B6%85%E5%A3%B0%E6%B3%A2.png)

可用端口：
A0、A1、A2、A3

示例代码
以A0口为例Arduino IDE下的代码：
        /*
        Nova_Button

	Serial port will print distance.

	Created 15 Dec 2015
	By Blue

	https://github.com/StarLabMakerSpace/Nova/wiki
	*/

	#include <Nova.h>

	Ultrasonic myUltrasonic = Ultrasonic(A0);// A0,A1,A2,A3

	void setup() {
	Serial.begin(9600);
	}

	void loop() {
	Serial.println(myUltrasonic.distance());//get distance
	delay(1000);
	}
