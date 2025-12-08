6.1 2D Sketches of All parts



PART 1


<img width="1299" height="1370" alt="image" src="https://github.com/user-attachments/assets/80bf6781-cad1-41d0-864a-0e9c092d410e" />


part 2


<img width="1095" height="324" alt="image" src="https://github.com/user-attachments/assets/25c2d050-9d8b-40d4-9cec-b35006e89930"  />


part 3



<img width="472" height="961" alt="image" src="https://github.com/user-attachments/assets/043345f3-0ded-41b6-a423-f2aec821da63" />






PART 4


<img width="416" height="1293" alt="image" src="https://github.com/user-attachments/assets/633931d3-1dbb-4d51-9c52-01a4051215e1" />




PART 5





<img width="806" height="955" alt="image" src="https://github.com/user-attachments/assets/05e9d01a-01d4-4324-89c2-0483fed91445" />



PART 6




<img width="507" height="839" alt="image" src="https://github.com/user-attachments/assets/b8d32265-abeb-4452-b508-ffe91ca69d2f" />





PART 7


<img width="703" height="1015" alt="image" src="https://github.com/user-attachments/assets/4090252c-84a2-4558-9190-b7724a8fb11a" />






PART  8




<img width="943" height="624" alt="image" src="https://github.com/user-attachments/assets/b3ef68d3-f303-46fa-8194-ca9212dc4723" />




PART 9



<img width="782" height="1226" alt="image" src="https://github.com/user-attachments/assets/92b02f50-7f12-48af-844b-e807ba26ec95" />





PART 10





<img width="605" height="1116" alt="image" src="https://github.com/user-attachments/assets/6001eb02-358d-4593-830b-678377564da1" />




PART 11

<img width="678" height="279" alt="image" src="https://github.com/user-attachments/assets/3f3425bf-2db8-4b85-ae4b-b5a781fe1036" />





PART 12





<img width="420" height="518" alt="image" src="https://github.com/user-attachments/assets/97e97431-6845-44d2-8b18-1b17f53973f8" />


FINAL MODEL OF 2-D


![WhatsApp Image 2025-12-04 at 09 16 45_9d7cb6f8](https://github.com/user-attachments/assets/0f593fb3-df74-4684-bc49-d8e7532d66ed)





6.2 3D Modelling


PART 1




<img width="692" height="692" alt="Screenshot 2025-11-29 170000 (3)" src="https://github.com/user-attachments/assets/f8ba9ee3-de51-4207-9bb9-4d6ad1339f61" />


PART 2




<img width="995" height="796" alt="Screenshot 2025-11-29 170024" src="https://github.com/user-attachments/assets/62b7234e-747f-47f3-aeb1-5a9ec83026d1" />




PART 3


<img width="685" height="685" alt="Screenshot 2025-11-29 170034 (1)" src="https://github.com/user-attachments/assets/0b44c215-e7c2-4b70-bb61-2b6bf084b76f" />



part 4

<img width="535" height="535" alt="Screenshot 2025-11-29 170057" src="https://github.com/user-attachments/assets/b0d1f628-972a-4385-b624-0710202113b3" />


part 5



<img width="712" height="712" alt="Screenshot 2025-11-29 170110" src="https://github.com/user-attachments/assets/cb21b1db-c89d-40cd-89a1-27140c8c4f12" />


part 6


<img width="757" height="757" alt="Screenshot 2025-11-29 170230" src="https://github.com/user-attachments/assets/a598f2a9-372e-4c35-a0cb-fd0e219ab620" />



part 7


<img width="731" height="731" alt="Screenshot 2025-11-29 170239" src="https://github.com/user-attachments/assets/ef949bb7-9b8e-4cc5-9ffe-dcd0377ff3b5" />



part 8




<img width="707" height="707" alt="Screenshot 2025-11-29 170257" src="https://github.com/user-attachments/assets/6de4e73c-3af2-487c-9522-edb5e2dffaf2" />




part 9


<img width="757" height="757" alt="Screenshot 2025-11-29 170230 (1)" src="https://github.com/user-attachments/assets/123a4606-02e2-420d-88fa-5c2075003d27" />





part 10



<img width="749" height="749" alt="Screenshot 2025-11-29 170310 (3)" src="https://github.com/user-attachments/assets/d13ad0f0-5212-43c0-860d-6c4fe0e37ec5" />





part 10


<img width="626" height="626" alt="Screenshot 2025-11-29 170323" src="https://github.com/user-attachments/assets/5993f689-8c5c-4293-80f7-d41c78d607be" />




part 11


<img width="758" height="758" alt="Screenshot 2025-11-29 170356" src="https://github.com/user-attachments/assets/17f352ef-7f66-4e0b-a391-122c0b10ca12" />






Final Model


<img width="855" height="708" alt="image" src="https://github.com/user-attachments/assets/cdcf3e70-a470-4638-8b50-1a2c7e5ea51c" />




FLOWCHART


<img width="551" height="782" alt="Screenshot 2025-12-08 133128" src="https://github.com/user-attachments/assets/4c299400-8ce5-4e97-987d-d968ce276898" />





CIRCUIT DIAGRAM

<img width="1560" height="585" alt="image" src="https://github.com/user-attachments/assets/60d65bd7-4fc2-4e87-afc6-127c5dc0f7c0" />


CODE


#include <LiquidCrystal.h>

LiquidCrystal lcd(14, 12, 13, 4, 2, 15);

const int relay1 = 26;   // Motor Power
const int relay2 = 27;   // Motor Direction

const int irSensor = 32;
const int btn1 = 33;
const int btn2 = 25;

bool motorRunning = false;
bool motorDirection = false;

void setup() {
  lcd.begin(16, 2);  
  lcd.print("System Starting");
  delay(1000);
  lcd.clear();

  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);
  pinMode(irSensor, INPUT);
  pinMode(btn1, INPUT_PULLUP);
  pinMode(btn2, INPUT_PULLUP);

  digitalWrite(relay1, HIGH);
  digitalWrite(relay2, HIGH);

  lcd.print("Ready...");
}

