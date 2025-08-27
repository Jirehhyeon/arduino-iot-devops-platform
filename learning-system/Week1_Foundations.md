# Week 1-2: Arduino Foundations
## Complete Beginner to Intermediate Journey

---

## 📅 Day 1-2: Environment Setup & First Program

### Learning Objectives
- Install and configure Arduino IDE
- Understand Arduino board architecture
- Write and upload first program
- Learn basic debugging techniques

### Setup Guide

#### 1. Arduino IDE Installation
```bash
# Windows
Download from: https://www.arduino.cc/en/software
Run installer: arduino-ide_2.2.1_Windows_64bit.exe

# macOS
brew install --cask arduino-ide

# Linux
sudo snap install arduino
```

#### 2. Board Configuration
```cpp
// Board: Arduino Uno
// Port: COM3 (Windows) or /dev/ttyUSB0 (Linux)
// Programmer: AVRISP mkII
```

### Lab 1: Hello World LED

#### Circuit Diagram
```
Arduino Pin 13 ----[220Ω]----[LED]----GND
```

#### Code
```cpp
// Lab1_HelloWorld.ino
#define LED_PIN 13

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
  Serial.println("Hello Arduino World!");
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  Serial.println("LED ON");
  delay(1000);
  
  digitalWrite(LED_PIN, LOW);
  Serial.println("LED OFF");
  delay(1000);
}
```

#### Challenge Extensions
1. Modify blink pattern (SOS morse code)
2. Add multiple LEDs
3. Create a traffic light sequence

### Quiz Questions

1. **What is the purpose of pinMode()?**
   - a) Set pin voltage
   - b) Configure pin as input or output ✓
   - c) Read pin value
   - d) Reset pin state

2. **What voltage does HIGH represent on Arduino Uno?**
   - a) 3.3V
   - b) 5V ✓
   - c) 12V
   - d) 1.8V

3. **Which function runs once at startup?**
   - a) loop()
   - b) setup() ✓
   - c) main()
   - d) begin()

---

## 📅 Day 3-4: Digital I/O and LED Control

### Learning Objectives
- Master digital input/output operations
- Implement button debouncing
- Create LED patterns and animations
- Understand pull-up/pull-down resistors

### Lab 2: Button Debouncing

#### Circuit Setup
```
Button: Pin 2 ----[Button]----GND (with internal pull-up)
LED: Pin 13 ----[220Ω]----[LED]----GND
```

#### Advanced Debouncing Code
```cpp
// Lab2_ButtonDebounce.ino
class Button {
private:
  int pin;
  int lastState;
  int currentState;
  unsigned long lastDebounceTime;
  unsigned long debounceDelay;
  
public:
  Button(int p, unsigned long delay = 50) : 
    pin(p), lastState(HIGH), debounceDelay(delay), lastDebounceTime(0) {
    pinMode(pin, INPUT_PULLUP);
  }
  
  bool isPressed() {
    int reading = digitalRead(pin);
    
    if (reading != lastState) {
      lastDebounceTime = millis();
    }
    
    if ((millis() - lastDebounceTime) > debounceDelay) {
      if (reading != currentState) {
        currentState = reading;
        
        if (currentState == LOW) {
          lastState = reading;
          return true;
        }
      }
    }
    
    lastState = reading;
    return false;
  }
};

Button myButton(2);
int ledPin = 13;
bool ledState = false;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  if (myButton.isPressed()) {
    ledState = !ledState;
    digitalWrite(ledPin, ledState);
    Serial.println(ledState ? "LED ON" : "LED OFF");
  }
}
```

### Lab 3: LED Pattern Generator

```cpp
// Lab3_LEDPatterns.ino
const int LED_COUNT = 6;
const int ledPins[LED_COUNT] = {3, 4, 5, 6, 7, 8};

class LEDPattern {
public:
  virtual void display() = 0;
};

class KnightRider : public LEDPattern {
private:
  int position = 0;
  int direction = 1;
  
public:
  void display() override {
    // Clear all LEDs
    for (int i = 0; i < LED_COUNT; i++) {
      digitalWrite(ledPins[i], LOW);
    }
    
    // Light up current position
    digitalWrite(ledPins[position], HIGH);
    
    // Update position
    position += direction;
    if (position >= LED_COUNT - 1 || position <= 0) {
      direction *= -1;
    }
    
    delay(100);
  }
};

class Binary : public LEDPattern {
private:
  int counter = 0;
  
public:
  void display() override {
    for (int i = 0; i < LED_COUNT; i++) {
      digitalWrite(ledPins[i], (counter >> i) & 1);
    }
    
    counter = (counter + 1) % (1 << LED_COUNT);
    delay(500);
  }
};

class Wave : public LEDPattern {
private:
  float phase = 0;
  
public:
  void display() override {
    for (int i = 0; i < LED_COUNT; i++) {
      int brightness = (sin(phase + i * 0.5) + 1) * 127;
      analogWrite(ledPins[i], brightness);
    }
    
    phase += 0.1;
    if (phase > 2 * PI) phase = 0;
    delay(50);
  }
};

LEDPattern* patterns[] = {
  new KnightRider(),
  new Binary(),
  new Wave()
};

int currentPattern = 0;
Button switchButton(2);

void setup() {
  for (int i = 0; i < LED_COUNT; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
  Serial.begin(115200);
}

void loop() {
  if (switchButton.isPressed()) {
    currentPattern = (currentPattern + 1) % 3;
    Serial.print("Pattern: ");
    Serial.println(currentPattern);
  }
  
  patterns[currentPattern]->display();
}
```

