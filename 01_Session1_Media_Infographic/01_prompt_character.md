# 👤 Prompt Library – สร้างตัวละคร AI พร้อม Character Lock

> ใช้กับ: **Gemini (Nano Banana)**, **Imagen 4**, **ChatGPT (DALL-E)**, **Ideogram**
> เป้าหมาย: หน้าตัวเหมือนกันทุกฉาก พร้อมเอาไปทำวิดีโอ Session 2

---

## 🎯 หลักการสำคัญ

1. **ใช้รูปอ้างอิงของตัวเอง** (3-5 รูป มุมต่างกัน) → AI lock หน้าได้แม่นกว่า prompt
2. **กำหนด "Character Sheet"** ครั้งเดียว — ใช้ซ้ำทุก prompt
3. **อย่าสุ่ม** — บันทึก seed / ใช้ภาพแรกเป็น reference สำหรับภาพต่อๆ ไป
4. **คุม Style ให้นิ่ง** — เลือก photorealistic หรือ illustration อย่างใดอย่างหนึ่ง

---

## 📐 Template "Character Sheet" (กรอกครั้งเดียว ใช้ทั้งวัน)

```
ชื่อตัวละคร: ภญ. สมหมาย รักษ์สุขภาพ
อายุ: 35 ปี
สัญชาติ: ไทย
เพศ: หญิง
ลักษณะใบหน้า: รูปไข่ ผิวขาวเหลือง ดวงตาคม จมูกโด่งกลาง ปากบาง
ผม: ดำตรงยาวประบ่า รวบเรียบ
ชุด: เสื้อกาวน์เภสัชกรสีขาวคอตั้ง ปกแหลม กระเป๋า 2 ใบ ติดป้ายชื่อ
เครื่องประดับ: แว่นกรอบสี่เหลี่ยมสีดำ
บุคลิก: ยิ้มแย้ม น่าเชื่อถือ เป็นมิตร
```

---

## 🟢 PROMPT SET 1: Gemini / Nano Banana (แนะนำ – ภาษาไทยดี)

### Prompt #1 — สร้างตัวละครครั้งแรก
```
Create a photorealistic portrait of a Thai female pharmacist:
- Age: 35, friendly and trustworthy expression
- Face: oval shape, fair skin, warm smile, dark eyes
- Hair: straight black hair, shoulder-length, neat
- Wearing: clean white pharmacist coat with stand-up collar, name tag, two front pockets
- Glasses: black rectangular frames
- Background: clean modern Thai hospital pharmacy
- Lighting: soft natural daylight from the side
- Style: cinematic photography, 50mm lens, high detail, 4K
- Composition: head and shoulders, centered

Aspect ratio: 1:1
```

### Prompt #2 — เปลี่ยนท่าทาง (ใช้ภาพ #1 เป็น reference)
```
Using this character as reference, generate a NEW image where she is:
- Standing in a hospital pharmacy, holding a medicine bottle
- Pointing to the label and explaining
- Looking friendly toward the camera
- Same face, same hair, same coat, same glasses
- Background: blurred pharmacy shelves with medicines

Style: matching the previous image exactly
```

### Prompt #3 — ฉากนั่งคุยกับคนไข้
```
Same character. New scene:
- Sitting at a pharmacist counseling desk
- Speaking with an elderly Thai patient (off-camera)
- Holding a pill organizer, gesturing gently
- Soft warm lighting
- Same face, hair, coat, glasses as reference image

Aspect ratio: 16:9 (cinematic)
```

### Prompt #4 — ฉากตรวจฉลากผลิตภัณฑ์ (คบส.)
```
Same character. New scene:
- In a small Thai grocery store ("ร้านชำ")
- Examining the label of a suspicious health product / herbal medicine
- Wearing inspection vest over the white coat
- Concerned but professional expression
- Background: rural Thai grocery shelves

Aspect ratio: 16:9
```

---

## 🟢 PROMPT SET 2: ChatGPT (DALL-E 3) – แบบไทย

