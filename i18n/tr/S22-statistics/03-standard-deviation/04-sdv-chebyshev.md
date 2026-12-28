---
title: "Kaç değer ortalamadan uzakta yer alır?"
source: content/S22-statistics/03-standard-deviation/04-sdv-chebyshev.md
source_hash: "d8d1c869"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Standart sapma, bir listenin ne kadarının ortalamaya yakın olduğunu söylediği için yararlıdır. Histogramı normal eğriyi izleyen bir listede değerlerin yaklaşık %68'i ortalamadan en çok bir standart sapma, yaklaşık %95'i en çok iki standart sapma uzakta yer alır (@cor:nor-rule). Birçok liste normal eğriyi izlemez. Gayzer bekleme süreleri iki tepelidir, ozon ölçümleri ise çarpıktır. Her liste için geçerli bir sınır var mı?

## Chebyshev eşitsizliği

::: theorem thm:sdv-chebyshev (Bir liste için Chebyshev eşitsizliği)
$n$ değerli bir listenin ortalaması $\bar{x}$, standart sapması $\sigma > 0$ olsun ve $k > 0$ olsun. O zaman değerlerin en çok $\frac{1}{k^2}$ kesri $|x_i - \bar{x}| \geq k\sigma$ koşulunu sağlar.
:::

::: proof
$|x_i - \bar{x}| \geq k\sigma$ olan değerlerin sayısına $m$ deyin. Bunlara uzak değerler deyin. $\sigma$'nın tanımından şunu buluruz:
$$ n\sigma^2 = \sum_{i=1}^{n} (x_i - \bar{x})^2 \geq \sum_{\text{uzak } i} (x_i - \bar{x})^2 \geq m \cdot k^2 \sigma^2 . $$
İlk eşitsizlikte uzak olmayan değerlerin terimleri atılır ve bu terimler negatif değildir. İkinci eşitsizlik geçerlidir, çünkü her uzak değer için $(x_i - \bar{x})^2 \geq k^2 \sigma^2$ olur. $n k^2 \sigma^2 > 0$ ile bölün: $\frac{m}{n} \leq \frac{1}{k^2}$.
:::

$k = 2$ için her listenin en çok $\frac14$ kadarı ortalamadan 2 ya da daha fazla standart sapma uzaktadır. Yani en az %75'i ortalamadan 2 standart sapmadan daha az uzaktadır. $k = 3$ için en az $1 - \frac19 \approx \%88.9$ kadarı 3 standart sapmadan daha az uzaktadır. $k \leq 1$ için sınır 1 ya da daha büyüktür ve hiçbir şey söylemez.

::: example ex:sdv-ozone (Ozon ölçümleri)
116 ozon ölçümünün ortalaması 42.1 ppb, standart sapması 32.8 ppb'dir. Ortalamadan 2 standart sapma çıkarılınca sonuç negatif olur ve hiçbir ölçüm negatif değildir. Ortalamaya 2 standart sapma eklenince, yuvarlanmamış değerlerle, 107.8 ppb bulunur. Yalnızca 7 günde, yani günlerin %6.0'ında, ölçüm 107.8 ppb ya da daha yüksektir (@fig:sdv-chebyshev). Teorem %25'e kadar izin verir.
:::

::: figure fig:sdv-chebyshev {fig=s22-sdv-chebyshev width=1}
1973'te New York'ta 116 günün ozon ölçümleri [@chambers1983]. Koyu sütunlar ortalama artı 2 standart sapmanın ötesindedir. Günlerin %6.0'ını oluştururlar.
:::

@fig:sdv-bound, birkaç $k$ değeri için sınırı iki gerçek listeyle karşılaştırıyor. Gerçek yüzdeler sınırın çok altında kalır. Sınır her liste için, tuhaf listeler için de geçerli olmak zorundadır, bu yüzden temkinlidir.

::: figure fig:sdv-bound {fig=s22-sdv-bound width=0.85}
Gayzer bekleme süreleri ve ozon ölçümleri için, ortalamadan en az $k$ standart sapma uzaktaki değerlerin yüzdesi ve Chebyshev sınırı $\frac{100}{k^2}$.
:::

## Sınır iyileştirilemez

Sınıra tam olarak ulaşan listeler vardır. $-2$, 0, 0, 0, 0, 0, 0, 2 olan 8 değeri alın. Ortalama 0'dır ve varyans $\frac{4 + 4}{8} = 1$ olduğundan $\sigma = 1$ olur. $\pm 2$ değerleri ortalamadan tam 2 standart sapma uzaktadır ve listenin $\frac28 = \frac14$ kadarıdır. Bu yüzden $k = 2$ için, her listede geçerli olan ve $\frac{1}{k^2}$'den daha iyi bir sınır yoktur.

::: pitfall pit:sdv-normal-rule (68-95 kuralı her liste için bir teorem değildir)
%68 ve %95 yüzdeleri normal eğriyi izleyen listeler için geçerlidir. Diğer listeler için Chebyshev teoremini kullanın. Örneğin histogram iki tepeli olduğu için gayzer bekleme sürelerinin yalnızca %59.5'i ortalamadan en çok bir standart sapma uzaktadır.
:::

::: check chk:sdv-chebyshev
1. Bir listenin ortalaması 50, standart sapması 10'dur. Listenin en az yüzde kaçı 30 ile 70 arasında (uçlar hariç) yer alır?
2. $k = 3$ için Chebyshev sınırına ulaşan 18 değerli bir liste verin.
3. Bir listenin %30'u ortalamadan 2 ya da daha fazla standart sapma uzakta olabilir mi?
:::
