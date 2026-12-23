# FinalProjectFrontend-DevInit // # Personal Information Management App


เว็บแอปสำหรับจัดการงาน จดโน้ต และวางแผนแต่ละวันบนปฏิทิน ใช้ได้ทั้งบนมือถือและคอมพิวเตอร์โดยไม่ต้องสมัครบัญชี เลือกธีมสว่างหรือมืดได้จากแถบเมนู

| <img src="./Personal%20Information%20Management%20App/src/assets/tasks.svg" width="150" alt=""><br>To-Do List | <img src="./Personal%20Information%20Management%20App/src/assets/notes.svg" width="150" alt=""><br>Daily Note | <img src="./Personal%20Information%20Management%20App/src/assets/schedule.svg" width="150" alt=""><br>Calendar |
| :---: | :---: | :---: |
| เพิ่ม แก้ไข และลบงาน โดยงานล่าสุดอยู่ด้านบน | จดข้อความสั้น ๆ ดูโน้ตเป็นการ์ด และลบเมื่อไม่ต้องการแล้ว | เลือกวันหรือเวลาเพื่อเพิ่มกิจกรรมครั้งละ 1 ชั่วโมง ดูได้ทั้งแบบเดือน สัปดาห์ วัน และรายการ |

> [!IMPORTANT]
> งาน โน้ต และธีมจะเก็บไว้ใน `localStorage` ของเบราว์เซอร์ที่ใช้งาน ข้อมูลจึงไม่ซิงก์ข้ามอุปกรณ์ และจะหายเมื่อล้างข้อมูลเว็บไซต์ ส่วน **กิจกรรมในปฏิทินจะหายเมื่อรีเฟรชหรือออกจากหน้าปฏิทิน**

## เริ่มใช้งานบนเครื่อง

เตรียม Git และ Node.js พร้อม npm โดยโปรเจกต์นี้ทดสอบด้วย Node.js 24 และ npm 11

```sh
git clone https://github.com/Arthitphk/FinalProjectFrontend-DevInit.git
# FinalProjectFrontend-DevInit
cd FinalProjectFrontend-DevInit
cd "Personal Information Management App"
npm ci
npm run dev
```

เปิด URL ที่ Vite แสดงในเทอร์มินัล โดยปกติคือ [http://localhost:5173](http://localhost:5173) แอปทำงานในเบราว์เซอร์ได้เลยโดยไม่ต้องตั้งค่าเซิร์ฟเวอร์ API หรือฐานข้อมูล

## คำสั่งสำหรับพัฒนา

รันคำสั่งในโฟลเดอร์ [Personal Information Management App](./Personal%20Information%20Management%20App) ซึ่งมีไฟล์ `package.json`

| คำสั่ง | การใช้งาน |
| --- | --- |
| `npm run dev` | เปิดเซิร์ฟเวอร์สำหรับพัฒนา |
| `npm test` | รัน Vitest และทดสอบซ้ำเมื่อไฟล์เปลี่ยน |
| `npm test -- --run` | รันชุดทดสอบหนึ่งรอบแล้วจบการทำงาน |
| `npm run lint` | ตรวจโค้ดด้วย ESLint |
| `npm run build` | สร้างไฟล์สำหรับเผยแพร่ใน `dist/` |
| `npm run preview` | เปิดดูผลลัพธ์บนเครื่องหลังจากบิลด์แล้ว |
