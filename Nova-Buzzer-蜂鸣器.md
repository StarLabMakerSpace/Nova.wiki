![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E8%9C%82%E9%B8%A3%E5%99%A8.png)

NOVA的蜂鸣器模块，为无源蜂鸣器，根据输入的频率不同，产生不同的声音。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E8%9C%82%E9%B8%A3%E5%99%A8.png)

可用端口：
A0、A1、A2、A3、S0、S1、S2、S3 

示例代码
以S0口为例Arduino IDE下的代码：
    /*
    Nova_Buzzer

    Buzzer will play do re mi fa so la si.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    Buzzer myBuzzer = Buzzer(S0);

    int Tune[8]={0,294,330,350,393,441,495,556}; // do re mi fa so la si
  
    void setup() {
    }

    void loop() {

     myBuzzer.tone(Tune[1],1000);//do, delay 1000ms
     myBuzzer.tone(Tune[2],1000);//re, delay 1000ms
     myBuzzer.tone(Tune[3],1000);//mi, delay 1000ms
     myBuzzer.tone(Tune[4],1000);//fa, delay 1000ms
     myBuzzer.tone(Tune[5],1000);//so, delay 1000ms
     myBuzzer.tone(Tune[6],1000);//la, delay 1000ms
     myBuzzer.tone(Tune[7],1000);//si, delay 1000ms
    }
