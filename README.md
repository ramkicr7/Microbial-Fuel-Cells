# Microbial-Fuel-Cells
The Arduino-based monitoring system measures the electrical output of the Microbial Fuel Cell using a 0–25 V DC voltage sensor connected to the analog input. The Arduino continuously reads the sensor value, converts it into the corresponding voltage, and displays the real-time output on a 16×2 I2C LCD. An LED indicator is activated whenever the MFC voltage exceeds 0.8 V, signaling sufficient electrochemical activity. The system also sends voltage readings to the Serial Monitor for logging and validation. This setup provides a simple, low-cost, and efficient method for continuously monitoring MFC performance without manual measurement.
```cpp
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

int sensorPin = A0;       // DC Voltage Sensor signal pin
int ledPin = 8;           // LED indicator

float calibrationFactor = 5.0;   // Adjust based on sensor (usually between 4.9 and 5.1)

void setup() {
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("MFC Monitoring");

  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);

  delay(2000);
  lcd.clear();
}

void loop() {
  int sensorValue = analogRead(sensorPin);         // Read ADC value (0–1023)
  float voltage = (sensorValue * (5.0 / 1023.0)) * calibrationFactor;

  lcd.setCursor(0, 0);
  lcd.print("Voltage: ");
  lcd.print(voltage, 2);
  lcd.print(" V ");

  if (voltage > 0.80) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }

  Serial.print("MFC Voltage: ");
  Serial.print(voltage, 3);
  Serial.println(" V");

  delay(1000);   // Read every 1 second
}
```
