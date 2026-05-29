# 🎥 Prompt Library – วิดีโอตัวละคร AI ต่อฉาก ด้วย Google Flow

> ใช้กับ: **Google Flow** (Veo 3) — สำรอง: Hailuo, Kling, HeyGen
> เป้าหมาย: วิดีโอ 5 ฉากต่อเนื่อง ตัวละครเดียวกัน หน้าเหมือนกัน 60-90 วินาที

---

## 🚀 ทำไม Flow?

- **Scene Builder** – เชื่อมหลายฉากเป็นวิดีโอเดียว
- **Ingredients to Video** – ใช้ character reference ทุกฉาก → หน้านิ่ง
- **Veo 3** – คุณภาพระดับ Hollywood + Native Audio
- **Image to Video** – ใส่ภาพตัวละครจาก Session 1 → ขยับได้ทันที

---

## 📐 หลักการสร้างวิดีโอต่อฉากให้สมูท

### กฎ 5 ข้อ
1. **Character Lock** ทุกฉากใช้ภาพ reference เดียวกัน (จาก Session 1)
2. **ฉาก = 8 วินาที** (limit ของ Veo) → ถ้าต้องการ 60 วินาที = 7-8 ฉาก
3. **ช่วงต่อระหว่างฉาก** ออกแบบให้ลื่น (ตัดที่จุดเดียวกัน)
4. **มุมกล้องไม่กระโดด** — ค่อยๆ เลื่อนจาก wide → medium → close
5. **สี + แสง** ในทุกฉากให้ใกล้กัน (golden hour, indoor warm ฯลฯ)

---

## ⭐ STORY TEMPLATE A: "ระวัง! สเตียรอยด์ในยาสมุนไพร" (90 วินาที, 7 ฉาก)

> ใช้เป็น Demo Video เปิด Session 2

### Scene 1 (8s) — เปิดเรื่อง: เภสัชกรในร้านยา
```
Prompt:
A Thai female pharmacist (use character reference image) standing in a 
bright, modern hospital pharmacy. She looks at the camera with a serious 
but friendly expression, holding up a small bottle of herbal medicine. 
Behind her, shelves of medicines. Soft natural daylight from the side.
Camera: medium shot, slowly zooming in.
Style: cinematic, photorealistic, 4K, 50mm lens.
Audio: ambient pharmacy sounds, soft.
```

**บทพูด (ใส่หลัง):** "สวัสดีค่ะ คุณเคยซื้อยาสมุนไพรแบบนี้ไหมคะ?"

### Scene 2 (8s) — แสดงผลิตภัณฑ์น่าสงสัย
```
Prompt:
Close-up of hands holding a small unmarked bottle of brown herbal liquid
and capsules without proper labeling. The bottle has no FDA number visible.
Background: blurred pharmacy desk. Lighting: dramatic side light to emphasize 
suspicion. Camera: tight close-up, slow pan from left to right.
Style: documentary realism, 4K.
```

**บทพูด:** "ระวังนะคะ ยาสมุนไพรบางตัว แอบผสมสเตียรอยด์ลงไป"

### Scene 3 (8s) — แสดงผู้ป่วยที่มีอาการ
```
Prompt:
A middle-aged Thai man, 55 years old, sitting in a clinic exam room with 
visible "moon face" (rounded swollen face), buffalo hump on neck. He looks 
concerned and tired. A doctor's hand examines his face gently from the side.
Lighting: clinical white. Camera: medium close-up.
Style: realistic medical documentary.
```

**บทพูด:** "พบผู้ป่วยมาด้วยหน้าบวม ความดันสูง กระดูกหัก"

### Scene 4 (8s) — ตัวละครหลักอธิบาย (back to pharmacist)
```
Prompt:
Same Thai female pharmacist (reference image) sitting at counseling desk, 
explaining to camera with gentle hand gestures. She holds up four fingers 
representing four dangers. Warm pharmacy background, soft lighting.
Camera: medium shot, eye level, slight slow push-in.
Style: educational, friendly, photorealistic.
```

