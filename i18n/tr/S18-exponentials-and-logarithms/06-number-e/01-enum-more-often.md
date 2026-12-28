---
title: Faizin gitgide daha sık eklenmesi
source: content/S18-exponentials-and-logarithms/06-number-e/01-enum-more-often.md
source_hash: "bdb39f16"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir banka yıllık $r$ oranında faiz öder. Oran ondalık gösterimle yazılır, yani $\%6$ için $r = 0.06$ olur. Birçok banka bir yılın tamamını beklemez. Yılı $n$ eşit parçaya, yani [[compounding-period|faiz dönemlerine]] böler ve faizi her parçanın sonunda ekler.

## $n$ parça için tutar

Yılın her parçasında banka $\frac{r}{n}$ oranını öder. Böylece her parça tutarı $1 + \frac{r}{n}$ büyüme çarpanıyla çarpar ve $n$ parçadan sonra tutar $P\left(1 + \frac{r}{n}\right)^n$ olur.

::: example ex:enum-six-percent (Yılda %6, daha sık)
1000 lira, yıllık $\%6$ faiz getiriyor. Faiz bir kez, iki kez, 12 kez ve 365 kez eklendiğinde bir yıl sonraki tutarı bulun.

Bir kez: $1000 \cdot 1.06 = 1060$ lira. İki kez: $1000 \cdot 1.03^2 = 1060.90$. 12 kez: $1000 \cdot 1.005^{12} \approx 1061.68$. 365 kez: $1000 \cdot \left(1 + \frac{0.06}{365}\right)^{365} \approx 1061.83$. Faizin daha sık eklenmesi her defasında yarar sağlar ama 12 parçadan 365 parçaya geçişteki kazanç yalnızca 15 kuruştur.
:::

Oran büyüdükçe etki de büyür. Etkiyi iyi görmek ve kolay hesaplamak için $r = 1$, yani $\%100$, ve $P = 1$ alalım. Bir yıl sonraki tutar şudur:
$$ a_n = \left(1 + \frac1n\right)^n. $$

| $n$ | 1 | 2 | 4 | 12 | 100 | 365 | 10 000 |
|---|---|---|---|---|---|---|---|
| $a_n$ | 2 | 2.25 | 2.441 | 2.613 | 2.705 | 2.715 | 2.718 |

@fig:enum-steps tutarın yıl boyunca nasıl büyüdüğünü gösteriyor. Parça sayısı arttıkça adımlar küçülür ama daha sık gelir ve yıl sonundaki tutar daha büyük olur.

::: figure fig:enum-steps {fig=s18-enum-steps width=0.85}
Yıllık $\%100$ faizle 1 lira. Faiz bir kez (sonda), iki kez, dört kez ve 12 kez eklendiğinde yıl boyunca tutar. Her adım tutarı $1 + \frac1n$ ile çarpar. Son tutarlar 2, 2.25, 2.441 ve 2.613 liradır.
:::

## Tutarlar artar

Tablo, $a_n$ değerinin $n$ ile arttığını düşündürüyor. Bir tablo bunu ispatlamaz ama Bernoulli eşitsizliği ispatlar. @prop:dbl-bernoulli önermesinin ispatında $n$'den $n + 1$'e geçen adım $nr^2$ terimini atar. $n \ge 1$ ve $r \ne 0$ için bu terim pozitiftir, bu yüzden $n \ge 2$ için eşitlik hiç sağlanmaz ve $\ge$ yerine $>$ yazabiliriz (buna kesin eşitsizlik denir):
$$ (1 + r)^n > 1 + nr \quad \text{burada }  r \ge -1, \ r \ne 0, \ n \ge 2. $$

::: proposition prop:enum-rise (Daha çok parça, daha çok para)
Her $n \ge 2$ doğal sayısı için $a_{n-1} < a_n$ olur. Yani $a_1 < a_2 < a_3 < \dots$
:::

