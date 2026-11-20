# คู่มือนำ UBVC Marketplace ขึ้นออนไลน์ (Firebase + GitHub Pages + Mobile App)

## ขั้นตอนที่ 1: สร้างฐานข้อมูล Firebase (ฟรี)
1. ไปที่ https://console.firebase.google.com แล้วกด **Create a project**
2. สร้าง **Firestore Database** → เลือก **Start in test mode** → กด Enable
3. กดไอคอนรูปเว็บ `</>` เพื่อเพิ่ม Web App แล้วคัดลอกค่า `projectId` และ `apiKey`
4. เปิดไฟล์ `index.html` ค้นหา `DEFAULT_FIREBASE_CONFIG` แล้วนำ `projectId` และ `apiKey` มาใส่ (หรือเข้าไปกรอกในหน้า **Admin → เชื่อมต่อ Firebase ออนไลน์** หลังเปิดเว็บก็ได้)

## ขั้นตอนที่ 2: นำเว็บขึ้นออนไลน์ด้วย GitHub Pages (ฟรี)
1. สร้าง Repository ใหม่บน https://github.com (ตั้งเป็น Public)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) ขึ้นไปที่ Root ของ Repository
3. ไปที่ **Settings → Pages → Branch: main → Save**
4. รอประมาณ 1–2 นาที จะได้ลิงก์เว็บออนไลน์ `https://<ชื่อผู้ใช้>.github.io/<ชื่อ-repo>/`

## ขั้นตอนที่ 3: ใช้งานเป็นแอปมือถือ (Mobile App)
- **Android (Chrome):** เปิดลิงก์ GitHub Pages → แตะเมนู 3 จุด → เลือก **ติดตั้งแอป (Install App)**
- **iPhone (Safari):** เปิดลิงก์ → แตะปุ่มแชร์ → เลือก **เพิ่มไปยังหน้าจอโฮม (Add to Home Screen)**
- **ต้องการไฟล์ `.APK` ส่งโปรเจคจบ:** นำลิงก์ GitHub Pages ไปวางที่ https://www.pwabuilder.com แล้วกด Package for Stores → Android เพื่อดาวน์โหลดไฟล์ APK ได้ฟรี
