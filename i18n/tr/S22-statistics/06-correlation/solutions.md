---
title: Çözümler
source: content/S22-statistics/06-correlation/solutions.md
source_hash: "839867ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:crr-association
(a) Pozitif: ağır paketlerin gönderim ücreti daha yüksektir. (b) Yok: ayakkabı numarasının adla hiçbir ilgisi yoktur. (c) Negatif: yüksek hız daha kısa süre verir. Biçim bir eğridir, çünkü süre yolun hıza bölümüdür.
:::

::: answer chk:crr-coefficient
Ortalamalar $\bar{x} = 4$ ve $\bar{y} = 2.5$'tir. Sapmalar $-3, -1, 1, 3$ ve $1.5, -0.5, 0.5, -1.5$'tir. Çarpımları $-4.5, 0.5, 0.5, -4.5$'tir; toplamları $-8$, ortalamaları $-2$'dir. Ayrıca $\sigma_x = \sqrt{20 / 4} = \sqrt{5}$ ve $\sigma_y = \sqrt{5 / 4} = \frac{\sqrt{5}}{2}$ olduğundan $\sigma_x \sigma_y = 2.5$'tir. @prop:crr-formula gereğince $r = \frac{-2}{2.5} = -0.8$ bulunur.
:::

::: answer chk:crr-properties
(a) Her iki değişiklik de pozitif bir sayıyla çarpmadır, bu yüzden @prop:crr-units gereğince $r = 0.6$'dır. (b) $y' = 100 - y$ değişikliğinin çarpanı $-1$'dir, bu yüzden $r = -0.6$'dır. (c) @prop:crr-swap gereğince $r = 0.6$'dır.
:::

::: answer chk:crr-limits
(a) Hayır. İnsanlar çocukken hızlı büyür ve yaklaşık 18 yaşında büyümeyi bırakır, bu yüzden nokta bulutu bir doğruyu değil bir eğriyi izler. (b) Bu hâliyle hayır. Kapalı gün, bulutun çok altında kalan bir etkili noktadır. Başka bir duruma aittir, bu yüzden onu çıkarırız ve raporda bunu belirtiriz. (c) Hayır. Ülkelerin ortalamaları bir ekolojik korelasyon verir ve bu, tek bir kişiye ne olduğunu söylemez. Bir nedeni de ispatlamaz.
:::

::: answer chk:crr-cause
(a) Çok yangın çıkan kasabalar daha çok itfaiye aracı alır. (b) Kasabanın büyüklüğü: büyük kasabalarda daha çok yangın ve daha çok itfaiye aracı vardır. (c) Hayır. Anket gözlemsel bir çalışmadır ve iki açıklama da, itfaiye araçları yangınlara neden olmadan verilere uyar.
:::

## Alıştırmalar

::: solution exr:crr-direction
(a) Pozitif. Genç ağaçlar için bir doğru uygundur, ama yaşlı ağaçlar yavaş büyür, bu yüzden bulut bükülür. (b) Diğer her şey aynı kalırsa negatif. (c) Yok. (d) Uzaklık çocuklukta artar ve yaşlılıkta azalır, bu yüzden bulut tepesi olan bir eğriyi izler ve doğrusal biçim uygun değildir.
:::

::: solution exr:crr-four
Ortalamalar $\bar{x} = \bar{y} = 2.5$'tir ve iki standart sapma da $\sqrt{5 / 4} = \sqrt{1.25}$'tir. $x$'in sapmaları $-1.5, -0.5, 0.5, 1.5$, $y$'ninkiler $-0.5, -1.5, 1.5, 0.5$'tir. Sapmaların her çarpımı 0.75'tir, bu yüzden z puanlarının her çarpımı $\frac{0.75}{1.25} = 0.6$'dır. Ortalama $r = 0.6$'dır.
:::

::: solution exr:crr-five
Ortalamalar $\bar{x} = \bar{y} = 6$'dır. Sapmalar $-4, -2, 0, 2, 4$ ve $3, 1, 2, -2, -4$'tür. Çarpımların toplamı $-12 - 2 + 0 - 4 - 16 = -34$, ortalaması $-6.8$'dir. Kareler $\sigma_x^2 = \frac{40}{5} = 8$ ve $\sigma_y^2 = \frac{34}{5} = 6.8$ verir. Böylece $r = \frac{-6.8}{\sqrt{8 \cdot 6.8}} = \frac{-6.8}{7.376} = -0.922$ olur.

