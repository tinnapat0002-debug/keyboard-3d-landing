# Prompt: Landing Page วิดีโอ Scroll-Scrubbing สไตล์ Cinematic

> วิธีใช้: ก็อปทั้งบล็อกด้านล่างไปวาง แล้วเปลี่ยนชื่อไฟล์วิดีโอ + เนื้อหาข้อความตามสินค้าของคุณ

---

ช่วยสร้าง Landing Page (ไฟล์ `index.html` ไฟล์เดียว ใช้ HTML/CSS/Vanilla JS ไม่ใช้ไลบรารี) สำหรับโปรโมทสินค้า โดยมีวิดีโอชื่อ `<ชื่อไฟล์วิดีโอ>.mp4` อยู่ในโฟลเดอร์เดียวกัน ทำตามสเปกต่อไปนี้ให้ครบทุกข้อ:

## 1. เตรียมไฟล์วิดีโอก่อนเขียนโค้ด (สำคัญที่สุด)

ตรวจไฟล์วิดีโอด้วย ffprobe ก่อน — ถ้ามี keyframe น้อย (วิดีโอ AI มักมีแค่ 1 ตัว) การ seek ตาม scroll จะค้าง ต้อง encode ใหม่เป็นไฟล์ `video_scrub.mp4` ด้วย ffmpeg โดย:

- ทุกเฟรมเป็น keyframe: `-g 1 -keyint_min 1` (หัวใจของความลื่น)
- ถ้ามีลายน้ำ ให้หาตำแหน่งแล้วลบด้วย `delogo` (อย่าใช้กล่องสีทับ)
- ลด noise/รอยภาพแตกด้วย `hqdn3d=3:2:6:4` (ห้ามใส่ unsharp — มันขยายรอยแตก)
- อัปสเกลเป็น 1080p: `scale=1920:1080:flags=lanczos`
- เกรดสีขาวดำแบบหนัง: `eq=contrast=1.06:brightness=-0.02:saturation=0.0`
- ใส่ขอบมืด: `vignette=PI/4.6`
- คุณภาพสูง: `-c:v libx264 -preset slow -crf 16 -pix_fmt yuv420p -movflags +faststart -an`

## 2. โครงสร้างหน้า

- ส่วน scroll: container สูง `600vh` ข้างใน `position: sticky; top: 0; height: 100vh` วิดีโอเต็มจอ browser แบบ full-bleed (`object-fit: cover`) ไม่มีกรอบ ไม่มีขอบมน
- ใต้ส่วน scroll มีแค่ **footer เดียว** (โลโก้ / ลิงก์ SHOP, SUPPORT, WARRANTY, CONTACT / ไอคอนโซเชียล / copyright) ไม่มี section อื่น
- `<video>` ต้องมี `muted playsinline preload="auto"` — **ห้าม** ใส่ `autoplay` หรือ `loop`

## 3. ระบบ Video Scrubbing (Vanilla JS + requestAnimationFrame)

- ผูก scroll progress (0–1) ของ container เข้ากับ `video.currentTime` โดยตรง — เลื่อนลงวิดีโอเดินหน้า เลื่อนขึ้นวิดีโอถอยหลัง
- ใน rAF loop ให้ lerp เวลาเข้าหาเป้าหมาย (factor ~0.18) ให้ภาพไล่ตามนุ่มๆ
- **รอ event `seeked` ก่อนสั่ง seek ครั้งถัดไป** (กันคำสั่ง seek ชนกันจนเฟรมค้าง) พร้อม timeout 250ms ปลดล็อกถ้า `seeked` ไม่ยิง
- "prime" ตัว decoder ด้วย `video.play().then(pause)` ครั้งแรกที่ผู้ใช้เลื่อน/แตะจอ
- รองรับกรณี metadata โหลดเสร็จก่อนสคริปต์ (เช็ก `video.duration` ตรงๆ ด้วย)

