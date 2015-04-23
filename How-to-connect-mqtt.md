[[Home|Home]]
# Code ตัวอย่าง การต่อ Arduino กับ MQTT Broker

    #include <SPI.h>
    #include <Ethernet.h>
    #include <PubSubClient.h>
    
    byte mac[] = { 0xDE, 0xAD, 0xBE, 0xAA, 0xCC, 0xBB };
    char MQTT_SERVER[] = "gis.it.kmitl.ac.th";
    char payload[100];
    int count = 1;
    boolean eth_connected = false;
    boolean mqtt_connected = false;
    
    EthernetClient eth_client;
    PubSubClient pubsub_client(MQTT_SERVER, 1883, 0, eth_client);
    
    void setup() {
      Serial.begin(9600);
      while (!Serial) {
      }
    
      // start the Ethernet connection:
      while(eth_connected != true){
        Serial.print("Get DHCP ...");
        int eth_connect_result = Ethernet.begin(mac);
        Serial.println(eth_connect_result);
        
        if (eth_connect_result == 0) {
          Serial.println("Failed to configure Ethernet using DHCP");
        }else{
          eth_connected = true;
          delay(1000); //Delay for ethernet shield to initiate
          Serial.print("Success, IP : ");
          Serial.println(Ethernet.localIP());
        }
      }
      
      while(mqtt_connected != true){
        // ** NOTE ** 
        // Sometime when arduino restart, old connection is not disconnected
        // Must try connect again, until success.
        Serial.print("Connect Broker ...");
        int mqtt_connect_result = pubsub_client.connect("CLIENT-ID-IAMOAT-ARDUINO");
        if(mqtt_connect_result == 0){
          Serial.println("Cant connect with mqtt");
        } else {
          delay(1000); //Delay for mqtt to initiate
          Serial.println("Success connect mqtt broker");
          mqtt_connected = true;
        }
      }
    
    }
    
    void loop()
    {
      String message = "Value From [CLIENT-ID-IAMOAT-ARDUINO] : " + String(count);
      Serial.println(message);
      message.toCharArray(payload, message.length() + 1);
      pubsub_client.publish("TEST-TOPIC", payload);
      count += 1;
      delay(1000);
    }
    
