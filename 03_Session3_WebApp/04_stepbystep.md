# 📘 Step-by-Step สร้าง Web App ตั้งแต่ 0 → Deploy

> สำหรับผู้เข้าอบรมทำตามทีละขั้น | เวลาประมาณ 45 นาที

---

## 🎯 เป้าหมาย
สร้าง web app + deploy ใช้งานได้จริง ภายใน 45 นาที

---

## ⏰ STEP 1 (5 นาที) — เตรียมตัว

### 1.1 เปิด Lovable
- ไป [lovable.dev](https://lovable.dev)
- กด **"Sign in"** → เลือก Google account ที่เตรียมไว้

### 1.2 สำรวจ Dashboard
- เห็น quota: **"5 messages today"**
- ใช้ระวัง! 1 prompt = 1 message

### 1.3 เลือก Template
เปิดไฟล์ `03_prompt_templates.md` เลือก 1 ใน 5:
1. ระบบบันทึกการตรวจ คบส.
2. เช็ค อย. สำหรับประชาชน
3. Counseling Card Generator
4. DUE Antibiotic
5. แผนที่ตรวจร้านชำ

หรือคิด custom เอง

---

## ⏰ STEP 2 (3 นาที) — สร้าง Project

### 2.1 New Project
- กดปุ่ม **"+ New Project"**
- ตั้งชื่อ เช่น "cbs-inspection-narathiwat"
- (ชื่อนี้จะเป็น subdomain: `cbs-inspection-narathiwat.lovable.app`)

### 2.2 เลือกประเภท
- Lovable จะถาม "What do you want to build?"
- ตอบ: "A Thai-language web app for healthcare workers"

---

## ⏰ STEP 3 (5 นาที) — Paste Prompt + Generate

### 3.1 Paste prompt
- เปิดไฟล์ `03_prompt_templates.md`
- copy prompt ของ template ที่เลือก
- paste ลงในช่อง Lovable

### 3.2 ก่อนกด Submit ตรวจ:
- [ ] เป็นภาษาไทย
- [ ] มีรายละเอียดฟีเจอร์ครบ
- [ ] มี database schema
- [ ] มีคำสั่ง "ขอให้สร้างให้สมบูรณ์ภายในครั้งเดียว"

### 3.3 กด Submit (Enter)
- Lovable AI จะเริ่มเขียนโค้ด
- รอ **1-3 นาที** (อย่ารีเฟรช!)
- จะเห็น preview สด ในกรอบขวา

---

## ⏰ STEP 4 (5 นาที) — ตรวจสอบผลลัพธ์

### 4.1 ลองใช้แอป
- เปิด preview → คลิกหน้าต่างๆ
- ลองกรอก form
- ลองค้นหา (ถ้ามี)

### 4.2 ตรวจสิ่งที่อาจต้องแก้
- [ ] ภาษาไทยถูกต้อง? (สะกดผิดบ้าง)
- [ ] โทนสีตรงตามที่ขอ?
- [ ] ครบทุกหน้า?
- [ ] Form ใช้งานได้?
- [ ] Database ทำงาน? (ลองส่ง form ดู)

### 4.3 จดสิ่งที่ต้องแก้
- บนกระดาษ workshop sheet
- รวมเป็น list ก่อน (ประหยัด message)

---

## ⏰ STEP 5 (10 นาที) — Iterate (แก้ + เพิ่ม)

### 5.1 รวม feedback เป็น 1 prompt
ตัวอย่าง:
```
ปรับปรุงดังนี้:
1. แก้คำว่า "ผลีตภัณฑ์" เป็น "ผลิตภัณฑ์" ทั้งแอป
2. เปลี่ยนสีปุ่ม submit เป็นสีเขียว #16a34a
3. เพิ่มข้อมูลตัวอย่าง mock data เพิ่ม 5 รายการ
4. เพิ่มหน้า "เกี่ยวกับเรา" บอกรายละเอียดติดต่อ สสจ.นราธิวาส
5. ทำให้ font Sarabun ทั่วทั้งแอป
```

### 5.2 Submit (1 message)
- รอ AI แก้
- ตรวจ preview อีกที

### 5.3 (ถ้าจำเป็น) iterate รอบ 2
- เหลือ message ไหม? ถ้าเหลือ 1-2 ใช้ตรงนี้
- ถ้าไม่เหลือ → ข้ามไป Step 6

---

## ⏰ STEP 6 (5 นาที) — เชื่อม Database (Supabase)

### 6.1 ใน Lovable
- ขวาบน → กด **"Connect Supabase"**
- ตามขั้นตอน (Lovable สร้าง project Supabase ฟรีให้)
- AI จะสร้าง tables ตาม schema ที่ระบุใน prompt อัตโนมัติ

### 6.2 ตรวจ Database
- เปิด Supabase dashboard
- ดู Tables: มีตามที่ออกแบบไหม
- ดู mock data: เข้ามาแล้วไหม

### 6.3 ทดสอบ submit form
- ลองกรอก form ในแอป
- ไปดูใน Supabase ว่าข้อมูลเข้ามาไหม

---

## ⏰ STEP 7 (5 นาที) — Deploy / Publish

### 7.1 กด Publish
- ขวาบน → ปุ่ม **"Publish"**
- รอ build (1-2 นาที)
- ได้ลิงก์ `[ชื่อ-project].lovable.app`

### 7.2 ทดสอบบนมือถือ
- เปิดลิงก์บนมือถือ
- ดู responsive
- ทดลองใช้ทั้งแอป

### 7.3 สร้าง QR Code
- ไป [qr-code-generator.com](https://www.qr-code-generator.com)
- ใส่ลิงก์ → Download PNG

---

## ⏰ STEP 8 (5 นาที) — Customize ต่อ

### Pro tips
- **เพิ่ม Custom domain** (Pro plan): cbs-narathiwat.go.th
- **Export code** ไป GitHub:
  - ขวาบน → "GitHub" → connect
  - โค้ดจะถูก push อัตโนมัติทุก commit
- **ไปต่อใน Cursor/VSCode**:
  - Clone repo จาก GitHub
  - แก้ไขโค้ดเอง

---

## ⏰ STEP 9 (2 นาที) — Backup + Share

### 9.1 บันทึกลิงก์
- ลิงก์แอป: ___________________________
- ลิงก์ Supabase: _______________________
- ลิงก์ GitHub: _________________________

### 9.2 แชร์ในกลุ่ม LINE คลาส
- ใส่ลิงก์ + QR
- บอกชื่อแอป + ใช้ทำอะไร

### 9.3 อย่าลืม Logout
- ก่อนปิดเครื่อง! (โดยเฉพาะถ้าใช้คอมยืม)

---

## 🆘 ปัญหาที่อาจเจอ + วิธีแก้

### ❌ Lovable rate limit (used 5 messages)
- **แก้:** รอ 24 ชม. หรือสมัคร Pro
- **เลี่ยง:** วาง prompt ดีๆ ครั้งเดียว, รวม feedback ก่อนส่ง

### ❌ AI generate ไม่ครบหน้า
- **แก้:** "เพิ่มหน้า X ที่ยังไม่ได้สร้าง"
- **เลี่ยง:** ระบุชัดเจนใน prompt แรกว่ามีกี่หน้า

### ❌ ภาษาไทยสะกดผิด
- **แก้:** "แก้คำว่า X ที่สะกดผิด เป็น Y"
- **เลี่ยง:** ตรวจคำสำคัญใน prompt แรก

### ❌ Supabase connection error
- **แก้:** Reconnect, หรือสร้าง project ใหม่
- **เลี่ยง:** ใช้บัญชี Google เดียวกันทั้ง Lovable + Supabase

### ❌ Publish ไม่ขึ้น
- **แก้:** กดอีกครั้ง, ลอง refresh
- **เลี่ยง:** ตรวจสอบไม่มี error ใน console

### ❌ มือถือไม่ load
- **แก้:** Wi-Fi อาจช้า, ลอง 4G, หรือลอง browser อื่น

---

## ✅ Final Checklist

ก่อนจบ Session 3 ตรวจสอบ:

- [ ] แอปเปิดได้จากลิงก์
- [ ] ทุกหน้าทำงาน
- [ ] Form บันทึกข้อมูลลง Supabase
- [ ] ทดสอบบนมือถือได้
- [ ] มี QR Code
- [ ] แชร์ในกลุ่ม LINE แล้ว
- [ ] เตรียมพรีเซนต์ 2 นาที (Session 4)

---

## 🚀 ต่อยอด (สำหรับคนหิวความรู้)

ดูไฟล์ `05_advanced_firebase.md` สำหรับ:
- ย้ายจาก Lovable → Firebase Studio
- ทำเป็น Electron .exe
- ใช้ Custom Domain
- เชื่อมต่อ LINE OA