## 4. ข้อความบนวิดีโอ (ภาษาอังกฤษ โปรโมทฟีเจอร์สินค้า)

- Hero กลางจอตอนเริ่ม: พาดหัวใหญ่ + ซับไลน์ + ตัวบอก "SCROLL" เด้งเบาๆ — fade out ใน 14% แรกของการเลื่อน
- Caption โปรโมท 4 ช่วง สลับซ้าย–ขวา กำหนดช่วงแสดงด้วย `data-range="start,end"` (สัดส่วน scroll เช่น 0.18,0.36 / 0.40,0.58 / 0.62,0.80 / 0.84,1.01) fade in–out ที่ขอบช่วงละ 25%
- แต่ละ caption มี: แท็กตัวเลขในกรอบ pill (เช่น "01 — KEYCAPS") + หัวข้อใหญ่ + คำอธิบายสั้น, ช่วงสุดท้ายมีปุ่ม CTA (PRE-ORDER NOW พื้นขาวตัวดำ)
- มีจุด progress dots แนวตั้งขอบขวากลางจอ บอกว่าอยู่ช่วงไหน

## 5. โทนภาพและสไตล์ (มินิมอล เทา–ดำ cinematic)

- พื้นหลังเว็บ `#0d0d0e` วิดีโอใส่ CSS `filter: grayscale(1) brightness(0.82) contrast(1.1)` ให้กลืนกัน
- ทับวิดีโอด้วย scrim ไล่เฉดมืดซ้าย–ขวา–บน–ล่าง ให้ตัวหนังสืออ่านชัดทุกตำแหน่ง
- **Film grain เคลื่อนไหว**: SVG feTurbulence เป็น data-uri, opacity 0.07, animation ขยับแบบ steps(4) วนทุก 0.9s
- ฟอนต์ Montserrat (Google Fonts) น้ำหนัก 300–900, หัวข้อ uppercase ตัวหนา 900
- **Glow ขาว** ที่พาดหัวทุกตัว: text-shadow 3 ชั้น (คมใกล้ → ฟุ้งกลาง → จางไกล) + เงาดำรองให้อ่านออก
- **สีตัด (accent) ฟ้าไอซ์ `#5fe3ff`** ใช้กับ: คำเน้นในพาดหัว hero (พร้อม glow สีฟ้าของตัวเอง), แท็กหมายเลข, จุด progress ที่ active, จุดท้ายโลโก้, ปุ่ม AUTO ตอนทำงาน — เก็บไว้ใน `--accent` ให้เปลี่ยนง่าย

## 6. ระบบ Auto-scroll

- หน้าเลื่อนเองช้าๆ อัตโนมัติ เริ่มหลังโหลด 1.5 วิ (ถ้ายังอยู่บนสุด) — เลื่อนครบทั้ง section ใน **24 วินาที** (เก็บเป็นค่าคงที่ `AUTO_DURATION` ปรับได้)
- ขับด้วย `window.scrollBy` ใน rAF loop เดียวกับ scrubbing
- ปุ่มลอยมุมขวาล่าง "AUTO / PAUSE" (พื้นทึบเบลอ backdrop-filter, ขอบ pill) กดสลับเล่น–หยุด
- ผู้ใช้ wheel / touch / กดปุ่มใดๆ = หยุด auto ทันที, เลื่อนถึงจุดจบวิดีโอแล้วหยุดเอง

## 7. Navbar + Responsive

- Navbar ลอยบนสุดในจอวิดีโอ: โลโก้ซ้าย + ปุ่ม "BUY NOW" ขอบ pill ขวา (hover เป็นพื้นขาวตัวดำ)
- จอแคบ (<760px): caption ย้ายลงล่างซ้ายทั้งหมด, ซ่อน progress dots

เสร็จแล้วช่วยเช็กว่าวิดีโอ scrub ตาม scroll ได้จริง ถ้าภาพค้างให้ตรวจจำนวน keyframe ของไฟล์วิดีโอเป็นอย่างแรก
