---
title: "Örneklem standart sapması"
source: content/S22-statistics/03-standard-deviation/05-sdv-sample.md
source_hash: "2f7f1bc3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Liste çoğu zaman bir örneklemdir ve biz onun geldiği evrenin standart sapmasını bilmek isteriz. Örneklemin standart sapması doğal tahmindir. Ama bu değer genellikle gereğinden küçük çıkar ve formülde yapılacak küçük bir değişiklik bunu düzeltir.

## İki hesap makinesi tuşu

::: definition def:sdv-sample (Örneklem standart sapması)
$n \geq 2$ olmak üzere $x_1, \ldots, x_n$ örnekleminin **örneklem standart sapması** şudur:
$$ s = \sqrt{\frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})^2} . $$
:::

$\sigma$ ile tek fark, $n$ yerine $n - 1$ ile bölmektir. Birçok hesap makinesinde her biri için ayrı bir tuş vardır. $\sigma$ tuşu çoğu zaman $\sigma_x$ ya da $\sigma_n$ diye işaretlenir. $s$ tuşu çoğu zaman $s_x$ ya da $\sigma_{n-1}$ diye işaretlenir. 1, 2, 3 listesinde sapmaların kareleri toplamı 2'dir. Bu yüzden $\sigma = \sqrt{2/3} \approx 0.816$ ve $s = \sqrt{2/2} = 1$ bulunur. Hangi tuşun hangisi olduğunu öğrenmek için hesap makinenizi bu listeyle deneyin.

::: proposition prop:sdv-s-sigma (İki standart sapma)
$n \geq 2$ değerli bir liste için $s = \sigma \sqrt{\frac{n}{n - 1}}$ olur. Bu yüzden $\sigma = 0$ olmadıkça $s > \sigma$ olur.
:::

::: proof
İkisi de aynı $\sum (x_i - \bar{x})^2$ toplamının, sırasıyla $n - 1$ ve $n$ ile bölünmesinden elde edilen köklerdir. Bu yüzden $s^2 = \frac{n}{n - 1} \sigma^2$ olur. Karekökleri alın. $\sigma > 0$ ise $\sqrt{n/(n - 1)} > 1$ olduğundan $s > \sigma$ çıkar.
:::

Büyük listelerde iki sayı birbirine yakındır. 299 bekleme süresi için $\sqrt{299/298} \approx 1.0017$ olur. Bu yüzden $s \approx 13.89$ dakika ve $\sigma \approx 13.87$ dakikadır. Küçük örneklemlerde fark önemlidir: $n = 4$ için çarpan $\sqrt{4/3} \approx 1.155$'tir.

## Neden $n - 1$ ile bölünür

Bir evrenin ortalaması $\mu$ ve standart sapması $\sigma$ olsun. $n$ değerli bir örneklemin ortalaması da $\bar{x}$ olsun. $\mu$'yü bilseydik sapmaları $\mu$'den ölçerdik. Ama $\bar{x}$ ortalamasını kullanmak zorundayız ve @prop:sdv-min önermesinde $c = \mu$ alınca şu eşitlik elde edilir:
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2 = \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 + (\bar{x} - \mu)^2 . $$ {#eq:sdv-split}
Demek ki $\bar{x} = \mu$ olmadıkça $\bar{x}$ ortalamasından olan sapmalar, $\mu$'den olan sapmalardan küçüktür. Örneklem ortalaması kendi örnekleminin ortasında yer alır ve değerlere evren ortalamasından daha yakındır. $n - 1$ ile bölmek tahmini büyütür ve bunu düzeltir.

Küçük bir evren etkiyi tam olarak gösterir. 1, 2, 3 evrenini alın: $\mu = 2$ ve $\sigma^2 = \frac23$. Yerine koyarak 2 değerli bir örneklem çekin. (1, 1), (1, 2), ..., (3, 3) biçimindeki 9 sıralı örneklemin hepsi eşit olasılıklıdır. @fig:sdv-samples her örneklem için 2 ile bölünerek bulunan ortalama kare sapma $v$ değerini ve 1 ile bölünerek bulunan $s^2$ değerini gösterir.

::: figure fig:sdv-samples {fig=s22-sdv-samples width=1}
1, 2, 3 evreninden alınan 2 büyüklüğündeki 9 örneklem. $v$ değerlerinin 9 tanesinin ortalaması $\frac13$'tür ve gereğinden küçüktür. $s^2$ değerlerinin 9 tanesinin ortalaması $\frac23$'tür, yani evrenin varyansıdır.
:::

::: example ex:sdv-nine (Dokuz örneklem)
(1, 1), (2, 2) ve (3, 3) örneklemleri $v = 0$ verir. (1, 2), (2, 1), (2, 3) ve (3, 2) olmak üzere dört örneklem $v = \frac14$ verir. (1, 3) ve (3, 1) ise $v = 1$ verir. $v$'nin ortalaması $\frac{0 + 4 \cdot \frac14 + 2 \cdot 1}{9} = \frac13$'tür. Her $s^2$ değeri $2v$'dir, bu yüzden $s^2$'nin ortalaması $\frac23 = \sigma^2$ olur.
:::

Değerler yerine koyarak rastgele çekildiğinde aynı sonuç her evren ve her $n$ için geçerlidir: $s^2$'nin uzun vadeli ortalaması $\sigma^2$'dir. İspat S21'deki beklenen değeri kullanır ve Bölüm 8 örneklemlerin yayılımına yeniden döner.

::: pitfall pit:sdv-which (Hangi standart sapma bildirilir)
İlgilendiğiniz grubun tamamı olan bir liste için $\sigma$ kullanın, örneğin tek bir sınıfın notları. Bir evrenin standart sapmasını örneklemden tahmin etmek için $s$ kullanın. $n = 1$ ise $s$ yoktur: tek bir değer yayılım hakkında hiçbir şey söylemez.
:::

::: check chk:sdv-sample
1. 4, 8 örneklemi için $\sigma$ ve $s$ değerlerini bulun.
2. 12, 15, 18, 15 örneklemi için $\sigma$ ve $s$ değerlerini bulun.
3. 100 değerli bir örneklemde $\sigma = 5$ olsun. $s$ değerini iki ondalık basamağa kadar bulun.
:::
