---
title: Çözümler
source: content/F3-set-theory/08-cofinality-konig/solutions.md
source_hash: "db727f24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cof-cofinality
1. $\operatorname{cf} (\omega \cdot 3 + 2) = 1$, çünkü bu ordinal bir ardıl ordinaldir. $\operatorname{cf} \omega^2 = \omega$, kofinal küme $\omega \cdot n$ sayılarından oluşur. $\operatorname{cf} (\omega^\omega + \omega^2) = \omega$, kofinal küme $\omega^\omega + \omega \cdot n$ sayılarından oluşur.
2. $\omega$'yı içeren alt kümeler.
3. İkisi de kofinaldir: her sayı, kendisinden büyük bir çift sayının ve kendisinden büyük bir asal sayının altındadır.
:::

::: answer chk:cof-regular
1. $\aleph_{17}$ ve $\aleph_{\omega + 5}$ ardıl kardinallerdir, bu yüzden düzenlidir. $\operatorname{cf} \aleph_{\omega^2} = \operatorname{cf} \omega^2 = \omega$, bu yüzden $\aleph_{\omega^2}$ tekildir.
2. $\operatorname{cf} \aleph_{\omega_1 + \omega} = \operatorname{cf} (\omega_1 + \omega) = \omega$.
3. Birleşim sınırında; bu sınır her $\gamma \in X$ için $\gamma$'dan $\kappa$'ya bir birebir fonksiyon seçer.
:::

::: answer chk:cof-konig
1. $0$. sütunda işaretli değer $0$'dır, bu yüzden $d(0) = 1$. $1$. sütunda işaretli değer $0$'dır, bu yüzden $d(1) = 1$. Böylece $d = (1, 1)$.
2. Toplam $6$, çarpım $24$'tür.
3. $d(i) \in L_i \setminus D_i$ seçer, $P$ çarpımının boş olmadığını kullanır ve $|S|$ ile $|P|$'yi karşılaştırır.
:::

::: answer chk:cof-corollaries
1. @cor:cof-cof-power gereğince $\operatorname{cf} 2^{\aleph_1} > \aleph_1$. @prop:cof-aleph-omega gereğince $\operatorname{cf} \aleph_{\omega_1} = \operatorname{cf} \omega_1 = \aleph_1$.
2. Hayır: $\operatorname{cf} \aleph_{\omega_1} = \aleph_1 > \aleph_0$.
3. $\operatorname{cf} \aleph_\omega = \aleph_0$ olduğundan @thm:cof-power-cof.
:::

::: answer chk:cof-continuum
1. Evet: $\mathsf{CH}$, $\mathsf{GCH}$'nin $\kappa = \aleph_0$ durumudur.
2. Birincisi iki koşulu da sağlar: hiç azalmaz ve $\aleph_{n + 2}$ düzenlidir ve $\aleph_n$'nin üstündedir. İkincisi azalır, bu yüzden birinci koşulu sağlamaz.
3. $\aleph_{\omega + 1}$.
:::

::: answer chk:cof-gch
1. Madde 2 gereğince $\aleph_\omega^{\aleph_0} = \aleph_{\omega + 1}$. Madde 1 gereğince $\aleph_\omega^{\aleph_\omega} = \aleph_{\omega + 1}$. Madde 3 gereğince $\aleph_1^{\aleph_0} = \aleph_1$ ve $\aleph_{\omega_1}^{\aleph_0} = \aleph_{\omega_1}$, çünkü $\aleph_0 < \aleph_1$ her iki kofinalitenin de altındadır.
2. Hayır: $2^{\aleph_0} \ge \aleph_1$.
3. $\aleph_2^{\aleph_0} = \aleph_2 \cdot \aleph_1^{\aleph_0}$ ve $\aleph_1^{\aleph_0} = \aleph_1 \cdot 2^{\aleph_0} = 2^{\aleph_0}$. Böylece $\aleph_2^{\aleph_0} = \aleph_2 \cdot 2^{\aleph_0}$.
:::

## Alıştırmalar

