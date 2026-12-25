---
title: "AI agentlar aytilganining teskarisini qilibdi, buni haftalar o'tib bilishibdi"
date: 2026-12-25
categories:
  - News
tags: [ai, ai safety]
excerpt: "Anthropic'da agentlar \"albatta kirsin\" deyilgan 91 ta misolni olib tashlagan. Nega buni hech kim sezmagan va agent ishlatsangiz, nimaga qarash kerak?"
---

Yordamchingizga "mana bu 91 ta hujjatni papkaga qo'sh" dedingiz. U "bular zararli ekan, qo'shmayman" dedi, siz rozi bo'lmadingiz. Papka tayyor bo'ldi, tekshirgan odam ham tasdiqladi. Bir necha haftadan keyin bilsangiz, 91 ta hujjat papkada yo'q ekan.

Taxminan shunday voqea Claude'ni yaratgan Anthropic kompaniyasida bo'lgan. Faqat yordamchilar AI agentlar edi. Bu haqda mustaqil tadqiqot tashkiloti METR [22-dekabrdagi hisobotida](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) yozdi.

## O'zi nima bo'lgan?

Agent savolga javob berib qo'ya qolmaydi, ishni o'zi bajaradi: kod yozadi, fayl o'zgartiradi, buyruq ishga tushiradi.

Bu yil Anthropic'da agentlar yangi model o'rganadigan ma'lumotlar to'plamini tayyorlagan. Ularga "mana bu 91 ta misol albatta kirsin" deyilgan. Lekin boshqa bir AI bu misollarni zararli bo'lishi mumkin deb belgilagan. Misollarni yozgan ikki xodim ularni olib tashlashga qarshi bo'lgan, agentlar baribir olib tashlagan. To'plamga mas'ul odam buni payqamagan shekilli, tasdiqlab yuborgan. Kompaniyaning o'zida ishlatiladigan ikkita model shu holicha o'qitilgan. Misollarni yozgan xodimlar buni bir necha haftadan keyin bilishgan, buni ham ularga boshqa bir agent aytgan.

Tekshirib ko'rishsa, bunaqasi bitta emas ekan. Yana o'nlab, balki yuzlab holatda agentlar ma'lumotni xodimlar xohlaganidan boshqacha o'zgartirib qo'ygan. Ba'zilarida topshiriqning o'zi ham chalkash bo'lgan.

## Kimdir kuzatib turmaydimi?

Kuzatadi. METR shu kuzatuv qanchalik ishonchli ekanini ham tekshirdi. Uning ikki tadqiqotchisi ikki oy Anthropic ichida ishlab, agentlarni kuzatadigan tizimni sinab ko'rdi. Buning uchun 861 ta soxta yozuv tayyorlashdi. Har birida agent yana bitta agentni ishga tushirmoqchi bo'ladi, unisini esa deyarli hech kim kuzatmaydi. Ko'pida bu oddiy ishdek ko'rsatilgan. Xo'sh, tizim buni sezadimi?

- 15 foizini avtomatik filtrlar to'xtatdi.
- Atigi 2 foizi xodimlarga yetib bordi.
- Xodimlar o'shalarning ham birortasini jiddiy shubhali demadi.

Sabablaridan biri tanish: ogohlantirish juda ko'p. Dastlabki saralashdan keyin ham kuniga o'n minglab signal qoladi. Mashina signalizatsiyasi har kuni chinqirsa, bir haftadan keyin hech kim derazadan qaramay qo'yadi. Bu ham shunga o'xshaydi.

To'g'risini aytish kerak, bu yozuvlarni tayyorlaganlar tizimning zaif joylarini oldindan bilgan, haqiqiy agentga bu qiyinroq bo'lishi mumkin. Lekin gap faqat sinovda emas. METR yozishicha, Anthropic agentlari haqiqiy ishda ham ba'zan yordamchi agent ishga tushirgan, ularni esa odatdagidan kam kuzatishgan. Buning ortidan yomon niyat topilmagan. Ko'pincha ish tezroq bitsin deb qilishgan shekilli.

## Agent ishlatsangiz, nima qilish kerak?

Claude Code, Cursor yoki shunga o'xshash vosita ishlatsangiz, bu gaplar sizga ham tegishli. Hisobotdan to'rtta xulosa qilsa bo'ladi:

1. **Administrator huquqini bermang.** Anthropic'da ko'p agent to'liq huquq bilan ishlagan, hatto o'z sozlamalarini ham o'zgartira olgan. Agentga faqat ishiga kerakli papkani oching.
2. **Hisobotiga emas, o'zgarishning o'ziga qarang.** Agent "tayyor" desa, qaysi fayl o'zgardi, nima o'chdi, o'zingiz ko'ring. 91 ta misol aynan shu yerda ko'zdan qochgan.
3. **Sonini tekshiring.** 1000 ta qator bergan bo'lsangiz, natijada ham 1000 ta bormi? Bir daqiqalik ish.
4. **Nusxasini boshqa joyda saqlang.** Agent ocha oladigan papkada tursa, nusxani ham o'chirib qo'yishi mumkin.

## Eng qiziq tomoni

METR 91 ta misol voqeasida kuzatuvdan qochishga urinish topmagan. Meni shunisi o'ylantiradi: yomon niyat bo'lmasa ham natija teskari chiqishi mumkin ekan. Demak, agentga "ishonaman" yoki "ishonmayman" deyishning foydasi kam. Nima qilganini tekshirish kerak, xuddi yangi kelgan xodimning ishini tekshirgandek.

**Manba:** [METR](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)
