---
title: Çözümler
source: content/S22-statistics/08-sampling-distributions/solutions.md
source_hash: "5a481b2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdi-parameter
1. $n = 200$, $X = 6$ ve $\hat{p} = \frac{6}{200} = 0.03$. Parametre, haftanın 50 000 ampulünden çalışmayanların oranıdır.
2. (a) Parametre, çünkü bir sayım bütün evreni ölçer. (b) İstatistik, 30 kişilik bir örneklemden hesaplanır. (c) İstatistik.
3. Her çekilişin olasılığı $\frac25$'tir ve çekilişler bağımsızdır, bu yüzden olasılık $\left(\frac25\right)^3 = \frac{8}{125} = 0.064$'tür.
:::

::: answer chk:sdi-simulation
1. $\hat{p} = 0.76$. @fig:sdi-simulate içinde birçok örneklem 0.44'e yakın değerler verir ve neredeyse hiçbiri 0.76'ya yakın bir değer vermez.
2. `=EĞER(S_SAYI_ÜRET()<1/6;1;0)`.
3. $\hat{p}$, $0$, $\frac12$ ve $1$ değerlerini sırasıyla $\frac14$, $\frac12$ ve $\frac14$ olasılıklarıyla alır.
:::

::: answer chk:sdi-proportion
1. $\sqrt{\frac{0.1 \cdot 0.9}{400}} = \sqrt{0.000225} = 0.015$.
2. Standart hatayı yarıya indirmek için örneklemi dört katına çıkarmak gerekir, yani yaklaşık 2400 kişi.
3. $\operatorname{Var}(X + Y) = 4 + 9 = 13$ ve standart sapma $\sqrt{13} \approx 3.61$'dir. Bu, $2 + 3 = 5$'ten küçüktür: standart sapmalar toplanmaz, varyanslar toplanır.
:::

::: answer chk:sdi-mean
1. Beklenen değer 150 g, standart hata $\frac{20}{\sqrt{16}} = 5$ g'dır.
2. $\frac{20}{\sqrt{n}} = 2$ eşitliğinden $\sqrt{n} = 10$ bulunur, yani $n = 100$.
3. $\mu = 0.5$ ve $\sigma^2 = \frac{4 \cdot 0.25}{4} = 0.25$, yani $\sigma = 0.5$. 2 çekilişin ortalamasının standart hatası $\frac{0.5}{\sqrt2} \approx 0.354$'tür.
:::

::: answer chk:sdi-clt
1. $\operatorname{SE}(\bar{x}) = \frac{12}{6} = 2$, bu yüzden 63'ün $z$ puanı 1.5'tir. Olasılık yaklaşık $1 - 0.933 = 0.067$'dir.
2. $np = 5$ ve bu 10'dan küçüktür. Bu yüzden normal eğri iyi bir yaklaşım değildir.
3. $1.96 \operatorname{SE} \approx 0.031$, bu yüzden $\hat{p}$ yaklaşık 0.469 ile 0.531 arasında yer alır.
:::

## Alıştırmalar

::: solution exr:sdi-name
(a) Parametre, bütün öğrencilerle ilgilidir. (b) İstatistik, bir örneklemden gelir. (c) İstatistik, yumurtalardan alınan bir örneklemden gelir.
:::

::: solution exr:sdi-phat
Evren, anketin yapıldığı ülkenin ya da bölgenin bütün yetişkinleridir. Parametre, bunlardan geçen ay kitap okuyanların oranıdır. İstatistik $\hat{p} = \frac{840}{1500} = 0.56$'dır.
:::

::: solution exr:sdi-se-calc
(a) $\sqrt{\frac{0.21}{100}} \approx 0.046$. (b) $\sqrt{\frac{0.21}{400}} \approx 0.023$. Örneklem dört kat büyüktür ve standart hata yarı kadar küçüktür.
:::

::: solution exr:sdi-se-mean
(a) $\frac{15}{5} = 3$. (b) $\frac{15}{10} = 1.5$.
:::

::: solution exr:sdi-four
Hatayı yarıya indirmek için örneklemi dört katına çıkarmak gerekir: yaklaşık 200. Hatayı dörtte bire indirmek için örneklemi on altı katına çıkarmak gerekir: yaklaşık 800.
:::

::: solution exr:sdi-var-sum
@thm:sdi-variance-sum gereğince varyans $1 + 4 + 4 = 9$'dur ve standart sapma 3'tür.
:::

::: solution exr:sdi-exact-small
$\hat{p}$, $0, 0.25, 0.5, 0.75, 1$ değerlerini sırasıyla $0.4096, 0.4096, 0.1536, 0.0256, 0.0016$ olasılıklarıyla alır. Bu durumda $E(\hat{p}) = 0.25 \cdot 0.4096 + 0.5 \cdot 0.1536 + 0.75 \cdot 0.0256 + 1 \cdot 0.0016 = 0.1024 + 0.0768 + 0.0192 + 0.0016 = 0.2$.
:::

