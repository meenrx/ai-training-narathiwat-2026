# 🚀 Deployment Guide – เผยแพร่ผลงานให้คนใช้จริง

> 15 นาที | สอนแบบ live + ให้ทำตาม

---

## 🎯 4 ระดับการเผยแพร่

| ระดับ | ใคร | ใช้อะไร | เวลา |
|---|---|---|---|
| 1 | ทดสอบส่วนตัว | `*.lovable.app` (เดิม) | ทำแล้ว |
| 2 | ทดสอบกับทีม | Lovable + Password protect | 5 นาที |
| 3 | เผยแพร่สาธารณะ | Custom domain | 30 นาที |
| 4 | Scale ใหญ่ | Firebase / Vercel | 1-2 ชม. |

---

## ⭐ ระดับ 1 — ลิงก์ Lovable (ที่ทำเสร็จแล้ว)

ไม่ต้องทำอะไรเพิ่ม แต่:

### Best practices
1. **Bookmark ลิงก์** ในเบราว์เซอร์
2. **สร้าง QR Code** ที่ qr-code-generator.com
3. **บันทึก URL + พาสเวิร์ด admin** ในที่ปลอดภัย

### แชร์อย่างไร
- **LINE OA / กลุ่ม:** ส่งลิงก์ตรงๆ
- **Facebook Page:** โพสต์ + คำอธิบาย
- **อีเมล:** หัวข้อ "ลิงก์ระบบ คบส.นราธิวาส"
- **QR Code:** ติดบอร์ดประชาสัมพันธ์

---

## ⭐ ระดับ 2 — Password Protect

> ใช้สำหรับ "ระหว่างทดสอบกับทีม" ก่อนเปิดสาธารณะ

### ใน Lovable Pro
- Settings → **"Password Protection"** → set password
- แชร์รหัสเฉพาะคนในทีม

### ทางเลือก (ฟรี)
- ใช้ Cloudflare Workers + Basic Auth (เทคนิคขั้นสูง)
- หรือใส่ login form ในแอปเอง

---

## ⭐ ระดับ 3 — Custom Domain

### Option A: ใช้ subdomain ของ go.th (สำหรับ สสจ.)
- **ติดต่อ:** ICT จังหวัด ขอ subdomain
- ตัวอย่าง: `cbs.nrt.moph.go.th`
- ตั้ง CNAME ชี้ไป Lovable / Vercel

### Option B: ซื้อโดเมนใหม่
- จดผ่าน [godaddy.com](https://godaddy.com), [namecheap.com](https://namecheap.com), [hostatom.com](https://hostatom.com) (ไทย)
- ราคา: 300-500 บาท/ปี
- ตั้งค่า DNS ตามที่ Lovable แนะนำ

### ขั้นตอน
1. **Lovable Pro** → Settings → Custom Domain
2. ใส่ domain ที่ต้องการ
3. Lovable จะให้ DNS record มา
4. เข้าไปตั้งใน registrar ที่ซื้อโดเมน
5. รอ propagate (5 นาที – 24 ชม.)
6. ✅ ใช้งานได้

### ข้อดี
- ดูเป็นทางการ
- น่าเชื่อถือ
- จำง่ายกว่า lovable.app

---

## ⭐ ระดับ 4 — ย้ายไป Production (Firebase / Vercel)

> สำหรับเมื่อแอปจะใช้จริงจัง + คนเยอะ

### Step 1: Export code จาก Lovable
- Lovable → GitHub → Connect repo
- โค้ดจะถูก push อัตโนมัติ

### Step 2: Deploy ไป Vercel (แนะนำ)
1. [vercel.com](https://vercel.com) → Sign in with GitHub
2. **Import Project** → เลือก repo
3. Vercel auto-detect Vite/Next.js
4. **Deploy** → ได้ลิงก์ `*.vercel.app` ฟรี
5. ตั้ง custom domain ได้

### Step 3: เปลี่ยน Database จาก Supabase → Firebase (ถ้าต้องการ)
- Firebase Firestore: ฟรี 50k reads/วัน
- หรืออยู่กับ Supabase ต่อก็ได้ (ดีเหมือนกัน)

### Step 4: Environment Variables
- ใส่ API keys + secrets
- ไม่ commit ลง git

---

## 🔐 Security ก่อน Public

### Checklist
- [ ] **ลบ test data + mock data** ออก
- [ ] **ตั้ง Database Rules** กันคนแก้ข้อมูล admin
- [ ] **Enable HTTPS only**
- [ ] **เพิ่ม reCAPTCHA** บน public form
- [ ] **Rate limit** เพื่อกัน spam
- [ ] **ใส่ Privacy Policy** + Terms of Use
- [ ] **PDPA compliance**

### Privacy Policy ตัวอย่างย่อ
```
นโยบายความเป็นส่วนตัว
ระบบนี้พัฒนาโดย สสจ.นราธิวาส เพื่อ ...
เก็บข้อมูล: ชื่อผลิตภัณฑ์, สถานที่พบ, ข้อมูลผู้แจ้ง (ถ้าระบุ)
ไม่เก็บ: ข้อมูลที่ระบุตัวตน (เว้นแต่ผู้แจ้งระบุเอง)
ใช้เพื่อ: ดำเนินงานคุ้มครองผู้บริโภค
ผู้รับผิดชอบ: กลุ่มงาน คบส. สสจ.นราธิวาส
ติดต่อ: [เบอร์โทร]
```

---

## 📊 Monitoring (เมื่อ Public แล้ว)

### Google Analytics 4 (ฟรี)
1. [analytics.google.com](https://analytics.google.com) → New Property
2. ใส่ tracking code ใน app
3. ดู traffic / pages / events

### Vercel Analytics
- ใน Vercel Dashboard → Analytics tab
- ฟรี + ใช้งานง่าย

### Supabase Insights
- Supabase Dashboard → Reports
- ดูจำนวน query + storage usage

---

## 🤝 การประชาสัมพันธ์

### ภายในหน่วยงาน
- [ ] เสนอที่ประชุมประจำเดือนของกลุ่มงาน
- [ ] นำเสนอผู้บริหาร (รอง นพ.สสจ.)
- [ ] ขอ banner หน้า website สสจ.

### ในเครือข่าย คบส.
- [ ] ส่งหนังสือเชิญใช้งานไปยัง รพ.สต. ทุกแห่ง
- [ ] อบรม อสม. ในเขตให้ใช้
- [ ] โพสต์ Facebook สสจ. + LINE OA

### สาธารณะ
- [ ] โพสต์ Facebook สสจ.
- [ ] ส่งข่าวประชาสัมพันธ์
- [ ] ลงในกลุ่มชุมชน

---

## 🎁 Tip: รวม All-in-One QR

ทำ QR Code ที่นำไป **landing page** ที่รวมทุก link:
- เว็บแอป
- LINE OA
- เบอร์ติดต่อ
- คู่มือใช้

ใช้ Linktree (linktr.ee) ฟรีได้
