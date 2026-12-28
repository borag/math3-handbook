---
title: "Aynı adım: aritmetik diziler"
source: content/S20-sequences-and-series/02-arithmetic-sequences/index.md
source_hash: "b35391d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tiyatroda 30 sıra koltuk var. En öndeki 1. sırada 20 koltuk var ve her sırada, önündeki sıradan 2 koltuk fazla var. 30. sırada kaç koltuk var? Tam 50 koltuklu bir sıra var mı? 51 koltuklu bir sıra var mı?

::: figure fig:ari-opening {fig=s20-ari-opening width=1}
Tiyatronun ilk beş sırası, yukarıdan görünüşle. Her sırada, önündeki sıraya göre her yanda bir koltuk fazla var. Bu yüzden sıralarda 20, 22, 24, 26 ve 28 koltuk var.
:::

Sıra sıra sayabilirsiniz: 20, 22, 24 ve böyle 29 kez devam edersiniz. Ama daha kısa bir yol var. 1. sıradan 30. sıraya gitmek için 29 adım atarız ve her adım 2 koltuk ekler. Böylece 30. sırada $20 + 29 \cdot 2 = 78$ koltuk vardır. Bu bölümde böyle dizileri inceleyeceğiz: her terimin, kendinden önceki terim ile aynı sayının toplamı olduğu diziler. Bunlar, sabit dizilerden sonra gelen en basit dizilerdir ve her yerdedir: koltuklarda, merdivenlerde, takvimlerde, çitlerde ve basit faizli birikimlerde.

::: note {for=teachers}
@sec:ari-same-step, bir aritmetik diziyi adım kuralıyla tanımlar, farklar dizisiyle kontrol eder ve birkaç eşit farkın hiçbir şeyi ispatlamadığı konusunda uyarır. @sec:ari-nth-term, $a_n = a_1 + (n - 1)d$ formülünü ispatlar ve bu formülü terimleri bulmak, bir sayının terim olup olmadığını anlamak ve bir listenin terimlerini saymak için kullanır. $\frac{q - p}{d} + 1$ sayımı, öğrencilerin en çok bir eksik saydığı yerdir. @sec:ari-graphs, bir dizinin ancak ve ancak $a_n = pn + q$ ise aritmetik olduğunu ispatlar. Bu durumda noktaları eğimi $d$ olan bir doğru üzerindedir. @sec:ari-middle, ikinciden başlayarak her terimin, komşularının aritmetik ortalaması olduğunu ve $m + n = p + q$ iken $a_m + a_n = a_p + a_q$ olduğunu ispatlar. Bu son bilgi, Bölüm 3'teki toplamlara hazırlık yapar. @sec:ari-uses, fikirleri bardaklara, basit faize, takvimlere ve kalanlara uygular. Her önermenin bir ispatı vardır ve ispatlar yalnızca S14 ve S15'teki cebiri kullanır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir dizinin aritmetik olup olmadığına karar vermek ve ortak farkını bulmak;
2. bir aritmetik dizinin herhangi bir terimini, ilk teriminden ve ortak farkından ya da iki teriminden bulmak;
3. bir sayının terim olup olmadığına karar vermek ve $13, 17, 21, \dots, 405$ gibi bir listenin terimlerini bir birimlik hata yapmadan saymak;
4. bir aritmetik diziyi $n$'nin doğrusal fonksiyonu olarak tanımlamak ve $d$'yi grafiğinin eğimi olarak okumak;
5. ikinciden başlayarak her terimin, komşularının aritmetik ortalaması olduğu bilgisini kullanmak ve iki sayı arasına sayılar yerleştirerek bir aritmetik dizi oluşturmak;
6. yığınları, merdivenleri, takvimleri ve basit faizi aritmetik dizilerle modellemek.

## Başlamadan önce

Bölüm 1'den [[number-sequence|dizileri]], onların $a_1, a_2, a_3, \dots$ [[sequence-term|terimlerini]], [[nth-term]] formülünü ve [[difference-sequence|farklar dizisini]] bilmeniz gerekir. S8'den bir örüntünün [[step-rule|adım kuralını]] ve [[general-rule|genel kuralını]], iki sayının [[mean|aritmetik ortalamasını]] bilmeniz gerekir. S14'ten $f(x) = mx + b$ [[linear-function|doğrusal fonksiyonunu]] ve bir doğrunun [[slope-of-line|eğimini]] bilmeniz gerekir. S9'dan [[simple-interest|basit faizi]] bilmeniz gerekir. S15'ten birinci ve ikinci dereceden denklemleri çözmeyi bilmeniz gerekir.
