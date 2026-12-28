---
title: Çözümler
source: content/S22-statistics/03-standard-deviation/solutions.md
source_hash: "1943d5eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdv-rms
1. Kareler 9, 16, 25 ve 0'dır, ortalama 12.5'tir. Karesel ortalama $\sqrt{12.5} \approx 3.54$'tür. Mutlak değerlerin ortalaması $\frac{12}{4} = 3$'tür.
2. Her kare 49'dur, bu yüzden karesel ortalama 7'dir.
3. Karelerin ortalaması 0'dır, bu yüzden her kare 0'dır ve listedeki her sayı 0'dır.
:::

::: answer chk:sdv-sd
1. Ortalama $\frac{40}{8} = 5$'tir. Sapmaların kareleri 9, 1, 1, 1, 0, 0, 4 ve 16'dır, ortalamaları $\frac{32}{8} = 4$'tür. Yani $\sigma = 2$'dir.
2. Karelerin ortalaması $\frac{730}{5} = 146$, ortalama 12'dir. Bu yüzden $\sigma^2 = 146 - 144 = 2$ ve $\sigma = \sqrt2 \approx 1.41$'dir.
3. Hayır. Varyans, sapmaların karelerinin ortalamasıdır ve bir ortalama, sayılarının en büyüğünden fazla olamaz. Yani $\sigma^2$, en büyük sapma karesinden fazla değildir.
:::

::: answer chk:sdv-change
1. Ortalama 66'dır ve standart sapma 8 olarak kalır.
2. Bir santimetre 10 mm'dir, bu yüzden standart sapma 42 mm'dir.
3. Ortalama 5'tir, bu yüzden değer $\frac{26}{3} + (5 - 4)^2 = \frac{29}{3}$'tür. Doğrudan: $\frac{4 + 0 + 25}{3} = \frac{29}{3}$.
:::

::: answer chk:sdv-chebyshev
1. 30 ve 70 uçları ortalamadan 2 standart sapma uzaktadır. Listenin en çok %25'i 2 ya da daha fazla standart sapma uzaktadır, bu yüzden en az %75'i 30 ile 70 arasında kalır (uçlar hariç).
2. Liste: $-3$, 3 ve 16 tane sıfır. Ortalaması 0'dır, varyansı $\frac{18}{18} = 1$'dir ve listenin $\frac{2}{18} = \frac19$ kadarı ortalamadan 3 standart sapma uzaktadır.
3. Hayır. @thm:sdv-chebyshev gereğince $k = 2$ için en çok %25 olabilir.
:::

::: answer chk:sdv-sample
1. Ortalama 6'dır ve sapmaların kareleri toplamı 8'dir. Yani $\sigma = \sqrt{4} = 2$ ve $s = \sqrt{8} \approx 2.83$'tür.
2. Ortalama 15'tir ve sapmaların kareleri toplamı 18'dir. Yani $\sigma = \sqrt{4.5} \approx 2.12$ ve $s = \sqrt6 \approx 2.45$'tir.
3. @prop:sdv-s-sigma gereğince $s = 5 \sqrt{100/99} \approx 5.03$'tür.
:::

## Alıştırmalar

::: solution exr:sdv-rms-list
İki listenin de karesel ortalaması 2'dir: $\sqrt{16/4} = 2$. Mutlak değerlerin ortalamaları 2 ve 1'dir. Birinci listenin mutlak değerlerinin ortalaması daha büyüktür. İkinci listede bir büyük sayı vardır ve kareler ona daha çok ağırlık verir.
:::

::: solution exr:sdv-small
(a) Ortalama 5'tir ve $\sigma = 0$'dır. (b) Ortalama 8'dir, sapmaların kareleri 16, 4, 0, 4 ve 16'dır ve $\sigma = \sqrt8 \approx 2.83$'tür. (c) Ortalama 5'tir ve $\sigma = 5$'tir.
:::