### สร้างตัวละครครั้งแรก
```
สร้างภาพถ่ายเภสัชกรหญิงไทย วัย 35 ปี
- ผิวขาวเหลือง รอยยิ้มอบอุ่น ดวงตาคม
- ผมดำตรงยาวประบ่า รวบเรียบ
- ใส่เสื้อกาวน์เภสัชกรสีขาวคอตั้ง ติดป้ายชื่อ
- แว่นกรอบสี่เหลี่ยมสีดำ
- ฉากหลัง: ห้องยาโรงพยาบาลไทย สะอาดทันสมัย
- แสง: แดดธรรมชาตินุ่ม
- สไตล์: cinematic photography, รายละเอียดสูง, 4K
- มุม: ครึ่งตัวบนกลางภาพ
- อัตราส่วน: 1:1

หมายเหตุ: จำหน้าและลักษณะตัวละครนี้ไว้ ผมจะให้สร้างภาพอื่นๆ ต่อ
```

---

## 🟢 PROMPT SET 3: Imagen 4 (Google AI Studio) – คุณภาพสูง

### Settings
- Aspect ratio: **9:16** สำหรับ TikTok/Reels, **16:9** สำหรับ YouTube/Slide
- Model: **Imagen 4 Ultra**

### Prompt
```
Cinematic full-body portrait of a Thai female pharmacist in her mid-30s,
warm friendly smile, wearing a crisp white pharmacist lab coat with name tag,
black rectangular glasses, neat shoulder-length black hair,
standing in a modern Thai hospital pharmacy with shelves of medicines behind,
soft natural window light from the left,
shot on Sony A7IV with 35mm lens, shallow depth of field,
photorealistic, 8K, professional healthcare photography
```

---

## 🎨 ตัวละครเสริม (ใช้ในวิดีโอ Session 2)

### 👴 ผู้ป่วยสูงอายุ (ใช้สาธิตการให้คำปรึกษา)
```
A friendly elderly Thai man, 70 years old, wearing traditional Thai shirt,
holding a pill organizer with confused but trusting expression,
sitting at a pharmacy counseling desk,
warm lighting, photorealistic
```

### 🛒 เจ้าของร้านชำ (ใช้สาธิตงาน คบส.)
```
A middle-aged Thai woman shopkeeper, 55 years old,
standing behind the counter of a rural Thai grocery store,
shelves filled with miscellaneous products including some health products,
natural daylight, photorealistic, documentary style
```

### 👨‍⚕️ เภสัชกรชาย (ตัวเลือก)
```
A confident Thai male pharmacist, 40 years old,
short black hair, glasses, white lab coat,
standing in hospital pharmacy, warm professional smile,
photorealistic, 4K
```

---

## ⚠️ ข้อระวัง

1. **อย่าใส่ชื่อแบรนด์ยาจริง** ใน prompt — AI อาจสร้างภาพผิดและละเมิดเครื่องหมายการค้า
2. **อย่าใช้ภาพคนจริงที่ไม่ได้รับอนุญาต** — ใช้รูปตัวเองหรือคนยินยอม
3. **ตรวจ output ทุกภาพ** — AI อาจสร้างเสื้อกาวน์ผิดแบบ หรือใส่เครื่องหมายแปลกๆ
4. **ระวัง bias** — เลี่ยง stereotype ผู้ป่วยสูงอายุ/ชนกลุ่มน้อย

---

## 💡 Trick ที่ทำให้หน้า "ล็อก" จริงๆ

1. **ใน Gemini Nano Banana:** อัปโหลดภาพแรก → พิมพ์ "use this exact person" → AI lock ดีกว่า
2. **ใน ChatGPT:** ใส่ "remember this character" ทุกครั้ง + ใช้ chat เดียวกันยาวๆ อย่าเปิดใหม่
3. **ใน Flow:** ใช้ "Ingredients to Video" → ใส่ character reference ทุก scene
4. **ภาพแรกสุดสำคัญ** — ใช้เวลาทำให้ดีที่สุด แล้วทุกภาพต่อจากนี้ใช้เป็น reference