::: solution exr:cof-small-ordinals
$0$, $1$, $1$, $\omega$, $\omega$, $\omega$, $\omega$ ve $\omega_1$. $\omega_1 \cdot 2 = \omega_1 + \omega_1$ için, bir $X$ alt kümesi ancak ve ancak $\omega_1 + \xi \in X$ olan $\xi$'lerin kümesi $\omega_1$ içinde kofinalse kofinaldir. Böylece $\operatorname{cf} (\omega_1 \cdot 2) = \operatorname{cf} \omega_1 = \omega_1$.
:::

::: solution exr:cof-which-regular
$\aleph_0$, $\aleph_5$, $\aleph_{\omega + 1}$ ve $\aleph_{\omega_1 + 1}$ kardinalleri düzenlidir. $\aleph_\omega$ ve $\aleph_{\omega \cdot 2}$ kardinalleri tekildir ve kofinaliteleri $\aleph_0$'dır. $\aleph_{\omega_1}$ kardinali tekildir ve kofinalitesi $\aleph_1$'dir.
:::

::: solution exr:cof-cofinal-subsets
Yalnızca $\{\omega + n^2 : n < \omega\}$ ve $(\omega + \omega) \setminus \omega$ kofinaldir. $\omega + 2$ elemanı $\{\omega\}$ ve $\{\omega + 1\}$ kümelerinin üstündedir, $\omega$ ise her çift sayının üstündedir.
:::

::: solution exr:cof-finite-sums
1. $6 < 24$ ve $0 < 1$.
2. İkisi de $4$'tür.
3. Toplam $\aleph_0$, çarpım $1$'dir, bu yüzden toplam daha büyüktür. Madde 2 ve 3'te $\kappa_i < \lambda_i$ sağlanmaz.
:::

::: solution exr:cof-cof-cof
$\theta = \operatorname{cf} \alpha$ ve $\eta = \operatorname{cf} \theta$ olsun. $f : \theta \to \alpha$ ve $g : \eta \to \theta$ kesin artan ve kofinal olsun. $f \circ g : \eta \to \alpha$ fonksiyonu kesin artandır. Kofinaldir: $\beta < \alpha$ için bir $\xi < \theta$ vardır ki $f(\xi) \ge \beta$, ve bir $\zeta < \eta$ vardır ki $g(\zeta) \ge \xi$, bu yüzden $f(g(\zeta)) \ge f(\xi) \ge \beta$. Böylece $\theta \le \eta$. Ayrıca $\eta \le \theta$, çünkü $\operatorname{cf} \theta \le \theta$. Böylece $\eta = \theta$.
:::

::: solution exr:cof-aleph-indices
@prop:cof-aleph-omega gereğince: $\operatorname{cf} \omega_{\omega + \omega} = \operatorname{cf} (\omega + \omega) = \omega$ ve $\operatorname{cf} \omega_{\omega_1} = \operatorname{cf} \omega_1 = \omega_1$. Ayrıca $\operatorname{cf} \omega_{\omega_\omega} = \operatorname{cf} \omega_\omega = \omega$. $\omega_{\omega_1 + 1}$ kardinali bir ardıldır, bu yüzden düzenlidir ve kofinalitesi $\omega_{\omega_1 + 1}$'dir.
:::

::: solution exr:cof-konig-finite
$n = 0$ için toplam $0$, çarpım $1$'dir. $\sum_{i < n} \kappa_i \le P - 1$ olduğunu varsayın; burada $P = \prod_{i < n} \lambda_i \ge 1$. O zaman $\kappa_n \le \lambda_n - 1$, bu yüzden
$$\sum_{i \le n} \kappa_i \le P + \lambda_n - 2 \le P \lambda_n - 1,$$
çünkü $P \lambda_n - P - \lambda_n + 1 = (P - 1)(\lambda_n - 1) \ge 0$.
:::

::: solution exr:cof-omega1-omega
$\omega_1 \cdot \omega$, tipi $\omega$ olan kofinal bir küme oluşturan $\omega_1 \cdot n$ sayılarının supremumudur. Bu yüzden kofinalitesi $\omega$'dır. Sonra, $\omega \cdot \omega_1$, $\xi < \omega_1$ için $\omega \cdot \xi$ sayılarının supremumudur. Bunların her biri sayılabilirdir, bu yüzden $\omega_1$'in altındadır. Böylece $\omega \cdot \omega_1 = \omega_1$ ve kofinalitesi $\omega_1$'dir.
:::

