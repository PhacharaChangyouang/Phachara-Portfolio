# Phachara — Personal Portfolio

เว็บไซต์ Portfolio ไทย/อังกฤษ สำหรับนำเสนอผลงานด้าน Software Engineering ของพชร จันทร์ยวง ให้อาจารย์และผู้สรรหาบุคลากรเข้าชม

**บทบาท:** พัฒนาเว็บไซต์ Portfolio, Responsive UI, ระบบสลับภาษาและหน้ารายละเอียดผลงาน

**เทคโนโลยี:** HTML, CSS, JavaScript, SVG, Google Fonts, Vercel (Static Hosting)

**เว็บไซต์:** [phacharaportfolio.vercel.app](https://phacharaportfolio.vercel.app/)

## ผลงานที่นำเสนอ

### AHA — Elderly Health Assistant

![ภาพหน้าเว็บไซต์ AHA](docs/portfolio/aha-landing.webp)

โครงการทีมระหว่างเรียนสำหรับแจ้งเตือนยาและเชื่อมโยงผู้ดูแล ใช้ Next.js, React, Node.js, TypeScript และ PostgreSQL; รับผิดชอบ Full-stack และโครงสร้างพื้นฐานร่วมกับทีม

- [ซอร์สสำหรับรายวิชาและวิธีรัน](https://github.com/PhacharaChangyouang/AHA-T09)
- [เว็บไซต์ AHA](https://ahahealth.online/)

### Visionary Art Thailand

![ภาพหน้าเว็บไซต์นิทรรศการ](docs/portfolio/visionary-landing.webp)

เว็บไซต์ประชาสัมพันธ์นิทรรศการและนำเสนอศิลปิน/ผลงานด้วย Astro, React และ TypeScript; รับผิดชอบ UI/UX, Content Integration, Responsive Design และ Deployment

- [เว็บไซต์นิทรรศการ](https://visionaryartthailand.com/)
- กรณีศึกษางานลูกค้า: ซอร์สโค้ดและข้อมูลภายในยังเป็น Private และไม่รวมอยู่ใน repository นี้

ภาพทั้งสองเป็นภาพหน้าจอผลงานที่เผยแพร่อยู่แล้วใน Portfolio ไม่ใช่ภาพจับสดหรือภาพหน้าจอหน้า Portfolio เอง สิทธิ์งานศิลปะและภาพเป็นของเจ้าของเดิม.

## Local preview
```bash
git clone https://github.com/PhacharaChangyouang/Phachara-Portfolio.git
cd Phachara-Portfolio
python -m http.server 8080
```

เปิด http://localhost:8080 หรือเปิด `index.html` โดยตรง ไม่ต้องติดตั้ง dependency หรือใส่ secrets. ตรวจเมนู การสลับภาษา การเปิดรายละเอียดผลงาน และ Responsive Layout ในเบราว์เซอร์.

## Vercel
Import this repository as a static site (Framework Preset: Other, Build Command: blank, Output Directory: `.`). No environment variables required.

## Privacy and deployment
Only curated public descriptions and images are included. AHA private repositories are not published. Deployment is intentionally not performed in this version.
