---
title: "Ters Hölder"
source: content/N13-harmonic-analysis/09-weights/04-hwt-reverse-holder.md
source_hash: "43b9ab55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hölder eşitsizliği gereğince $w$'nin $Q$ üzerindeki ortalaması en çok $\big( \frac{1}{|Q|} \int_Q w^{1+\varepsilon} \, dx \big)^{1/(1+\varepsilon)}$'dur. Bir $A_p$ ağırlığı için ters yöndeki eşitsizlik bir sabitle, tek bir $\varepsilon > 0$ ve bütün küpler için geçerlidir. Buna $w$'nin **ters Hölder özelliği** (reverse Hölder property) denir.

::: theorem thm:hwt-reverse-holder (Ters Hölder eşitsizliği) {lean="none: new; the stopping argument is not in Mathlib"}
$1 \le p < \infty$ ve $w \in A_p$ olsun. $\eta = 1 - \frac{2^{-p}}{[w]_{A_p}}$ koyun ve $\varepsilon > 0$'ı $2^{(n+1) \varepsilon} = \eta^{-1/2}$ ile tanımlayın. O zaman her $Q$ küpü için
$$ \Big( \frac{1}{|Q|} \int_Q w^{1 + \varepsilon} \, dx \Big)^{1/(1 + \varepsilon)} \le D \, w_Q , \qquad D = 2^{p + 2} \, [w]_{A_p} . $$ {#eq:hwt-reverse-holder}
:::

İspat, $w$'nin $\alpha_k = 2^{(n+1)k} w_Q$ yüksekliklerindeki durma küplerini kullanır. Bunlar $Q$'da $U_0 \supseteq U_1 \supseteq \dots$ kümelerini doldurur. $U_k$'nin her küpünde $U_{k+1}$ kümesi $dx$ ölçüsünün en çok yarısını kaplar. @eq:hwt-share gereğince $w \, dx$ ölçüsünün en çok $\eta < 1$ payını kaplar. Demek ki $w(U_k)$, $\eta^k$ gibi azalır. $\varepsilon$ küçükse bu, $w^\varepsilon \approx \alpha_k^\varepsilon$'nun büyümesine üstün gelir (@fig:hwt-stopping).

::: figure fig:hwt-stopping {fig=n13-hwt-stopping width=0.95}
Birim karede, iki noktaya uzaklıkların kuvvetlerinin çarpımı olan bir ağırlık için durma küpleri. Daha iyi görülsün diye yükseklikler $\alpha_0 = w_Q$ ve $\alpha_1 = 3 w_Q$'dur. Solda: $U_0$'ın küpleri. Sağda: $U_0$'ın küpleri içinde $U_1$'in küpleri.
:::

::: proof
$\mathcal{D}(Q)$; $Q$'nun, onun $2^n$ alt küpünün, onların alt küplerinin ve böyle devam eden küplerin ailesi olsun. $k \ge 0$ için $U_k$, $\mathcal{D}(Q)$'da, üzerlerindeki $w$ ortalaması $\alpha_k$'nin üstünde olan maksimal $Q_1, Q_2, \dots$ küplerinin birleşimi olsun. $Q$ üzerindeki ortalama $\alpha_0$'dır, dolayısıyla $Q$ bunlardan biri değildir ve her $Q_j$'nin $\mathcal{D}(Q)$'da, ortalaması en çok $\alpha_k$ olan bir öncülü vardır. Buradan
$$ \alpha_k < w_{Q_j} \le 2^n \alpha_k . $$ {#eq:hwt-stopping}
@eq:hmx-stopping-outside içindeki gibi, $Q \setminus U_k$ üzerinde hemen her yerde $w \le \alpha_k$'dir.

*Tek bir adım.* $\alpha_{k+1}$ için bir $R$ durma küpünde $w_R > \alpha_k$'dir. Demek ki $R$, $U_k$'nin $Q_j$ küplerinden birinin içindedir. Sabit tutulan bir $j$ için $R \subseteq Q_j$ küpleri üzerinden toplam şunu verir:
$$ |Q_j \cap U_{k+1}| = \sum_R |R| \le \frac{1}{\alpha_{k+1}} \int_{Q_j} w \, dx \le \frac{2^n \alpha_k}{\alpha_{k+1}} \, |Q_j| = \frac12 |Q_j| . $$
$E = Q_j \setminus U_{k+1}$ olsun. O zaman $|E| \ge \frac12 |Q_j|$'dir ve @eq:hwt-share, $w(E) \ge \frac{2^{-p}}{[w]_{A_p}} \, w(Q_j)$ verir. Demek ki $w(Q_j \cap U_{k+1}) \le \eta \, w(Q_j)$'dir. $j$ üzerinden toplarız. Tümevarımla, $k \ge 0$ için $|U_k| \le 2^{-k} |Q|$ ve $w(U_k) \le \eta^k \, w(Q)$'dur.

*Toplam.* $\bigcap_k U_k$ sıfır ölçülü bir kümedir. Hemen her yerde, $Q \setminus U_0$ üzerinde $w \le w_Q$ ve $U_k \setminus U_{k+1}$ üzerinde $w \le \alpha_{k+1}$'dir. Buradan
$$ \int_Q w^{1 + \varepsilon} \, dx \le w_Q^\varepsilon \, w(Q) + \sum_{k=0}^\infty \alpha_{k+1}^\varepsilon \, w(U_k) \le w_Q^\varepsilon \, w(Q) \Big( 1 + \sum_{k=0}^\infty 2^{(n+1)(k+1) \varepsilon} \eta^k \Big) . $$
$\varepsilon$'un seçimi gereğince son toplam $\eta^{-1/2} \sum_k \eta^{k/2} = \frac{\eta^{-1/2}}{1 - \eta^{1/2}} \le \frac{2 \eta^{-1/2}}{1 - \eta}$'dır. Burada $\frac{1}{1 - \eta} = 2^p [w]_{A_p}$'dir. $p \ge 1$ ve $[w]_{A_p} \ge 1$ olduğundan $\eta \ge \frac12$'dir. Demek ki parantez en çok $1 + 2 \sqrt2 \cdot 2^p [w]_{A_p} \le 4 \cdot 2^p [w]_{A_p} = D$'dir. $|Q|$'ya böler ve $w^{1 + \varepsilon}$'un ortalamasının en çok $D \, w_Q^{1 + \varepsilon}$ olduğunu buluruz. $D \ge 1$ olduğundan $1 + \varepsilon$'uncu dereceden kök @eq:hwt-reverse-holder eşitsizliğini verir.
:::

Sınır açıkça verilen bir seridir, dolayısıyla sonsuz olabilecek bir integrali hiç çıkarmayız. İspat @eq:hwt-share eşitsizliğini yalnızca $|E| \ge \frac12 |Q|$ olan kümeler için kullanır. $\eta$, $\varepsilon$ ve $D$'de $[w]_{A_p}$'nin yerine daha büyük bir $A$ sayısı koyarsak ispat yine geçerlidir. Demek ki $\varepsilon$ ve $D$ yalnızca $n$'ye, $p$'ye ve $[w]_{A_p}$'nin bir üst sınırına bağlıdır. Sonraki bütün sabitlerin de bu özelliği vardır.

## Muckenhoupt teoremi

::: theorem thm:hwt-muckenhoupt (Muckenhoupt teoremi) {lean="none: new; Mathlib has no weighted bound of a maximal function"}
$1 < p < \infty$ ve $w$ bir ağırlık olsun.

1. $w \in A_p$ ise $1 < q < p$ ve $w \in A_q$ olan bir $q$ vardır.
2. Ancak ve ancak $w \in A_p$ ise öyle bir $C$ sabiti vardır ki bütün $f \in L^p(w)$ için $\lVert Mf \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)}$'dir.

