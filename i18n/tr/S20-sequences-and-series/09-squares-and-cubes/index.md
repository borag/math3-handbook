---
title: "Kare ve küp toplamları"
source: content/S20-sequences-and-series/09-squares-and-cubes/index.md
source_hash: "5ce72d48"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenji bir pazarda portakallardan yapılmış bir piramit görüyor. En üst katta bir portakal var. Onun altındaki katta $2 \times 2$, sonraki katta $3 \times 3$, en alt katta da $10 \times 10$ portakaldan oluşan birer kare var. Piramitte kaç portakal var? Kenji $1 + 4 + 9 + \dots + 100$ toplamını kat kat toplayabilir. Ama 30 katlı bir piramidi olan bir satıcı daha hızlı bir yol ister, biz de isteriz.

::: figure fig:sqc-opening {fig=s20-sqc-opening width=0.7}
10 katlı bir portakal piramidi, yandan görünüş. Üstten $k$. kat, $k \times k$ portakaldan oluşan bir karedir, yani bu katta $k^2$ portakal vardır. Katlardaki portakal sayıları 1, 4, 9 diye 100'e kadar gider.
:::

Bölüm 3'te $1 + 2 + \dots + n$ toplamını bulduk, Bölüm 6'da da bu tür toplamları $\sum$ işaretiyle yazdık. Bu bölümde ilk $n$ karenin toplamı olan $\sum_{k=1}^{n} k^2$ toplamını ve ilk $n$ küpün toplamı olan $\sum_{k=1}^{n} k^3$ toplamını buluyoruz. Formülleri tablolardan ve resimlerden tahmin ediyoruz, sonra onları birkaç yolla ispatlıyoruz: tümevarımla, teleskopik bir toplamla ve aynı şeyi iki kez sayan resimlerle. Sonunda tabanı üçgen olan top yığınlarını sayıyoruz.

::: note {for=teachers}
@sec:sqc-squares-guess, $\sum k^2$ formülünü bir oran tablosundan ve fark tablosundan bulur ve bir tablonun ispat olmadığını yineler. @sec:sqc-squares-proof kare piramit sayılarını tanımlar ve formülü iki kez ispatlar: tümevarımla ve çevrilmiş üç sayı üçgeniyle. @sec:sqc-telescoping formülü $(k + 1)^3 - k^3$ ifadesinin teleskopik toplamından türetir ve toplamı bir piramidin hacmiyle karşılaştırır. @sec:sqc-cubes, ilk $n$ küpün toplamının $T_n$ üçgensel sayısının karesi olduğunu tek sayı satırlarıyla, tümevarımla ve L biçimli parçalara bölünen bir kareyle ispatlar. @sec:sqc-mixed formülleri Bölüm 6'nın kurallarıyla birleştirir ve dörtyüzlü sayıları sayar. Sık görülen hatalar, bir tablonun birkaç satırını ispat saymak ve küp kuralını başka sayılar için kullanmaktır. Öğrencilerden her formülü kullanmadan önce $n = 1, 2, 3$ için kontrol etmelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\sum_{k=1}^{n} k^2$ ve $\sum_{k=1}^{n} k^3$ toplamlarını formüllerinden, tam bir aralık için ve aralığın bir kısmı için hesaplamak;
2. bu formülleri tümevarımla, teleskopik bir toplamla ve resimlerle ispatlamak;
3. ikinci ve üçüncü dereceden terimlerin toplamlarını hesaplamak için formülleri toplam kurallarıyla birleştirmek;
4. tabanı kare olan ve tabanı üçgen olan yığınlardaki topları saymak.

## Başlamadan önce

S8'den [[square-number|kare sayıları]] ve [[triangle-number|üçgensel sayıları]] bilmeniz gerekir. S15'ten [[square-of-sum|toplamın karesini]] ve [[cube-of-sum|toplamın küpünü]], $(k + 1)^3 = k^3 + 3k^2 + 3k + 1$, bilmeniz gerekir. Bölüm 1'den [[difference-sequence|farklar dizisini]] ve [[second-differences|ikinci farkları]] bilmeniz gerekir. Bölüm 3'ten @prop:gau-first-n önermesindeki $T_n = \frac{n(n + 1)}{2}$ formülünü ve @prop:gau-odd önermesindeki tek sayıların toplamını bilmeniz gerekir. Bölüm 6'dan [[sigma-notation|toplam sembolünü]], @sec:sig-rules kısmındaki toplam kurallarını ve @thm:sig-telescope teoremindeki [[telescoping-sum|teleskopik toplamları]] bilmeniz gerekir. Bölüm 8'den [[mathematical-induction|tümevarımla ispatı]] bilmeniz gerekir.
