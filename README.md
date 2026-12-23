# Multi-State-Digital-Reaction-Timer-Game
Arduino-based reaction timer game using a 16x2 LCD, three push buttons and an RGB LED to measure reaction time, calculate scores and detect premature presses.
# Multi-State Digital Reaction Timer Game

## 1. Introduction

The Multi-State Digital Reaction Timer Game is an Arduino-based interactive game designed to measure the reaction speed of a player. It uses push buttons, a 16x2 LCD display and an RGB LED to create an arcade-style reaction test. The system measures the player's response time in milliseconds and calculates scores based on performance.
## circuit diagram 

 <img width="1178" height="1003" alt="image" src="https://github.com/user-attachments/assets/919831de-102c-4603-ba93-016b63c60d75" />

## 2. Objective

To design and simulate an arcade-style digital reaction timer game using a microcontroller, multiple push buttons, an LCD display and an RGB LED indicator. The system measures reaction time, detects premature button presses and updates the player's score.

## 3. Components Required
| Qty | Component                    | Wokwi part          | Purpose                                             |
| --- | ---------------------------- | ------------------- | --------------------------------------------------- |
| 1   | Arduino Uno                  | wokwi-arduino-uno   | Main controller                                     |
| 1   | LCD 1602 (parallel, not I2C) | wokwi-lcd1602       | Shows status, reaction time and score               |
| 1   | Potentiometer, 10 kΩ         | wokwi-potentiometer | LCD contrast, wired to V0                           |
| 1   | RGB LED (common cathode)     | wokwi-rgb-led       | Game state indicator                                |
| 3   | Pushbuttons                  | wokwi-pushbutton    | START, REACT and RESET                              |
| 4   | Resistors, 220 Ω             | wokwi-resistor      | Three for the RGB LED and one for the LCD backlight |
| —   | Jumper wires                 | Wokwi wire tool     | All connections                                     |

## 4. Circuit Connections
| #  | From (part and pin) | To                         | Notes              |
| -- | ------------------- | -------------------------- | ------------------ |
| 1  | Uno 5V              | LCD VDD                    | LCD power          |
| 2  | Uno 5V              | Potentiometer VCC          | Pot power          |
| 3  | Uno 5V              | Resistor R4 (220 Ω), pin 1 | Backlight resistor |
| 4  | Resistor R4, pin 2  | LCD A                      | Backlight anode    |
| 5  | Uno GND             | LCD VSS                    | LCD ground         |
| 6  | Uno GND             | LCD RW                     | Write mode         |
| 7  | Uno GND             | LCD K                      | Backlight cathode  |
| 8  | Uno GND             | Potentiometer GND          | Pot ground         |
| 9  | Potentiometer SIG   | LCD V0                     | Contrast           |
| 10 | Uno D12             | LCD RS                     | Register select    |
| 11 | Uno D11             | LCD E                      | Enable             |
| 12 | Uno D5              | LCD D4                     | Data               |
| 13 | Uno D4              | LCD D5                     | Data               |
| 14 | Uno D3              | LCD D6                     | Data               |
| 15 | Uno D2              | LCD D7                     | Data               |
| 16 | Uno D9              | Resistor R1 (220 Ω), pin 1 | Red                |
| 17 | Resistor R1, pin 2  | RGB R                      | Red LED            |
| 18 | Uno D10             | Resistor R2 (220 Ω), pin 1 | Green              |
| 19 | Resistor R2, pin 2  | RGB G                      | Green LED          |
| 20 | Uno D8              | Resistor R3 (220 Ω), pin 1 | Blue               |
| 21 | Resistor R3, pin 2  | RGB B                      | Blue LED           |
| 22 | Uno GND             | RGB COM                    | Common cathode     |
| 23 | Uno D7              | START button 1.l           | Start              |
| 24 | START button 2.l    | Uno GND                    |                    |
| 25 | Uno D6              | REACT button 1.l           | React              |
| 26 | REACT button 2.l    | Uno GND                    |                    |
| 27 | Uno A0              | RESET button 1.l           | Reset              |
| 28 | RESET button 2.l    | Uno GND                    |                    |


## 5. Working Principle

When the Arduino is powered ON, the LCD displays an initialization message. The player presses the START button to begin the game.

The RGB LED glows RED during the waiting period. Arduino generates a random delay between 2 and 5 seconds.

After the random delay, the RGB LED turns GREEN and the LCD displays "PRESS NOW!". The player must press the reaction button as quickly as possible.

Arduino measures the reaction time using the millis() function. The measured time is displayed on the LCD, and points are awarded according to the player's response speed.

