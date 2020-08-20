# Welcome to the NodeMCU-ESP8266-Web-Server-IoT wiki!

>### This project documentation shows how to build a standalone NodeMCU ESP8266 Web Server that controls two outputs (two LEDs). It is mobile responsive and it can be accessed with any device with a browser in your local network.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/1.Project%20Image.jpg)

* ## Arduino IDE Setup for NodeMCU ESP8266 Wi-Fi Board
**1.** Download and [install the Arduino IDE](https://www.arduino.cc/en/Main/Software) on your operating system (some older versions won’t work).
**2.** Install the ESP8266 add-on for the Arduino IDE. Go to **File > Preferences**.
**3.** Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into the **“Additional Board Manager URLs”** field as shown in the figure below. Then, click the **“OK”** button.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/2.esp8266-arduino-ide-preferences.png)

**4.** Go to **Tools > Board > Boards Manager**

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/3.Arduino-IDE-boards-manager.png)

**5.** Scroll down, select the ESP8266 Board menu and Install **“esp8266 by ESP8266 Community”**, as shown in the figure below.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/4.installing-esp-board.png)

**6.** Go to **Tools > Board** and choose your ESP8266 board. Then, re-open your Arduino IDE.

***

## Code
Copy the following code to your Arduino IDE, but don’t upload it yet. You need to make some changes to make it work for you.

```C++
/*********
"NodeMCU ESP8266 Web Server" by Pranav Khatale (Created on 16 August 2020) 
*********/

// Load Wi-Fi library
#include <ESP8266WiFi.h>

// Replace with your network credentials
const char* ssid     = "REPLACE_WITH_YOUR_SSID";
const char* password = "REPLACE_WITH_YOUR_PASSWORD";

// Set web server port number to 80
WiFiServer server(80);

// Variable to store the HTTP request
String header;

// Auxiliar variables to store the current output state
String output5State = "off";
String output4State = "off";

// Assign output variables to GPIO pins
const int output5 = 5;
const int output4 = 4;

// Current time
unsigned long currentTime = millis();
// Previous time
unsigned long previousTime = 0; 
// Define timeout time in milliseconds (example: 2000ms = 2s)
const long timeoutTime = 2000;

void setup() {
  Serial.begin(115200);
  // Initialize the output variables as outputs
  pinMode(output5, OUTPUT);
  pinMode(output4, OUTPUT);
  // Set outputs to LOW
  digitalWrite(output5, LOW);
  digitalWrite(output4, LOW);

  // Connect to Wi-Fi network with SSID and password
  Serial.print("Connecting to ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // Print local IP address and start web server
  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
  server.begin();
}

void loop(){
  WiFiClient client = server.available();   // Listen for incoming clients

  if (client) {                             // If a new client connects,
    Serial.println("New Client.");          // print a message out in the serial port
    String currentLine = "";                // make a String to hold incoming data from the client
    currentTime = millis();
    previousTime = currentTime;
    while (client.connected() && currentTime - previousTime <= timeoutTime) { // loop while the client's connected
      currentTime = millis();         
      if (client.available()) {             // if there's bytes to read from the client,
        char c = client.read();             // read a byte, then
        Serial.write(c);                    // print it out the serial monitor
        header += c;
        if (c == '\n') {                    // if the byte is a newline character
          // if the current line is blank, you got two newline characters in a row.
          // that's the end of the client HTTP request, so send a response:
          if (currentLine.length() == 0) {
            // HTTP headers always start with a response code (e.g. HTTP/1.1 200 OK)
            // and a content-type so the client knows what's coming, then a blank line:
            client.println("HTTP/1.1 200 OK");
            client.println("Content-type:text/html");
            client.println("Connection: close");
            client.println();
            
            // turns the GPIOs on and off
            if (header.indexOf("GET /5/on") >= 0) {
              Serial.println("GPIO 5 on");
              output5State = "on";
              digitalWrite(output5, HIGH);
            } else if (header.indexOf("GET /5/off") >= 0) {
              Serial.println("GPIO 5 off");
              output5State = "off";
              digitalWrite(output5, LOW);
            } else if (header.indexOf("GET /4/on") >= 0) {
              Serial.println("GPIO 4 on");
              output4State = "on";
              digitalWrite(output4, HIGH);
            } else if (header.indexOf("GET /4/off") >= 0) {
              Serial.println("GPIO 4 off");
              output4State = "off";
              digitalWrite(output4, LOW);
            }
            
            // Display the HTML web page
            client.println("<!DOCTYPE html><html>");
            client.println("<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
            client.println("<link rel=\"icon\" href=\"data:,\">");
            // CSS to style the on/off buttons 
            // Feel free to change the background-color and font-size attributes to fit your preferences
            client.println("<style>html { font-family: Helvetica; display: inline-block; margin: 0px auto; text-align: center;}");
            client.println(".button { background-color: #195B6A; border: none; color: white; padding: 16px 40px;");
            client.println("text-decoration: none; font-size: 30px; margin: 2px; cursor: pointer;}");
            client.println(".button2 {background-color: #77878A;}</style></head>");
            
            // Web Page Heading
            client.println("<body><h1>ESP8266 Web Server</h1>");
            
            // Display current state, and ON/OFF buttons for GPIO 5  
            client.println("<p>GPIO 5 - State " + output5State + "</p>");
            // If the output5State is off, it displays the ON button       
            if (output5State=="off") {
              client.println("<p><a href=\"/5/on\"><button class=\"button\">ON</button></a></p>");
            } else {
              client.println("<p><a href=\"/5/off\"><button class=\"button button2\">OFF</button></a></p>");
            } 
               
            // Display current state, and ON/OFF buttons for GPIO 4  
            client.println("<p>GPIO 4 - State " + output4State + "</p>");
            // If the output4State is off, it displays the ON button       
            if (output4State=="off") {
              client.println("<p><a href=\"/4/on\"><button class=\"button\">ON</button></a></p>");
            } else {
              client.println("<p><a href=\"/4/off\"><button class=\"button button2\">OFF</button></a></p>");
            }
            client.println("</body></html>");
            
            // The HTTP response ends with another blank line
            client.println();
            // Break out of the while loop
            break;
          } else { // if you got a newline, then clear currentLine
            currentLine = "";
          }
        } else if (c != '\r') {  // if you got anything else but a carriage return character,
          currentLine += c;      // add it to the end of the currentLine
        }
      }
    }
    // Clear the header variable
    header = "";
    // Close the connection
    client.stop();
    Serial.println("Client disconnected.");
    Serial.println("");
  }
}
```