::: solution exr:sdv-guess
Yaklaşık 2 yıl. Yaşlar yaklaşık 5 yıla yayılıyor, bu yüzden ortalamadan tipik uzaklık birkaç yıldır ve 0.2 yıl çok küçüktür. @exr:sdv-range gereğince standart sapma açıklığın yarısını, yani 2.5 yılı geçemez, bu yüzden 20 yıl imkânsızdır.
:::

::: solution exr:sdv-bonus
(a) Ortalama 65, standart sapma 11'dir. (b) Ortalama 87, standart sapma $1.5 \cdot 11 = 16.5$'tir. (c) Ortalama 42, standart sapma $|-1| \cdot 11 = 11$'dir.
:::

::: solution exr:sdv-cheb-read
En çok $\frac19 \approx \%11.1$ kadarı 3 ya da daha fazla standart sapma uzaktadır. $k = 1.5$ için en çok $\frac{1}{2.25} \approx \%44.4$ kadarı 1.5 ya da daha fazla standart sapma uzaktadır, bu yüzden en az %55.6'sı 1.5 standart sapmadan daha az uzaktadır.
:::

::: solution exr:sdv-buttons
Ortalama 4'tür ve sapmaların kareleri toplamı 8'dir. Yani $\sigma = \sqrt{8/3} \approx 1.63$ ve $s = \sqrt{8/2} = 2$'dir. $s$ tuşu daha büyük sayıyı verir.
:::

::: solution exr:sdv-table
Ortalama $\frac{0 + 8 + 10 + 6}{20} = 1.2$'dir. Karelerin ortalaması $\frac{0 + 8 + 20 + 18}{20} = 2.3$'tür. Yani $\sigma^2 = 2.3 - 1.44 = 0.86$ ve $\sigma \approx 0.93$ çocuktur.
:::

::: solution exr:sdv-add-mean
Toplam $270 + 30 = 300$ olur, bu yüzden ortalama 30 olarak kalır. Sapmaların kareleri toplamı $9 \cdot 16 = 144$ olarak kalır, çünkü yeni değerin sapması 0'dır. Yani $\sigma^2 = \frac{144}{10} = 14.4$ ve $\sigma \approx 3.79$'dur.
:::

::: solution exr:sdv-cheb-count
(a) Uçlar ortalamadan 2 standart sapma uzaktadır. En çok $\frac14 \cdot 200 = 50$ değer dışarıda kalır.

(b) 15 uzaklığı 1.5 standart sapmadır. En çok $\frac{200}{2.25} \approx 88.9$ değer, yani en çok 88 değer.
:::

::: solution exr:sdv-q-min
Doğrudan: $\frac{9 + 25 + 100}{3} = \frac{134}{3}$, $\frac{4 + 0 + 25}{3} = \frac{29}{3}$ ve $\frac{9 + 1 + 16}{3} = \frac{26}{3}$. Ortalama 6'dır ve $\sigma^2 = \frac{26}{3}$'tür. @prop:sdv-min gereğince değerler $\frac{26}{3} + 36 = \frac{134}{3}$, $\frac{26}{3} + 1 = \frac{29}{3}$ ve $\frac{26}{3} + 0$'dır.
:::

::: solution exr:sdv-sample-est
Ortalama $\frac{785}{5} = 157$ g'dır. Sapmalar $-5$, 3, $-10$, 14 ve $-2$'dir ve kareleri toplamı 334'tür. Yani $s = \sqrt{334/4} \approx 9.14$ g ve $\sigma = \sqrt{334/5} \approx 8.17$ g'dır. Örneklem standart sapması $s$, hasadın standart sapmasını tahmin eder.
:::

::: solution exr:sdv-ozone-k
Ortalamanın $\frac{168 - 42.13}{32.85} \approx 3.83$ standart sapma üstündedir. @thm:sdv-chebyshev gereğince ölçümlerin en çok $\frac{1}{3.83^2} \approx 0.068$ kadarı bu kadar uzaktadır, yani en çok $0.068 \cdot 116 \approx 7.9$, bu yüzden en çok 7 ölçüm. Gerçekte yalnızca 168 ölçümünün kendisi böyledir.
:::

