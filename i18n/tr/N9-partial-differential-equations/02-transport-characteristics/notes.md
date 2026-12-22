---
title: "Notlar"
source: content/N9-partial-differential-equations/02-transport-characteristics/notes.md
source_hash: "1cf18fa2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, hareket eden bir akışkanın kütle dengesini, 1757'de basılan bir incelemede bir kısmi diferansiyel denklem olarak yazdı. Bu, @sec:pfo-continuity içindeki süreklilik denkleminin üç uzay değişkenli hâlidir [@euler1757]. Birinci mertebeden denklemler için genel yöntemler daha sonra geldi. Lagrange, birinci mertebeden ve türevlere göre doğrusal bir denklemin bir adi denklemler sistemine indirgenmesini, 1779 yılına ait olup 1781'de basılan bir incelemede verdi [@lagrange1779]. Yöntemi @exr:pfo-lagrange1779 alıştırmasıdır. Monge geometrik biçimi verdi: bir çözüm, eğrilerden oluşan bir yüzeydir ve Monge bu eğrilere karakteristikler dedi. Demidov bu tarihi on sekizinci ve on dokuzuncu yüzyıllar boyunca izler [@demidov1982].

@eq:pfo-lotka denkleminin arkasındaki integral denklemi, Sharpe ve Lotka'nın bir nüfusun yaş dağılımı üzerine 1911 tarihli bir makalesindedir [@sharpe1911]. McKendrick, @eq:pfo-age kısmi diferansiyel denklemini 1926'da, tıp problemleri üzerine bir makalede yazdı [@mckendrick1926].

Courant, Friedrichs ve Lewy, fark denklemleri üzerine makalelerini 1928'de, elektronik bilgisayarlar daha yokken yayımladı [@courant1928]. Amaçları, çözümlerin, ızgaralardaki çözümlerin limitleri olarak, var olduğunu ispatlamaktı. Dalga denklemi için iki adımın oranının serbest olamayacağını buldular. Koşulları, sayısal hesabın temel bir kuralı oldu.

## Buradan nereye

Bölüm 6 dalga denklemini çözer ve @exr:pfo-two-transports onun ilk adımını gösterir: bir uzay boyutunda dalga operatörü iki taşıma operatörünün çarpımıdır. Bölüm 9, tümüyle doğrusal olmayan $F(x, u, \nabla u) = 0$ denklemlerini ele alır. Orada $\nabla u$ eğimi de karakteristikler boyunca taşınmalıdır ve sistemin $2n + 1$ denklemi vardır. Bölüm 10, @thm:pfo-breaking teoreminin bittiği yerde başlar ve çözümü, sıçramalarının olduğu $T$ anından sonra izler.

Rüzgâr yönlü şema, bir ızgaranın bilginin akışını izlediği yöntemlerin en basitidir. Hataları difüzyona benzer: bir basamak, $\sqrt{h}$ mertebesinde bir genişlik üzerinde pürüzsüzleşir (@exr:pfo-spread). Sıçramalarda daha doğru olan şemalar, sonlu hacimler üzerine kitapların konusudur [@leveque2002].

## Başka kitaplar

[@evans2010, Kısım 2.1] sabit hız vektörlü ve kaynaklı taşıma denklemini çözer; [@evans2010, Kısım 3.2] tümüyle doğrusal olmayan denklemlerin karakteristiklerini, yerel varlık teoremiyle birlikte ele alır. [@john1982, Bölüm 1], iki değişkenli kuazi doğrusal denklemlerin, çözüm yüzeyinin geometrisiyle birlikte, kısa bir anlatımıdır. [@strauss2008, Bölüm 14] birinci mertebeden doğrusal olmayan denklemlerden başlar ve şok dalgalarına geçer. Sayısal yan için [@leveque2002] kitabına bakın.

Mathlib'de birinci mertebeden kısmi diferansiyel denklemler için bir teori yoktur [@mathlib2026]. Bu bölümün onda bulunan parçaları, adi diferansiyel denklemlerden ve analizdendir. Türevi $0$ olan bir fonksiyon sabittir (`is_const_of_deriv_eq_zero`); bu, bir doğru boyunca @prop:pfo-constant önermesidir. $x' = b(x)$'in çözümlerinin yerel varlığı `IsPicardLindelof` yapısına dayanır. Değişken değiştirme `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul`'dur.
