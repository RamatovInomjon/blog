---
title: "\"Data labelling\"ni SI'ga bersak bo'ladimi?"
date: 2026-12-26
categories:
  - News
tags: [ai, computer vision, yolo, dataset]
excerpt: "Dataset uchun rasmlarni endi AI ham belgilab beradi. Qancha turadi, qaysi rasmlarda adashadi va o'zingizga mos modelni qanday tanlaysiz?"
---

Kamera kaska kiymagan ishchini topsin desangiz, avval modelga kaskani o'rgatasiz. Buning uchun minglab rasmni ochib, har bir kaskaning atrofiga ramka (bounding box) chizish kerak. Bu ishni data labelling yoki annotation deyishadi. Deylik, bitta rasmga bir daqiqa ketdi. Unda 1000 ta rasm 16 soatdan oshadi, ya'ni ikki kunlik ish.

Endi ramkani sun'iy intellekt (AI) chizadi, siz tekshirib, tuzatasiz. Lekin AI hamma rasmni ham birdek eplay olmaydi.

## Narxi qancha?

YOLO modellarini chiqaradigan Ultralytics [62 ta modelga](https://www.ultralytics.com/benchmarks/vlm) bir xil rasmlarni belgilatib, natijasini solishtirgan. Shulardan to'rttasi:

| Model | 1000 ta rasm narxi | Ball (mAP50) |
|---|---|---|
| Claude Opus 5.6 | $15,35 | 0,605 |
| Claude Sonnet 5.6 | $8,33 | 0,598 |
| GPT-6.1 Terra | $4,36 | 0,559 |
| Claude Haiku 5.5 | $0,37 | 0,420 |

Eng yuqori ball 1. Model narsani topsa va ramkani joyiga to'g'ri qo'ysa, bali oshadi.

10 000 ta rasmni Opus'ga bersangiz, 150 dollardan oshadi, GPT-6.1 Terra'da 44 dollar chiqadi. Ballari esa bir-biriga yaqin. Haiku 4 dollarga ham bormaydi, lekin ko'proq adashadi. Tuzatishga ketadigan vaqtingizni ham hisobga oling.

## Birinchi o'rindagi modelni olaveraymi?

Shoshilmang. Jadvaldagi ball 36 xil rasm to'plamining o'rtachasi. [Har birini alohida](https://www.ultralytics.com/blog/claude-opus-5-6-auto-annotation) ko'rsangiz, birinchi o'rindagi Opus ba'zi to'plamlarda boshqalardan ancha orqada qolgan:

| Rasmda nima qidirilgan | Opus 5.6 | Eng yaxshi natija |
|---|---|---|
| Do'kon kassasidagi mahsulotlar | 0,95 | Opus'ning o'zi |
| Yo'ldagi yoriq va chuqurlar | 0,66 | Sonnet 5.6: 0,75 |
| Qon hujayralari | 0,69 | Gemini 4 Carbon: 0,92 |
| Tennis to'pi | 0,43 | Sonnet 5.6: 0,77 |

Ko'krak rentgenidan sil izlarini topishda esa Opus nol olgan. Tibbiyot rasmlarini AI belgilagan bo'lsa, ularni albatta shifokor tekshirishi kerak.

Bu raqamlar ham taxminiy. Har bir to'plamdan atigi 10 ta rasm olingan, boshqa 10 tasi olinsa, ball o'zgarishi mumkin. Shuning uchun 0,605 bilan 0,598 orasidagi farqqa qarab model tanlamang. Ultralytics'ning o'zi AI bilan rasm belgilash xizmatini sotadi, reytingda o'zining modellari ham bor. Natijalarni mustaqil tekshirgan odamni ham uchratmadik.

## O'z rasmlaringizda sinab ko'ring

Buning uchun 20-50 ta rasm yetadi:

1. Loyihangizdan har xil rasm tanlang. Qorong'i, xira, odam gavjum rasmlar ham bo'lsin.
2. Hammasini avval o'zingiz belgilab chiqing. Modellarning javobini shunga solishtirasiz.
3. O'sha rasmlarning belgilanmagan nusxasini 2-3 ta modelga bering. Nimani qidirayotganingizni inglizcha, aniq yozing: "object" emas, "safety helmet". Ultralytics platformasida buni kod yozmasdan qilsa bo'ladi, Claude uchun o'zingizning API kalitingizni ulaysiz.
4. Har bir modelning xatosini tuzating va uchta narsani yozib boring: nechta ramkani o'chirdingiz, nechtasini qo'shdingiz, necha daqiqa ketdi.

Masalan, birinchi model 5 ta ortiqcha ramka chizdi, lekin hech narsani o'tkazib yubormadi. Ikkinchisi ortiqcha chizmadi, lekin 5 ta kaskani ko'rmay ketdi. Ko'pincha birinchisi qulay: ortiqcha ramka ko'zga tashlanib turadi, bir bosishda o'chirasiz. Model o'tkazib yuborgan kaskani esa rasmdan o'zingiz qidirib topasiz.

Hech qaysi model eplay olmasa ham, xafa bo'lmang. Bir necha yuz rasmni qo'lda belgilab, kichkina YOLO modelini o'qiting. Keyingi rasmlarga ramkani o'sha chizib beradi, siz tuzatasiz.

## Boshlashdan oldin

- **Hamma rasmni o'zingiz ko'rib chiqing.** Noto'g'ri ramka qolib ketsa, modelingiz o'sha xatoni o'rganadi.
- **Rasmni yuborishga haqqingiz bormi?** Rasmlar AI kompaniyasining serveriga ketadi. Rasmda odamlarning yuzi yoki mijozning ombori ko'rinib tursa, avval ruxsat oling.

**Manba:** [Ultralytics blogi](https://www.ultralytics.com/blog/claude-opus-5-6-auto-annotation), [Ultralytics reytingi](https://www.ultralytics.com/benchmarks/vlm)