If the player presses the reaction button before the green signal, the LCD displays "Too soon!" and no points are awarded.

If the player does not respond within 3 seconds, the LCD displays "Too slow!".

The START button allows the player to begin another round, while the RESET button clears the total score.

## 6. Game States

The game operates through the following states:

1. **Initialization:** Initializes the LCD, RGB LED and push buttons.
2. **Idle:** Displays the start message and waits for the player.
3. **Waiting:** Generates a random delay while the RGB LED glows RED.
4. **Reaction:** Turns the RGB LED GREEN and measures the player's reaction time.
5. **Result:** Displays the reaction time, points earned and total score.
## Flow chart :

<img width="882" height="1000" alt="image" src="https://github.com/user-attachments/assets/310748bb-f40e-4789-8b2f-7f734cc36e04" />

## 7. RGB LED Indications

| LED Colour | Game State |
|---|---|
| Blue | Idle and Result |
| Red | Waiting |
| Green | Reaction Required |
| Red | Premature Press or Timeout |

## 8. Random Delay Implementation

The random() function generates a random waiting interval between 2000 and 5000 milliseconds.

This prevents the player from predicting when the reaction signal will appear.

## 9. Reaction Time Measurement

The millis() function is used to measure the reaction time.

- The starting time is recorded when the RGB LED turns GREEN.
- The ending time is recorded when the player presses the reaction button.
- The difference between these two values gives the reaction time in milliseconds.

**Reaction Time = Ending Time − Starting Time**

## 10. Scoring Method

The score is calculated based on the player's reaction time.

| Reaction Time | Points |
|---|---:|
| 0–300 ms | 100 |
| 301–400 ms | 90 |
| 401–500 ms | 75 |
| 501–700 ms | 60 |
| 701–1000 ms | 40 |
| 1001–1500 ms | 20 |
| Above 1500 ms | 5 |

If the player presses too early or fails to react within the time limit, no points are awarded.

The total score is updated after every successful round.

<img width="503" height="506" alt="image" src="https://github.com/user-attachments/assets/73783f3f-54e0-4ec6-b5be-9536fd65076c" />
<img width="505" height="506" alt="image" src="https://github.com/user-attachments/assets/41eafbf4-7094-4df2-bf90-869334552ed0" />
<img width="500" height="511" alt="image" src="https://github.com/user-attachments/assets/ef4a07d5-6884-4cab-a38b-4ef33329a25f" />
<img width="484" height="513" alt="image" src="https://github.com/user-attachments/assets/097e1cc6-f0cd-4ba8-95e0-686d5d23f696" />

## 11. Button Debouncing

A debouncing technique with a 50-millisecond interval is implemented to prevent false or repeated button readings.

The system checks the button state before accepting a press.

## 12. Applications

- Reaction speed testing
- Arcade-style gaming systems
- Educational electronics projects
- Interactive microcontroller applications
- Digital timing systems

## 13. Conclusion

The Multi-State Digital Reaction Timer Game successfully demonstrates the application of Arduino programming, digital inputs, LCD interfacing, RGB LED indicators and millisecond timing. It provides an interactive platform for testing reaction speed, calculating scores and detecting premature button presses.

## 14. Simulation

**Simulation Platform:** Wokwi

**Simulation Link:**  : https://wokwi.com/projects/484098856407607297

## 15. Source Code

The complete Arduino source code is provided in the file:

