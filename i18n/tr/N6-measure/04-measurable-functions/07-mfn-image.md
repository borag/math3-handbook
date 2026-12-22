---
title: Görüntü ölçüleri
source: content/N6-measure/04-measurable-functions/07-mfn-image.md
source_hash: "b56eaa72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ölçülebilir bir dönüşüm, bir ölçüyü bir uzaydan başka bir uzaya taşır. Yeni uzaydaki bir kümeyi, ters görüntüsünün ölçüsüyle ölçeriz. Bu kısım $[0, 1]$ üzerindeki kare dönüşümüyle başlar, sonra tanımı verir ve ölçülebilir bir fonksiyonun dağılım fonksiyonuyla biter.

## Kare dönüşümü

$[0, 1]$ üzerinde $T(x) = x^2$ olsun ve $[0, 1]$ üzerinde Lebesgue ölçüsü $m$ alınsın. Bir $x$ noktasını düzgün biçimde rastgele seçin ve $y = x^2$ değerine bakın. $y$ nereye düşer? $0 \le t \le 1$ için şu eşitlik geçerlidir:
$$ \{ x \in [0, 1] : x^2 \le t \} = [0, \sqrt{t}] , $$
Dolayısıyla $y \le t$ koşulu, ölçüsü $\sqrt{t}$ olan bir kümede sağlanır. $[0, 1]$ içindeki Borel kümeleri $B \subseteq [0, 1]$ için $\nu(B) = m(T^{-1}(B))$ tanımlayın. O zaman $0 < a < b \le 1$ için şunu buluruz:
$$ \nu([a, b]) = \sqrt{b} - \sqrt{a} = \int_a^b \frac{dy}{2 \sqrt{y}} . $$
Yani $\nu$ ölçüsünün yoğunluğu $\frac{1}{2 \sqrt{y}}$'dir ve bu yoğunluk $0$ yakınında büyüktür. $[0, 1]$ aralığının dört çeyreği $[0, \frac{1}{16}]$, $[\frac{1}{16}, \frac14]$, $[\frac14, \frac{9}{16}]$ ve $[\frac{9}{16}, 1]$ aralıklarına gider. Bunların her birinin $\nu$-ölçüsü $\frac14$'tür ve ilki en kısadır. @fig:mfn-image bunu gösteriyor.

::: figure fig:mfn-image {fig=n6-mfn-image width=0.95}
Solda: $[0, 1]$ üzerinde $y = x^2$ grafiği. $x$ ekseninin dört çeyreği $y$ ekseninin dört aralığına gider ve her birinin $\nu$-ölçüsü $\frac14$'tür. Sağda: aynı dört aralıkla birlikte $\nu$'nün $\frac{1}{2\sqrt{y}}$ yoğunluğu. Eğrinin altındaki her şeridin alanı $\frac14$'tür.
:::

## Tanım

::: definition def:mfn-image (Görüntü ölçüsü)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı, $(Y, \mathcal{B})$ bir ölçülebilir uzay ve $T : X \to Y$ ölçülebilir bir dönüşüm olsun. $\mu$ ölçüsünün $T$ altındaki **görüntü ölçüsü** (image measure) şöyle tanımlanır:
$$ T_*\mu(B) = \mu(T^{-1}(B)), \qquad B \in \mathcal{B} . $$
Başka adları, $\mu$'nün ileri itilmişi ve $T$'nin dağılımıdır.
:::

$T$ ölçülebilir olduğu için $T^{-1}(B)$ kümesi $\mathcal{A}$ içindedir, dolayısıyla tanım anlamlıdır. Yukarıdaki örnekte $\nu = T_*m$'dir.

::: proposition prop:mfn-image-measure
@def:mfn-image içinde $T_*\mu$, $(Y, \mathcal{B})$ üzerinde bir ölçüdür ve $T_*\mu(Y) = \mu(X)$ olur. $S : Y \to Z$ ikinci bir ölçülebilir dönüşüm ise $(S \circ T)_*\mu = S_*(T_*\mu)$ olur.
:::

::: proof
Önce $T_*\mu(\varnothing) = \mu(\varnothing) = 0$ ve $T_*\mu(Y) = \mu(X)$ olur. $B_1, B_2, \dots$, $\mathcal{B}$ içinde ayrık kümeler ise ters görüntüleri de ayrıktır ve birleşimin ters görüntüsü, ters görüntülerin birleşimidir. Böylece şunu buluruz:
$$ T_*\mu\Big(\bigcup_n B_n\Big) = \mu\Big(\bigcup_n T^{-1}(B_n)\Big) = \sum_n \mu(T^{-1}(B_n)) = \sum_n T_*\mu(B_n) . $$
Son iddia için her $C$ kümesinde $(S \circ T)^{-1}(C) = T^{-1}(S^{-1}(C))$ olur.
:::

Lebesgue ölçüsü $m$ ile $\mathbb{R}$ üzerinde dört örnek verelim.

