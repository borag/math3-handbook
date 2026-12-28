---
title: "Normal eğriden yüzdeler"
source: content/S22-statistics/05-z-scores/03-zsc-percents.md
source_hash: "685f963a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pek çok liste normale yakındır: yoğunluk ölçeğindeki histogramı, listenin ortalaması ve standart sapmasıyla çizilen bir normal eğriyi izler. Böyle bir liste için bir değerin z puanı ve $\Phi$ tablosu, listenin o değerin altında kalan yüzdesini verir. Liste hakkında başka hiçbir bilgiye ihtiyacımız yoktur.

## z puanlarıyla alanlar

::: proposition prop:zsc-areas (z puanlarıyla normal eğrinin altındaki alanlar)
Ortalaması $\mu$ ve standart sapması $\sigma$ olan normal eğrinin altında, $x < x'$ olsun ve z puanları $z = \frac{x - \mu}{\sigma}$ ile $z' = \frac{x' - \mu}{\sigma}$ olsun. O zaman:

1. $x$'in solundaki alan $\Phi(z)$'dir;
2. $x$'in sağındaki alan $1 - \Phi(z)$'dir;
3. $x$ ile $x'$ arasındaki alan $\Phi(z') - \Phi(z)$'dir.
:::

::: proof
Birinci madde, @thm:nor-any teoreminin 3. maddesidir. Eğrinin altındaki toplam alan 1'dir; bu da yine @thm:nor-any teoreminin 3. maddesinden gelir. $x$ noktasındaki düşey doğru bölgeyi $x$'in solundaki ve sağındaki parçalara ayırır, bu yüzden sağdaki alan $1 - \Phi(z)$'dir. 3. madde için, $x'$ noktasının solundaki bölge, $x$'in solundaki bölgeden ve $x$ ile $x'$ arasındaki bölgeden oluşur. Bu yüzden aralarındaki alan $\Phi(z') - \Phi(z)$'dir.
:::

Normale yakın bir liste için alanlar, listenin oranlarına yakındır. Bu yüzden listenin $x$ değerinin altında kalan yüzdesi, listenin ortalaması ve standart sapmasıyla yaklaşık $100\,\Phi(z)$'dir. Dört adımda çalışın.

1. Eğriyi kabaca çizin, değerleri işaretleyin ve sorunun istediği bölgeyi boyayın.
2. Değerleri z puanlarına çevirin.
3. $\Phi$ değerini @sec:nor-areas kısmındaki tablodan okuyun ve negatif $z$ için $\Phi(-z) = 1 - \Phi(z)$ eşitliğini kullanın (@prop:nor-rules).
4. Alanı yüzdeye çevirin ve sonucu kabaca çiziminizle kontrol edin.

::: example ex:zsc-heights (Kadınların boyları)
Bir kasabadaki yetişkin kadınların boyları, ortalaması 158 cm ve standart sapması 6 cm olan bir normal eğriyi izliyor. Bu sayılar gerçek değildir, örnek için seçilmiştir. Kadınların yüzde kaçı (a) 149 cm'den kısadır, (b) 152 ile 167 cm arasındadır, (c) 170 cm'den uzundur?

(a) 149'un z puanı $\frac{149 - 158}{6} = -1.5$'tir. Soldaki alan $\Phi(-1.5) = 1 - \Phi(1.5) = 1 - 0.9332 = 0.0668$'dir. Kadınların yaklaşık %6.7'si 149 cm'den kısadır.

(b) z puanları $\frac{152 - 158}{6} = -1$ ve $\frac{167 - 158}{6} = 1.5$'tir. Aralarındaki alan $\Phi(1.5) - \Phi(-1) = 0.9332 - 0.1587 = 0.7745$'tir (@fig:zsc-percents). Kadınların yaklaşık %77'si 152 ile 167 cm arasındadır.

(c) 170'in z puanı 2'dir. Sağdaki alan $1 - \Phi(2) = 1 - 0.9772 = 0.0228$'dir, yani yaklaşık %2.3.
:::

::: figure fig:zsc-percents {fig=s22-zsc-percents width=0.9}
@ex:zsc-heights örneğindeki boylar. 152 ile 167 cm arasındaki boyalı alan 0.7745'tir. Her boyun altında z puanı yazılıdır.
:::

@sec:nor-areas kısmındaki tablo $\Phi$ değerini 0.1'lik adımlarla verir. İki adım arasında kalan bir z puanı için tablonun iki değeri arasında yolun bir kısmı kadar ilerleyin. Örneğin 162 cm boyunun z puanı $\frac{4}{6} = 0.667$'dir. Bu, 0.6'dan 0.7'ye giden yolun üçte ikisidir. Böylece $\Phi(0.667)$ yaklaşık $0.7257 + \frac23 \cdot (0.7580 - 0.7257) = 0.7472$'dir. Bir bilgisayar 0.7475 verir. Çoğu soru için yüzdenin iki basamağı yeterlidir ve tablonun en yakın adımı yeterince iyidir.

::: remark rem:zsc-model (Bir model, veri değil)
@ex:zsc-heights örneğindeki cevaplar normal eğrinin yüzdeleridir. Listenin yüzdeleri olmaları, ancak listenin eğriyi izlediği ölçüdedir. Boylarda uyum genellikle ortada iyidir, yalnızca birkaç kişinin bulunduğu uzak kuyruklarda daha kötüdür.
:::

::: pitfall pit:zsc-not-normal (Uymayan bir eğri)
@ex:nor-waits örneğindeki bekleme sürelerinin ortalaması 10 dakika, standart sapması 8.15 dakikadır. Bu sayılarla çizilen normal eğri, 0 dakikanın altına $\Phi\left(\frac{0 - 10}{8.15}\right) = 0.11$ alan koyar. Hiçbir bekleme süresi negatif olmaz, bu yüzden bu yüzde yanlıştır. Bir liste için $\Phi$ kullanmadan önce listenin normale yakın olup olmadığını sorun. @sec:zsc-checking iki test verir.
:::

::: example ex:zsc-two-sided (Ortalamadan uzakta)
@ex:zsc-heights örneğindeki boylar için kadınların yüzde kaçı ortalamadan 9 cm'den fazla ayrılır?

149 ve 167 cm boyları ortalamadan 9 cm uzaktadır ve z puanları $-1.5$ ile 1.5'tir. @prop:nor-rules gereğince aralarındaki alan $2\Phi(1.5) - 1 = 0.8664$'tür. Bu yüzden dışarıda kalan alan $1 - 0.8664 = 0.1336$'dır, yaklaşık %13. Eğrinin simetrisi nedeniyle her kuyrukta bunun yarısı, yani %6.7 vardır. Bu, @ex:zsc-heights örneğinin (a) maddesindeki sonuçla aynıdır.
:::

::: check chk:zsc-percents
Bir çiftliğin yumurtalarının kütleleri, ortalaması 60 g ve standart sapması 5 g olan bir normal eğriyi izliyor (örnek veri). Yumurtaların yüzde kaçı (a) 52 g'dan hafiftir, (b) 58 ile 68 g arasındadır?
:::
