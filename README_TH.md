# Load Profile & TOU Simulator (ระบบวิเคราะห์โหลดและจำลองค่าไฟ TOU)

[English](README.md) | [ภาษาไทย](README_TH.md)

## ภาพรวม

วิเคราะห์ข้อมูล **Load Profile** ของการใช้ไฟฟ้า (ค่ากำลังไฟฟ้า ปกติบันทึกทุก 15 นาที) และจำลองค่าไฟฟ้าแบบ **TOU (Time of Use)** หรือแบบอัตราเดียว โปรแกรมทำงานบนเว็บเบราว์เซอร์ในเครื่องของคุณ ข้อมูลจึงไม่ถูกส่งออกไปที่อื่น

## ความสามารถหลัก

1. **อัปโหลดไฟล์** `.csv`, `.txt`, `.xlsx`, `.xls` (ไม่เกิน 20 ไฟล์ ไฟล์ละ 50 MB รวมไม่เกิน 200 MB) หลายไฟล์จะถูกรวมให้อัตโนมัติ
2. **ตั้งค่าการคิดค่าไฟ** เลือก TOU หรืออัตราเดียว กรอกเรท เวลา On-Peak และรายการวันหยุด
3. **ดูผลลัพธ์** แยกเป็น 4 แท็บ
   - **ภาพรวมพลังงาน**: พลังงานรวม (kWh) ความต้องการสูงสุด (kW) ค่าไฟประเมิน และจุดผิดปกติ
   - **เจาะลึกรายวัน**: กราฟและตาราง 15 นาทีของวันที่เลือก
   - **กราฟจำลองเวลา**: เลื่อนเวลาการใช้ไฟแล้วเทียบกับข้อมูลเดิม
   - **วิเคราะห์ค่าไฟ**: สรุปตามช่วงเวลา (รวม รายเดือน รายวัน หรือกำหนดช่วงเอง)
4. **ดาวน์โหลด** ผลลัพธ์เป็นไฟล์ CSV

คู่มือการใช้งานฉบับเต็มอยู่ที่ [คู่มือผู้ใช้งาน](docs/USER_GUIDE_TH.md)

## เทคโนโลยีที่ใช้

- **Python 3.12** (แนะนำ; ใช้ใน CI workflows)
- `pandas`, `numpy`, `plotly`, `streamlit`, `openpyxl`, `xlrd` (`xlwt` อยู่ในคำสั่งติดตั้งใน [GETTING_STARTED_TH.md](docs/GETTING_STARTED_TH.md) แต่ไม่ได้ถูก import ในโค้ดปัจจุบัน)
- `unittest` ร่วมกับ `requirements-test.txt` สำหรับการทดสอบ

## ดาวน์โหลดสำหรับ Windows

ดาวน์โหลดเวอร์ชันล่าสุดได้จาก [หน้า Releases](https://github.com/OkayOkay101/DATAelectricWORKs/releases) แตกไฟล์ zip แล้วดับเบิลคลิก `DATAelectricWORKs.exe` ไม่ต้องติดตั้ง Python

ไฟล์ยังไม่ได้ลงนามดิจิทัล Windows อาจแสดงคำเตือน SmartScreen ให้เลือก "More info" แล้ว "Run anyway" ถ้าคุณมั่นใจว่าดาวน์โหลดจากแหล่งนี้

## การติดตั้งและใช้งาน (รันจากซอร์สโค้ด)

```bash
python -m venv venv
venv\Scripts\activate            # macOS / Linux: source venv/bin/activate
pip install pandas numpy plotly streamlit openpyxl xlrd xlwt
streamlit run app.py
```

สามารถเปิดแอปผ่าน `python run_main.py` ได้เช่นกัน และหากต้องการสร้างข้อมูลตัวอย่างในโฟลเดอร์ `mock_data/` ให้รัน `python generate_mock_data.py`

### รันการทดสอบ

```bash
pip install -r requirements-test.txt
python -m unittest discover -s tests -p "test_*.py"
```

## โครงสร้างโปรเจกต์

| พาธ | หน้าที่ |
| :--- | :--- |
| `app.py` | หน้าจอ Streamlit |
| `data_handler.py` | ตรวจไฟล์อัปโหลด อ่านไฟล์ และเตรียมข้อมูล |
| `tou_analyzer.py` | กำหนดช่วง TOU คำนวณค่าไฟ และตรวจจับจุดผิดปกติ |
| `generate_mock_data.py` | สร้างข้อมูลตัวอย่างใน `mock_data/` |
| `run_main.py` | ตัวเปิดโปรแกรมที่เรียก Streamlit |
| `packaging/` | สคริปต์ build สำหรับ Windows และ launcher |
| `scripts/` | สคริปต์ตรวจสอบของ repository เช่น การตรวจไวยากรณ์ |
| `tests/` | การทดสอบหน่วยและการทดสอบเอกสาร |
| `docs/` | เอกสารประกอบสำหรับผู้ใช้และนักพัฒนา |

สำหรับรายละเอียดสำหรับนักพัฒนา (CI workflows, การ build สำหรับ Windows และการทดสอบ) ดู [คู่มือนักพัฒนา](docs/DEVELOPMENT_TH.md)

## เอกสารประกอบ

| เอกสาร | ภาษา |
| :--- | :--- |
| [คู่มือผู้ใช้งาน](docs/USER_GUIDE_TH.md) / [User Guide](docs/USER_GUIDE_EN.md) | TH / EN |
| [คู่มือเริ่มต้นใช้งานอย่างรวดเร็ว](docs/GETTING_STARTED_TH.md) / [Quickstart Guide](docs/GETTING_STARTED_EN.md) | TH / EN |
| [รูปแบบข้อมูลนำเข้า](docs/INPUT_FORMATS_TH.md) / [Input Formats](docs/INPUT_FORMATS_EN.md) | TH / EN |
| [แก้ปัญหาการใช้งาน](docs/TROUBLESHOOTING_TH.md) / [Troubleshooting](docs/TROUBLESHOOTING_EN.md) | TH / EN |
| [คู่มือนักพัฒนา](docs/DEVELOPMENT_TH.md) / [Developer Guide](docs/DEVELOPMENT_EN.md) | TH / EN |
| [การทดสอบเชิงฟังก์ชัน](docs/FUNCTIONAL_TESTS_TH.md) / [Functional Tests](docs/FUNCTIONAL_TESTS_EN.md) | TH / EN |
| [คุณภาพของการทดสอบ](docs/TEST_QUALITY_TH.md) / [Test Quality](docs/TEST_QUALITY_TH.md) | TH / EN |

## ใบอนุญาต

ยังไม่มีไฟล์ใบอนุญาตในโปรเจกต์
