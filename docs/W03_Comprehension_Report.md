# Program Comprehension & Code Smell Report

**ระบบ:** ColdStore-v1 (`coldstore_legacy.py`, 331 บรรทัด) · **โครงการ:** FreshCold-v2 · **ทีม:** FreshCold-GroupXX
**จัดทำโดย:** สิริ รัตนรินทร์ · **สาขา:** `docs/w03-comprehension-analysis` · **รหัสกิจกรรม:** LAB-ENGSE209-W03

---

## 1. System Execution Summary (Situation Model)

โปรแกรมเป็นสคริปต์เดี่ยวที่รันเมนูแบบวนลูป ผู้ใช้เลือกเมนู 1–6 แต่ละเมนูเรียกฟังก์ชันที่อ่านหรือแก้ `global_inventory` (dict ของสินค้า key = SKU) โดยตรง แล้วบันทึกทั้งก้อนลงไฟล์ `coldstore_data.json`

```text
ผู้ใช้ → main_menu() → ฟังก์ชันของเมนู → global_inventory (dict ในหน่วยความจำ) → save_data_to_disk() → coldstore_data.json
                                      ↘ global_sensors (list ในหน่วยความจำ ไม่ถูกบันทึกลงไฟล์)
```

**ขั้นตอนเริ่มระบบ:** `main_menu()` เรียก `load_data_from_disk()` (บรรทัด 295) ถ้ามีไฟล์ JSON จะโหลดทับ `global_inventory` ถ้าไม่มีหรืออ่านไม่ได้จะเรียก `init_system_data()` สร้างสินค้าตั้งต้น 4 รายการ (VAC-COV-001, VAC-FLU-002, INS-GLA-003, SAL-NOR-004) และบันทึกลงไฟล์

| เมนู | ฟังก์ชัน | การทำงาน | State ที่ใช้ | บันทึกลงดิสก์ |
| --- | --- | --- | --- | --- |
| 1 | `view_inventory_status()` | แสดงตารางสินค้า มูลค่ารวม และคำเตือน penalty | อ่าน `global_inventory` | ไม่ |
| 2 | `process_inbound()` | รับสินค้าเข้า: SKU ซ้ำจะบวกจำนวน ถ้าใหม่จะถามข้อมูลแล้วสร้าง dict | อ่านและแก้ `global_inventory` | ใช่ (บรรทัด 134, 172) |
| 3 | `process_outbound_order()` | ตัดจ่าย: ตรวจสต็อก หน่วง 0.5 วินาที แล้วหักยอดและคำนวณมูลค่า | อ่านและแก้ `global_inventory` | ใช่ (บรรทัด 208) |
| 4 | `simulate_sensor_telemetry()` | สุ่มค่าเซนเซอร์ 5 ครั้ง ถ้าอุณหภูมิเกิน `temp_max` บวก penalty +24 ชม. ให้ทุก SKU ในโซนนั้น | เพิ่ม `global_sensors` แก้ `global_inventory` | ใช่ (บรรทัด 270 หลังจบลูป) |
| 5 | `save_data_to_disk()` | บังคับบันทึกข้อมูลลงไฟล์ | อ่าน `global_inventory` | ใช่ |
| 6 | `main_menu()` | บันทึกข้อมูลแล้วออกจากโปรแกรมด้วย `sys.exit(0)` | อ่าน `global_inventory` | ใช่ (บรรทัด 325) |

**ข้อสังเกตจากการทำความเข้าใจโค้ด**
- ทุกเมนูที่แก้ข้อมูลเขียนไฟล์ทั้งก้อนทุกครั้ง และเรียก `save_data_to_disk()` จาก 7 จุดในโค้ด
- `global_sensors` ถูกเพิ่มข้อมูล (บรรทัด 252) แต่ไม่เคยถูกบันทึกหรืออ่านกลับ ข้อมูลเซนเซอร์จึงหายเมื่อปิดโปรแกรม
- `current_expiry_date` ไม่เคยถูกคำนวณใหม่ มีเพียง `degradation_penalty_hours` ที่เพิ่มขึ้น (สอดคล้องกับ FR-02 ที่ทำได้เพียงบางส่วน)
- อุณหภูมิต่ำกว่าเกณฑ์ (บรรทัด 265–266) แค่แจ้งเตือน ไม่มีผลต่อสินค้า

---

## 2. Code Smell Inventory

