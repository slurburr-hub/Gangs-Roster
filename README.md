# Gang Roster — โปรแกรมเช็คชื่อแก๊ง FiveM (Open Source, MIT)

## สร้างไฟล์ .exe บนเครื่องตัวเอง
1. ติดตั้ง Node.js (https://nodejs.org) เวอร์ชัน 18 ขึ้นไป
2. เปิด Terminal / CMD ในโฟลเดอร์นี้ แล้วรัน
   ```
   npm install
   npm start        # ทดลองเปิดโปรแกรมก่อน
   npm run build    # สร้างตัวติดตั้ง .exe
   ```
3. ไฟล์จะอยู่ในโฟลเดอร์ `dist/` (ตัวติดตั้ง Setup .exe และ Portable .exe)

## สร้างผ่าน GitHub (ไม่ต้องลงอะไรในเครื่อง)
อัปโหลดโฟลเดอร์นี้ขึ้น GitHub → แท็บ Actions → "Build Windows exe" → Run workflow
→ ดาวน์โหลดไฟล์ .exe จาก Artifacts

## หมายเหตุ
- ข้อมูลเก็บในเครื่อง (ไม่ต้องใช้เน็ต) ใช้ปุ่ม "สำรองข้อมูล" ในโปรแกรมเพื่อเก็บ/ย้ายข้อมูล
- ไฟล์ exe ที่ไม่ได้ code-signing อาจมี Windows SmartScreen เตือน กด "More info → Run anyway"
- แก้โค้ดหน้าตาโปรแกรมได้ที่ `index.html`
