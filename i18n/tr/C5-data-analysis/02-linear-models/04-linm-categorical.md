---
title: "Nitel öngörücüler ve etkileşimler"
source: content/C5-data-analysis/02-linear-models/04-linm-categorical.md
source_hash: "d1984f15"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir otomobilin menşei bir koddur: 245 otomobil için 1, 68 otomobil için 2 ve 79 otomobil için 3. Dosya kodların adını vermez, ama otomobillerin adları verir: 1 kodunda Chevrolet'ler ve Ford'lar, 2 kodunda Volkswagen'ler ve Peugeot'lar, 3 kodunda Toyota'lar ve Datsun'lar vardır. Demek ki kodlar ABD, Avrupa ve Japonya'dır. Ortalamada Japon otomobilleri galon başına 30.45 mil, Avrupa otomobilleri 27.60 mil, Amerikan otomobilleri 20.03 mil yapar. Ama Amerikan otomobilleri aynı zamanda daha ağırdır; ortalama ağırlıkları 3372 libredir, ötekilerinki ise 2433 ve 2221 libredir. Farkın ne kadarı ağırlıktan gelir?

## Göstergeler

Bir kod, bir sütuna konacak bir sayı değildir. P2, nitel bir öngörücüyü modele [[indicator-regressor|gösterge regresörleriyle]] soktu (@ex:ols-indicator). Bölüm 1, sabit terimle birlikte $G$ göstergenin tamamının bir fazla olduğunu gösterdi (@prop:dmx-one-hot-rank, @pit:ols-dummy-trap). Bu yüzden $d_{\mathrm E}$ ve $d_{\mathrm J}$ Avrupa'nın ve Japonya'nın göstergeleri, ABD ise referans düzeyi olsun. 1000 libre cinsinden $x$ ağırlığıyla toplamsal modelin uyumu şudur:
$$ \hat y = 43.732 + 0.971\, d_{\mathrm E} + 2.327\, d_{\mathrm J} - 7.027\, x , \qquad \mathrm{RSS} = 7097.1 . $$ {#eq:linm-additive}
Aynı ağırlıkta, bir Avrupa otomobili bir Amerikan otomobilinden galon başına 0.97 mil, bir Japon otomobili ise 2.33 mil fazla yapar. Japonya ile ABD arasındaki galon başına 10.4 millik farkın büyük bölümü ağırlıktan gelir.

## Sütunların çarpımları

@eq:linm-additive modeli paralel doğrular uydurur. Eğimlerin farklı olabilmesi için $x d_{\mathrm E}$ ve $x d_{\mathrm J}$ sütunlarını ekleyin. Tasarımın iki sütununun çarpımı olan bir sütuna **etkileşim terimi** (interaction term) denir. Bir öngörücünün etkisinin ötekine bağlı olmasını sağlar. P2 iki doğru için bir tane kullandı (@ex:ols-interaction); iki faktörün [[interaction-effect|etkileşimi]] de aynı fikirdir (@def:anova-interaction). Tam modelin altı sütunu vardır, $\mathbf{1}, d_{\mathrm E}, d_{\mathrm J}, x, x d_{\mathrm E}, x d_{\mathrm J}$, ve @fig:linm-interaction içindeki doğruları uydurur:
$$ \hat y = 43.148 + 1.125\, d_{\mathrm E} + 11.112\, d_{\mathrm J} - 6.854\, x + 0.004\, x d_{\mathrm E} - 3.865\, x d_{\mathrm J} , \qquad \mathrm{RSS} = 6982.8 . $$ {#eq:linm-full}

| bölge | otomobil | doğru | verideki ağırlık |
| --- | --- | --- | --- |
| ABD | 245 | $43.148 - 6.854\, x$ | 1800-5140 libre |
| Avrupa | 68 | $44.273 - 6.850\, x$ | 1825-3820 libre |
| Japonya | 79 | $54.260 - 10.719\, x$ | 1613-2930 libre |

::: figure fig:linm-interaction {fig=c5-linm-interaction width=0.85}
Ağırlığa karşı yakıt ekonomisi; her bölgenin otomobilleri kendi renginde (Avrupa otomobillerinin içi boştur) ve her bölgenin doğrusu kendi ağırlık aralığı üzerindedir. Amerikan ve Avrupa doğrularının eğimleri neredeyse aynıdır, 1000 libre için galon başına $-6.85$ mil, ve Avrupa doğrusu yaklaşık 1.1 daha yukarıdadır. Japon doğrusu $-10.7$ eğimiyle daha diktir ve hafif uçta en yukarıdadır.
:::

Daha dik olan Japon eğimi gerçek midir? Toplamsal model, çarpımların iki katsayısı 0 yapılmış tam modeldir; bu, P2'nin bir doğrusal hipotezidir (@def:nlm-linear-hypothesis). F testi (@thm:nlm-f-test) şunu verir:
$$ F = \frac{(7097.1 - 6982.8)/2}{6982.8/386} = 3.16 $$
Serbestlik dereceleri $(2, 386)$, p-değeri 0.044'tür. Farklı eğimler için kanıt orta düzeydedir ve hafif Japon otomobillerine dayanır.

## Bir modelin hiyerarşisi

::: proposition prop:linm-interaction (Nitel bir öngörücüyle etkileşimler) {lean="none: Mathlib has orthogonal projections, but not design matrices built from indicators and interactions, nor the least squares fit of a line to each level"}
Nitel bir öngörücünün, göstergeleri $d_1, \ldots, d_G$ olan $G$ düzeyi olsun ve $x$ öngörücüsü her düzeyde en az iki değer alsın.

1. $[\mathbf{1} \ d_2 \cdots d_G \ x \ x d_2 \cdots x d_G]$ tasarımının sütun uzayı, $[d_1 \cdots d_G \ x d_1 \cdots x d_G]$ tasarımınınkiyle aynıdır. En küçük kareler uyumu, her düzeyin yalnızca o düzeyin verisine uydurulmuş en küçük kareler doğrusudur.
2. Göstergeleri içermeyen $[\mathbf{1} \ x \ x d_2 \cdots x d_G]$ tasarımı, $x = 0$'da aynı değeri alan $G$ doğru uydurur. $x$'i $x - c$'ye kaydırırsak uyumun doğruları bunun yerine $x = c$'de aynı değeri alır.
:::

::: proof
1. $\mathbf{1} = \sum_g d_g$ ve $x = \sum_g x d_g$, ayrıca $d_1 = \mathbf{1} - \sum_{g \ge 2} d_g$ ve $x d_1 = x - \sum_{g \ge 2} x d_g$ olduğundan, her tasarımın sütunları ötekinin sütun uzayındadır. İkinci tasarımda $d_g$ ve $x d_g$, $g$ düzeyinin satırları dışında 0'dır. Bu yüzden kareler toplamı her düzey için bir en küçük kareler doğrusuna ayrılır; $x$ orada iki değer aldığından bu doğru tektir.
2. Gerilen uzaydaki bir fonksiyon $\beta_0 + \beta_1 x + \sum_{g \ge 2} \gamma_g x d_g$ biçimindedir; bu, $\gamma_1 = 0$ olmak üzere, $g$ düzeyinde $\beta_0 + (\beta_1 + \gamma_g) x$'tir. Bütün bu doğruların $x = 0$'daki değeri $\beta_0$'dır ve $x$ yerine $x - c$ konduğunda doğrular $x = c$'de kesişir.
:::

İkinci madde bir uyarıdır. Göstergeler olmadan doğrular $x$'in başlangıç noktasında kesişir ve bir ağırlığın doğal bir başlangıç noktası yoktur. Otomobiller için bu model $\mathrm{RSS} = 7157.6$ verir; ağırlık 3000 libreden başlayarak ölçüldüğünde ise 7019.6 verir. Göstergeler varken $x d_g - c\, d_g$ sütun uzayında kalır ve uyum değişmez.

Demek ki etkileşimli bir model ana etkileri, yani çarpımını kullandığı sütunları korur. Bu kurala bir modelin hiyerarşisi denir. @eq:linm-full içindeki göstergelerin katsayıları, $x = 0$'daki, yani ağırlığı olmayan bir otomobildeki farklardır. $x$'i merkezlemek onları ortalama ağırlıktaki farklara dönüştürür. İki sayısal öngörücü için de aynı kural geçerlidir ve çarpımdan önce ikisini de merkezlemek koşul sayısını küçük tutar.

::: check chk:linm-categorical
1. Yakıt ekonomisinin ağırlık ve üç bölge üzerine tam modelinin kaç sütunu vardır ve neden yedi değildir?
2. @eq:linm-additive toplamsal modelinde 2.327 katsayısı neyi karşılaştırır?
3. $x$'in kaydırılması uyumu neden @prop:linm-interaction önermesinin 2. maddesinde değiştirir, 1. maddesinde değiştirmez?
:::
