---
title: Çözümler
source: content/S22-statistics/05-z-scores/solutions.md
source_hash: "1897c93e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zsc-scores
(a) $\frac{58 - 52}{4} = 1.5$ ve $\frac{47 - 52}{4} = -1.25$. (b) $52 - 2.5 \times 4 = 42$ kg.
:::

::: answer chk:zsc-change
(a) Değişim $y = 100x$ biçimindedir, bu yüzden @prop:zsc-change gereğince ortalama 250 cm ve standart sapma 40 cm olur. (b) 100 çarpanı pozitiftir, bu yüzden z puanı 1.2 olarak kalır.
:::

::: answer chk:zsc-percents
(a) $z = \frac{52 - 60}{5} = -1.6$ ve $\Phi(-1.6) = 1 - 0.9452 = 0.0548$, yani yaklaşık %5.5. (b) z puanları $-0.4$ ve 1.6'dır. Alan $0.9452 - (1 - 0.6554) = 0.6006$ olur, yani yaklaşık %60.
:::

::: answer chk:zsc-percentiles
(a) 95. yüzdelik $500 + 1.645 \times 100 = 664.5$'tir. @prop:zsc-normal-percentile önermesinin 2. maddesi gereğince 5. yüzdelik $500 - 164.5 = 335.5$'tir. (b) Çeyrekler $500 \pm 0.674 \times 100$, yani 432.6 ve 567.4'tür. Çeyrekler açıklığı $1.349 \times 100 = 134.9$'dur.
:::

::: answer chk:zsc-checking
(a) $\Phi(z_1) = \frac{0.5}{8} = 0.0625$. Tablo $\Phi(1.5) = 0.9332$ ve $\Phi(1.6) = 0.9452$ değerlerini verir, $1 - 0.0625 = 0.9375$ ise bu ikisinin arasındadır. Böylece $z_1 \approx -1.53$ ve $z_8 \approx 1.53$ olur. (b) S13'teki kurala göre $Q_1 = 2$, ortanca 3 ve $Q_3 = 6.5$'tir. Normal değerler $5 - 0.674 \times 4.74 = 1.8$, 5 ve $5 + 0.674 \times 4.74 = 8.2$'dir. Ortanca, ortalamanın 2 altındadır ve kutunun iki yarısının uzunlukları 1 ve 3.5'tir. Listenin sağ kuyruğu uzundur ve normale yakın değildir.
:::

## Alıştırmalar

::: solution exr:zsc-compute
(a) $\frac{50 - 40}{5} = 2$, $\frac{32.5 - 40}{5} = -1.5$ ve 40'ın z puanı 0'dır. (b) $40 - 1.2 \times 5 = 34$ ve $40 + 2.4 \times 5 = 52$.
:::

::: solution exr:zsc-five
Ortalama $\frac{40}{5} = 8$'dir. Sapmaların kareleri 16, 4, 0, 4, 16'dır ve toplamları 40'tır, bu yüzden $\sigma = \sqrt{8} \approx 2.83$ olur. z puanları yaklaşık $-1.41$, $-0.71$, 0, 0.71, 1.41'dir. Bunlar $\pm z$ çiftleri hâlinde gelir, bu yüzden toplamları 0'dır.
:::

::: solution exr:zsc-iq-style
(a) $z = -1$: $\Phi(-1) = 1 - 0.8413 = 0.1587$, yani yaklaşık %15.9. (b) $z = 2$: $1 - 0.9772 = 0.0228$, yani yaklaşık %2.3. (c) $z = \pm 1$: $2 \times 0.8413 - 1 = 0.6826$, yani yaklaşık %68.3.
:::

::: solution exr:zsc-rank
Sıra $\frac{18}{25} = \%72$'dir, bu yüzden Minh 72. yüzdeliktedir. Bu, Minh'in puanları hakkında bir şey söylemez. Sınıfın %72'sinin daha az puan aldığını söyler.
:::

::: solution exr:zsc-backwards
(a) $\Phi(0.8) = 0.7881$ ve $\Phi(0.9) = 0.8159$. 0.80 değeri yolun $\frac{0.0119}{0.0278} = 0.43$ kadarındadır, bu yüzden $z \approx 0.84$. (b) 0.95, $\Phi(1.6) = 0.9452$ ile $\Phi(1.7) = 0.9554$ arasında, yolun $\frac{0.0048}{0.0102} = 0.47$ kadarındadır, bu yüzden $z \approx 1.65$. @sec:nor-areas kısmındaki ek değer 1.645 verir. (c) @prop:zsc-normal-percentile önermesinin 2. maddesi gereğince $z_{10} = -z_{90} \approx -1.28$.
:::

::: solution exr:zsc-inches
(a) Değişim $y = \frac{x}{2.54}$ biçimindedir, bu yüzden ortalama $\frac{165}{2.54} = 64.96$ inç ve standart sapma $\frac{8}{2.54} = 3.15$ inçtir. (b) Santimetre cinsinden $\frac{181 - 165}{8} = 2$. İnç cinsinden $\frac{71.26 - 64.96}{3.15} = 2$. Çarpan pozitiftir, bu yüzden @prop:zsc-change aynı z puanını verir.
:::

::: solution exr:zsc-saved
(a) Değişim $y = -x + 30$ biçimindedir. Ortalama $-20 + 30 = 10$ dakika ve standart sapma $|-1| \times 4 = 4$ dakikadır. (b) Gereken sürenin z puanı $\frac{26 - 20}{4} = 1.5$'tir. Kazanılan süre 4 dakikadır ve z puanı $\frac{4 - 10}{4} = -1.5$'tir.
:::

