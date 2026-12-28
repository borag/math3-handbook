---
title: Çözümler
source: content/S22-statistics/11-mistakes/solutions.md
source_hash: "a5ecbd46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mis-graphs
1. Çizilen uzunluklar $80 - 70 = 10$ ve $90 - 70 = 20$'dir ve oranları 2'dir. Gerçek oran $\frac{90}{80} = 1.125$'tir.
2. Yükseklik 3 oranını gösterir. @prop:mis-area gereğince alan $3^2 = 9$ oranını gösterir.
3. Eksenin etiketleri açıksa hayır. Çizgi grafiği değerleri eksene göre noktalar olarak gösterir, bu yüzden 0'dan başlaması gerekmez. Fiyatlar $\frac{4}{20} = \%20$ artar ve okuyucu bunu etiketlerden okuyabilir.
:::

::: answer chk:mis-simpson
1. $0.8 \cdot \%90 + 0.2 \cdot \%75 = \%72 + \%15 = \%87$, Q kliniğinin %82'sinden fazladır.
2. Hayır. İki dersin toplamında erkeklerin oranı %70 ile %70'in ağırlıklı ortalamasıdır, yani %70'tir. Kızların oranı da %60 ile %60'ın ağırlıklı ortalamasıdır, yani %60'tır. Ağırlıklar, eşit sayıların ortalamasını değiştiremez.
3. $\frac{512 + 89}{825 + 108} = \frac{601}{933} \approx \%64.4$.
:::

::: answer chk:mis-cause
1. Sırt ağrısı çoğu zaman günler içinde kendiliğinden geçer. Kadın şifacıya en kötü günde gitti. Bu yüzden regresyon etkisi gereğince sonraki günlerin zaten daha iyi olması beklenirdi.
2. @prop:mis-regression gereğince $\frac{5 + 3}{2} = 4$.
3. $t = 3$ iken 1'den 5'e kadar her beceri mümkündür ve $\ell_1 = 3 - s$ değeri $-2$ ile 2 arasındadır. Yani grupta her beceri eşit sıklıkla bulunur, ortalama 3'tür ve $\ell_2$'nin ortalaması 0'dır.
:::

::: answer chk:mis-pvalue
1. Gerçek etkiler $0.8 \cdot 500 = 400$ anlamlı sonuç verir, doğru sıfır hipotezleri ise $0.05 \cdot 500 = 25$ verir. Oran $\frac{25}{425} \approx 0.059$'dur.
2. $\frac{0.05}{50} = 0.001$.
3. 0.01 olan p-değeri, ilacın etkisi yoksa bu sonuçlar kadar ya da onlardan daha uç sonuçların olasılığıdır. İlacın etkisinin olmama olasılığı değildir. O olasılık, bu türden denenen ilaçların ne sıklıkla işe yaradığına da bağlıdır (@prop:mis-false-share).
:::

::: answer chk:mis-percent
1. 6 yüzde puanlık bir düşüş ve $\frac{24 - 30}{30} = -\%20$ yüzde değişim.
2. $400 \cdot 1.25 = 500$ lira, sonra $500 \cdot 0.75 = 375$ lira.
3. $0.8 \cdot 1.25 = 1$ olduğu için $\frac{0.2}{0.8} = \%25$ artmalıdır.
:::

## Alıştırmalar

::: solution exr:mis-bars
Çizilen uzunluklar 2 ve 6'dır, oranları 3'tür. Gerçek oran $\frac{44}{40} = 1.1$'dir.
:::

::: solution exr:mis-circle
Alanların oranı $3^2 = 9$'dur. Alanların dürüst bir 3 oranı için yarıçapların oranı $\sqrt{3} \approx 1.73$ olmalıdır.
:::

::: solution exr:mis-points
Artış 1 yüzde puandır ve yüzde değişim $\frac{1}{5} = \%20$'dir. Manşetler: “İşsizlik 1 yüzde puan arttı, %6 oldu” ve “İşsizlik beşte bir arttı, %5'ten %6'ya çıktı”.
:::

::: solution exr:mis-updown
$100 \cdot 1.3 \cdot 0.7 = 91$ lira. Toplam değişim $-\%9$'dur, @cor:mis-up-down de bunu verir: $1 - 0.3^2 = 0.91$.
:::

::: solution exr:mis-library
Bu, post hoc yanılgısıdır (@def:mis-post-hoc): düşüş açılıştan sonra geldi ama bu bir neden göstermez. Başka nedenler: daha çok polis devriyesi, ekonomideki bir değişim, bütün ülkede suçun uzun süreli düşmesi ya da çok hırsızlık olan bir yıldan sonra normale dönüş.
:::