::: proof
$\frac{a_n}{a_{n-1}} > 1$ olduğunu gösterelim. $1 + \frac1n = \frac{n+1}{n}$ ve $1 + \frac{1}{n-1} = \frac{n}{n-1}$ yazalım. O zaman şu eşitlik geçerlidir:
$$ \frac{a_n}{a_{n-1}} = \frac{\left(\frac{n+1}{n}\right)^n}{\left(\frac{n}{n-1}\right)^{n-1}} = \frac{n}{n-1} \cdot \left(\frac{n+1}{n} \cdot \frac{n-1}{n}\right)^n = \frac{n}{n-1} \cdot \left(1 - \frac{1}{n^2}\right)^n. $$
Ortadaki adımda payı ve paydayı $\frac{n}{n-1}$ ile çarptık. Şimdi, $-1$'den küçük olmayan ve 0 olmayan $r = -\frac{1}{n^2}$ için Bernoulli'nin kesin eşitsizliğini kullanalım:
$$ \left(1 - \frac{1}{n^2}\right)^n > 1 - \frac{n}{n^2} = 1 - \frac1n = \frac{n-1}{n}. $$
Böylece $\frac{a_n}{a_{n-1}} > \frac{n}{n-1} \cdot \frac{n-1}{n} = 1$ olur.
:::

Aynı ispat her $r > 0$ oranı için geçerlidir: $\left(1 + \frac{r}{n}\right)^n$ tutarı $n$ ile artar (@exr:enum-any-rate alıştırması). Yani yıllık oran aynıyken faizin daha sık eklenmesi her zaman daha çok para getirir ama tablo kazancın gitgide küçüldüğünü gösteriyor.

## 1'e yakın bir taban, büyüyen bir üs

::: pitfall pit:enum-one
“$1 + \frac1n$ tabanı gitgide 1'e yaklaşır ve 1'in her kuvveti 1'dir. Öyleyse $a_n$ da 1'e yaklaşır.” Bu yanlıştır: $a_n$ 2'den başlayarak artar. Taban 1'e yaklaşır ama üs $n$ aynı anda büyür ve bu iki etki ters yönde çeker.
:::

Hangi etkinin kazanacağı, her birinin ne kadar hızlı ilerlediğine bağlıdır. @fig:enum-balance, tabanı aynı ($1 + \frac1n$), üsleri farklı üç diziyi karşılaştırıyor. Üs $\sqrt{n}$ iken taban kazanır ve değerler 1'e doğru düşer. Üs $n^2$ iken üs kazanır ve değerler her sınırın ötesine büyür. Üs $n$ iken ikisi dengededir ve değerler gittikçe $2.718\ldots$'e yaklaşır.

::: figure fig:enum-balance {fig=s18-enum-balance width=0.85}
$n = 1, \dots, 30$ için $1 + \frac1n$ tabanlı üç dizi. Üs $\sqrt n$ iken değerler 1'e doğru düşer. Üs $n$ iken değerler artar ve 3'ün altında kalır. Üs $n^2$ iken hızla büyür: $n = 10$ için değer şimdiden $1.1^{100} \approx 13\,781$ olur ve resmin çok yukarısında kalır.
:::

::: check chk:enum-more-often
1. $a_3 = \left(\frac43\right)^3$ değerini kesir ve ondalık gösterim olarak hesaplayın.
2. 5000 lira, yıllık $\%4$ faiz getiriyor ve faiz her üç ayda bir ekleniyor. Bir yıl sonraki tutarı bulun.
3. $r = -\frac14$ ve $n = 2$ için Bernoulli'nin kesin eşitsizliğini kontrol edin.
4. $\left(1 + \frac{1}{100}\right)^{100}$ sayısı $\left(1 + \frac{1}{99}\right)^{99}$ sayısından büyük mü, küçük mü? Hesap makinesi kullanmadan bir gerekçe verin.
:::
