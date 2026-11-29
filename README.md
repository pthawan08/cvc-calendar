# ปฏิทินกลาง · Christ's Vision Church

ปฏิทินกลางสำหรับสต๊าฟ ดูว่าวันนี้ใครทำอะไร เสนองานเข้าวาระประชุม และอนุมัติหลังประชุม

- หน้าเว็บ: `index.html` ไฟล์เดียว (HTML + CSS + JavaScript)
- ฐานข้อมูล: Supabase โปรเจกต์ PLK ตาราง `cal_events`, `cal_members`, `cal_verses`
- ล็อกอิน: LINE (`custom:line` ตัวเดียวกับระบบสต๊าฟ)
- สิทธิ์: สต๊าฟ = ดู, หัวหน้าฝ่าย = ดู + เสนองาน, แอดมิน = ทุกอย่าง + อนุมัติ

ถ้าเปลี่ยนลิงก์เว็บ ต้องเพิ่มลิงก์ใหม่ใน Supabase > Authentication > URL Configuration > Redirect URLs (ต่อท้ายด้วย `/**`)
