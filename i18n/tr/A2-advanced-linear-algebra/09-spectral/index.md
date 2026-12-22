---
title: Normal operatörler ve spektral teorem
source: content/A2-advanced-linear-algebra/09-spectral/index.md
source_hash: "d144fde8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:spec-opening içindeki iki matrisin özdeğerleri aynıdır, 1 ve 3, ve ikisi de köşegenleştirilebilirdir. Ama düzlemi farklı biçimlerde etkilerler. $N$'nin özvektörleri ortogonaldir ve $N$'nin birim çemberden oluşturduğu elipsin eksenleridir. $M$'nin özvektörleri 45 derecelik açıyla kesişir ve elipsinin eksenleri bu özvektörlerin hiçbirinin üzerinde değildir.

::: figure fig:spec-opening {fig=a2-spec-opening width=0.95}
Birim çember (gri) ve özdeğerleri 1 ve 3 olan iki matris altındaki görüntüsü (renkli). Kesikli çizgiler özdoğrulardır. Solda: $N$ simetriktir, özdoğruları ortogonaldir ve elipsin eksenleridir. Sağda: $M$'nin özdoğruları 45 derecelik açıyla kesişir ve elips her ikisinden de eğik durur.
:::

A1, bir gerçek matrisin ancak ve ancak simetrik ise özvektörlerden oluşan ortonormal bir tabanı olduğunu ispatladı. $\mathbb{C}$ üzerinde cevap daha geniştir. Bir karmaşık operatörün ancak ve ancak eşleniğiyle değişmeli ise, yani $T^*T = TT^*$ ise, özvektörlerden oluşan ortonormal bir tabanı vardır. Böyle bir operatör normaldir. Öz-eşlenik, çarpık eşlenik ve üniter operatörler normaldir, bu yüzden tek bir teorem üçünü de kapsar. Yol, her karmaşık operatörü ortonormal bir tabanda üçgen biçime getiren Schur teoreminden geçer.

Bölümün ikinci yarısı spektral teorem üzerine kurulur. Her pozitif operatörün tek bir pozitif karekökü vardır. Her operatör, bir karmaşık sayı için $z = e^{i\theta}r$ yazılışında olduğu gibi, bir üniter operatör çarpı bir pozitif operatördür. Bu kutupsal ayrışım, A1'deki tekil değer ayrışımını koordinatlardan bağımsız bir biçimde verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir karmaşık matrisi bir üniter matrisle Schur biçimine getirmek;
- bir operatörün normal olup olmadığını test etmek ve $\lVert Tv \rVert = \lVert T^*v \rVert$ norm testini kullanmak;
- karmaşık spektral teoremi ifade etmek ve ispatlamak, ayrıca bir normal matrisi bir üniter matrisle köşegenleştirmek;
- bir gerçek normal operatörün gerçek normal biçimini bulmak;
- değişmeli normal operatörlerden oluşan bir ailenin tamamını ortak bir ortonormal tabanla köşegenleştirmek;
- bir pozitif operatörün pozitif karekökünü bulmak;
- bir operatörün kutupsal ayrışımını ve tekil değer ayrışımını bulmak ve üniter çarpanı Newton yöntemiyle hesaplamak.

## Ön koşullar

A1'den [[spectral-decomposition|spektral teorem]] (simetrik matrisler için), [[positive-semidefinite|pozitif yarı tanımlı]] matrisler ve [[svd|tekil değer ayrışımı]] gerekir. Bu kitaptan Bölüm 8 (eşlenik operatörler, üniter ve öz-eşlenik operatörler, Kartezyen ayrışım) ile Bölüm 4'ten üçgenleştirme (@thm:inv-triangularization) ve değişmeli operatörler (@thm:inv-simultaneous-diagonal) gerekir.
