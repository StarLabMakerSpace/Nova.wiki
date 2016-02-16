![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E6%97%B6%E9%92%9F.png)

NOVA的RTC模块，可以提供时、分、秒、年、月、日、星期。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/RTC.png)

可用端口：
C0、C1、S4、S5 

示例代码
以C1口为例Arduino IDE下的代码：
    /*
    Nova_RTC

    Serial port will print real time.

    Created 12 Jan 2016
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    RTC rtc = RTC(C1);// C0、C1、S4、S5 

    void setup() {
      Serial.begin(9600);
      rtc.fillByHMS(17, 40, 00); // 17:40:00
      rtc.fillByYMD(2016, 1, 12);// 2016.01.12
      rtc.fillByWeek(2); // Tuesday      

    }

    void loop() {

      printTime();
      delay(500);
    }

    void printTime()
    {
      Serial.print(rtc.getYear(), DEC);
      Serial.print("/");
      Serial.print(rtc.getMonth(), DEC);
      Serial.print("/");
      Serial.print(rtc.getDay(), DEC);
      Serial.print(" ");
      Serial.print(rtc.getHour(), DEC);
      Serial.print(":");
      Serial.print(rtc.getMinute(), DEC);
      Serial.print(":");
      Serial.print(rtc.getSecond(), DEC);
      
      Serial.print(" ");
      
      switch(rtc.getWeek())
      {
       case 1:Serial.println("Mon");
       break;
     
       case 2:Serial.println("Tues");
       break; 
       
       case 3:Serial.println("Wed");
       break;
       
       case 4:Serial.println("Thur");
       break;
       
       case 5:Serial.println("Fri");
       break;
       
       case 6:Serial.println("Sat");
       break;
       
       case 7:Serial.println("Sun");
       break;
      }	
    }
