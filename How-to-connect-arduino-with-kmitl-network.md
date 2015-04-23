[[Home|Home]]

# เชื่อมต่อ Arduino ภายในอินเตอร์เน็ตคณะ อย่างไร ?

## Problem ?
การเข้าถึง [IT KMITL MQTT Broker](http://gis.it.kmitl.ac.th) จาก Network ของคณะนั้น ต้องทำการ Authentication User ของคณะก่อนจึงจะสามารถเข้าถึงได้

แต่หน้า Login นั้นต้องเชื่อมต่อด้วย HTTPS แต่ Arduino ไม่มี Resource พอที่จะประมวลผล HTTPS จึงไม่สามารถทำการสร้าง POST เพื่อทำการ Login จากตัว Arduino ได้

## Solution
1. เปลี่ยน Mac Address Ethernet ของ Windows เป็น Address เดียวกับตั้งค่าไว้ใน Arduino 
    - เปิด "Network and Sharing Center" จาก Icon Internet หรือ Search ใน Start 
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/01.png)
    - Change Adapter Settings  
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/02.png)
    - คลิกขวา Network ที่เชื่อมต่อกับ Network คณะ 
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/03.png)
    - Configuration 
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/04.png)
    - Tab "Advance" -> Network Address  
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/05.png)
    - เปลี่ยน MAC Address ให้เหมือนกับที่ตั้งค่าใน Arduino

2. ทำการ Login Internet 
3. เปลี่ยน MAC กลับ (เลือก Not Present ในหน้าเปลี่ยน MAC)
4. ทดลอง Arduino เชื่อมต่อ Internet 


### Test Code
    
    #include <SPI.h>
    #include <Ethernet.h>
    
    byte mac[] = { 0xDE, 0xAD, 0xBE, 0xAA, 0xCC, 0xBB };
    char server[] = "www.google.com";    // name address for Google (using DNS)
    
    EthernetClient client;
    
    void setup() {
      Serial.begin(9600);
      while (!Serial) {
        ; // wait for serial port to connect. Needed for Leonardo only
      }
    
      if (Ethernet.begin(mac) == 0) {
        Serial.println("Failed to configure Ethernet using DHCP");
        for(;;);
      }
      // give the Ethernet shield a second to initialize:
      delay(1000);
      Serial.println("connecting...");
    
      // if you get a connection, report back via serial:
      if (client.connect(server, 80)) {
        Serial.println("connected");
        // Make a HTTP request:
        client.println("GET /search?q=arduino HTTP/1.1");
        client.println("Host: www.google.com");
        client.println("Connection: close");
        client.println();
      } 
      else {
        // kf you didn't get a connection to the server:
        Serial.println("connection failed");
      }
    }
    
    void loop()
    {
      // if there are incoming bytes available 
      // from the server, read them and print them:
      if (client.available()) {
        char c = client.read();
        Serial.print(c);
      }
    
      // if the server's disconnected, stop the client:
      if (!client.connected()) {
        Serial.println();
        Serial.println("disconnecting.");
        client.stop();
    
        // do nothing forevermore:
        while(true);
      }
    }

### ถ้าเชื่อมต่อได้ ผลลัพธ์จะได้รับในลักษณะเป็น Response จาก google.com
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/06.png)
### ถ้าเชื่อมต่ออินเตอร์เน็ตไม่ได้ ผลลัพธ์จะได้รับในลักษณะเป็น Response จาก portal.it.kmitl.ac.th
![](https://raw.githubusercontent.com/saranonuan/kmitl-mqtt-web-client/master/assets/wiki/07.png)