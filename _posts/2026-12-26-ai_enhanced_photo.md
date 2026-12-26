---
title: "AI xira rasmni tiniqlashtirmaydi, qaytadan chizadi"
date: 2026-12-26
categories:
  - News
tags: [ai, computer vision, opencv]
excerpt: "Sherif idorasi tarqatgan rasmda ayol chips ushlab turibdi, asl videoda esa qo'lida ichimlik bor. Xira kadrni AI'da yaxshilash nega xavfli va o'rniga nima qilsa bo'ladi?"
---

Kaliforniyada bir ayol birovning ostonasidan yegulik va posilka olib ketgan. Eshikdagi kamera uni yozib olgan, lekin video xira. Fresno okrugi sherif idorasi "taniganlar xabar bersin" deb Facebook'ka videoni qo'ygan, yoniga tip-tiniq rasm ham qo'shgan.

Videoda ayolning qo'lida ikkita banka ichimlik bor. Rasmda esa chips.

Mahalliy [ABC30 telekanali tekshirsa](https://abc30.com/post/fresno-county-sheriffs-office-suspect-photo-was-altered-ai-experts-warn-legal-risks/20177265/), rasmda OpenAI dasturlari (masalan, ChatGPT) qoldiradigan ko'rinmas belgi bor ekan. Rasmni bergan uy egasi AI ishlatmaganini aytgan. Mutaxassislar ham bu yerda yomon niyat ko'rmagan: kimdir shunchaki rasm aniqroq ko'rinsin degan bo'lsa kerak. Telekanal murojaat qilgandan keyin rasm olib tashlangan.

## Chips qayerdan chiqdi?

Rasmlarni tekshirish bo'yicha mutaxassis Hani Farid buni shunday tushuntirgan: ayol bitta chips paketini tishlab olgan ekan, AI shuni ko'rib, qo'liga ham chips chizib qo'ygan. Ayolning qizil poyabzaliga Nike belgisini ham chizib qo'ygan. Buning sababi boshqa: model ilgari Nike yozuvli qizil krossovkalarni ko'rgan.

Gap shundaki, xira kadrda mayda detallar umuman qolmagan. Buni kichkina tajribada ko'rsa bo'ladi. Quyidagi kod ikkita rasm yasaydi: birida COLA, ikkinchisida CHIPS deb yozilgan. Keyin ikkalasini 16 marta kichraytiradi. Kod sizga kerak bo'lmasa, tagidagi xulosani o'qib qo'ya qoling:

```python
import cv2
import numpy as np

N = 16  # 16x16 piksel bitta pikselga aylanadi

def yozuv(matn):
    img = np.full((160, 480), 128, np.uint8)
    cv2.putText(img, matn, (20, 110), cv2.FONT_HERSHEY_SIMPLEX, 3, 150, 12)
    return img.astype(np.float32)

def kichraytir(img):
    return cv2.resize(img, None, fx=1/N, fy=1/N, interpolation=cv2.INTER_AREA)

def kattalashtir(img):
    return np.kron(img, np.ones((N, N), np.float32))

a = yozuv("COLA")
b = yozuv("CHIPS")
# CHIPS yozuvi qoladi, faqat har bir katakning o'rtacha rangi COLA'niki bilan tenglashadi
b = b - kattalashtir(kichraytir(b)) + kattalashtir(kichraytir(a))

print(np.abs(a - b).max())                          # 33.9: rasmlar har xil
print(np.abs(kichraytir(a) - kichraytir(b)).max())  # 0.0: kichraygani bir xil
```

Natija: katta rasmlarda yozuv har xil, kichraygani esa bir xil. To'g'ri, CHIPS rasmini ataylab shunday chiqadigan qilib yasadik. Lekin xulosa o'zgarmaydi: qo'lingizda faqat kichraygan rasm bo'lsa, aslida COLA yozilganmi yoki CHIPS, bilib bo'lmaydi. Hech qanday model ham bilolmaydi, faqat ehtimoli kattarog'ini tanlaydi.

## Demak, umuman ishlatmaslik kerakmi?

Oilaviy eski rasmni chiroyli qilmoqchi bo'lsangiz, bemalol. Odamni tanish yoki moshina raqamini o'qish kerak bo'lsa, boshqa gap.

Farid 2024-yilda hamkasbi bilan yuz rasmlarini yaxshilaydigan 12 ta usulni [tekshirgan](https://farid.berkeley.edu/downloads/publications/cvprw24b.pdf). Ba'zi sharoitda ular yuzni tanib olishga yordam bergan. Ba'zida esa yuzga aslida yo'q chizgilarni qo'shib, boshqa odamga o'xshatib qo'ygan. Eng yomoni, yaxshilangan rasmning o'ziga qarab, AI yordam berdimi yoki adashtirdimi, bilib bo'lmaydi.

## Kamerangizdagi video kerak bo'lib qolsa

1. Asl faylni bering. Telegram'dan o'tgan nusxasi yoki skrinshot emas, kameradan ko'chirilgan faylning o'zi bo'lsin.
2. Kerakli daqiqani aytib qo'ying, kadrni o'zingiz "yaxshilamang".
3. Kadr bilan o'zingiz ishlamoqchi bo'lsangiz, bittasiga emas, bir nechtasiga qarang. Qimirlamay turgan narsa bo'lsa, ketma-ket kadrlarning o'rtachasini olish shovqinni (rasmdagi mayda dog'larni) kamaytiradi va yangi narsa qo'shmaydi. Yurib ketayotgan odam uchun bu usul o'zicha ish bermaydi.
4. Birov bergan rasm shubhali bo'lsa, asl videoni so'rang va ikkalasini yonma-yon qo'yib solishtiring. Bu voqeada ham farq shundoq ko'rinib turgan edi.
5. Rasmni [OpenAI'ning tekshirish sahifasiga](https://openai.com/verify) yuklab ko'rsa bo'ladi. Belgi chiqsa, rasm OpenAI dasturidan o'tgan. Chiqmasa, bu hali hech narsani isbotlamaydi: rasm qattiq siqilsa yoki qirqilsa, belgi [o'chib ketishi mumkin](https://help.openai.com/en/articles/8912793), boshqa kompaniyalarning AI'sini esa bu sahifa tekshirmaydi.

Kuzatuv kamerasi dasturini yozayotgan bo'lsangiz, bitta maslahat: foydalanuvchiga yaxshilangan kadrni ko'rsatsangiz ham, asl kadrni o'chirmang va qaysi biri AI'dan o'tganini yozib qo'ying.

**Manba:** [ABC30](https://abc30.com/post/fresno-county-sheriffs-office-suspect-photo-was-altered-ai-experts-warn-legal-risks/20177265/), [Norman va Farid tadqiqoti](https://farid.berkeley.edu/downloads/publications/cvprw24b.pdf), [OpenAI](https://help.openai.com/en/articles/8912793)
