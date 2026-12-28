---
title: F5'te en kısa program
source: content/P5-information-theory/06-universal-coding/08-lziv-link-kolmogorov.md
source_hash: "6baeb80f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En kısa programın ortalama uzunluğu {#sec:lziv-link-shortest-program link=F5}

F5 tek bir $x$ dizgisini hiçbir dağılım olmadan ölçer. Onun $C(x)$ sayısı, sabit bir evrensel makinenin $x$'i yazdığı en kısa girdinin uzunluğudur. F5'teki @thm:kolm-invariance gereğince başka hiçbir makinenin üstünlüğü, $x$'e bağlı olmayan bir $c_M$ sabitini aşmaz. Bu, tek kusuru olan mükemmel bir evrensel koddur: F5, hiçbir programın $C(x)$'i hesaplamadığını ispatlar. Böyle bir kod, bu bölümün kodlarıyla nasıl karşılaştırılır?

$X_1, X_2, \ldots$, olasılığı $\theta$ olan bir madenî paranın atışları olsun. $\frac1n \, \mathbb{E} \, C(X^n) \to h(\theta)$ olduğunu gösteriyoruz.

*Üst sınır.* $M$, $E(n)$'yi, sonra @sec:lziv-kt kısmındaki tahmin edici için aritmetik kod kelimesini okuyan ve metni yazan makine olsun. İçindeki bütün sayılar kesirdir, bu yüzden $M$ vardır ve $\theta$'yı içermez. @thm:lziv-kt gereğince okuduğu bitlerin ortalama sayısı en çok $n h(\theta) + \frac12 \log n + 3$ ile $E(n)$'nin uzunluğunun toplamıdır. Değişmezlik teoremi $c_M$ ekler.

*Alt sınır.* Her $x^n$ metnine en kısa $p$ girdisini verin ve önüne $E(\lvert p \rvert + 1)$ koyun. Farklı metinlerin girdileri farklıdır, bu yüzden bu kelimeler bir önek kodu oluşturur. @thm:srcd-entropy-bound gereğince ortalama uzunluğu en az $H(X^n) = n h(\theta)$'dır. F5'teki @prop:kolm-upper gereğince bir girdi hiçbir zaman $n$ ile bir sabitin toplamından uzun değildir. Demek ki $E(\lvert p \rvert + 1)$ kelimeleri en çok yaklaşık $\log n + 2 \log \log n$ bit ekler.

Demek ki madenî paralar için entropi, $\frac{\log n}n$ büyüklüğündeki terimler farkıyla, en kısa programın harf başına ortalama büyüklüğüdür. Aynı ispat zincirler için @prop:lziv-contexts ile işe yarar. Tek bir metin için $C(x)$ bu bölümün bütün maliyetlerinden çok daha küçük olabilir. Kısa bir program 1'den 65 535'e kadar ikili sayıları art arda yazar. @sec:lziv-parsing kısmında Lempel-Ziv kodu bu metni uzatmıştı.