::: solution exr:zsc-sprint
Koşunun z puanı $z = \frac{12.1 - 12.9}{0.4} = -2$'dir, yani ortalamadan iki standart sapma daha hızlıdır. Atlayışın z puanı $z = \frac{5.9 - 5.2}{0.35} = 2$'dir, yani iki standart sapma daha uzaktır. Diğerleriyle karşılaştırıldığında iki sonuç eşit derecede iyidir.
:::

::: solution exr:zsc-eggs
(a) $z = \frac{63 - 60}{5} = 0.6$ ve $1 - \Phi(0.6) = 1 - 0.7257 = 0.2743$, yani yaklaşık %27. (b) $60 + 2.326 \times 5 = 71.6$ g.
:::

::: solution exr:zsc-cutoff
Sınır 95. yüzdeliktir: $500 + 1.645 \times 100 = 664.5$. Puanlar tam sayı olduğundan bir adayın 665 ya da daha fazla alması gerekir.
:::

::: solution exr:zsc-squares
z puanlarının ortalaması 0'dır, bu yüzden standart sapmaları $\frac{1}{n} \sum z_i^2$ ifadesinin kareköküdür. @prop:zsc-mean-sd gereğince bu standart sapma 1'dir. Demek ki $\frac{1}{n} \sum z_i^2 = 1$ ve $\sum z_i^2 = n$ olur.
:::

::: solution exr:zsc-list-percentiles
(a) $c$'ye eşit ya da ondan küçük en az 9 değer ve $c$'ye eşit ya da ondan büyük en az 3 değer gerekir. Dokuzuncu değer 35, onuncu değer 37'dir. Bu yüzden 35 ile 37 arasındaki her $c$ (35 ve 37 dâhil) bir 75. yüzdeliktir ve 36 bunlardan biridir. (b) Yedi değer 33'ten küçüktür, bu yüzden sıra $\frac{7}{12} \approx \%58$'dir.
:::

::: solution exr:zsc-rank-check
(a) 18 puan 75'ten küçüktür, bu yüzden sırası 90'dır. 50'den yalnızca 41 küçüktür, bu yüzden sırası 5'tir. (b) z puanları 1.5 ve $-1$'dir. Tahminler $100\,\Phi(1.5) = 93.3$ ve $100\,\Phi(-1) = 15.9$'dur. (c) 50 için tahmin daha kötüdür. 50, 50 ve 51 puanları birbirine yakındır, bu yüzden yüzdelik sıra, 50'de 5 iken 52'de 20'ye sıçrar. 20 değerlik bir listede her değer yüzdelik sırayı 5 artırır, eşit değerler ise yüzdelik sıranın sıçramasına yol açar.
:::

::: solution exr:zsc-quartile-test
Normal değerler $50 - 0.674 \times 12 = 41.9$, 50 ve $50 + 0.674 \times 12 = 58.1$'dir. Listede 42, 50 ve 58 vardır. Çiftler arasındaki fark en çok 0.1'dir ve kutu ortancaya göre simetriktir. Bu teste göre liste normale yakındır.
:::

::: solution exr:zsc-iqr
Normal bir liste için çeyrekler açıklığı @prop:zsc-normal-box gereğince $1.349\sigma$'dır. Böylece $\sigma \approx \frac{27}{1.349} \approx 20$ olur.
:::

::: solution exr:zsc-plot-points
Alanlar $\frac{0.5}{10} = 0.05$, $\frac{4.5}{10} = 0.45$ ve $\frac{9.5}{10} = 0.95$'tir. Böylece $z_{10} = 1.645$ ve $z_1 = -1.645$ olur. $z_5$ için 0.55 alanı, $\Phi(0.1) = 0.5398$ ile $\Phi(0.2) = 0.5793$ arasında, yaklaşık 0.13 noktasındadır. Böylece $z_5 \approx -0.13$ olur.
:::

::: hint exr:zsc-samuelson
$i$'yi sabitleyin. @prop:zsc-mean-sd ve @exr:zsc-squares gereğince diğer $n - 1$ z puanının toplamı $-z_i$, kareleri toplamı $n - z_i^2$'dir. Ortalaması $\bar{a}$ olan herhangi $m$ sayı $a_j$ için $\sum (a_j - \bar{a})^2 \ge 0$ eşitsizliği $\left(\sum a_j\right)^2 \le m \sum a_j^2$ sonucunu verir. Bunu $m = n - 1$ ile kullanın.
:::

::: hint exr:zsc-far-out
Dış sınırlar $Q_3 + 3 \cdot \text{çeyrekler açıklığı}$ ve $Q_1 - 3 \cdot \text{çeyrekler açıklığı}$'dir. @prop:zsc-normal-box ispatını izleyin. $\mu \pm 4.72\sigma$ bulmalısınız ve milyonda yaklaşık 2 değer dışarıda kalır.
:::

::: hint exr:zsc-uniform-plot
Değerler her adımda 1 artar. Ortadaki ve uçlardaki komşu $z_i$ değerleri arasındaki adımları karşılaştırın. $z_i$ değerleri ortada birbirine yakın, uçlarda birbirinden uzaktır. Bu, grafiğin eğimini nasıl etkiler?
:::

::: hint exr:zsc-probable-error
(a) @prop:nor-rules önermesinin 4. maddesini $\Phi(0.6745) = 0.75$ ile kullanın. (b) Sekizlikler 12.5., 25., 50., 75. ve 87.5. yüzdeliklerdir. Bir bilgisayar $z_{87.5} = 1.150$ verir. (c) $2 \times 0.6745$ ile $2 \times 1.150$ değerlerini karşılaştırın.
:::
