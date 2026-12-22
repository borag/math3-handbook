---
title: Zayıf büyük sayılar yasası
source: content/P1-probability/10-laws-of-large-numbers/02-lln-weak-law.md
source_hash: "9c538ea3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fabrika pirinç torbalarını dolduruyor. Bir torbanın ağırlığı rastgeledir; ortalaması $\mu$, standart sapması 4 gramdır. Bir müfettiş 100 torbayı tartıyor ve ağırlıklarının ortalamasını hesaplıyor. Bu ortalama $\mu$'den ne kadar uzak olabilir? 100 ağırlığın ortalaması yine rastgeledir. Beklenen değeri $\mu$'dür ve yayılımı tek bir torbanın yayılımından çok daha küçüktür: farklı torbalardaki hatalar kısmen birbirini götürür. Bu kısım bir ortalamanın yayılımını ölçer ve bunun 0'a gittiğini ispatlar.

## Bağımsız kopyaların ortalaması

Bu bölümün büyük kısmı, aynı dağılımlı bağımsız rastgele değişkenlerden (@def:independent-random-variables) oluşan bir $X_1, X_2, \ldots$ dizisi hakkındadır. Böyle $X_i$ değişkenlerine bağımsız ve aynı dağılımlı değişkenler deriz (İngilizce kısaltması i.i.d.). $X_i$'yi, aynı koşullar altında tekrarlanan bir deneyin $i$ numaralı denemesinin sonucu olarak düşünün. Şöyle yazarız:
$$ S_n = X_1 + X_2 + \cdots + X_n , \qquad \overline{X}_n = \frac{S_n}{n} . $$
İlk $n$ sonucun ortalaması olan $\overline{X}_n$'e **örneklem ortalaması** (sample mean) denir. $\mathbb{E}[X_1^2] < \infty$ ise $\mu = \mathbb{E}[X_1]$ ve $\sigma^2 = \operatorname{Var}(X_1)$ olsun. Doğrusallık gereğince (@thm:linearity-expectation) $\mathbb{E}[S_n] = n\mu$ olur. Bağımsız değişkenlerin varyansları toplanır (@thm:variance-of-sum), dolayısıyla $\operatorname{Var}(S_n) = n\sigma^2$ olur. Varyans kuralları (@prop:variance-formula) da şunu verir:
$$ \mathbb{E}[\overline{X}_n] = \mu , \qquad \operatorname{Var}(\overline{X}_n) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
Örneklem ortalamasının standart sapması $\frac{\sigma}{\sqrt n}$'dir. Pirinç torbalarında 100 ağırlığın ortalamasının standart sapması $\frac{4}{10} = 0.4$ gramdır.

## Teorem

::: theorem thm:weak-law (Zayıf büyük sayılar yasası)
$X_1, X_2, \ldots$, $\mathbb{E}[X_1^2] < \infty$ koşulunu sağlayan, ortalaması $\mu$ ve varyansı $\sigma^2$ olan bağımsız ve aynı dağılımlı rastgele değişkenler olsun. O zaman her $\varepsilon > 0$ ve her $n \ge 1$ için
$$ \mathbb{P}\big(|\overline{X}_n - \mu| \ge \varepsilon\big) \le \frac{\sigma^2}{n \varepsilon^2} . $$
Özel olarak $\overline{X}_n \xrightarrow{\mathbb{P}} \mu$ olur.
:::

::: proof
Ortalaması $\mu$ ve varyansı $\frac{\sigma^2}{n}$ olan $\overline{X}_n$ için Chebyshev eşitsizliğini (@thm:chebyshev-inequality) uygulayın. Sınır, $n \to \infty$ iken 0'a gider.
:::

::: lean thm:weak-law
:::

İspat yalnızca iki olguyu kullandı: her $X_i$'nin ortalaması $\mu$'dür ve $\operatorname{Var}(S_n) \le n\sigma^2$ olur. Bu yüzden aynı ispat, $X_i$ değişkenleri yalnızca ikişerli korelasyonsuz olduğunda da işler; ortalamaları aynı, varyansları en çok $\sigma^2$ olmalıdır (@exr:lln-uncorrelated). Aleksandr Khinchin 1929'da, bağımsız ve aynı dağılımlı değişkenler için zayıf yasanın yalnızca sonlu bir ortalama istediğini, varyans gerekmediğini gösterdi [@khinchin1929]. İspat her $X_i$'yi $n$ ile büyüyen bir düzeyde keser ve @exr:lln-truncation alıştırmasındadır.

Bernoulli denemeleri için teorem, 1713 tarihli Bernoulli teoremidir. $i$ numaralı deneme başarılıysa $X_i$ 1, değilse 0 olsun ve $\mathbb{P}(X_i = 1) = p$ olsun. O zaman $\overline{X}_n$ başarı oranıdır, $\mu = p$ ve $\sigma^2 = p(1 - p) \le \frac14$ olur. Böylece
$$ \mathbb{P}\big(|\overline{X}_n - p| \ge \varepsilon\big) \le \frac{p(1-p)}{n\varepsilon^2} \le \frac{1}{4n\varepsilon^2} . $$
Başarı oranı yüksek bir olasılıkla $p$'ye yakındır. @fig:lln-many-paths, hilesiz bir madenî paranın $n$ atışlık 40 koşusunu gösteriyor. Yolların çoğu, sınırın verdiği huninin içinde kalır ve huni $\frac{1}{\sqrt n}$ hızıyla daralır.

