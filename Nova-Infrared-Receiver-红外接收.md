![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E7%BA%A2%E5%A4%96%E6%8E%A5%E6%94%B6.png)
![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E7%BA%A2%E5%A4%96%E9%81%A5%E6%8E%A7%E5%99%A8.png)

NOVA的红外接收模块需要配套的NOVA红外遥控器一起使用。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E7%BA%A2%E5%A4%96%E6%8E%A5%E6%94%B6.png)

可用端口：
A0、A1、A2、A3、S0、S1、S2、S3 

示例代码
以A1口为例Arduino IDE下的代码：
     /*
    Nova_IRReceiveByte

    Serial port will print "Which Button Press",When the infrared remote control button pressed.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h> 

    IRSendRev IR;

    void setup()
    {
      IR.begin(A1);
      Serial.begin(9600);
    }
    void loop()
    {
        if(IR.available())
        {
            switch(IR.recv())
            {
                case IR_BUTTON_OK: Serial.println("Press Ok.");break;
                case IR_BUTTON_UP: Serial.println("Press Up.");break;
                case IR_BUTTON_DOWN: Serial.println("Press Down.");break;
                case IR_BUTTON_LEFT: Serial.println("Press Left.");break;
                case IR_BUTTON_RIGHT: Serial.println("Press Right.");break;
                case IR_BUTTON_SPARK: Serial.println("Press *.");break;
                case IR_BUTTON_POUND: Serial.println("Press #.");break;
                case IR_BUTTON_0: Serial.println("Press 0.");break;
                case IR_BUTTON_1: Serial.println("Press 1.");break;
                case IR_BUTTON_2: Serial.println("Press 2.");break;
                case IR_BUTTON_3: Serial.println("Press 3.");break;
                case IR_BUTTON_4: Serial.println("Press 4.");break;
                case IR_BUTTON_5: Serial.println("Press 5.");break;
                case IR_BUTTON_6: Serial.println("Press 6.");break;
                case IR_BUTTON_7: Serial.println("Press 7.");break;
                case IR_BUTTON_8: Serial.println("Press 8.");break;
                case IR_BUTTON_9: Serial.println("Press 9.");break;
                default:break;
            }
        }
    }