**บทพูด:** "อาการเหล่านี้ คือสัญญาณว่าได้รับสเตียรอยด์มากเกินไป"

### Scene 5 (8s) — สาธิตการตรวจฉลาก
```
Prompt:
Close-up of the same pharmacist's hands holding a smartphone, scanning 
the QR code on a medicine package. The phone screen shows the Thai FDA 
website (FDA Trip app interface). Bright clean desk.
Camera: over-the-shoulder shot, focusing on phone screen.
Style: tech tutorial, clean modern.
```

**บทพูด:** "ก่อนซื้อ ตรวจเลข อย. ด้วยแอป FDA Trip ค่ะ"

### Scene 6 (8s) — Call to Action
```
Prompt:
The Thai female pharmacist (reference image) standing in front of a 
clean wall, looking directly at camera with a confident reassuring smile.
She raises her hand pointing forward as if pointing to viewers. 
Behind her: subtle blue background.
Camera: medium-close shot, eye level.
Style: PSA campaign, modern.
```

**บทพูด:** "พบผลิตภัณฑ์ต้องสงสัย แจ้ง อย. 1556 หรือ สสจ. ใกล้บ้านค่ะ"

### Scene 7 (8s) — ปิดด้วย Logo / QR
```
Prompt:
Clean modern title card. Logo placeholder in center, text "ปกป้องสุขภาพ 
ปกป้องชุมชน" in elegant Thai sans-serif. Subtle particle animation in 
background. Brand colors: blue and white.
Camera: static.
Style: corporate / government PSA closing.
```

**บทพูด:** "สำนักงานสาธารณสุขจังหวัดนราธิวาส"

---

## ⭐ STORY TEMPLATE B: "ใช้ยาปฏิชีวนะอย่างเหมาะสม" (60 วินาที, 5 ฉาก)

### Scene 1 — ผู้ป่วยเข้ามาที่ร้านยา ขอซื้อ amoxicillin
```
A Thai woman, 30s, walks into a small community pharmacy looking 
tired with a tissue. She speaks to the pharmacist behind the counter,
asking for medicine. Warm afternoon light through windows.
Camera: medium wide shot.
Style: documentary realism.
```

### Scene 2 — เภสัชกรซักประวัติ
```
Same pharmacist (reference) leaning forward, asking questions, looking 
caring. Patient describes symptoms. Hands gesture as they talk.
Camera: two-shot medium, soft lighting.
```

### Scene 3 — ตัดสินใจ ไม่จ่ายยาปฏิชีวนะ
```
Pharmacist shakes head gently, explaining with patient nodding. 
Pharmacist holds up a paracetamol box, recommending instead.
Camera: medium close-up alternating.
```

### Scene 4 — ผู้ป่วยกลับมา 3 วันต่อมา หายดี
```
Same patient walks back to pharmacy looking refreshed, smiling, 
thanking the pharmacist. They exchange a wai (Thai greeting).
Camera: medium wide.
```

### Scene 5 — ปิด CTA
```
Pharmacist looks at camera: "ไม่ใช่ทุกอาการ ต้องใช้ยาปฏิชีวนะ"
Title overlay: "RDU - Rational Drug Use"
```

---

## 🛠️ Workflow ใน Google Flow