You need to modify the following two variables with your network credentials so that your ESP8266 can establish a connection with your router.

```C++
// Replace with your network credentials
const char* ssid = "";
const char* password = "";
```

* ## Uploading the Sketch
### Uploading the Sketch to the ESP-12E

If you’re using a NodeMCU ESP8266-12E NodeMCU Kit, uploading the sketch is very simple since it has a built-in programmer. Plug your board to your computer. Make sure you have the right board and COM port selected.

Then, click the Upload button in the Arduino IDE and wait a few seconds until you see the message “Done uploading.” in the bottom left corner.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/5.Adding%20SSID%20and%20Password.jpg)
***

## Schematics

To build the circuit for this tutorial you need the following electronic components:
**Parts required:**
* NodeMCU ESP8266 12-E
* 2x LEDs
* 2x Resistors (220 or 330 ohms should work just fine)
* Breadboard
* Few Jumper wires
* USB Cable to connect NodeMCU ESP8266 with computer

***

Connect two LEDs to your NodeMCU ESP8266 Board as shown in the following schematic diagram – with one LED connected to `GPIO 4` (D2), and another to `GPIO 5` (D1).

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/6.esp8266-web-server-schematics_bb.png)
![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server-IoT/blob/master/Images%20included%20in%20read.md/12.schematic.jpg)

## Testing the NodeMCU ESP8266 Web Server

Upload the code. Don’t forget to check if you have the right board and COM port selected. Open the Serial Monitor at a baud rate of 115200.

### Finding the NodeMCU ESP8266 IP Address
Press the ESP8266 **RESET** button, and it will output the NodeMCU ESP8266 **IP address** on the Serial Monitor.
Copy that IP address, because you need it to access the webserver.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/7.esp8266-ip-address.png)

## Accessing the Web Server
Open browser, type the NodeMCU ESP8266 IP address in URL, and you’ll see the web page. This page is sent by the ESP8266 when we a request on the NodeMCU ESP8266 IP address.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/8.Accessing%20the%20Webserver.png)

If take a look at the serial monitor, we can see what’s going on in the background. The NodeMCU ESP8266 receives an HTTP request from a new client – in this case, in the browser.

We can also see other information about the HTTP request – these fields are called HTTP header fields, and they define the operating parameters of an HTTP transaction.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/9.Finding%20IP%20address%20on%20Serial%20Monitor.jpg)


## Testing the Web Server
Let’s test the webserver. Click the button to turn `GPIO 5` ON. The ESP receives a request on the /5/on URL and turns LED 5 ON.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/10.%20Testing%20Webserver.jpg)

The LED state is also updated on the web page.

![](https://github.com/pranavkhatale/NodeMCU-ESP8266-Web-Server/blob/master/Images%20included%20in%20read.md/11.Testing%20the%20Webserver.jpg)

Test the `GPIO 4` button and check that it works in a similar way.
Instead of controlling two LEDs, you can control a relay to control practically any electronics/electrical appliances.