$w \in A_p$ için $q$'yu, $[w]_{A_q}$'nun bir sınırını ve $C$'yi, yalnızca $n$'ye, $p$'ye ve $[w]_{A_p}$'nin bir üst sınırına bağlı olacak biçimde seçebiliriz.
:::

::: proof
*Madde 1.* @eq:hwt-dual gereğince $v = w^{1 - p'}$ dual ağırlığı $A_{p'}$'dedir. $\varepsilon$ ve $D$, $v$ ve $p'$ için @thm:hwt-reverse-holder teoreminin sayıları olsun. $q$'yu $q - 1 = \frac{p - 1}{1 + \varepsilon}$ ile tanımlayın. O zaman $1 < q < p$ ve $w^{-1/(q-1)} = w^{-(1 + \varepsilon)/(p - 1)} = v^{1 + \varepsilon}$'dur. Demek ki her küp için
$$ w_Q \Big( \frac{1}{|Q|} \int_Q w^{-1/(q-1)} \, dx \Big)^{q-1} = w_Q \Big( \frac{1}{|Q|} \int_Q v^{1 + \varepsilon} \, dx \Big)^{(p-1)/(1 + \varepsilon)} \le D^{p-1} \, w_Q \, (v_Q)^{p-1} . $$
Buradan $[w]_{A_q} \le D^{p-1} [w]_{A_p}$'dir.

*Madde 2.* $M$, $L^p(w)$ üzerinde sınırlıysa Markov eşitsizliği @eq:hwt-weak eşitsizliğini verir ve @thm:hwt-weak gereğince $w \in A_p$'dir. Şimdi $w \in A_p$ olsun ve $q$, 1. maddedeki gibi olsun. @thm:hwt-weak gereğince $M$, $w \, dx$ ölçüsü için zayıf $(q, q)$ tiplidir. Ayrıca $\lVert Mf \rVert_\infty \le \lVert f \rVert_\infty$ ve $L^\infty(w) = L^\infty$'dur. $M$ operatörü, değerlerinin hemen her yerde sonlu olduğu $L^q(w) + L^\infty(w)$ üzerinde alt doğrusaldır. Demek ki @thm:hip-marcinkiewicz, $L^p(w)$ üzerindeki sınırı verir.
:::