### Step 1: เปิด Project ใหม่
1. ไป [labs.google/flow](https://labs.google/flow)
2. New project → ตั้งชื่อ "AI_Pharmacist_Scene_1"

### Step 2: Add Character Reference (สำคัญที่สุด!)
1. Click **"Ingredients"** (ขวาบน)
2. **Upload** ภาพตัวละครจาก Session 1 (3-5 รูป)
3. ตั้งชื่อ "Pharmacist_Somai"
4. Lock as reference

### Step 3: สร้าง Scene 1
1. Click **"+ Scene"**
2. **Mode:** Image to Video (ถ้าใช้ภาพ ref) หรือ Text to Video
3. Drag character "Pharmacist_Somai" เข้า prompt
4. paste prompt → "Generate"
5. รอ 1-3 นาที (Veo render ช้า)

### Step 4: สร้าง Scene 2-7
- ทำซ้ำ Step 3 — drag character ทุกครั้ง
- ระวังอย่าใส่ prompt ขัดกับฉากก่อนหน้า

### Step 5: Stitch Scenes (Scene Builder)
1. Drag scenes ลงใน timeline
2. Preview ดูความต่อเนื่อง
3. แก้ scene ที่ไม่ลื่น (regenerate)

### Step 6: Add Native Audio
- Flow Veo 3 มี audio ในตัว (ambient + voice ภาษาอังกฤษเป็นหลัก)
- **สำหรับภาษาไทย:** Mute Flow → ใส่เสียง ElevenLabs ภายหลัง

### Step 7: Export
- Format: MP4 1080p
- Download → next step คือ Lip-sync (ดูไฟล์ `03_lipsync_workflow.md`)

---

## ⚠️ ข้อจำกัด + Workaround

### ❌ ภาษาไทยใน Native Audio ของ Veo
- Veo 3 พูดอังกฤษได้ดี แต่ไทย ยังเพี้ยน
- **Workaround:** mute → ใส่ ElevenLabs → Lip-sync (Vozo)

### ❌ Character Consistency อาจหลุด
- บางฉาก หน้าอาจเปลี่ยนนิดหน่อย
- **Workaround:**
  - ใช้ reference image 3-5 ภาพ ไม่ใช่ 1
  - ระบุ "exact same person as reference" ใน prompt
  - ถ้ายังหลุด → regenerate 2-3 ครั้ง เลือกตัวที่ดีที่สุด

### ❌ Credit Cost สูง
- Veo 3 ใช้ 100-150 credit ต่อ generation
- **Workaround:**
  - วางแผน prompt ให้ดีก่อน generate (จด script + storyboard ใน paper ก่อน)
  - ใช้ Veo Fast หากรีบ (คุณภาพต่ำลงแต่ถูกกว่า)

### ❌ Quota อาจหมดกลางห้อง
- **Workaround:**
  - เตรียม 2-3 บัญชี
  - เตรียม Demo Video สำเร็จไว้ฉาย หากไม่ทำสดได้
  - แนะนำ Hailuo (hailuoai.video) เป็นทางเลือกฟรี

---

## 🆘 Backup: ทางเลือกอื่นแทน Flow

### 1. Hailuo (hailuoai.video) — ฟรี ดี
- คุณภาพดีพอใช้
- 1080p Free
- รองรับ Image to Video
- ตัวละครคงที่ปานกลาง

### 2. HeyGen — สำหรับ AI Avatar พูดได้
- เลือก template avatar → ใส่ script ภาษาไทย → video
- ไม่ต้อง lip-sync เพิ่ม
- จำกัด avatar selection

### 3. Kling (kling.ai)
- คุณภาพสูง
- ฟรี credit เริ่มต้น
- Image to Video เก่ง

### 4. Runway Gen-4
- คุณภาพ premium
- Paid

---

## 💡 Tips ทำให้ Demo Video ว้าวที่สุด

1. **เปิดวิดีโอด้วยการกระชาก** — เภสัชกรพูดประโยคแรกสะดุดใจ "คุณเคยซื้อยาแบบนี้ไหม?"
2. **เสียงดนตรีคลอ** — ใช้ Suno หรือ free music
3. **Subtitle ภาษาไทย** — เพิ่มการเข้าถึง
4. **ใส่ caption สีสด** ตรงคำสำคัญ — "สเตียรอยด์", "อันตราย", "1556"
5. **Aspect ratio 9:16** ดีสุด — ฉายได้ทั้ง LINE/Reels/TikTok
6. **ยาวไม่เกิน 90 วินาที** — ผู้ชมไม่หลุด