### Code Challenge: Traffic Light System

```cpp
// Challenge1_TrafficLight.ino
enum TrafficState {
  RED,
  YELLOW,
  GREEN,
  PEDESTRIAN_CROSSING
};

class TrafficLight {
private:
  int redPin, yellowPin, greenPin;
  int pedestrianRed, pedestrianGreen;
  int buttonPin;
  TrafficState currentState;
  unsigned long stateStartTime;
  bool pedestrianRequest;
  
public:
  TrafficLight(int r, int y, int g, int pr, int pg, int btn) :
    redPin(r), yellowPin(y), greenPin(g),
    pedestrianRed(pr), pedestrianGreen(pg), buttonPin(btn),
    currentState(RED), stateStartTime(0), pedestrianRequest(false) {
    
    pinMode(redPin, OUTPUT);
    pinMode(yellowPin, OUTPUT);
    pinMode(greenPin, OUTPUT);
    pinMode(pedestrianRed, OUTPUT);
    pinMode(pedestrianGreen, OUTPUT);
    pinMode(buttonPin, INPUT_PULLUP);
  }
  
  void update() {
    // Check for pedestrian button
    if (digitalRead(buttonPin) == LOW) {
      pedestrianRequest = true;
    }
    
    unsigned long currentTime = millis();
    unsigned long elapsed = currentTime - stateStartTime;
    
    switch (currentState) {
      case RED:
        setLights(HIGH, LOW, LOW, HIGH, LOW);
        if (elapsed > 5000) {
          changeState(GREEN);
        }
        break;
        
      case GREEN:
        setLights(LOW, LOW, HIGH, HIGH, LOW);
        if (elapsed > 5000 || (pedestrianRequest && elapsed > 2000)) {
          changeState(YELLOW);
        }
        break;
        
      case YELLOW:
        setLights(LOW, HIGH, LOW, HIGH, LOW);
        if (elapsed > 2000) {
          if (pedestrianRequest) {
            changeState(PEDESTRIAN_CROSSING);
          } else {
            changeState(RED);
          }
        }
        break;
        
      case PEDESTRIAN_CROSSING:
        setLights(HIGH, LOW, LOW, LOW, HIGH);
        if (elapsed > 5000) {
          pedestrianRequest = false;
          // Flash pedestrian green
          for (int i = 0; i < 3; i++) {
            digitalWrite(pedestrianGreen, LOW);
            delay(500);
            digitalWrite(pedestrianGreen, HIGH);
            delay(500);
          }
          changeState(RED);
        }
        break;
    }
  }
  
private:
  void setLights(int r, int y, int g, int pr, int pg) {
    digitalWrite(redPin, r);
    digitalWrite(yellowPin, y);
    digitalWrite(greenPin, g);
    digitalWrite(pedestrianRed, pr);
    digitalWrite(pedestrianGreen, pg);
  }
  
  void changeState(TrafficState newState) {
    currentState = newState;
    stateStartTime = millis();
  }
};

TrafficLight traffic(3, 4, 5, 6, 7, 2);

void setup() {
  Serial.begin(115200);
  Serial.println("Traffic Light System Started");
}

void loop() {
  traffic.update();
}
```

---

## 📅 Day 5-6: PWM and Analog Signals

### Learning Objectives
- Understand PWM (Pulse Width Modulation)
- Control LED brightness
- Generate audio tones
- Read analog inputs

### Lab 4: PWM LED Fading

```cpp
// Lab4_PWMControl.ino
class PWMController {
private:
  int pin;
  int currentBrightness;
  int targetBrightness;
  float fadeSpeed;
  
public:
  PWMController(int p, float speed = 0.05) : 
    pin(p), currentBrightness(0), targetBrightness(0), fadeSpeed(speed) {
    pinMode(pin, OUTPUT);
  }
  
  void setBrightness(int brightness) {
    targetBrightness = constrain(brightness, 0, 255);
  }
  
  void update() {
    if (currentBrightness != targetBrightness) {
      float diff = targetBrightness - currentBrightness;
      currentBrightness += diff * fadeSpeed;
      analogWrite(pin, (int)currentBrightness);
    }
  }
  
  void breathe(float speed = 0.01) {
    float breath = (sin(millis() * speed) + 1) * 127.5;
    analogWrite(pin, (int)breath);
  }
};

PWMController led1(9);
PWMController led2(10);
PWMController led3(11);

void setup() {
  Serial.begin(115200);
}

void loop() {
  // Breathing effect on LED1
  led1.breathe();
  
  // Analog input controls LED2
  int potValue = analogRead(A0);
  led2.setBrightness(map(potValue, 0, 1023, 0, 255));
  led2.update();
  
  // Serial control for LED3
  if (Serial.available()) {
    int brightness = Serial.parseInt();
    led3.setBrightness(brightness);
  }
  led3.update();
  
  delay(10);
}
```

