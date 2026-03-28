#include "DHT.h"

// Sensor pins
#define DHTPIN 2       // DHT22 data pin connected to Arduino D2
#define DHTTYPE DHT22
DHT dht(DHTPIN, DHTTYPE);

#define MQ2_PIN A0     // MQ2 Analog pin connected to Arduino A0
#define LED_PIN 3      // LED pin connected to D3
#define BUZZER_PIN 4   // Buzzer pin connected to D4

// Threshold values
int tempThreshold = 45;     // Fire if temp > 45°C
int smokeThreshold = 400;   // Adjusted to avoid false alerts

// Timing variables
unsigned long previousMillis = 0;
unsigned long alertStartMillis = 0;
const unsigned long interval = 2000; // 2 seconds
const unsigned long alertDuration = 60000; // 1 minute

bool alertActive = false;

void setup() {
  Serial.begin(9600);
  dht.begin();

  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  digitalWrite(LED_PIN, LOW);
  digitalWrite(BUZZER_PIN, LOW);

  Serial.println("System Initialized...");
}

void loop() {
  unsigned long currentMillis = millis();

  // Read sensors every 2 seconds
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis;

    float temp = dht.readTemperature();
    float hum = dht.readHumidity();
    int mq2Value = analogRead(MQ2_PIN);

    Serial.print("Temp: "); Serial.print(temp);
    Serial.print(" °C  Hum: "); Serial.print(hum);
    Serial.print(" %  MQ2: "); Serial.println(mq2Value);

    // Fire/Smoke Detection
    if (temp > tempThreshold || mq2Value > smokeThreshold) {
      if (!alertActive) {
        alertStartMillis = currentMillis; // start alert timer
        alertActive = true;
      }
      Serial.println("🔥 ALERT: Fire/Smoke Detected!");
      digitalWrite(LED_PIN, HIGH);
      digitalWrite(BUZZER_PIN, HIGH);
    } else {
      Serial.println("✅ Safe Condition.");
      digitalWrite(LED_PIN, LOW);
      digitalWrite(BUZZER_PIN, LOW);
      alertActive = false;
    }
  }

  // Turn off buzzer after alert duration
  if (alertActive && currentMillis - alertStartMillis >= alertDuration) {
    digitalWrite(BUZZER_PIN, LOW);
    alertActive = false;
  }
}
