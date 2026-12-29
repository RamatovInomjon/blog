---
title: "Grounded SAM 2: videodan obyektni prompt bilan topamiz"
date: 2026-12-29
categories:
  - Tutorial
tags: [computer vision, segmentation, tracking, sam 2, tutorial]
excerpt: "Dataset yig'masdan, inglizcha bir-ikki so'z bilan videodagi odamlarni topamiz va kuzatamiz. Birinchi kadrdan keyin kirganlarni dastur nega ko'rmaydi va buni qanday tuzatamiz?"
---

Aytaylik, videodan ko'cha chirog'ini topishingiz kerak. Odatda buning uchun rasm yig'asiz, har birini belgilab chiqasiz, keyin model o'qitasiz. Hozir esa `a street lamp.` deb yozsangiz bo'ldi, model o'zi topib beradi. Yana bitta model qo'shsangiz, topilgan narsani aniq konturi bo'yicha ajratib, video davomida kuzatib ham boradi.

Bu usulning nomi Grounded SAM 2. Quyida uni avval bitta rasmda, keyin videoda ishlatamiz. Videoda adashish oson: oddiy variantda dastur 7 ta odamdan atigi 2 tasini kuzatib bordi. Buni ham tuzatamiz.

## Kim nima qiladi?

Grounded SAM 2 bitta model emas, ketma-ket ishlaydigan ikkita model:

- **Grounding DINO** matnni o'qiydi va mos obyektlarning atrofiga ramka chizadi. YOLO'dagi kabi oldindan belgilangan classlar ro'yxati yo'q, nimani qidirishni o'zingiz yozasiz.
- **SAM 2** ramkani oladi va ichidagi obyektning maskasini chiqaradi, ya'ni qaysi piksellar unga tegishli ekanini belgilaydi. Videoda shu obyektni keyingi kadrlarda ham topib boradi.

Bitta narsani eslab qoling, maqolaning davomi shunga bog'liq: siz yozgan matn SAM 2'ga yetib bormaydi. Unga qaysi ramka berilsa, o'shani kuzataveradi.

## Tayyorgarlik

Python va terminal bo'lsa yetadi, videokarta shart emas. Biz transformers 5.27.1 bilan ishladik. Yangi papkada alohida muhit ochamiz:

```
python3 -m venv muhit
source muhit/bin/activate
pip install -U torch torchvision transformers opencv-python pillow
```

Windows'da ikkinchi qator o'rniga `muhit\Scripts\activate` deb yozasiz. Modellar dasturni birinchi marta ishga tushirganingizda o'zi yuklanadi, ikkalasi 850 MB atrofida.

Shu papkaga OpenCV'ning [vtest.avi](https://raw.githubusercontent.com/opencv/opencv/5.x/samples/data/vtest.avi) videosini ham yuklab olamiz. Unda odamlar hovlidan o'tib ketyapti.

## Avval bitta rasmda

`top.py` faylini yaratamiz:

```python
import sys
import cv2
import numpy as np
import torch
from PIL import Image
from transformers import AutoModelForZeroShotObjectDetection, AutoProcessor
from transformers import Sam2Model, Sam2Processor

QURILMA = "cuda" if torch.cuda.is_available() else "cpu"
DINO = "IDEA-Research/grounding-dino-tiny"
SAM = "facebook/sam2.1-hiera-tiny"

dino_proc = AutoProcessor.from_pretrained(DINO)
dino = AutoModelForZeroShotObjectDetection.from_pretrained(DINO).to(QURILMA)

@torch.no_grad()
def top(rasm, matn, chegara=0.35):
    """Matnga mos obyektlar: ramkalar [x1, y1, x2, y2], ishonch, nomlar."""
    kirish = dino_proc(images=rasm, text=matn, return_tensors="pt").to(QURILMA)
    natija = dino_proc.post_process_grounded_object_detection(
        dino(**kirish), kirish.input_ids, threshold=chegara,
        text_threshold=0.25, target_sizes=[rasm.size[::-1]])[0]
    return natija["boxes"].tolist(), natija["scores"].tolist(), natija["text_labels"]

def kadr_ol(video, n):
    cap = cv2.VideoCapture(video)
    cap.set(cv2.CAP_PROP_POS_FRAMES, n)
    ok, kadr = cap.read()
    assert ok, "video ochilmadi"
    return Image.fromarray(cv2.cvtColor(kadr, cv2.COLOR_BGR2RGB))

if __name__ == "__main__":
    matn = sys.argv[1] if len(sys.argv) > 1 else "a person."
    n = int(sys.argv[2]) if len(sys.argv) > 2 else 0   # kadr raqami
    rasm = kadr_ol("vtest.avi", n)
    ramkalar, ishonch, nomlar = top(rasm, matn)
    if not ramkalar:
        raise SystemExit("hech narsa topilmadi")

    sam_proc = Sam2Processor.from_pretrained(SAM)
    sam = Sam2Model.from_pretrained(SAM).to(QURILMA)
    kirish = sam_proc(images=rasm, input_boxes=[ramkalar], return_tensors="pt").to(QURILMA)
    with torch.no_grad():
        chiqish = sam(**kirish, multimask_output=False)
    maskalar = sam_proc.post_process_masks(
        chiqish.pred_masks.cpu(), kirish["original_sizes"].cpu())[0][:, 0].numpy()

    chizma = cv2.cvtColor(np.array(rasm), cv2.COLOR_RGB2BGR)
    for r, s, nom, m in zip(ramkalar, ishonch, nomlar, maskalar):
        x1, y1, x2, y2 = map(int, r)
        yuza = (r[2] - r[0]) * (r[3] - r[1])
        print(f"{nom}: ishonch {s:.2f}, ramka {yuza:.0f} piksel, maska {m.sum()} piksel")
        chizma[m] = (0, 160, 255)
        cv2.rectangle(chizma, (x1, y1), (x2, y2), (0, 0, 255), 2)
    cv2.imwrite("top.jpg", chizma)
```

