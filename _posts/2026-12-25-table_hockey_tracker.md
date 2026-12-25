---
title: "Har doim ham katta model kerak emas"
date: 2026-12-25
categories:
  - News
tags: [ai, computer vision, opencv]
excerpt: "Stol xokkeyini sharhlaydigan ilova shaybani 19 kilobaytli mitti model yordamida topadi. Kamera bilan biror narsani kuzatmoqchi bo'lganlar undan nimani o'rganishi mumkin?"
---

Uyda stol xokkeyi o'ynayapsiz. Tepadagi chiroqda telefon osilib turibdi va o'yinni xuddi televizordagidek sharhlab boryapti: zarba, darvozabon qaytardi, gol!

Shunday [ilovani](https://simedw.com/2026/12/23/tinyrink-ice-hockey/) dasturchi Simon Edvardsson yasagan. Oilasi bilan Shvetsiya shimoliga chang'i uchgani borgan-u, oyog'i shikastlangani uchun o'zi ucholmay qolgan. Bolalarida esa yaqinda sovg'a qilingan stol xokkeyi bor edi.

Bir safar Simon o'g'lini 3:2 yutdi. Ilova esa "0:2 yutqazdingiz" deb turibdi. O'g'lining ikkala golini topib, Simonning uchala golini o'tkazib yuborgan. Ikkitasida dastur boshqa joydagi qora narsani shayba deb o'ylab, "darvozabon qaytardi" deb yuborgan. Uchinchisi darvozaning shundoq yonidan urilgan, dastur zarba yo'nalishini aniqlab ulgurmagan. O'g'li xursand bo'lgan, albatta.

Hazil o'z yo'liga, lekin kamera bilan ishlaydiganlar bu loyihadan ancha narsa o'rganishi mumkin.

## Avval o'yinning o'zini o'rgangan

Simon computer vision bilan shug'ullanadigan V7 kompaniyasi asoschilaridan biri. Shunday odam ham ishni katta modeldan boshlamagan. Avval o'yinning o'ziga qaragan: maydon oq, shayba qora, 12 ta o'yinchi faqat o'z yo'lakchasida yuradi. Yo'lakchalarni rasmga chizib olgan, shundan keyin o'yinchini butun kadrdan qidirish shart bo'lmagan.

O'yin paytida maydon qimirlab ketadi. Buni to'g'rilashga maydondagi reklama yozuvlari yordam bergan: OpenCV shu yozuvlarni topib, kadrni to'g'rilab turadi, rasmda maydon doim bir joyda turadi.

## Shayba nega "sakragan"?

Maydonda qora chiziqlar ham bor, ularning uchi shaybaga o'xshaydi. Shuning uchun dastur dam-badam boshqa joydagi qora narsani shayba deb olavergan. Videoda shayba u yoqdan bu yoqqa sakrab yurgandek ko'ringan.

Simon 67 ta kadrda shaybani qo'lda belgilab chiqqan, orasiga ataylab qiyinlarini ham qo'shgan. Keyin dasturga ikkita narsa qo'shib, har safar natijani 54 soniyalik videoda solishtirgan:

| Usul | Shayba topilgan kadr | Butun videodagi sakrashlar |
|---|---|---|
| Qora dumaloq narsani qidirish | 67 tadan 49 | 68 |
| + Kalman filtri | 67 tadan 56 | 7 |
| + mitti neyrotarmoq | 67 tadan 63 | 1 |

Kalman filtri obyektning joyi va tezligiga qarab, keyingi kadrda qayerda bo'lishini taxmin qiladi. Neyrotarmoqqa esa shaybaga o'xshagan joyning kichkina rasmi beriladi, u "bu rostdan shaybami?" degan savolga javob beradi. Uning 4 761 ta parametri bor, hajmi 19 kilobayt. Telefonda olingan bitta rasmdan ham ancha kichik.

Lekin bu raqamlarga darrov ishonib qo'ymang, buni Simonning o'zi ham aytgan. 67 ta kadrni o'zi tanlagan, tasodifiy emas. Butun videoni olsak, eng oxirgi variant ham kadrlarning 14 foizida shaybani umuman ko'rsatmagan. Dasturni ham asosan shu bitta o'yin videosida sozlagan.

## Kalman filtrini sinab ko'ring

Quyidagi kod Simonniki emas, g'oyani ko'rsatadigan kichik misol. Har kadrda shaybaga o'xshagan nuqtalarni berasiz, u taxminga eng yaqinini tanlaydi:

```python
import cv2
import numpy as np

kf = cv2.KalmanFilter(4, 2)  # holat: x, y, vx, vy; o'lchov: x, y
kf.transitionMatrix = np.array(
    [[1,0,1,0],[0,1,0,1],[0,0,1,0],[0,0,0,1]], np.float32)
kf.measurementMatrix = np.eye(2, 4, dtype=np.float32)
kf.processNoiseCov = np.eye(4, dtype=np.float32) * 0.05
kf.measurementNoiseCov = np.eye(2, dtype=np.float32) * 4
kf.errorCovPost = np.eye(4, dtype=np.float32) * 100
kf.statePost = np.array([[50],[50],[0],[0]], np.float32)  # boshlang'ich joy

def track(candidates, max_dist=40):
    guess = kf.predict()[:2].ravel()
    if not candidates:
        return None
    best = min(candidates, key=lambda c: np.hypot(*(np.array(c) - guess)))
    if np.hypot(*(np.array(best) - guess)) > max_dist:
        return None  # taxmindan juda uzoq
    kf.correct(np.array(best, np.float32).reshape(2, 1))
    return best
```

Bu kod sun'iy yasalgan 1000 ta kadrda sinab ko'rilgan. Nuqta bir marta ham sakramadi, chunki taxmin qilingan joydan 40 pikseldan ham uzoqda chiqqan nuqtani kod olmaydi. Lekin 153 ta kadrda taxmin qilingan joyga yaqin turgan boshqa nuqtani shayba deb oldi. Simonga neyrotarmoq nega kerak bo'lgani shundan ham ko'rinadi. Yana bir cheklovi: shayba dastlab qayerda turganini o'zingiz yozib berasiz, uzoqqa ketib qolsa, dastur uni qayta topolmasligi mumkin.

## O'z loyihangizni nimadan boshlaysiz?

Do'kondagi navbatmi, konveyerdagi qutimi, futbol to'pimi, farqi yo'q:

1. Obyekt qayerda bo'la olmasligini yozib chiqing. Kadrning o'sha qismidan qidirmaysiz.
2. 50-100 ta kadrni qo'lda belgilang, ko'prog'i qiyin kadrlar bo'lsin.
3. Avval eng oddiy usulni sinab, natijasini yozib qo'ying.
4. Har safar bitta narsa qo'shing-u, o'sha kadrlarda qayta tekshiring.
5. Dastur "topolmadim" degan kadrlarni ham sanang. Bo'lmasa, hech narsa topmaydigan dastur "bir marta ham adashmadi" bo'lib chiqadi.
6. Kunduzi ishlagan dasturni kechqurun ham sinang. Simonning ilovasi qorong'i tushganda o'yinchilarni topolmay qolgan.

Ilovani hozircha yuklab olib bo'lmaydi. Qiziqqanlar ko'p bo'lsa, Simon uni tartibga keltirib, chiqarishi mumkin ekan.

**Manba:** [Simon Edvardsson blogi](https://simedw.com/2026/12/23/tinyrink-ice-hockey/)
