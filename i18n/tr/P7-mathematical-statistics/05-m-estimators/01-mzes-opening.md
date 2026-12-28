---
title: "Newcomb'un ışığı"
source: content/P7-mathematical-statistics/05-m-estimators/01-mzes-opening.md
source_hash: "1509b5a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simon Newcomb 1882'de ışığın hızını ölçtü. Işığı, yaklaşık $7.4$ km'lik bir yol üzerinde bir aynaya gönderip geri aldı. Ölçüm serilerinden birinde kaydedilmiş $66$ süre vardır [@newcomb1891]. Aşağıdaki tabloda bir $x$ değeri, saniyenin milyonda birinin $24.8 + \frac{x}{1000}$ katı olan süreyi gösterir. Değerler, Stephen Stigler'ın bir makalesinin 5. tablosundaki değerlerdir [@stigler1977] ve R'nin MASS paketindeki kopyadan alınmıştır:

| Değer | $-44$ | $-2$ | 16 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kaç kez | 1 | 1 | 2 | 1 | 1 | 2 | 2 | 3 | 5 | 5 | 5 | 6 |

| Değer | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 36 | 37 | 39 | 40 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kaç kez | 7 | 5 | 3 | 2 | 5 | 2 | 1 | 4 | 1 | 1 | 1 |

İki değer, $-44$ ve $-2$, ötekilerin çok altındadır (@fig:mzes-newcomb). Merkezin iyi bir kestirimi nedir? Ortalama $26.21$, ortanca $27$ ve iki düşük değer olmadan ortalama $27.75$'tir. Ortalamanın olağan standart hatası $1.32$'dir, bu iki değer olmadan ise $0.64$'tür.

Bu üç kestirimin her biri, bilinmeyen $\theta$ merkezi için bir denklemi çözer:

- ortalama $\sum_i (x_i - \theta) = 0$ denklemini çözer;
- ortanca, toplamın $\theta = 27$'de işaret değiştirmesi anlamında, $\sum_i \operatorname{sgn}(x_i - \theta) = 0$ denklemini çözer;
- üçüncü kestirim, iki düşük değer için $w_i = 0$ ve ötekiler için $1$ ağırlığıyla $\sum_i w_i (x_i - \theta) = 0$ denklemini çözer.

Denklemler, tek bir değerin etkisi bakımından ayrılır. Birincisinde $-44$'ün terimi yaklaşık $-70$'tir ve olağan bir terimin büyüklüğü yaklaşık $5$'tir. İkincisinde her terim $-1$, $0$ ya da $1$'dir. Üçüncüsü önce veriye bakar, sonra elle karar verir.

Böyle bir denklemin çözümü ne zaman doğru değere yakınsar ve hatasının dağılımı nedir? Verinin bir kısmı yanlışsa hangi denklem iyidir?

## Bildiklerimiz

Tek bir parametre ve log-yoğunluğunun üç türevi olan doğru bir model için P2, skorun tutarlı bir sıfırının limit dağılımının, varyansı $1/I(\theta_0)$ olan bir normal dağılım olduğunu ispatlar (@thm:mle-asymptotic-normal). Hatalarının varyansları farklı olan doğrusal model için P2, kestirimin varyansını bir [[sandwich-estimator|sandviçle]] kestirir (@prop:nlm-sandwich).

Burada denklemin bir olabilirlikten gelmesi gerekmez ve model yanlış olabilir.

::: check chk:mzes-opening
1. $-44$ değerini $-440$ yapın. Üç kestirime ne olur?
2. Tablonun kaç değeri $27$'nin altındadır, kaçı $27$'ye eşittir ve kaçı $27$'nin üstündedir? $\sum_i \operatorname{sgn}(x_i - 27)$ toplamını hesaplayın.
3. İki standart hata, $s = 10.75$ ve $s = 5.08$ için $s/\sqrt n$'dir. Bunları kontrol edin.
:::
