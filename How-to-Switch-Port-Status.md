The following example shows how to use ShiftRegister library to switch SN74HC595N's port status. This is a simple example about how to setup and use our library to switch port's status. It's important that the pins are connected correctly. 


```cpp
#include <ShiftRegister.h>

#define BAUD_RATE 115200 //NodeMCU

// ===== NodeMCU Pin configuration =====
#define dataPin   5
#define latchPin   4
#define clockPin  14

// ===== Shift Register =====
const static int bits = 8;
ShiftRegister sr(dataPin, latchPin, clockPin, bits);

int port=0;

void setup() {
  Serial.begin(BAUD_RATE);
  bool state = FALSE;
}

void loop() {
  state = !state;
  Serial.println(state);
  sr.setPinState(port, (state==TRUE) ? HIGH : LOW);
  delay(10000);
}
```