### Lab 5: RGB LED Color Mixer

```cpp
// Lab5_RGBMixer.ino
class RGBLed {
private:
  int redPin, greenPin, bluePin;
  bool commonAnode;
  
public:
  struct Color {
    int r, g, b;
    
    Color(int red = 0, int green = 0, int blue = 0) : 
      r(red), g(green), b(blue) {}
  };
  
  RGBLed(int r, int g, int b, bool ca = false) : 
    redPin(r), greenPin(g), bluePin(b), commonAnode(ca) {
    pinMode(redPin, OUTPUT);
    pinMode(greenPin, OUTPUT);
    pinMode(bluePin, OUTPUT);
  }
  
  void setColor(Color c) {
    if (commonAnode) {
      analogWrite(redPin, 255 - c.r);
      analogWrite(greenPin, 255 - c.g);
      analogWrite(bluePin, 255 - c.b);
    } else {
      analogWrite(redPin, c.r);
      analogWrite(greenPin, c.g);
      analogWrite(bluePin, c.b);
    }
  }
  
  void setColorHSV(float h, float s, float v) {
    h = fmod(h, 360);
    s = constrain(s, 0, 1);
    v = constrain(v, 0, 1);
    
    float c = v * s;
    float x = c * (1 - abs(fmod(h / 60.0, 2) - 1));
    float m = v - c;
    
    float r, g, b;
    
    if (h < 60) {
      r = c; g = x; b = 0;
    } else if (h < 120) {
      r = x; g = c; b = 0;
    } else if (h < 180) {
      r = 0; g = c; b = x;
    } else if (h < 240) {
      r = 0; g = x; b = c;
    } else if (h < 300) {
      r = x; g = 0; b = c;
    } else {
      r = c; g = 0; b = x;
    }
    
    Color rgb((r + m) * 255, (g + m) * 255, (b + m) * 255);
    setColor(rgb);
  }
  
  void rainbow(float speed = 0.001) {
    float hue = fmod(millis() * speed, 360);
    setColorHSV(hue, 1, 1);
  }
  
  void fade(Color from, Color to, float progress) {
    Color result(
      from.r + (to.r - from.r) * progress,
      from.g + (to.g - from.g) * progress,
      from.b + (to.b - from.b) * progress
    );
    setColor(result);
  }
};

RGBLed rgb(9, 10, 11);

// Predefined colors
RGBLed::Color RED(255, 0, 0);
RGBLed::Color GREEN(0, 255, 0);
RGBLed::Color BLUE(0, 0, 255);
RGBLed::Color WHITE(255, 255, 255);
RGBLed::Color PURPLE(128, 0, 128);
RGBLed::Color ORANGE(255, 165, 0);

void setup() {
  Serial.begin(115200);
  Serial.println("RGB Color Mixer");
  Serial.println("Commands: red, green, blue, rainbow, fade");
}

void loop() {
  static int mode = 0;
  static unsigned long lastChange = 0;
  
  // Check for serial commands
  if (Serial.available()) {
    String command = Serial.readStringUntil('\n');
    command.trim();
    
    if (command == "red") mode = 1;
    else if (command == "green") mode = 2;
    else if (command == "blue") mode = 3;
    else if (command == "rainbow") mode = 4;
    else if (command == "fade") mode = 5;
    else {
      // Parse RGB values: "255,128,0"
      int r = command.substring(0, command.indexOf(',')).toInt();
      command = command.substring(command.indexOf(',') + 1);
      int g = command.substring(0, command.indexOf(',')).toInt();
      int b = command.substring(command.indexOf(',') + 1).toInt();
      
      rgb.setColor(RGBLed::Color(r, g, b));
      mode = 0;
    }
  }
  
  // Execute mode
  switch (mode) {
    case 1: rgb.setColor(RED); break;
    case 2: rgb.setColor(GREEN); break;
    case 3: rgb.setColor(BLUE); break;
    case 4: rgb.rainbow(); break;
    case 5:
      float progress = (sin(millis() * 0.001) + 1) / 2;
      rgb.fade(PURPLE, ORANGE, progress);
      break;
  }
  
  // Analog control with potentiometers
  if (mode == 0) {
    int redValue = map(analogRead(A0), 0, 1023, 0, 255);
    int greenValue = map(analogRead(A1), 0, 1023, 0, 255);
    int blueValue = map(analogRead(A2), 0, 1023, 0, 255);
    
    if (millis() - lastChange > 100) {
      rgb.setColor(RGBLed::Color(redValue, greenValue, blueValue));
      lastChange = millis();
    }
  }
}
```

