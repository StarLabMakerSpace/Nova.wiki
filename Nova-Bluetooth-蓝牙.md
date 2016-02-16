![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E8%93%9D%E7%89%99.png)

NOVA的蓝牙模块通过串口收发数据的，属于蓝牙从模块。可以同各种带蓝牙功能的电脑、蓝牙主机、手机、PDA、PSP等智能终端配对。
模块默认波特率9600，8个数据位，一个停止位，无校验位。
蓝牙配对密码为：1234

蓝牙APP设置说明：

![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/1.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/2.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/3.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/4.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/5.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/6.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/7.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/8%E9%95%BF%E5%AE%89%E8%8F%9C%E5%8D%95%E9%94%AE.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/9.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/10.jpg)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/App/11.jpg)

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E8%93%9D%E7%89%99.png)

可用端口：
C0

示例代码
以C0口为例Arduino IDE下的代码：
    /*
    Nova_Bluetooth

    Use Bluetooth to connect Android App.

    Created 20 Jan 2016
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include "Nova.h"

    BlueTooth myBlueTooth(C0);
    DigitDisplay dis =DigitDisplay(S5);// C0、C1、S4、S5 

    void setup()
    {
      myBlueTooth.begin(9600);
    }

    void loop(){
      switch(myBlueTooth.readAppKey())
      {
       case SS:
       dis.displayFloat(1);
       break; 
       
       case UL:
       dis.displayFloat(2);
       break; 
       
       case US:
       dis.displayFloat(3);
       break; 
       
       case UR:
       dis.displayFloat(4);
       break; 
       
       case LS:
       dis.displayFloat(5);
       break; 
       
       case RS:
       dis.displayFloat(6);
       break; 
       
       case DL:
       dis.displayFloat(7);
       break; 
       
       case DS:
       dis.displayFloat(8);
       break; 
       
       case DR:
       dis.displayFloat(9);
       break; 
       
       case AA:
       dis.displayABCDEF(String("a"), 1);//only Display a,b,c,d,e,f
       break; 
       
       case BB:
       dis.displayABCDEF(String("b"), 1);//only Display a,b,c,d,e,f
       break; 
       
       case CC:
       dis.displayABCDEF(String("c"), 1);//only Display a,b,c,d,e,f
       break; 
       
       case DD:
       dis.displayABCDEF(String("d"), 1);//only Display a,b,c,d,e,f
       break; 
       
       case ON:
       dis.displayFloat(10);
       break; 
       
       case OFF:
       dis.displayFloat(11);
       break; 
      }
    }
