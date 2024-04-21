This wiki have a set of full practical examples of CEAZa Node V1.2 shows you it's capabilities and how to program and use every subsystem of the product.
You will need some materials, software and devices listed below to follow this tutorial.

* CEAZA NODE V1.2 device.
* DC power supply between 7V to 28V and at least 500mA current capacity.
* USB Type C cable.
* Laptop with Arduino IDE software and internet Access. You can download from [here](https://www.arduino.cc/en/software).
* CH340C USB to serial port Windows driver . You can download from [here](https://www.wch-ic.com/downloads/CH341SER_ZIP.html).
* 3mm flathead screwdriver.


# Prepare your laptop 
CEAZAnode its built in ESP32 microcontroller, so you must instal drivers for ESP32 on your Arduino IDE. More details [here](https://github.com/adgallardoa/ESP32_Workshop/wiki/Preparing-Arduino-for-ESP32).

Before start programming its necesary install below external libraries:
* `Winbond W25N` by Cameron Houston modified. You can download source code from [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/tree/main/DOCUMENTS/Winbond_W25N) and save it on project's folder.
* `LoRa` by [sandeepmistry](https://github.com/sandeepmistry)

If the installed windbond library doesn't work, you can download an improved version [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/tree/main/DOCUMENTS/Winbond_W25N)


# Wiring
Most of examples of this workshop doesn't require more external components than the power wires (+ and -) at power input and the USB cable to connect with the computer.

![image](https://github.com/adgallardoa/CeazaNode1.2_Examples/assets/11098370/2f6e5058-8c20-464d-8aa3-f77a50e1b61d)


[here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/DOCUMENTS/IoT_Datalogger_V1.2_Pinout.pdf) you can download the entire pinout documment. 



# 1. LED - Buzzer
The most basic programs you can run on your device!
you can find the latst version of ths code [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/EXAMPLES/LED-BUZZER/LED-BUZZER.ino).

```
/*
 * LED and BUZZER TEST
 * 
 * This code shows how to use the built in 3 KHz buzer.
 * HW Version: 1.2
 * microcontroller: ESP32-WROOM-32E or "ESP32 Dev Module"
 * 
 * You can use and modify this code under your own responsibility.
 * 
 * created 1 apr. 2024
 * by Adrian Gallardo / Cristian Orrego
 * CEAZA
 * 
 */




//============================================================================================================
// Program Functions.
//*********************************************************

 // used MCU pin names
const int BUZZER_EN_PIN = 32;
const int STATUS_LED_PIN  = 0;


// This function drive the embedded LED at high efficiency way
void setLed(bool ledSatuts){
  if(ledSatuts){
    pinMode(STATUS_LED_PIN,OUTPUT);
    digitalWrite(STATUS_LED_PIN,LOW);
  }else{
    pinMode(STATUS_LED_PIN,INPUT_PULLUP);
  }
}

// This function controls an LED train pulse
void pulseLed(int pulseQty, int pulseTrainTime_ms){
  bool statusLED = false;
  for(int i = 0; i < (pulseQty * 2); i++){
    statusLED = !statusLED;
    setLed(statusLED);   
    delay(pulseTrainTime_ms);
  }
  setLed(false);
}


// This function drive the embedded buzzer
void buzzerBeep(int beepQty, int pulseTrainTime_ms){
  pinMode(BUZZER_EN_PIN,OUTPUT);
  for(int i = 0; i < (beepQty * 2); i++){
    digitalWrite(BUZZER_EN_PIN, !digitalRead(BUZZER_EN_PIN));
    delay(pulseTrainTime_ms);
  }
  digitalWrite(BUZZER_EN_PIN, LOW);
}


//============================================================================================================




//*********************************************************
// This code runs one time at begining of program.
//*********************************************************
void setup() {
  delay(100);   // to avoid boot problems with ESP32

  buzzerBeep(2,100);
}


//*********************************************************
// This code runs repeatedily.
//*********************************************************
void loop() {
  pulseLed(2,100);
  
  delay(500);
}
```



# 2. Vin - PCB Temperature
This sketch shows you the capability of device to measure its input voltage and the PCB temperature.
You can find te latest version of the code [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/EXAMPLES/VIN_TEMP_MONITOR/VIN_TEMP_MONITOR.ino).

```
/*
 * VIN / TPCB MONITOR TEST
 * 
 * This code shows how to read input voltage and PCB temperature.
 * HW Version: 1.2
 * microcontroller: ESP32-WROOM-32E or "ESP32 Dev Module"
 * 
 * You can use and modify this code under your own responsibility.
 * 
 * created 01 Apr. 2024
 * by Adrian Gallardo / Cristian Orrego
 * CEAZA
 * 
 */

//=====================================================================================================================================

// used MCU pin names
const int V_MONITOR_PIN   = 34;
const int BUZZER_EN_PIN   = 32;
const int STATUS_LED_PIN  = 0;
const int V_SPI_EN_PIN    = 13;
const int TERMISTOR_PIN   = 35;

// This function drive the embedded LED at high efficiency way
void setLed(bool ledSatuts){
  if(ledSatuts){
    pinMode(STATUS_LED_PIN,OUTPUT);
    digitalWrite(STATUS_LED_PIN,LOW);
  }else{
    pinMode(STATUS_LED_PIN,INPUT_PULLUP);
  }
}

// This function controls an LED train pulse
void pulseLed(int pulseQty, int pulseTrainTime_ms){
  bool statusLED = false;
  for(int i = 0; i < (pulseQty * 2); i++){
    statusLED = !statusLED;
    setLed(statusLED);   
    delay(pulseTrainTime_ms);
  }
  setLed(false);
}

// This function drive the embedded buzzer
void buzzerBeep(int beepQty, int pulseTrainTime_ms){
  pinMode(BUZZER_EN_PIN,OUTPUT);
  for(int i = 0; i < (beepQty * 2); i++){
    digitalWrite(BUZZER_EN_PIN, !digitalRead(BUZZER_EN_PIN));
    delay(pulseTrainTime_ms);
  }
  digitalWrite(BUZZER_EN_PIN, LOW);
}

// this function calculate vin in Volts from ADC values on V_MONITOR_PIN
float getVin(void){
  // Monitor calibration parameters definition
  // Calibration funtion: Vin = 1/VmonitorDiv * ADC + VmonitorOffSet
  const float VmonitorDiv     = 151.5;    // set to 1 for calibration
  const float VmonitorOffSet  = 1.4;      // set to 0 for calibration
  int adcRead = analogRead(V_MONITOR_PIN);
  float vin = float(adcRead)/VmonitorDiv + VmonitorOffSet;
  return vin;
}

// This function reads and calculate the pcb temperature.
float getPcbTemp(void){
  pinMode(V_SPI_EN_PIN,OUTPUT);
  digitalWrite(V_SPI_EN_PIN, LOW);
  delay(500);

  const float rAux  = 10000;
  const float vcc   = 3.3;
  const float beta  = 3380;
  const float T0    = 298;
  const float R0    = 10000;
  
  float variableAux=(vcc/4095)*analogRead(TERMISTOR_PIN);  // get v at ADC
  variableAux = rAux/((vcc/variableAux)-1.);               // get actual thermistor resistance
  variableAux = beta/(log(variableAux/R0)+(beta/T0));     // get thermistor temperature in *K
  variableAux = variableAux - 273.;                       // convert temperature to *C
  
  digitalWrite(V_SPI_EN_PIN, HIGH);
  return variableAux;
}


//=====================================================================================================================================

unsigned int cont = 0;

void setup() {
  delay(100);

  Serial.begin(115200);
  Serial.println("\nVin - PCB Temperature Test\n");
}

void loop() {
  setLed(true);
  float temperature = getPcbTemp();
  float vin = getVin();
  setLed(false);
  cont++;

  Serial.println("Data No." + String(cont));
  Serial.println("PCB Temp: " + String(temperature) + "*C");
  Serial.println("Vin: " + String(vin) + "V\n");

  delay(2000);

}
```



# 3. GNSS - Date / Time
CEAZAnode its built-in GNSS receiver module, which allows you get the exact date - time, know your geographic information and speed.
When you use the GNSS module it's very important the device have free sight to the sky.
The GNSS antenna its on the back side of the device's case.
You can fin the latest version of this code [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/EXAMPLES/GNSS_TEST/GNSS_TEST.ino).

```
/*
 * GNSS module Test
 * 
 * This code shows an example of interaction at low level with the GNSS module
 * embedded to the system.
 * To test this code is very important the device have clear view to sky to allows the module 
 * receive data from GPS / Beidou networks.
 * 
 * You can use and modify this code under your own responsibility.
 * 
 * created 30 Jan 2024
 * by Adrian Gallardo / Cristian Orrego
 * CEAZA
 */


// define MCU pins
const int TXD1_PIN        = 14;
const int RXD1_PIN        = 39;
const int V_GNSS_CRTL_PIN = 2;

#define SerialGPS   Serial1

String fields[30];

void setup() {
  delay(100);
  
  Serial.begin(115200);
  while (!Serial){}

  Serial.println("\nGNSS module test");

  // begin serial used to communicate with GNSS module
  SerialGPS.begin(9600,SERIAL_8N1,RXD1_PIN,TXD1_PIN);

  // set pins and its initial status
  pinMode(V_GNSS_CRTL_PIN,OUTPUT);digitalWrite(V_GNSS_CRTL_PIN,LOW); // Turn-on GNSS receiver
}




void loop() {
  String data = readNMEASerialData();

  if (data.length() > 0)
    {
      const int dataCount = 20;
      String dataArray[dataCount];
      
      if(extractNMEAData(data, dataArray, dataCount))
      {

        
       
        if(dataArray[0] == "GPTXT"){
          Serial.print("- GNSS antenna: ");
          if(fields[4] == "ANTENNA OK"){
            Serial.println("OK\n");
          }else if(fields[4] == "ANTENNA OPEN"){
            Serial.println("OPEN\n");
          }else if(fields[4] == "ANTENNA SHORT"){
            Serial.println("SHORTED\n");
          }else{
            Serial.println("COM. ERROR\n");
          }
          
        }else if(dataArray[0] == "GNGGA"){
          Serial.print("- UTC time: ");
          Serial.println(dataArray[1]);
          Serial.print("- GPS status: ");
          if(dataArray[6] == "0"){
            Serial.println("not positioned");
          }else if(dataArray[6] == "1"){
            Serial.println("single point positioning");
          }else if(dataArray[6] == "2"){
            Serial.println("differential GPS fixed solution");
          }else if(dataArray[6] == "4"){
            Serial.println("RTK Fixed");
          }else if(dataArray[6] == "5"){
            Serial.println("floating point solution");
          }else if(dataArray[6] == "6"){
            Serial.println("INS Dead reckoning");
          }else{
            Serial.println("Not valid value! \"" + String(dataArray[6]) + '\"');
          } //INS Dead reckoning
          Serial.print("- Satellites used: ");
          Serial.println(dataArray[7]);
        }
      }

    }


}





//=================================================================================================
//  READ NMEA MESSAGES
//=================================================================================================
String readNMEASerialData()
{
  unsigned long startTime = millis();
  String inData = "";

  if (SerialGPS.available())
  {
    while (millis() - startTime < 250)
    {
      if (SerialGPS.available())
      {
        char c = SerialGPS.read();
        if (c == '\n')
        {
          break;
        }
        inData += c;
      }
    }
  }
  return inData;
}




//=================================================================================================
//  GET DATA FROM NMEA MESSAGES
//=================================================================================================
bool extractNMEAData(String response, String* dataArray, int dataCount)
{
  // Check that the response starts with a '$' and ends with a '*'
  if (response.charAt(0) != '$' || response.indexOf('*') == -1 || response.length() < 6)
  {
    return false;
  }
  
  // Extract the expected checksum value from the response
  int expectedChecksum = strtol(response.substring(response.indexOf('*') + 1).c_str(), NULL, 16);
  
  // Remove the leading '$' and trailing checksum from the response
  response = response.substring(1, response.indexOf('*'));
  
  // Calculate the checksum of the response
  int actualChecksum = 0;
  
  for (int i = 0; i < response.length(); i++)
  {
    actualChecksum ^= response.charAt(i);
  }
  
  // Check that the calculated checksum matches the expected checksum
  if (actualChecksum != expectedChecksum)
  {
    Serial.println("checksum fail!");
    return false;
  }
  
  // Split the response into an array of data fields
  for(int i=0;i<30;i++){
    fields[dataCount] = "";
  }
  int fieldCount = 0;
  int startIndex = 0;
  int endIndex = response.indexOf(',');
  
  while (endIndex != -1 && fieldCount < dataCount)
  {
    fields[fieldCount++] = response.substring(startIndex, endIndex);
    startIndex = endIndex + 1;
    endIndex = response.indexOf(',', startIndex);
  }
  
  // If there are still fields remaining, add the last one
  if (startIndex < response.length() && fieldCount < dataCount)
  {
    fields[fieldCount++] = response.substring(startIndex);
  }
  
  // Copy the data fields to the output array
  for (int i = 0; i < dataCount && i < fieldCount; i++)
  {
    dataArray[i] = fields[i];
  }
  
  
  return true;
}
```



# 4. RS-485 communication
There are a large number of measuring instruments on the market which communicate through serial communication over RS-485. This is why the node has an integrated RS-485 driver.
In this example, an RS-485 wired network will be created between all workshop participants, where you will be able to chat with each other through this channel.
The RS-485 channel is half-duplex, so it is very important that only data from one device circulates at a time. Otherwise, data collision will occur and message integrity will be lost.
You can find th last version of thic code [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/EXAMPLES/RS-485_CHAT_TEST_HW1.2/RS-485_CHAT_TEST_HW1.2.ino).


```
/*
 * RS-485 CHAT
 * -------------
 * 
 * This example shows you how the RS-485 bus works on CEAZAnode V1.2
 * You should asign an onike name to identify your messages on the network.
 * Remember dont send messages to the bus meanwahile other useres or devices ar sendind data.
 * 
 * You can use and modify this code under your own risk
 * Adrian Gallardo / Cristian Orrego
 * CEAZA
 * 03.04.2024
 * 
 */

// Give a name to pins
const int VSPI_EN_PIN  = 13;

const String userName = "Myself";   // write you chat name here between " "
String outMsg = "";

#define Serial485 Serial2


void setup() {
  delay(100);   // to avoid random ESP32 crash
  
  pinMode(VSPI_EN_PIN,OUTPUT);digitalWrite(VSPI_EN_PIN,LOW);  // Turn-on RS-485 driver

  // begin Serial monitor port at 115200 bits per second
  Serial.begin(115200);
  while(!Serial);

  // begin RS485 com port at 9600 bits per second
  Serial485.begin(9600);
  while(!Serial485);
  
  Serial.println("\n\nCEAZA IOT NODE RS-485 CHAT TEST!");
  Serial.println("---------------------------------\n");
  Serial.println("chat with anyone connected to this RS-485 network!");
  Serial.println("remember use \"Both NL & CR\" as end of message.\n");
}
  


void loop() {
  // detect if you're writing a message
  if(Serial.available()){
    char inChar = Serial.read();
    if(inChar == '\n'){
      Serial485.println(userName + " say: " + outMsg);
      Serial.println("->" + outMsg);
      outMsg = "";
    }else{
      outMsg += inChar;
    }
  }

  // show you incoming message
  if(Serial485.available()){
    String inMsg = "";
    byte inChar = Serial485.read();
    Serial.write(inChar);
  }
}
```

# 4. Wireless communication LoRa
As same of previous exaple, you can chat with others participants near you but now you don't need to be conected by a wire!.
this type of communiction woks by half-duplex as well. 
Be carefull with the data you transmit because anyone within the range with a LoRa receiver device will be able to read your messages.
Since we're using a free band please remember not monopolize the use of the channel (RF band at 915MHz).


```
/*
 * LoRa CHAT
 * -------------
 * 
 * This example shows you how the LoRa bus works on CEAZAnode V1.2
 * You should asign an onike name to identify your messages on the network.
 * Remember dont send messages meanwahile other useres or devices ar sendind data.
 * 
 * WARNING!: When you send any data by LoRa, anyone around who can receive lora packets will be able 
 * to read your messages. This sketch does not encode transmited data. 
 * Also remember that you are using a free band and it is not recommended to monopolize it.
 * 
 * You can use and modify this code under your own risk
 * Adrian Gallardo / Cristian Orrego
 * CEAZA
 * 03.04.2024
 * 
 */


#include <SPI.h>
#include <LoRa.h>

const String userName = "Myself";   // write you chat name here between " "
String outMsg = "";

const int V_SPI_EN_PIN    = 13;
const int FLASH_SS_PIN    = 15;
const int LORA_SS_PIN     = 12;
const int LORA_RESET_PIN  = 4;
const int LORA_DIO0_PIN   = 36;
const int V_GNSS_CRTL_PIN = 2;


#define LORA_FREC       915E6 //(`433E6`, `866E6`, `915E6`)
#define LORA_SF         10     //6 a 12
#define LORA_TX_POW     18    //2 a 20
#define LORA_BANDWIDTH  125E3 //`7.8E3`, `10.4E3`, `15.6E3`, `20.8E3`, `31.25E3`, `41.7E3`, `62.5E3`, `125E3`, and `250E3`.



void setup() {
  delay(100);
  
  Serial.begin(115200);
  while(!Serial);

  Serial.println("\n\nCEAZA IOT NODE LoRa CHAT TEST!");
  Serial.println("---------------------------------\n");

  // Init MCU pins
  pinMode(LORA_SS_PIN,OUTPUT);digitalWrite(LORA_SS_PIN,HIGH); 
  pinMode(FLASH_SS_PIN,OUTPUT);digitalWrite(FLASH_SS_PIN,HIGH); // Flash memory will be disable for this example
  pinMode(V_SPI_EN_PIN,OUTPUT);digitalWrite(V_SPI_EN_PIN,LOW);  // Turn on SPI devices (flash memory and LoRa module)
  pinMode(V_GNSS_CRTL_PIN,INPUT_PULLUP);                        // Turn off gnss receiver to save energy

  // Init Lora module
  Serial.print("LoRa Module Init: ");
  LoRa.setPins(LORA_SS_PIN, LORA_RESET_PIN, LORA_DIO0_PIN);
  if (!LoRa.begin(LORA_FREC)) {    
    Serial.print("N");
  }
  Serial.println("OK!\n");
  LoRa.setTxPower(LORA_TX_POW);
  LoRa.setSpreadingFactor(LORA_SF);
  LoRa.setSignalBandwidth(LORA_BANDWIDTH);


  Serial.println("chat with anyone connected to this LoRa network!");
  Serial.println("remember use \"Both NL & CR\" as end of message.");
  Serial.println("Only one device can transmit at time.\n");

}

void loop() {
  // detect if you're writing a message
  if(Serial.available()){
    char inChar = Serial.read();
    if(inChar == '\n'){
      // send packet
      LoRa.beginPacket();
      LoRa.print(userName + " say: " + outMsg);
      LoRa.endPacket();
      
      Serial.println("->" + outMsg);
      outMsg = "";
    }else{
      outMsg += inChar;
    }
  }


  // try to parse packet
  int packetSize = LoRa.parsePacket();
  if (packetSize) {
    // received a packet
    Serial.print("Received packet '");

    // read packet
    while (LoRa.available()) {
      Serial.print((char)LoRa.read());
    }

    // print RSSI of packet
    Serial.print(", with RSSI ");
    Serial.println(LoRa.packetRssi());
  }

}
```

# 5. Datalogging system
This example has extremely long and complex code.
To simplify its understanding, it has been divided into two parts. The first corresponds to the main code, where the highest level tasks are performed. You can find the latest version od the main code `DATALOGGER_TEST.ino` [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/EXAMPLES/DATALOGGER_TEST/DATALOGGER_TEST.ino), and the second code is responsible for managing the hardware and the extra low-level libraries. You can find the latest version of that part of code [here](https://github.com/adgallardoa/CeazaNode1.2_Examples/blob/main/EXAMPLES/DATALOGGER_TEST/system.h).
The second code must be called `system.h` and must be at the same folder than the main code.

```
/*
 * Datalogging System
 * ==================
 * 
 * This sketch shows you how to use the CEAZAnode V1.2 as
 * a complete datalogging solition
 * 
 * 
 * You can use and modify this code under your own risk.
 * by Adrian Gallardo / Cristian Orrego
 * CEAZA 
 * 03.04.2024
 * 
 */
#include "system.h"

void setup() {
  delay(100);

  Serial.begin(115200);
  while(!Serial);

  Serial.println("\nDATALOGGER TEST");
  Serial.println("================\n");

  systemInit();
}

void loop() {
  // Update date/time and measurements data--------
  String dateTime = getGnssDateTime();
  
  setLed(true);
  float vin = getVin();
  float temp = getPcbTemp();
  setLed(false);

  // Generate new data line------------------------
  String dataLine = "";
  dataLine += dateTime;
  dataLine += ",vin," + String(vin);
  dataLine += ",temp," + String(temp);

  // Save new register-----------------------------
  logString(dataLine);

  // go to sleep at low power consumption----------
  unsigned long sleepTime = 60000;
  if(millis() < sleepTime) sleepTime = sleepTime - millis();
  lowPoweSleepMs(sleepTime);   // After a low power sleep the device is rebooted
}
```


Below code must be called `system.h` and must be stored at the same folder than main code.


```
#include <SPI.h>
#include "WinbondW25N.h"

RTC_DATA_ATTR bool hallSensorFlag = false;

String fields[30];
unsigned long flash_next_line;
unsigned long FLASH_MAX_LINES=400000;


//=============================================================================
// LOW LEVEL FUNCTIONS
//=============================================================================

void IRAM_ATTR ISR() {
  hallSensorFlag = true; 
}

void butonInit(void){
  const int HALL_SENS_PIN = 33;
  pinMode(HALL_SENS_PIN, INPUT);
  attachInterrupt(HALL_SENS_PIN , ISR, FALLING);
}


void spiPowerStatus(bool powerStatus){
  const int V_SPI_EN_PIN =   13;
  if(powerStatus){
    pinMode(V_SPI_EN_PIN,OUTPUT);
    digitalWrite(V_SPI_EN_PIN, LOW);
  }else{
    pinMode(V_SPI_EN_PIN,INPUT_PULLUP);
  }
}

void gnssPowerStatus(bool powerStatus){
  const int V_GNSS_CRTL_PIN = 2;
  if(powerStatus){
    pinMode(V_GNSS_CRTL_PIN,OUTPUT);
    digitalWrite(V_GNSS_CRTL_PIN,LOW);
  }else{
    pinMode(V_GNSS_CRTL_PIN,INPUT_PULLUP);
  }
}

void vinPowerStatus(bool powerStatus){
  const int SWVIN_CTRL_PIN = 5;
  gpio_hold_dis((gpio_num_t)SWVIN_CTRL_PIN);
  pinMode(SWVIN_CTRL_PIN, OUTPUT);
  if(powerStatus){
    digitalWrite(SWVIN_CTRL_PIN, HIGH);
  }else{
    digitalWrite(SWVIN_CTRL_PIN, LOW);
  }
}

// LED DRIVER
void setLed(bool ledSatuts){
  const int STATUS_LED_PIN  = 0;
  if(ledSatuts){
    pinMode(STATUS_LED_PIN,OUTPUT);
    digitalWrite(STATUS_LED_PIN,LOW);
  }else{
    pinMode(STATUS_LED_PIN,INPUT_PULLUP);
  }
}

// BUZZER DRIVER
void buzzerBeep(int beepQty, int pulseTrainTime_ms){
  const int BUZZER_EN_PIN = 32;
  pinMode(BUZZER_EN_PIN,OUTPUT);
  for(int i = 0; i < (beepQty * 2); i++){
    digitalWrite(BUZZER_EN_PIN, !digitalRead(BUZZER_EN_PIN));
    delay(pulseTrainTime_ms);
  }
  digitalWrite(BUZZER_EN_PIN, LOW);
}


// VIN MONITOR DRIVER
float getVin(void){
  // Monitor calibration parameters definition
  // Calibration funtion: Vin = 1/VmonitorDiv * ADC + VmonitorOffSet
  const int V_MONITOR_PIN     = 34;
  const float VmonitorDiv     = 151.5;    // set to 1 for calibration
  const float VmonitorOffSet  = 1.4;      // set to 0 for calibration
  int adcRead = analogRead(V_MONITOR_PIN);
  float vin = float(adcRead)/VmonitorDiv + VmonitorOffSet;
  return vin;
}

// PCB TEMPERATURE DRIVER
float getPcbTemp(void){
  const int TERMISTOR_PIN   = 35;
  spiPowerStatus(true);
  delay(100);

  const float rAux  = 10000;
  const float vcc   = 3.3;
  const float beta  = 3380;
  const float T0    = 298;
  const float R0    = 10000;
  
  float variableAux=(vcc/4095)*analogRead(TERMISTOR_PIN);  // get v at ADC
  variableAux = rAux/((vcc/variableAux)-1.);               // get actual thermistor resistance
  variableAux = beta/(log(variableAux/R0)+(beta/T0));     // get thermistor temperature in *K
  variableAux = variableAux - 273.;                       // convert temperature to *C
  
  return variableAux;
}


void GnssComBegin(void){
  #define SerialGPS   Serial1
  const int TXD1_PIN  = 14;
  const int RXD1_PIN  = 39;
  SerialGPS.begin(9600,SERIAL_8N1,RXD1_PIN,TXD1_PIN);
}






//=============================================================================
// HIGH LEVEL FUNCTIONS
//=============================================================================






// GNSS module NMEA buffer
String readNMEASerialData()
{
  #define SerialGPS   Serial1
  
  unsigned long startTime = millis();
  String inData = "";

  if (SerialGPS.available())
  {
    while (millis() - startTime < 250)
    {
      if (SerialGPS.available())
      {
        char c = SerialGPS.read();
        if (c == '\n')
        {
          break;
        }
        inData += c;
      }
    }
  }
  return inData;
}



// NMEA data gathering
bool extractNMEAData(String response, String* dataArray, int dataCount)
{
  // Check that the response starts with a '$' and ends with a '*'
  if (response.charAt(0) != '$' || response.indexOf('*') == -1 || response.length() < 6)
  {
    return false;
  }
  
  // Extract the expected checksum value from the response
  int expectedChecksum = strtol(response.substring(response.indexOf('*') + 1).c_str(), NULL, 16);
  
  // Remove the leading '$' and trailing checksum from the response
  response = response.substring(1, response.indexOf('*'));
  
  // Calculate the checksum of the response
  int actualChecksum = 0;
  
  for (int i = 0; i < response.length(); i++)
  {
    actualChecksum ^= response.charAt(i);
  }
  
  // Check that the calculated checksum matches the expected checksum
  if (actualChecksum != expectedChecksum)
  {
    Serial.println("checksum fail!");
    return false;
  }
  
  // Split the response into an array of data fields
  for(int i=0;i<30;i++){
    fields[dataCount] = "";
  }
  int fieldCount = 0;
  int startIndex = 0;
  int endIndex = response.indexOf(',');
  
  while (endIndex != -1 && fieldCount < dataCount)
  {
    fields[fieldCount++] = response.substring(startIndex, endIndex);
    startIndex = endIndex + 1;
    endIndex = response.indexOf(',', startIndex);
  }
  
  // If there are still fields remaining, add the last one
  if (startIndex < response.length() && fieldCount < dataCount)
  {
    fields[fieldCount++] = response.substring(startIndex);
  }
  
  // Copy the data fields to the output array
  for (int i = 0; i < dataCount && i < fieldCount; i++)
  {
    dataArray[i] = fields[i];
  }
  
  
  return true;
}



// This function controls an LED train pulse
void pulseLed(int pulseQty, int pulseTrainTime_ms){
  bool statusLED = false;
  for(int i = 0; i < (pulseQty * 2); i++){
    statusLED = !statusLED;
    setLed(statusLED);   
    delay(pulseTrainTime_ms);
  }
  setLed(false);
}


// Flash functions
W25N flash = W25N();




 void flash_get256(uint32_t linea, char *buffer256)
{
  if (linea<0) linea=0;
  uint32_t pagina = uint32_t(linea/4);
  uint16_t offset=uint16_t(linea%4)*256;
  flash.pageDataRead(pagina);
  flash.read(offset, buffer256, 256);
}


unsigned long flash_getnextline()
{
  char buf[256];
  memset((void *)&buf[0], 0, sizeof(buf));

  char buf1[256];char buf2[256];

  unsigned long indice1=0;
  unsigned long indice2=1;
  unsigned long last_known_line=0;

  for (unsigned int k=0;k<FLASH_MAX_LINES;k+=1000)
  {
   flash_get256(k,&buf1[0]);
   flash_get256(k+1000,&buf2[0]);  
   if(buf1[0] != 0xff && buf2[0] == 0xff) {last_known_line=k;break;}
  }
  
  for (unsigned int k=last_known_line;k<FLASH_MAX_LINES;k+=100)
  {
   flash_get256(k,&buf1[0]);
   flash_get256(k+100,&buf2[0]);  
   if(buf1[0] != 0xff && buf2[0] == 0xff) {last_known_line=k;break;}
  }  
  for (int k=last_known_line;k<FLASH_MAX_LINES;k++)
  {
   flash_get256(k,&buf1[0]);
   if(buf1[0] == 0xff) {return k;}
  }
  return 0;
 }//fin flash_getnextpage


void zeroBuffer(char* buf, uint32_t buflen){
  for(int i = 0; i < buflen; i++){
    buf[i] = 0;
  }
}


void retriveData(void){
  char buf[256];
  
  // ask for flash basic information as a litle communication test.
  char jedec[5] = {W25N_JEDEC_ID, 0x00, 0x00, 0x00, 0x00};
  flash.sendData(jedec, sizeof(jedec));
  Serial.println("\nData Retrieval");
  Serial.println("===============");
  Serial.print("Flash MAN_ID:");Serial.println(jedec[2],HEX); 
  Serial.print("Flash DEV_ID:");Serial.print(jedec[3],HEX);Serial.println(jedec[4],HEX);
  Serial.println("\nLog:");
  // print data saved in flash until it find empty space
  for(long pageIndex = 0; pageIndex < 65000; pageIndex++){
    zeroBuffer(buf, sizeof(buf));
    flash.pageDataRead(pageIndex);
    flash.read(0, buf, sizeof(buf));
    if(buf[10] != 0xff){
      Serial.print(String(pageIndex) + ",");Serial.println(buf);
    }else{
      break;
    }
    
  }
  Serial.println("End.");
}


void flashInit(void){
  spiPowerStatus(true);
  const int FLASH_SS_PIN    =   15;
  const int LORA_SS_PIN     =   12;
  pinMode(LORA_SS_PIN,OUTPUT);digitalWrite(LORA_SS_PIN,HIGH); // Lora disable
  if(flash.begin(FLASH_SS_PIN) != 0){
    Serial.println("Flash init Failed. Program stop!.");
    while(1); // do nothing.
  }
  flash_next_line = flash_getnextline();


  if(hallSensorFlag) {
    hallSensorFlag = false;
    retriveData();
  }
}



void flash_format()
{
  Serial.print("Formating flash...");
 flash.bulkErase();
 Serial.println("OK");
}


void flash_write256(unsigned long linea, char *buffer256)//solo pide el ID de dispositivo para comprobar que el chip esta
{
  char auxmem[256];
  uint32_t pagina = uint32_t(linea/4);
  uint16_t offset=uint16_t(linea%4)*256;
  flash_get256(linea, &auxmem[0]);//al parecer leerla antes de escribirla evita la corrupcion de memoria (2024-02-12)
  Serial.print("Flash_write256[");Serial.print(linea);Serial.print("]<-");Serial.println(buffer256);
  memcpy( &auxmem[0], &buffer256[0], 256 );//<-la transferencia SPI vacia el buffer asi que se crea un temporal
  flash.loadRandProgData(offset, &auxmem[0], 256); //W25N::loadProgData    (uint16_t columnAdd, char* buf, uint32_t dataLen, uint32_t pageAdd)
  flash.ProgramExecute(pagina);
  if (flash.check_WIP()) {delay(15);}//si todavia esta escribiendo le da 15ms para terminar
  delay(10);//<--importante
  flash_next_line=flash_next_line+1;
}

void flash_write_srt(unsigned long line, String line_srt)
{
  char buf[256];
  memset((void *)&buf[0], 0, sizeof(buf));
  line_srt.toCharArray(buf, line_srt.length()+1);
  flash_write256(line, &buf[0]);
}

void logString(String toSave){
  flash_write_srt(flash_next_line,toSave);
}







void lowPoweSleepMs(unsigned long sleepMs){
  unsigned long stamp = millis();
  if(!digitalRead(33)) flash_format();
  const int SW_VIN_PIN = 5;
  const unsigned long mS_TO_S_FACTOR = 1000;
  spiPowerStatus(false);

  gpio_hold_en((gpio_num_t)SW_VIN_PIN); // GPIO5 debe quedar en hold durante el deep sleep
  gpio_deep_sleep_hold_en();

  stamp = millis() - stamp;
  if(stamp < sleepMs) sleepMs = sleepMs - stamp;

  esp_sleep_enable_timer_wakeup(sleepMs * mS_TO_S_FACTOR); 
  esp_sleep_enable_ext0_wakeup(GPIO_NUM_33, 0);
  esp_sleep_pd_config(ESP_PD_DOMAIN_RTC_PERIPH, ESP_PD_OPTION_ON);

  Serial.flush();
  esp_deep_sleep_start();

  spiPowerStatus(true);
}

String getGnssDateTime(void){
  bool searchLock = true;
  bool searchDateTime = false;
  bool fillResponse = false;
  
  String selectedData = "";
  GnssComBegin();
  gnssPowerStatus(true);
  delay(100);

  while(searchLock){
    String data = readNMEASerialData();
    
    if (data.length() > 0)
    {
      const int dataCount = 20;
      String dataArray[dataCount];
      
      if(extractNMEAData(data, dataArray, dataCount))
      {
        if(dataArray[0] == "GNGGA"){
          selectedData = dataArray[1];
          if(selectedData == ""){
            if(!searchDateTime)Serial.println("Searching date/time from GPS...");
            searchDateTime = true;
          }
          if(searchDateTime){
            int satInView = dataArray[7].toInt();
            if(satInView >= 10) searchDateTime = false;
          }else if(selectedData != ""){
            fillResponse = true;
          }  
        }
        if(fillResponse && dataArray[0] == "GNZDA"){
          searchLock = false;
          selectedData = dataArray[4] + "-";
          selectedData += dataArray[3] + "-";
          selectedData += dataArray[2] + "T";
          selectedData += dataArray[1].substring(0, 2) + ":";
          selectedData += dataArray[1].substring(2, 4) + ":";
          selectedData += dataArray[1].substring(4, 6) + "Z";
        }
      }
    }
  }
  gnssPowerStatus(false);
  return selectedData;
}



void wakeup_reason(){
  esp_sleep_wakeup_cause_t wakeup_reason;

  wakeup_reason = esp_sleep_get_wakeup_cause();

  switch(wakeup_reason)
  {
    case ESP_SLEEP_WAKEUP_EXT0 : retriveData(); break;
  }
}


void systemInit(void){
  spiPowerStatus(true);
  gnssPowerStatus(false);
  vinPowerStatus(false);
  flashInit();
  butonInit();
  wakeup_reason();
  
}
    
```


At this point you know the node capabilities and you're ready to start with your own programs at CEAZA node V1.2.
The used microcontroller it's compatible with other kind of programming enviroments such microPython or RTOS enviromets (we're not tested those tools on the node yet).

