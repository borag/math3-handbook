---
title: "Kayıpsız kaynak kodlaması: Kraft eşitsizliği, Huffman kodları ve aritmetik kodlar"
source: content/P5-information-theory/05-source-coding/index.md
source_hash: "26a490f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makine $a, b, c, d, e$ harflerini 0.4, 0.2, 0.2, 0.1 ve 0.1 olasılıklarıyla gönderiyor. Harflerini bit olarak saklıyoruz ve her harfi hatasız geri okuyabilmemiz gerekiyor. Harf başına kaç bite ihtiyacımız vardır?

Sabit bir uzunluk için 3 bit gerekir, çünkü 2 bitlik yalnızca dört kelime vardır. @fig:srcd-trees, olası harflere kısa kelimeler veren iki kodu gösteriyor. Birincisinin uzunlukları 2, 2, 2, 3, 3, ikincisininkiler 1, 2, 3, 4, 4'tür. Farklı görünürler, ama ikisi de harf başına ortalama 2.2 bit tutar. Entropi 2.12 bittir.

::: figure fig:srcd-trees {fig=p5-srcd-trees panels=2 width=1.0}
Olasılıkları 0.4, 0.2, 0.2, 0.1 ve 0.1 olan beş harf için iki kod. Sola giden bir ayrıt 0, sağa giden bir ayrıt 1 yazar. Bir harfin kod kelimesi, kökten harfin yaprağına giden yol üzerindeki basamakların listesidir. İki kod da harf başına ortalama 2.2 bit gerektirir.
:::

Bölüm 4 küçük bir hataya izin verdi ve yalnızca olası kelimeleri sakladı. Bu bölüm hiçbir hataya izin vermez ve kod kelimelerinin uzunlukları farklı olabilir. Bize iki soru yol gösterir. Metnin okunabilir olması gerekiyorsa hangi uzunluk listeleri mümkündür? Ve verilen bir dağılım için hangi liste en iyisidir? Birinci soruyu Kraft eşitsizliği, ikincisini Huffman algoritması cevaplar. Entropi bütün kodlar için alt sınırdır.

Bölümün son parçası bütün bir metni bir kerede kodlar. Bir aritmetik kod, birim aralığı her metin için bir parçaya böler. Maliyeti entropiden en çok 2 bit fazladır; bu 2 bit harf başına değil, bütün metin içindir. Son kısım, bunun 32 bitlik tam sayılarla nasıl yapılacağını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir kodun geri okunup okunamayacağını, kelimelerinin kalanlarıyla test etmek;
- hangi uzunluk listelerinin bir koda ait olduğuna Kraft eşitsizliğiyle karar vermek ve kodu kurmak;
- ortalama uzunluğun en az entropi kadar olduğunu ve $\log(1/p(x))$'in her bir kelime için neredeyse bir alt sınır olduğunu ispatlamak;
- dağılımın yanlış tahmin edilmesinin maliyetini bulmak;
- iki ya da daha çok basamak için Huffman algoritmasıyla bir en iyi kod kurmak ve en iyi olduğunu ispatlamak;
- bir metni bir aralık olarak kodlamak ve geri okumak;
- tam sayılarla çalışan bir aritmetik kodlayıcı yazmak, eldelerini yönetmek ve kaybını sınırlamak.

## Ön koşullar

Bölüm 1: @def:entr-law, @def:entr-entropy, @lem:entr-gibbs, @def:entr-conditional, @eq:entr-word, @thm:entr-chain-rule ve @ex:entr-no-fewer. Bölüm 2: yanlış bir dağılımın maliyeti için @def:mutu-divergence ve @eq:mutu-cross, ayrıca @lem:mutu-log-sum. Bölüm 4: @def:aepr-stationary, @thm:aepr-rate-exists ve @thm:aepr-iid. P1: bir kez @thm:borel-cantelli-first.

Önceki gibi $\log$, 2 tabanında logaritmadır ve $H(X)$ bit cinsindendir. Kod kelimelerinin basamakları, $D \ge 2$ olmak üzere $\{0, 1, \ldots, D - 1\}$ kümesindendir ve $D$ tabanındaki entropi için $H_D(X) = H(X)/\log D$ yazarız. $\lceil t \rceil$, en az $t$ olan en küçük tam sayıyı, $\lfloor t \rfloor$ ise en çok $t$ olan en büyük tam sayıyı gösterir. Bir $[s, t)$ aralığı $s$'yi içerir, $t$'yi içermez.

Programlar `examples/P5/coding/` klasöründedir.
