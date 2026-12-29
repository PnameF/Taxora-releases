# Taxora

**ภาษาไทย** | [English](#english)

Taxora คือโปรแกรมบนคอมพิวเตอร์ (Windows และ Mac) สำหรับเก็บข้อมูลและคำนวณภาษีของไทย ออกแบบให้หน้าตาเรียบง่าย ใช้งานได้ทันทีโดยไม่ต้องมีความรู้ด้านบัญชี และทำงานในเครื่องของคุณทั้งหมด

Repository นี้ใช้สำหรับ **เผยแพร่ไฟล์ติดตั้งและไฟล์อัปเดตของ Taxora เท่านั้น** ไม่มีซอร์สโค้ดของโปรแกรม

## ความสามารถหลัก

- **ภาพรวมรายปี** แสดงเงินได้รวม ค่าลดหย่อน ภาษีที่ต้องเสีย และยอดที่ต้องชำระเพิ่มหรือจะได้คืน พร้อมบอกว่าต้องยื่นแบบ ภ.ง.ด.90 หรือ ภ.ง.ด.91 และกำหนดยื่น
- **บันทึกรายการ** รายได้ทุกประเภทตามมาตรา 40(1) ถึง 40(8) ค่าลดหย่อน ค่าใช้จ่าย และภาษีที่ถูกหัก ณ ที่จ่ายแล้ว โดยโปรแกรมรวมยอดเข้าการคำนวณให้อัตโนมัติ พร้อมสรุปรายได้แยกตามผู้จ่ายเงิน
- **สแกนเอกสาร** อ่านข้อมูลจากรูปภาพหรือไฟล์ PDF ของใบเสร็จ ใบกำกับภาษี และสลิปเงินเดือน เช่น ชื่อร้านค้า วันที่ ยอดเงิน ภาษีมูลค่าเพิ่ม และเลขประจำตัวผู้เสียภาษี แล้วเสนอหมวดหมู่ให้ผู้ใช้ตรวจและยืนยันก่อนบันทึก
- **ส่งรูปจากมือถือ** สแกน QR Code ที่หน้าจอโปรแกรมเพื่อถ่ายหรือเลือกรูปเอกสารจากโทรศัพท์ส่งเข้าโปรแกรมผ่านเครือข่าย Wi-Fi เดียวกัน
- **เครื่องคำนวณภาษี** อ้างอิงกฎหมายปีภาษี 2569 ครอบคลุม
  - ภาษีเงินได้บุคคลธรรมดา (เปรียบเทียบวิธีคำนวณที่ 1 และ 2 ให้อัตโนมัติ)
  - ภาษีมูลค่าเพิ่ม และ ภ.พ.30
  - ภาษีหัก ณ ที่จ่าย
  - ภาษีเงินได้นิติบุคคล
  - ภาษีธุรกิจเฉพาะ และอากรแสตมป์
  - ภาษีที่ดินและสิ่งปลูกสร้าง
  - ภาษีและค่าธรรมเนียมจากการขายบ้านหรือที่ดิน
  - ภาษีการรับมรดก และภาษีการให้
- **สำรองข้อมูล** ส่งออกและนำเข้าข้อมูลทั้งหมดเป็นไฟล์ได้ด้วยตนเอง
- **อัปเดตอัตโนมัติ** โปรแกรมตรวจหาเวอร์ชันใหม่ ดาวน์โหลดเบื้องหลัง และติดตั้งเมื่อปิดโปรแกรม (บน Mac โปรแกรมจะแจ้งเตือนและพาไปหน้าดาวน์โหลด)

## ความเป็นส่วนตัว

- ข้อมูลทั้งหมดเก็บไว้ในเครื่องคอมพิวเตอร์ของผู้ใช้เท่านั้น ไม่มีการส่งข้อมูลภาษีหรือข้อมูลส่วนตัวขึ้นเซิร์ฟเวอร์ใด ๆ
- การอ่านเอกสารทำในเครื่องแบบออฟไลน์
- **โปรแกรมไม่เก็บรูปภาพหรือไฟล์เอกสาร** รูปและไฟล์ถูกอ่านในหน่วยความจำแล้วทิ้งทันที โปรแกรมบันทึกเฉพาะตัวเลขและข้อความที่ผู้ใช้กดยืนยันแล้ว
- การเชื่อมต่ออินเทอร์เน็ตใช้เพื่อตรวจหาและดาวน์โหลดอัปเดตจาก repository นี้เท่านั้น

## ความต้องการของระบบ

- Windows 10 หรือ Windows 11 แบบ 64 บิต และสิทธิ์ผู้ดูแลระบบ (Administrator) ในการติดตั้งและอัปเดต
- หรือ Mac ที่ใช้ macOS 13 ขึ้นไป ทั้งชิป Apple Silicon (M1 ขึ้นไป) และ Intel
- อินเทอร์เน็ต สำหรับดาวน์โหลดและรับอัปเดต (การใช้งานทั่วไปไม่ต้องใช้อินเทอร์เน็ต)

## การติดตั้งบน Windows

1. ไปที่หน้า [Releases](https://github.com/PnameF/Taxora-releases/releases/latest) แล้วดาวน์โหลดไฟล์ `Taxora-Setup-x.y.z.exe` ของเวอร์ชันล่าสุด
2. เปิดไฟล์ที่ดาวน์โหลดมา แล้วเลือกโฟลเดอร์ที่ต้องการติดตั้ง (ค่าเริ่มต้นคือ Program Files)
3. ยืนยันการขอสิทธิ์ผู้ดูแลระบบของ Windows เมื่อมีหน้าต่างแจ้งเตือน
4. หาก Windows SmartScreen แจ้งเตือนว่าไม่รู้จักผู้เผยแพร่ ให้กด "ข้อมูลเพิ่มเติม" แล้วกด "เรียกใช้ต่อไป" เนื่องจากไฟล์ติดตั้งไม่ได้ลงลายมือชื่อดิจิทัล (Code Signing)
5. ระหว่างติดตั้ง โปรแกรมจะเพิ่มกฎใน Windows Firewall ให้เฉพาะเครือข่ายภายในบ้านหรือที่ทำงาน เพื่อให้ฟีเจอร์ส่งรูปจากมือถือใช้งานได้

## การติดตั้งบน Mac

1. ไปที่หน้า [Releases](https://github.com/PnameF/Taxora-releases/releases/latest) แล้วดาวน์โหลดไฟล์ `Taxora-Mac-x.y.z.dmg` ไฟล์เดียวใช้ได้กับ Mac ทุกชิป
2. เปิดไฟล์ที่ดาวน์โหลดมา แล้วลากไอคอน Taxora ไปที่โฟลเดอร์ Applications
3. เปิด Taxora จาก Applications ครั้งแรก macOS จะแจ้งว่าตรวจสอบผู้พัฒนาไม่ได้ เนื่องจากโปรแกรมไม่ได้ลงลายมือชื่อดิจิทัลกับ Apple ให้ปิดหน้าต่างนั้นก่อน
4. ไปที่ System Settings > Privacy & Security เลื่อนลงมาด้านล่าง กด Open Anyway แล้วยืนยันด้วยรหัสผ่านของเครื่อง ขั้นตอนนี้อาจต้องทำอีกครั้งหลังติดตั้งเวอร์ชันใหม่
5. อ่านและกดยอมรับสัญญาอนุญาตเมื่อเปิดโปรแกรมครั้งแรก
6. หาก macOS ถามเรื่องการรับการเชื่อมต่อจากเครือข่ายเมื่อใช้ฟีเจอร์ส่งรูปจากมือถือ ให้กด Allow

ดาวน์โหลดไฟล์ติดตั้งจาก repository นี้เท่านั้น ไฟล์ที่ได้จากแหล่งอื่นอาจถูกดัดแปลงและไม่ได้รับอนุญาตให้แจกจ่าย

## การอัปเดต

เมื่อมีเวอร์ชันใหม่ โปรแกรมจะดาวน์โหลดไว้เบื้องหลังและติดตั้งให้เมื่อปิดโปรแกรม หรือกดรีสตาร์ทจากแถบแจ้งเตือนเพื่ออัปเดตทันที

บน Mac โปรแกรมจะแจ้งเมื่อมีเวอร์ชันใหม่ ให้กดเพื่อเปิดหน้าดาวน์โหลด ปิดโปรแกรม แล้วลาก Taxora ตัวใหม่ไปวางทับตัวเดิมใน Applications

ข้อมูลที่บันทึกไว้จะยังอยู่ครบหลังอัปเดต

## การถอนการติดตั้ง

บน Windows ไปที่ การตั้งค่า (Settings) > แอป (Apps) > เลือก Taxora > ถอนการติดตั้ง ส่วนบน Mac ให้ลาก Taxora จาก Applications ไปที่ถังขยะ แนะนำให้ส่งออกไฟล์สำรองข้อมูลก่อนถอนการติดตั้ง

## ข้อจำกัดความรับผิดชอบ

ผลการคำนวณของ Taxora เป็นการประมาณการเพื่อช่วยวางแผนภาษีเท่านั้น ไม่ใช่คำปรึกษาทางกฎหมาย บัญชี หรือภาษี และไม่ใช่การยื่นแบบต่อกรมสรรพากร ผู้ใช้ควรตรวจสอบข้อมูลกับกรมสรรพากรหรือผู้เชี่ยวชาญก่อนยื่นแบบหรือชำระภาษีจริง

## สัญญาอนุญาต

Taxora เป็นซอฟต์แวร์ที่มีลิขสิทธิ์ สงวนสิทธิ์ทุกประการ ผู้ใช้ได้รับอนุญาตให้ดาวน์โหลด ติดตั้ง และใช้งานเพื่อตนเองเท่านั้น **ห้ามแจกจ่าย ส่งต่อ อัปโหลดซ้ำ ขาย หรือเผยแพร่ไฟล์ติดตั้งหรือส่วนใดของโปรแกรมโดยไม่ได้รับอนุญาตเป็นลายลักษณ์อักษรจากเจ้าของลิขสิทธิ์** ติดต่อขออนุญาตได้ที่อีเมล friendaly.stu@gmail.com หากต้องการแนะนำโปรแกรมให้ผู้อื่น โปรดส่งลิงก์ของ repository นี้แทนการส่งไฟล์

รายละเอียดทั้งหมดอยู่ในไฟล์ [LICENSE](LICENSE)

---

<a id="english"></a>

# Taxora (English)

[ภาษาไทย](#taxora) | **English**

Taxora is a desktop application for Windows and Mac for recording and calculating Thai taxes. It has a clean, minimal interface, needs no accounting background, and runs entirely on your own computer.

This repository is used **only to distribute Taxora installers and updates**. It does not contain the application's source code.

## Key features

- **Yearly overview** showing total income, deductions, tax due, and the amount payable or refundable, plus which return to file (P.N.D. 90 or P.N.D. 91) and its deadline.
- **Records** for every income type under Section 40(1) to 40(8) of the Revenue Code, deductions, expenses, and tax already withheld. Totals flow into the tax calculation automatically, with an income summary by payer.
- **Document scanning** that reads images or PDF files of receipts, tax invoices, and payslips, extracting details such as the merchant, date, amounts, VAT, and taxpayer ID, then suggests a category for you to review and confirm before saving.
- **Phone upload** by scanning an on-screen QR code to send photos of documents from your phone to the app over the same Wi-Fi network.
- **Tax calculators** based on the rules for tax year 2569 (2026), covering:
  - Personal income tax (automatically comparing calculation methods 1 and 2)
  - Value added tax and P.P. 30
  - Withholding tax
  - Corporate income tax
  - Specific business tax and stamp duty
  - Land and building tax
  - Taxes and fees on the sale of a house or land
  - Inheritance tax and gift tax
- **Backup** by exporting and importing all your data to a file.
- **Automatic updates** that check for new versions, download in the background, and install when you close the app. On Mac, the app notifies you and opens the download page instead.

## Privacy

- All data is stored only on your computer. No tax or personal data is sent to any server.
- Document reading is performed offline on your computer.
- **Taxora never stores images or document files.** They are read in memory and discarded immediately. Only the numbers and text you confirm are saved.
- The internet connection is used only to check for and download updates from this repository.

## System requirements

- Windows 10 or Windows 11, 64-bit, with administrator rights to install and update
- Or a Mac running macOS 13 or later, with Apple Silicon (M1 or later) or Intel
- An internet connection to download and receive updates (everyday use works offline)

## Installing on Windows

1. Go to the [Releases](https://github.com/PnameF/Taxora-releases/releases/latest) page and download `Taxora-Setup-x.y.z.exe` from the latest version.
2. Run the downloaded file and choose an installation folder (Program Files by default).
3. Approve the Windows administrator prompt when it appears.
4. If Windows SmartScreen warns about an unknown publisher, click "More info" and then "Run anyway". The installer is not code-signed.
5. During installation, a Windows Firewall rule is added for your local network only, so that phone upload can work.

## Installing on Mac

1. Go to the [Releases](https://github.com/PnameF/Taxora-releases/releases/latest) page and download `Taxora-Mac-x.y.z.dmg`. One file works on every Mac chip.
2. Open the downloaded file and drag the Taxora icon to the Applications folder.
3. Open Taxora from Applications. The first time, macOS says it cannot verify the developer, because the app is not signed with Apple. Close that message.
4. Go to System Settings > Privacy & Security, scroll down, click Open Anyway, and confirm with your Mac password. You may need to repeat this after installing a new version.
5. Read and accept the license agreement when the app opens for the first time.
6. If macOS asks about accepting incoming network connections when you use phone upload, click Allow.

Download installers only from this repository. Files obtained elsewhere may have been tampered with and are not authorized for distribution.

## Updating

When a new version is available, Taxora downloads it in the background and installs it when you close the app, or you can click restart on the update banner to update right away.

On Mac, Taxora tells you when a new version is available. Click the notice to open the download page, quit Taxora, then drag the new version over the old one in Applications.

Your saved data is kept after updating.

## Uninstalling

On Windows, go to Settings > Apps > select Taxora > Uninstall. On Mac, drag Taxora from Applications to the Trash. We recommend exporting a backup file before uninstalling.

## Disclaimer

Taxora's results are estimates intended only to help you plan. They are not legal, accounting, or tax advice, and Taxora does not file returns with the Revenue Department. Verify your figures with the Revenue Department or a qualified professional before filing or paying any tax.

## License

Taxora is proprietary software. All rights reserved. You may download, install, and use it for your own use only. **You may not distribute, pass on, re-upload, sell, or publish the installer or any part of the software without prior written permission from the copyright holder.** To request permission, email friendaly.stu@gmail.com. If you would like to recommend Taxora to someone, please share a link to this repository instead of the file.

See [LICENSE](LICENSE) for the full terms.