---

## 📅 Day 7-8: Serial Communication

### Learning Objectives
- Master serial communication protocols
- Implement command parsing
- Create serial protocols
- Debug with serial monitor

### Lab 6: Advanced Serial Protocol

```cpp
// Lab6_SerialProtocol.ino
class SerialCommand {
public:
  struct Command {
    String name;
    String params[5];
    int paramCount;
  };
  
private:
  String inputBuffer;
  Command lastCommand;
  
public:
  bool available() {
    while (Serial.available()) {
      char c = Serial.read();
      
      if (c == '\n' || c == '\r') {
        if (inputBuffer.length() > 0) {
          parseCommand();
          inputBuffer = "";
          return true;
        }
      } else {
        inputBuffer += c;
      }
    }
    return false;
  }
  
  Command getCommand() {
    return lastCommand;
  }
  
private:
  void parseCommand() {
    lastCommand.paramCount = 0;
    
    // Find command name
    int spaceIndex = inputBuffer.indexOf(' ');
    if (spaceIndex == -1) {
      lastCommand.name = inputBuffer;
      return;
    }
    
    lastCommand.name = inputBuffer.substring(0, spaceIndex);
    String params = inputBuffer.substring(spaceIndex + 1);
    
    // Parse parameters
    while (params.length() > 0 && lastCommand.paramCount < 5) {
      int nextSpace = params.indexOf(' ');
      if (nextSpace == -1) {
        lastCommand.params[lastCommand.paramCount++] = params;
        break;
      }
      
      lastCommand.params[lastCommand.paramCount++] = params.substring(0, nextSpace);
      params = params.substring(nextSpace + 1);
    }
  }
};

class DeviceController {
private:
  struct Device {
    String name;
    int pin;
    int state;
    int type; // 0=digital, 1=analog
  };
  
  Device devices[10];
  int deviceCount;
  
public:
  DeviceController() : deviceCount(0) {}
  
  void addDevice(String name, int pin, int type = 0) {
    if (deviceCount < 10) {
      devices[deviceCount].name = name;
      devices[deviceCount].pin = pin;
      devices[deviceCount].type = type;
      devices[deviceCount].state = 0;
      deviceCount++;
      
      if (type == 0) {
        pinMode(pin, OUTPUT);
      }
    }
  }
  
  bool setDevice(String name, int value) {
    for (int i = 0; i < deviceCount; i++) {
      if (devices[i].name == name) {
        devices[i].state = value;
        
        if (devices[i].type == 0) {
          digitalWrite(devices[i].pin, value > 0 ? HIGH : LOW);
        } else {
          analogWrite(devices[i].pin, constrain(value, 0, 255));
        }
        return true;
      }
    }
    return false;
  }
  
  int getDevice(String name) {
    for (int i = 0; i < deviceCount; i++) {
      if (devices[i].name == name) {
        if (devices[i].type == 0) {
          return digitalRead(devices[i].pin);
        } else {
          return analogRead(devices[i].pin);
        }
      }
    }
    return -1;
  }
  
  void listDevices() {
    Serial.println("=== Devices ===");
    for (int i = 0; i < deviceCount; i++) {
      Serial.print(devices[i].name);
      Serial.print(" (pin ");
      Serial.print(devices[i].pin);
      Serial.print("): ");
      Serial.println(devices[i].state);
    }
  }
};

SerialCommand cmd;
DeviceController controller;

void setup() {
  Serial.begin(115200);
  Serial.println("Arduino Command System v1.0");
  Serial.println("Commands: set <device> <value>, get <device>, list, help");
  
  // Register devices
  controller.addDevice("led1", 13, 0);
  controller.addDevice("led2", 12, 0);
  controller.addDevice("pwm1", 9, 1);
  controller.addDevice("pwm2", 10, 1);
}

void loop() {
  if (cmd.available()) {
    SerialCommand::Command command = cmd.getCommand();
    
    if (command.name == "set" && command.paramCount >= 2) {
      int value = command.params[1].toInt();
      if (controller.setDevice(command.params[0], value)) {
        Serial.print("OK: ");
        Serial.print(command.params[0]);
        Serial.print(" = ");
        Serial.println(value);
      } else {
        Serial.println("ERROR: Device not found");
      }
    }
    else if (command.name == "get" && command.paramCount >= 1) {
      int value = controller.getDevice(command.params[0]);
      if (value >= 0) {
        Serial.print(command.params[0]);
        Serial.print(" = ");
        Serial.println(value);
      } else {
        Serial.println("ERROR: Device not found");
      }
    }
    else if (command.name == "list") {
      controller.listDevices();
    }
    else if (command.name == "help") {
      Serial.println("=== Help ===");
      Serial.println("set <device> <value> - Set device state");
      Serial.println("get <device>         - Get device state");
      Serial.println("list                 - List all devices");
      Serial.println("help                 - Show this help");
    }
    else {
      Serial.println("ERROR: Unknown command");
    }
  }
}
```

