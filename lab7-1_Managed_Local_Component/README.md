## คำอธิบาย
การทดลองนี้แสดงการใช้งาน component ที่มีอยู่ในโฟลเดอร์ `components/Sensors/` ของ project


## สรุปคำสั่งที่ใช้ และผลลัพธ์ที่ได้
คำสั่งที่ใช้
ใช้งาน Docker Container
docker-compose up -d
docker exec -it esp32-lab7 bash

ตั้งค่า Environment
. $IDF_PATH/export.sh

build project
cd lab7-1_Managed_Local_Component
idf.py set-target esp32
idf.py build

Flash และ Monitor
idf.py qemu monitor


ผลลัพธ์ที่ได้ดังนี้
![alt text](image.png)