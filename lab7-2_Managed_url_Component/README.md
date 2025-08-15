# Lab 7-2: Managed Component from GitHub URL Demo

## คำอธิบาย
การทดลองนี้แสดงการใช้งาน managed component จาก GitHub Repository
ใช้ `Sensors` component จาก https://github.com/APPLICATIONS-OF-MICROCONTROLLERS/Lab7_Components

## ผลลัพธ์ที่คาดหวัง
- แสดงข้อความการเริ่มต้น sensor จาก GitHub component
- แสดงข้อมูล temperature และ humidity ทุก 4 วินาที
- แสดงสถานะการทำงานของ sensor
- แสดงแหล่งที่มาของ component (GitHub Repository)

## ความแตกต่างจาก Lab 7-1
- Lab 7-1: ใช้ local component (ในเครื่อง)
- Lab 7-2: ใช้ managed component จาก GitHub URL

Lab 7-1: ใช้ Local Component ซึ่งหมายถึง source code ของ component ทั้งหมดอยู่ภายในเครื่องของผู้ใช้งานเอง
ตัวอย่าง: โฟลเดอร์ components/Sensors/ และ components/Display/
การแก้ไข component ทำได้โดยตรงในเครื่อง

Lab 7-2: ใช้ Managed Component จาก GitHub URL
ระบบจะดึง component มาจาก repository บน GitHub โดยอัตโนมัติ
ตัวอย่าง path ของ source: ./managed_components/lab7_components/Sensors/sensor.c
ข้อดี: ไม่ต้องจัดเก็บ source ในเครื่องเอง สามารถใช้ component เดียวกันกับโปรเจกต์หลายเครื่อง

เหมาะสำหรับการทดลองหรือพัฒนาเฉพาะเครื่อง
## การใช้งาน
1. เข้าไปในโฟลเดอร์ lab7-2_Managed_url_Component
2. รันคำสั่ง `idf.py build` (จะดาวน์โหลด component จาก GitHub อัตโนมัติ)
3. ทดสอบด้วย QEMU

ผลลัพธ์ที่ได้
![alt text](image.png)

ผลลัพธ์ที่ได้จากการนำใบงาน6 มาใช้
![alt text](image-1.png)
Loop ต่อไปก็จะวนแบบเดียวกับ Lab7-1 แต่ใช้ managed component จาก GitHub

แสดงผล Sensor + Display เหมือน Lab7-1