---

## 📅 Day 9-10: Sensor Integration Basics

### Learning Objectives
- Connect and calibrate sensors
- Process sensor data
- Implement filtering algorithms
- Create sensor fusion systems

### Lab 7: Temperature & Humidity Monitoring

```cpp
// Lab7_TempHumidity.ino
#include <DHT.h>

#define DHT_PIN 2
#define DHT_TYPE DHT22

class SensorFilter {
private:
  float* buffer;
  int size;
  int index;
  bool filled;
  
public:
  SensorFilter(int bufferSize) : size(bufferSize), index(0), filled(false) {
    buffer = new float[size];
    for (int i = 0; i < size; i++) {
      buffer[i] = 0;
    }
  }
  
  ~SensorFilter() {
    delete[] buffer;
  }
  
  float addValue(float value) {
    buffer[index] = value;
    index = (index + 1) % size;
    
    if (index == 0) filled = true;
    
    return getAverage();
  }
  
  float getAverage() {
    float sum = 0;
    int count = filled ? size : index;
    
    for (int i = 0; i < count; i++) {
      sum += buffer[i];
    }
    
    return count > 0 ? sum / count : 0;
  }
  
  float getMedian() {
    int count = filled ? size : index;
    if (count == 0) return 0;
    
    float* sorted = new float[count];
    for (int i = 0; i < count; i++) {
      sorted[i] = buffer[i];
    }
    
    // Simple bubble sort
    for (int i = 0; i < count - 1; i++) {
      for (int j = 0; j < count - i - 1; j++) {
        if (sorted[j] > sorted[j + 1]) {
          float temp = sorted[j];
          sorted[j] = sorted[j + 1];
          sorted[j + 1] = temp;
        }
      }
    }
    
    float median = count % 2 == 0 ? 
      (sorted[count/2 - 1] + sorted[count/2]) / 2 : 
      sorted[count/2];
    
    delete[] sorted;
    return median;
  }
};

class TemperatureController {
private:
  DHT dht;
  SensorFilter tempFilter;
  SensorFilter humidFilter;
  float targetTemp;
  float hysteresis;
  int heaterPin;
  int coolerPin;
  
public:
  TemperatureController(int heater, int cooler) : 
    dht(DHT_PIN, DHT_TYPE),
    tempFilter(10),
    humidFilter(10),
    targetTemp(25.0),
    hysteresis(1.0),
    heaterPin(heater),
    coolerPin(cooler) {
    
    pinMode(heaterPin, OUTPUT);
    pinMode(coolerPin, OUTPUT);
    dht.begin();
  }
  
  void update() {
    float temp = dht.readTemperature();
    float humidity = dht.readHumidity();
    
    if (isnan(temp) || isnan(humidity)) {
      Serial.println("Sensor error!");
      return;
    }
    
    float filteredTemp = tempFilter.addValue(temp);
    float filteredHumidity = humidFilter.addValue(humidity);
    
    // Temperature control logic
    if (filteredTemp < targetTemp - hysteresis) {
      digitalWrite(heaterPin, HIGH);
      digitalWrite(coolerPin, LOW);
      Serial.println("Heating ON");
    } else if (filteredTemp > targetTemp + hysteresis) {
      digitalWrite(heaterPin, LOW);
      digitalWrite(coolerPin, HIGH);
      Serial.println("Cooling ON");
    } else {
      digitalWrite(heaterPin, LOW);
      digitalWrite(coolerPin, LOW);
    }
    
    // Display data
    Serial.print("Temp: ");
    Serial.print(filteredTemp);
    Serial.print("°C (raw: ");
    Serial.print(temp);
    Serial.print("), Humidity: ");
    Serial.print(filteredHumidity);
    Serial.println("%");
  }
  
  void setTarget(float temp) {
    targetTemp = temp;
  }
};

TemperatureController controller(3, 4);

void setup() {
  Serial.begin(115200);
  Serial.println("Temperature Control System");
}

void loop() {
  controller.update();
  
  if (Serial.available()) {
    float newTarget = Serial.parseFloat();
    if (newTarget > 0) {
      controller.setTarget(newTarget);
      Serial.print("Target temperature set to: ");
      Serial.println(newTarget);
    }
  }
  
  delay(2000);
}
```

---

## 📅 Day 11-12: Advanced Sensors

### Lab 8: Ultrasonic Distance Measurement

