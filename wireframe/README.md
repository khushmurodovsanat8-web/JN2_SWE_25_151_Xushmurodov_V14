# UI Wireframe (14-variant: Avtomobil yuvish shoxobchasi navbati)

Mijozning kelishini tasdiqlash oynasi (NavbatSahifasi) sxematik ko'rinishi:

'''text
+----------------------------------------------------+
|              AVTOYUVISH NAVBAT TIZIMI              |
+----------------------------------------------------+
|  Mijoz: Xushmurodov San'atjon                      |
|  Avtomobil: 01 M 526 UC (Chevrolet Tracker)        |
|  Boks raqami: #2                                   |
|  Belgilangan vaqt: 14:00                           |
|                                                    |
|  Qoida: 5 daqiqadan ko'p kechikilsa, navbat        |
|  avtomatik bekor qilinib, keyingisiga o'tadi.      |
|                                                    |
|        +----------------------------------+        |
|        |        [  KELDIM  ]              |        |
|        +----------------------------------+        |
|                                                    |
|  Holat: Kutilmoqda...                              |
+----------------------------------------------------+
'''

### Tugma bosilganda chiqadigan xabarlar:
* Kechikish ≤ 5 daqiqa: "Xush kelibsiz! Boksga kiring" (Boks holati: band)
* Kechikish > 5 daqiqa: "Kechikdingiz! Navbat keyingisiga o'tdi" (Boks holati: bo'sh)
