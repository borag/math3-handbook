---
title: Evrensel kodlama ve Lempel-Ziv algoritmaları
source: content/P5-information-theory/06-universal-coding/index.md
source_hash: "59c51928"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dosyaları küçülten bir program, bir yabancıdan bir dosya alıyor. Dosyayı kimin, hangi dilde yazdığını ve harflerin birbirini hangi olasılıklarla izlediğini bilmiyor. Bölüm 5'teki kodların bu olasılıklara ihtiyacı vardır. Yine de böyle programlar iyi çalışır. Kimsenin kendisine betimlemediği bir kaynak için bir kod nasıl iyi olabilir?

Cevap, metnin kaynağını kendisinin betimlemesidir. @fig:lziv-opening, sonraki biti gördüğü bitlerden tahmin eden bir kodlayıcıyı gösteriyor. Okuyucu aynı bitleri görmüştür, bu yüzden aynı tahmini yapar ve hiçbir olasılık tablosu gönderilmez. 60 bitten sonra tahmin 0.24'tür ve gerçek olasılık olan 0.3'ten uzak değildir.

::: figure fig:lziv-opening {fig=p5-lziv-opening width=1.0}
1 gösterme olasılığı 0.3 olan bir madenî paranın 60 atışı boyunca, öğrenen bir kodun tahmini. Üstteki ve alttaki noktalar 1 ve 0 gelen atışlardır. Çizgi her atıştan önce 1'in tahmin edilen olasılığını, kesikli çizgi gerçek olasılığı gösterir. Bütün metin 50.3 bit tutar, parayı bilen bir kod ise 48.0 bit gerektirir.
:::

Bölümün iki parçası vardır. Birinci parçada, birkaç bilinmeyen sayısı olan bir kaynaklar sınıfı, örneğin bütün madenî paralar vardır. Orada bilmemenin kesin bedelini buluruz: $n$ harflik bir metinde her bilinmeyen sayı için yaklaşık $\frac12 \log n$ bit. Daha fazlasını ödemeyen bir kod veririz ve hiçbir kodun daha azını ödemediğini ispatlarız.

İkinci parçada sayılarla verilen hiçbir sınıf yoktur. Lempel ve Ziv yöntemi metni daha önce gördüğü parçalara böler ve bunları gösteren işaretçiler gönderir. Harf başına maliyetinin, belleği ne olursa olsun her ergodik kaynak için entropi oranına yakınsadığını ispatlıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kodu bir dağılıma ve bir dağılımı bir koda dönüştürmek, fazlalığı ve pişmanlığı hesaplamak;
- bitleri Krichevsky ve Trofimov tahmin edicisiyle kodlamak ve pişmanlığının en çok $\frac12 \log n + 1$ olduğunu ispatlamak;
- hiçbir kodun bütün madenî paralar için $\frac12 \log n - 2$'den küçük bir bedeli olmadığını ispatlamak;
- bir metni Lempel ve Ziv öbeklerine bölmek, bir kodlayıcı ve bir çözücü yazmak;
- Lempel-Ziv kodunun her ergodik kaynağın entropi oranına ulaştığını ispatlamak;
- bir harf ya da kelime geri gelene kadar geçen ortalama süreyi bulmak ve bunu, geçmişi gösteren işaretçileri olan bir kod için kullanmak.

## Ön koşullar

Bölüm 1: @lem:entr-gibbs, @thm:entr-bounds ve @thm:entr-chain-rule. Bölüm 2: @def:mutu-divergence ve @thm:mutu-nonnegative. Bölüm 4: @def:aepr-stationary, @thm:aepr-rate-exists, @thm:aepr-markov-aep ve @def:aepr-ergodic. Bölüm 5: @thm:srcd-entropy-bound, @thm:srcd-competitive ve @thm:srcd-arithmetic. P1: @thm:jensen, @thm:markov-inequality, @prop:cl-beta-function, @thm:normal-density-integrates ve @thm:continuity-of-probability.

Önceki gibi $\log$, 2 tabanındadır. $x^n$ kelimesi $x_1 x_2 \ldots x_n$'dir ve $h(t)$, olasılığı $t$ olan bir madenî paranın entropisidir. $0^0$'ı 1 sayarız.

Programlar `examples/P5/universal/` klasöründedir.