```cpp
// Lab8_UltrasonicSensor.ino
class UltrasonicSensor {
private:
  int trigPin;
  int echoPin;
  float soundSpeed; // cm/μs
  SensorFilter filter;
  
public:
  UltrasonicSensor(int trig, int echo) : 
    trigPin(trig), 
    echoPin(echo), 
    soundSpeed(0.0343), // at 20°C
    filter(5) {
    
    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);
  }
  
  float measureDistance() {
    // Send pulse
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    
    // Measure echo
    long duration = pulseIn(echoPin, HIGH, 30000); // 30ms timeout
    
    if (duration == 0) {
      return -1; // Timeout
    }
    
    float distance = duration * soundSpeed / 2;
    return filter.addValue(distance);
  }
  
  void adjustForTemperature(float temp) {
    // Adjust sound speed based on temperature
    soundSpeed = 0.0331 + 0.0006 * temp;
  }
};

class ParkingSensor {
private:
  UltrasonicSensor sensor;
  int greenLed, yellowLed, redLed;
  int buzzer;
  
public:
  ParkingSensor(int trig, int echo, int g, int y, int r, int buz) :
    sensor(trig, echo),
    greenLed(g), yellowLed(y), redLed(r), buzzer(buz) {
    
    pinMode(greenLed, OUTPUT);
    pinMode(yellowLed, OUTPUT);
    pinMode(redLed, OUTPUT);
    pinMode(buzzer, OUTPUT);
  }
  
  void update() {
    float distance = sensor.measureDistance();
    
    if (distance < 0) {
      // Error state
      allLights(false);
      return;
    }
    
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
    
    if (distance > 100) {
      // Safe distance
      digitalWrite(greenLed, HIGH);
      digitalWrite(yellowLed, LOW);
      digitalWrite(redLed, LOW);
      noTone(buzzer);
    } else if (distance > 50) {
      // Caution
      digitalWrite(greenLed, LOW);
      digitalWrite(yellowLed, HIGH);
      digitalWrite(redLed, LOW);
      tone(buzzer, 500, 100);
      delay(500);
    } else if (distance > 20) {
      // Warning
      digitalWrite(greenLed, LOW);
      digitalWrite(yellowLed, LOW);
      digitalWrite(redLed, HIGH);
      tone(buzzer, 1000, 200);
      delay(200);
    } else {
      // Too close!
      digitalWrite(greenLed, LOW);
      digitalWrite(yellowLed, LOW);
      digitalWrite(redLed, HIGH);
      tone(buzzer, 2000);
    }
  }
  
private:
  void allLights(bool state) {
    digitalWrite(greenLed, state);
    digitalWrite(yellowLed, state);
    digitalWrite(redLed, state);
  }
};

ParkingSensor parking(7, 8, 3, 4, 5, 6);

void setup() {
  Serial.begin(115200);
  Serial.println("Parking Sensor System");
}

void loop() {
  parking.update();
  delay(100);
}
```

---

## 📅 Day 13-14: Week 1-2 Project

### Smart LED Controller System

