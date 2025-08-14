# Lab 7-1: Local Component Demo

## คำอธิบาย
การทดลองนี้แสดงการใช้งาน component ที่มีอยู่ในโฟลเดอร์ `components/Sensors/` ของ project


## สรุปคำสั่งที่ใช้ และผลลัพธ์ที่ได้

### สร้างโฟลเดอร์หลัก components
mkdir -p components/Sensors

mkdir -p components/Display

### สร้างไฟล์สำหรับ Sensors
touch components/Sensors/CMakeLists.txt

touch components/Sensors/sensor.h

touch components/Sensors/sensor.c

### สร้างไฟล์สำหรับ Display
touch components/Display/CMakeLists.txt

touch components/Display/display.h

touch components/Display/display.c


คำสั่งที่ใช้ build - idf.py build

คำสั่งที่ใช้ดูผลลัพธ์ idf.py qemu monitor

### ผลลัพธ์ที่ได้
![Image](/picture/lab7-1.png)
