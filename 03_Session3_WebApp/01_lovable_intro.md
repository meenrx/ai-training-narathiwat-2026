# 💖 Lovable คืออะไร และทำไมเลือกใช้ในงานนี้

> Lovable = "AI ผู้ช่วยเขียนเว็บแอพ" — พิมพ์เป็นภาษาไทยได้ ดี deploy ฟรี

---

## 🎯 Lovable คืออะไร

- ระบบ AI-powered web app builder จาก Sweden
- พิมพ์ prompt → AI เขียนโค้ดทั้ง frontend + backend ให้
- ใช้ React + Tailwind + Supabase (ฟรี database)
- Deploy ฟรีบน `*.lovable.app`
- รองรับการแก้ไขแบบ chat (เพิ่มฟีเจอร์ → AI แก้โค้ด)

---

## 💰 Pricing

| Plan | ราคา | Messages/วัน | เหมาะกับ |
|---|---|---|---|
| **Free** | $0 | 5 messages | ทดลอง + เรียน workshop |
| **Pro** | $20/เดือน | 100 messages | ทำจริงจัง |
| **Business** | $50/เดือน | 250 messages | ทีม |

### 💡 สำหรับ Workshop
- 5 messages ฟรี = พอสร้าง app เดียวจบ + แก้ 2-3 รอบ
- ผู้เข้าอบรมแต่ละคนมี 5 messages → ทำได้

---

## 🆚 เปรียบเทียบทางเลือก

| Tool | ภาษาไทย | Database | Deploy | ฟรี | เด่นด้าน |
|---|---|---|---|---|---|
| **Lovable** ⭐ | ดีมาก | Supabase | ฟรี subdomain | 5 msg/วัน | UI สวย + ตอบไทยดี |
| **Bolt.new** | ดี | StackBlitz | ฟรี | จำกัด token | เร็ว |
| **v0 (Vercel)** | ดี | ต้องเชื่อมเอง | Vercel | ฟรีจำกัด | UI components |
| **Claude Artifacts** | ดีมาก | ❌ ไม่มี DB | ❌ in-chat | ฟรี | สาธิตเร็ว |
| **Google AI Studio Build** | ดี | ต้องตั้ง | ฟรี | ฟรี | ใช้ Gemini |
| **Firebase Studio** | ดี | Firestore | Firebase | ฟรี | DB ครบ + deploy ครบ |
| **Replit Agent** | ดี | Replit DB | Replit | Paid | All-in-one |

### สำหรับ workshop นี้
- **หลัก: Lovable** (ทุกคนใช้)
- **เสริม: Claude Artifacts** (สำหรับ quick demo)
- **ต่อยอด: Firebase Studio** (สำหรับคนอยากจริงจัง / ทำเป็น .exe)

---

## ⚙️ Workflow มาตรฐาน 5 ขั้นตอน

```
1. Login Lovable ด้วย Google
2. New project → ตั้งชื่อ
3. ใส่ prompt อธิบาย app เป็นภาษาไทย
4. รอ AI generate (1-3 นาที) → ได้ preview สด
5. แชต "เพิ่ม...", "แก้...", "เปลี่ยน..." → AI แก้โค้ดให้
6. กด Publish → ได้ลิงก์ *.lovable.app
```

---

## 🎯 Lovable เด่นที่อะไรในงาน คบส.

1. **CRUD ง่าย** — เพิ่ม-ลบ-แก้-ดูข้อมูล ทำได้ใน prompt 1 ประโยค
2. **Form หลายแบบ** — บันทึกตรวจร้าน, บันทึกผลิตภัณฑ์ใส่ภาพได้
3. **Dashboard** — ขอกราฟ chart ก็สั่งได้
4. **Authentication** — login ผู้ใช้ ทำได้
5. **File Upload** — รูปฉลาก, PDF ผลตรวจ
6. **Search** — ค้นหาในฐานข้อมูล
7. **Mobile-friendly** — แสดงผลบนมือถือสวย
8. **Database (Supabase)** — เก็บข้อมูลถาวร ฟรี

---

## ⚠️ ข้อจำกัด

- **ภาษาไทยใน UI** — Lovable อาจสะกดผิด (ต้องแก้)
- **ฟีเจอร์ซับซ้อน** เช่น ML, payment — ต้องเขียน custom
- **Custom domain** — Pro ขึ้นไป
- **เผยแพร่กับผู้ใช้จำนวนมาก** — ต้องระวังโควต้า Supabase ฟรี

---

## 🔄 จาก Lovable → ต่อยอด

```
Lovable (เริ่มต้น)
   ↓ Export code
GitHub (เก็บโค้ด)
   ↓ Deploy
Vercel / Netlify (production)
   ↓ Database
Firebase / Supabase (scale)
   ↓ ทำเป็น .exe
Electron + Tauri (desktop app)
```

→ ดูรายละเอียดใน `05_advanced_firebase.md`

---

## 🧪 ตัวอย่างที่คนเคยใช้ Lovable ทำสำเร็จ

- **Patient education portal** ใน รพ.
- **CRM สำหรับร้านยา**
- **ระบบนัดล่วงหน้า**
- **Dashboard เภสัชกรรม**
- **App ตรวจสอบยา-ปฏิกิริยา**
- **ระบบรายงาน adverse event**

→ ทั้งหมดใช้เวลา 1-2 ชั่วโมง = ทันสำหรับ workshop นี้
