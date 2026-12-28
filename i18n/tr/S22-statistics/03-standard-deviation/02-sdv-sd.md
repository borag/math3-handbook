---
title: "Bir listenin standart sapması"
source: content/S22-statistics/03-standard-deviation/02-sdv-sd.md
source_hash: "4415737d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sapmaların karesel ortalaması, bir listenin değerlerinin ortalamalarından genellikle ne kadar uzakta olduğunu ölçer. Bu, en çok kullanılan yayılım ölçüsüdür, bu yüzden kendine ait bir adı vardır.

## Tanım

::: definition def:sdv-sd (Standart sapma)
$x_1, \ldots, x_n$, ortalaması $\bar{x}$ olan bir liste olsun. Sapmaların karelerinin ortalamasına **liste varyansı**, bu varyansın karekökü olan sayıya da **liste standart sapması** denir:
$$ \sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2} . $$
:::

Demek ki SS, sapmaların karesel ortalamasıdır ve varyans $\sigma^2$'dir. SS, verinin birimini taşır: bekleme süreleri için dakika, ozon için milyarda bir (ppb). Varyansın birimi ise karedir, örneğin dakika kare. Bu yüzden raporlarda SS verilir.

Liste bir evrenin tamamıysa ortalamasını $\bar{x}$ yerine $\mu$ ile yazarız. O zaman $\sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2}$ olur. $\bar{x}$ harfi, $\mu$'yü tahmin eden bir örneklemin ortalaması için saklanır. Kısım 5 örneklemlere geri döner.

::: example ex:sdv-small (İki küçük liste)
1, 2, 3 listesinin ortalaması 2'dir ve sapmaları $-1$, 0 ve 1'dir. Varyans $\frac{1 + 0 + 1}{3} = \frac23$, SS ise $\sqrt{2/3} \approx 0.816$'dır. 1, 2, 4, 7, 11 listesinin SS'si, @ex:sdv-rms örneğine göre $\sqrt{13.2} \approx 3.63$'tür.
:::

Old Faithful'ın 299 bekleme süresi için bir bilgisayar $\sigma \approx 13.9$ dakika verir. Tipik bekleme süresi, 72.3 dakikalık ortalamadan yaklaşık 14 dakika farklıdır. Bazı süreler daha fazla, birçoğu daha az farklıdır. Çoğu listenin çoğu değeri ortalamadan en fazla 2 SS uzaktadır ve Kısım 4 bunun kesin bir biçimini ispatlar.

::: proposition prop:sdv-zero (SS ne zaman 0 olur)
Bir listenin SS'si ancak ve ancak bütün değerleri eşitse 0'dır.
:::

::: proof
Bütün değerler $c$'ye eşitse $\bar{x} = c$ olur, her sapma 0'dır ve böylece $\sigma = 0$'dır. Tersine, $\sigma = 0$ ise $\sum (x_i - \bar{x})^2 = 0$ olur. Negatif olmayan sayıların toplamı ancak her biri 0 olduğunda 0'dır. Yani her $i$ için $x_i = \bar{x}$ olur.
:::

## Bir kestirme yol

Uzun bir liste için sapmalarla uğraşmak yorucudur. Sonraki formül yalnızca değerlerin toplamını ve karelerinin toplamını gerektirir.

::: proposition prop:sdv-shortcut (Varyans için kestirme yol)
Her liste için şu eşitlik geçerlidir:
$$ \sigma^2 = \frac{1}{n} \sum_{i=1}^{n} x_i^2 - \bar{x}^2 . $$
Sözcüklerle: varyans, karelerin ortalaması eksi ortalamanın karesidir.
:::

::: proof
Kareyi açın ve S20'deki toplam kurallarını kullanın:
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 = \frac{1}{n} \sum_{i=1}^{n} x_i^2 - 2\bar{x} \cdot \frac{1}{n} \sum_{i=1}^{n} x_i + \frac{1}{n} \cdot n \bar{x}^2 . $$
Ortadaki terim $-2\bar{x} \cdot \bar{x}$, son terim $\bar{x}^2$'dir. İkisi birlikte $-\bar{x}^2$ verir.
:::

