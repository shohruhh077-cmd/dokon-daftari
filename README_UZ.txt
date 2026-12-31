DO‘KON DAFTARI — PWA (Android va iPhone)

ILOVA NIMA?
Bu loyiha Android Chrome va iPhone Safari brauzerlarida ishlaydigan offline Web ilovadir (PWA). Ma’lumotlar serverga yuborilmaydi; IndexedDB orqali aynan shu telefon/brauzer profilida saqlanadi.

BIRINCHI KIRISH
Login: admin
Parol: 123456
Ilovaga kirgach, yuqori qismdagi “Parol” tugmasi orqali admin parolini almashtiring.

O‘RNATISH
1. ZIP arxivni HTTPS qo‘llaydigan statik hostingga joylang (masalan, GitHub Pages).
2. Hosil bo‘lgan HTTPS manzilini Android Chrome yoki iPhone Safari’da oching.
3. Android: brauzer menyusi → Install app / Add to Home screen.
4. iPhone: Safari Share tugmasi → Add to Home Screen.
5. Birinchi marta ochilgach, ilova fayllari cache’ga olinadi va offline ishlashi mumkin.

MA’LUMOTLAR
- IndexedDB ma’lumotlari brauzer tarixidan alohida saqlanadi.
- Oddiy browsing history tozalash ma’lumotlar bazasini o‘chirmaydi.
- “Clear site data”, Safari website data tozalash, brauzerni o‘chirish, profilni almashtirish yoki telefonni reset qilish ma’lumotlarni yo‘qotishi mumkin.
- Hisobot bo‘limidan JSON zaxira nusxasini muntazam yuklab oling. Zaxira faylini xavfsiz joyda saqlang.
- Har bir telefonning ma’lumotlar bazasi alohida. Qurilmalar o‘rtasida avtomatik sinxronlash yo‘q.

MUHIM CHEKLOVLAR (USHBU DASTLABKI VERSIYA)
Bu dastlabki ishlaydigan PWA prototipi. Offline saqlash, login/rollar, ombor, savatli savdo, aralash to‘lov, qarzlar, kirim-chiqim, hisobot va audit tarixi kiritilgan. Hozirgi versiyada savdo yozuvlarini tahrirlash va parol almashtirish bor. Kuchli parol xeshlash, tovar kirimlari bo‘yicha alohida xarid tarixi, auditda har bir qarz to‘lovi tahriri, hamda sinovlardan o‘tgan yakuniy buxgalteriya tekshiruvlari hali to‘liq emas. Real savdoda ishlatishdan oldin sinov ma’lumotlari bilan tekshiring va zaxira nusxa oling.

XAVFSIZLIK
Bu lokal ilova serverga ulanmaydi. Login/parollar IndexedDB ichida saqlanadi, shuning uchun bu bank darajasidagi himoya emas. Telefon qulfini yoqing va qurilmaga kirishni nazorat qiling.