void loop() {

  int irVal = digitalRead(irSensor);
  bool b1 = !digitalRead(btn1);  // Active low
  bool b2 = !digitalRead(btn2);  // Active low

  if (b1) {
    motorRunning = !motorRunning;
    delay(300);
  }
  if (b2) {
    motorDirection = !motorDirection;
    delay(300);
  }

  if (irVal == 0) {  
    motorRunning = false;
  }

  // Apply motor states
  digitalWrite(relay1, motorRunning ? LOW : HIGH);      // ACTIVE LOW
  digitalWrite(relay2, motorDirection ? LOW : HIGH);    // ACTIVE LOW

  lcd.setCursor(0, 0);
  lcd.print("Motor: ");
  lcd.print(motorRunning ? "ON " : "OFF");

  lcd.setCursor(0, 1);
  lcd.print("Dir: ");
  lcd.print(motorDirection ? "REV " : "FWD ");

  lcd.setCursor(10, 1);
  lcd.print("IR:");
  lcd.print(irVal == 0 ? "OBJ" : "CLR");

  delay(100);
}







BILL OF MATERIALS


| **Sl.No** | **Part Name**                                       | **Specifications**                                                                                     | **Quantity** |
| --------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------ |
| **1**     | **Arduino Uno **                 | Operating voltage: 5V • Clock: 16 MHz • Digital I/O: 14 pins • PWM: 6 pins • SRAM: 2 KB • EEPROM: 1 KB | **1**        |
| **2**     | **Servo Motor **                     | Torque: 1.8 kg/cm • Operating voltage: 4.8–6V • Rotation: 180° • Speed: 0.1 s/60° • Cable: 25 cm       | **1**        |
| **3**     | **DC Geared Motor**                                 | 12V • Speed: 30–60 RPM • Torque: 3–5 kg-cm • Metal gearbox                                             | **1**        |
| **4**     | **L298N Motor Driver**                              | Dual-channel • 5–35V support • 2A maximum current • Built-in speed control via PWM                     | **1**        |
| **5**     | **Acrylic Sheet (Body Panels)**                     | 3 mm thickness • Laser-cut panels for frame • Sizes vary (base, walls, covers)                         | **1 set**    |
| **6**     | **Mini Conveyor Belt Assembly**                     | Rubber belt • Width: 5–6 cm • Rollers: 2 pcs (25–30 mm diameter)                                       | **1**        |
| **7**     | **Stepper Motor** | 1.2A per phase • Step angle: 1.8° • Holding torque: 3.2 kg-cm • Shaft: 5 mm                            | **1**        |
| **8**     | **A4988**               | Adjustable current control • Input: 6–30V • Microstepping 1/16                                         | **1**        |
| **9**     | **Power Adapter Supply**                            | 12V DC, 2A • Barrel Jack                                                                               | **1**        |
| **10**    | **Breadboard**                                      | 830-point full-size breadboard                                                                         | **1**        |
| **11**    | **USB Cable (A to B)**                              | Standard Arduino USB programming cable                                                                 | **1**        |
| **12**    | **Jumper Wire Pack (M–M)**                          | Length 20–30 cm • Multicolor • Male-Male                                                               | **20**       |
| **13**    | **Jumper Wire Pack (M–F)**                          | Length 20–30 cm • Multicolor • Male-Female                                                             | **20**       |
| **14**    | **Screws, Nuts, Spacers**                           | M3/M4 assorted kit for mounting acrylic and motors                                                     | **1 set**    |
| **15**    | **Shaft + Bearings (if conveyor required)**         | Steel shaft: 6 mm × 30 cm • Bearings: 608 type (8 mm ID)                                               | **1 set**    |