::: solution exr:mis-grid
Gerçek etkiler: $0.5 \cdot 400 = 200$. Doğru sıfır hipotezleri: $0.05 \cdot 1600 = 80$. Oran $\frac{80}{280} = \frac{2}{7} \approx 0.29$'dur.
:::

::: solution exr:mis-cut
$\frac{60 - c}{50 - c} = 3$ olmalıdır, yani $60 - c = 150 - 3c$ ve $c = 45$. 6 oranı için $60 - c = 300 - 6c$ eşitliği $c = 48$ verir.
:::

::: solution exr:mis-berkeley
(a) $\frac{22 + 24}{373 + 341} = \frac{46}{714} \approx \%6.4$.

(b) Erkekler: $\frac{825 + 560}{2691} \approx \%51.5$. Kadınlar: $\frac{108 + 25}{1835} \approx \%7.2$.

(c) Erkeklerin toplam oranı, ağırlığın yaklaşık yarısı A ve B bölümlerinde olan ağırlıklı bir ortalamadır. Bu bölümler başvuranların %60'ından fazlasını kabul etti. Kadınların toplam oranı ise ağırlığın neredeyse tamamını yaklaşık %35 ya da daha azını kabul eden bölümlere verir.
:::

::: solution exr:mis-make
Bir tablo: S tedavisi 1. grupta 10 hastanın 9'unu (%90), 2. grupta 90 hastanın 30'unu (%33.3) iyileştirir, toplamda 100 hastanın 39'unu. T tedavisi 1. grupta 90 hastanın 80'ini (%88.9), 2. grupta 10 hastanın 3'ünü (%30) iyileştirir, toplamda 100 hastanın 83'ünü. S her grupta daha iyidir, T ise toplamda daha iyidir. @prop:mis-rate-weights gereğince S'nin ağırlıkları 0.1 ve 0.9'dur ve $0.1 \cdot 0.9 + 0.9 \cdot 0.333 = 0.39$. T'nin ağırlıkları 0.9 ve 0.1'dir ve $0.9 \cdot 0.889 + 0.1 \cdot 0.3 = 0.83$.
:::

::: solution exr:mis-top
5, 6 ve 7 ilk puanlarını alan öğrenciler sırasıyla 15, 10 ve 5 kişidir, yani 30 öğrenci. Bunların ilk puan ortalaması $\frac{15 \cdot 5 + 10 \cdot 6 + 5 \cdot 7}{30} = \frac{170}{30} = \frac{17}{3} \approx 5.67$'dir. @prop:mis-regression gereğince ikinci puan ortalamaları $\frac{15 \cdot 4 + 10 \cdot 4.5 + 5 \cdot 5}{30} = \frac{130}{30} = \frac{13}{3} \approx 4.33$'tür.
:::

::: solution exr:mis-back
(a) $0.8 \cdot (1 + b) = 1$ eşitliği $1 + b = 1.25$ verir, yani %25 artış.

(b) $(1 - a)(1 + b) = 1$ olmalıdır, yani $1 + b = \frac{1}{1 - a}$ ve $b = \frac{1}{1 - a} - 1 = \frac{a}{1 - a}$.
:::

::: solution exr:mis-fifty
(a) $1 - 0.95^{50} \approx 0.92$. (b) Her test $\frac{0.05}{50} = 0.001$ kullanır ve $1 - 0.999^{50} \approx 0.049$ olur. Bu, @prop:mis-bonferroni önermesinin dediği gibi 0.05'in altındadır.
:::

::: hint exr:mis-mix
İki toplam oranı da $a q_m + (1 - a) q_s$ ile karşılaştırın.
:::

::: solution exr:mis-mix
@prop:mis-rate-weights gereğince P'nin toplamı $a p_m + (1 - a) p_s$'dir. $p_m > q_m$ ve $p_s > q_s$ olduğu için bu, $a q_m + (1 - a) q_s$'den büyüktür. Q'nun toplamı $b q_m + (1 - b) q_s = q_s + b(q_m - q_s)$'dir. $q_m - q_s \geq 0$ ve $a \geq b$ olduğundan $q_s + a(q_m - q_s) \geq q_s + b(q_m - q_s)$ elde ederiz, yani $a q_m + (1 - a) q_s \geq b q_m + (1 - b) q_s$. Demek ki P'nin toplamı Q'nunkinden büyüktür. @ex:mis-clinics örneğinde hafif vakalar daha sık iyileşir, bu yüzden tersine dönme için $a < b$ gerekir: her grupta daha iyi olan klinik, hafif vakaların daha küçük bir payını tedavi etmelidir.
:::