```cpp
// Project1_SmartLEDController.ino
#include <EEPROM.h>

class SmartLEDSystem {
private:
  // Hardware pins
  static const int RGB_R = 9;
  static const int RGB_G = 10;
  static const int RGB_B = 11;
  static const int LDR_PIN = A0;
  static const int TEMP_PIN = A1;
  static const int MOTION_PIN = 2;
  static const int BUTTON_PIN = 3;
  
  // System states
  enum Mode {
    MANUAL,
    AUTO_BRIGHTNESS,
    MOTION_ACTIVATED,
    TEMPERATURE_REACTIVE,
    PARTY_MODE,
    SLEEP_MODE
  };
  
  Mode currentMode;
  RGBLed rgb;
  Button modeButton;
  
  // Sensor values
  int ambientLight;
  float temperature;
  bool motionDetected;
  
  // Settings (stored in EEPROM)
  struct Settings {
    int brightness;
    RGBLed::Color color;
    Mode defaultMode;
    int motionTimeout;
    float tempThreshold;
  } settings;
  
public:
  SmartLEDSystem() : 
    rgb(RGB_R, RGB_G, RGB_B),
    modeButton(BUTTON_PIN),
    currentMode(MANUAL) {
    
    pinMode(LDR_PIN, INPUT);
    pinMode(TEMP_PIN, INPUT);
    pinMode(MOTION_PIN, INPUT);
    
    loadSettings();
  }
  
  void update() {
    // Read sensors
    readSensors();
    
    // Check for mode change
    if (modeButton.isPressed()) {
      nextMode();
    }
    
    // Execute current mode
    switch (currentMode) {
      case MANUAL:
        manualMode();
        break;
      case AUTO_BRIGHTNESS:
        autoBrightnessMode();
        break;
      case MOTION_ACTIVATED:
        motionMode();
        break;
      case TEMPERATURE_REACTIVE:
        temperatureMode();
        break;
      case PARTY_MODE:
        partyMode();
        break;
      case SLEEP_MODE:
        sleepMode();
        break;
    }
    
    // Handle serial commands
    handleSerialCommands();
  }
  
private:
  void readSensors() {
    ambientLight = analogRead(LDR_PIN);
    
    // Read temperature from TMP36 sensor
    int reading = analogRead(TEMP_PIN);
    float voltage = reading * 5.0 / 1024.0;
    temperature = (voltage - 0.5) * 100;
    
    motionDetected = digitalRead(MOTION_PIN);
  }
  
  void manualMode() {
    // Use stored color and brightness
    rgb.setColor(settings.color);
  }
  
  void autoBrightnessMode() {
    // Adjust brightness based on ambient light
    int brightness = map(ambientLight, 0, 1023, 255, 0);
    RGBLed::Color adjustedColor(
      settings.color.r * brightness / 255,
      settings.color.g * brightness / 255,
      settings.color.b * brightness / 255
    );
    rgb.setColor(adjustedColor);
  }
  
  void motionMode() {
    static unsigned long lastMotion = 0;
    
    if (motionDetected) {
      lastMotion = millis();
      rgb.setColor(settings.color);
    } else if (millis() - lastMotion > settings.motionTimeout * 1000) {
      rgb.setColor(RGBLed::Color(0, 0, 0));
    }
  }
  
  void temperatureMode() {
    // Blue for cold, red for hot
    RGBLed::Color tempColor;
    if (temperature < 20) {
      tempColor = RGBLed::Color(0, 0, 255);
    } else if (temperature > 30) {
      tempColor = RGBLed::Color(255, 0, 0);
    } else {
      float ratio = (temperature - 20) / 10;
      tempColor = RGBLed::Color(
        255 * ratio,
        0,
        255 * (1 - ratio)
      );
    }
    rgb.setColor(tempColor);
  }
  
  void partyMode() {
    static unsigned long lastChange = 0;
    static int pattern = 0;
    
    if (millis() - lastChange > 200) {
      switch (pattern) {
        case 0: rgb.setColor(RGBLed::Color(255, 0, 0)); break;
        case 1: rgb.setColor(RGBLed::Color(0, 255, 0)); break;
        case 2: rgb.setColor(RGBLed::Color(0, 0, 255)); break;
        case 3: rgb.setColor(RGBLed::Color(255, 255, 0)); break;
        case 4: rgb.setColor(RGBLed::Color(255, 0, 255)); break;
        case 5: rgb.setColor(RGBLed::Color(0, 255, 255)); break;
      }
      pattern = (pattern + 1) % 6;
      lastChange = millis();
    }
  }
  
  void sleepMode() {
    // Gentle breathing effect in warm white
    float breath = (sin(millis() * 0.001) + 1) / 2;
    int intensity = 50 * breath;
    rgb.setColor(RGBLed::Color(intensity, intensity * 0.8, intensity * 0.4));
  }
  
  void nextMode() {
    currentMode = (Mode)((currentMode + 1) % 6);
    Serial.print("Mode: ");
    printMode();
    saveSettings();
  }
  
  void printMode() {
    switch (currentMode) {
      case MANUAL: Serial.println("Manual"); break;
      case AUTO_BRIGHTNESS: Serial.println("Auto Brightness"); break;
      case MOTION_ACTIVATED: Serial.println("Motion Activated"); break;
      case TEMPERATURE_REACTIVE: Serial.println("Temperature Reactive"); break;
      case PARTY_MODE: Serial.println("Party Mode"); break;
      case SLEEP_MODE: Serial.println("Sleep Mode"); break;
    }
  }
  
  void handleSerialCommands() {
    if (Serial.available()) {
      String command = Serial.readStringUntil('\n');
      command.trim();
      
      if (command.startsWith("color ")) {
        // Parse RGB values
        String values = command.substring(6);
        int r = values.substring(0, values.indexOf(',')).toInt();
        values = values.substring(values.indexOf(',') + 1);
        int g = values.substring(0, values.indexOf(',')).toInt();
        int b = values.substring(values.indexOf(',') + 1).toInt();
        
        settings.color = RGBLed::Color(r, g, b);
        saveSettings();
        Serial.println("Color updated");
      }
      else if (command == "status") {
        printStatus();
      }
      else if (command == "save") {
        saveSettings();
        Serial.println("Settings saved");
      }
    }
  }
  
  void printStatus() {
    Serial.println("=== Smart LED Status ===");
    Serial.print("Mode: ");
    printMode();
    Serial.print("Ambient Light: ");
    Serial.println(ambientLight);
    Serial.print("Temperature: ");
    Serial.print(temperature);
    Serial.println("°C");
    Serial.print("Motion: ");
    Serial.println(motionDetected ? "Detected" : "None");
    Serial.print("Color: R=");
    Serial.print(settings.color.r);
    Serial.print(" G=");
    Serial.print(settings.color.g);
    Serial.print(" B=");
    Serial.println(settings.color.b);
  }
  
  void loadSettings() {
    EEPROM.get(0, settings);
    
    // Check if EEPROM is initialized
    if (settings.brightness > 255 || settings.brightness < 0) {
      // Initialize with defaults
      settings.brightness = 128;
      settings.color = RGBLed::Color(255, 255, 255);
      settings.defaultMode = MANUAL;
      settings.motionTimeout = 30;
      settings.tempThreshold = 25.0;
      saveSettings();
    }
  }
  
  void saveSettings() {
    settings.defaultMode = currentMode;
    EEPROM.put(0, settings);
  }
};

SmartLEDSystem smartLED;

void setup() {
  Serial.begin(115200);
  Serial.println("=== Smart LED Controller v2.0 ===");
  Serial.println("Commands:");
  Serial.println("  color R,G,B - Set RGB color (0-255)");
  Serial.println("  status      - Show system status");
  Serial.println("  save        - Save current settings");
  Serial.println("Button: Press to change mode");
}

void loop() {
  smartLED.update();
  delay(50);
}
```

