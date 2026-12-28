---
title: "Alexandrov maksimum ilkesi"
source: content/N11-elliptic-equations/10-krylov-safonov/02-eks-abp.md
source_hash: "5b5e0d36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yukarıdan düzlemler

::: definition def:eks-contact (Üst temas kümesi)
$U \subset \mathbb{R}^n$ açık ve $u \colon U \to \mathbb{R}$ olsun. $u$'nun **üst temas kümesi** (upper contact set) şudur:
$$ \Gamma^+ = \big\{ y \in U : \text{şöyle bir vektör vardır: } p \in \mathbb{R}^n \text{ öyle ki } u(x) \le u(y) + p \cdot (x - y) \text{ , şunların hepsi için: } x \in U \big\} . $$ {#eq:eks-contact-set}
:::

$\Gamma^+$'nın bir noktasında bir düzlem grafiğe yukarıdan değer ve bütün grafiğin üstünde kalır (bir destek düzlemi). $U$ dışbükeyse bunlar, $u$'nun, üstündeki en küçük [[concave-function|içbükey fonksiyonla]] uyuştuğu noktalardır (@fig:eks-contact). $u$, $y \in \Gamma^+$ noktasında türevlenebilirse $u(x) - p \cdot x$'in $y$'de bir maksimumu vardır, dolayısıyla $p = \nabla u(y)$'dir. $u$, $y$'nin yakınında $C^2$ sınıfındansa $D^2 u(y) \le 0$ da olur ve bu, hiçbir özdeğerin pozitif olmadığı anlamına gelir.

::: figure fig:eks-contact {fig=n11-eks-contact width=0.9}
$(0, 1)$ üzerinde $u = 0.8 \sin \pi x + 0.33 \sin 5 \pi x - 0.25 \sin 2 \pi x$ fonksiyonu. Kesikli çizgi, $u$'nun üstündeki en küçük içbükey fonksiyondur. Grafiğin ve eksenin kalın parçaları üst temas kümesidir. İnce çizgi, bir değme noktasındaki teğettir.
:::

Alexandrov'un fikri, tepesi yüksek bir fonksiyonun birçok değme noktası olması gerektiğidir, çünkü birçok düzlem onun üzerinde durur.

::: lemma lem:eks-contact (Düzlemlerin eğimleri)
$U$ sınırlı, açık ve çapı $d$ olsun ve $u \in C(\bar U) \cap C^1(U)$ olsun. $m \ge 0$ olsun, $\partial U$ üzerinde $u \le m$ olsun ve $M = \max_{\bar U} u - m > 0$ olduğunu varsayın. O zaman
$$ B_{M/d}(0) \subset \nabla u \big( \{ y \in \Gamma^+ : u(y) > m \} \big) . $$ {#eq:eks-slopes}
:::

::: proof
$x_0 \in U$ ile $u(x_0) = m + M$ olsun ve $|p| < \frac Md$ olsun. $v(x) = u(x) - p \cdot (x - x_0)$ fonksiyonunun $\bar U$ üzerinde bir $y$ noktasında bir maksimumu vardır. Şu geçerlidir:
$$ u(y) = v(y) + p \cdot (y - x_0) \ge v(x_0) - |p| \, d > m + M - M = m . $$
Demek ki $y \notin \partial U$'dur. $U$'da $v(x) \le v(y)$ eşitsizliği $u(x) \le u(y) + p \cdot (x - y)$ der. Demek ki $y \in \Gamma^+$ ve $\nabla u(y) = p$'dir.
:::

Bir resimle: eğimi küçük bir $p$ olan bir düzlem alın, grafiğin çok üstünden başlayın ve onu indirin. Grafiğe ilk kez $U$'nun bir noktasının üzerinde değer, sınırın üzerinde değil, çünkü eğim kenara kadar inmek için fazla küçüktür.

## Eğimlerin hacmi

@eq:eks-slopes kapsamasının sol tarafının hacmi $\omega_n (M/d)^n$'dir. Sağ taraf bir kümenin $\nabla u$ dönüşümü altındaki görüntüsüdür. Bir görüntü ne kadar büyük olabilir?

$\varphi \in C^1(U; \mathbb{R}^n)$, ölçülebilir bir $E \subseteq U$ kümesi ve sürekli bir $g \colon \mathbb{R}^n \to [0, \infty)$ fonksiyonu için
$$ \int_{\varphi(E)} g(p) \, dp \le \int_E g(\varphi(x)) \, |\det D\varphi(x)| \, dx . $$ {#eq:eks-area}
Bunu görmek için $U_0 = \{ \det D\varphi \ne 0 \}$ olsun. @thm:cvar-sard gereğince $U_0$ dışındaki noktaların görüntüsünün ölçüsü $0$'dır. @thm:inverse-function gereğince $U_0$'ın her noktasının, üzerinde $\varphi$'nin görüntüsü üzerine bir difeomorfizm olduğu bir yuvarı vardır ve böyle sayılabilir çoklukta $V_1, V_2, \dots$ yuvarı $U_0$'ı örter. $E \cap U_0$'ı ayrık ölçülebilir $E_k \subset V_k$ parçalarına bölün. Her parça üzerinde @thm:cvar-change-of-variables eşitlik verir ve $\varphi(E)$, sıfır ölçülü bir küme farkıyla, görüntülerin birleşimidir. Görüntüler @cor:cvar-c1-measurable gereğince ölçülebilirdir. Örtüşebilirler, dolayısıyla toplam yalnızca bir eşitsizlik verir.

@eq:eks-area eşitsizliğini $\varphi = \nabla u$ ve $D \varphi = D^2 u$ ile kullanırız. Denklem, determinant ile iz arasındaki bir eşitsizlikle işin içine girer. $A > 0$ ve $M \ge 0$ olan simetrik $A$ ve $M$ matrisleri için
$$ \det A \, \det M \le \Big( \frac{\operatorname{tr}(AM)}{n} \Big)^n . $$ {#eq:eks-det-trace}
Gerçekten de $A^{1/2} M A^{1/2} \ge 0$'ın determinantı $\det A \det M$, izi $\operatorname{tr}(AM)$'dir. Determinant özdeğerlerin çarpımı, iz ise toplamıdır ve geometrik ortalama en çok aritmetik ortalamadır.

::: theorem thm:eks-abp (Alexandrov maksimum ilkesi)
$U$ sınırlı, açık ve çapı $d$ olsun. $A$ ölçülebilir ve sınırları $a_0$ ve $a_1$ olsun ve $c \ge 0$ ölçülebilir olsun. $u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$ ve $f_+ \in L^n(U)$ olsun ve şu koşul sağlansın:
$$ -A : D^2 u + cu \le f \qquad \text{hemen her yerde, şurada: } U . $$ {#eq:eks-subsolution}
$m = \max_{\partial U} u_+$ olsun. O zaman
$$ \max_{\bar U} u \le m + C_n \, \frac{d}{a_0} \, \Big( \int_{\{ u > m \}} f_+^n \, dx \Big)^{1/n} , \qquad C_n = \frac{1}{n \, \omega_n^{1/n}} . $$ {#eq:eks-abp}
$u$, $U$'da $C^2$ sınıfındansa $\{ y \in \Gamma^+ : u(y) > m \}$ üzerinden integral almak yeterlidir.
:::

Bu, Bakelman ve Pucci'nin adlarıyla da anılan **Alexandrov maksimum ilkesi**dir (Alexandrov maximum principle). Sınırda ne $a_1$'den ne de $A$'nın süreklilik modülünden bir iz vardır, çünkü ispat $A$'yı hiçbir zaman iki noktada karşılaştırmaz.

::: proof
$M = \max u - m > 0$ olsun, çünkü değilse gösterilecek bir şey yoktur. $u > m \ge 0$ olan yerde $cu \ge 0$'dır, dolayısıyla orada $-A : D^2 u \le f_+$'dır.

*$C^2$ sınıfından fonksiyonlar.* $E = \{ y \in \Gamma^+ : u(y) > m \}$ olsun. Bu küme ölçülebilirdir, çünkü $\Gamma^+$, $U$'da kapalıdır: $U$'da $p_k = \nabla u(y_k)$ eğimleriyle $y_k \to y$ ise $p_k \to \nabla u(y)$'dir ve eşitsizlikler limite geçer. $E$ üzerinde $-D^2 u$ matrisi $\ge 0$'dır. @lem:eks-contact, $g = 1$ ile @eq:eks-area ve $\det A \ge a_0^n$ ile @eq:eks-det-trace gereğince
$$ \omega_n \Big( \frac Md \Big)^n \le \int_E |\det D^2 u| \, dx \le \int_E \frac{1}{\det A} \Big( \frac{-A : D^2 u}{n} \Big)^n dx \le \frac{1}{(n a_0)^n} \int_E f_+^n \, dx . $$ {#eq:eks-abp-chain}
$n$. mertebeden kökü alın.

*$U$'nun içinde $W^{2,n}$'deki fonksiyonlar.* $0 < \delta < \frac M4$ olsun. $K = \{ u \ge m + \delta \}$ kümesi $U$'nun kompakt bir alt kümesidir, çünkü $\partial U$ üzerinde $u \le m$'dir. $K \subset V \Subset U$ olan açık bir $V$ seçin. $u_\varepsilon = u * \rho_\varepsilon$ yumuşatılmış fonksiyonları $\bar V$ üzerinde düzgün olarak ve $W^{2,n}(V)$'de $u$'ya yakınsar (@prop:esb-local-approximation). $\varepsilon$'u, $\bar V$ üzerinde $|u_\varepsilon - u| \le \delta$ olacak kadar küçük alın. $\partial V$ üzerinde $u < m + \delta$'dır, dolayısıyla $u_\varepsilon \le m + 2\delta$'dır. $u$'nun maksimumu $K$'dedir, dolayısıyla $\max_{\bar V} u_\varepsilon - (m + 2\delta) \ge M - 3\delta > 0$'dır. Birinci parçayı, $m$'nin yerine $m + 2\delta$ koyarak, çapı en çok $d$ olan $V$'de $u_\varepsilon$ için kullanırız. Yeni $E_\varepsilon$ kümesinin noktalarında $u_\varepsilon > m + 2\delta$'dır, dolayısıyla $u > m + \delta$'dır. Demek ki $E_\varepsilon$ üzerinde hemen her yerde, $C = \sqrt n \, a_1$ ile, şu geçerlidir:
$$ 0 \le -A : D^2 u_\varepsilon \le f_+ + |A : D^2 (u - u_\varepsilon)| \le f_+ + C \, |D^2 u - D^2 u_\varepsilon| $$
Şimdi @eq:eks-abp-chain ve Minkowski eşitsizliği şunu verir:
$$ \omega_n^{1/n} \, \frac{M - 3\delta}{d} \le \frac{1}{n a_0} \Big( \lVert f_+ \rVert_{L^n(\{ u > m \})} + C \, \lVert D^2 u - D^2 u_\varepsilon \rVert_{L^n(V)} \Big) . $$
Önce $\varepsilon \to 0$, sonra $\delta \to 0$ alın.
:::

Son parça uzayın neden $W^{2,n}$ olduğunu gösterir: yumuşatmanın hatası $L^n$'de $0$'a gitmelidir. Neyin gerekmediğini de gösterir. $D^2 u$'nun sınıra kadar $L^n$'de olduğunu varsaymayız ve $U$'nun sınırı keyfîdir.

::: example ex:eks-ball (Yuvar)
$U = B_1$'de $u = 1 - |x|^2$ olsun. İçbükeydir, dolayısıyla her nokta bir değme noktasıdır. $\nabla u = -2x$ eğimleri, hacmi $2^n \omega_n$ olan $B_2$ yuvarını doldurur. Öte yandan $|\det D^2 u| = 2^n$'dir ve $B_1$ üzerindeki integral aynı sayıdır. @eq:eks-slopes yalnızca yarıçapı $\frac Md = \frac12$ olan yuvarı vadeder. Demek ki @eq:eks-abp bu fonksiyon için keskin değildir: $A = I$ ve $f = 2n$ ile sağ tarafı $C_n \cdot 2 \cdot 2n \, \omega_n^{1/n} = 4$'tür ve maksimum $1$'dir. Boyut $1$'de sabit yarıya indirilebilir (@exr:eks-one-dimension).
:::

İki maksimumu olan bir fonksiyon, temas kümesinde bir delik olabileceğini gösterir (@fig:eks-slopes).

::: figure fig:eks-slopes {fig=n11-eks-slopes width=0.9}
Birim diskteki $u = (1 - |x|^2)(1 + 2.2 \, x_1^2)$ fonksiyonunun iki maksimumu vardır. (a) Üst temas kümesi, hiçbir düzlemin yukarıdan değmediği beyaz elips çıkarıldığında kalan disktir. İki ton, onun sol ve sağ yarısını gösterir. (b) İki yarıdaki $\nabla u$ eğimleri, aynı tonlarla. Küçük çemberin yarıçapı @lem:eks-contact lemmasındaki $\frac Md$'dir.
:::

::: example ex:eks-bumps (Küçük bir üsle sınır yoktur)
$f$'nin başka bir normu $L^n$ normunun yerini alabilir mi? $0 \le \varphi \le 1$ ve $\varphi(0) = 1$ ile $\varphi \in C_c^\infty(B_1)$ olsun ve $u_\varepsilon(x) = \varphi(x / \varepsilon)$ olsun. O zaman $\max u_\varepsilon = 1$'dir, ama
$$ \lVert \Delta u_\varepsilon \rVert_{L^p(B_1)} = \varepsilon^{\frac np - 2} \, \lVert \Delta \varphi \rVert_{L^p(B_1)} \to 0 \qquad \text{şunun için: } p < \tfrac n2 . $$
Demek ki Laplace operatörü için bile $p < \frac n2$ ile bir sınır yoktur. $-\Delta$ için her $p > \frac n2$ yeterlidir, çünkü o zaman $W^{2,p}$, $C(\bar U)$'nun içindedir (@thm:esm-embedding ve @thm:ecz-solvability). $A$'ya yalnızca $a_0$ ve $a_1$ aracılığıyla bağlı bir sabit için üs, $n$'den sabit bir miktar küçük olamaz: $\frac{a_1}{a_0}$ büyükse @prop:eks-nonuniqueness her $p < n$'yi dışlar.
:::

## Bir sürüklenmeyle

::: proposition prop:eks-abp-drift (Sınırlı sürüklenme)
$U$, $A$, $c$, $u$ ve $m$, @thm:eks-abp teoremindeki gibi olsun, $b \colon U \to \mathbb{R}^n$ ölçülebilir ve sınırlı olsun ve $f_+ \in L^n(U)$ ile $U$'da hemen her yerde $-A : D^2 u + b \cdot \nabla u + cu \le f$ olsun. O zaman
$$ \max_{\bar U} u \le m + C d \, \lVert f_+ \rVert_{L^n(U)} , $$ {#eq:eks-abp-drift}
burada $C$ yalnızca $n$, $a_0$ ve $\lVert b \rVert_{L^n(U)}$'ya bağlıdır.
:::

İspat @exr:eks-drift alıştırmasıdır. $g(p) = (|p|^n + \mu^n)^{-1}$ ile @eq:eks-area eşitsizliğini kullanır. Bu ağırlık büyük eğimleri ucuzlatır ve @eq:eks-area eşitsizliğinin genel biçimi burada işe yarar.

::: check chk:eks-abp
1. $B_1$'de $u(x) = |x|^2$ için ve $u(x) = x_1$ için $\Gamma^+$'yı bulun.
2. @thm:eks-abp teoreminin ispatı $c \ge 0$'ı nerede kullanır?
3. $-A : D^2 u + cu \ge f$ ise $u$'nun bir alt sınırını elde etmek için @thm:eks-abp teoremini $-u$ için kullanın.
4. $\partial U$ üzerinde $u = 0$ ile $-A : D^2 u \le f$ olsun ve $f \le 1$ ile yalnızca bir $E$ kümesi üzerinde $f > 0$ olsun. $u$'yu $|E|$ ile sınırlayın.
:::
