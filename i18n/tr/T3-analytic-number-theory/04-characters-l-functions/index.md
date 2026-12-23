---
title: "Dirichlet karakterleri ve L-fonksiyonları"
source: content/T3-analytic-number-theory/04-characters-l-functions/index.md
source_hash: "0d65a139"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $p > 2$ asalı $4k + 1$ ya da $4k + 3$ biçimindedir. $10^6$'ya kadar birinci biçimde $39\,175$, ikinci biçimde $39\,322$ asal vardır (@fig:anch-opening). İki sınıf neredeyse eşit pay alır. Nedenini görmek için, hem $n$'nin sınıfını bilen hem de $n$'nin asalların nasıl bir çarpımı olduğunu bilen bir fonksiyona ihtiyacımız var. Hangi fonksiyonlar ikisini de yapar ve onları serisine koyduğumuzda $\zeta(s)$ neye dönüşür?

::: figure fig:anch-opening {fig=t3-anch-opening width=0.95}
Solda: $x \le 200$ için, $x$'e kadar olan $4k + 1$ (düz çizgi) ve $4k + 3$ (kesikli) asallarının sayısı. Sağda: $x \le 10000$ için ikinci sayı eksi birinci sayı. $10^4$'e kadar hiçbir zaman $0$'ın altında değildir ve en çok $19$'dur.
:::

Böyle fonksiyonlar $q$ modülündeki karakterlerdir. Bölüm 5 onları, $q$ modülünde $\gcd(a, q) = 1$ olan her $a$ sınıfının sonsuz sayıda asal içerdiğini ispatlamak için kullanır. Bu bölüm, Bölüm 2'nin $\zeta(s)$'yi hazırladığı gibi, $L(s, \chi)$ fonksiyonlarını hazırlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $q$ modülündeki bütün karakterleri yazmak ve tek bir kalan sınıfını bunlar üzerinden bir ortalama olarak yazmak;
- bir karakterin kondüktörünü bulmak ve onun ardındaki ilkel karakteri bulmak;
- gerçek ilkel karakterleri listelemek ve değerlerini Jacobi sembolüyle hesaplamak;
- gerçek bir karakterin Gauss toplamını hesaplamak ve $\chi(n)$'nin herhangi bir aralık üzerinden toplamını sınırlamak;
- $L(s, \chi)$'yi bütün düzleme devam ettirmek ve fonksiyonel denklemini ispatlamak;
- $\frac{L'}{L}(s, \chi)$'yi sıfırlar üzerinden bir toplam olarak yazmak ve ilk sıfırları bilgisayarla bulmak.

## Ön koşullar

T1'den $q$ modülünde tersinir elemanlara ihtiyacınız var: [[primitive-root|ilkel kökler]], indeksler, $2^k$ modülünde tersinir elemanlar (Bölüm 2); ayrıca [[chinese-remainder-theorem|Çin kalan teoremi]] (Bölüm 1), [[mobius-inversion|Möbius ters çevirmesi]] (Bölüm 5) ve [[jacobi-symbol|Jacobi sembolüyle]] karesel karşılıklılık (Bölüm 4) gerekir. N5'ten [[gamma-function|gama fonksiyonu]] ve [[hadamard-factorization-theorem|Hadamard teoremi]] gerekir. Bu kitabın Bölüm 1'inden kısmi toplama ve [[euler-product|Euler çarpımı]] gerekir. Bölüm 2'den kaydırmalı teta fonksiyonu, Euler-Maclaurin formülü, Stirling formülü ve Phragmén ile Lindelöf'ün teoremi gerekir.

Bu bölümde $q \ge 1$ bir tam sayı, $s = \sigma + it$, $\log$ doğal logaritma ve $e(x) = e^{2\pi i x}$'tir. $q$ modülünde $n$ üzerinden bir toplamda her sınıf için bir terim vardır. Başka koşul olmadan $\chi$ üzerinden alınan toplamlar $q$ modülündeki bütün karakterleri dolaşır. Bir $O$ içindeki, bir parametreye bağlı olan bir sabit, o parametreyi indis olarak taşır.
