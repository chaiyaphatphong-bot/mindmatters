# Mind Matters – แลนดิ้งเพจ

## โครงสร้างไฟล์
```
mindmatters/
├── index.html      ← หน้าเว็บทั้งหมด (HTML + CSS + JS ในไฟล์เดียว)
└── images/         ← ใส่รูปที่นี่ (ตั้งชื่อตามนี้ รูปจะขึ้นเองอัตโนมัติ)
    ├── hero.jpg       รูปสินค้าเด่น (วงกลม) – แนะนำสี่เหลี่ยมจัตุรัส 800×800
    ├── product1.jpg   Healing Herbal Box Set   – 800×800
    ├── product2.jpg   Hand Cream
    ├── product3.jpg   Aroma Cooling Oil
    └── product4.jpg   Herbal Inhaler
```
ยังไม่มีรูป = แสดงกรอบ [รูปสินค้า] แทน ไม่พัง

## สิ่งที่ต้องแก้ก่อนขึ้นเว็บ
1. เปิด `index.html` ด้วย VS Code / Notepad
2. ค้นหา `CONFIG` (ท้ายไฟล์) → ใส่ LINE ID และลิงก์ Facebook จริง
3. ค้นหา `[ราคา]`, `[ใส่...]` → แทนด้วยข้อมูลจริง
4. ย่อรูปให้ไม่เกิน ~300 KB ต่อรูป (ใช้ squoosh.app ฟรี)

## อัปโหลดขึ้นเว็บฟรี (เลือก 1 วิธี)

### A. Netlify Drop – ง่ายสุด ไม่ต้องใช้โค้ด (~2 นาที)
1. ไปที่ https://app.netlify.com/drop
2. ลากโฟลเดอร์ `mindmatters` ทั้งโฟลเดอร์ไปวาง
3. สมัคร/ล็อกอิน (ใช้ Google ได้) เพื่อเก็บเว็บไว้ถาวร
4. Site settings → Change site name → ได้ลิงก์ `mindmatters.netlify.app`
5. อัปเดตครั้งต่อไป: แท็บ Deploys → ลากโฟลเดอร์ใหม่ไปวาง

### B. GitHub Pages – เหมาะถ้าจะแก้บ่อย
1. สมัคร github.com → New repository ชื่อ `mindmatters` (Public)
2. Add file → Upload files → ลากไฟล์ทั้งหมด → Commit
3. Settings → Pages → Branch: `main` / root → Save
4. รอ 1–2 นาที ได้ลิงก์ `ชื่อผู้ใช้.github.io/mindmatters`

### C. Vercel
1. vercel.com → ล็อกอินด้วย GitHub → Add New Project → เลือก repo จากข้อ B → Deploy
2. ได้ลิงก์ `mindmatters.vercel.app`

## หลังขึ้นเว็บ (แนะนำ)
- ทดสอบปุ่ม LINE บนมือถือจริง ว่าเด้งเข้าแชทร้าน
- นำลิงก์ไปใส่ใน Bio IG / หน้าเพจ Facebook / Rich menu ของ LINE OA
- อยากได้โดเมน .com ของตัวเอง: ซื้อ ~350–500 บาท/ปี แล้วเชื่อมใน Netlify/Vercel (Domain settings)
