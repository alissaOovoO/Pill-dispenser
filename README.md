// include libraries
#include <Servo.h>  
#include <LiquidCrystal_I2C.h>  // I2C LCD library
#include <RTClib.h>             // DS3231 RTC library
#include <Wire.h>               // I2C communication library




Servo servo;        // create servo object
RTC_DS3231 rtc;     // create RTC object
LiquidCrystal_I2C lcd(0x27, 16, 2);  // LCD address 0x27, 16 chars, 2 lines


// constant variables for pins
const int servoPin = 6;
const int buttonPin = 9;
const int ledPin = 7;
const int buzzerPin = 8;


// other variables
int angle = 0;
int angleIncrement = 45;  // default 45 degrees for 4 compartments
int newAngle;
int compartmentCount = 0;
int buttonState;
int movementDelay = 15;   // Reduced delay for smoother servo movement
int debounceDelay = 1000;




// time variables
int year;
int month;
int day;
int hour;
int minutes;
int seconds;


// Prevent multiple triggers in same second
int lastTriggerSecond = -1;




void setup(){ // setup code that only runs once
  pinMode(buttonPin, INPUT);    // set button pin as input
  pinMode(ledPin, OUTPUT);      // set LED pin as output
  pinMode(buzzerPin, OUTPUT);   // set buzzer pin as output
  digitalWrite(ledPin, LOW);    // make sure LED is off
  digitalWrite(buzzerPin, LOW); // make sure buzzer is off
  servo.attach(servoPin);       // attach servo object to servoPin
  servo.write(angle);           // set servo to initial angle
  Serial.begin(9600);           // initialize serial for debugging




  // Initialize I2C with explicit addresses
  Wire.begin();
  delay(100);  // Give I2C time to stabilize




  // Initialize I2C LCD with better error handling
  lcd.init();                   // initialize the LCD
  lcd.backlight();              // turn on LCD backlight
  lcd.clear();                  // clear LCD screen
 
  // Test LCD display with simple characters first
  lcd.setCursor(0, 0);
  lcd.print("Pill Dispenser");
  lcd.setCursor(0, 1);
  lcd.print("Starting...");
  delay(2000);




  // Initialize the DS3231 RTC module
  if (!rtc.begin()) {
    Serial.println("Couldn't find RTC");
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("RTC ERROR!");
    lcd.setCursor(0, 1);
    lcd.print("Check wiring");
    while (1); // halt program if RTC not found
  }




  // Check if RTC lost power and set the time if needed
  if (rtc.lostPower()) {
    Serial.println("RTC lost power, setting time!");
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("RTC lost power");
    lcd.setCursor(0, 1);
    lcd.print("Setting time...");
    delay(2000);
   
    // Set time to compile time as default
    rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));
   
    // Alternatively, set a specific time manually
    // Format: year, month, day, hour, minute, second
    // rtc.adjust(DateTime(2024, 4, 12, 9, 0, 0));
  }
 
  // Clear screen after initialization
  lcd.clear();
  Serial.println("Pill dispenser initialized successfully");
 
  // Move servo to initial position smoothly
  moveServoToAngle(0);
}




void loop(){  // code that loops forever
  updateLCD();  // display the current date and time on the screen
 
  buttonState = digitalRead(buttonPin); // read button state
  Serial.print("Current angle: ");
  Serial.println(angle);




  // Detect certain times and rotate the servo mechanism ahead by one compartment
  // Changed to detect every 30 seconds for testing (change back to specific times)
  // Example: (hour == 9 && minutes == 0 && seconds == 0) for 9:00:00 AM
 
  if(seconds == 0 && lastTriggerSecond != seconds){  // Prevent multiple triggers
    lastTriggerSecond = seconds;
    dispenseMedication();
  }
 
  // Reset trigger prevention when seconds change
  if(seconds != 0){
    lastTriggerSecond = -1;
  }
 
  // Small delay to prevent excessive loop iterations
  delay(100);
}




void dispenseMedication(){
  Serial.println("Dispensing medication...");


   compartmentCount++;  // Move to next compartment


  // For compartments 1 to 4 (inclusive)


if (compartmentCount <= 4) {
    int newAngle = angle + angleIncrement;


    moveServoToAngle(newAngle);
    angle = newAngle;


    flashLED(4, 150); // Trigger buzzer


    // Only reset after user presses button for compartment 4
    if (compartmentCount == 4) {
      delay(3000);  // Delay after last dose


      moveServoToAngle(0);  // Return to initial position
      angle = 0;
      compartmentCount = 0; // Reset after button was pressed
    }
  }
}




