<a href="https://store.steampowered.com/app/3539440/Metal_Garden/"><img src="https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3539440/library_hero.jpg" alt="Metal Garden บน Steam" width="100%"></a>

<h1 align="center">Metal Garden ภาษาไทย | Thai Mod</h1>

<p align="center">ม็อดแปลไทยจากแฟนเกม เปลี่ยนข้อความภาษาอังกฤษในเกมเป็นภาษาไทย ถอนม็อดแล้วกลับเป็นภาษาอังกฤษ<br>
<sub>Fan-made Thai translation mod for Metal Garden on Steam (Windows). It replaces the game's English text with Thai.</sub></p>

<h2 align="center"><a href="https://github.com/j4cke7/metal-garden-thai/releases/download/v1.0.1-build27420086/Metal-Garden-Thai-build27420086-v1.0.1.zip">⬇️ ดาวน์โหลดม็อด (.zip, 1.7 MiB)</a></h2>

<p align="center">
<b>รุ่น 1.0.1</b> · อัปเดต 19 ธ.ค. 2569 · ใช้กับ Steam (Windows) build 27420086<br>
<sub>ใช้ลิงก์นี้เท่านั้น ปุ่ม Code สีเขียวของ GitHub ไม่ใช่ไฟล์ม็อด</sub>
</p>

<p align="center">
<a href="#ติดตั้ง">วิธีติดตั้ง</a> · <a href="https://github.com/j4cke7/metal-garden-thai/releases/tag/v1.0.1-build27420086">มีอะไรใหม่</a> · <a href="https://store.steampowered.com/app/3539440/Metal_Garden/">หน้าเกมบน Steam</a> · <a href="https://github.com/j4cke7/metal-garden-thai/issues">แจ้งปัญหา</a> · <a href="https://github.com/j4cke7">ม็อดเกมอื่น</a>
</p>

## ติดตั้ง

1. ปิดเกม แล้วแตกไฟล์ ZIP ทั้งหมดไว้ที่ไหนก็ได้ อย่าเปิด `Install.cmd` จากในไฟล์ ZIP โดยตรง
2. ดับเบิลคลิก `Install.cmd` แล้วรอจนขึ้นว่าเสร็จ ถ้าตัวติดตั้งหาเกมไม่เจอ จะเปิดหน้าต่างให้เลือกโฟลเดอร์เกม มีรุ่นเก่า (1.0.0) ติดตั้งอยู่ก็ติดตั้งทับได้เลย ไม่ต้องถอนก่อน
3. ภาษาไทยอยู่ในช่องภาษาอังกฤษ ถ้าเกมขึ้นหน้าเลือกภาษาตอนเปิดครั้งแรก ให้เลือก **English** ถ้าเคยเลือกภาษาอื่นไว้ ให้เลือก **English** ในเมนูภาษา

## ถอนม็อด

ปิดเกม แล้วดับเบิลคลิก `Uninstall.cmd` ในโฟลเดอร์ที่แตกไว้ จึงควรเก็บโฟลเดอร์นี้ไว้

<details>
<summary><b>ปัญหาที่รู้แล้ว</b></summary>

- บางบรรทัดขึ้นบรรทัดใหม่กลางคำ เพราะเกมตัดบรรทัดได้เฉพาะตรงช่องว่าง แต่ภาษาไทยไม่เว้นวรรคระหว่างคำ ยังไม่มีวิธีแก้ที่ได้ผลดีกว่านี้

</details>

<details>
<summary><b>ติดตั้งไม่ได้?</b></summary>

- Windows ขึ้นหน้าต่างเตือนตอนเปิด `Install.cmd`: กด **More info** แล้ว **Run anyway** ตัวติดตั้งเป็นสคริปต์ที่อ่านได้ในหัวข้อตรวจไฟล์ด้านล่าง
- ม็อดนี้ทำมาสำหรับเกมบน Steam (Windows) เท่านั้น
- Steam อัปเดตเกมแล้ว: รอม็อดรุ่นใหม่ `Uninstall.cmd` ยังถอนได้
- แจ้งว่าไฟล์เกมถูกแก้ไข: ใน Steam คลิกขวาที่เกม > **Properties > Installed Files > Verify integrity of game files** แล้วติดตั้งใหม่
- ยังไม่หาย: [แจ้งปัญหา](https://github.com/j4cke7/metal-garden-thai/issues)

</details>

<details>
<summary><b>ตรวจไฟล์และสัญญาอนุญาต</b></summary>

- ตัวติดตั้งเป็นสคริปต์ PowerShell ที่อ่านได้: [Patch.ps1](source/Patch.ps1)
- SHA-256 ของ ZIP: `88e755a4821488bce8700fee952581843fbbfb3e48fd20e3b691118e28fa2340`
- [สัญญาอนุญาตฟอนต์](licenses/): Chakra Petch, Kanit, Mitr, Sarabun ใช้ SIL OFL 1.1 ผสานเข้ากับฟอนต์ของเกม

</details>

---

<p align="center"><a href="https://github.com/j4cke7"><b>ดูม็อดภาษาไทยของเกมอื่น</b></a></p>

<p align="center"><sub>ม็อดนี้เป็นงานแปลโดยแฟนเกม ไม่มีส่วนเกี่ยวข้องกับผู้พัฒนาหรือผู้จัดจำหน่าย Metal Garden</sub></p>
