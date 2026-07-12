/*
 * ============================================================================
 *  Automated Plant Watering System
 * ============================================================================
 *  Board:    Arduino Uno
 *  Sensor:   Capacitive Soil Moisture Sensor (analog output)
 *  Actuator: 5V submersible water pump, switched via a 5V relay module
 *
 *  Overview
 *  --------
 *  This firmware implements closed-loop irrigation control. It reads a
 *  capacitive soil moisture sensor, maps the raw analog value onto a
 *  calibrated 0-100% moisture scale using dry/wet reference points captured
 *  during calibration, and drives a relay-isolated pump only when the soil
 *  falls below a configurable threshold. A hysteresis band and a maximum
 *  watering duration prevent pump chatter and overwatering.
 *
 *  Wiring
 *  ------
 *  Soil sensor AOUT -> A0
 *  Soil sensor VCC  -> 5V   (see README for powering the sensor from a
 *                            digital pin to reduce electrode corrosion)
 *  Soil sensor GND  -> GND
 *  Relay IN         -> D7
 *  Relay VCC        -> 5V
 *  Relay GND        -> GND
 *  Pump             -> wired through relay COM/NO to its own power supply
 *                      (see README for the isolated pump power stage)
 *
 *  Author: [Your Name]
 *  License: MIT
 * ============================================================================
 */

#include <Arduino.h>

// ---------------------------------------------------------------------------
// Pin assignments
// ---------------------------------------------------------------------------
const uint8_t SOIL_SENSOR_PIN = A0;
const uint8_t RELAY_PIN       = 7;
const uint8_t STATUS_LED_PIN  = LED_BUILTIN;

// ---------------------------------------------------------------------------
// Relay logic level
// Many low-cost relay modules are active-LOW (a LOW signal energizes the
// relay coil). Set this to match your specific module.
// ---------------------------------------------------------------------------
const bool RELAY_ACTIVE_LOW = true;

// ---------------------------------------------------------------------------
// Calibration constants
// -------------------------------------------------------------------------
// Fill these in using the calibration procedure described in the README:
//   1. Suspend the sensor in open air / bone-dry soil -> record analog value
//   2. Submerge the sensor in water / fully saturated soil -> record value
// Capacitive sensors typically read HIGHER when dry and LOWER when wet.
// ---------------------------------------------------------------------------
const int RAW_DRY_VALUE = 750;   // Example: reading in dry soil
const int RAW_WET_VALUE = 320;   // Example: reading in fully saturated soil

// ---------------------------------------------------------------------------
// Control thresholds (percent moisture, 0 = bone dry, 100 = saturated)
// ---------------------------------------------------------------------------
const float MOISTURE_LOW_THRESHOLD  = 30.0;  // Pump turns ON at/below this
const float MOISTURE_HIGH_THRESHOLD = 45.0;  // Pump turns OFF at/above this
                                              // (gap = hysteresis band)

// ---------------------------------------------------------------------------
// Timing / safety
// ---------------------------------------------------------------------------
const unsigned long SENSOR_READ_INTERVAL_MS = 5000;    // how often to sample
const unsigned long MAX_PUMP_RUNTIME_MS     = 15000;   // safety cutoff per cycle
const unsigned long PUMP_COOLDOWN_MS        = 60000;   // min time between runs
const uint8_t       SENSOR_SAMPLE_COUNT     = 10;      // averaging window

// ---------------------------------------------------------------------------
// State
// ---------------------------------------------------------------------------
unsigned long lastReadTime      = 0;
unsigned long pumpStartTime     = 0;
unsigned long pumpStopTime      = 0;
bool          pumpIsRunning     = false;

void setup() {
  Serial.begin(9600);

  pinMode(RELAY_PIN, OUTPUT);
  pinMode(STATUS_LED_PIN, OUTPUT);
  setPump(false);

  Serial.println(F("=== Automated Plant Watering System ==="));
  Serial.println(F("Booting..."));
}

