---
title: Asal sayılar ve denklikler
source: content/F1-proofs/09-primes-congruences/index.md
source_hash: "dc22ddff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1'den 100'e kadar olan sayıları on satıra yazın. 2'yi daire içine alın ve ondan sonra gelen her ikinci sayıyı silin: 4, 6, 8 ve böyle devam eder. Silinmemiş bir sonraki sayı 3'tür. Onu daire içine alın ve ondan sonra gelen her üçüncü sayıyı silin. 5 ve 7 ile de aynı şekilde sürdürün. Geriye kalan sayılar 100'e kadar olan asal sayılardır ve @fig:sieve-100 bunları gösteriyor. Bunlardan 25 tane vardır ve basit bir örüntü izlemezler: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31 ve devamı.

::: figure fig:sieve-100 {fig=f1-sieve-100 width=0.62}
1'den 100'e kadar olan sayılarda Eratosthenes kalburu. 25 asal sayı renklidir. 4'ten başlayarak diğer her sayının üzerinde, en küçük asal çarpanını gösteren bir çizgi vardır. 2 için yükselen bir çizgi, 3 için alçalan bir çizgi, 5 için yatay bir çizgi ve 7 için dik bir çizgi vardır. $11 \cdot 11 = 121$ olduğu için 100'e kadar hiçbir sayı daha büyük bir çarpana ihtiyaç duymaz.
:::

Asal sayılar çarpmanın atomlarıdır. 2'den başlayarak her doğal sayı asal sayıların bir çarpımıdır ve bu yalnızca tek bir biçimde olur. Bu bölüm, Bölüm 8'in araçlarından yola çıkarak bu olguyu, yani aritmetiğin temel teoremini ispatlar. Sonra kalanlarla yapılan aritmetiğe geçer. Bir saatte, saat 7'den 9 saat sonra saat 4 olur. Bu türden aritmetiğin Fermat'ya ve Euler'e uzanan kendi kuralları vardır. Bölüm, bu kurallara dayanan ve her gün internette iletileri koruyan bir gizli yazı yöntemi olan RSA ile sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayının asal olup olmadığına karar vermek ve Eratosthenes kalburuyla $n$'ye kadar olan asal sayıları bulmak;
- Öklid lemmasını ve sonsuz sayıda asal sayı olduğunu söyleyen Öklid teoremini ispatlamak;
- asal çarpanlara ayırmanın var olduğunu ve tek olduğunu ispatlamak, bunu bölenleri, en büyük ortak bölenleri ve en küçük ortak katları bulmak için kullanmak;
- denklikler ile hesap yapmak, $n$ modülünde tersleri bulmak ve bunların ne zaman var olduğunu bilmek;
- Fermat'nın küçük teoremini ve Euler teoremini ispatlamak, $n$ modülünde büyük kuvvetleri hesaplamak;
- aralarında asal modüllü iki denkliği Çin kalan teoremiyle çözmek;
- RSA'nın neden işe yaradığını küçük sayılarla açıklamak.

## Ön koşullar

Bu bölüm Bölüm 8 üzerine kuruludur: bölünebilme (@def:divides), bölme algoritması (@thm:division-algorithm), en büyük ortak bölen ve Bézout özdeşliği (@thm:bezout) ve aralarında asal bir çarpanın sadeleştirilebileceğini söyleyen lemma (@lem:div-coprime-divides). Bölüm 7'den güçlü tümevarıma (@thm:strong-induction) ve $n \geq 2$ olan her $n$'nin asal sayıların bir çarpımı olduğu olgusuna (@prop:ind-prime-product) ihtiyacınız var. Bölüm 6'dan $n$ modülünde denklik (@ex:rel-congruence) ve $\mathbb{Z}_n$ sınıfları (@ex:rel-integers-mod-n) gerekir.
