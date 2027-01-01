---
title: "Kamera nega kaskali odamni \"kaskasiz\" deydi?"
date: 2027-01-01
categories:
  - News
tags: [ai, computer vision, object detection]
excerpt: "AI \"-siz\" va \"yo'q\" so'zlarini yaxshi tushunmaydi. Ikkita modelda sinab ko'rdik. Xatoni kamaytiradigan oddiy usul va tayyor kod ham bor."
---

Qurilishdagi kameraga "kaskasiz odamni top" dedingiz, u esa kaska kiyib olgan ishchini ko'rsatyapti.

Hozir model o'qitmasdan ham rasmdan narsa topsa bo'ladi: matn yozasiz, u o'sha narsani qidiradi. Bunday modellarni open-vocabulary detector deyishadi. "Kaskasiz odam" deb yozib, qurilishdagi kameraga ulab qo'ysa bo'ladigandek. Lekin amalda unday chiqmadi.

## Sinovimiz

Ochiq [kaskalar datasetidan](https://huggingface.co/datasets/hf-vision/hardhat) ikki xil rasm oldik: birida hamma kaska kiygan, ikkinchisida hamma boshyalang. Keyin modeldan inglizcha "a person without a helmet", ya'ni kaskasiz odamni so'radik.

**Google'ning OWLv2 modeli:**

- 20 ta rasmda hamma kaska kiygan edi, 20 tasida ham "topdim" dedi;
- 20 ta rasmda hamma boshyalang edi, atigi 2 tasida topdi.

**Grounding DINO'ning kichik versiyasi:**

- kaska kiyganlar: 40 ta rasmning 40 tasida "topdim" dedi;
- boshyalanglar: 40 ta rasmning 39 tasida topdi. Ya'ni kaska bormi-yo'qmi, baribir "topdim" deyaveradi.

Inglizcha "kaska kiygan odam" deb teskarisini so'rasak ham deyarli shu natija chiqdi. Demak, modellar savoldagi "odam" va "kaska"ni ko'radi, "-siz"ni esa deyarli hisobga olmaydi. OWLv2 kaskani qidiradi, shuning uchun aynan kaska kiyganlarni topadi. Grounding DINO hammani ko'rsataveradi, ba'zan kaskaning o'zini ham ramkaga olib, "kaskasiz odam" deydi.

## Rasm chizadigan AI ham shunday

31-dekabrda chiqqan [koreyalik olimlar maqolasida](https://arxiv.org/abs/2612.50392) uchta ochiq modelga 600 ta "-siz" va "emas"li topshiriq berilgan: "sariq bo'lmagan soyabon", "klaviaturasiz stol". Modellar ularning 17, 22 va 48 foizini to'g'ri bajargan.

Olimlar modelning ichini ham tekshirib, qiziq narsa topishgan. Model "-siz" va "emas"ni o'qiydi, dastlabki qatlamlarida uni aniq sezadigan neyronlar ham bor. Lekin keyingi qatlamlarda bu ma'lumot borgan sari kuchsizlanib, rasmga yetib bormaydi. Shu so'zning ta'sirini model ichida kuchaytirishganda natija 37, 60 va 60 foizgacha ko'tarilgan.

Bu tushuntirish faqat o'sha uchta modelga tegishli. Detektor ham aynan shu sababdan adashadi, deya olmaymiz.

## Nima qilsa bo'ladi?

**Rasm chizdirayotganda** nima yo'qligini emas, nima borligini yozing. [FLUX modelining qo'llanmasida](https://docs.bfl.ai/guides/prompting_guide_t2i_negative) ham shu maslahat bor:

- "shlyapasiz odam" emas, "sochi shamolda hilpirayotgan odam";
- "mebelsiz xona" emas, "poli yaltiragan keng, bo'sh xona";
- "mashinasiz ko'cha" emas, "tosh yotqizilgan sokin piyodalar yo'lagi".

**Kamerada** "kaska yo'q"ni modeldan so'ramang, uni kodda o'zingiz tekshiring. Avval odamni va kaskani alohida toping, keyin har bir odam ramkasining tepa yarmida kaska bormi, qarang:

```python
from PIL import Image
from transformers import pipeline

det = pipeline("zero-shot-object-detection", model="google/owlv2-base-patch16-ensemble")
img = Image.open("ish_joyi.jpg").convert("RGB")
res = det(img, candidate_labels=["a person", "a helmet"], threshold=0.2)

odamlar = [r["box"] for r in res if r["label"] == "a person"]
kaskalar = [r["box"] for r in res if r["label"] == "a helmet"]

def kaskali(o):
    bel = (o["ymin"] + o["ymax"]) / 2
    for k in kaskalar:
        x = (k["xmin"] + k["xmax"]) / 2
        y = (k["ymin"] + k["ymax"]) / 2
        if o["xmin"] < x < o["xmax"] and o["ymin"] - 10 < y < bel:
            return True
    return False

for o in odamlar:
    print(o, "kaska bor" if kaskali(o) else "KASKASIZ")
```

OWLv2 bilan o'sha 40 ta rasmning hammasida to'g'ri chiqdi: kaska kiyganlarda birorta bekorga signal yo'q, boshyalanglarning hammasi topildi. Videokarta shart emas, lekin oddiy protsessorda bitta rasmga bir necha soniya ketadi.

Grounding DINO'da natija pastroq: kaska kiyganlarning 40 ta rasmidan 6 tasida bekorga signal berdi (oldin 40 ta edi), boshyalanglarni 40 tasida ham topdi. Uni ishlatsangiz, so'z oxiriga nuqta qo'ying ("a person."), nuqtasiz yozganimizda hech narsa topmadi.

## Hali ham yetmaydi

Grounding DINO adashgan 6 ta rasmni ko'rib chiqdik. Ba'zisida model ustunni yoki devorni odam degan, ba'zisida bitta odamni ikkiga bo'lgan, uzoqdagi mayda odamlarning boshini esa ko'ra olmagan. OWLv2'ni atigi 40 ta rasmda sinadik. Hammasi yaqindan olingan, odam kam. Haqiqiy kamerada xato ko'proq bo'lishi mumkin.

Jiddiy loyihada "kaskali bosh" va "yalang bosh"ni ikkita alohida sinf qilib, YOLO (rasmdan obyekt topadigan mashhur model) o'qitgan ma'qul. Unda "-siz" degan so'zning o'zi kerak bo'lmaydi, model ikkalasini ham ko'rib o'rganadi. Matnli detektor esa rasmlarni tez belgilab chiqishga asqotadi.

Manba: [arXiv](https://arxiv.org/abs/2612.50392), [FLUX qo'llanmasi](https://docs.bfl.ai/guides/prompting_guide_t2i_negative), [Grounding DINO](https://huggingface.co/IDEA-Research/grounding-dino-tiny), [kaskalar dataseti](https://huggingface.co/datasets/hf-vision/hardhat)
