# 🎖️ Template เกียรติบัตรอิเล็กทรอนิกส์

> ใช้ Canva หรือ Gamma auto-generate ทุกคน

---

## 🎨 Design Brief

### ขนาด
- A4 landscape (29.7 × 21 cm)
- หรือ 16:9 ภาษาคอม

### องค์ประกอบ
1. **Header:** ตราสัญลักษณ์ สสจ.นราธิวาส
2. **Title:** "เกียรติบัตรนี้ มอบให้แก่"
3. **ชื่อ-สกุล:** ขนาดใหญ่ (40-50 pt) สีน้ำเงิน
4. **คำบรรยาย:** "ผู้ผ่านการประชุมเชิงปฏิบัติการการใช้ AI ในการสืบค้นข้อมูล
   เพื่อพัฒนางานคุ้มครองผู้บริโภคด้านผลิตภัณฑ์สุขภาพ"
5. **วันที่:** 22 มิถุนายน 2569
6. **สถานที่:** สสจ.นราธิวาส
7. **ลายเซ็น 2 ช่อง:**
   - ภก.อดุล บินยูโซะ (หัวหน้ากลุ่มงาน)
   - ภก.นิอัซมี นิเลาะ (วิทยากร)
8. **QR Verification:** ลิงก์ตรวจสอบความถูกต้อง
9. **เลขที่:** AI-CBS-2569/[เลขลำดับ]

### โทนสี
- พื้นหลัง: ทองอ่อน/ครีม
- ขอบ: น้ำเงินเข้ม + ทอง
- font: TH Sarabun New + อักษรเล่นหัว

---

## 🤖 วิธี Auto-generate ด้วย Canva

### Step 1: ออกแบบ template
1. เข้า Canva → search "Certificate Thai"
2. เลือก template ที่ชอบ
3. แก้ข้อความตาม spec ข้างบน
4. ใส่ placeholder `{{name}}` ในช่องชื่อ

### Step 2: เตรียมรายชื่อ
- Google Sheets: column A = ชื่อ-สกุล
- เซฟเป็น CSV

### Step 3: Bulk Create
1. Canva → Apps → Bulk Create
2. Upload CSV
3. Match column → ใส่ใน placeholder
4. Click Generate
5. Download ZIP ของ PDF ทุกคน

---

## 🤖 วิธี Auto-generate ด้วย Google Slides + Apps Script

```javascript
function generateCertificates() {
  var template = DriveApp.getFileById('TEMPLATE_SLIDE_ID');
  var folder = DriveApp.getFolderById('OUTPUT_FOLDER_ID');
  var sheet = SpreadsheetApp.getActiveSheet();
  var data = sheet.getDataRange().getValues();

  for (var i = 1; i < data.length; i++) {
    var name = data[i][0];
    var email = data[i][1];

    // copy template
    var newFile = template.makeCopy(name + ' Certificate', folder);
    var slides = SlidesApp.openById(newFile.getId());
    var slide = slides.getSlides()[0];

    // replace placeholder
    slide.replaceAllText('{{name}}', name);

    // export PDF
    var blob = DriveApp.getFileById(newFile.getId()).getAs('application/pdf');
    folder.createFile(blob).setName(name + '.pdf');

    // email
    GmailApp.sendEmail(email,
      'เกียรติบัตรการอบรม AI สำหรับงาน คบส.',
      'ขอบคุณที่เข้าร่วมการอบรม',
      { attachments: [blob] });
  }
}
```

---

## 📤 ส่งให้ผู้เข้าอบรม

### ทาง Email
- subject: "เกียรติบัตรการประชุม AI สำหรับงาน คบส. นราธิวาส"
- attach PDF
- ขอบคุณการเข้าร่วม
- ลิงก์ feedback survey (ถ้ายังไม่ได้ทำ)
- ลิงก์ Prompt Library

### ทาง LINE
- Drive folder รวม → ทุกคน download ของตัวเอง

---

## 🎁 Bonus: Add LinkedIn Endorsement

- ส่ง template ให้ผู้เข้าอบรมโพสต์ LinkedIn
- "ผมเพิ่งผ่านการอบรม #AI for #ConsumerProtection กับ @สสจ.นราธิวาส"
- tag กลุ่มงาน
- ช่วยให้งานนี้มี exposure
