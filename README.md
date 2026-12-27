# Arduino Uno R3 + L293D DC Motor Control

This repository is a practical reference for controlling small brushed DC motors with an Arduino Uno R3 and an L293D motor driver.

It covers wiring, motor direction, PWM speed control, power connections, example code, testing, and troubleshooting.

## What the L293D does

An Arduino pin should not be used to drive a typical DC motor directly. The L293D sits between the Arduino and the motors and handles the motor-driving side of the circuit.

It provides two motor channels with direction control and enable inputs. The exact current capability depends on the L293D variant and operating conditions, so the motor and power source must remain within the driver's ratings.

## Parts

- Arduino Uno R3
- L293D motor driver IC or compatible module
- 2 small brushed DC motors
- Suitable motor battery or DC supply
- Breadboard or robot chassis
- Jumper wires
- Optional decoupling capacitors

## Basic connections

The following arrangement uses the classic 16-pin L293D IC:

| L293D pin/function | Connection |
|---|---|
| 1 - EN1 | Arduino PWM pin 5 |
| 2 - IN1 | Arduino pin 8 |
| 7 - IN2 | Arduino pin 9 |
| 3, 6 - OUT1/OUT2 | Left motor |
| 9 - EN2 | Arduino PWM pin 6 |
| 10 - IN3 | Arduino pin 10 |
| 15 - IN4 | Arduino pin 11 |
| 11, 14 - OUT3/OUT4 | Right motor |
| 16 - VCC1 | Arduino 5 V logic supply |
| 8 - VCC2 | Motor supply |
| 4, 5, 12, 13 - GND | Common ground |

Use a motor supply appropriate for the motors. Do not assume that the Arduino 5 V rail is suitable for powering the motors.

For an L293D breakout or module, follow the labels on that specific board because its terminal layout can differ from the bare IC.

## Why the enable pins matter

The enable pins control whether each motor channel is active. They can also receive PWM from the Arduino for basic speed control.

A higher PWM duty cycle generally gives the motor more average drive power, although actual motor speed is also affected by load, friction, battery voltage, and motor characteristics.

## Direction control

For a typical channel:

| IN1 | IN2 | Typical result |
|---:|---:|---|
| LOW | LOW | Stop/coast depending on driver state |
| HIGH | LOW | Direction A |
| LOW | HIGH | Direction B |
| HIGH | HIGH | Brake behavior depending on driver state |

The physical direction also depends on motor polarity. Swap the motor leads if the required direction is reversed.

## Example Arduino sketch

This example controls two motors and uses PWM on the enable pins.

```cpp
const int EN_LEFT = 5;
const int IN1_LEFT = 8;
const int IN2_LEFT = 9;

const int EN_RIGHT = 6;
const int IN1_RIGHT = 10;
const int IN2_RIGHT = 11;

void setLeftMotor(int speedValue) {
  speedValue = constrain(speedValue, -255, 255);

  if (speedValue > 0) {
    digitalWrite(IN1_LEFT, HIGH);
    digitalWrite(IN2_LEFT, LOW);
  } else if (speedValue < 0) {
    digitalWrite(IN1_LEFT, LOW);
    digitalWrite(IN2_LEFT, HIGH);
  } else {
    digitalWrite(IN1_LEFT, LOW);
    digitalWrite(IN2_LEFT, LOW);
  }

  analogWrite(EN_LEFT, abs(speedValue));
}

void setRightMotor(int speedValue) {
  speedValue = constrain(speedValue, -255, 255);

  if (speedValue > 0) {
    digitalWrite(IN1_RIGHT, HIGH);
    digitalWrite(IN2_RIGHT, LOW);
  } else if (speedValue < 0) {
    digitalWrite(IN1_RIGHT, LOW);
    digitalWrite(IN2_RIGHT, HIGH);
  } else {
    digitalWrite(IN1_RIGHT, LOW);
    digitalWrite(IN2_RIGHT, LOW);
  }

  analogWrite(EN_RIGHT, abs(speedValue));
}

void stopMotors() {
  setLeftMotor(0);
  setRightMotor(0);
}

void setup() {
  pinMode(EN_LEFT, OUTPUT);
  pinMode(IN1_LEFT, OUTPUT);
  pinMode(IN2_LEFT, OUTPUT);

  pinMode(EN_RIGHT, OUTPUT);
  pinMode(IN1_RIGHT, OUTPUT);
  pinMode(IN2_RIGHT, OUTPUT);

  stopMotors();
}

void loop() {
  setLeftMotor(180);
  setRightMotor(180);
  delay(2000);

  stopMotors();
  delay(1000);

  setLeftMotor(-180);
  setRightMotor(-180);
  delay(2000);

  stopMotors();
  delay(1000);
}
```

## Test one motor at a time

Before using both motors in a robot:

1. Disconnect the second motor.
2. Verify the common ground.
3. Verify the motor supply.
4. Test forward direction.
5. Test reverse direction.
6. Test PWM at a moderate value.
7. Repeat with the second motor.

Testing a single channel first makes wiring problems easier to isolate.

## Power and noise considerations

DC motors can produce electrical noise and current spikes, especially when starting or changing direction.

Good practices include using a motor supply that can provide the required current, connecting Arduino ground and L293D ground together, keeping motor wiring away from sensitive sensor wiring where practical, and using suitable decoupling capacitors when needed.

Never power a motor directly from an Arduino I/O pin. If the Arduino resets when a motor starts, investigate supply voltage drops, grounding, and electrical noise.

## Troubleshooting

### Motor does not move

Check the motor supply, common ground, enable pin, input wiring, and motor connections.

### Motor only moves in one direction

Check both direction inputs for that channel and verify that both are configured as Arduino outputs.

### PWM has no effect

Make sure the enable pin is connected to a PWM-capable Arduino pin and that the sketch uses `analogWrite()` on that pin.

### Arduino resets when a motor starts

The motor current may be pulling down the supply voltage or creating electrical noise. Use a suitable power source and improve the power and grounding arrangement.

### Motors run at different speeds

Small DC motors are rarely identical. Differences in friction, load, wheel alignment, battery voltage, and motor construction can cause different speeds. Robot projects can compensate with slightly different PWM values.

## Common robotics applications

This setup can be used as the drive section of two-wheel robot cars, line follower robots, obstacle avoiding robots, small conveyor mechanisms, and mobile Arduino platforms.

For a related step-by-step explanation of the same topic, see the Vayuyaan guide:

**[Control DC Motors with Arduino Uno R3 and L293D](https://vayuyaan.com/blog/control-dc-motors-with-arduino-uno-r3-and-l293d/)**

The guide provides additional background on the circuit, driver behavior, and practical setup.

## Related motor-driver reference

For a comparison of common Arduino motor-driver options and their use cases, see the [motor-driver guide on GitHub Pages](https://vayuyaan13.github.io/vayuyaan/motor-drivers/).

## Important note

The wiring above assumes a classic L293D IC pinout. If you are using an L293D breakout or motor-driver module, use its labels and documentation.

Verify the motor voltage and driver ratings before connecting power.

## License

This project is released under the MIT License.
