# 🎤 Workflow – Lip-Sync เสียงไทย → ปากตัวละคร AI

> ใช้กับ: **Vozo** (หลัก), **HeyGen** (สำรอง), **Hedra** / **Captions**
> เป้าหมาย: วิดีโอ Flow + เสียง ElevenLabs → ปากขยับตรง

---

## 🎯 Big Picture

```
Session 1 → ภาพตัวละคร (Imagen/Nano Banana)
Session 1 → เสียงไทย MP3 (ElevenLabs)
Session 2 → วิดีโอใบ้ (Flow) [ปากปิด/พูดอังกฤษ → mute]
   ↓
 Vozo / HeyGen lip-sync
   ↓
Session 2 → วิดีโอเภสัช AI พูดไทย ปากขยับตรง ✨
```

---

## ⭐ ตัวเลือกที่ 1: Vozo (แนะนำที่สุดสำหรับไทย)

### ข้อดี
- รองรับ lip-sync ภาษาไทยดีกว่า HeyGen
- Free credit 5 นาที
- UI ง่าย คนไทยใช้ได้

### Workflow
1. ไป [vozo.ai](https://vozo.ai)
2. login → New project
3. เลือก **"Video Translate & Lip-sync"** หรือ **"Custom Lip-sync"**

#### โหมด A: Video + Audio Sync (ตรงประเด็น)
1. Upload **วิดีโอ Flow** (mute)
2. Upload **MP3 ElevenLabs**
3. กด **Sync**
4. รอ 1-3 นาที
5. Preview → Download

#### โหมด B: Video Translate (ภาษาอังกฤษ → ไทย)
1. Upload วิดีโอที่พูดอังกฤษอยู่ (เช่นจาก Flow)
2. เลือก Source: English → Target: Thai
3. Vozo จะ:
   - Transcribe
   - Translate
   - Generate Thai voice
   - Lip-sync
4. ได้วิดีโอพูดไทยปากตรง

### Tips
- วิดีโอควรเห็นปากชัด — close-up หรือ medium close
- ความยาวเสียง ตรงกับวิดีโอ (±2 วินาที)
- ถ้าเสียงยาวกว่า → Vozo จะตัดเสียงเอง (เสียคุณภาพ)

---

## ⭐ ตัวเลือกที่ 2: HeyGen (สะดวกที่สุด – แต่จำกัด avatar)

### Workflow ใช้ template avatar ของ HeyGen
1. [heygen.com](https://heygen.com) → Create Video
2. เลือก **Photo Avatar** หรือ **AI Avatar**
3. Upload ภาพตัวละครของเรา (จาก Session 1)
4. HeyGen แปลงเป็น avatar ขยับได้
5. Tab **"Script"** → paste ข้อความไทย หรือ upload MP3
6. เลือก Thai voice (HeyGen voice library)
7. กด Generate → รอ 2-5 นาที
8. Download MP4

### Free Tier
- 3 นาที/เดือน ฟรี
- Watermark HeyGen
- จำกัด resolution 720p

### Photo Avatar (Pro)
- Upload รูป → ได้ avatar ขยับได้ตลอด
- ราคา $24/เดือน

---

## ⭐ ตัวเลือกที่ 3: Hedra (ใหม่และเจ๋ง)

### ข้อดี
- รับ Image + Audio → Output คลิปพูด
- คุณภาพดีมาก
- Lip-sync แม่น

### Workflow
1. [hedra.com](https://hedra.com) → login
2. **"Character"** → Upload ภาพหน้าตัวละคร (ภาพนิ่งจาก Session 1)
3. **"Audio"** → Upload MP3 ElevenLabs
4. กด Generate → รอ
5. Download

### ข้อจำกัด
- ทำได้เป็นคลิปสั้นๆ (30-60 วินาที)
- เน้นโคลสอัพหน้า ไม่ใช่ฉากเต็มตัว

---

## ⭐ ตัวเลือกที่ 4: Captions AI

### Killer feature
- **AI Edit** — ตัดต่อด้วย AI
- **Translate + Lip-sync** ในที่เดียว
- Mobile app ใช้สะดวก

### Workflow
1. [captions.ai](https://captions.ai) → New Project
2. Upload วิดีโอ Flow
3. เลือก **"Translate"** → Target: Thai
4. AI จะแปล + ลิป-ซิงค์ + ใส่ subtitle อัตโนมัติ

---

## 🔥 Workflow Mix-and-Match สำหรับเภสัชกร AI (แนะนำ)

```
Plan A: Vozo ครบจบ
   Flow (mute) + ElevenLabs MP3 → Vozo Sync → MP4

Plan B: HeyGen ครบจบ
   ภาพ Imagen + ElevenLabs MP3 → HeyGen Photo Avatar → MP4

Plan C: ทำคลอสอัพอย่างเดียว
   ภาพ Imagen (เน้นหน้า) + ElevenLabs → Hedra → MP4
```

---

## 📋 Checklist ก่อนเริ่ม Lip-sync

- [ ] **วิดีโอ Flow** ความยาวพอดี (60-90 วินาที)
- [ ] **MP3 ElevenLabs** ความยาวใกล้กับวิดีโอ
- [ ] วิดีโอ **เห็นปากชัด** — โคลสอัพหรือ medium close
- [ ] เสียง **ไม่มี noise / ไม่เร็วเกิน**
- [ ] บัญชี Vozo/HeyGen มี credit เพียงพอ

---

## ⚠️ ปัญหาที่พบบ่อย + วิธีแก้

### ปัญหา 1: ปากขยับไม่ตรงเลย
- **สาเหตุ:** วิดีโอตอนแรก ปากปิดสนิทหรือมุมเอียงเกิน
- **แก้:** generate ฉากใหม่ใน Flow ให้เห็นปากชัด ตรงหน้า

### ปัญหา 2: เสียงยาวกว่า/สั้นกว่าวิดีโอ
- **แก้:** ตัดเสียง/วิดีโอใน CapCut ก่อน ให้ความยาวเท่ากัน

### ปัญหา 3: เสียงไทยฟังไม่เป็นธรรมชาติ
- **แก้:**
  - ใช้ ElevenLabs Multilingual v2 model
  - ลด Speed = 0.95
  - เพิ่ม Stability = 60-70

### ปัญหา 4: Vozo Watermark
- **แก้:** ต้อง upgrade (~$10/เดือน)
- **เลี่ยง:** Crop watermark ออกใน CapCut (ระวังลิขสิทธิ์)

### ปัญหา 5: HeyGen avatar หน้าผิดเพศ/ผิดวัย
- **แก้:** ใช้ภาพต้นฉบับชัดขึ้น, มุมตรง, แสงสว่าง

---

## 💡 Pro Tip: ทำให้ "ว้าว" ที่สุด

1. **ใส่ Background Music** หลังจาก lip-sync — ใน CapCut / Canva
   - Free music: pixabay.com/music, mixkit.co
2. **Subtitle ภาษาไทย** — Captions AI generate ให้
3. **Cut shot** ระหว่างคลิปโคลสอัพ + ฉากอื่น — ทำให้ดูเป็นมืออาชีพ
4. **End card 3 วินาที** — Logo + เบอร์ติดต่อ + QR

---

## 🎬 ตัวอย่างผลลัพธ์ที่ควรได้

**Demo Final Video — "ระวัง! สเตียรอยด์ในยาสมุนไพร"**
- ความยาว: 60-90 วินาที
- 7 ฉาก ตัวละครเดียวกัน
- เสียงไทยธรรมชาติ (จาก ElevenLabs)
- ปากขยับตรง (จาก Vozo)
- มีเพลงคลอ + subtitle
- End card: "สสจ.นราธิวาส | สายด่วน 1556"
- Resolution: 1080p, Format: MP4
- Aspect ratio: 9:16 หรือ 16:9
