---
title: Yoğunluğu olan kümeler
source: content/N20-geometric-measure-theory/05-densities-marstrand/02-mdns-density.md
source_hash: "faa1935f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü ve $s \ge 0$ olsun. @def:hcov-density ile verilen $\Theta^{*s}(\mu, x)$ üst yoğunluğunu ve $\Theta_*^s(\mu, x)$ alt yoğunluğunu hatırlayın. Payda $\omega_s r^s$'dir. $\mathcal{H}^s$ ölçüsü sonlu olan $E$ için üst yoğunluk, $E$'nin hemen her noktasında $2^{-s}$ ile $1$ arasındadır (@cor:hcov-density-bounds).

## Düzenli kümeler

$0 < \mathcal{H}^s(E) < \infty$ olan bir $E$ Borel kümesi şu koşulu sağlıyorsa ona Besicovitch anlamında *düzenli* denir:
$$ \Theta_*^s(\mathcal{H}^s \llcorner E, x) = \Theta^{*s}(\mathcal{H}^s \llcorner E, x) = 1 \qquad \text{şu noktalar için: } \mathcal{H}^s\text{-hemen her } x \in E . $$ {#eq:mdns-regular}
Üst yoğunluk hemen her yerde en çok $1$ olduğundan, $E$ ancak ve ancak alt yoğunluk hemen her yerde en az $1$ ise düzenlidir.

@thm:rcfb-tangent gereğince $0 < \mathcal{H}^m(E) < \infty$ olan her $m$-doğrultulabilir $E$ Borel kümesi düzenlidir. Dolayısıyla pürüzsüz eğrilerin sonlu bir birleşimi $s = 1$ için düzenlidir. Bir eğrinin uç noktasında yoğunluk $\frac12$'dir, ama böyle noktalar bir sıfır kümesi oluşturur.

@def:rcfb-four-corner ile verilen dört köşeli küme için $s = 1$'dir ve bu küme düzenli değildir. Onun oranını @sec:mdns-computing kısmında ve @exr:mdns-four-corner alıştırmasında hesaplarız. Demek ki boyutun tam sayı olması bir yoğunluk için yeterli değildir.

## Kendine benzer bir kümenin alt yoğunluğu

Oranları $r_i \in (0, 1)$ olan $f_1, \dots, f_q$ benzerliklerinin $F$ çekicisi, $F = \bigcup_i f_i(F)$ olan biricik boş olmayan kompakt kümedir (@thm:cmap-hutchinson). Onun $s$ benzerlik boyutu $\sum_i r_i^s = 1$ eşitliğini sağlar.

::: proposition prop:mdns-self-similar (Kendine benzer bir kümede yuvarlar)
$F$, $\mathbb{R}^n$'nin oranları $r_1, \dots, r_q$ olan benzerliklerinin çekicisi, $s > 0$ bunların benzerlik boyutu olsun ve $\mathcal{H}^s(F) > 0$ olduğunu varsayalım. $r_{\min}$ en küçük oran olsun. O zaman $F$'nin çapı pozitiftir ve her $x \in F$ ve $0 < r < \operatorname{diam} F$ için şu geçerlidir:
$$ \mathcal{H}^s(F \cap \overline{B}(x, r)) \ge \Big( \frac{r_{\min}}{\operatorname{diam} F} \Big)^s \mathcal{H}^s(F) \, r^s . $$
Dolayısıyla $\Theta_*^s(\mathcal{H}^s \llcorner F, x)$ alt yoğunluğu her $x \in F$ noktasında pozitiftir.
:::

::: proof
@thm:haus-self-similar gereğince ölçü sonludur. $s > 0$ için tek bir noktanın ölçüsü $0$'dır, dolayısıyla $\operatorname{diam} F > 0$ olur. $F = \bigcup_i f_i(F)$ eşitliğinden öyle $i_1, i_2, \dots$ indisleri elde ederiz ki $x$, $F_k = f_{i_1} \circ \dots \circ f_{i_k}(F)$ kümelerinin her birinde bulunur. $F_k$ kümesi, $F$'nin $\varrho_k = r_{i_1} \cdots r_{i_k}$ oranlı bir kopyasıdır.

$k$, $\varrho_k \operatorname{diam} F \le r$ olan ilk indis olsun. $r < \operatorname{diam} F$ olduğundan $k \ge 1$'dir ve $k$'nin seçimi $\varrho_k \operatorname{diam} F > r_{\min} \, r$ verir. $F_k$ kümesi $x$'i içerir ve çapı en çok $r$'dir, dolayısıyla $F_k \subset F \cap \overline{B}(x, r)$ olur. @prop:haus-scaling gereğince şunu buluruz:
$$ \mathcal{H}^s(F \cap \overline{B}(x, r)) \ge \mathcal{H}^s(F_k) = \varrho_k^s \, \mathcal{H}^s(F) \ge \Big( \frac{r_{\min} \, r}{\operatorname{diam} F} \Big)^s \mathcal{H}^s(F) . $$
:::

$\mathcal{H}^s(F) > 0$ varsayımı, @thm:haus-self-similar teoreminin ikinci maddesi gereğince açık küme koşulu altında sağlanır. Cantor kümesi için önerme, alt yoğunluğa $6^{-s} = 0.3229$ alt sınırını verir; $x = 0$ noktasında ise gerçek değer $0.4170$'tir.

## Cantor kümesinin başka bir noktası

$3$ tabanında $\frac14 = 0.020202\ldots$ sayısı $C$'dedir ve bir aralığın uç noktası değildir.

::: example ex:mdns-quarter ($\frac14$ noktasındaki oran)
$C$'nin birinci dönüşümü $\frac34$'ü $\frac14$'e gönderir ve $x \mapsto 1 - x$ yansıması bu iki noktanın yerlerini değiştirir. Dolayısıyla $\frac14$ yakınında $C$ kümesi, kendisinin $\frac13$ oranlı yansıtılmış bir kopyasıdır ve nokta yerinde kalır. $\frac13$'in sağındaki boşluk $\frac23 = \frac14 + \frac{5}{12}$ noktasında biter. Dolayısıyla $q(\frac14, r) = q(\frac14, 3r)$ eşitliği $3r < \frac54$ için geçerlidir ve bir periyodu, $\frac{5}{36} \le r \le \frac{5}{12}$ aralığını, incelemek yeterlidir.

$\frac14 \le r \le \frac{5}{12}$ için yuvar $C$'nin sol yarısını içerir ve başka kütle içermez, dolayısıyla $q = \frac12 (2r)^{-s}$ olur. Bu, en büyük değerini $r = \frac14$ noktasında alır ve bu değer $\frac12 \cdot 2^s = 2^{s-1} = 0.7743$'tür.

$\frac{5}{36} \le r \le \frac14$ için $t = \frac14 - r$ koyalım; böylece $0 \le t \le \frac19$ olur. Yuvar sağda $\frac13$'in ötesine uzanır, solda ise $[0, t]$ aralığının $F(t)$ kütlesini dışarıda bırakır. Dolayısıyla $2r = \frac12 (1 - 4t)$ olmak üzere $q = (\frac12 - F(t))(2r)^{-s}$ olur.

*Üstten.* $\frac12 - F(t) \le 2^{s-1} (2r)^s = \frac12 (1 - 4t)^s$ olduğunu gösterelim. @eq:mdns-extremes gereğince $F(t) \ge 2^{-s} t^s$ olur. $[0, \frac19]$ üzerinde $2^{-s} t^s$ fonksiyonu içbükey, $\frac12 (1 - (1 - 4t)^s)$ ise dışbükeydir. Bunlar $t = 0$ noktasında eşittir; $t = \frac19$ noktasında ise birincisi $\frac14 \cdot 2^{-s} = 0.1614$, ikincisi $\frac12 (1 - (\frac59)^s) = 0.1549$'dur. Dolayısıyla aralık üzerinde birincisi en az ikincisi kadardır.

*Alttan.* En küçük değer $t = \frac19$ noktasında, yani $r = \frac{5}{36}$ noktasında alınır. Orada $F(\frac19) = \frac14$ ve $2r = \frac{5}{18}$'dir, dolayısıyla $q = \frac14 (\frac{18}{5})^s = \frac12 (\frac65)^s = 0.5610$ olur. Bunun en küçük değer olduğunu görmek için $F(t) \le t^s$ eşitsizliğini kullanın ve $\varphi(t) = \frac12 - t^s - \frac12 (\frac35)^s (1 - 4t)^s$ koyun. O zaman $\varphi(\frac19) = \frac14 - \frac12 \cdot 3^{-s} = 0$ olur. $\varphi$ fonksiyonu dışbükeydir ve $\varphi'(\frac19) = s(-\frac94 + \frac95) < 0$ olur. Dolayısıyla $\varphi \ge 0$ eşitsizliği $[0, \frac19]$ üzerinde geçerlidir; bu da orada $q \ge \frac12 (\frac65)^s$ demektir. $r \ge \frac14$ için en küçük değer $r = \frac{5}{12}$ noktasındadır ve aynı sayıdır.
:::

@fig:mdns-point her iki eğriyi de gösterir. $\frac14$ noktasında oran $0.5610$ ile $0.7743$ arasındadır. @exr:hcov-cantor-densities gereğince hemen her noktada üst yoğunluk $(\frac34)^s = 0.8340$'tır. @exr:mdns-lower-upper gereğince alt yoğunluk hemen her yerde en çok $4^{-s}$'dir, dolayısıyla oran orada en az $2$ çarpanıyla salınır.

::: figure fig:mdns-point {fig=n20-mdns-point width=0.95}
Cantor ölçüsünün $q(x, r)$ oranı, $\log_3 r$'ye karşı, $x = \frac14$ ve $x = 0$ noktalarında. Düzeyler kesin uç değerlerdir.
:::

::: check chk:mdns-density
1. $E$ bir karenin sınırı ise, karenin köşesinde $\mathcal{H}^1 \llcorner E$ ölçüsünün yoğunluğu nedir?
2. @prop:mdns-self-similar için verilen ispat, $x$'in $F$'nin bir noktası olduğunu nerede kullanır?
3. @prop:mdns-self-similar içindeki alt yoğunluk, pozitif ölçülü bir kümede $1$'den büyük olabilir mi?
:::
