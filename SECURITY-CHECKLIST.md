# Security checklist — ZG Live Jam

## Azure App Service → Settings → Environment variables (ต้องตั้งเอง ไม่อยู่ใน repo)
| ชื่อ | ต้องเป็น |
|---|---|
| `SESSION_SECRET` | สตริงสุ่มยาว ≥ 32 ตัวอักษร (ถ้าไม่ตั้ง cookie ล็อกอินเดาได้) — เปลี่ยนค่า = ทุกคนต้องล็อกอินใหม่ |
| `ADMIN_PIN` | ไม่ใช่ค่าเริ่มต้นเดิม (หรือปิดด้วย `ALLOW_ADMIN_PIN=0` แล้วใช้ role อย่างเดียว) |
| `APP_BASE_URL` | โดเมน https ที่ใช้จริง |
| `SECURITY_CONTACT` | อีเมล/URL ของทีมที่รับแจ้งช่องโหว่ → เปิด `/.well-known/security.txt` |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | ถ้าใช้ Spotify Gen. |

## GitHub (เจ้าของ repo)
- Settings → Branches → Protect `main`: Require a pull request + Require status checks (`CI (pull request checks) / check`)
- ปัจจุบัน push เข้า `main` = deploy production ทันที (workflow `main_zg-live-jam.yml`)

## DNS / Cloudflare (เจ้าของโดเมน)
- DNSSEC: ยังไม่เปิด (ไม่มี DS ที่ .com)
- CAA: ยังไม่มี (ถ้าจะเพิ่ม ต้องรวม CA ที่ Azure managed certificate ใช้ออกใบรับรอง)
- ตรวจว่า `livejam.zygenplay.com` ชี้ถูกต้อง (ตอนตรวจ ไม่พบ A/CNAME)
