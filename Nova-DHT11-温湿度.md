![](https://github.com/StarLabMakerSpace/NovaWikiImages/blob/master/%E6%B8%A9%E6%B9%BF%E5%BA%A6.png)

NOVA温湿度模块采用的是DHT11传感器，可以用来同时测量温度和湿度，温度的测量范围为0-50℃，精度25℃±2℃；湿度的测量范围为20-90%RH，精度25℃±5%RH。

结构尺寸：

![](https://github.com/StarLabMakerSpace/NovaBoards/blob/master/Nova%E5%B0%BA%E5%AF%B8%E6%A0%87%E6%B3%A8%E5%9B%BE%E7%BA%B8/%E6%B8%A9%E6%B9%BF%E5%BA%A6.png)

可用端口：
A0、A1、A2、A3、S0、S1、S2、S3 

示例代码
以A0口为例Arduino IDE下的代码：
     /*
    Nova_DHTxx

    Serial port will print Humidity and Temperature.

    Created 15 Dec 2015
    By Blue

    https://github.com/StarLabMakerSpace/Nova/wiki
    */

    #include <Nova.h>

    DHT dht = DHT(A0); // A0、A1、A2、A3、S0、S1、S2、S3 

    void setup() {
    Serial.begin(9600);
    Serial.println("DHTxx test!");
    }

    void loop() {
        float h = dht.readHumidity(); //get Humidity 
        float t = dht.readTemperature(); //get Temperature
        if (isnan(t) || isnan(h))
        {
            Serial.println("Failed to read from DHT");
        }
        else
        {
            Serial.print("Humidity: ");
            Serial.print(h);
            Serial.print(" %\t");
            Serial.print("Temperature: ");
            Serial.print(t);
            Serial.println(" *C");
        }
    }
