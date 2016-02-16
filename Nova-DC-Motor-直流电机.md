![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E7%9B%B4%E6%B5%81%E7%94%B5%E6%9C%BA.png)

NOVA的电机模块，每个驱动模块最多可以实现两路电机的同方向控制，支持高低电平控制、PWM调速控制，板载芯片的最大驱动能力为2A，板上有方向指示灯。电机的供电电压，可以通过主板上的开关实现5V/外接电源电压的切换，拨到VB为5V，VE为外接电源电压。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E7%9B%B4%E6%B5%81%E7%94%B5%E6%9C%BA.png)

可用端口：
M0、M1

示例代码
以M0口为例Arduino IDE下的代码：

    /*
    Nova_Motor

    Turn the motor run

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    Motor MA = Motor(M0); // M0,M1

    void setup() {

    }

    void loop() {
      MA.run(90); // speed = (-100,100) 
      delay(1000);
      
      MA.run(-90);
      delay(1000);
      
      MA.stop(); // or MA.run(0);
      delay(1000);
    }