`python top.py` natijasi:

```
a person: ishonch 0.78, ramka 2872 piksel, maska 1706 piksel
a person: ishonch 0.78, ramka 2397 piksel, maska 1223 piksel
a person: ishonch 0.77, ramka 3915 piksel, maska 1612 piksel
```

Kadrda uchta odam bor, uchalasi ham topildi. Bo'yalgan rasm `top.jpg` faylida turibdi. Maska nimaga kerakligi raqamlardan ham ko'rinadi: ramkaning 41-59 foizigina odam, qolgani asfalt va o't. Obyektning yuzasini o'lchamoqchi yoki uni fondan qirqib olmoqchi bo'lsangiz, ramka yetmaydi.

Qidiradigan so'zni va kadr raqamini buyruqning o'zida bersa ham bo'ladi: `python top.py "a car." 200`.

**Matn oxiridagi nuqtani unutmang.** `python top.py "a person"` deb, nuqtasiz yozsak, hech kim topilmadi. Modelning [hujjatida](https://huggingface.co/IDEA-Research/grounding-dino-tiny) ham shu aytilgan: matn kichik harfda bo'lsin, har bir nom nuqta bilan tugasin. Masalan, `a person. a car.`

## Endi videoda

Rejamiz shunday: birinchi kadrda odamlarni topamiz, ramkalarni SAM 2'ga beramiz, u yog'iga o'zi kuzatib boradi. Vaqti-vaqti bilan qaytadan qidirish uchun `HAR` degan sozlama ham qo'shamiz.

Video sekundiga 10 kadr. Protsessorga og'irlik qilmasin deb har 10 kadrdan bittasini olamiz, ya'ni bitta qadam 1 soniya. `kuzat.py`:

```python
import sys
import cv2
import numpy as np
import torch
from PIL import Image
from transformers import Sam2VideoModel, Sam2VideoProcessor
from top import QURILMA, SAM, top

VIDEO, MATN = "vtest.avi", "a person."
QADAM, SONI = 10, 21     # har 10 kadrdan bittasini olamiz, jami 21 ta
# olingan kadrlarning har nechanchisida qidiramiz; 0 - faqat boshida
HAR = int(sys.argv[1]) if len(sys.argv) > 1 else 5

cap, kadrlar = cv2.VideoCapture(VIDEO), []
for i in range(QADAM * SONI):
    ok, kadr = cap.read()
    if ok and i % QADAM == 0:
        kadrlar.append(Image.fromarray(cv2.cvtColor(kadr, cv2.COLOR_BGR2RGB)))
assert kadrlar, "video ochilmadi"
W, H = kadrlar[0].size

proc = Sam2VideoProcessor.from_pretrained(SAM)
sam = Sam2VideoModel.from_pretrained(SAM).to(QURILMA)
sessiya = proc.init_video_session(video=kadrlar, inference_device=QURILMA)

@torch.no_grad()
def kuzat(k):
    """k-kadrdagi maskalar: {ID: maska}."""
    chiqish = sam(sessiya, frame_idx=k)
    hammasi = proc.post_process_masks([chiqish.pred_masks], [[H, W]])[0][:, 0]
    natija = {}
    for i, m in zip(chiqish.object_ids, hammasi.cpu().numpy()):
        # ikkita ID bitta odamga yopishib qolsa, bittasini qoldiramiz
        takror = any((m & n).sum() > 0.8 * min(m.sum(), n.sum())
                     for n in natija.values())
        if m.any() and not takror:
            natija[i] = m
    return natija

def tanish(ramka, maska):
    """Topilgan ramka shu maskaning o'zimi? (IoU 0.3 dan katta)"""
    ys, xs = np.nonzero(maska)
    b = xs.min(), ys.min(), xs.max(), ys.max()
    eni = max(0, min(ramka[2], b[2]) - max(ramka[0], b[0]))
    boyi = max(0, min(ramka[3], b[3]) - max(ramka[1], b[1]))
    yuza = lambda r: (r[2] - r[0]) * (r[3] - r[1])
    return eni * boyi > 0.3 * (yuza(ramka) + yuza(b) - eni * boyi)

ranglar = np.random.default_rng(1).integers(60, 255, (1000, 3))
video = cv2.VideoWriter(f"natija_{HAR}.mp4", cv2.VideoWriter_fourcc(*"mp4v"), 2, (W, H))
jami = 0
for k, kadr in enumerate(kadrlar):
    maskalar = kuzat(k) if jami else {}
    if k == 0 or (HAR and k % HAR == 0):
        yangi = [r for r in top(kadr, MATN)[0]
                 if not any(tanish(r, m) for m in maskalar.values())]
        if yangi:
            idlar = list(range(jami + 1, jami + len(yangi) + 1))
            proc.add_inputs_to_inference_session(
                sessiya, frame_idx=k, obj_ids=idlar, input_boxes=[yangi])
            jami += len(yangi)
            maskalar = kuzat(k)
    rasm = cv2.cvtColor(np.array(kadr), cv2.COLOR_RGB2BGR)
    for i, m in maskalar.items():
        rasm[m] = (0.4 * rasm[m] + 0.6 * ranglar[i]).astype(np.uint8)
        ys, xs = np.nonzero(m)
        cv2.putText(rasm, str(i), (int(xs.min()), int(ys.min()) - 5), 0, 0.7, (0, 255, 255), 2)
    video.write(rasm)
    if k % 5 == 0:
        print(f"{k * QADAM}-kadr: {len(maskalar)} ta odam, ID: {list(maskalar)}", flush=True)
video.release()
```

Uzun ko'rinsa ham, asosiysi oxirgi sikl. `kuzat(k)` SAM 2'dan shu kadrdagi maskalarni oladi. Qidiruv navbati kelgan kadrda Grounding DINO'ni ham chaqiramiz. `tanish` funksiyasi har bir ramkani oldingi maskalar bilan solishtiradi: ustma-ust tushsa, bu odam ro'yxatda bor, tushmasa, unga yangi ID beramiz.

### Bir marta qidirsak

`python kuzat.py 0` faqat birinchi kadrda qidiradi. Internetdagi ko'p uchraydigan misollar, jumladan biz mavzuni olgan PyImageSearch maqolasi ham, shunday ishlaydi. Videokartasiz bu 2 daqiqacha vaqt oladi.

```
0-kadr: 3 ta odam, ID: [1, 2, 3]
50-kadr: 2 ta odam, ID: [1, 2]
100-kadr: 2 ta odam, ID: [1, 2]
150-kadr: 2 ta odam, ID: [1, 2]
200-kadr: 2 ta odam, ID: [1, 2]
```

200-kadrda aslida 7 ta odam bor, `python top.py "a person." 200` deb o'zingiz ham sanab ko'rishingiz mumkin. Dastur esa ikkitasini ko'ryapti. Beshtasi kadrga keyin kirgan, ularni hech kim qidirmagan. SAM 2 "yangi odam keldi" demaydi, chunki undan buni so'ramaganmiz. Boshidagi uchinchi odam qayerga ketganiga pastda qaytamiz.

Eng yomoni, dastur xato bermaydi. `natija_0.mp4` videosini ochsangiz, ikki odam chiroyli bo'yalgan, hammasi joyidadek.

### Vaqti-vaqti bilan qaytadan qidirsak

`python kuzat.py 5` olingan kadrlarning har beshinchisida, ya'ni har 5 soniyada qaytadan qidiradi. Bunisi 5 daqiqacha ishlaydi, natija `natija_5.mp4` faylida:

```
0-kadr: 3 ta odam, ID: [1, 2, 3]
50-kadr: 6 ta odam, ID: [1, 2, 4, 5, 6, 7]
100-kadr: 7 ta odam, ID: [1, 2, 4, 5, 6, 7, 8]
150-kadr: 7 ta odam, ID: [1, 2, 4, 5, 6, 8, 9]
200-kadr: 7 ta odam, ID: [1, 2, 4, 5, 6, 9, 10]
```

![Ikkita bir xil kadr: chapda 2 ta odam bo'yalgan, o'ngda 7 tasi](/images/grounded_sam_2.jpg)
*200-kadr. Chapda faqat boshida qidirganmiz, o'ngda har 5 soniyada. Video: OpenCV.*

Endi 200-kadrdagi 7 ta odamning hammasi bor. Grounded SAM 2'ning rasmiy reposida ham shunga o'xshash [alohida misol](https://github.com/IDEA-Research/Grounded-SAM-2/blob/main/grounded_sam2_tracking_demo_with_continuous_id.py) bor, lekin mualliflarning o'zi uni hali barqaror ishlamaydi deb yozgan.

`HAR` qancha bo'lsin? Odam kadrda eng kami necha soniya turishiga qarang. Besh soniyada bir qidirsangiz, uch soniyada o'tib ketgan odam ro'yxatga tushmay qolishi mumkin. Tez-tez qidirsangiz, dastur sekinlashadi.

O'z videongizda `VIDEO` va `MATN`'ni almashtirasiz. `QADAM`'ni ham moslang: sekundiga 30 kadrli videoda 30 deb yozsangiz, yana soniyasiga bitta kadr chiqadi. `SONI` esa nechta kadr olinishini belgilaydi.

## Yo'q mushukni ham topadi

Shu videoda mushuk yo'q. Birinchi kadrda baribir `python top.py "a cat."` deb qidirib ko'rdik, keyin boshqa so'zlarni ham:

| Matn | Kadrda bormi? | Ishonch |
|---|---|---|
| `a person.` | ha, 3 ta | 0,77-0,78 |
| `a street lamp.` | ha | 0,77 |
| `a cat.` | yo'q | 0,60 |
| `a dog.` | yo'q | 0,57 |
| `a car.` | ha, 2 ta | 0,49 va 0,44 |
| `a bicycle.` | yo'q | topilmadi |

Model o'tda yotgan sariq kiyimni goh mushuk, goh it dedi. Yo'q mushukka 0,60 ishonch berdi, bor mashinaga esa 0,49. Demak, `chegara`'ni ko'tarib qutulib bo'lmaydi: mushuk bilan birga mashinalar ham yo'qoladi.

SAM 2 esa bu ramkani ham so'zsiz qabul qildi va o'sha kiyimni oxirgi kadrgacha "mushuk" deb kuzatib bordi. Shuning uchun butun videoni qayta ishlashdan oldin qidiradigan so'zingizni bir nechta kadrda, ayniqsa o'sha narsa **yo'q** kadrlarda sinab ko'ring.

Adashtirayotgan narsaning nomini ham yozib qo'yish biroz yordam beradi. `a cat. a yellow jacket.` deganimizda model kiyimni 0,66 ishonch bilan to'g'ri topdi, mushukning ishonchi 0,40 ga tushdi. Lekin butunlay yo'qolmadi.

## Ishlamasa

- **Hech narsa topilmayapti.** Avval nuqta va kichik harfni tekshiring, keyin `chegara`'ni 0.25 gacha tushirib ko'ring. O'zbekcha yozmang: `odam.` deb qidirsak, hech kim topilmadi, `mushuk.` desak, yana o'sha sariq kiyim chiqdi.
- **Bitta odamga ikkita ID.** Haligi uchinchi odam ustun yonida boshqalar bilan to'silib qoldi va uning ID'si yonidagi odamga o'tib ketdi. O'zi esa keyingi qidiruvda yangi, 7-ID oldi. Koddagi `takror` qatori ustma-ust tushgan ortiqcha maskani olib tashlaydi, lekin "bugun necha kishi o'tdi?" degan savolga eng katta ID'ga qarab javob bermang.
- **Juda sekin.** 2 va 5 daqiqa 4 yadroli protsessorda chiqqan. Odam ko'paygan sari sekinlashadi, chunki SAM 2 har birini alohida kuzatadi. Videokarta bo'lsa, kod o'zi `cuda`'ga o'tadi, lekin biz uni videokartada sinamadik.
- **Xotira yetmayapti.** Hamma kadr birdaniga yuklanadi, har biri xotirada 12 MB atrofida joy oladi. `SONI`'ni kamaytiring. O'sha uzunlikdagi videoni qamrab olish kerak bo'lsa, `QADAM`'ni shunga yarasha oshiring.

Odam yoki mashina kabi oddiy obyektni real vaqtda kuzatmoqchi bo'lsangiz, tayyor YOLO qulayroq. Grounded SAM 2 esa tayyor ro'yxatda yo'q narsani qidirganda va dataset yig'ayotganda asqotadi: maskalarni noldan chizib o'tirmaysiz, model chizganini tekshirib chiqasiz.

**Manba:** [PyImageSearch: Grounded SAM 2](https://pyimagesearch.com/2026/01/19/grounded-sam-2-from-open-set-detection-to-segmentation-and-tracking/), [Grounded SAM 2 reposi](https://github.com/IDEA-Research/Grounded-SAM-2), [Grounding DINO modeli](https://huggingface.co/IDEA-Research/grounding-dino-tiny), [Transformers: SAM2 Video](https://huggingface.co/docs/transformers/model_doc/sam2_video)
