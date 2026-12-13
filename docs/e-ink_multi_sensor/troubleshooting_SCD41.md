# Throubleshooting the SCD41 module

CAH 2026-12-13

Initial tests with the ESP32 did not work, so isolated testing was performed with an Arduino.

The following test sketch was used, which performs a self-test on the sensor without relying on external libraries:

```C
/*
  SCD41 CO2/Temperature/Humidity sensor testing
  CAH 2026-10-21
  
  Connect the sensor module to power (5V) and SDA/SCL (A4/A5)
*/

#include <Wire.h>

#define SCD41 0x62

bool sendCommand(uint16_t cmd) {
  Wire.beginTransmission(SCD41);
  Wire.write(cmd >> 8);
  Wire.write(cmd & 0xFF);
  return Wire.endTransmission() == 0;
}


bool readWord(uint16_t &value) {
  Serial.println(F("Requesting 3 bytes from 0x62..."));

  uint8_t received = Wire.requestFrom((uint8_t)SCD41,
                                      (uint8_t)3);

  Serial.print(F("Bytes received: "));
  Serial.println(received);

  if (received != 3) {
    while (Wire.available()) Wire.read();
    return false;
  }

  uint8_t msb = Wire.read();
  uint8_t lsb = Wire.read();
  uint8_t crc = Wire.read();

  Serial.print(F("Raw bytes: "));
  Serial.print(msb, HEX);
  Serial.print(' ');
  Serial.print(lsb, HEX);
  Serial.print(' ');
  Serial.println(crc, HEX);

  uint8_t c = 0xFF;
  uint8_t data[2] = {msb, lsb};

  for (uint8_t i = 0; i < 2; i++) {
    c ^= data[i];
    for (uint8_t b = 0; b < 8; b++) {
      if (c & 0x80)
        c = (c << 1) ^ 0x31;
      else
        c <<= 1;
    }
  }

  Serial.print(F("Calculated CRC: "));
  Serial.println(c, HEX);

  if (c != crc) {
    Serial.println(F("CRC MISMATCH"));
    return false;
  }

  value = ((uint16_t)msb << 8) | lsb;
  return true;
}


void setup() {
  Serial.begin(115200);
  Wire.begin();
  delay(1000);

  Serial.println(F("SCD41 self-test"));

  Serial.println(F("Stopping periodic measurement"));
  if (!sendCommand(0x3F86)) {
    Serial.println(F("Stop command failed"));
    return;
  }

  delay(500);

  Serial.println(F("Starting self-test; wait 10 seconds"));
  if (!sendCommand(0x3639)) {
    Serial.println(F("Self-test command failed"));
    return;
  }

  delay(11000);

  Serial.println(F("Requesting self-test result..."));

  uint16_t result;
  if (!readWord(result)) {
    Serial.println(F("Could not read result:"));
    Serial.println(F("No 3-byte response or CRC failure."));
    return;
  }

  Serial.print(F("Self-test result: 0x"));
  Serial.println(result, HEX);

  if (result == 0)
    Serial.println(F("PASS: no malfunction detected"));
  else
    Serial.println(F("FAIL: sensor reports a malfunction"));
}

void loop() {
  // Self-test runs once after startup.
}
```

## Test results

With the module powered by 3.3V the test was not successful, no self-rest result was read back:

```log
SCD41 self-test
Stopping periodic measurement
Starting self-test; wait 10 seconds
Requesting self-test result...
Requesting 3 bytes from 0x62...
Bytes received: 0
Could not read result:
No 3-byte response or CRC failure.
```

After connecting the module to 5V, the first test was unsuccessful, but an error code (0x200) was read back. This code seems to indicate a problem with the power fed to the device.

```log
SCD41 self-test
Stopping periodic measurement
Starting self-test; wait 10 seconds
Requesting self-test result...
Requesting 3 bytes from 0x62...
Bytes received: 3
Raw bytes: 2 0 58
Calculated CRC: 58
Self-test result: 0x200
FAIL: sensor reports a malfunction
```

After disconnecting the Arduino, waiting 1m and trying again, this time the board reported success at least once, though trying to reset it numerous times, most of the time it failed with 0x200:

```log
SCD41 self-test
Stopping periodic measurement
Starting self-test; wait 10 seconds
Requesting self-test result...
Requesting 3 bytes from 0x62...
Bytes received: 3
Raw bytes: 0 0 81
Calculated CRC: 81
Self-test result: 0x0
PASS: no malfunction detected
```

## Power supply issues

Considering that error code 0x200 seems to point to a power suppy issue, I tried mesuring the voltage directly on the module's supply pins. It is stable and reads 5.2v while the module is iddle, but when self-test is performed it drops to 5.0v or sometimes 4.9v, which corroborates the suspicion of a power supply issue.  The module supposedely draws 200mA when performing a read.

Testing the voltage drop when connected to 3.3v showed similar results. Some tests at 3.3v resulted in error 0x200 and not in the failure to read the result code, so it should be possible to supply the module with a good 3v3 power supply and use it successfully with the ESP32.
