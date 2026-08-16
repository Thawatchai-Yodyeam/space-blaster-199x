# 🚀 Space Blaster 199X (Modern Retro Arcade)

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-Synth_Procedural-9cf?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**เกมยานยิงอาร์เคดย้อนยุคสไตล์เรโทร 90s พร้อมระบบ 2-Player Co-op, คลื่นบอสสุดเร้าใจ และระบบสังเคราะห์เสียงสังเคราะห์ (Web Audio API Synthesizer)**

[🎮 เล่นเกมออนไลน์ (Demo)](#-การ-deploy-ขึ้นเล่นออนไลน์) • [✨ จุดเด่นของเกม](#-จุดเด่นและระบบของเกม) • [🕹️ วิธีการเล่นและการควบคุม](#️-การควบคุม-controls) • [🚀 การติดตั้ง](#-การติดตั้งและรันเกมในเครื่อง)

---

</div>

## 🌌 เกี่ยวกับเกม (About The Game)

**Space Blaster 199X** คือเกมแนว 2D Top-Down Vertical Scrolling Shoot 'Em Up (Shmup) ที่ถูกสร้างสรรค์ขึ้นด้วย **Vanilla JavaScript + HTML5 Canvas ล้วน 100% (No External Library)** ถ่ายทอดกลิ่นอายเกมตู้ยุค 199X ผสานกับเทคโนโลยีเว็บยุคใหม่ ให้เฟรมเรตลื่นไหล 60 FPS พร้อมเอฟเฟกต์ CRT Scanlines, Particle Engine ระเบิดสะใจ และระบบเสียง Chiptune SFX ที่สังเคราะห์คลื่นเสียง Realtime ด้วย Web Audio API

---

## ✨ จุดเด่นและระบบของเกม (Features)

- 👥 **ระบบผู้เล่น 1P & 2P Local Co-Op:** เล่นคนเดียวหรือชวนเพื่อนมาร่วมบินยานยิงพร้อมกันบนคีย์บอร์ดเดียวกัน
- 🛸 **ยานรบ 3 รูปแบบ (Hangar Selection):**
  - ⚡ **Cyber Interceptor:** ความเร็วสูง คล่องตัว หลบหลีกกระสุนง่าย
  - 💥 **Plasma Striker:** เกราะเดลต้าหนา พลังยิงพลาสม่าจู่โจมรุนแรง
  - 🛡️ **Void Phantom:** ขับเคลื่อนด้วยพลังงานมิติมืด มีสนามพลังบาเรียหนาแน่น
- 🎚️ **เลือกระดับความยากได้ 4 ระดับ (Difficulty Modes):**
  - `EASY`: เริ่มต้น 5 ชีวิต กระสุนศัตรูช้า เล่นสบาย
  - `MEDIUM`: เริ่มต้น 3 ชีวิต ความเร็วและเลือดศัตรูสมดุล (+8%)
  - `HARD`: เริ่มต้น 2 ชีวิต กระสุนศัตรูถี่และรวดเร็ว (+16%)
  - `GOODNIGHT (INSANE)`: ความท้าทายขั้นสูงสุด เลือดศัตรู +50% และบอสเกิดพร้อมกันหลายตัว!
- 🔫 **ระบบอัปเกรดอาวุธ & อาวุธพิเศษ (Arsenal System):**
  - อัปเกรดปืนหลัก (LV.1 - LV.4) กระจายเลเซอร์แบบหลายลำกล้อง
  - 🚀 **Homing Missiles:** ขีปนาวุธติดตามเป้าหมายอัตโนมัติ
  - 💣 **Nuclear Bomb:** ระเบิดทำลายล้าง ล้างกระสุนศัตรูทั้งหน้าจอ
  - 💥 **Scatter Plasma:** กระสุนกระจายรอบทิศทาง 360 องศา
  - 🛡️ **Energy Shield:** เกราะป้องกันดูดซับความเสียหาย
- 🔊 **Web Audio API Synth Engine:** เสียงเลเซอร์ ระเบิด และเอฟเฟกต์ สังเคราะห์จากคลื่นเสียง Oscillator แบบเรียลไทม์ โหลดเร็ว ไม่ต้องพึ่งพาไฟล์เสียงภายนอก
- 📱 **Mobile & Desktop Responsive:** รองรับการเล่นบนมือถือด้วยระบบทัชสกรีนเสมือนจริง (Virtual D-Pad & Touch Buttons)

---

## 🕹️ การควบคุม (Controls)

### 👤 โหมดเล่นคนเดียว (1 Player Mode)

| คำสั่ง | ปุ่มบนคีย์บอร์ด (Desktop) | ปุ่มบนมือถือ (Mobile) |
| :--- | :--- | :--- |
| **เคลื่อนที่ 8 ทิศทาง** | `W`, `A`, `S`, `D` หรือ `Arrow Keys (ลูกศร)` | Virtual D-Pad (ซ้ายล่าง) |
| **ยิงปืนหลัก** | ยิงอัตโนมัติ (Auto-Fire) | ยิงอัตโนมัติ (Auto-Fire) |
| **ใช้อาวุธพิเศษ (Special)** | `Spacebar` / `Q` / `E` | ปุ่ม `SPECIAL` (ขวาล่าง) |
| **หยุดเกมชั่วคราว (Pause)** | `P` หรือ `Esc` | ปุ่ม `[ || PAUSE ]` |
| **เปิด / ปิดเสียง (Mute)** | `M` | ปุ่ม `[ 🔊 SOUND ]` |

### 👥 โหมด 2 คน (2 Players Co-Op Mode)

| ผู้เล่น | การเคลื่อนที่ (Move) | อาวุธพิเศษ (Special Weapon) |
| :--- | :--- | :--- |
| **Player 1 (สีฟ้า)** | `W` (ขึ้น), `A` (ซ้าย), `S` (ลง), `D` (ขวา) | `Q` หรือ `E` |
| **Player 2 (สีทอง)** | `↑` (ขึ้น), `←` (ซ้าย), `↓` (ลง), `→` (ขวา) | `Spacebar` หรือ `Enter` |

---

## 🛠️ โครงสร้างโปรเจกต์ (Project Structure)

```text
space-blaster-199x/
├── .gitignore              # กำหนดไฟล์ที่ไม่ต้องการให้อัปโหลดขึ้น Git
├── index.html              # หน้าโครงสร้างเกม (Canvas, HUD, Screens)
├── style.css               # สไตล์กราฟิก Cyberpunk/Neon & CRT Scanlines
├── game.js                 # แกนหลักระบบเกม ฟิสิกส์ AI ศัตรู และ Particles
├── audio.js                # ระบบ Web Audio API Sound Synthesizer
├── README.md               # เอกสารคู่มือและรายละเอียดของโปรเจกต์
└── รายงาน Game D&D.pdf     # รายงานการออกแบบและการพัฒนาเกม (Game Design Doc)
```

---

## 💻 การติดตั้งและรันเกมในเครื่อง (Local Setup)

โปรเจกต์นี้เขียนด้วย **Pure Web Technology** จึงสามารถเปิดเล่นได้ทันทีโดยไม่ต้องติดตั้ง Node.js หรือ Compiler ใดๆ:

1. **Clone Repository ลงเครื่อง:**
   ```bash
   git clone https://github.com/Thawatchai-Yodyeam/space-blaster-199x.git
   ```
2. **เปิดเล่นเกม:**
   - ดับเบิ้ลคลิกเปิดไฟล์ `index.html` บนเบราว์เซอร์ (Chrome, Edge, Firefox, Safari) ได้ทันที
   - หรือเปิดด้วยโปรแกรม **Live Server** ใน VS Code / Antigravity

---

## 🌐 การ Deploy ขึ้นเล่นออนไลน์ (Deploy to Web)

### 1. วิธี Deploy บน GitHub Pages (แนะนำ & ง่ายที่สุด)
1. ไปที่แท็บ **Settings** ของ Repository บน GitHub
2. เลือกเมนู **Pages** (แถบเมนูด้านซ้าย)
3. ใต้หัวข้อ **Build and deployment > Source** ให้เลือก `Deploy from a branch`
4. เลือก Branch: `main` และโฟลเดอร์: `/ (root)` แล้วกด **Save**
5. รอประมาณ 1-2 นาที คุณจะได้ URL เว็บเกม เช่น:  
   `https://Thawatchai-Yodyeam.github.io/space-blaster-199x/`

### 2. วิธี Deploy บน Vercel / Netlify
1. ล็อกอินเข้าใช้งาน [Vercel](https://vercel.com) หรือ [Netlify](https://www.netlify.com)
2. เลือก **Import Git Repository** แล้วเลือกโปรเจกต์ `space-blaster-199x`
3. ตั้งค่า Build Command เป็น **ว่างไว้ (ไม่ต้องกรอก)** และ Publish Directory เป็น `./`
4. กด **Deploy** เพื่อรับลิงก์เล่นเกมได้ทันที

---

## 👨‍💻 ผู้พัฒนา (Developer)

- **ผู้สร้างสรรค์:** Thawatchai Yodyeam ([@Thawatchai-Yodyeam](https://github.com/Thawatchai-Yodyeam))
- **วิชา:** Game Design & Development (Year 3)

---

<div align="center">
⭐ หากคุณชื่นชอบเกมนี้ อย่าลืมกด <b>Star</b> ให้กับ Repository นี้นะครับ! ⭐
</div>
