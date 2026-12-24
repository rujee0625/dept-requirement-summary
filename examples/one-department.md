# Example: one department, numbered list

The details are made up.

## Input

```text
Production 5 ม.ค. 70 (จาก LINE)
1. [Planning] เลื่อนแผนแล้วเวลาเริ่มงานไม่เปลี่ยนตาม เช่น MO-7001-012
2. [Planning] แผนพิมพ์ออกมาแล้วตัวหนังสือซ้อนกัน
3. [Reports] อยาก Export ยอดผลิตรายวันเป็น Excel
Dev: ข้อ 1 เดี๋ยวแก้ให้
```

## Output

```markdown
# Requirement Production 5 ม.ค. 70

**ผู้แจ้ง:** Production

**ประเภท:** LINE

---

### 🧰 Production:

#### ปัญหาและจุดที่ต้องแก้ไขในระบบปัจจุบัน
1. **[Planning]**
   - 1.1 เลื่อนแผนแล้วเวลาเริ่มงานไม่เปลี่ยนตาม เช่น MO-7001-012
   - 1.2 แผนที่พิมพ์ออกมา ตัวหนังสือซ้อนกัน

#### Feature Requests
1. **[Reports]** Export ยอดผลิตรายวันเป็น Excel

---

### 🧑🏻‍💻 Dev:

#### ปัญหาและจุดที่ต้องแก้ไขในระบบปัจจุบัน
- ข้อ 1.1 🔧 จะแก้ไข
- ข้อ 1.2 ⏳ รอ Dev พิจารณา

#### Feature Requests
- ข้อ 1 ⏳ รอ Dev พิจารณา

---

#### คำถามที่ต้องถามกลับ
1. ไฟล์ Excel ต้องมีคอลัมน์อะไรบ้าง
```
