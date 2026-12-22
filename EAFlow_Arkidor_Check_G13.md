# MyEA G13 · ผลทดสอบการแลกเปลี่ยน XML

20 ธันวาคม 2569 · บันทึกการทดสอบก่อนเปลี่ยนชื่อ · Phase 1 · สเปกข้อ 8 Standards Interoperability

**ผลทดสอบ** Arkidor เปิดไฟล์จากต้นแบบไม่ได้ ขั้นเปรียบเทียบหลังส่งออกกลับจึงยังไม่ได้ทดสอบ

## วิธีทำซ้ำ

1. ใช้ EAFlow_Prototype_Export.xml ที่สร้างจาก generateArchimate4Xml() ด้วยข้อมูลเริ่มต้นของ eaflow-prototype.html โดยไม่ได้แก้ namespace ตรวจ SHA-256 ของต้นฉบับและสำเนาทดสอบได้ค่าเดียวกัน `32BC1B686405C75775BDB10BB66D1134ED101F9D85837DA2BD097CBE30CEF791`
2. เปิด [Arkidor](https://app.arkidor.io/) ใน Microsoft Edge บน Windows ใช้โมเดลว่าง v3.2 เลือก File → Open แล้วเลือก XML ที่แนบ
3. เปลี่ยนโมเดลว่างเป็น v4.0 ผ่าน Migration Assistant และลองเปิดไฟล์เดิมอีกครั้ง

ทั้งสองครั้งพบข้อความเดียวกัน

> Could not open file: Not an ArchiMate Open Exchange file (unrecognised namespace "http://www.opengroup.org/xsd/archimate/4.0/")

## ตรวจไฟล์ก่อนนำเข้า

ตัวอ่าน XML ทั่วไปอ่านได้ มี 18 องค์ประกอบจากข้อมูลตัวอย่างและ Plateau เพิ่มอีกหนึ่งรายการ รวม 19 รหัสไม่ซ้ำ ความสัมพันธ์ 13 เส้นอ้างถึงปลายทางที่มีอยู่ครบและมี multiplicity ทั้งสองด้าน พบ profileRef 30 จุดและ attribute 54 ค่า ยังไม่ได้ตรวจเทียบ XSD ทางการ

ข้อมูลต้นทาง 18 รายการมี owner, partition, criticality และ domain แต่ตัวส่งออกไม่ได้เขียนสี่ฟิลด์นี้โดยตรง ตัวอย่างต้นทางมี 6 รหัสโดเมน จึงยังใช้ยืนยันครบ 7 โดเมนไม่ได้

## Next checks

- **Separate model and exchange versions.** Inspect a known-good export from the target tool and confirm the applicable schema before mapping any fields.
- **Preserve metadata.** Map ownership, partition, criticality, domain and profile values explicitly. Document unsupported fields.
- **Repeat the round trip.** Compare identifiers, names, types, domain structure, property values, relationship direction and multiplicity after reopening. A namespace replacement alone cannot demonstrate compatibility.

ผลนี้จำกัดเฉพาะไฟล์และโปรแกรมที่ทดสอบ ไม่ตัดสินว่า XSD รุ่น 4 มีเผยแพร่หรือไม่
