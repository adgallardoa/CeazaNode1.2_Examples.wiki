This wiki have a set of full practical examples of CEAZa Node V1.2 shows you it's capabilities and how to program and use every subsystem of the product.
You will need some materials, software and devices listed below to follow this tutorial.

* CEAZA NODE V1.2 device.
* DC power supply between 7V to 28V and at least 500mA current capacity.
* USB Type C cable.
* Laptop with Arduino IDE software and internet Access. You can download from [here](https://www.arduino.cc/en/software).
* CH340C USB to serial port Windows driver . You can download from [here](https://www.wch-ic.com/downloads/CH341SER_ZIP.html).
* 3mm flathead screwdriver.


# Prepareing your laptop
Before start programming irs necesary 


# 1. LED - Buzzer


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
//  READ SWARM MODULE MESSAGES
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
//  GET MESSAGE FROM INCOMMING NMEA MODULE RESPONSE AND VALIDATE IT'S INTEGRITY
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



# 4. Flash Memory / Wifi


# 5. LoRa - Low Power


# 6. Datalogging system
