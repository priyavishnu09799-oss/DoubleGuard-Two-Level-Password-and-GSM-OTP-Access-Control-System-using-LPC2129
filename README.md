# DoubleGuard – Smart Door Lock System with Two-Factor Authentication and Temperature Monitoring

## 📌 Project Overview

DoubleGuard is an embedded-based smart security system developed using the LPC2129 microcontroller. It provides two-level authentication using a password and a One-Time Password (OTP) to improve door access security.

The user must first enter a valid 4-digit password through a 4×4 keypad. Once verified, the system generates an OTP and sends it to the registered mobile number through a GSM module. The door unlocks using a servo motor only after successful OTP verification.

Additionally, the system incorporates SPI communication with a temperature sensor to monitor environmental temperature. If the measured temperature exceeds 40°C, the system displays a HIGH TEMPERATURE ALERT to indicate an abnormal temperature condition.

## 🎯 Key Features

- Two-factor authentication using password and GSM-based OTP.
- 4-digit password verification.
- EEPROM-based password storage.
- OTP generation and SMS transmission using the GSM module.
- Automatic door locking and unlocking using a servo motor.
- Three password attempts before system lockout.
- Buzzer alert for incorrect password entries.
- SPI-based temperature sensor communication.
- Real-time temperature monitoring.
- High-temperature alert when the temperature exceeds 40°C.
- LCD display for system status and temperature alerts.

## 🛠️ Hardware Requirements

- LPC2129 Microcontroller
- 4×4 Matrix Keypad
- 24C02 EEPROM
- SIM800C GSM Module
- 16×2 LCD Display
- Servo Motor (SG90)
- Buzzer
- Temperature Sensor
- SPI Communication Interface
- Power Supply

## 💻 Software Requirements

- Embedded C
- Keil µVision 4
- Flash Magic
- Embedded C Programming
- UART Communication
- SPI Communication
- I2C Communication
- PWM

## ⚙️ Working Principle

### 1. Password Authentication
The user enters a 4-digit password using the keypad. The LPC2129 compares it with the password stored in EEPROM.

### 2. GSM OTP Verification
If the password is correct, a random 4-digit OTP is generated and sent to the registered mobile number through the GSM module.

### 3. Door Access Control
The user enters the received OTP. If the OTP is correct, the servo motor unlocks the door for a predefined duration and then locks it automatically.

### 4. Security Alert
If the user enters an incorrect password three times, the system activates the buzzer, locks the keypad temporarily and sends an alert SMS to the registered mobile number.

### 5. Temperature Monitoring
The temperature sensor communicates with the LPC2129 through the SPI interface. The controller reads the temperature value and displays it on the LCD.

If the temperature exceeds 40°C, the system displays:

**HIGH TEMPERATURE ALERT**

This feature provides additional environmental monitoring alongside the door security system.

## 🔌 Communication Protocols

| Protocol | Application |
|---|---|
| UART | GSM communication |
| I2C | EEPROM communication |
| SPI | Temperature sensor communication |
| PWM | Servo motor control |
| GPIO | Keypad, LCD and buzzer control |

## 📊 Applications

- Smart Home Security
- Office Access Control
- Laboratory Security
- Locker Protection
- Temperature Monitoring
- Embedded Security Systems

## 🚀 Future Enhancements

- Mobile application integration.
- IoT-based remote monitoring.
- Temperature data logging.
- Fingerprint or RFID-based authentication.
- Multiple user authentication.
- Temperature threshold customization.

## 🏁 Conclusion

DoubleGuard combines two-factor authentication, GSM-based security alerts, automatic door control and SPI-based temperature monitoring into a single embedded system. The project demonstrates the practical implementation of microcontroller interfacing, communication protocols and real-time embedded system design.
