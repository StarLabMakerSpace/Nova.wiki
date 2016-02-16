![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E9%99%90%E4%BD%8D%E5%BC%80%E5%85%B3.png)

NOVA的震动模块，有震动时为低电平，绿色LED状态指示灯亮；没震动时为高电平，绿色LED状态指示灯灭。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E9%99%90%E4%BD%8D.png)

可用端口：
A0、A1、A2、A3、S0、S1、S2、S3 

示例代码
以S0口为例Arduino IDE下的代码：
    /*
    Nova_TiltSwitch

    Serial port will print "Hello",When the Tilt Switch Trigger.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    TiltSwitch tilt = TiltSwitch(S0); // A0、A1、A2、A3、S0、S1、S2、S3 

    void setup() {
     Serial.begin(9600);
    }

    void loop() {
  
      if(tilt.state() == true)
      {
        Serial.println("Hello");
      }
    }

