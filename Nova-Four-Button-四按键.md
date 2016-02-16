![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E5%9B%9B%E6%8C%89%E9%94%AE.png)

NOVA的四按键模块，是通过AD采样实现的 ，所以只能接在模拟口。每个按键对应一个AD采样值，从而实现不同按键的判别。
结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E5%9B%9B%E6%8C%89%E9%94%AE%E7%BB%93%E6%9E%84.png)

可用端口：
A0、A1、A2、A3

示例代码
以A0口为例Arduino IDE下的代码：
    /*
    Nova_4Button

    Serial port will print button is pressed

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    FourButton button = FourButton(A0); // A0、A1、A2、A3

    void setup() {
    Serial.begin(9600);
    }

    void loop() {
    if(button.buttonAState()==true)
    {
        Serial.println("A Button is pressed");
    }
    if(button.buttonBState()==true)
    {
        Serial.println("B Button is pressed");
    }
    if(button.buttonCState()==true)
    {
       Serial.println("C Button is pressed");
    }
    if(button.buttonDState()==true)
    {
      Serial.println("D Button is pressed");
    }
    }
