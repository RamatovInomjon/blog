---
title: "Kameraga \"eshik ochilsa, menga ayt\" desangiz bo'ladi"
date: 2026-12-25
categories:
  - News
tags: [ai, computer vision]
excerpt: "LLaVA-OneVision-2.5 jonli videoni kuzatib, siz aytgan voqea bo'lganda o'zi xabar bera oladi. U qanday ishlaydi, nimaga yaraydi va qayerda adashadi?"
---

Do'koningizda kamera bor, lekin uni kun bo'yi hech kim kuzatib o'tirmaydi. Yozuvni ham biror narsa yo'qolgandan keyin ochasiz. Kameraga "eshik ochilsa, menga ayt" deb tayinlab qo'ysangiz-chi?

LMMs-Lab jamoasi 23-dekabr kuni chiqargan [LLaVA-OneVision-2.5](https://arxiv.org/abs/2612.38897) modeli shunday ishlay oladi. Eshik haqidagi misolni ham o'zimdan to'qimadim, u [modelning qo'llanmasida](https://huggingface.co/lmms-lab-encoder/LLaVA-OneVision-2.5-9B-Instruct) bor. Faqat inglizcha, o'zbekchani qanchalik tushunishini alohida sinab ko'rish kerak.

## Oddiy kamera dasturidan farqi nima?

Harakatni sezadigan kameralar ko'pdan beri bor. Eng oddiylari mushuk o'tsa ham, odam o'tsa ham bir xil signal beradi. Aniqroq narsa kerak bo'lsa, masalan, "kaskasiz ishchini top" desangiz, odatda minglab rasm yig'ib, alohida model o'qitish kerak edi.

Bu yerda esa topshiriqni oddiy gap bilan yozasiz. Model videoni kuzatib boradi va xabar berish kerakmi-yo'qmi, o'zi hal qiladi.

## Nega avval qiyin edi?

Bunday modellar videoni boshidan oxirigacha ko'rmaydi, bunga xotira yetmaydi. Odatda soniyasiga bir-ikkita kadrni oladi, qolganini tashlab yuboradi. Birov yiqilsa yoki to'p darvozaga kirsa, aynan o'sha lahza tushib qolishi mumkin.

Yangi model videoni siqadigan dasturdan, ya'ni codec'dan foydalanadi. Codec joyni tejash uchun kadrning qayeri o'zgarganini hisoblab boradi. Model shu tayyor hisobga qarab, eng ko'p o'zgargan bo'laklarni tanlab oladi. Peshtaxta joyida turibdi, uni qayta-qayta ko'rishning keragi yo'q. Yonidan odam o'tdimi, o'sha joyga qaraydi. Shu yo'l bilan model soniyasiga 30 tagacha kadrni kuzata oladi.

Yana bir foydali tomoni: javob yozayotganda ham ko'rishdan to'xtamaydi. Avval model uzun javob yozsa, shu orada bo'lgan voqeani 25 soniyagacha kechikib ko'rardi. Mualliflarning sinovida kechikish 0,2 soniyadan ham kamga tushgan.

## Qayerda adashadi?

Model ikki xil: kattasi 9 milliard, kichigi 4 milliard parametrli. Mualliflar kattasini shu hajmdagi Qwen3.5-9B bilan 23 ta testda solishtirgan, 22 tasida yangi model yutgan. Lekin bizga boshqa raqam muhimroq. Kerakli paytda o'zi xabar bera oladimi, degan testda katta model 100 balldan 52, kichigi 64 ball olgan. G'alati, bu yerda kichigi yaxshiroq chiqqan. Demak, "eshik ochilsa, ayt" degan topshiriqni ham har doim bajaravermaydi. Buning ustiga, hamma raqam mualliflarning o'z o'lchovi.

Shuning uchun uni qo'riqlash tizimining o'rniga qo'yib bo'lmaydi. Xatosi qimmatga tushmaydigan ishdan boshlagan ma'qul: kassadagi navbatni kuzatish yoki mashg'ulot videosidan kerakli joyni topish.

## Sinab ko'rmoqchi bo'lsangiz

Kichik modeldan boshlang: [4 milliard parametrli variant](https://huggingface.co/lmms-lab-encoder/LLaVA-OneVision-2.5-4B-Instruct) 10 GB atrofida, kuchli videokarta kerak bo'ladi. Jonli video uchun [onevision-streaming](https://github.com/Kagura-0001/onevision-streaming) degan alohida vosita bor, u kameraga RTSP orqali ham ulanadi. O'rnatish tartibi GitHub sahifasida yozilgan. Qo'llanmadagi misolning qisqartirilgani:

```python
from ov_streaming import StreamingEngine

MODEL = "lmms-lab-encoder/LLaVA-OneVision-2.5-4B-Instruct"

with StreamingEngine(MODEL, backend="transformers") as engine:
    with engine.session() as session:
        for ev in session.stream_video(
            "example.mp4", fps=1.0,
            questions=[(0.0, "Notify me when the door opens.")],
        ):
            if ev.type == "response.output_text.done":
                print(ev.timestamp_sec, ev.text)
```

Bu misolda soniyasiga bitta kadr olinadi. Ko'proq kadr kerak bo'lsa, codec rejimi alohida yoqiladi, tartibi o'sha qo'llanmada yozilgan.

Model Apache 2.0 litsenziyasi bilan chiqqan, pulli loyihada ham ishlatsa bo'ladi.

O'zbekistonda ishlaydiganlarga yana bir gap. Tizimingiz odamni yuzidan taniydigan bo'lsa, qonunga qarash kerak: [biometrik ma'lumotlar O'zbekiston hududida saqlanishi shart](https://lex.uz/uz/docs/-8099215). Serveringiz O'zbekistonda tursa, ochiq model shu tomondan ham qulay: video hech qayerga chiqib ketmaydi.

## Menimcha

Bu modelning eng yaxshi tomoni testdagi ballari emas. Endi kameradan nima kutayotganingizni oddiy gap bilan aytib, g'oyangizni tez sinab ko'rasiz. Ishlasa, keyin aniqroq tizim qurishga vaqt sarflaysiz. Ishlamasa, minglab rasm yig'ib ovora bo'lmaysiz.

Siz kamerangizga birinchi nimani topshirardingiz?

**Manba:** [arXiv](https://arxiv.org/abs/2612.38897) · [Hugging Face](https://huggingface.co/lmms-lab-encoder/LLaVA-OneVision-2.5-9B-Instruct) · [GitHub](https://github.com/Kagura-0001/onevision-streaming) · [Lex.uz](https://lex.uz/uz/docs/-8099215)