| รหัส | Code Smell (Fowler) | ตำแหน่งที่พบ | ผลกระทบหากไม่แก้ | แนวทางแก้ |
| --- | --- | --- | --- | --- |
| SMELL-01 | Global Data | บรรทัด 16–21; คำสั่ง `global` ที่ 25, 88, 107, 118, 181, 218, 275 | ทุกฟังก์ชันแก้ state ร่วมได้ มี Side Effects ที่ตามยาก ทำ Unit Test แยกฟังก์ชันไม่ได้ และไม่ปลอดภัยเมื่อใช้งานพร้อมกัน | ห่อ state ไว้ใน Repository/Service แล้วส่งผ่านพารามิเตอร์ |
| SMELL-02 | Long Method | `process_inbound()` 117–178 (62 บรรทัด); `simulate_sensor_telemetry()` 217–271 (55 บรรทัด) | อ่านและทดสอบยาก แก้ส่วนหนึ่งกระทบทั้งฟังก์ชัน ปน UI, Business Logic และ Data Access ในที่เดียว | Extract Method แยกชั้น UI / Service / Repository |
| SMELL-03 | Primitive Obsession | สินค้าเป็น dict ที่ 27–83 และ 157–170; วันที่เป็น string (153–154); category/zone เป็น string | พิมพ์ key ผิดเกิด `KeyError` ตอนรัน ไม่มีการตรวจชนิดและค่า (รับจำนวนติดลบและวันที่ผิดรูปแบบได้) | สร้าง `dataclass` พร้อม type hint, `Enum` สำหรับ category/zone, ใช้ `date` |
| SMELL-04 | Magic Numbers / Magic Strings | ช่วงอุณหภูมิ 147–151; penalty `24` ที่ 263; `0.5` ที่ 205; `0.3` ที่ 268; ค่าเซนเซอร์ 233, 237; ชื่อโซน `"FREEZER-Z1"` กระจายหลายที่ | เปลี่ยนกติกาต้องไล่แก้หลายจุด ค่าที่ซ่อนอยู่ไม่มีเอกสารอธิบายความหมาย | ย้ายเป็นค่าคงที่หรือไฟล์ config |
| SMELL-05 | Dead Code (Unused Variable) | `global_system_logs` (บรรทัด 18) และ `global_is_locked` (บรรทัด 20) | `global_is_locked` ทำให้เข้าใจผิดว่ามี lock แต่ไม่มีผลจริง สร้างความสับสนให้ผู้ดูแลรุ่นถัดไป | ลบทิ้ง หรือนำไปใช้จริง |
| SMELL-06 | Blind Exception Handling | `except Exception` ที่ 97, 113, 177 | ซ่อน error จริง เช่น เขียนไฟล์ไม่สำเร็จ (บรรทัด 113–114) แล้วโปรแกรมทำงานต่อโดยผู้ใช้เข้าใจว่าบันทึกแล้ว ข้อมูลอาจหายเงียบๆ | ดักเฉพาะ exception ที่คาดไว้ และ log / แจ้งผู้เรียก |
| SMELL-07 | Duplicated Code | แบนเนอร์ `print("=" * …)` ซ้ำที่ 119–121, 182–184, 219–221; กติกาช่วงอุณหภูมิต่อโซนซ้ำที่ 34–36, 49–50, 146–151 | แก้ที่เดียวแล้วอีกที่ไม่ตรงกัน เกิดความไม่สอดคล้อง | แยกเป็นฟังก์ชัน/ตารางกติกากลาง |
| SMELL-08 | Shotgun Surgery | เรียก `save_data_to_disk()` จาก 7 จุด: 104, 134, 172, 208, 270, 321, 325 | เปลี่ยนวิธีเก็บข้อมูล (เช่น ย้ายไปฐานข้อมูล) ต้องแก้หลายฟังก์ชันพร้อมกัน เสี่ยงลืมจุดใดจุดหนึ่ง | รวมการบันทึกไว้ที่ Repository ชั้นเดียว |
| SMELL-09 | Switch Statements | `if/elif` เมนู 312–328; กำหนดช่วงอุณหภูมิตามโซน 146–151 | เพิ่มเมนูหรือโซนใหม่ต้องแก้โครงเดิม ละเมิด Open/Closed Principle | ใช้ dict ของ command หรือตารางกติกาต่อโซน |
| SMELL-10 | Mutable Data | `item = global_inventory[sku]` แล้วแก้ผ่าน alias (191, 206); แก้ `prod[...]` ในลูปเซนเซอร์ (263) | แก้ข้อมูลผ่านตัวแปรอ้างอิงโดยไม่เห็นชัด ทำให้ตามการเปลี่ยนแปลงยาก และเป็นต้นเหตุของ Race Condition | ใช้ method ที่เปลี่ยนสถานะในที่เดียว หรือข้อมูลแบบ immutable |
| SMELL-11 | Comments (ใช้ comment บังกลิ่น) | บรรทัด 5, 89, 108, 132, 202 (เช่น `DO NOT TOUCH GLOBAL VARIABLES`, `TECHNICAL DEBT`) | comment ยอมรับปัญหาแต่ไม่แก้ ผู้ดูแลรุ่นต่อไปกลัวแตะโค้ด | แก้โค้ดให้ชัดจนไม่ต้องเตือน |
| SMELL-12 | Unsafe Persistence (non-atomic write; ไม่อยู่ใน Fowler) | `save_data_to_disk()` บรรทัด 106–114 เปิดไฟล์ด้วย `open(..., "w")` | ไฟดับหรือโปรแกรมล้มระหว่างเขียนทำให้ไฟล์เหลือ 0 bytes และข้อมูลทั้งหมดหาย | เขียนไฟล์ชั่วคราวแล้ว `os.replace` เป็น Atomic Write |

