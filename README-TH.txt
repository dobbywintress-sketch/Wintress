WINTRESS — คู่มือติดตั้งภาษาไทย
================================

ใน ZIP นี้มีไฟล์เว็บไซต์และระบบหลังบ้านสำหรับนำขึ้น GitHub/Vercel
หมายเหตุ: นี่คือชุดไฟล์ต้นฉบับ ยังไม่ใช่เว็บไซต์ออนไลน์ และยังต้องตั้งค่า Supabase ก่อนใช้งานจริง

ไฟล์สำคัญ
- index.html       หน้าเว็บไซต์สาธารณะ
- admin.html       หน้าเข้าสู่ระบบและจัดการสมาชิก
- supabase/schema.sql   โครงสร้างฐานข้อมูลและกฎสิทธิ์
- supabase/functions/invite-deputy/index.ts   ฟังก์ชันเชิญรองหัวหน้า
- vercel.json      ค่าตั้งต้น Vercel

ขั้นตอนโดยย่อ
1) แตก ZIP ก่อน แล้วอัปโหลดไฟล์และโฟลเดอร์ทั้งหมดเข้า repository GitHub (ไม่ใช่อัปโหลด ZIP ซ้อนอยู่ใน GitHub)
2) สร้างโปรเจกต์ Supabase
3) ใน Supabase > SQL Editor เปิด/วาง supabase/schema.sql แล้วกด Run
4) ใน Supabase > Project Settings > API คัดลอก Project URL และ anon/public key
5) เปิด index.html และ admin.html แล้วแทนที่ YOUR_SUPABASE_URL และ YOUR_SUPABASE_ANON_KEY ด้วยค่าจริงทั้งสองไฟล์
6) สร้างผู้ใช้ Auth สำหรับอีเมลผู้ดูแล แล้วรันคำสั่ง SQL ที่คอมเมนต์ไว้ท้าย schema.sql เพื่อกำหนด LEADER ให้บัญชีนั้น
7) Deploy Edge Function invite-deputy และตั้งค่า secrets: SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY
8) นำ GitHub repository ไป Import ใน Vercel แล้ว Deploy

การกำหนดสิทธิ์
- LEADER: เพิ่ม/แก้ไข/ลบสมาชิกทุกบทบาท และเชิญ DEPUTY LEADER
- DEPUTY LEADER: เพิ่ม/แก้ไข/ลบได้เฉพาะรายการ MEMBER
- MEMBER: ไม่มีสิทธิ์เข้าหน้าแอดมิน ใช้ดูหน้าเว็บสาธารณะเท่านั้น
- อีเมลเข้าสู่ระบบไม่ถูกแสดงในหน้าเว็บสาธารณะ

ข้อควรทราบ
- อย่าใส่ service_role key ใน HTML หรือ GitHub เด็ดขาด
- โค้ดนี้เป็น starter ต้องทดสอบการตั้งค่า Auth, RLS, Storage และ Edge Function ก่อนเปิดใช้งานจริง
- การกำหนด LEADER ครั้งแรกต้องทำผ่าน SQL Editor โดยเจ้าของโปรเจกต์ Supabase
- โปรไฟล์สาธารณะที่มีในชุดเริ่มต้น: Dobby Wintress — LEADER
