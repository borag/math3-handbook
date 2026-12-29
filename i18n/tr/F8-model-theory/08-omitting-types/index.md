---
title: Tipleri atlamak ve sayılabilir modeller
source: content/F8-model-theory/08-omitting-types/index.md
source_hash: "7b059fdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Toplama ve çarpmayla birlikte doğal sayılarda doğru olan bütün cümleleri alın. Bu cümlelerin her modeli $0, 1, 2, \dots$ sayı terimlerinin değerlerini içerir ve bu değerler bir başlangıç dilimi oluşturur. Bazı modellerde daha fazlası vardır: bütün sayı terimlerinin üstünde bir eleman. Sayıların kendisi, böyle bir elemanı olmayan bir modeldir. Demek ki bir model bazı elemanları içermek zorundadır, bazılarını ise dışarıda bırakabilir. @fig:omty-opening bunu gösterir.

::: figure fig:omty-opening {fig=f8-omty-opening width=0.68}
Aritmetiğin doğru cümlelerinin bir modeli. $0, 1, 2, \dots$ sayı terimlerinin değerleri her modeldedir ve bir başlangıç dilimi oluşturur. Üstlerindeki bulut standart olmayan elemanları içerir. Bulut bazı modellerde boş değildir, standart modelde ise boştur.
:::

Bölüm 7 elemanları tiplerle betimledi ve birçok tipi gerçekleyen modeller kurdu. Bu bölüm ters yönde ilerler. Bir modelin hangi tipleri atlayabileceğini sorar ve cevabı, tam bir teorinin sayılabilir modellerini incelemek için kullanır.

Cevap, tip atlama teoremidir. Tek bir formülün yalıttığı bir tip, tam bir teorinin her modelinde gerçeklenir. Sayılabilir bir dilde, hiçbir formülün yalıtmadığı her tipi, hatta böyle sayılabilir çoklukta tipi aynı anda, sayılabilir bir model atlayabilir. Bu teoremden bir teorinin en küçük modeli, yani asal model, ve Ryll-Nardzewski teoremi çıkar. Bu ikincisi, sayılabilir bir dilde tam bir teorinin izomorfizma farkıyla tek bir sayılabilir modeli olmasının, ancak ve ancak her değişken sayısı için sonlu sayıda tipi varsa geçerli olduğunu söyler. Sayılabilir modelleri sayarız. Sayıları hiçbir zaman 2 değildir ve sayılamaz çoklukta tip varsa bu sayı $2^{\aleph_0}$'dır. Son olarak aritmetik modellerinde tipleri atlar ve bütün eski elemanların üstüne yeni elemanlar ekleriz.

Kısım 8.1 aritmetiğin doğru cümlelerine bakar. Kısım 8.2 yalıtılmış tipleri tanımlar, Kısım 8.3 tip atlama teoremini ispatlar. Kısım 8.4 asal modeller, Kısım 8.5 sayılabilir doygun modeller kurar. Kısım 8.6 Ryll-Nardzewski teoremini ispatlar ve tipleri bir programla sayar. Kısım 8.7 örneklerde sayılabilir modelleri sayar ve sayılarının hiçbir zaman 2 olmadığını ispatlar. Kısım 8.8 tiplerin sayısının sayılabilir ya da $2^{\aleph_0}$ olduğunu ispatlar. Kısım 8.9 aritmetik modellerinin uç genişlemelerini kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir tipin yalıtılmış olup olmadığına karar vermek ve yalıtılmış tipleri ispatlarda kullanmak;
2. sayılabilir çoklukta tipi atlayan sayılabilir bir model kurmak;
3. bir teorinin asal modelini bulmak ya da asal modeli olmadığını ispatlamak;
4. bir teorinin tek bir sayılabilir modeli olup olmadığına karar vermek ve tiplerini saymak;
5. örneklerde bir teorinin sayılabilir modellerini saymak;
6. aritmetik modellerinin elemanter uç genişlemelerini ve Gödel cümlesinin değillemesinin modellerini kurmak.

## Ön koşullar

F2'den kompaktlık teoremi (@thm:lsk-compactness), Tarski-Vaught testi (@thm:lsk-tarski-vaught), Cantor teoremi (@thm:dfn-cantor), [[peano-arithmetic|Peano aritmetiği]] (@def:pa-peano-arithmetic) ve onun [[nonstandard-model|standart olmayan modelleri]] (@prop:pa-standard-initial) ile birinci eksiklik teoremi (@thm:inc-first) gerekir. F3'ten kardinal kuvvetlerinin kuralları (@prop:crd-power-laws) gerekir. Bölüm 1'den yeni sabitler (@lem:mstr-new-constants), diyagramlar (@prop:mstr-diagram), [[partial-elementary-map|kısmi elemanter dönüşümler]] (@def:mstr-partial-elementary), [[elementary-chain|elemanter zincirler]] (@thm:mstr-elementary-chain) ve Vaught testi (@thm:mstr-vaught) gerekir. Bölüm 7'den tipler, tip uzayı ve doygun modeller gerekir. Kısım 8.4, Bölüm 5 ve 6'nın asal cisimlerini, Kısım 8.6 ise Bölüm 4'teki niceleyici elemeyi (@thm:qelm-examples) kullanır.