void loop() {
  unsigned long now = millis();

  if (now - lastReadTime >= SENSOR_READ_INTERVAL_MS) {
    lastReadTime = now;

    int   rawValue      = readAveragedSensor();
    float moisturePct   = rawToMoisturePercent(rawValue);

    Serial.print(F("Raw: "));
    Serial.print(rawValue);
    Serial.print(F("  Moisture: "));
    Serial.print(moisturePct, 1);
    Serial.print(F("%  Pump: "));
    Serial.println(pumpIsRunning ? F("ON") : F("OFF"));

    evaluateIrrigation(moisturePct, now);
  }

  // Independent safety check every loop iteration, not just on sensor reads.
  enforcePumpSafety(now);
}

// ---------------------------------------------------------------------------
// Reads the sensor SENSOR_SAMPLE_COUNT times and returns the average.
// Averaging reduces noise from a single capacitive reading.
// ---------------------------------------------------------------------------
int readAveragedSensor() {
  long sum = 0;
  for (uint8_t i = 0; i < SENSOR_SAMPLE_COUNT; i++) {
    sum += analogRead(SOIL_SENSOR_PIN);
    delay(10);
  }
  return sum / SENSOR_SAMPLE_COUNT;
}

// ---------------------------------------------------------------------------
// Maps a raw analog reading onto a 0-100% moisture scale using the
// calibrated dry/wet endpoints. Clamps output to [0, 100].
// ---------------------------------------------------------------------------
float rawToMoisturePercent(int rawValue) {
  float pct = map(rawValue, RAW_DRY_VALUE, RAW_WET_VALUE, 0, 100);
  if (pct < 0)   pct = 0;
  if (pct > 100) pct = 100;
  return pct;
}

// ---------------------------------------------------------------------------
// Core closed-loop decision: start the pump when moisture drops to/below
// the low threshold, stop it once it rises to/above the high threshold.
// The gap between thresholds is the hysteresis band that prevents rapid
// on/off cycling ("chattering") right at a single trigger point.
// ---------------------------------------------------------------------------
void evaluateIrrigation(float moisturePct, unsigned long now) {
  bool cooldownElapsed = (now - pumpStopTime) >= PUMP_COOLDOWN_MS;

  if (!pumpIsRunning &&
      moisturePct <= MOISTURE_LOW_THRESHOLD &&
      cooldownElapsed) {
    startPump(now);
  } else if (pumpIsRunning && moisturePct >= MOISTURE_HIGH_THRESHOLD) {
    stopPump(now);
  }
}

// ---------------------------------------------------------------------------
// Enforces the maximum single-cycle pump runtime regardless of sensor
// state, protecting against a stuck sensor, wiring fault, or bad reading
// causing continuous pump operation and overwatering/flooding.
// ---------------------------------------------------------------------------
void enforcePumpSafety(unsigned long now) {
  if (pumpIsRunning && (now - pumpStartTime >= MAX_PUMP_RUNTIME_MS)) {
    Serial.println(F("Safety cutoff: max pump runtime reached."));
    stopPump(now);
  }
}

void startPump(unsigned long now) {
  pumpIsRunning = true;
  pumpStartTime = now;
  setPump(true);
  Serial.println(F(">>> Pump ON"));
}

void stopPump(unsigned long now) {
  pumpIsRunning = false;
  pumpStopTime = now;
  setPump(false);
  Serial.println(F(">>> Pump OFF"));
}

// ---------------------------------------------------------------------------
// Drives the relay pin, respecting whether the relay module is active-LOW
// or active-HIGH, and mirrors pump state on the onboard LED for at-a-glance
// status without needing the Serial Monitor open.
// ---------------------------------------------------------------------------
void setPump(bool on) {
  bool signalLevel = RELAY_ACTIVE_LOW ? !on : on;
  digitalWrite(RELAY_PIN, signalLevel ? HIGH : LOW);
  digitalWrite(STATUS_LED_PIN, on ? HIGH : LOW);
}
