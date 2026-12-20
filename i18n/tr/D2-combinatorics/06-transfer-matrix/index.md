---
title: Rasyonel üreteç fonksiyonlar ve transfer matrisi yöntemi
source: content/D2-combinatorics/06-transfer-matrix/index.md
source_hash: "39fe30d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim karelerden oluşan 3 satır ve 4 sütunluk bir şerit dominolarla 11 farklı biçimde kaplanabilir. @fig:tfm-opening içindeki resim bunları çiziyor. 3 satır ve $n$ sütunluk bir şerit için $n = 0, 2, 4, \dots$ için sayılar $1, 3, 11, 41, 153, 571, \dots$ olur ve her biri, kendinden öncekinin dört katından ondan da önceki sayı çıkarılarak bulunur. Bu kural nereden geliyor ve hiçbir kuralın görünmediği 8 satırlık bir şerit için onu nasıl bulursunuz?

::: figure fig:tfm-opening {fig=d2-tfm-opening width=1.0}
3 satır ve 4 sütunluk bir şeridin 11 domino döşemesi. Dik duran dominolar bir renkle, yatay duranlar başka bir renkle boyanmıştır. Her döşemede iki sütun arasındaki bir kesim bazı yatay dominoları keser ve kesimin örüntüsü, @sec:tfm-tilings kısmındaki transfer matrisinin bir durumudur.
:::

Cevap, şeridi sütunlara ayırmak ve her kesimden nelerin geçtiğine bakmaktır. Kesimi geçen dominoların yalnızca birkaç örüntüsü vardır. Bir döşeme, örüntüler arasında her sütun için bir adım atan bir yürüyüştür ve döşeme sayısı, küçük bir çizgedeki yürüyüşlerin sayısıdır. A1 yürüyüşleri komşuluk matrisinin kuvvetleriyle saymıştı; bu bölüm yürüyüşlerin üreteç fonksiyonunu ekliyor. Bu fonksiyon paydası $\det(I - xA)$ olan bir kesirdir; bu yüzden sayılar bir doğrusal indirgeme bağıntısını sağlar ve $A$'nın en büyük özdeğeri sayıların büyümesini verir.

Aynı yöntem, yan yana iki 1 içermeyen kelimeleri, bir döngünün boyamalarını, her genişlikteki bir tahtanın döşemelerini ve verilen bir örüntüden kaçınan kelimeleri de sayar. Örüntüler için durum çizgesi bir sonlu otomattır ve örüntünün kendisiyle örtüşmeleri, üreteç fonksiyonunu kapalı biçimde verir. Bölüm, her örüntüden daha iyi bir örüntünün bulunduğu bir yazı tura oyunuyla ve bütün bu sayıların büyüme hızlarıyla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- rasyonel bir üreteç fonksiyonu tanımak ve paydanın kökleri birim kök olduğunda, madenî paralarla ödeme yollarının sayısında olduğu gibi, katsayılarının bir yarı polinom olduğunu göstermek;
- ağırlıklı bir çizgedeki yürüyüşlerin üreteç fonksiyonunu iki determinantın oranı olarak yazmak ve kapalı yürüyüşleri iz ile saymak;
- durumları seçerek bir sayma problemi için transfer matrisi kurmak ve üreteç fonksiyonunu ondan elde etmek;
- genişliği $m$ olan bir tahtanın domino döşemelerini, boyutu $2^m$ olan bir transfer matrisiyle saymak;
- bir örüntünün otomatını kurmak ve ondan kaçınan kelimelerin üreteç fonksiyonunu korelasyon polinomundan bulmak;
- bir sayımın büyüme hızını transfer matrisinin en büyük özdeğerinden okumak.

## Ön koşullar

A1'den [[adjacency-matrix|komşuluk matrisini]] ve [[walk|yürüyüşlerin]] onun kuvvetleriyle sayılmasını (Bölüm 3), [[determinant|determinantları]] ve Cramer kuralını (Bölüm 7), ayrıca [[eigenvalue|özdeğerleri]], [[trace|izi]] ve [[characteristic-polynomial|karakteristik polinomu]] (Bölüm 8) bilmeniz gerekir. D1'den [[linear-recurrence|doğrusal indirgeme bağıntılarını]] (Bölüm 6) ve kısmi kesirlerle [[ordinary-generating-function|üreteç fonksiyonları]] (Bölüm 7) bilmeniz gerekir.