İkinci formülle: $\sum x_i y_i = 18 + 28 + 48 + 32 + 20 = 146$, yani $\frac{1}{5} \sum x_i y_i - \bar{x}\bar{y} = 29.2 - 36 = -6.8$ ve yine $r = -0.922$ bulunur.
:::

::: solution exr:crr-match
(a) 0. (b) 0.99. (c) $-0.9$. (d) 0.3.
:::

::: solution exr:crr-units
(a) 0.8, çünkü iki çarpan da pozitiftir (@prop:crr-units). (b) $-0.8$, çünkü kulaç uzunluğunun çarpanı $-1$'dir. (c) @prop:crr-swap gereğince 0.8.
:::

::: solution exr:crr-true
(a) Yanlış: @ex:crr-parabola örneğindeki noktalar için $r = 0$'dır, ama $y$, $x$ tarafından belirlenir. (b) Yanlış: @prop:crr-units gereğince $r$ değişmez. (c) Doğru: ilişkinin gücü $|r|$'nin 1'e yakınlığıdır ve $0.8 > 0.6$ olur. (d) Yanlış: @thm:crr-line gereğince noktalar $y = x$ üzerinde değil, $y = 2x + 5$ gibi yükselen bir doğru üzerinde yer alır.
:::

::: solution exr:crr-two-points
$x_1 \ne x_2$ olan iki nokta, onlardan geçen doğru üzerindedir ve bu doğrunun eğimi sıfırdan farklıdır: $\frac{y_2 - y_1}{x_2 - x_1} \ne 0$. Ayrıca her listenin değerleri farklı olduğundan $\sigma_x > 0$ ve $\sigma_y > 0$ olur. @thm:crr-line gereğince eğim pozitifse, yani büyük $x$ büyük $y$ ile gidiyorsa $r = 1$, değilse $r = -1$'dir.
:::

::: solution exr:crr-differences
z puanları $\frac{1}{\sqrt{2}}(-2, -1, 0, 1, 2)$ ve $\frac{1}{\sqrt{2}}(-2, -1, 1, 0, 2)$'dir. Farklar $0, 0, \frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}}, 0$'dır. Karelerinin toplamı $\frac{1}{2} + \frac{1}{2} = 1$, ortalaması $\frac{1}{5} = 0.2$'dir. Ayrıca $2(1 - r) = 2(1 - 0.9) = 0.2$'dir.
:::

::: solution exr:crr-spoil
Şimdi $\bar{x} = 3$ ve $\bar{y} = \frac{10}{5} = 2$'dir. Sapmalar $-2, -1, 0, 1, 2$ ve $-1, 0, 1, 2, -2$'dir. Çarpımlar $2, 0, 0, 2, -4$'tür ve toplamları 0'dır. Böylece $r = 0$'dır. Doğrunun uzağındaki tek bir nokta $r$'yi 1'den 0'a değiştirebilir.
:::

::: solution exr:crr-deviations
@prop:sig-add ve @prop:sig-factor gereğince şu eşitlik geçerlidir:
$$ \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} (x_i - \bar{x}) \, y_i - \bar{y} \sum_{i=1}^{n} (x_i - \bar{x}) . $$
Sapmaların toplamı, @prop:zsc-mean-sd önermesinin ispatındaki gibi 0'dır. Bu yüzden son toplam 0'dır. @prop:crr-formula gereğince $r = \frac{\frac{1}{n} \sum (x_i - \bar{x}) \, y_i}{\sigma_x \sigma_y}$ olur.
:::

::: solution exr:crr-symmetric
Noktaları $(\bar{x} + d, y)$ ve $(\bar{x} - d, y)$ çiftleri olarak yerleştirin. Bir çiftin sapma çarpımları $d(y - \bar{y})$ ve $-d(y - \bar{y})$'dir ve toplamları 0'dır. $x = \bar{x}$ doğrusu üzerindeki bir noktanın çarpımı 0'dır. Böylece bütün çarpımların toplamı 0'dır ve @prop:crr-formula gereğince $r = 0$'dır. @ex:crr-parabola örneğindeki parabol bu özelliğe sahiptir.
:::