---

## 📊 Assessment Quiz Week 1-2

### Quiz 1: Arduino Fundamentals

1. **What is the clock speed of Arduino Uno?**
   - a) 8 MHz
   - b) 16 MHz ✓
   - c) 20 MHz
   - d) 32 MHz

2. **Which voltage regulator is used in Arduino Uno?**
   - a) LM7805
   - b) AMS1117 ✓
   - c) LM317
   - d) LP2985

3. **How many PWM pins are available on Arduino Uno?**
   - a) 4
   - b) 6 ✓
   - c) 8
   - d) 14

4. **What is the maximum current per I/O pin?**
   - a) 20mA
   - b) 40mA ✓
   - c) 50mA
   - d) 100mA

5. **Which bootloader does Arduino Uno use?**
   - a) Optiboot ✓
   - b) STK500
   - c) AVRISP
   - d) USBtiny

### Code Challenge 1: Binary Counter

```cpp
// Challenge: Create a 4-bit binary counter using LEDs
// Requirements:
// - Count from 0 to 15 in binary
// - Display on 4 LEDs
// - Button to pause/resume
// - Button to reset
// - Serial output of current value

// Your solution here...
```

### Code Challenge 2: Pattern Recognition

```cpp
// Challenge: Create a Simon Says game
// Requirements:
// - 4 colored LEDs and 4 buttons
// - Generate random patterns
// - Increase difficulty with each round
// - Sound feedback
// - Score tracking in EEPROM

// Your solution here...
```

---

## 🏆 Week 1-2 Achievements

### Completed Skills
✅ Arduino IDE setup and configuration
✅ Digital I/O operations
✅ PWM and analog control
✅ Serial communication protocols
✅ Button debouncing techniques
✅ LED control and patterns
✅ Basic sensor integration
✅ Data filtering algorithms
✅ EEPROM usage
✅ Object-oriented programming in Arduino

### Projects Completed
✅ Hello World LED
✅ Traffic Light System
✅ RGB Color Mixer
✅ Serial Command System
✅ Temperature Controller
✅ Parking Sensor
✅ Smart LED Controller

### Next Week Preview
- Advanced sensors (IMU, GPS, etc.)
- Motor control (DC, Servo, Stepper)
- Communication protocols (I2C, SPI)
- Wireless communication (WiFi, Bluetooth)
- IoT cloud integration

---

## 📚 Additional Resources

### Recommended Reading
- "Arduino Cookbook" by Michael Margolis
- "Programming Arduino" by Simon Monk
- Arduino Official Documentation

### Online Resources
- [Arduino Forum](https://forum.arduino.cc/)
- [Adafruit Learn](https://learn.adafruit.com/)
- [SparkFun Tutorials](https://learn.sparkfun.com/)

### Practice Exercises
1. Create a morse code transmitter
2. Build a reaction time tester
3. Implement a frequency counter
4. Design a capacitance meter
5. Create a data logger with timestamp

### Troubleshooting Tips
- Always check power connections first
- Use pull-up resistors for buttons
- Add delays for sensor readings
- Monitor serial output for debugging
- Check for sufficient power supply current

---

## 📝 Notes Section

Use this space to track your progress and notes:

```
[ ] Lab 1 completed - Date: _______
[ ] Lab 2 completed - Date: _______
[ ] Lab 3 completed - Date: _______
[ ] Lab 4 completed - Date: _______
[ ] Lab 5 completed - Date: _______
[ ] Lab 6 completed - Date: _______
[ ] Lab 7 completed - Date: _______
[ ] Lab 8 completed - Date: _______
[ ] Project completed - Date: _______
[ ] Quiz completed - Score: _______
```

---

**Congratulations on completing Week 1-2 of the Arduino IoT DevOps Master Course!**

Next: Week 3-4 - Advanced Sensors and Motor Control