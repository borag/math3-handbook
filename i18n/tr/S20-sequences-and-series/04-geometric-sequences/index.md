---
title: "Aynı çarpan: geometrik diziler"
source: content/S20-sequences-and-series/04-geometric-sequences/index.md
source_hash: "99fd7cfd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top 2 m yükseklikten düşüyor. Her sıçramadan sonra, düştüğü yüksekliğin $\frac34$ kadarına çıkıyor. 10. sıçramadan sonra ne kadar yükseğe çıkar? Hangi sıçramadan sonra 1 cm'den daha az yükseğe çıkar? Hiç sıçramayı bırakır mı?

::: figure fig:gsq-opening {fig=s20-gsq-opening width=0.8}
Açılış sorusundaki top. 2 m yükseklikten düşer, sonra 1.5 m, 1.125 m, 0.84 m ve 0.63 m yüksekliğe çıkar. Her yükseklik, kendinden önceki yüksekliğin $\frac34$ kadarıdır.
:::

Yükseklikler $2, 1.5, 1.125, 0.84375, \dots$ metredir. Farkları eşit değildir, bu yüzden bir aritmetik dizi oluşturmazlar. Ama her yükseklik, kendinden öncekinin aynı $\frac34$ sayısıyla çarpımıdır. 10 sıçramadan sonra top $2 \cdot \left(\frac34\right)^{10} \approx 0.113$ m yüksekliğe çıkar. Bu bölümde her teriminin, kendinden önceki terimin aynı çarpanla çarpımı olduğu dizileri inceleyeceğiz. Bu diziler sıçramaları, kâğıt boyutlarını, müzik notalarını ve birikimleri anlatır.

::: note {for=teachers}
S18, pozitif değerlerle sabit bir çarpanla büyümeyi tanıttı. Bu bölüm fikri bir diziye dönüştürür: ilk terim herhangi bir sayı, oran da 0 dışındaki herhangi bir sayı olabilir. Ana araçlar $a_n = a_1 r^{n-1}$ formülü, bir düzeyi aşan ilk terim için logaritmalar ve $r^n$'nin mutlak değeri için Bernoulli eşitsizliğidir. $|r| < 1$ için $r^n$'nin 0'a yaklaşması, Bölüm 10 ve 11'de yeniden karşımıza çıkar. Geometrik dizilerin toplamları Bölüm 5'te ele alınır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir dizinin geometrik olup olmadığına karar vermek ve ortak oranını bulmak;
2. bir geometrik dizinin herhangi bir terimini ilk teriminden ve oranından, ya da iki teriminden bulmak;
3. bir sayının dizinin terimi olup olmadığına karar vermek ve bir düzeyi aşan ya da bir düzeyin altına düşen ilk terimi bulmak için logaritma kullanmak;
4. oranın her türü için terimlerin nasıl davrandığını anlatmak: pozitif ya da negatif, mutlak değeri 1'den büyük ya da küçük;
5. ikinciden başlayarak her terimin karesinin, komşularının çarpımına eşit olduğunu kullanmak ve iki sayı arasına geometrik ortalamalar yerleştirmek;
6. kâğıt boyutlarını, müzik gamlarını, sıçramaları ve bileşik faizi geometrik dizilerle modellemek.

## Başlamadan önce

Bölüm 1'den [[number-sequence|dizileri]], onların $a_1, a_2, a_3, \dots$ [[sequence-term|terimlerini]], [[nth-term|genel terim formülünü]], [[increasing-sequence|artan]] ve [[decreasing-sequence|azalan]] dizileri bilmeniz gerekir. Bölüm 2'den [[arithmetic-sequence|aritmetik diziyi]] ve [[common-difference|ortak farkını]] bilmeniz gerekir. S18'den [[growth-factor|büyüme çarpanını]], [[exponential-growth|üstel büyümeyi]], [[exponential-decay|üstel azalmayı]], Bernoulli eşitsizliğini (@prop:dbl-bernoulli) ve [[logarithm|logaritmayı]] bilmeniz gerekir. S17'den [[geometric-mean|geometrik ortalamayı]], S15'ten de iki pozitif sayının aritmetik ortalamasının geometrik ortalamalarından küçük olmadığını (@prop:mm-mean) bilmeniz gerekir.