$w$ bir $A_p$'deyse 1. madde gereğince böyle bütün $p$'lerin kümesi açık bir $(p_0, \infty)$ aralığı ya da, $1$'i içeriyorsa, $[1, \infty)$ aralığıdır.

## $A_\infty$ sınıfı ve ikiye katlama

::: definition def:hwt-a-infinity ($A_\infty$ ağırlığı) {lean="none: new; Mathlib has no classes of weights"}
Bir ağırlık, $1 \le p < \infty$ olan bir $p$ için $A_p$'deyse ona bir **$A_\infty$ ağırlığı** ($A_\infty$ weight) denir (@fig:hwt-classes).
:::

::: figure fig:hwt-classes {fig=n13-hwt-classes width=0.8}
Doğru üzerindeki ağırlıkların $A_1 \subset A_2 \subset A_\infty$ sınıfları, her parçada birer ağırlıkla. $e^x$ ağırlığı bunların hiçbirinde değildir.
:::

@eq:hwt-share gereğince $Q$'da ağırlığı küçük olan bir $E$ kümesinin $Q$'daki payı küçüktür. Ters Hölder eşitsizliği öteki yönü verir. $E \subseteq Q$ ve $\theta = \frac{\varepsilon}{1 + \varepsilon}$ için, $\frac1\theta$ ve $1 + \varepsilon$ üsleriyle Hölder eşitsizliği $w(E) \le |E|^\theta \big( \int_Q w^{1 + \varepsilon} \, dx \big)^{1/(1+\varepsilon)}$ verir. Demek ki @eq:hwt-reverse-holder içindeki $D$ ile
$$ \frac{w(E)}{w(Q)} \le D \Big( \frac{|E|}{|Q|} \Big)^\theta \qquad (E \subseteq Q \text{ ölçülebilir}) . $$ {#eq:hwt-a-infinity}
Her $A_\infty$ ağırlığı bunu bir $D \ge 1$ ve bir $\theta > 0$ ile sağlar. Tersine, @eq:hwt-a-infinity eşitsizliğini bütün küpler için, sabit tutulan $D$ ve $\theta > 0$ ile sağlayan bir ağırlık bir $A_\infty$ ağırlığıdır. Bunu kullanmayız; ispatı [@stein1993, Bölüm V] içindedir.

::: definition def:hwt-doubling (İkiye katlama ölçüsü) {lean="none: Mathlib has IsUnifLocDoublingMeasure, which asks for the bound at small radii only"}
$\mathbb{R}^n$ üzerindeki bir $\mu \ne 0$ Radon ölçüsü için, öyle bir $C$ sabiti varsa ki bütün $Q$ küpleri için $\mu(2Q) \le C \mu(Q)$ olsun, $\mu$'ye bir **ikiye katlama ölçüsü** (doubling measure) denir.
:::

$w \in A_p$ olsun. O zaman $Q \subset 2Q$ için @eq:hwt-share, $w(2Q) \le 2^{np} [w]_{A_p} w(Q)$ verir. Demek ki her $A_\infty$ ağırlığı için $w \, dx$ bir ikiye katlama ölçüsüdür.

::: example ex:hwt-exponential ($e^x$ ağırlığı)
$Q = [c - r, c + r]$ ve $w = e^x$ olsun. O zaman $w(Q) = e^c (e^r - e^{-r})$ ve $\frac{w(2Q)}{w(Q)} = \frac{e^{2r} - e^{-2r}}{e^r - e^{-r}} = e^r + e^{-r}$'dir. Bunun $r \to \infty$ için bir sınırı yoktur. Demek ki $e^x \, dx$ bir ikiye katlama ölçüsü değildir ve $e^x$ hiçbir $A_p$ sınıfında değildir.
:::

İkiye katlama ölçüsü olmak $A_p$ için yetmez: Fefferman ve Muckenhoupt, hiçbir $A_p$'de olmayan ama ölçüsü bir ikiye katlama ölçüsü olan ağırlıklar buldular [@feffermanmuckenhoupt1974].

Eliptik denklemlerin çözümlerinin gradyanları, sağda daha büyük küplerle, benzer bir eşitsizlik sağlar ve Gehring lemması daha yüksek bir üs verir (N11, Bölüm 7).

::: check chk:hwt-reverse-holder
1. Doğru üzerinde $w = |x|^{-1/2}$ fonksiyonu $A_1$'dedir. Ters Hölder eşitsizliği hangi $\varepsilon$'lar için geçerli olabilir?
2. @thm:hwt-reverse-holder teoreminin ispatında $\alpha_k$'de neden $2^{nk}$'yi değil de $2^{(n+1)k}$'yi alırız?
3. Doğru üzerinde $w \in A_3$ olsun. $M$, $L^4(w)$ üzerinde sınırlı mıdır? $L^{2.9}(w)$ üzerinde sınırlı mıdır?
:::
