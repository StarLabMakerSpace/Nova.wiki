![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E5%B7%A1%E7%BA%BF2.png)
NOVA的巡线模块，有左右两个红外传感器，可以实现不同灰度的识别。我们以黑白为例，调节电位器到合适的位置。对着白色，输出高电平，指示灯亮；对着黑色，输出低电平，指示灯灭。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E5%B7%A1%E7%BA%BF.png)

可用端口：
C0、C1、S4、S5 

示例代码
以S4口为例Arduino IDE下的代码：
     /*
    Nova_LineFinder

    Serial port will print the line state.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */


    #include <Nova.h>

    LineFinder line = LineFinder(S4); // C0、C1、S4、S5 

    void setup() {
    Serial.begin(9600);
    }

    void loop() {  

      int state = 0;
      
      state = line.read();

      if (state == 0)
      {
        Serial.println("L and R are both inside of black line");
      }
      else if (state == 1)
      {
        Serial.println("L is inside of black line and R is outside of black line");
      }
      else if (state == 2)
      {
        Serial.println("L is outside of black line and R is inside of black line");
      }
      else if (state == 3)
      {
        Serial.println("L is outside of black line and R is outside of black line");
      }
    }
