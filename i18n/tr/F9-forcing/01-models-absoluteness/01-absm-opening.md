---
title: 16 küme ne bilir
source: content/F9-forcing/01-models-absoluteness/01-absm-opening.md
source_hash: "17665d61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_4$'ün 16 elemanının bütün dünya olduğunu düşünün. Orada yaşayan biri, bunların arasındaki $\in$ bağıntısını bilir ve başka hiçbir şey bilmez. Bu kişi kümeler teorisinin hangi aksiyomlarına inanır?

## 16 kümeli bir dünya

Aşamaları hatırlayın: $V_0 = \emptyset$ ve $V_{n+1} = \mathcal{P}(V_n)$ (@def:cum-stage). Bunların $n = 0, 1, 2, 3, 4$ için sırasıyla 0, 1, 2, 4 ve 16 elemanı vardır. $V_3$'ün elemanları şunlardır:
$$ 0 = \emptyset, \quad 1 = \{0\}, \quad \{1\}, \quad 2 = \{0, 1\} , $$
$V_4$'ün elemanları ise $V_3$'ün 16 alt kümesidir, yani @fig:absm-opening içindeki noktalardır.

*Genişleme aksiyomu $V_4$'te doğrudur.* 16 kümeden ikisinin $V_4$'teki elemanları aynı olsun. $V_4$'ün bir elemanının her elemanı da $V_4$'tedir. Demek ki bu iki kümenin elemanları aynıdır ve kümeler eşittir.

*Temel aksiyomu $V_4$'te doğrudur.* 16 küme arasındaki boş olmayan her kümenin, o kümeden ayrık olan bir elemanı vardır.

*Çiftleme aksiyomu $V_4$'te yanlıştır.* Aksiyom, herhangi iki $a$ ve $b$ kümesi için $a \in c$ ve $b \in c$ olan bir $c$ kümesi ister. Sayalım. $a \ne b$ olan $16 \cdot 15 / 2 = 120$ tane $\{a, b\}$ çifti ve 16 tane $\{a, a\} = \{a\}$ kümesi vardır. Bu, 136 küme eder. Bunların hangileri $V_4$'ün elemanıdır? $\{a, b\}$ kümesi, ancak ve ancak $a$ ve $b$ $V_3$'te ise $V_4$'ün elemanıdır. $V_3$'ün 4 elemanı olduğundan böyle $6 + 4 = 10$ küme vardır. Öbür 126 çift dışarıdadır. $V_4$'teki bir kişi $V_3$ ve $\{V_2\}$ kümelerini görür ve her ikisini de içeren hiçbir küme bulamaz.

Demek ki çiftleme aksiyomu $\mathbf{V}$'de doğru, $V_4$'te yanlıştır. Cümle aynıdır, ama “bir $c$ kümesi vardır” artık “16 küme arasında bir $c$ kümesi vardır” anlamına gelir.

::: check chk:absm-opening
1. $a, b \in V_3$ olan $\{a, b\}$ çiftlerinin kaçı $V_3$'ün elemanıdır? $a = b$ olan çiftleri de sayın.
2. “Tam üç elemanlı bir küme vardır” cümlesi $V_3$'te doğru mudur? $V_4$'te doğru mudur?
3. $\{0, 1, 2, \{0, 2\}\}$ kümesinin, $\{0, 1, \{0, 2\}\}$ kümesi içindeki elemanları aynı olan iki farklı elemanını bulun.
:::

## Büyük soru

16 küme matematik için çok azdır. Şimdi sayılabilir ve geçişken olan, ZFC'nin birçok aksiyomunun da içinde doğru olduğu bir $M$ kümesi alın. Kısım 1.7, aksiyomların her sonlu listesi için böyle bir kümenin var olduğunu ispatlar. $M$'de yaşayan bir kişi orada cebir ve analiz yapar ve Cantor'un teoremini ispatlar: gerçek sayı doğrusu sayılabilir değildir.

Ama $M$ sayılabilirdir. Demek ki dışarıdan, onun gerçek sayılarını bir $r_0, r_1, r_2, \dots$ listesinde yazabiliriz. $M$'deki kişi böyle bir listenin var olmadığını ileri sürer. İki taraf da haklıdır. O kişi, hiçbir listenin $M$'nin elemanı olmadığını kasteder. Bizim listemiz de $M$'de değildir.

$M$ başka neyi bilmez? $M$'de en az bir gerçek sayı eksiktir, çünkü Cantor'un köşegen yöntemini listemize uygulayabiliriz. $M$'nin “$\omega$'nın bütün alt kümelerinin kümesi” dediği küme gerçek olanı değildir ve $M$'nin $\omega_1$ dediği ordinal sayılabilirdir. Ama $M$ her konuda yanılmaz. Doğru $\omega$ sayısına, iki ordinalin doğru toplamına ve verilen bir bağıntının iyi sıralama olup olmadığı sorusunun doğru cevabına sahiptir.

Bu bölüm, iki tür kavram arasındaki sınırı bulur. Bölüm 4-6'da böyle bir $M$ kümesine yeni bir gerçek sayı ekleriz ve daha büyük bir $M[G]$ modeli elde ederiz.