::: solution exr:sdi-four-rolls
Beklenen değer 3.5, standart hata $\frac{1.708}{\sqrt4} \approx 0.854$'tür. Bu değer, @fig:sdi-dice içindeki 2 atış için 1.21 ve 5 atış için 0.76 standart sapmalarının arasında yer alır.
:::

::: solution exr:sdi-poll-normal
$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.25}{400}} = 0.025$, bu yüzden 0.55'in $z$ puanı 2'dir. Olasılık yaklaşık $1 - 0.977 = 0.023$'tür.
:::

::: solution exr:sdi-bags
Standart hata $\frac{6}{\sqrt9} = 2$ g'dır. 497 değerinin $z$ puanı $-1.5$'tir, bu yüzden olasılık yaklaşık $\Phi(-1.5) = 1 - 0.933 = 0.067$'dir.
:::

::: solution exr:sdi-rule
(a) $np = 6 < 10$, bu yüzden hayır. (b) $np = 20$ ve $n(1 - p) = 180$, bu yüzden evet. (c) $np = 5 < 10$, bu yüzden hayır, $n$ büyük olsa da.
:::

::: solution exr:sdi-total
Toplam kütle $X_1 + \cdots + X_{25}$ toplamıdır. Beklenen değeri $25 \cdot 150 = 3750$ g'dır. @thm:sdi-variance-sum gereğince varyansı $25 \cdot 20^2 = 10\,000$'dir, bu yüzden standart sapması 100 g'dır.
:::

::: solution exr:sdi-town-country
İki standart hata aynıdır, yaklaşık $\sqrt{\frac{0.25}{1000}} \approx 0.016$. @thm:sdi-proportion formülünde yalnızca $p$ ve $n$ vardır, evrenin büyüklüğü yoktur. Kasaba anketi daha küçük bir evrenden çekilir, bu yüzden yerine koymadan çekildiğinde hatası biraz daha küçüktür, ama Kısım 4'te olduğu gibi fark küçüktür.
:::

::: solution exr:sdi-margin
$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.25}{2500}} = \frac{0.5}{50} = 0.01$. @prop:sdi-95 gereğince $\hat{p}$ ile 0.5 arasındaki fark en çok $1.96 \cdot 0.01 \approx 0.02$ olur, yani yaklaşık 0.48 ile 0.52 arasındadır. 1000 kişilik anketin hata payı 0.031'dir; örneklem 2.5 katına çıkınca hata payı bunun yaklaşık $\frac{1}{1.58}$'ine iner.
:::

::: hint exr:sdi-product-fail
$XY = X^3 = X$, bu yüzden $E(XY) = 0 = E(X)$ ve $E(X)E(Y) = 0$. Ama $P(X = 0 \text{ ve } Y = 1) = 0$ iken $P(X = 0)P(Y = 1) = \frac13 \cdot \frac23 = \frac29$'dur. Yani lemmanın karşıtı yanlıştır.
:::

::: hint exr:sdi-difference
$-Y$ değişkeni $X$'ten bağımsızdır, çünkü ancak ve ancak $Y = b$ ise $-Y = -b$ olur. @thm:sdi-variance-sum teoremini $X$ ve $-Y$ için uygulayın ve $\operatorname{Var}(-Y) = (-1)^2\operatorname{Var}(Y)$ eşitliğini kullanın.
:::

::: hint exr:sdi-max-pq
$\frac14 - p(1 - p) = \left(p - \frac12\right)^2$ olduğunu gösterin. Bir kare en az 0'dır ve yalnızca $p = \frac12$ olduğunda 0'dır.
:::

::: hint exr:sdi-sample-size
@exr:sdi-max-pq alıştırması gereğince $\frac{1}{2\sqrt{n}} \le 0.01$ olması yeterlidir, yani $\sqrt{n} \ge 50$. $p = \frac12$ için de bu gerekir, bu yüzden cevap $n = 2500$'dür.
:::

::: hint exr:sdi-two-groups
İki örneklem bağımsızdır, bu yüzden $\hat{p}_1$ ve $-\hat{p}_2$ bağımsızdır. @exr:sdi-difference alıştırmasını ve @thm:sdi-proportion teoremini kullanın. Değer $\sqrt{0.000625 + 0.0004} \approx 0.032$'dir.
:::

::: hint exr:sdi-sim-check
1000 simüle değerin standart sapması da bir istatistiktir: bir simülasyondan ötekine değişir. Simüle örneklem sayısı arttıkça histogram örnekleme dağılımına yaklaşır ve değerlerin standart sapması 0.098'e yaklaşır.
:::