หมายเหตุ: SMELL-12 และ Race Condition ที่บรรทัด 203–206 (ตรวจสต็อกแล้วหน่วง `time.sleep(0.5)` ก่อนหักยอด) เป็นข้อบกพร่องเชิงโครงสร้างที่พบจากการ Audit ซึ่งไม่ได้อยู่ในรายการของ Fowler แต่ควรแก้ก่อนเพราะกระทบความถูกต้องของข้อมูล

---

## ภาคผนวก A: Variable Usage Matrix

**R** = อ่านค่า, **W** = แก้ไขค่า, **D** = ลบข้อมูล (ไม่พบการลบ `global_inventory` ในโค้ดเลย จึงไม่มีแถว D)

### `global_inventory`

| ฟังก์ชัน | บรรทัด | ประเภท | ผลข้างเคียง |
| --- | --- | --- | --- |
| (ระดับไฟล์) | 16 | W | ประกาศเป็น dict ว่าง |
| `init_system_data()` | 27 | W | ทับข้อมูลทั้งหมดด้วยสินค้าตั้งต้น 4 รายการ |
| `load_data_from_disk()` | 95 | W | แทนที่ทั้งก้อนด้วย JSON จากไฟล์ ไม่ตรวจโครงสร้าง |
| `save_data_to_disk()` | 111 | R | `json.dump` เขียนทั้งก้อนลงไฟล์ |
| `process_inbound()` | 129 | R | ตรวจว่า SKU ซ้ำหรือไม่ |
| `process_inbound()` | 133 | W | บวกจำนวน `+= add_qty` โดยไม่ตรวจค่าติดลบ |
| `process_inbound()` | 135 | R | แสดงจำนวนใหม่ |
| `process_inbound()` | 157 | W | เพิ่ม SKU ใหม่ลง dict โดยไม่ validate ฟิลด์ |
| `process_outbound_order()` | 187 | R | ตรวจว่ามี SKU หรือไม่ |
| `process_outbound_order()` | 191 | R | ดึง dict สินค้ามาเป็น alias `item` |
| `process_outbound_order()` | 206 | W | หักจำนวนผ่าน alias `item["quantity"] -= req_qty` หลัง sleep 0.5 วินาที (เสี่ยง Race Condition) |
| `simulate_sensor_telemetry()` | 256 | R | วนอ่านทุกสินค้าเพื่อเทียบอุณหภูมิ |
| `simulate_sensor_telemetry()` | 263 | W | บวก `degradation_penalty_hours` +24 ผ่านตัวแปร `prod` |
| `view_inventory_status()` | 281 | R | วนอ่านเพื่อแสดงผลและคำนวณมูลค่ารวม |

### `DATA_FILE_PATH`

| ฟังก์ชัน | บรรทัด | ประเภท | ผลข้างเคียง |
| --- | --- | --- | --- |
| (ระดับไฟล์) | 21 | W | กำหนดเป็นค่าคงที่ `"coldstore_data.json"` (path แบบ relative ฝังในโค้ด) |
| `load_data_from_disk()` | 90 | R | ตรวจว่าไฟล์มีอยู่ (`os.path.exists`) |
| `load_data_from_disk()` | 92 | R | เปิดไฟล์โหมดอ่าน |
| `save_data_to_disk()` | 110 | R | เปิดไฟล์โหมดเขียน ล้างเนื้อหาเดิมทันที (เสี่ยงไฟล์ว่างถ้าล้มกลางทาง) |
| `main_menu()` | 300 | R | แสดงชื่อไฟล์ฐานข้อมูลบนหัวเมนู |

---

## ภาคผนวก B: หลักฐาน Debugger (Dynamic Slicing)

| Breakpoint | บรรทัด | ค่าที่ควรป้อน | ตัวแปรที่ดูใน Variables Panel |
| --- | --- | --- | --- |
| 1: รับค่าใน `process_inbound()` | 123 (หรือ 131 กรณี SKU ซ้ำ) | SKU `VAC-COV-001` และจำนวน `100` | `sku`, `add_qty`, `global_inventory[sku]["quantity"]` |
| 2: ตัดสต็อกใน `process_outbound_order()` | 206 | SKU `VAC-FLU-002` และจำนวน `50` | `item`, `req_qty`, `item["quantity"]` ก่อนและหลังรันบรรทัด |
| 3: ลูปตรวจอุณหภูมิใน `simulate_sensor_telemetry()` | 256 | ไม่ต้องป้อน (เมนู 4) | `target_zone`, `reading["temperature"]`, `prod["temp_max"]`, `prod["degradation_penalty_hours"]` |

**ตัวอย่าง Backward Slice** ของ `item["quantity"]` ที่บรรทัด 206 ประกอบด้วยบรรทัด 185 (รับ SKU), 187 (ตรวจว่ามี SKU), 191 (สร้าง alias), 197 (รับจำนวน), 203 (ตรวจสต็อกพอ) และ 206 (หักยอด)