::: figure fig:lln-many-paths {fig=p1-many-paths width=1}
Hilesiz bir madenî paranın tura oranının, $n$ 2000'e kadar giden kırk koşusu. Gri eğriler $\frac12 \pm \frac{1}{2\sqrt{0.1\, n}}$ eğrileridir: zayıf yasaya göre her $n$ için oran bunların dışında en çok 0.1 olasılıkla kalır. $n$ büyüdükçe yollar $\frac{1}{\sqrt n}$ hızıyla daha az yayılır.
:::

## Örneklem büyüklükleri

@thm:weak-law sınırı, “kaç denemeye ihtiyacım var?” sorusunu yanıtlar. Bir $\varepsilon$ hatası ve bir $\delta$ riski seçin. $\frac{\sigma^2}{n\varepsilon^2} \le \delta$ ise $\overline{X}_n$, en az $1 - \delta$ olasılıkla $\mu$'ye en çok $\varepsilon$ uzaklıktadır. Yani $n \ge \frac{\sigma^2}{\delta \varepsilon^2}$ deneme yeterlidir.

::: example ex:lln-poll (Çözümlü bir örnek: bir anket)
Bir ankette rastgele seçilen $n$ kişiye bir planı destekleyip desteklemedikleri soruluyor. Toplumdaki destekçilerin oranı $p$ bilinmiyor. Örneklemdeki oranın, en az $\%95$ olasılıkla $p$'den en çok 3 yüzde puan uzakta olması için $n$ ne kadar büyük olmalı?

Her yanıt, başarı olasılığı $p$ olan bir Bernoulli denemesidir. $p$'yi bilmiyoruz ama her $p$ için $p(1-p) \le \frac14$ olur. $\varepsilon = 0.03$ ve $\delta = 0.05$ ile sınır şunu ister:
$$ n \ge \frac{1}{4 \cdot 0.03^2 \cdot 0.05} = 5555.6 , $$
yani 5556 kişi yeterlidir. Gerçek anketler yaklaşık 1000-2000 kişiye sorar. Chebyshev eşitsizliği zayıftır; @sec:lln-exponential-bounds ve Bölüm 11 aynı garanti için daha iyi örneklem büyüklükleri verir.
:::

::: example ex:lln-dice (600 zarın ortalaması)
Hilesiz bir zarın ortalaması $\frac72$, varyansı $\frac{35}{12}$'dir. Zarı 600 kez atın. $\varepsilon = \frac12$ ile zayıf yasa şunu verir:
$$ \mathbb{P}\big(|\overline{X}_{600} - 3.5| \ge 0.5\big) \le \frac{35/12}{600 \cdot 0.25} \approx 0.019 . $$
Yani atışların ortalaması en az $0.98$ olasılıkla $(3, 4)$ aralığındadır.
:::

## Yasanın söylemedikleri

Zayıf yasa bir ortalama ister. Bölüm 4'teki Cauchy dağılımının ortalaması yoktur ve $n$ bağımsız standart Cauchy değişkeninin ortalamasının dağılımı yine standart Cauchy dağılımıdır (@sec:exp-densities). Bu yüzden her $n$ için $\frac12$ olasılıkla $[-1, 1]$ dışında kalır ve hiçbir değerde yerleşmez (@fig:exp-cauchy).

Zayıf yasa ayrıca bağımsızlık, ya da en azından düşük bir korelasyon ister. $X_1$, $\frac12$'şer olasılıkla 0 ya da 1 olsun ve her $n$ için $X_n = X_1$ olsun. Her $X_n$'nin ortalaması $\frac12$'dir ama $\overline{X}_n = X_1$ değeri 0 ya da 1'dir. Aynı sonucun kopyaları yeni bilgi değildir.

::: pitfall pit:lln-no-compensation (Madenî para telafi etmez)
Art arda on turadan sonra yazının “sırası gelmiş” olmaz. Atışlar bağımsızdır, bu yüzden daha önce ne gelmiş olursa olsun sonraki atış $\frac12$ olasılıkla turadır. Büyük sayılar yasası, tura sayısı $S_n$'nin $\frac{n}{2}$'ye geri döndüğünü söylemez. Aslında $S_n - \frac{n}{2}$'nin standart sapması $\frac{\sqrt n}{2}$'dir ve büyür. $\frac{S_n}{n}$ oranı, baştaki fazlalık büyüyen bir $n$'ye bölündüğü için yerleşir; fazlalık düzeltildiği için değil. On fazla tura, bir milyon atıştan sonra oranı $10^{-5}$ kadar değiştirir.
:::

::: check chk:lln-weak-law
1. Torba ağırlıklarının standart sapması 4 gramdır. Müfettiş, ortalama ağırlığın en az 0.99 olasılıkla $\mu$'den en çok 1 gram uzakta olması için, @thm:weak-law ile kaç torba tartmalıdır?
2. Zayıf yasa bağımsız ve aynı dağılımlı Poisson değişkenleri için geçerli midir? Bağımsız ve aynı dağılımlı Cauchy değişkenleri için?
3. Bir rulet çarkında art arda 8 kez kırmızı geldi. Bir oyuncu şöyle diyor: “Büyük sayılar yasasına göre artık siyah daha olası.” Burada ne yanlış?
:::
