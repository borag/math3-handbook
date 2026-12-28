---
title: "Notlar"
source: content/N7-functional-analysis/09-compact-fredholm/notes.md
source_hash: "3be91edc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Fredholm 1903'te, sürekli çekirdekli ikinci türden integral denklemlerini determinant serileriyle çözdü [@fredholm1903]. @exr:fred-fredholm1903 onun determinantını izler. Hilbert 1904'te bu serileri sonlu doğrusal sistemlerin limitleri olarak elde etti. Simetrik çekirdekleri de ele aldı ve fonksiyonları bunların özfonksiyonları cinsinden açtı [@hilbert1904]. Riesz, maksimum normlu sürekli fonksiyonlar üzerinde kompakt bir $T$ için $x - T x = y$ denklemini, iç çarpım olmadan inceledi [@riesz1918]. Onun hemen hemen ortogonal elemanlar üzerine lemması Kısım 9.4'ün teorisini verir.

Schauder 1930'da kompakt bir operatörün eşleniğinin kompakt olduğunu ispatladı [@schauder1930b] ve aynı ciltte sabit nokta teoremini ispatladı [@schauder1930]. Nyström aynı yıl integralin yerine bir kuadratür kuralı koydu [@nystrom1930]. Aronszajn ve Smith 1954'te kompakt operatörlerin değişmez alt uzaylarını buldu [@aronszajnsmith1954] ve Lomonosov 1973'te onların sonucunu genişletti [@lomonosov1973]. Aynı yıl Enflo, yaklaşım özelliği olmayan ayrılabilir bir Banach uzayı kurdu [@enflo1973]. [@pietsch2007] kompakt operatörlerin ve Fredholm operatörlerinin tarihini anlatır.

## Buradan nereye

Bölüm 10, kompakt öz-eşlenik operatörler için spektral teoremi ispatlar. $K$'yi Kısım 9.6'nın $\sin(n \pi x)$ özfonksiyonlarıyla köşegenleştirir ve Fredholm alternatifini özdeğerlerden okur. Son kısmı, Kısım 9.5'in alternatifini N4'ün sınır değer problemlerine bağlar. N1, kapalı bir aralığın kendi içine sürekli bir dönüşümünün bir sabit noktası olduğunu ispatladı (@prop:fixed-point-interval). Bu, $n = 1$ için Brouwer teoremidir ve Kısım 9.8 onu sonsuz boyuta taşır.

## Başka kitaplar

[@brezis2011, Bölüm 6] kompakt operatörleri, Riesz-Fredholm teorisini ve kompakt operatörlerin spektrumunu, eşlenik üzerine Schauder teoremiyle birlikte işler.

Mathlib'de kompakt operatörler `IsCompactOperator`, bunların alt uzayı `compactOperator` olarak vardır [@mathlib2026]. İdeal özelliği `IsCompactOperator.comp_clm`'dir; `isClosed_setOfPred_isCompactOperator` ve `isCompactOperator_of_tendsto` limitleri verir. Bir Banach uzayı üzerindeki kompakt bir operatör için `IsCompactOperator.hasEigenvalue_or_mem_resolventSet`, `IsCompactOperator.hasEigenvalue_iff_mem_spectrum` ve `IsCompactOperator.antilipschitz_of_not_hasEigenvalue` ile birlikte, @thm:fred-spectrum teoreminin 1. maddesidir. Fredholm operatörleri, tanımında tümlenmiş bir çekirdekle, `ContinuousLinearMap.IsFredholm`'dur. Bir çarpımın indeksi `ContinuousLinearMap.IsFredholm.index_comp`'tur; `ContinuousLinearMap.isOpen_setOfPred_isFredholm` ve `ContinuousLinearMap.IsFredholm.eventually_nhds_index_eq` ise @prop:fred-open önermesini verir.
