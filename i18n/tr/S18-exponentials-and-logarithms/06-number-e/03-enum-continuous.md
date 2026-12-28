---
title: Her an eklenen faiz
source: content/S18-exponentials-and-logarithms/06-number-e/03-enum-continuous.md
source_hash: "d34c8ea0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Faizi her saniye ekleyen bir banka bile faizi yine adım adım ekler. Bu sürecin sonunu düşünebiliriz: her an eklenen ve tutarı hiç adım olmadan büyüten faiz. Bu kısım böyle bir faiz için tutarı bulur.

## %100'den herhangi bir orana

Yıllık faiz oranı $r$ ise ve faiz $n$ kez eklenirse 1 lira bir yılda $\left(1 + \frac{r}{n}\right)^n$ lira olur. $r = 0.05$ alın ve $m = 20n$ olsun. O zaman $\frac{r}{n} = \frac{0.05}{n} = \frac{1}{20n} = \frac1m$ ve $n = 0.05m$ olur. Kuvvetin kuvveti kuralına göre şu eşitlik geçerlidir:
$$ \left(1 + \frac{0.05}{n}\right)^n = \left(1 + \frac1m\right)^{0.05m} = \left(\left(1 + \frac1m\right)^m\right)^{0.05} = a_m^{0.05}. $$
Demek ki $\%5$ oranıyla $n$ parçalı tutar, $\%100$ oranıyla $m = 20n$ parçalı tutarın $0.05$ kuvvetidir. $n$ büyüdükçe $a_m$ sayısı $e$ sayısına yaklaşır ve tutar $e^{0.05}$ değerine yaklaşır.

::: proposition prop:enum-any-rate ($r$ oranıyla tutar)
$r > 0$ olsun ve $m \ge 1$ bir doğal sayı olsun. O zaman şunlar doğrudur:
$$ a_m^r < e^r < b_m^r, \qquad \text{ve} \qquad \frac{b_m^r}{a_m^r} = \left(1 + \frac1m\right)^r. $$
:::

::: proof
@def:enum-e tanımına göre $a_m < e < b_m$ olur. Üç sayı da pozitiftir ve $r > 0$ olduğundan “taban büyüdükçe kuvvet büyür” kuralı (@prop:rexp-base-order) $a_m^r < e^r < b_m^r$ sonucunu verir. Oran için $b_m = a_m \left(1 + \frac1m\right)$ yazılır ve çarpımın kuvveti kuralı $b_m^r = a_m^r \left(1 + \frac1m\right)^r$ sonucunu verir.
:::

$m$ büyüdükçe $\left(1 + \frac1m\right)^r$ oranı 1'e yaklaşır (@exr:enum-ratio-one). Yani $e^r$, tıpkı $e$ gibi, birbirine yaklaşan iki tutarın arasında sıkışır. $r = 0.05$ için:

| $m$ | 10 | 100 | 1000 |
|---|---|---|---|
| $a_m^{0.05}$ | 1.048 81 | 1.051 01 | 1.051 24 |
| $b_m^{0.05}$ | 1.053 82 | 1.051 53 | 1.051 30 |

ve $e^{0.05} = 1.051\,27\ldots$ Bir $k$ doğal sayısı için $r = \frac1k$ olduğunda, $m = kn$ ile aynı adımlar her $n$ için işler. Diğer oranlar için ispat N1 Analiz'in yöntemlerini gerektirir; burada sonucu ispatsız kabul ediyoruz.

## Sürekli bileşik faiz

::: definition def:enum-continuous (Sürekli bileşik faiz)
Yıllık $r$ oranlı faiz her an eklendiğinde buna **sürekli bileşik faiz** denir. 1 lira o zaman bir yılda $e^r$ lira olur. Bu sayı, $n$ büyüdükçe $\left(1 + \frac{r}{n}\right)^n$ tutarlarının yaklaştığı sayıdır.
:::

Bu 1 lira her yıl $e^r$ ile çarpılır, bu yüzden kuvvetin kuvveti kuralına göre $t$ yıl sonra $\left(e^r\right)^t = e^{rt}$ lira olur. $P$ anaparası şu tutara dönüşür:
$$ A = P e^{rt}. $$

::: example ex:enum-ten-years (Yıllık %5 faizle on yıl)
1000 lira 10 yıl boyunca yıllık $\%5$ faiz getiriyor. Yıllık, aylık ve sürekli bileşik faizi karşılaştırın.

Yıllık: $1000 \cdot 1.05^{10} \approx 1628.89$ lira. Aylık: $1000 \cdot \left(1 + \frac{0.05}{12}\right)^{120} \approx 1647.01$ lira. Sürekli: $1000 \cdot e^{0.5} \approx 1648.72$ lira. Aylık faiz sürekli faize şimdiden çok yakındır. Sürekli faizin tutarı bir üst sınırdır: faiz ne kadar sık eklenirse eklensin tutar buna yaklaşır ama ulaşmaz (@fig:enum-continuous).
:::

::: figure fig:enum-continuous {fig=s18-enum-continuous width=0.85}
Yıllık $\%5$ faizle 10 yıl boyunca 1000 lira. Yıllık bileşik faiz noktaları verir. Sürekli bileşik faiz, noktaların yukarısında kalan $y = 1000 e^{0.05t}$ eğrisini verir. 10 yıl sonra aradaki fark yaklaşık 20 liradır. Düşey eksen 0'dan başlamaz.
:::

Bir yılda $\%5$'lik sürekli faiz, tutarı $e^{0.05} \approx 1.051\,27$ ile çarpar. Yani yılda bir kez eklenen $\%5.127$ ile aynı etkiye sahiptir. @fig:enum-rates, yıllık $\%5$ oranı için farklı parça sayılarıyla yıllık büyümeyi karşılaştırıyor.

::: figure fig:enum-rates {fig=s18-enum-rates width=0.85}
Faiz bir kez, iki kez, 4 kez, 12 kez, 365 kez ve sürekli eklendiğinde, yılda $\%5$ faizli bir tutarın bir yıllık büyümesi, yüzde olarak. Sütunlar $\%5$'ten $\%5.127$'ye doğru yükselir ve onu hiç geçmez. Küçük farkları göstermek için düşey eksen $\%5$'ten başlar.
:::

::: example ex:enum-backwards (Şimdi ne kadar yatırmalı?)
Mai, yıllık $\%4$ sürekli bileşik faizle 5 yıl sonra 10 000 lirası olması için şimdi ne kadar yatırmalı?

$P e^{0.04 \cdot 5} = 10\,000$ olmalı, yani $P = 10\,000 \cdot e^{-0.2} \approx 8187.31$ lira. Negatif üs, Bölüm 1'deki gibi büyümeyi geriye doğru işletir.
:::

::: check chk:enum-continuous
1. Yıllık $\%3$ sürekli bileşik faizle 4 yıl sonraki tutar olan $2000 e^{0.03 \cdot 4}$ değerini hesaplayın.
2. Yılda bir kez eklenen hangi oran, bir tutarı $\%10$ sürekli bileşik faizle aynı kadar büyütür?
3. $\left(1 + \frac{0.5}{n}\right)^n$ ifadesini $m = 2n$ ile $a_m$ sayısının bir kuvveti olarak yazın.
4. Hangisi daha fazladır: her ay bileşik $\%6$ mı, sürekli bileşik $\%5.9$ mu?
:::