1. Öteleme. $T(x) = x + c$ olsun. O zaman $T^{-1}(B) = B - c$ olur ve @prop:omeas-translate-line gereğince $m(B - c) = m(B)$'dir. Yani $T_*m = m$: öteleme Lebesgue ölçüsünü değiştirmez.
2. Genişletme. $r \ne 0$ için $T(x) = r x$ olsun. O zaman $T^{-1}(B) = r^{-1} B$ olur, dolayısıyla $T_*m = |r|^{-1} m$'dir. $x \mapsto 2x$ dönüşümü kütleyi iki kat uzunluğa yayar, bu yüzden her küme yarı ölçü alır.
3. Sabit dönüşüm. Her $x$ için $T(x) = c$ ve $\mu$ herhangi bir ölçü ise $c \in B$ olduğunda $T^{-1}(B) = X$, olmadığında $T^{-1}(B) = \varnothing$ olur. Böylece $T_*\mu = \mu(X) \, \delta_c$ olur; bu, $c$ noktasındaki [[dirac-measure|Dirac ölçüsünün]] bir katıdır.
4. Kantil dönüşümü. $F$ bir dağılım fonksiyonu ve $G$ onun $(0, 1)$ üzerindeki kantil fonksiyonu olsun. @prop:omeas-quantile gereğince $G^{-1}(B)$ bir Borel kümesidir ve $m(G^{-1}(B)) = \mu_F(B)$ olur. Bu bölümün diliyle $G$ ölçülebilir bir dönüşümdür ve $G_*m = \mu_F$'dir. Yani $\mathbb{R}$ üzerindeki her Borel olasılığı, $(0, 1)$ üzerindeki Lebesgue ölçüsünün bir görüntüsüdür.

## Bir fonksiyonun dağılım fonksiyonu

$f$, $(X, \mathcal{A}, \mu)$ üzerinde ölçülebilir bir fonksiyon olsun. $f$'nin dağılım fonksiyonu şudur:
$$ \lambda_f(t) = \mu\{ x : |f(x)| > t \}, \qquad t \ge 0 . $$
Bu, $\mu$'nün $|f|$ altındaki görüntü ölçüsünün yarı doğrular üzerindeki değeridir: $\lambda_f(t) = |f|_*\mu((t, \infty])$. $\lambda_f$ fonksiyonu, $f$'nin nerede büyük olduğunu unutur ve yalnızca her düzey için, uzayın ne kadarında $|f|$'nin o düzeyin üstünde olduğunu tutar. Bölüm 7, $|f|$'nin integralini yalnızca $\lambda_f$'den hesaplayan katmanlı pasta formülünü ispatlar.

Bir örnek için $[0, 1]$ üzerinde $\mu = m$ olsun ve $f(x) = 2x$ ($[0, \frac12]$ üzerinde), $f(x) = 1$ ($[\frac12, \frac34]$ üzerinde) ve $f(x) = 4x - 2$ ($[\frac34, 1]$ üzerinde) alınsın. $0 \le t < 1$ için $f(x) > t$ koşulu ancak ve ancak $x > \frac{t}{2}$ ise sağlanır, dolayısıyla $\lambda_f(t) = 1 - \frac{t}{2}$ olur. $1 \le t < 2$ için $f(x) > t$ koşulu ancak ve ancak $x > \frac{t + 2}{4}$ ise sağlanır, dolayısıyla $\lambda_f(t) = \frac{2 - t}{4}$ olur. $t \ge 2$ için $\lambda_f(t) = 0$'dır. $t = 1$ noktasında değer $\frac12$'den $\frac14$'e düşer. Sıçramanın büyüklüğü $\frac14 = m\{f = 1\}$'dir, yani $f$'nin düz parçasının uzunluğudur. @fig:mfn-distribution, $f$ ve $\lambda_f$'yi gösteriyor.

::: figure fig:mfn-distribution {fig=n6-mfn-distribution width=0.95}
Solda: $[0, 1]$ üzerinde $f$ fonksiyonu; $[\frac12, \frac34]$ üzerinde $1$ yüksekliğinde düz bir parçası var. Sağda: dağılım fonksiyonu $\lambda_f(t) = m\{f > t\}$. Azalandır, sağdan süreklidir ve düz parçanın yüksekliği olan $t = 1$ noktasında $\frac14$ kadar aşağı sıçrar.
:::

::: proposition prop:mfn-distribution-function
$\lambda_f$ fonksiyonu $[0, \infty)$ üzerinde azalandır ve sağdan süreklidir. Bir $t_0$ için $\lambda_f(t_0) < \infty$ ise $t \to \infty$ iken $\lambda_f(t) \to \mu\{|f| = \infty\}$ olur.
:::

::: proof
$s < t$ ise $\{|f| > t\} \subseteq \{|f| > s\}$ olur, dolayısıyla $\lambda_f(t) \le \lambda_f(s)$'dir. $t$'yi sabitleyin. $n$ arttıkça $\{|f| > t + \frac1n\}$ kümeleri büyür ve birleşimleri $\{|f| > t\}$ olur. @thm:salg-continuity içindeki aşağıdan süreklilik gereğince $\lambda_f(t + \frac1n) \to \lambda_f(t)$ olur. $\lambda_f$ azalan olduğu için bu, sağdan sürekliliği verir. Son iddia için $n \ge t_0$ olan $\{|f| > n\}$ kümeleri küçülür, ilkinin ölçüsü sonludur ve kesişimleri $\{|f| = \infty\}$ olur. Yukarıdan süreklilik ispatı tamamlar.
:::

$\lambda_f$'nin sıçramaları $|f|$'nin düz parçalarından gelir: $\lambda_f$, $t$ noktasında ancak ve ancak $\mu\{|f| = t\} > 0$ ise sıçrar ve sıçrama $\mu\{|f| = t\}$ kadardır (@exr:mfn-distribution-jumps).

::: check chk:mfn-image
1. Lebesgue ölçüsüyle $[0, 1]$ üzerinde $T(x) = 2x$ olsun. $T_*m([0, 1])$ ve $T_*m([1, 2])$ değerlerini bulun.
2. $\mathbb{R}$ üzerinde $\mu = \delta_0 + \delta_1$ ve $T(x) = x^2 - x$ olsun. $T_*\mu$ ölçüsünü bulun.
3. Lebesgue ölçüsüyle $\mathbb{R}$ üzerinde $f = \mathbf{1}_{[0, 1]} + 2 \cdot \mathbf{1}_{[1, 4]}$ için $\lambda_f$ fonksiyonunu bulun.
:::
