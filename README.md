# แบบรายงานประจำวันผู้รับจ้าง · จังหวัดสุพรรณบุรี

ฟอร์มกรอกบนมือถือสำหรับผู้รับจ้าง ไม่ต้องล็อกอิน ส่งรายงานให้ผู้ควบคุมงานทาง LINE
ดัดแปลงจาก repo `cm-forms` เหลือเฉพาะโครงการในจังหวัดสุพรรณบุรี 12 โครงการ (เปิดรับรายงาน 11 โครงการ)

## ไฟล์
- `index.html` ฟอร์มผู้รับจ้าง
- `projects.json` รายชื่อโครงการ (`active:false` = ปิดรับรายงาน)
- `console/index.html` คอนโซลผู้ควบคุมงาน: นำเข้าข้อความจาก LINE, ส่งลิงก์ให้ผู้รับจ้าง, แก้รายชื่อโครงการ
- `gas/Code.gs` โค้ด Google Apps Script สำหรับเก็บรายงานลง Google Sheet (ไม่บังคับ)
- `LINKS.md` ลิงก์ของแต่ละโครงการ

## ขึ้นเว็บ (GitHub Pages)
1. สร้าง repo ใหม่แบบ Public เช่น `cm-forms-suphan` แล้วอัปโหลดไฟล์ทั้งหมด (รวม `.nojekyll`)
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save
3. ได้ลิงก์ `https://<ชื่อบัญชี>.github.io/cm-forms-suphan/`
4. แก้ `FORM_BASE` ใน `console/index.html` ให้เป็นลิงก์นี้ (ปุ่ม "ส่ง LINE" ในคอนโซลจะได้ลิงก์ถูก)

## เก็บรายงานลง Google Sheet (ถ้าต้องการ)
ตอนนี้ `SHEET_URL` ใน `index.html` ว่างไว้ รายงานจึงส่งทาง LINE อย่างเดียว ถ้าจะเก็บลงชีต:
1. สร้าง Google Sheet > Extensions > Apps Script > วางโค้ด `gas/Code.gs`
2. Deploy > New deployment > Web app · Execute as: Me · Who has access: Anyone
3. คัดลอก URL ที่ลงท้าย `/exec` ไปใส่ `const SHEET_URL='...'` ใน `index.html`
4. Project Settings > Script properties เพิ่ม `READ_KEY` (รหัสลับสำหรับอ่านรายงาน ห้ามใส่ใน repo)

## ความปลอดภัย
- repo และหน้าเว็บเป็นสาธารณะ ห้ามใส่รายงานจริง ข้อมูลส่วนบุคคล หรือรหัสลับใน repo
- รหัส `k` ในลิงก์กันพิมพ์ผิดเท่านั้น ไม่ใช่รหัสลับ ผู้ควบคุมงานต้องตรวจรายงานก่อนลงระบบ CM ทุกครั้ง
