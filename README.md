# Revit AI

Arxitektura chizmalarini (PDF, DXF, DWG) Autodesk Revit ichida **tahrirlanadigan Revit elementlariga** —
sathlar, devorlar, eshiklar, derazalar, yopmalar va xonalarga — aylantiruvchi plagin. Chizma shu
kompyuterning o‘zida tahlil qilinadi; ish vaqtida internet kerak emas.

## Yuklab olish

### ⬇️ [RevitAI-Setup-0.2.0.exe ni yuklab olish](https://github.com/odilov-a/revit-ai/releases/download/v0.2.0/RevitAI-Setup-0.2.0.exe) (141 MB)

Shu bitta fayl yetarli: uni yuklab oling va ikki marta bosing (pastdagi «O‘rnatish» bo‘limi). Qolgan fayllar va
keyingi versiyalar — [Releases](https://github.com/odilov-a/revit-ai/releases) sahifasida.

| Fayl | Nima uchun |
|---|---|
| `RevitAI-Setup-<versiya>.exe` | **O‘rnatuvchi** — oddiy foydalanuvchi uchun shu fayl yetarli |
| `RevitAI-<versiya>-qollanma.pdf` | O‘rnatish va ishlatish bo‘yicha o‘zbekcha qo‘llanma |
| `RevitAI-<versiya>.msi` | Administrator huquqisiz, faqat o‘zingiz uchun o‘rnatish, yoki IT xizmati uchun ovozsiz o‘rnatish |
| `RevitAI-<versiya>-litsenziyalar.zip` | Litsenziya, AGPL-3.0 matni, uchinchi tomon komponentlarining litsenziyalari |
| `revitai-engine-source-<versiya>.zip` | To‘liq manba kodi: plagin va tahlil moduli |
| `SHA256SUMS.txt` | Har bir faylning SHA-256 nazorat yig‘indisi |

## Talablar

- Windows 10 yoki 11, **x64**.
- **Autodesk Revit 2026 yoki 2027** (o‘rnatuvchi 2025 ni ham taniydi; Revit 2024 qo‘llab-quvvatlanmaydi).
  Revit Revit AI bilan birga berilmaydi, uning litsenziyasi alohida.
- Setup.exe uchun Windows administrator huquqi: u dasturni kompyuterdagi barcha foydalanuvchilar uchun
  o‘rnatadi. Microsoft Visual C++ kutubxonasi bo‘lmasa, uni ham o‘zi o‘rnatadi.

## O‘rnatish

1. Revitni yoping.
2. `RevitAI-Setup-<versiya>.exe` ni ikki marta bosing. Windows "Windows protected your PC" oynasini
   ko‘rsatsa, **More info** → **Run anyway** ni bosing: dasturning raqamli imzosi hali yo‘q.
3. **«O‘rnatish»** ni bosing. Windows ruxsat so‘raganda ("Unknown publisher") **Yes** ni bosing.
4. **«Revit AI o‘rnatildi»** chiqqach **«Yopish»** ni bosing.
5. Revitni oching; imzosiz plagin haqidagi oynada **Always Load** ni tanlang. Lentada **Revit AI** paneli
   paydo bo‘ladi.

Yangi versiya chiqqanda uning Setup.exe faylini xuddi shunday ishga tushirasiz: eski versiya almashtiriladi,
loyihalar va sozlamalar saqlanadi. O‘chirish: Windows **Settings → Apps → Installed apps** ro‘yxatidan
**Revit AI**. Batafsil — qo‘llanmada (`RevitAI-<versiya>-qollanma.pdf`).

Faylni tekshirish (ixtiyoriy): `certutil -hashfile RevitAI-Setup-<versiya>.exe SHA256` natijasi
`SHA256SUMS.txt` dagi qator bilan bir xil bo‘lishi kerak.

## Holat — o‘rnatishdan oldin o‘qing

- Bu **sinov versiyasi** (pre-release).
- O‘rnatuvchining tuzilishi (o‘rnatish, yangilash, ta’mirlash, o‘chirish) GitHub ning Windows serverida sinov
  fayllari bilan avtomatik sinalgan, lekin **aynan shu Setup.exe Revit o‘rnatilgan kompyuterda hali
  o‘rnatib ko‘rilmagan**.
- Plaginning o‘zi hozircha faqat **Revit 2027.4** da ishlatib ko‘rilgan; **Revit 2026 da hali ishga
  tushirilmagan**.
- Aniqlik faqat sun’iy (generatsiya qilingan) chizmalarda o‘lchangan; haqiqiy chizmalar bo‘yicha aniqlik hali
  o‘lchanmagan. Natijani har doim tekshiring.
- Raqamli imzo yo‘q.

## Litsenziya va manba kodi

Revit AI — erkin dastur. Copyright (C) 2026 Akbar Odilov. U **GNU Affero General Public License 3-versiyasi**
(AGPL-3.0) shartlari asosida beriladi: [NOTICE.txt](NOTICE.txt), to‘liq matn — [LICENSE](LICENSE). Dastur
**hech qanday kafolatsiz** beriladi.

Har bir versiyaning to‘liq manba kodi (Revit plagini va tahlil moduli, ularni qurish skriptlari va
o‘rnatuvchi) shu versiyaning reliz sahifasida: `revitai-engine-source-<versiya>.zip`; uni qanday qurish
arxiv ichidagi `README-SOURCE.txt` da yozilgan. Uchinchi tomon komponentlari (PyMuPDF/MuPDF, CPython va
boshqalar) o‘z litsenziyalarida qoladi: `RevitAI-<versiya>-litsenziyalar.zip` dagi `THIRD-PARTY-NOTICES.txt`.

Autodesk va Revit — Autodesk, Inc. ning savdo belgilari. Revit AI Autodesk bilan bog‘liq emas va Autodesk
tomonidan tasdiqlanmagan.
