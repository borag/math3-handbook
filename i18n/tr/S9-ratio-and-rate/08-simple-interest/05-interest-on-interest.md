---
title: Faiz üzerine faiz
source: content/S9-ratio-and-rate/08-simple-interest/05-interest-on-interest.md
source_hash: "86b7c205"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok banka faizi başka bir biçimde öder. Her yılın sonunda faizi anaparaya ekler. Ertesi yıl oran, yeni ve daha büyük tutar üzerinden ödenir. Böylece ilk yılın faizi de faiz kazanır.

::: definition def:sint-compound (Bileşik faiz) {lean="none: the name of a kind of interest; the proposition of this section states the formula"}
**Bileşik faiz**, her yılın sonunda anaparaya eklenen faizdir; böylece ertesi yılın faizi, anapara ve o ana kadarki faiz üzerinden ödenir.
:::

## Yıl yıl

Mai $10\,000$ lirayı yıllık %10 bileşik faizle bankaya yatırıyor. İlk yıl faiz $10\,000$ liranın %10'u, yani 1000 lira olur ve Mai'nin $11\,000$ lirası olur. İkinci yıl faiz $11\,000$ liranın %10'u, yani 1100 lira olur ve Mai'nin $12\,100$ lirası olur. Üçüncü yıl faiz $12\,100$ liranın %10'u, yani 1210 lira olur ve Mai'nin $13\,310$ lirası olur. @fig:sint-compound içindeki resim bunu basit faizle karşılaştırıyor.

::: figure fig:sint-compound {fig=s9-sint-compound width=1}
Yıllık %10 ile 3 yıl boyunca $10\,000$ lira. Basit faiz her yıl 1000 lira ekler. Bileşik faiz anapara üzerinden aynı 1000 lirayı, ayrıca o ana kadarki faizin %10'unu ekler: 2. yılda 100 lira, 3. yılda 210 lira. Koyu blok, faizin faizidir.
:::

Tutar her yıl %10 artar. Yani her yıl, değişim çarpanı 1.1 olan bir [[percent-increase|yüzde artıştır]] (@prop:pch-increase) ve yıllar art arda gelen değişimlerdir (@prop:pch-row).

::: proposition prop:sint-compound (Bileşik faiz)
Bir $P$ anaparası yıllık $\%r$ bileşik faiz kazanıyor. $m = 1 + \tfrac{r}{100}$ olsun. O zaman $t$ tam yıl sonraki tutar şudur:
$$A = P \times \underbrace{m \times m \times \cdots \times m}_{t \text{ çarpan}},$$
bu da kısaca $P \times m^t$ diye yazılır.
:::

::: proof
Tutar her yıl kendisinin $\%r$'si kadar artar. @prop:pch-increase uyarınca yıl sonundaki tutar, yıl başındaki tutarın $m$ katıdır. Bu yüzden 1 yıl sonra tutar $P \times m$, 2 yıl sonra $P \times m \times m$ olur ve sonraki her yıl bir $m$ çarpanı daha ekler. $t$ yıl sonra $t$ çarpan vardır.
:::

Mai için: $10\,000 \times 1.1 \times 1.1 \times 1.1 = 10\,000 \times 1.331 = 13\,310$ lira. Bileşik faiz $13\,310 - 10\,000 = 3310$ lira olur. Basit faizle $3 \times 1000 = 3000$ lira olurdu.

::: example ex:sint-compound-small (%5 ile üç yıl)
Leo 8000 lirayı yıllık %5 faizle 3 yıllığına bankaya yatırıyor. Bileşik faizi basit faizle karşılaştırın.

Değişim çarpanı 1.05'tir. Bileşik faiz: $8000 \times 1.05 = 8400$ lira, sonra $8400 \times 1.05 = 8820$ lira, sonra $8820 \times 1.05 = 9261$ lira. Basit faiz: faiz her yıl 400 liradır, bu yüzden $8000 + 3 \times 400 = 9200$ lira. Bileşik faiz $9261 - 9200 = 61$ lira fazla öder.
:::

## Bileşik faiz neden daha çok kazandırır

İlk yıl iki faiz türü aynıdır. İkinci yıldan başlayarak bileşik faiz, o ana kadarki faiz üzerinden de öder. @fig:sint-square içindeki resim iki yılı bir alan olarak gösteriyor.

::: figure fig:sint-square {fig=s9-sint-square width=1}
Bir alan olarak iki yıllık bileşik faiz; anaparanın $\tfrac{r}{100}$ kadarı $r$ ile gösterilmiştir. Kenarı $1 + r$ olan kare; 1 anaparadan, iki $r$ şeridinden (her yıl anaparanın faizi) ve küçük bir $r \times r$ karesinden (1. yılın faizinin faizi) oluşur.
:::

::: proposition prop:sint-two-years (İki yıllık bileşik faiz)
Bir $P$ anaparası 2 yıl boyunca yıllık $\%r$ kazanıyor. O zaman bileşik faiz, basit faizden $P \times \left(\tfrac{r}{100}\right)^2$ kadar fazladır.
:::

::: proof
$s = \tfrac{r}{100}$ olsun. @prop:sint-compound uyarınca bileşik tutar $P \times (1 + s) \times (1 + s)$ olur. Dağılma özelliğine göre $(1 + s) \times (1 + s) = 1 + s + s + s \times s = 1 + 2 \times s + s^2$ olur. @prop:sint-formula uyarınca basit faizli tutar $P \times (1 + 2 \times s)$ olur. Fark $P \times s^2$ olur.
:::

Mai için $P \times s^2 = 10\,000 \times 0.1 \times 0.1 = 100$ lira olur: @fig:sint-compound içindeki resimde 2. yılın koyu bloğu. Yıllar arttıkça fark daha hızlı büyür. @fig:sint-compare içindeki resim, yıllık %10 ile 10 yıl boyunca 1000 lirayı gösteriyor.

::: figure fig:sint-compare {fig=s9-sint-compare width=1}
Yıllık %10 ile 10 yıl boyunca 1000 lira. Basit faizde noktalar 1000 liradan 2000 liraya giden bir doğru üzerindedir. Bileşik faizde her nokta bir öncekinin 1.1 katıdır, bu yüzden noktalar yukarı doğru kıvrılır. 10 yıl sonra tutar yaklaşık 2594 lira olur.
:::

Basit faizde 1000 lira her yıl aynı 100 lira kadar büyür. Bileşik faizde ise her yıl aynı yüzde kadar büyür, bu yüzden her yıl daha çok büyür. %10 ile basit faiz 1000 lirayı 10 yılda iki katına çıkarır. Bileşik faizle tutar 7 yıl sonra yaklaşık 1949 lira, 8 yıl sonra yaklaşık 2144 lira olur. Yani sekizinci yılda iki katına çıkar.

::: pitfall pit:sint-compound-add (Oranları toplamayın)
Leo, %10 bileşik faizle 3 yılın %30 getirdiğini söylüyor. Bu, basit faizdir. Değişim çarpanları çarpılır: $1.1 \times 1.1 \times 1.1 = 1.331$, yani bileşik faiz anaparanın %33.1'idir.
:::

::: check chk:sint-compound
1. Yıllık %4 ile 5000 lira için 2 yıl sonraki tutarı bileşik faizle ve basit faizle bulun.
2. 1\. sorudaki farkı tutarları kullanmadan bulmak için @prop:sint-two-years kullanın.
3. Aynı anapara, oran ve süre için bileşik faiz basit faizden hiç az olur mu? Bir gerekçe verin.
:::
