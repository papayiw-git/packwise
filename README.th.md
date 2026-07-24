# Packwise

[English](README.md)

Packwise คือ Prototype เว็บแอปสำหรับช่วยจัดกระเป๋าก่อนเดินทาง ผู้ใช้กรอกปลายทาง วันที่เดินทาง และกิจกรรม จากนั้นแอปจะสร้างเช็กลิสต์เป็นหมวดหมู่โดยอิงจากข้อมูลสภาพอากาศตัวอย่างที่ฝังอยู่ในไฟล์และกฎของแต่ละกิจกรรม ตัวแอปออกแบบแบบ mobile-first สำหรับต่อยอดเป็น PWA และรันได้จากไฟล์ Design Component เดียวในเบราว์เซอร์

> Internal idea key: PackListSmart ชื่อผลิตภัณฑ์ที่ใช้ใน UI และ repo คือ Packwise

## สิ่งที่ใช้งานได้ใน Prototype

- Onboarding สามขั้นตอนสำหรับอธิบาย flow การจัดกระเป๋า
- Login และ Register แบบ mock พร้อมบันทึกสถานะในเครื่อง
- Dashboard ที่แสดงทริปถัดไป ความคืบหน้า ทริปที่บันทึก เทมเพลต และ empty state
- Flow สร้างทริปจากปลายทาง วันที่ กิจกรรม และหน้า preview เช็กลิสต์
- Checklist แยกหมวดเอกสาร เสื้อผ้า อุปกรณ์ตามอากาศ ของใช้ส่วนตัว อิเล็กทรอนิกส์ กิจกรรม และรายการที่เพิ่มเอง
- ติ๊กของที่แพ็กแล้ว เพิ่มรายการเอง แก้ไขทริป และบันทึกเป็นเทมเพลต
- สลับภาษาไทยและอังกฤษใน UI
- ตั้งค่าหน่วย Celsius และ Fahrenheit
- Toggle แจ้งเตือนก่อนเดินทางและ toast ทดสอบแจ้งเตือนแบบ mock
- Empty state และหน้าข้อผิดพลาดแบบ 404

## Logic สภาพอากาศ

Prototype นี้ยังไม่ได้เชื่อมต่อ weather API จริง ไฟล์ `Packwise.dc.html` มีข้อมูลปลายทางตัวอย่างในเครื่อง เช่น Chiang Mai, Phuket, Tokyo, Bangkok, Pai, Koh Samui, Osaka และ fallback สำหรับปลายทางอื่น ระบบจะปรับรายการของที่ต้องแพ็กตามอากาศหนาว อากาศเย็น อากาศร้อน โอกาสฝน ทริปต่างประเทศ และกิจกรรม เช่น ทะเล เดินป่า เมือง ธุรกิจ แคมป์ปิ้ง และทริปกิน

## Screenshots

![Packwise design overview](screenshots/packwise-design-overview-th.png)

| หน้าจอแอป | ดีไซน์อีกทิศทาง |
| --- | --- |
| ![Packwise onboarding](screenshots/packwise-onboarding-th.png) | ![Packwise sunset overview](screenshots/packwise-design-overview-sunset-th.png) |

## ไฟล์ในโปรเจกต์

- `Packwise.dc.html` คือ Prototype ที่ใช้งานได้ มี UI ข้อมูลตัวอย่าง และ logic ของแอป
- `Packwise Overview.dc.html` คือภาพรวมหลายหน้าจอสำหรับ handoff
- `support.js` คือ runtime ของ Design Component
- `screenshots/` เก็บภาพประกอบเอกสารโดยใช้ชื่อไฟล์ขึ้นต้นด้วย app name

## วิธีรัน

เปิด `Packwise.dc.html` ในเบราว์เซอร์สมัยใหม่ได้ทันที ไม่ต้อง build

Prototype บันทึกทริป เทมเพลต ภาษา หน่วยอุณหภูมิ สถานะแจ้งเตือน และผู้ใช้ mock ใน `localStorage`

## Handoff Notes

- เปลี่ยน lookup `DEST` ในเครื่องเป็น forecast service จริงก่อนใช้งานจริง
- เปลี่ยน auth mock เป็นระบบบัญชีจริง
- เพิ่ม web app manifest และ service worker สำหรับการติดตั้งและการแจ้งเตือนจริง
- ใช้กฎสร้างเช็กลิสต์ปัจจุบันเป็นฐานสำหรับ packing engine เวอร์ชัน production

## ข้อจำกัด

- ข้อมูลสภาพอากาศเป็น sample data ในเครื่อง ไม่ใช่ forecast สด
- Authentication และ notification เป็น mock
- ยังไม่มีการตั้งเวลาหรือส่ง push notification จริง
- Layout ออกแบบหลักสำหรับ mobile frame กว้าง 390px และปรับขนาดได้บนหน้าจอกว้าง