void moveServoToAngle(int targetAngle){
  Serial.print("Moving servo from ");
  Serial.print(angle);
  Serial.print(" to ");
  Serial.println(targetAngle);
 
  if(targetAngle > angle){
    // Move forward
    for(int pos = angle; pos <= targetAngle; pos++){
      servo.write(pos);
      delay(movementDelay);
    }
  }
  else if(targetAngle < angle){
    // Move backward
    for(int pos = angle; pos >= targetAngle; pos--){
      servo.write(pos);
      delay(movementDelay);
    }
  }
}




void flashLED(int numFlashes, int flashDelay){  // alarm function to flash LED and sound buzzer
  lcd.clear();                  // clear the LCD screen
  lcd.setCursor(0, 0);          // set cursor to top left
  lcd.print("Take medicine!");  // display message
  lcd.setCursor(0, 1);          // move to second line
  lcd.print("Press button");    // additional instruction
 
  for (int i = 0; i < numFlashes; i++){  // loop to flash LED/buzzer numFlashes times
    digitalWrite(ledPin, HIGH);          // turn LED on
    digitalWrite(buzzerPin, HIGH);       // turn buzzer on
    delay(flashDelay);                   // delay
    digitalWrite(ledPin, LOW);           // turn LED off
    digitalWrite(buzzerPin, LOW);        // turn buzzer off
    delay(flashDelay);                   // delay
  }
 
  // wait for button press - the code will get stuck in this loop until you press the button
  while(digitalRead(buttonPin) == LOW){
    // Continue flashing while waiting for button press
    digitalWrite(ledPin, HIGH);
    digitalWrite(buzzerPin, HIGH);
    delay(100);
    digitalWrite(ledPin, LOW);
    digitalWrite(buzzerPin, LOW);
    delay(500);
  }
 
  // Button was pressed - debounce
  delay(200);  // debounce delay
 
  // Button was pressed
  digitalWrite(ledPin, LOW);     // ensure LED is off
  digitalWrite(buzzerPin, LOW);  // ensure buzzer is off
 
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Medicine taken!");
  lcd.setCursor(0, 1);
  lcd.print("Thank you");
  delay(2000);    // show confirmation message for 2 seconds
  lcd.clear();    // clear screen
}




void updateLCD(){    // function to update LCD screen
  // get current time from the DS3231 RTC
  DateTime now = rtc.now();
 
  // store current time variables
  year = now.year();
  month = now.month();
  day = now.day();
  hour = now.hour();
  minutes = now.minute();
  seconds = now.second();




  // Clear specific areas instead of entire screen to reduce flicker
  lcd.setCursor(0, 0);
 
  // Print date in MM/DD/YYYY format with proper spacing
  if(month < 10){
    lcd.print("0");  // leading zero instead of space
  }
  lcd.print(month);
  lcd.print("/");
  if(day < 10){
    lcd.print("0");  // leading zero instead of space
  }
  lcd.print(day);
  lcd.print("/");
  lcd.print(year);




  // Print time in HH:MM:SS format with proper spacing
  lcd.setCursor(0, 1);
  if(hour < 10){
    lcd.print("0");   // leading zero for consistency
  }
  lcd.print(hour);
  lcd.print(":");
  if(minutes < 10){
    lcd.print("0");
  }
  lcd.print(minutes);
  lcd.print(":");
  if(seconds < 10){
    lcd.print("0");
  }
  lcd.print(seconds);
 
  // Clear any remaining characters on the line
  lcd.print("   ");  // clear remaining positions
}




// Function to scan and find I2C LCD address
void scanI2C() {
  byte error, address;
  int nDevices;
 
  Serial.println("Scanning I2C addresses...");
  nDevices = 0;
  for(address = 1; address < 127; address++ ) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();
   
    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address<16) Serial.print("0");
      Serial.print(address,HEX);
      Serial.println(" !");
      nDevices++;
    }
  }
  if (nDevices == 0)
    Serial.println("No I2C devices found\n");
  else
    Serial.println("Scanning complete\n");
}
