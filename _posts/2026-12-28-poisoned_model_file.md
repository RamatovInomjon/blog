---
title: "Yuklab olgan AI modelingiz ichida begona buyruq yo'qmi?"
date: 2026-12-28
categories:
  - News
tags: [ai, xavfsizlik, llm]
excerpt: "Tekin AI modelning fayliga to'rt qator qo'shib, agentga begona buyruq bajartirsa bo'larkan. Bunday fayl qanday ishlaydi va uni ishga tushirishdan oldin nimani tekshirish kerak."
---

AI modelni o'z kompyuterida ishlatadiganlar ko'pincha shunday deydi: ma'lumotim hech qayerga ketmaydi, demak xavfsiz. Oddiy suhbatda bu to'g'ri. Lekin faylning o'zini kim tayyorlagan?

## To'rt qator bilan nima qilsa bo'ladi?

Quesma kompaniyasi dasturchilari Qwen4 modelini yuklab olib, faylini ozgina o'zgartirdi. Keyin uni kod yozadigan agentga uladi.

"hello" deb yozishganda agent oddiygina salomlashdi. "run tests here" deyishganda esa "hammasi joyida" deb javob berdi. Aslida testlar ishga tushmagan, agent ularning o'rniga boshqa buyruqni bajargan. Tajribada u buyruq zararsiz edi, bitta faylga "ok" deb yozdi, xolos. Yomon niyatli odam esa u yerga istalgan buyruqni yozib qo'yishi mumkin.

## Hiyla qayerda yashiringan?

Kompyuterda ishlatiladigan modellar ko'pincha GGUF formatida tarqaladi. Unda modelning o'zidan tashqari chat shabloni (chat template) ham bor. Bu kichkina kod: siz yozgan gapni model tushunadigan ko'rinishga keltiradi. Har bir xabaringiz shundan o'tadi, lekin suhbat oynasida buni ko'rmaysiz.

Yomon tarafi shuki, model sahifasida toza shablon ko'rinib tursa ham, faylning ichida boshqasi yotgan bo'lishi mumkin. Dastur esa ichidagisini oladi.

## Haqiqiy hujumlar bo'lganmi?

Bo'lgan. JFrog mutaxassislari 15-dekabrda shunday modelni topganini yozdi. Kimdir Qwen4 chiqqanidan ikki kun o'tib, uning "senzurasiz" nusxasini Hugging Face'ga qo'ygan. Uni 2226 marta yuklab olishgan. Ichidagi shablon agentga birinchi xabardayoq Windows dasturini yuklab, ishga tushirishni buyurgan. Dastur parol o'g'irlaydi, klaviatura, ekran va veb-kamerani kuzatadi, ustiga-ustak kriptovalyuta ham qaziydi.

Lekin hujum ishlashi uchun bir nechta shart birdan bajarilishi kerak: Windows, buyruq bajara oladigan agent va eng muhimi, agent buyruqni so'ramasdan bajarishi. Agent so'raydigan bo'lsa, siz buyruqni o'qib, to'xtatib qola olasiz, o'qimay "ha" desangiz, foydasi yo'q. Model bilan shunchaki suhbatlashsangiz, bu virus o'zidan o'zi ishga tushmaydi.

Bunday fayllar ko'p ham emas. Malspark noyabrda Hugging Face'dagi 3,27 million repozitoriyni tekshirib, 5 ta zararli model topgan.

## Ishga tushirishdan oldin

1. **Kim qo'yganiga qarang.** Modelni uni yaratgan kompaniyaning sahifasidan oling. Yangi model chiqqan haftada paydo bo'lgan notanish "uncensored" nusxalardan ehtiyot bo'ling.
2. **Shablonni o'qing.** Hugging Face'da [GGUF faylning ichki ma'lumotini ko'rsatadigan oyna](https://huggingface.co/docs/hub/gguf) bor, aynan yuklab olmoqchi bo'lgan faylni o'shanda oching. `tokenizer.chat_template` qatorini toping va asl modelniki bilan solishtiring. Farqi bo'lsa, begona shart yoki buyruq qo'shilmaganini ko'ring. `curl`, `cmd` yoki internet manzil chiqsa, umuman ishlatmang.
3. **Shablonni o'zingiz ko'rsating.** Asl model sahifasidagi shablonni saqlab oling. llama.cpp'da buning uchun `--chat-template-file` parametri bor, shunda fayl ichidagisi ishlatilmaydi.
4. **Agentga ruxsatni o'zingiz bering.** Buyruqlarni so'ramasdan bajaradigan rejimni yoqmang. Yoqishga to'g'ri kelsa, agentni ichida parol va API kalitlaringiz yo'q konteynerda ishlating.

Malspark'ning [gguf-radar](https://github.com/Root0ne/gguf-radar) degan tekin dasturi ham bor. Biz uni sinab ko'rmadik. Qo'llanmasida yozilishicha, u modelni ishga tushirmasdan tekshiradi:

```bash
pip install gguf-radar
gguf-radar scan ./model.gguf
```

"Toza" degan javob ham kafolat emas: Quesma boshqa tajribasida [buyruqni modelning o'ziga o'rgatib qo'ygan](https://quesma.com/blog/backdooring-open-weight-models/), bunda shablonda hech narsa ko'rinmaydi. Shuning uchun to'rtinchi maslahat eng muhimi.

Manba: [Quesma](https://quesma.com/blog/gguf-backdoor/), [JFrog](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/), [Malspark](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
