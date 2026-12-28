---
title: "YOLO OCR o'zbekcha matnni qanday o'qiydi? Uch alifboda sinadik"
date: 2026-12-28
categories:
  - News
tags: [ai, computer vision, ocr, yolo]
excerpt: "YOLO26-OCR lotin va yangi alifboni deyarli xatosiz o'qidi, kirillda esa ҳ va ў harflarida qoqildi. Sinov natijalari va modelni tekshiradigan qisqa kod."
---

Hujjatni rasmga olasiz, dastur undagi matnni ko'chirib beradi. Buni OCR deyishadi. Ultralytics 22-dekabrda YOLO oilasiga shunday modellarni qo'shdi. Ilgari buning uchun ikkita model kerak edi: biri so'zni topadi, ikkinchisi o'qiydi. Endi hammasini bitta model qiladi.

Kompaniya ularni yetti tildagi 350 ta hujjatda sinagan, o'zbekcha ular orasida yo'q. Kirill bo'yicha alohida natija ham berilmagan. Shuning uchun o'zimiz sinab ko'rdik.

## Natija

Har alifboda ikkitadan, jami oltita yangilik matnini olib, ikki xil shriftda sahifa qildik. Keyin har bir sahifadan yana bitta nusxa olib, telefonda olingan suratdek qiyshiq va xira qildik. Jami 24 ta sahifa bo'ldi.

Jadvalda har 100 ta so'zdan nechtasi to'g'ri o'qilgani turibdi: birinchi raqam toza sahifada, ikkinchisi "surat"da. YOLO'ning ikkita o'lchamini sinadik: m kattarog'i, n eng kichigi.

| | YOLO26m-OCR (82 MB) | YOLO26n-OCR (9 MB) | Tesseract |
|---|---|---|---|
| Lotin | 99 / 99 | 96 / 93 | 99 / 82 |
| Yangi alifbo (ş, ç, ö, ğ) | 99,6 / 98 | 93 / 85 | 73 / 51 |
| Kirill | 78 / 71 | 69 / 44 | 98 / 68 |

Videokartasiz, 4 yadroli protsessorda kichik model (n) bir sahifani 1 soniyacha, kattarog'i (m) 5 soniyacha o'qidi.

## Kirillda nega qoqildi?

Har bir OCR modelining o'z belgilar ro'yxati bo'ladi, ro'yxatda yo'q harfni u hech qachon yozmaydi. Bu modelda 21 mingdan ortiq belgi bor, lekin "ҳ" yo'q. Natijada "шаҳар" o'rniga "шахар" chiqadi, ba'zan "ҳ" butunlay tushib qoladi.

"Ў"da ahvol boshqacha. U ro'yxatda bor, belarus tilida ham ishlatiladi. Shunga qaramay, model 156 martadan birida ham uni to'g'ri yozmadi, goh "й", goh "у" dedi, goh tashlab ketdi. Demak, harf ro'yxatda turgani ham yetarli emas, sinab ko'rish kerak. "Қ" va "ғ"ni esa deyarli har safar to'g'ri o'qidi.

Tesseract boshqa narsada oqsaydi: o'zbek lotini uchun chiqarilgan `uzb` tili bilan ş, ç, ö, ğ harflarini bir marta ham to'g'ri o'qimadi. Yangi alifbodagi hujjatlar ko'paysa, buni hisobga olish kerak bo'ladi.

## O'zingiz tekshirib ko'ring

Avval `pip install ultralytics` qiling, versiyasi 8.4.253 yoki undan yangi bo'lsin.

```python
from ultralytics import YOLO

model = YOLO("yolo26m-ocr.pt")   # birinchi safar o'zi yuklab oladi, 82 MB

# 1. Model qaysi harflarni biladi?
for harf in "ўқғҳЎҚҒҲşçğö":
    print(harf, harf in model.model.vocab)

# 2. Rasmdagi matnni o'qish
natija = model("hujjat.jpg")[0]
print(" ".join(soz["text"] for soz in natija.texts))
```

Kod kompyuteringizda ishlaydi, hujjat hech qayerga yuborilmaydi. Shaxsiy hujjatni saytdagi demo sahifaga tashlamang, u yerda fayl Ultralytics serveriga ketadi.

## Qaysi birini tanlash kerak?

- **Lotin yoki yangi alifbo:** YOLO26m-OCR'dan boshlang.
- **Kirill, toza skan:** Tesseract, o'zbek kirilli uchun `uzb_cyrl` tili bilan.
- **Kirill, telefonda olingan surat:** ikkalasi ham hozircha yetarli emas. Qog'ozni tekislab, yorug'roq joyda qayta suratga oling.
- **Summa, sana, pasport raqami:** qaysi modelni olsangiz ham, odam ko'rib chiqsin.

Yana ikki narsani bilib qo'ying. YOLO26-OCR'ni o'z hujjatlaringizda qo'shimcha o'qitib bo'lmaydi, Ultralytics bunga hali imkon bermagan. Litsenziyasi esa AGPL-3.0: kodi yopiq mahsulotga qo'shmoqchi bo'lsangiz, pullik litsenziya kerak.

Bizning sinovga ham to'liq suyanib qolmang: sahifalar kompyuterda yasalgan, qo'lyozma, muhr, eskirgan qog'oz yo'q edi. Tanlashdan oldin o'zingizning 20-30 ta hujjatingizda tekshiring.

Manba: [Ultralytics blogi](https://www.ultralytics.com/blog/ocr-benchmark), [Ultralytics qo'llanmasi](https://docs.ultralytics.com/guides/ocr/)
