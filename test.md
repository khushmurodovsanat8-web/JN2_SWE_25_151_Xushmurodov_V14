# Test holatlari (14-variant: Avtomobil yuvish shoxobchasi navbati)

Asosiy qoida: 5 daqiqa kechikkan navbat bekor qilinib, keyingisiga o'tadi.

| ID | Test holati (Ssenariy) | Kiritiladigan ma'lumot | Kutilayotgan natija | Holat |
|---|---|---|---|---|
| TC-01 | Mijoz o'z vaqtida keldi | Belgilangan: 14:00, Kelgan: 14:00 (kechikish: 0 daqiqa) | Navbat tasdiqlanadi, boks holati "band", xabar: *"Xush kelibsiz! Boksga kiring"* | O'tdi |
| TC-02 | Chegaraviy holat (roppa-rosa 5 daqiqa) | Belgilangan: 14:00, Kelgan: 14:05 (kechikish: 5 daqiqa) | Navbat tasdiqlanadi (kechikish <= 5), boks holati "band" | O'tdi |
| TC-03 | Kechikib kelish (6 daqiqa) | Belgilangan: 14:00, Kelgan: 14:06 (kechikish: 6 daqiqa) | Navbat bekor qilinadi, boks "bo'sh", navbat keyingisiga o'tadi | O'tdi |
| TC-04 | Navbatdan oldinroq kelish | Belgilangan: 14:00, Kelgan: 13:55 (kechikish: -5 daqiqa) | Navbat tasdiqlanadi, boks holati "band" | O'tdi |
| TC-05 | Katta kechikish | Belgilangan: 14:00, Kelgan: 14:25 (kechikish: 25 daqiqa) | Navbat bekor qilinadi, xabar: *"Kechikdingiz! Navbat keyingisiga o'tdi"* | O'tdi |
| TC-06 | Mavjud bo'lmagan navbat ID | navbatId = 9999 | Tizim xatolik xabarini qaytaradi: *"Navbat topilmadi"* | O'tdi |