`#include <LiquidCrystal.h>

// LCD: RS, EN, D4, D5, D6, D7
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

// RGB LED pins
const uint8_t RED_PIN   = 9;
const uint8_t GREEN_PIN = 10;
const uint8_t BLUE_PIN  = 8;

// Set to 1 if using a common-anode RGB LED
#define COMMON_ANODE 0

// Buttons
const uint8_t START_PIN = 7;
const uint8_t REACT_PIN = 6;
const uint8_t RESET_PIN = A0;

const unsigned long DEBOUNCE_MS = 50;
const unsigned long MAX_REACTION_MS = 3000;   // CHANGED: was 2000

enum GameState {
  INIT,
  IDLE,
  WAITING,
  REACTION,
  RESULT
};

GameState state = INIT;

struct DebouncedButton {
  uint8_t pin;
  bool stableState;
  bool lastReading;
  unsigned long lastChange;
};

DebouncedButton startButton = {START_PIN, HIGH, HIGH, 0};
DebouncedButton reactButton = {REACT_PIN, HIGH, HIGH, 0};
DebouncedButton resetButton = {RESET_PIN, HIGH, HIGH, 0};

unsigned long stateStart = 0;
unsigned long signalStart = 0;
unsigned long waitDuration = 0;

unsigned int reactionTime = 0;
int lastPoints = 0;
int totalScore = 0;

void setLED(uint8_t r, uint8_t g, uint8_t b) {
#if COMMON_ANODE
  r = 255 - r;
  g = 255 - g;
  b = 255 - b;
#endif
  analogWrite(RED_PIN, r);
  analogWrite(GREEN_PIN, g);
  analogWrite(BLUE_PIN, b);
}

void beginButton(DebouncedButton &button, uint8_t pin) {
  button.pin = pin;
  pinMode(pin, INPUT_PULLUP);
  button.stableState = HIGH;
  button.lastReading = HIGH;
  button.lastChange = millis();
}

// Returns true once, on a debounced press (HIGH to LOW).
// Accepts the press immediately, then ignores bounce for DEBOUNCE_MS.
bool updateButton(DebouncedButton &button) {
  bool reading = digitalRead(button.pin);

  if (reading != button.stableState &&
      (millis() - button.lastChange) >= DEBOUNCE_MS) {
    button.stableState = reading;
    button.lastChange = millis();

    if (reading == LOW) {
      return true;     // valid press
    }
  }
  return false;
}


// CHANGED: more forgiving scoring bands
int scoreFor(unsigned int ms) {
  if (ms <= 300) return 100;
  if (ms <= 400) return 90;
  if (ms <= 500) return 75;
  if (ms <= 700) return 60;
  if (ms <= 1000) return 40;
  if (ms <= 1500) return 20;
  return 5;
}

void showIdle() {
  state = IDLE;
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Press START");
  lcd.setCursor(0, 1);
  lcd.print("Score: ");
  lcd.print(totalScore);
  setLED(0, 0, 255);       // Blue = idle
}

void startRound() {
  state = WAITING;
  waitDuration = random(2000, 5001);  // 2000 to 5000 ms
  stateStart = millis();

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Wait for GREEN");
  lcd.setCursor(0, 1);
  lcd.print("Don't press!");
  setLED(255, 0, 0);       // Red = wait
}

void beginReaction() {
  state = REACTION;
  signalStart = millis();

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("PRESS NOW!");
  lcd.setCursor(0, 1);
  lcd.print("Score: ");
  lcd.print(totalScore);
  setLED(0, 255, 0);       // Green = react
}

void finishRound(unsigned long elapsed) {
  reactionTime = (unsigned int)elapsed;
  lastPoints = scoreFor(reactionTime);
  totalScore += lastPoints;
  state = RESULT;

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Time: ");
  lcd.print(reactionTime);
  lcd.print(" ms");

  lcd.setCursor(0, 1);
  lcd.print("+");
  lcd.print(lastPoints);
  lcd.print(" Total:");
  lcd.print(totalScore);

  setLED(0, 0, 255);       // Blue = result
}

void prematurePress() {
  state = RESULT;
  lastPoints = 0;

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Too soon!");
  lcd.setCursor(0, 1);
  lcd.print("No points");
  setLED(255, 0, 0);       // Red = error
}

void reactionTimeout() {
  state = RESULT;
  lastPoints = 0;

  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Too slow!");
  lcd.setCursor(0, 1);
  lcd.print("No points");
  setLED(255, 0, 0);       // Red = error
}

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);

  beginButton(startButton, START_PIN);
  beginButton(reactButton, REACT_PIN);
  beginButton(resetButton, RESET_PIN);

  lcd.begin(16, 2);
  lcd.setCursor(0, 0);
  lcd.print("Reaction Timer");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  setLED(0, 0, 255);

  delay(800);

  randomSeed(analogRead(A5) ^ micros());
  showIdle();
}

void loop() {
  bool startPressed = updateButton(startButton);
  bool reactPressed = updateButton(reactButton);
  bool resetPressed = updateButton(resetButton);

  // Reset total score and return to idle, except during an active reaction.
  if (resetPressed) {
    totalScore = 0;
    if (state != REACTION) {
      showIdle();
    }
  }

  switch (state) {
    case IDLE:
      if (startPressed) {
        startRound();
      }
      break;

    case WAITING:
      if (reactPressed) {
        prematurePress();       // Pressed before green
      } else if (millis() - stateStart >= waitDuration) {
        beginReaction();
      }
      break;

    case REACTION:
      if (reactPressed) {
        unsigned long elapsed = millis() - signalStart;
        finishRound(elapsed);
      } else if (millis() - signalStart > MAX_REACTION_MS) {
        reactionTimeout();
      }
      break;

    case RESULT:
      if (startPressed) {
        startRound();
      }
      break;

    default:
      showIdle();
      break;
  }
}`
