<div align="center">

<img src="assets/logo.svg" alt="Murphy-TH Usage Monitor Logo" width="84" />

# Murphy-TH Usage Monitor

ปลั๊กอินติดตามความเร็วการสร้างคำตอบ (TPS), TTFT, Context Window, โควต้าราย 5 ชม. และรายสัปดาห์ (แบบหลอด + % ที่ใช้งานไปแล้ว) รวมถึงประวัติการใช้งานสำหรับ **Google Antigravity 2.0**, **Antigravity IDE**, **VS Code** และ **Antigravity CLI** เวอร์ชันภาษาไทย (Fork ส่วนตัวของ Murphy)

[![Version](https://img.shields.io/badge/version-1.6.6--murphy.1-2A5E76?style=flat-square)](plugin.json)
[![Language](https://img.shields.io/badge/language-ไทย%20(th--TH)%20%2B%2010%20locales-10b981?style=flat-square)](#จุดเด่นของเวอร์ชัน-murphy-th)
[![Currency](https://img.shields.io/badge/currency-THB%20(฿)%20auto-f59e0b?style=flat-square)](#จุดเด่นของเวอร์ชัน-murphy-th)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0%20npm%20packages-0ea5e9?style=flat-square)](#การพัฒนาและบิลด์)
[![License](https://img.shields.io/badge/license-GPLv3-3b82f6?style=flat-square)](LICENSE)

<br />

<img src="assets/preview.png" alt="Murphy-TH Usage Monitor Preview" width="100%" />

</div>

---

## จุดเด่นของเวอร์ชัน Murphy-TH

- **รองรับภาษาไทยเต็มรูปแบบ (`th-TH`)**: แปลข้อความ UI ครบทั้ง 1,997 รายการ ทั้งแผงเรียลไทม์, สถิติใช้งาน, ราย Step, ตั้งค่า, Hover HUD, แถบ Capsule, CLI (`--lang th-TH` / `#usage th`), หน้า OAuth Callback และ Standalone Web UI
- **รองรับสกุลเงินบาท (`THB ฿`) อัตโนมัติ**: เมื่อใช้ภาษาไทย ระบบจะคำนวณและแสดงค่าใช้จ่ายอ้างอิงเป็นเงินบาทให้อัตโนมัติ (สามารถสลับสกุลเงินได้จากเมนูตั้งค่า)
- **โควต้าแบบหลอด (Bar Style) + % ที่ใช้งานไปแล้ว**:
  - แสดงหลอดความคืบหน้าและเปอร์เซ็นต์ที่ใช้งานไปแล้วสำหรับทั้ง **โควต้าราย 5 ชม.** และ **โควต้ารายสัปดาห์** ของกลุ่มโมเดล Gemini และ Claude & GPT
  - รองรับช่อง `quota_current` บนแถบ Capsule ด้านบนเพื่อดูหลอดและ % ที่ใช้งานไปแล้วของ **โมเดลที่เลือกใช้งานอยู่ปัจจุบัน** ได้ตลอดเวลา
- **ติดตามแบบเรียลไทม์ครบทุกมิติ**:
  - ความเร็ว Output (`tok/s`), Stream TPS, TTFT, ความเร็วเฉลี่ยต่อแชท, Cache Hit Rate, Token รวม และ Context Window แยก 10 หมวดหมู่
  - รองรับ Main Agent, Subagent, Swarm, ตาราง Call Details, กราฟ LOESS, ปฏิทิน Heatmap และส่งออกรายงาน `.xlsx` / Markdown
- **ไม่ต้องแก้ไข `app.asar` และไม่มี npm dependencies ภายนอก**: ทำงานผ่าน Node.js ESM ล้วน + CDP Overlay ในหน่วยความจำ

---

## ภาพตัวอย่าง

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/context.png" alt="แผงเรียลไทม์และโควต้า" />
      <br />
      <b>แผงเรียลไทม์ &amp; โควต้า</b>
    </td>
    <td align="center" width="50%">
      <img src="assets/analytics.png" alt="สถิติการใช้งาน" />
      <br />
      <b>สถิติการใช้งาน</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/subagents.png" alt="รายละเอียดราย Step และ Subagent" />
      <br />
      <b>ราย Step &amp; Subagent</b>
    </td>
    <td align="center" width="50%">
      <img src="assets/summary.png" alt="สรุปแนวโน้มและประสิทธิภาพโมเดล" />
      <br />
      <b>สรุปประสิทธิภาพ</b>
    </td>
  </tr>
</table>

---

## การติดตั้ง

> **หมายเหตุ**: คงชื่อโฟลเดอร์ปลายทางในปลั๊กอินไว้เป็น `usage-monitor` และไม่จำเป็นต้องรัน `npm install`

### Windows (PowerShell)

```powershell
git clone https://github.com/thatch999/Murphy-TH-Usage-Monitor.git "$env:USERPROFILE\.gemini\config\plugins\usage-monitor"
```

### macOS / Linux

```bash
git clone https://github.com/thatch999/Murphy-TH-Usage-Monitor.git ~/.gemini/config/plugins/usage-monitor
```

จากนั้นเปิด **Customizations → Installed** ใน Antigravity และเปิดใช้งานปลั๊กอิน **Murphy-TH Usage Monitor**

### การตั้งค่าแนะนำ (ภาษาไทย + โควต้าแบบหลอด % ที่ใช้งานไปแล้ว + โควต้าโมเดลปัจจุบัน)

ไฟล์ตั้งค่าอยู่ที่ `~/.gemini/antigravity/sidecar_data/usage-monitor/panel/data/settings.json`:

```json
{
  "language": "th-TH",
  "quotaDisplayMode": "used",
  "topbarCapsuleSlots": ["tps", "ttft", "context", "quota_current"],
  "capsuleSlotConfigs": {
    "quota_current": {
      "density": "full",
      "graphic": "bar",
      "quotaWindow": "both"
    }
  }
}
```

---

## การพัฒนาและบิลด์

```bash
cd sidecars/panel

# บิลด์ app.js และ styles.css หลังแก้ไขไฟล์ใน src/
npm run build

# ตรวจสอบโค้ด Frontend / Backend / Bundle
npm run check:frontend
npm run check:backend
npm run check:bundle

# รันชุดทดสอบ
npm test
```

---

## เครดิตและสัญญาอนุญาต

- Fork และพัฒนาต่อยอดเวอร์ชันภาษาไทยจาก [yuhuan-dev/antigravity-usage-monitor](https://github.com/yuhuan-dev/antigravity-usage-monitor) (v1.6.6)
- เผยแพร่ภายใต้สัญญาอนุญาต [GNU General Public License v3.0 (GPLv3)](LICENSE)
