## About the Project
Welcome to the Alarm clock wiki!

This Arduino project utilizes a DS1307 RTC module connected via I2C to track time and manage alarms stored on a MicroSD card. A buzzer is employed for alarm notifications. The system reads alarm times from a file on the SD card, triggering alarms based on predefined schedules. It includes provisions for handling weekends and provides flexibility for setting alarm times with different intervals. Additionally, it ensures accurate timekeeping by adjusting the RTC to the compile time if necessary. The hardware components used include an Arduino Nano, a MicroSD card adapter, and a Tiny RTC I2C module.

**This Alarm clock was created with an educational purpose.**