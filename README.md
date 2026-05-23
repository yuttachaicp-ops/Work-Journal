# Work Journal — PWA บันทึกการทำงานประจำวัน

แอปบันทึกงานแบบ Progressive Web App ที่ติดตั้งบนคอมและมือถือได้
ข้อมูลเก็บใน SQLite และ sync ผ่าน Railway (cloud)

---

## 🚀 วิธีติดตั้งและรัน (ขั้นตอนทีละขั้น)

### ขั้นตอนที่ 1 — ติดตั้ง Node.js

ดาวน์โหลดจาก https://nodejs.org และเลือก LTS version

ตรวจสอบว่าติดตั้งสำเร็จ:
```bash
node -v   # ควรได้ v18 ขึ้นไป
npm -v
```

### ขั้นตอนที่ 2 — ติดตั้ง dependencies

```bash
cd workjournal
npm install
```

### ขั้นตอนที่ 3 — สร้างฐานข้อมูล

```bash
npx prisma db push
```

### ขั้นตอนที่ 4 — รันในเครื่อง

```bash
npm run dev
```

เปิด http://localhost:3000 ในเบราว์เซอร์

---

## 📱 วิธีติดตั้งเป็นแอปบนมือถือ (PWA)

### iPhone / iPad
1. Deploy ขึ้น Railway ก่อน (ดูด้านล่าง)
2. เปิด URL ของแอปใน **Safari**
3. กด Share → **Add to Home Screen**
4. แอปจะปรากฏบน Home Screen เหมือนแอปปกติ

### Android
1. Deploy ขึ้น Railway ก่อน
2. เปิด URL ใน **Chrome**
3. กดเมนู 3 จุด → **Install app** หรือ **Add to Home Screen**

---

## ☁️ Deploy บน Railway (ฟรี)

Railway ให้บริการฟรีพร้อม SQLite database ไม่ต้องจ่ายเงิน

### ขั้นตอน

**1. สร้างบัญชี Railway**
ไปที่ https://railway.app และ Sign up ด้วย GitHub

**2. Push โค้ดขึ้น GitHub**
```bash
git init
git add .
git commit -m "first commit"
# สร้าง repo บน GitHub แล้ว push
git remote add origin https://github.com/YOUR_USERNAME/workjournal.git
git push -u origin main
```

**3. Deploy บน Railway**
- กด "New Project" → "Deploy from GitHub repo"
- เลือก repo ของคุณ
- ไปที่ Settings → Variables → เพิ่ม:
  ```
  DATABASE_URL=file:./prisma/prod.db
  ```
- Railway จะ build และ deploy ให้อัตโนมัติ
- ได้ URL สาธารณะ เช่น `https://workjournal-production.up.railway.app`

**4. เปิด URL บนมือถือ แล้ว Add to Home Screen**

---

## 🗂 โครงสร้างโปรเจกต์

```
workjournal/
├── src/
│   ├── app/
│   │   ├── api/entries/     ← REST API (GET, POST, PUT, DELETE)
│   │   ├── components/      ← EntryForm, EntryCard
│   │   ├── page.tsx         ← หน้าหลัก
│   │   ├── layout.tsx       ← PWA meta tags
│   │   └── globals.css      ← ธีม dark mode
│   └── lib/
│       ├── prisma.ts        ← database client
│       ├── api.ts           ← fetch helpers
│       └── types.ts         ← TypeScript types
├── prisma/schema.prisma     ← โครงสร้าง database
├── public/manifest.json     ← PWA manifest
└── next.config.js           ← config + PWA
```

---

## ⚙️ ฟีเจอร์

- ✅ บันทึกงานพร้อมชื่อ หมวดหมู่ วันที่ เวลา รายละเอียด ความคืบหน้า
- ✅ แก้ไข / ลบรายการ
- ✅ กรองตามหมวดหมู่ สถานะ วันที่
- ✅ สรุปภาพรวม — จำนวนงาน งานที่เสร็จ คืบหน้าเฉลี่ย กราฟหมวดหมู่
- ✅ Dark mode สวยงาม
- ✅ ติดตั้งเป็นแอปบนมือถือได้ (PWA)
- ✅ ข้อมูลเก็บใน SQLite บน cloud ไม่หายเมื่อปิดแอป
