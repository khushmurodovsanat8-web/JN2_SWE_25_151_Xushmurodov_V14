# Tizim arxitekturasi (14-variant: Avtomobil yuvish shoxobchasi navbati)

## 1. Tanlangan arxitektura uslubi
Ushbu loyiha uchun 3 qatlamli (Layered Architecture) uslubi tanlandi.

## 2. Qatlamlar va ularning vazifalari
1. Taqdimot qatlami (UI / Presentation Layer):
   - Komponent: NavbatSahifasi
   - Vazifasi: Mijozga navbat holatini ko'rsatish, "Keldim" tugmasini qabul qilish va tizim xabarlarini ("Xush kelibsiz!", "Navbat keyingisiga o'tdi") ekranga chiqarish.
2. Biznes mantiq qatlami (Business Logic Layer):
   - Komponent: NavbatXizmati
   - Vazifasi: 5 daqiqa kechikish qoidasini tekshirish (kechikish <= 5 yoki > 5), navbatni tasdiqlash yoki bekor qilib keyingisiga o'tkazish.
3. Ma'lumotlar qatlami (Data Layer):
   - Komponentlar: Mijoz, Avtomobil, Boks, Navbat
   - Vazifasi: Mijozlar, ularning avtomobillari, bokslar holati ("bo'sh", "band") va navbat yozuvlarini saqlash hamda yangilash.

## 3. Nima uchun aynan shu uslub tanlandi?
- Soddalik va tartib: Har bir qatlam o'z vazifasini bajaradi, kodni tushunish va o'zgartirish oson.
- Kengaytirish qulayligi: Kelajakda mobil ilova yoki Telegram bot qo'shmoqchi bo'lsak, faqat UI qatlamini o'zgartirish kifoya — biznes mantiq (5 daqiqa qoidasi) o'zgarishsiz qoladi.
