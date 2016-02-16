![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E5%85%89%E6%95%8F.png)

模拟量输出，光线越强AD采样值越大，反之越小。


结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E5%85%89%E6%95%8F.png)

可用端口：
A0、A1、A2、A3

示例代码
以S0口为例Arduino IDE下的代码：
    /*
    Nova_Light

    Serial port will print "Light value".

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    Light light = Light(A0); // A0、A1、A2、A3

    void setup() {
    Serial.begin(9600);
    }

    void loop() {
      Serial.print("Current Light = ");
      Serial.println(light.read());
      delay(500);
    }