::: solution exr:crr-classes
Sapmalar $-2, 0, 2$ ve $-6, -1, 7$'dir. Çarpımlarının toplamı $12 + 0 + 14 = 26$, ortalaması $\frac{26}{3}$'tür. Ayrıca $\sigma_x^2 = \frac{8}{3}$ ve $\sigma_y^2 = \frac{86}{3}$'tür. Böylece $r = \frac{26 / 3}{\sqrt{8 \cdot 86} / 3} = \frac{26}{26.23} = 0.991$ olur. Bu bir ekolojik korelasyondur. Öğrenciler için korelasyonu vermez; o, büyük olasılıkla @ex:crr-schools örneğindeki gibi çok daha zayıftır.
:::

::: solution exr:crr-range
Altı gün için $\bar{x} = 31.67$, $\sigma_x = 1.97$, $\bar{y} = 162$, $\sigma_y = 17.18$ ve $r = 0.905$'tir. Sıcaklıkların açıklığı daha küçüktür, bu yüzden bulut doğru boyunca daha kısadır. Doğru çevresindeki saçılma yaklaşık aynı kalır, bu yüzden bulut daha yuvarlak görünür ve $r$ daha küçüktür.
:::

::: solution exr:crr-confound
(a) Kasabanın büyüklüğü: büyük kasabalarda daha çok kilise ve daha çok suç vardır. (b) Yaş: büyük çocukların elleri daha büyüktür ve yazımda daha başarılıdır. (c) Yağmur: yağmurlu günlerde insanlar şemsiye alır, yollar da ıslak ve tehlikelidir.
:::

::: hint exr:crr-mean-point
Yeni çiftin sapmaları 0 ve 0'dır, bu yüzden sapma çarpımlarının toplamı değişmez, ortalamalar da değişmez. Kareler toplamı da değişmez, bu yüzden $\sigma_x^2$, $\frac{n}{n + 1} \sigma_x^2$ olur ve $\sigma_y^2$ için de aynısı geçerlidir. Bunu @prop:crr-formula önermesindeki formüle koyun. Çalışma saatleri verileri için yeni $r$, $\frac{45 / 6}{(5/6) \cdot 10} = 0.9$'dur.
:::

::: hint exr:crr-sum-list
$s_i$'lerin ortalaması $\bar{x} + \bar{y}$'dir ve $s_i - \bar{s} = (x_i - \bar{x}) + (y_i - \bar{y})$'dir. $(x_i - \bar{x})(s_i - \bar{s})$ çarpımlarının ortalamasının $\sigma^2 (1 + r)$ ve $\sigma_s^2 = 2\sigma^2 (1 + r)$ olduğunu gösterin. Sonra @prop:crr-formula önermesini kullanın.
:::

::: hint exr:crr-cauchy
Ortalama 0 iken standart sapmalar $\sigma_a = \sqrt{\frac{1}{n} \sum a_i^2}$ ve $\sigma_b = \sqrt{\frac{1}{n} \sum b_i^2}$'dir. $r = \frac{\sum a_i b_i}{\sqrt{\sum a_i^2 \sum b_i^2}}$ olduğunu gösterin ve $|r| \le 1$ eşitsizliğinin karesini alın.
:::

::: hint exr:crr-zero-cases
$x = -2, -1, 0, 1, 2$ ve $y = x^3 - cx$ alın. $\bar{x} = 0$ iken $r = 0$ koşulu $\sum x_i y_i = 0$'dır. $c$'yi bulun. Bir cevap $c = 3.4$'tür; noktalar $(-2, -1.2)$, $(-1, 2.4)$, $(0, 0)$, $(1, -2.4)$, $(2, 1.2)$'dir.
:::

::: hint exr:crr-robinson
Bir eyalet ya da bir nüfus sayımı bölgesi içinde, renkten başka birçok şey bir kişinin okuma yazma bilip bilmemesini etkiler. Büyük bir grubun ortalamasında bu diğer şeyler birbirini götürür ve ortalamalar esas olarak bölgeler arasındaki farkı korur. 1930'da bölgeler arasında okullar gibi başka neyin farklı olduğunu düşünün. Daha büyük grupların ortalamaları kişilerin yayılımını daha az korur, bu yüzden bir doğruya daha yakın durur.
:::

::: hint exr:crr-quartet
İki listede de aynı beş $x$ değerini kullanın. O zaman ortalamalar ve $x$'in standart sapması aynıdır. @prop:crr-formula gereğince geriye $\sum y_i$, $\sum y_i^2$ ve $\sum x_i y_i$'yi eşleştirmek kalır: beş bilinmeyenli üç denklem. İkinci listenin iki değerini istediğiniz yere sabitleyin ve diğerlerini çözün.
:::