::: solution exr:cof-compute
1. Her birinin kofinalitesi $\omega$'dır. $\omega^2 \cdot 3$ için: $\omega^2 \cdot 2$, $\omega^2 \cdot 2 + \omega$, $\omega^2 \cdot 2 + \omega \cdot 2$, $\omega^2 \cdot 2 + \omega \cdot 3$. $\omega^3 + \omega$ için: $\omega^3$, $\omega^3 + 1$, $\omega^3 + 2$, $\omega^3 + 3$. $\omega^5$ için: $0$, $\omega^4$, $\omega^4 \cdot 2$, $\omega^4 \cdot 3$. $\omega^\omega$ için: $1$, $\omega$, $\omega^2$, $\omega^3$.
2. $\omega^\omega$'nın altında üsler doğal sayılardır. Son üs $0$ ise $\alpha$ bir ardıldır ve kofinalitesi $1$'dir. Pozitifse $\alpha$ bir limittir ve @alg:cof-ordinal tipi $\omega$ olan kofinal bir dizi verir.
:::

::: solution exr:cof-strong-limits
1. $\aleph_0 < \aleph_1$ ve $2^{\aleph_0} \ge \aleph_1$.
2. Kısım 8.6, $\beth_\omega$'nın bir güçlü limit olduğunu gösterir. $\beth_n$ sayıları $\beth_\omega$ içinde kofinaldir, bu yüzden $\operatorname{cf} \beth_\omega = \omega < \beth_\omega$.
3. Her $\lambda < \aleph_\omega$ için $\lambda \le \aleph_n$ olan bir $n$ vardır ve $2^{\aleph_n} = \aleph_{n + 1} < \aleph_\omega$.
:::

::: solution exr:cof-successor-countable
$X \subseteq \omega_1$ sayılabilir ve kofinal olsun. O zaman $\omega_1 = \bigcup_{\gamma \in X} \gamma$ ve her $\gamma \in X$ sayılabilir bir ordinaldir. @prop:cho-countable-union gereğince, sayılabilir kümelerin bu sayılabilir birleşimi sayılabilirdir. Ama $\omega_1$ sayılabilir değildir. @prop:cho-countable-union ispatı, her $\gamma \in X$ için $\gamma$'nın bir numaralandırmasını seçmek üzere sayılabilir seçimi kullanır.
:::

::: solution exr:cof-aleph-omega-power
1. Toplam en çok $\aleph_0 \cdot \aleph_\omega = \aleph_\omega$ eder. En az $|\bigcup_n \omega_n| = \aleph_\omega$ eder.
2. König teoremi $\aleph_\omega = \sum_n \aleph_n < \prod_n \aleph_{n + 1} \le \prod_n \aleph_\omega = \aleph_\omega^{\aleph_0}$ verir.
3. Bu, @fig:cof-konig-pieces içindeki $\omega_n$ parçalarıyla, $\kappa = \aleph_\omega$ için @thm:cof-power-cof ispatıdır.
:::

::: solution exr:cof-continuum-values
$\operatorname{cf} \aleph_{\omega + \omega} = \operatorname{cf} (\omega + \omega) = \omega$ ve $\operatorname{cf} 2^{\aleph_0} > \omega$. Genel olarak sonuçlar, $\alpha = 0$ için ve kofinalitesi $\omega$ olan her limit $\alpha$ için $2^{\aleph_0} \ne \aleph_\alpha$ olduğunu ispatlar. Bir ardıl $\alpha$ için ya da kofinalitesi sayılamaz olan bir limit $\alpha$ için @rem:cof-easton, $2^{\aleph_0} = \aleph_\alpha$ olan bir model verir.
:::

