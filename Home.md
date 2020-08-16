# Welcome to the NodeMCU-ESP8266-Web-Server wiki!

### This project documentation is a step-by-step guide that shows how to build a standalone ESP8266 Web Server that controls two outputs (two LEDs). This ESP8266 NodeMCU Web Server is mobile responsive and it can be accessed with any device with a browser in your local network.

This part shows you how to create a webserver to control two outputs using the Arduino IDE. You can use this method to create a different webserver to fulfill your needs.

## * Prepare the Arduino IDE
1. Download and [install the Arduino IDE](https://www.arduino.cc/en/Main/Software) on your operating system (some older versions won’t work).
2. Then, you need to install the ESP8266 add-on for the Arduino IDE. For that, go to **File > Preferences**.
3. Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into the **“Additional Board Manager URLs”** field as shown in the figure below. Then, click the **“OK”** button.
4. Go to **Tools > Board > Boards Manager**
5. Scroll down, select the ESP8266 board menu and install **“esp8266 by ESP8266 Community”**, as shown in the figure below.
6. Go to **Tools > Board** and choose your ESP8266 board. Then, re-open your Arduino IDE.

## * Code
Open the included code in this repository, _NodeMCU_ESP8266_Web_Server.ino_ in your Arduino IDE, but don’t upload it yet. You need to make some changes to make it work for you.
You need to modify the following two variables with your network credentials so that your ESP8266 can establish a connection with your router.
Replace _ssid_ and _password_ with your network credentials!

## * Uploading the Sketch
### Uploading the Sketch to the ESP-12E

If you’re using an ESP-12E NodeMCU Kit, uploading the sketch is very simple since it has a built-in programmer. Plug your board to your computer. Make sure you have the right board and COM port selected.

Then, click the Upload button in the Arduino IDE and wait a few seconds until you see the message “Done uploading.” in the bottom left corner.

* ## Schematics
To build the circuit for this tutorial you need the following electronic components:
**Parts required:**
* ESP8266 12-E – read Best ESP8266 Wi-Fi Development Boards
* 2x LEDs
* 2x Resistors (220 or 330 ohms should work just fine)
* Breadboard
* Jumper wires

Connect two LEDs to your ESP8266 as shown in the following schematic diagram – with one LED connected to `GPIO 4` (D2), and another to `GPIO 5` (D1).

## Testing the Web Server

Now, you can upload the code, and it will work straight away. Don’t forget to check if you have the right board and COM port selected, otherwise, you’ll get an error when trying to upload. Open the Serial Monitor at a baud rate of 115200.

### Finding the ESP IP Address
Press the ESP8266 RESET button, and it will output the ESP IP address on the Serial Monitor
Copy that IP address, because you need it to access the webserver.

## Accessing the Web Server
Open your browser, type the ESP IP address, and you’ll see the following page. This page is sent by the ESP8266 when you make a request on the ESP IP address.
If take a look at the serial monitor, you can see what’s going on in the background. The ESP receives an HTTP request from a new client – in this case, your browser.

You can also see other information about the HTTP request – these fields are called HTTP header fields, and they define the operating parameters of an HTTP transaction.

## Testing the Web Server
Let’s test the webserver. Click the button to turn `GPIO 5` ON. The ESP receives a request on the /5/on URL and turns LED 5 ON.
The LED state is also updated on the web page.
Test GPIO 4 button and check that it works in a similar way.

## How the Code Works

