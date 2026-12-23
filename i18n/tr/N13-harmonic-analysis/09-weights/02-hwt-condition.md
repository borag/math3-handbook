---
title: "$A_p$ koşulu"
source: content/N13-harmonic-analysis/09-weights/02-hwt-condition.md
source_hash: "b657976e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koşul ve dual ağırlık

::: definition def:hwt-ap ($A_p$ ağırlığı) {lean="none: new; Mathlib has no classes of weights"}
$1 < p < \infty$ ve $w$ bir ağırlık olsun. $w$'nin $A_p$ karakteristiği şudur:
$$ [w]_{A_p} = \sup_Q \Big( \frac{1}{|Q|} \int_Q w \, dx \Big) \Big( \frac{1}{|Q|} \int_Q w^{-1/(p - 1)} \, dx \Big)^{p - 1} , $$ {#eq:hwt-ap}
burada $Q$ bütün küpleri dolaşır. $[w]_{A_p} < \infty$ ise $w$ bir $A_p$ ağırlığıdır; buna $p$ üssü için **Muckenhoupt ağırlığı** (Muckenhoupt weight) da denir. $w \in A_p$ yazarız.
:::

$v = w^{-1/(p-1)}$ fonksiyonuna *dual ağırlık* denir. $p' - 1 = \frac{1}{p-1}$ olduğundan $v = w^{1 - p'}$'dür. $w \in A_p$ olsun. Birinci çarpan $w_Q$ pozitiftir, dolayısıyla $v_Q$ her küp için sonludur. Buradan $v$ yerel integrallenebilirdir ve bir ağırlıktır. $v$ sembolüyle koşul $w_Q \, (v_Q)^{p-1} \le [w]_{A_p}$'dir. $(p - 1)(p' - 1) = 1$ olduğundan $v^{1 - p} = w$'dir ve böylece
$$ [v]_{A_{p'}} = \sup_Q \, v_Q \, (w_Q)^{p' - 1} = [w]_{A_p}^{p' - 1} . $$ {#eq:hwt-dual}
Demek ki ancak ve ancak $v \in A_{p'}$ ise $w \in A_p$'dir. $p = 2$ için dual ağırlık, karakteristiği aynı olan $\frac1w$'dir.

$1 = w^{1/p} w^{-1/p}$ için Hölder eşitsizliği $1 \le w_Q \, (v_Q)^{p-1}$ verir. Demek ki $[w]_{A_p} \ge 1$'dir. Koşul bu eşitsizliği, bütün küpler için ortak bir sabitle, tersine çevirir. @fig:hwt-means bir örnek gösteriyor.

::: figure fig:hwt-means {fig=n13-hwt-means width=0.95}
$[0, 1]$ üzerinde $|x|^{1/2}$ ağırlığı (solda) ve onun $p = 2$ için dual ağırlığı $|x|^{-1/2}$ (sağda). Kesikli çizgiler $\frac23$ ve $2$ ortalamalarını gösterir. Ortalamaların çarpımı $\frac43$'tür.
:::

::: example ex:hwt-half (Doğru üzerinde $|x|^{1/2}$ ağırlığı)
$p = 2$ olsun. $[0, 1]$ üzerinde $w = |x|^{1/2}$ ve $\frac1w$'nin ortalamaları $\frac23$ ve $2$, çarpımları $\frac43$'tür. Ölçekleme gereğince bu, bir ucu $0$'da olan her aralık için böyledir. $0 \le s \le 1$ olan $[-s, 1]$ aralığı için çarpım şudur:
$$ \frac43 \cdot \frac{(1 + s^{3/2})(1 + s^{1/2})}{(1 + s)^2} = \frac43 \, (1 + t - 2t^2) , \qquad t = \frac{\sqrt s}{1 + s} \in \Big[0, \frac12\Big] . $$ {#eq:hwt-half}
En büyük değer $t = \frac14$'tedir. Bu değer, $\sqrt s = 2 - \sqrt3$ ve $s = 7 - 4 \sqrt3 = 0.0718$ için, $\frac43 \cdot \frac98 = \frac32$'dir. $0 < r < 1$ olan $[r, 1]$ aralığı için, $u = \sqrt r$ ile, çarpım $\frac43 \cdot \frac{1 + u + u^2}{(1 + u)^2} < \frac43$'tür. Her aralık, ölçekleme ve yansıma farkıyla, bunlardan biridir. Demek ki $[|x|^{1/2}]_{A_2} = \frac32$'dir (@fig:hwt-half).
:::

::: figure fig:hwt-half {fig=n13-hwt-half width=0.8}
$|x|^{1/2}$ ve $|x|^{-1/2}$'nin $[-s, 1]$ üzerindeki ortalamalarının çarpımı, $s$'ye göre. En büyük değer, $s = 0.0718$'de, $\frac32$'dir.
:::

::: example ex:hwt-jump (Bir sıçrama)
$x < 0$ için $w = 1$, $x > 0$ için $w = t > 0$ olsun ve $p = 2$ olsun. Bir aralığın $\theta$ parçası $x > 0$'da bulunuyorsa ortalamaların çarpımı $(1 - \theta + \theta t) (1 - \theta + \frac\theta t) = 1 + \theta (1 - \theta) (t + \frac1t - 2)$'dir. Maksimum $\theta = \frac12$'dedir, dolayısıyla $[w]_{A_2} = \frac{(1 + t)^2}{4t}$'dir. Bu, $t$ ve $\frac1t$ için aynıdır ve $t \to \infty$ iken $\frac t4$ gibi büyür.
:::

## $A_1$ sınıfı

$p \to 1$ iken @eq:hwt-ap içindeki $(v_Q)^{p-1}$ çarpanı, $\frac1w$'nin $Q$ üzerindeki esas supremumuna yakınsar. Bu, $p = 1$ için tanımı verir.

::: definition def:hwt-a1 ($A_1$ ağırlığı) {lean="none: new; Mathlib has no classes of weights"}
Bir $w$ ağırlığı için, öyle bir $C$ sabiti varsa ki her $Q$ küpünde aşağıdaki eşitsizlik geçerli olsun, $w$'ye bir **$A_1$ ağırlığı** ($A_1$ weight) denir:
$$ w_Q \le C \, w(x) \qquad \text{şu noktaların hemen hepsi için: } x \in Q . $$ {#eq:hwt-a1}
Böyle en küçük $C$, $[w]_{A_1}$ karakteristiğidir.
:::

$w \in A_1$ olsun. Merkezleri ve kenarları rasyonel olan küpler sayılabilir çokluktadır, dolayısıyla dışında @eq:hwt-a1 eşitsizliğinin bunların hepsi için geçerli olduğu sıfır ölçülü ortak bir küme vardır. $w_Q$'nun $Q$'ya göre sürekliliği gereğince eşitsizlik orada $x \in Q$ olan bütün açık küpler için geçerlidir. Bir yuvar, merkezi aynı ve kenarı yarıçapın iki katı olan küpün içindedir. Demek ki sıradaki sınırların birincisi hemen her yerde geçerlidir, ikincisi ise @eq:hwt-lower eşitsizliğinden çıkar:
$$ Mw \le \frac{2^n}{\omega_n} \, [w]_{A_1} \, w , \qquad\quad Mw \le C w \ \text{ (hemen her yerde) ise } \ [w]_{A_1} \le \omega_n n^{n/2} \, C . $$ {#eq:hwt-a1-maximal}

$w \in A_1$ ve $p > 1$ ise $Q$ üzerinde $v \le ([w]_{A_1} / w_Q)^{1/(p-1)}$'dir. Demek ki $A_1 \subseteq A_p$ ve $[w]_{A_p} \le [w]_{A_1}$'dir. Aynı biçimde $p < q$ için $A_p \subseteq A_q$'dur (@exr:hwt-nested).

::: example ex:hwt-log-weight ($A_1$'de bir logaritma)
Doğru üzerinde $w(x) = \max(1, \log \frac{1}{|x|})$ olsun. $Q$'nun uç noktaları $|a| \le b$ olan $a$ ve $b$ olsun. $w$ fonksiyonu $|x|$'e göre azalır, dolayısıyla $Q$ üzerinde $w \ge w(b)$'dir. $[0, c]$ üzerindeki ortalaması $c$'ye göre azalır. $a \ge 0$ ise $w_Q$ en çok $[0, b]$ üzerindeki ortalamadır. $a < 0$ ise $W(c) = \int_0^c w \, dx$ içbükeydir ve $W(|a|) + W(b) \le 2 W(\frac{|a| + b}{2})$'dir. Demek ki iki durumda da $w_Q$ en çok $[0, \frac b2]$ üzerindeki ortalamadır. $b \le \frac1e$ için bu ortalama $1 + \log \frac2b \le (2 + \log 2) \, w(b)$'dir. $b > \frac1e$ için en çok $1 + \log 2e = 2 + \log 2$'dir. Buradan $w \in A_1$ ve $[w]_{A_1} \le 2 + \log 2 < 2.7$'dir.
:::

::: theorem thm:hwt-coifman-rochberg (Maksimal fonksiyonların kuvvetleri) {lean="none: new; Mathlib has no classes of weights"}
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$, hemen her yerde $0$'a eşit bir fonksiyon olmasın ve hemen her yerde $Mf < \infty$ olsun. $0 < s < 1$ olsun. O zaman $(Mf)^s$ bir $A_1$ ağırlığıdır ve yalnızca $n$'ye bağlı bir $C$ ile $[(Mf)^s]_{A_1} \le \frac{C}{1 - s}$'dir.
:::

İspat $f$'yi $Q$'nun yakınındaki bir parçaya ve ondan uzaktaki bir parçaya ayırır. Yakın parça için $M$'nin $L^1$ üzerindeki zayıf sınırı yeter, çünkü $s < 1$'dir. Uzak parça için $M$'nin $Q$ üzerindeki değerleri neredeyse sabittir.

::: proof
$Q$, kenarı $\ell$ olan bir küp ve $x \in Q$ olsun. $f_1 = f 1_{3Q}$ ve $f_2 = f - f_1$ koyun. O zaman $Mf \le Mf_1 + Mf_2$'dir. $0 < s < 1$ olduğundan $(Mf)^s \le (Mf_1)^s + (Mf_2)^s$ de geçerlidir.

*Yakın parça.* @thm:ldiff-maximal-inequality gereğince $\lVert Mf_1 \rVert_{1,\infty} \le 3^n \lVert f_1 \rVert_1$'dir. $s < 1$ üsleriyle @prop:hmx-kolmogorov şunu verir:
$$ \frac{1}{|Q|} \int_Q (Mf_1)^s \, dy \le \frac{1}{1 - s} \Big( \frac{3^n}{|Q|} \int_{3Q} |f| \, dy \Big)^s . $$
$3Q$ küpü, merkezi $x$ ve yarıçapı $2 \sqrt n \, \ell$ olan kapalı yuvarın içindedir. Demek ki sağ taraf en çok $\frac{1}{1 - s} \big( 3^n \omega_n (2 \sqrt n)^n \, Mf(x) \big)^s$'dir.

*Uzak parça.* $y \in Q$ olsun ve $B_r(y)$, “içinde $f_2$ hemen her yerde $0$'dır” koşulunu sağlamayan bir yuvar olsun. O zaman $r > \ell$'dir, çünkü $3Q$, $Q$'ya uzaklığı $\ell$'nin altında olan bütün noktaları içerir. $|x - y| \le \sqrt n \, \ell \le \sqrt n \, r$ olduğundan $B_{(1 + \sqrt n) r}(x)$ yuvarı $B_r(y)$'yi içerir. Demek ki $|f_2|$'nin $B_r(y)$ üzerindeki ortalaması en çok $(1 + \sqrt n)^n Mf(x)$'tir. $r$ üzerinden supremum, bütün $y \in Q$ için $Mf_2(y) \le (1 + \sqrt n)^n Mf(x)$ verir.

*Toplam.* Her $x \in Q$ için $(Mf)^s$'nin $Q$ üzerindeki ortalaması en çok $\frac{C}{1 - s} (Mf(x))^s$'dir. Burada $c \ge 1$ sabitleri için $c^s \le c$'yi kullandık. Bir $x \in Q$ için $Mf(x) < \infty$ olduğundan ortalama sonludur ve $(Mf)^s$ yerel integrallenebilirdir. Her yerde pozitiftir, çünkü $f$, hemen her yerde $0$'a eşit olan bir fonksiyon değildir. Demek ki bir ağırlıktır ve @eq:hwt-a1 geçerlidir.
:::

Doğru üzerinde $f = 1_{[0, 1]}$ için teorem, $0 < s < 1$ iken $(1 + |x|)^{-s}$'nin bir $A_1$ ağırlığı olduğunu söyler, çünkü bu fonksiyon ile $(Mf)^s$'nin birbirine oranları sınırlıdır. $s = 1$ üssü olanaklı değildir: $\frac{1}{1 + |x|}$'in $[0, r]$ üzerindeki ortalaması $\frac{\log(1 + r)}{r}$'dir ve bu, büyük $r$ için en çok $\frac{C}{1 + r}$ değildir.

::: check chk:hwt-condition
1. $[5w]_{A_p}$, $[w]_{A_p}$ cinsinden nedir?
2. @eq:hwt-dual eşitliğini ve örneği kullanarak $[|x|^{-1/2}]_{A_2}$'yi bulun. Bu ağırlık $A_1$'de midir?
3. @thm:hwt-coifman-rochberg teoreminin ispatında $s = 1$ nerede başarısız olur?
:::