::: hint exr:mis-small-luck
@prop:mis-regression ispatındaki gibi, $t_1 = t$ olan öğrencilerin becerileri $\max(1, t - 1)$ ile $\min(5, t + 1)$ arasındaki bütün değerlerdir ve her biri eşit sıklıkla bulunur.
:::

::: solution exr:mis-small-luck
$t_1 = t$ olan grubun becerileri $u = \max(1, t - 1)$ ile $v = \min(5, t + 1)$ arasındaki doğal sayılardır. Her birinde 3 öğrenci vardır ve $\ell_2$'nin ortalaması 0'dır. Bu yüzden ikinci puan ortalaması $\frac{u + v}{2}$'dir. Bu, $t = 0, 1, \ldots, 6$ için 1, 1.5, 2, 3, 4, 4.5 ve 5 verir. $t = 2$, 3 ve 4 için ikinci puan ortalaması $t$'ye eşittir, yani regresyon yoktur. @prop:mis-regression önermesinde yalnızca $t = 3$ için regresyon yoktur. $t$ çevresindeki beceri aralığının genişliği artık 3'tür ve 1 ile 5 uçları onu yalnızca $t \leq 1$ ve $t \geq 5$ için keser. Şans beceriye göre ne kadar küçükse regresyon o kadar zayıftır.
:::

::: hint exr:mis-falls
Payı ve paydayı $(1 - f)\alpha$ ile bölün.
:::

::: solution exr:mis-falls
Kesir $\dfrac{1}{1 + \frac{w}{\alpha} \cdot \frac{f}{1 - f}}$'ye eşittir. $0 < f < g < 1$ olsun. O zaman $f(1 - g) = f - fg < g - fg = g(1 - f)$, yani $\frac{f}{1 - f} < \frac{g}{1 - g}$. $\frac{w}{\alpha} > 0$ olduğu için payda $g$ için $f$'dekinden büyüktür ve kesir daha küçüktür.
:::

::: hint exr:mis-bonferroni-lower
$k$ üzerinden tümevarım kullanın. $B = A_1 \cup \cdots \cup A_{k-1}$ olsun, $P(B \cup A_k) = P(B) + P(A_k) - P(B \cap A_k)$ yazın ve $B \cap A_k$ kümesinin $i < k$ için $A_i \cap A_k$ olaylarının birleşimi olduğuna dikkat edin.
:::

::: solution exr:mis-bonferroni-lower
$k = 1$ için çift yoktur ve iki taraf da $P(A_1)$'dir. $k = 2$ için eşitsizlik, @thm:eql-union gereğince bir eşitliktir.

Eşitsizliğin $k - 1$ olay için geçerli olduğunu varsayalım ve $B = A_1 \cup \cdots \cup A_{k-1}$ olsun. @thm:eql-union gereğince
$$ P(B \cup A_k) = P(B) + P(A_k) - P(B \cap A_k) . $$
Bir çıktı, $A_k$ içinde ve bir $i < k$ için $A_i$ içinde ise $B \cap A_k$ içindedir. Yani $B \cap A_k$, $i = 1, \ldots, k - 1$ için $A_i \cap A_k$ olaylarının birleşimidir ve @prop:mis-union gereğince
$$ P(B \cap A_k) \leq \sum_{i=1}^{k-1} P(A_i \cap A_k) . $$
$k - 1$ olay için iddia gereğince $P(B) \geq \sum_{i=1}^{k-1} P(A_i) - \sum_{1 \leq i < j \leq k-1} P(A_i \cap A_j)$. İki sınırı denklemde yerine koyun. $j \leq k - 1$ olan çiftlerin toplamı ile $j = k$ olan çiftlerin toplamı birlikte $i < j \leq k$ olan bütün çiftleri verir. Böylece
$$ P(A_1 \cup \cdots \cup A_k) \geq \sum_{i=1}^{k} P(A_i) - \sum_{1 \leq i < j \leq k} P(A_i \cap A_j) . $$
$k = 3$ için üç küme için içerme ve dışlama, iki tarafın farkının $P(A_1 \cap A_2 \cap A_3) \geq 0$ olduğunu gösterir.
:::
