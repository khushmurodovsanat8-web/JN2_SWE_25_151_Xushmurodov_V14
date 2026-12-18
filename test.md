# Test holatlari va xatolik hisoboti (14-variant)

Asosiy qoida: 5 daqiqa kechikkan navbat keyingisiga o'tadi.

## 1. Test holatlari jadvali

| ID | Shart (Given) | Harakat (When) | Kutilgan natija (Then) | Turi |
|---|---|---|---|---|
| T-01 | Mijoz 14:00 ga yozilgan, soat 13:58 (kechikish yo'q) | "Keldim" tugmasini bosadi | "Xush kelibsiz! Boksga kiring", boks holati "band" | oddiy |
| T-02 | Mijoz 14:00 ga yozilgan, soat 14:05 (aynan 5 daqiqa kechikish) | "Keldim" tugmasini bosadi | Navbat saqlanadi, "Xush kelibsiz! Boksga kiring", boks holati "band" | chegaraviy |
| T-03 | Mijoz 14:00 ga yozilgan, soat 14:06 (6 daqiqa kechikish) | "Keldim" tugmasini bosadi | Navbat bekor bo'ladi, "Kechikdingiz! Navbat keyingisiga o'tdi", boks holati "bo'sh" | chegaraviy |
| T-04 | Navbat bekor qilingan | Mijoz yana "Keldim" tugmasini bosadi | Xato xabari: "Navbat faol emas, qayta navbat oling" | xato holat |
| T-05 | 1-mijoz 6 daqiqa kechikdi, 2-mijoz kutmoqda | Tizim kechikishni tekshiradi | 1-mijoz navbati bekor bo'lib, 2-mijozga xabar yuboriladi | oddiy |

## 2. Xatolik hisoboti (Bug Report)

| Maydon | Mazmuni |
|---|---|
| ID va sarlavha | BUG-01. 6 daqiqa kechikkan mijozning navbati bekor qilinmayapti |
| Qaysi test | T-03 |
| Qadamlar | 1) 14:00 ga navbat olingan hisob bilan kirish; 2) Vaqtni 14:06 (6 daqiqa kechikish) ga sozlash; 3) "Keldim" tugmasini bosish |
| Kutilgan natija | Navbat bekor qilinib, "Kechikdingiz! Navbat keyingisiga o'tdi" xabari chiqishi kerak |
| Haqiqiy natija | Tizim >= 10 daqiqa shartini tekshirgani sababli mijoz boksga kiritib yuborildi |
| Jiddiyligi | Yuqori: asosiy biznes qoida (5 daqiqa kechikish) buziladi |
