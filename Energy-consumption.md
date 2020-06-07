
Here is my thoughts about how to reduce energy consumption.

# Concept
I need to read all data from all sensors by ulp coprocessor, while main processor is in deep sleep. Ulp coprocessor has i2c interface and I need to use i2c sensors.
I can run ulp program once at start and this program should read all data in RTC slow memory. Once some amount of data stored in RTC SLOW MEMORY main esp32 processor should wake up and store it on SPI flash. As I can assume, I can't read big amount of samples because MAX30100 stored raw samples data for heart bits (not counter), but esp32 have only 8kb slow memory. (i have only - MAX30100/MAX30102 and can't change it, until 

# possible problems using ULP
- I need use only special RTC PINS for reading data from sensors, it means I need to use non standart i2c pins
- I need to separate sensor logic from display (if I use i2c display)
- can i write small asm code for 5 sensors

# Progress
- calculate energy consumption via INA219 (all most ready)
- read step counter 
- read body temperature 
- read DS3231
- read pulse data