::: solution exr:cof-hausdorff-powers
1. $n$ üzerinde tümevarımla. $n = 0$ için $\aleph_0^{\aleph_0} = 2^{\aleph_0} = \aleph_0 \cdot 2^{\aleph_0}$. Sonra $\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n \cdot 2^{\aleph_0} = \aleph_{n + 1} \cdot 2^{\aleph_0}$.
2. İki sonsuz kardinalin çarpımı, büyük olanıdır (@prop:crd-max).
3. $\mathsf{GCH}$ altında $\aleph_n \cdot 2^{\aleph_0} = \aleph_n \cdot \aleph_1$. Bu, $n = 0$ için $\aleph_1$, $n \ge 1$ için $\aleph_n$'dir; @prop:cof-gch-powers önermesinin madde 1'i ya da madde 3'ü de böyle der.
:::

::: solution exr:cof-two-to-aleph-omega
$\kappa = \aleph_\omega$ ile @cor:cof-cof-power, $\operatorname{cf} 2^{\aleph_\omega} > \aleph_\omega$ verir. Ama $\operatorname{cf} \aleph_{\omega \cdot 2} = \aleph_0$ ve $\operatorname{cf} \aleph_{\omega_1} = \aleph_1$ ve ikisi de en çok $\aleph_\omega$ kadardır.
:::

::: solution exr:cof-konig-paper
$\lambda_n = \kappa_{n + 1}$ alın. O zaman $\kappa_n < \lambda_n$ ve @thm:cof-konig, $\sum_n \kappa_n < \prod_n \kappa_{n + 1}$ verir. $\kappa_0 \ge 1$ olduğundan, $0$ konumuna $0$ bileşenini ekleyen dönüşüm, $\prod_n \kappa_{n + 1}$ kümesinden $\prod_n \kappa_n$ kümesine birebir bir fonksiyondur. $\kappa_0 = 0$ ise $\prod_n \kappa_n$ çarpımı $0$'dır. $\kappa_n = \aleph_n$ için zayıf biçim $\aleph_\omega = \sum_n \aleph_n < \prod_n \aleph_n \le \aleph_\omega^{\aleph_0}$ verir. Okuma kısmının sabit bir cevabı yoktur.
:::

::: solution exr:cof-hausdorff-paper
1. $L$'yi seçimle iyi sıralayın. Özyinelemeyle $x_\xi$, $L$ sıralamasında $\eta < \xi$ olan her $x_\eta$'nın üstünde kalan elemanların iyi sıralamadaki en küçüğü olsun; böyle bir eleman kalmayınca durun. $x_\xi$ elemanları $L$ içinde artar ve özyineleme durduğunda $L$'nin hiçbir elemanı hepsinin üstünde değildir.
2. @lem:cof-any-map ve @prop:cof-cof-cof ispatları $\alpha$ yerine $L$ için de çalışır.
3. $\operatorname{cf} \mathbb{Q} = \operatorname{cf} \mathbb{R} = \omega$, kofinal küme $\omega$ ile; sonlu bir küme sınırlıdır. Ardından $\omega_1$ gelen $\mathbb{Q}$'nun kofinalitesi $\omega_1$'dir, çünkü kofinal bir alt küme $\omega_1$ kısmında kofinal olmalıdır.
:::

::: solution exr:cof-easton-paper
1. $\kappa \le \lambda$ ise $\lambda$ büyüklüğündeki bir küme $\kappa$ büyüklüğünde bir küme içerir, bu yüzden $2^\kappa \le 2^\lambda$. İkinci koşul @cor:cof-cof-power sonucudur.
2. $(\aleph_2, \aleph_2)$ ikisini de sağlar. $(\aleph_3, \aleph_2)$ azalır. $(\aleph_{\omega_1}, \aleph_{\omega_1})$ için $\aleph_1$'deki değerin kofinalitesi $\aleph_1$'dir ve bu $\aleph_1$'in üstünde değildir. $(\aleph_{\omega_1}, \aleph_{\omega_1 + 1})$ ikisini de sağlar: $\operatorname{cf} \aleph_{\omega_1} = \aleph_1 > \aleph_0$ ve $\aleph_{\omega_1 + 1}$ düzenlidir.
:::
