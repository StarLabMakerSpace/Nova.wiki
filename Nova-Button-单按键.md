
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E5%8D%95%E6%8C%89%E9%94%AE.png)

Nova的单按键模块，可提供一个高低电平，按键没有按下时是高电平，按下时为低电平，从而控制其他的外设等
结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E5%8D%95%E6%8C%89%E9%94%AE.png)

可用端口：
A0、A1、A2、A3、S0、S1、S2、S3 

示例代码
以S0口为例Arduino IDE下的代码：
    /*
    Nova_Button

    Serial port will print "Button Press",When the button pressed.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    Button button = Button(S0); // A0、A1、A2、A3、S0、S1、S2、S3 

    void setup() {
        Serial.begin(9600);
    }

    void loop() {

     if(button.state() == true)
     {
        Serial.println("Button Pressed");
     }
    }

