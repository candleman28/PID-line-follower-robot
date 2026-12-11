---
title: PID line follower
author: youssef kandil
description: completely custom built PID line follower
created_at: 2026-11-5
---

# November 1st: received components
![order-image1](https://github.com/candleman28/PID-line-follower-robot/raw/main/BOM1.png))
![order-image2](https://github.com/candleman28/PID-line-follower-robot/raw/main/BOM2.png))
![order-image3](https://github.com/candleman28/PID-line-follower-robot/raw/main/BOM3.png))
![order-image4](https://github.com/candleman28/PID-line-follower-robot/raw/main/BOM4.png)
i also got 3x 18650 3.7v 20A max continuous discharge 3000 mAh efest batteries(very cool)
1 kg creality transparent petg filament.
i don't know if buying and research and so on counts into the time but if it does the more the merrier yeah!!!

**Total time spent: 1 hour**

# November 5th: designed the schematic on kicad and the wheel and the mold used to mold the silicon around the wheel.
Opened up kicad and connected all the components to get an image to refrence when wiring and an idea of how to incorprate wire paths 
on the 3D CAD design for the main body of the line follower. added a voltage divider to know the output voltage of the 18650 batteries
as they sag overtime and balance it out in code.

![kicad-schematic](https://github.com/candleman28/PID-line-follower-robot/raw/main/kicad%20schematic.png)

**Total time spent: 2 hours**

# November 6th: designed main body of line follower
used fusion 360 and all of the components in my hand to design space for the 3x 18650 batteries, stm32 nucleof401re, hc-05 bluetooth module,
QTR 8A infrared sensor, 2 custom silicon molded wheels, n20 12v 2000 rpm motors, 2 DRV8871 motor driving module, buck converter and a ball caster.
i used brass heat inserts to thread m3 nuts and hold the development board, battery and driver modules.
![robot-body-picture](https://github.com/candleman28/PID-line-follower-robot/raw/main/robot%20body%20picture.png)
**Total time spent: 2 hours**

# November 6th: adjusted the body dimensions and started tolerance/fit testing each part of the body individually
yesterdays main body was complex but vague. the dimensions of the holes and shapes where mostly estimates to get a better overall view and catch any inherent
flaws in the design before committing full detail. today i committed full detail as much as i can and started testing. for context the wheel molding includes an outer petg frame an inner tpu cylinder which acts as the actual mold. the petg frame supports and prevents the inner tpu mold from flexing and ruining the wheel shape. the lid holds the petg wheel core tightly and suspends it in the middle of the 2 molds with its inner rim tightly fitting with the tpu inner mold and the outer rim fitting tightly with the outer petg frame. the main robot body has a caster slot which allows the free moving ball caster to both press fit and get screwed on. the wheel petg core has a D slot for the D shaft of the N20 motor. todays tolerance tests:
fixed the caster within 3 iterations
fixed the lid with 2 rims within 4 iterations
fixed the d shaft within 2 iterations
fixed the tpu and petg frames within 2 iterations each
all in all tolerance testing took around 1 hour of measurement and tweaking (excluding printing and setup/ debugging time).
detail tweaks before tolerance testing took 1 hour so overall 2 hours today with more tolerance testing on the way.
![robot-body-v2](https://github.com/candleman28/PID-line-follower-robot/raw/main/robot%20body%20v2.png)
![iterations image](https://github.com/candleman28/PID-line-follower-robot/raw/main/nov%207th%20iterations.jpg)

**Total time spent: 2 hours**


# November 10th: switched to stm32 blackpill and did second round of telrance testing and redesigned for new motors
the nucleo f401re is way too big and clumpy i got stm32 blackpill and changed the body dimensions. i also reduced the lookahead distance and attempted to optimize for space and efficiency.
i got new jsumo wheels insrtead of the N20 motors which is quite an upgrade but it required changing alot of the design
took me over 4 iterations on the motor fixing
2 iterations changing the sensor mount and orientation
2 iterations getting the blackpill to pressfit
![blackpill mini body](https://github.com/candleman28/PID-line-follower-robot/raw/main/blackpill%20mini%20body.png)
![blackpill mini body v2](https://github.com/candleman28/PID-line-follower-robot/raw/main/black%20pill%20mini%20body%20V2.png)
![iterations v2](https://github.com/candleman28/PID-line-follower-robot/raw/main/iterations%20v2.jpg)

**Total time spent: 4 hours**

# November 12th: fixed a weakpoint in the body joint and optamised for strength and weight
the whole thing was a bit heavy so i cut off weight wherever i could safely. one of the tests launched the robot at a wall and broke it at an intersection so i reinforced and redesigned the spcific spot
did everything in my power to optamisethe body and changed it as much as i can.
![blackpill mini final version reinforced lightened](https://github.com/candleman28/PID-line-follower-robot/raw/main/blackpill%20mini%20final%20version%20reinforced%20lightened.png)

**Total time spent: 2 hours**

# November 15th: wrote the PID code as well as i could
i know the code is bad but its the best i could do also i couldn't set up hackatime and i code on arduino ide anyways i dont like vs code. i dont mind if this section doesn't count since i technically didn't log it properly but i will try to get the time logged anyways: 

#include<QTRSensors.h>
#include <SoftwareSerial.h>

QTRSensors qtr;

const uint8_t SensorCount = 8;
uint16_t sensorValues[SensorCount];
int threshold[SensorCount];

float Kp = 0.22;
float Kd = 0.55;
float Ki = 0;

int p = 0;
int i = 0;
int d = 0;

int calibrateswitch = PB4;
int startswitch = PB13;
int LED = PC13;

int lasterror = 0;
bool onoff = false;
bool ok = false;
bool firstsignal = false;

int maxspeeda = 700; // out of 1023 since we are using 10 bit resolution
int maxspeedb = 700;
int basespeeda = 500;
int basespeedb = 500;

int IN1A = PA8;
int IN2A = PA9;
int IN1B = PB8;
int IN2B = PB9;

int signalpin = PB15;

void setup() {
analogWriteResolution(10);
analogWriteFrequency(20000);

Serial.begin(115200);

qtr.setTypeAnalog();
qtr.setSensorPins((const uint8_t[]){PA1, PA2, PA3, PA4, PA5, PA6, PA7, PB0}, SensorCount);
qtr.setEmitterPin(QTRNoEmitterPin);

pinMode(signalpin, INPUT);

pinMode(IN1A, OUTPUT);
pinMode(IN2A, OUTPUT);
pinMode(IN1B, OUTPUT);
pinMode(IN2B, OUTPUT);
pinMode(LED, OUTPUT);
digitalWrite(LED, HIGH);

pinMode(calibrateswitch, INPUT_PULLDOWN);
pinMode(startswitch, INPUT_PULLDOWN);

forward_brake(0, 0);
}
void calibration(){
  digitalWrite(LED, LOW);
  for (uint16_t i=0; i<700; i++)
  {
    qtr.calibrate();
    delay(5);
  }
  digitalWrite(LED, HIGH);

  for (uint8_t s = 0; s < SensorCount; s++){
    threshold[s] = (qtr.calibrationOn.minimum[s] + qtr.calibrationOn.maximum[s]) / 2;
    Serial.print(threshold[s]);
    Serial.print('\t');
  }
  Serial.println();
}
void loop() {

  if (digitalRead(calibrateswitch) == HIGH){
    calibration();
  }

  if (digitalRead(startswitch) == HIGH){
    ok = true;
  }
  if(digitalRead(signalpin) == HIGH && firstsignal == true){
    analogWrite(IN1A, 1023);
    analogWrite(IN1B, 1023);
    analogWrite(IN2A,1023);
    analogWrite(IN2B, 1023);
    ok = false;
  }

  if (ok == true){
      PID_control();
    }
  else{
      forward_brake(0,0);
      i = 0;
      lasterror = 0;
  }
}

void forward_brake(int pwma, int pwmb){

  pwma = constrain(pwma, -1023, 1023);
  pwmb = constrain(pwmb, -1023, 1023);

  if (pwma < 0){
    analogWrite(IN2A, abs(pwma));
    analogWrite(IN1A, 0);
  }
  else if (pwma >= 0){
    analogWrite(IN1A, pwma);
    analogWrite(IN2A, 0);
  }

  if (pwmb < 0){
    analogWrite(IN2B, abs(pwmb));
    analogWrite(IN1B, 0);
  }
  else if(pwmb >= 0) {
    analogWrite(IN1B, pwmb);
    analogWrite(IN2B, 0);
  }
}


void PID_control() { 
  uint16_t position = qtr.readLineBlack(sensorValues);
  int error = 3500 - position;
  p = error;
  if (Ki>0){
  i = i + error;
  } else{
    i = 0;
  }
  d = error - lasterror;
  lasterror = error;
  int motorspeed = int (p * Kp + i * Ki + d * Kd);

  if ((sensorValues[0] > 600 || sensorValues[1] > 600) && (sensorValues[6] > 600 || sensorValues[7] > 600)) {
    lasterror = 0;
    forward_brake(basespeeda, basespeedb);
    delayMicroseconds(500);
    return;
  }

  if (position < 1200){
    forward_brake(450,-450);
    delayMicroseconds(500);
    return;
  }
  if (position > 5800){
    forward_brake(-450,450);
    delayMicroseconds(500);
    return;
  }

  int motorspeeda = constrain(basespeeda + motorspeed, -maxspeeda, maxspeeda);
  int motorspeedb = constrain(basespeedb - motorspeed, -maxspeedb, maxspeedb);
  
  forward_brake(motorspeeda, motorspeedb);
  delayMicroseconds(500);
}

![PID code](https://github.com/candleman28/PID-line-follower-robot/raw/main/PID%20code.png)

**Total time spent: 3 hours**




