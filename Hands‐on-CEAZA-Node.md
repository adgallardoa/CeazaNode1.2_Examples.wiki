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


# 4. RS-485 communication


# 4. Flash Memory / Wifi


# 5. LoRa - Low Power


# 6. Datalogging system