$\sigma^2 \geq 0$ olduğundan önerme, karelerin ortalamasının ortalamanın karesinden küçük olmadığını da gösterir.

::: example ex:sdv-shortcut (Kestirme yolla bekleme süreleri)
299 bekleme süresi için karelerin ortalaması yaklaşık 5421.666, ortalama yaklaşık 72.3144'tür. Böylece $\sigma^2 \approx 5421.666 - 72.3144^2 \approx 192.30$ ve $\sigma \approx 13.87$ dakikadır.
:::

## Sıklık tablosu

Veri çoğu zaman bir tablo olarak gelir: $v_1, \ldots, v_k$ farklı değerleri ve $f_1 + \cdots + f_k = n$ olacak biçimde $f_1, \ldots, f_k$ sıklıkları. O zaman ortalama, Bölüm 2'deki ağırlıklı ortalama $\bar{x} = \frac{1}{n} \sum_{j=1}^{k} f_j v_j$'dir ve SS benzer bir biçim alır.

::: proposition prop:sdv-table (Tablodan SS)
$v_j$ değerleri ve $f_j$ sıklıklarıyla verilen bir liste için şu eşitlik geçerlidir:
$$ \sigma^2 = \frac{1}{n} \sum_{j=1}^{k} f_j (v_j - \bar{x})^2 = \frac{1}{n} \sum_{j=1}^{k} f_j v_j^2 - \bar{x}^2 . $$
:::

::: proof
$\sum_{i=1}^{n} (x_i - \bar{x})^2$ toplamında, $v_j$'ye eşit olan $f_j$ değerin her biri $(v_j - \bar{x})^2$ terimini verir. Bunları toplayınca $f_j (v_j - \bar{x})^2$ elde edilir. Bu, ilk biçimi verir. Aynı biçimde $\sum_{i} x_i^2 = \sum_{j} f_j v_j^2$ olur ve @prop:sdv-shortcut ikinci biçimi verir.
:::

::: example ex:sdv-grouped (Gruplanmış bekleme sürelerinden SS)
@ex:dst-geyser-table örneğinde bekleme süreleri 10 dakikalık gruplarda ve 16, 60, 32, 81, 90, 19, 1 sıklıklarıyla gelir. Her süreyi grubunun ortasına koyun: 45, 55, ..., 105. O zaman $\frac{1}{299} \sum f_j v_j^2 = \frac{1\,637\,475}{299} \approx 5476.505$ ve ortalama yaklaşık 72.6923'tür. Böylece $\sigma^2 \approx 5476.505 - 72.6923^2 \approx 192.33$ ve $\sigma \approx 13.87$ dakikadır. Bu, gerçek SS ile iki ondalık basamağa kadar uyuşur. Başka tablolarda tahmin daha az yakın olabilir, çünkü değerler orta noktalarda durmaz.
:::

::: pitfall pit:sdv-rounding (Kestirme yolda yuvarlama)
Kestirme yol, birbirine çok yakın iki büyük sayıyı çıkarır, bu yüzden bunlardaki küçük hatalar $\sigma^2$'de büyük hatalara dönüşür. Ortalama 72.3'e yuvarlanırsa bekleme süreleri $5421.67 - 72.3^2 = 194.38$ verir ve $\sigma \approx 13.94$ olur. Ortalamanın birçok basamağını tutun ya da sapmaları kullanın.
:::

::: check chk:sdv-sd
1. 2, 4, 4, 4, 5, 5, 7, 9 listesinin ortalamasını ve SS'sini bulun.
2. Kestirme yolu kullanarak 10, 11, 12, 13, 14 listesinin SS'sini bulun.
3. Bir listenin SS'si, sapmaların en büyük mutlak değerinden daha büyük olabilir mi? Açıklayın.
:::