::: hint exr:sdv-two-groups
Her sınıf için @prop:sdv-min kullanın; $c$, 20 notun hepsinin ortalaması olsun.
:::

::: solution exr:sdv-two-groups
20 notun ortalaması 65'tir (@prop:dst-groups). Her sınıf için @prop:sdv-min, $\frac{1}{10} \sum (x_i - 65)^2 = 25 + 5^2 = 50$ verir. Yani her sınıfın toplamı 500'dür, 20 notun toplamı 1000'dir ve $\sigma^2 = \frac{1000}{20} = 50$'dir. Standart sapma $\sqrt{50} \approx 7.07$'dir ve iki ortalama farklı olduğu için 5'ten büyüktür.
:::

::: hint exr:sdv-range
@prop:sdv-min kullanın; $c$, orta nokta $\frac{a + b}{2}$ olsun.
:::

::: solution exr:sdv-range
$c = \frac{a + b}{2}$ olsun. Her değer $a$ ile $b$ arasındadır, bu yüzden $|x_i - c| \leq \frac{b - a}{2}$'dir. @prop:sdv-min gereğince $\sigma^2 \leq \frac1n \sum (x_i - c)^2 \leq \left(\frac{b - a}{2}\right)^2$'dir. Karekökleri alın. $a$, $b$ listesi için ortalama $c$'dir ve $\sigma = \frac{b - a}{2}$'dir.
:::

::: hint exr:sdv-sharp
Kısım 4'teki $-2$, 0, 0, 0, 0, 0, 0, 2 listesini genelleyin.
:::

::: solution exr:sdv-sharp
$n = 2k^2 \geq 2$ olsun. $-k$ ve $k$ değerlerini birer kez, $n - 2$ tane de sıfır alın. Ortalama 0'dır ve $\sigma^2 = \frac{k^2 + k^2}{2k^2} = 1$'dir. Ortalamadan en az $k\sigma = k$ uzakta olan değerler $-k$ ve $k$'dir. Bunların oranı $\frac{2}{2k^2} = \frac{1}{k^2}$'dir.
:::

::: hint exr:sdv-largest
Her değerin ortalamadan $\sigma$'dan az uzakta olduğunu varsayın ve sapmaların karelerinin ortalamasını hesaplayın.
:::

::: solution exr:sdv-largest
$\sigma = 0$ ise her değer için $|x_i - \bar{x}| \geq 0 = \sigma$'dır. $\sigma > 0$ olsun ve her $i$ için $(x_i - \bar{x})^2 < \sigma^2$ olduğunu varsayın. O zaman bu karelerin ortalaması $\sigma^2$'den azdır. Ama bu ortalama tanım gereği $\sigma^2$'dir, bu bir çelişkidir.
:::

::: hint exr:sdv-bienayme
@thm:sdv-chebyshev ispatında $k\sigma$ yerine $t$ yazın.
:::

::: solution exr:sdv-bienayme
(a) $m$ değer için $|x_i - \bar{x}| \geq t$ olsun. O zaman $n\sigma^2 = \sum (x_i - \bar{x})^2 \geq m t^2$'dir, yani $\frac{m}{n} \leq \frac{\sigma^2}{t^2}$'dir.

(b) Sınır $\frac{192.3}{900} \approx 0.214$'tür, yani en çok $0.214 \cdot 299 \approx 63.9$ bekleme, yani en çok 63. Böyle bir bekleme en çok 42.3 ya da en az 102.3 dakikadır. Yalnızca 108 dakikalık bekleme böyledir, yani 1 tanedir.

(c) Sınır yalnızca ortalamayı ve standart sapmayı kullanır. Uzakta birkaç değeri olan bir liste için de geçerli olmalıdır. Beklemeler 43 ile 108 dakika arasındadır ve uzun bir kuyruk yoktur, bu yüzden gerçek sayı çok daha küçüktür.
:::
