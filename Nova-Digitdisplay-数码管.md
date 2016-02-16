![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E6%95%B0%E7%A0%81%E7%AE%A11.png)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E6%95%B0%E7%A0%81%E7%AE%A12.png)

NOVA的数码管模块分为计时和计数两种类型，可以用来显示时间和数字。配套的驱动程序，做了简化设计，方便用户快速上手。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E6%95%B0%E7%A0%81%E7%AE%A1.png)

可用端口：
C0、C1、S4、S5 

示例代码
以S5口为例Arduino IDE下的代码：
    /*
    Nova_DigitDisplay_DisplayNumber

    Use Many method to Display Number.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    DigitDisplay dis =DigitDisplay(S5);// C0、C1、S4、S5 

    void setup() {

    }

    void loop() {
      dis.displayABCDEF(String("a"), 1);//only Display a,b,c,d,e,f
      delay(500);
      
      dis.displayNum(1234);//Display 1234
      delay(500);

      //Display 4 in the first location，Display 3 in the second location...
      dis.displayNum(4, 3, 2, 1);
      delay(500);
      
      dis.displayBit(4,2);//Display 4 in the second location
      delay(500);
      
      dis.displayFloat(0.123);
      delay(500);
      
      dis.displayFloat(0.12);
      delay(500);
      
      dis.displayFloat(0.1);
      delay(500);

      dis.displayFloat(0);
      delay(500);

      dis.displayFloat(5);
      delay(500);

      dis.displayFloat(5.6);
      delay(500);

      dis.displayFloat(5.67);
      delay(500);

      dis.displayFloat(5.678);
      delay(500);

      dis.displayFloat(35.67);
      delay(500);

      dis.displayFloat(435.63);
      delay(500);

      dis.displayFloat(9435.6); // out of range,only display 9435
      delay(500);
     
      dis.displayFloat(19435.6); // out of range,only display 9435
      delay(500);
    }

     /*
    Nova_DigitDisplay_DisplayNumber

    Display Time.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    DigitDisplay dis = DigitDisplay(S5);// C0、C1、S4、S5 

    void setup() {

    }

    void loop() {
      dis.displayTime(13,23); // Display 13:23
    }
