---
title: "Dyadik küpler"
source: content/N13-harmonic-analysis/01-maximal-function/02-hmx-dyadic.md
source_hash: "976dc591"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki yuvar birçok biçimde örtüşebilir ve bu yüzden N6 Vitali'nin örtme lemmasına ihtiyaç duydu. Şimdi hiçbir zaman kısmen örtüşmeyen küpler seçiyoruz. O zaman bir ortalamanın yüksek olduğu en büyük küpler kendiliğinden ayrıktır.

$k$ bir tam sayı olsun. $k$'inci kuşağın küpleri, $j \in \mathbb{Z}^n$ olmak üzere $2^{-k} ( j + [0, 1)^n )$'dir. Kenarları $2^{-k}$'dir, dolayısıyla daha büyük bir $k$ daha küçük küpler demektir. Herhangi bir kuşağın bir küpüne **dyadik küp** (dyadic cube) denir. $k$'inci kuşağın bütün küplerinin kümesi için $\mathcal{D}_k$, bütün dyadik küplerin kümesi için $\mathcal{D}$ yazın.

::: proposition prop:hmx-dyadic-cubes (Dyadik küpler)
1. Her $k$ için $\mathcal{D}_k$'nin küpleri ayrıktır ve birleşimleri $\mathbb{R}^n$'dir.
2. $\mathcal{D}_k$'nin her küpü, $\mathcal{D}_{k-1}$'in tek bir küpünün, öncülünün içindedir. Bir küp, öncülü olduğu $2^n$ küpün, alt küplerinin ayrık birleşimidir.
3. İki dyadik küp ayrıktır ya da biri ötekinin içindedir.
4. $\mathcal{F} \subseteq \mathcal{D}$, küplerinin kenarları sınırlı olan bir aile olsun. $\mathcal{F}$'nin her küpü, $\mathcal{F}$'nin maksimal bir küpünün, yani $\mathcal{F}$'nin başka hiçbir küpünün içinde olmayan bir küpün içindedir. Maksimal küpler ayrıktır ve birleşimleri $\mathcal{F}$'nin birleşimidir.
:::

::: proof
$x$ noktasının $2^{-k}(j + [0, 1)^n)$'de olması, ancak ve ancak her $i$ için $j_i$, $2^k x_i$'nin tam kısmı ise geçerlidir. Bu, 1. maddedir. $l_i$, $j_i / 2$'nin tam kısmı olmak üzere, $2^{-k}[j_i, j_i + 1)$ aralığı $2^{-k+1}[l_i, l_i + 1)$'in içindedir ve o aralığın iki yarısından biridir. Bu, 2. maddeyi verir.

3\. madde için $l \le k$ ile $Q \in \mathcal{D}_k$ ve $Q' \in \mathcal{D}_l$ olsun. 2. madde gereğince $Q$, yalnız bir $Q'' \in \mathcal{D}_l$ küpünün içindedir. 1. madde gereğince $Q'' = Q'$ ya da $Q'' \cap Q' = \emptyset$'dir. 4. madde için: verilen bir $Q \in \mathcal{F}$'yi içeren ve kenarı sınırın altında olan yalnızca sonlu sayıda dyadik küp vardır. Bunların $\mathcal{F}$'de olan en büyüğü maksimaldir. İki maksimal küp 3. madde gereğince ayrıktır.
:::

::: lean prop:hmx-dyadic-cubes
:::

## Maksimal fonksiyon

$\mu$, $\mathbb{R}^n$ üzerinde bir [[radon-measure|Radon ölçüsü]] olsun. Bir dyadik küpün kapanışı kompakttır, dolayısıyla ölçüsü sonludur. $f$, $\mu$ için her sınırlı küme üzerinde integrallenebilir olan bir Borel fonksiyonuysa $f \in L^1_{\mathrm{loc}}(\mu)$ yazarız.

::: definition def:hmx-dyadic-maximal (Dyadik maksimal fonksiyon)
$f \in L^1_{\mathrm{loc}}(\mu)$ olsun. $\mu$ ölçüsü için $f$'nin **dyadik maksimal fonksiyon**u (dyadic maximal function) şudur:
$$ M_d^\mu f(x) = \sup_{Q \ni x} \frac{1}{\mu(Q)} \int_Q |f| \, d\mu , $$ {#eq:hmx-dyadic-maximal}
burada $Q$, $x \in Q$ ve $\mu(Q) > 0$ olan dyadik küpleri dolaşır. Lebesgue ölçüsü için $M_d f$ yazarız. Böyle bir küp yoksa değer $0$'dır.
:::

::: lean def:hmx-dyadic-maximal
:::

Doğru üzerinde $f = 1_{[0, 1)}$ için, $k \ge 1$ ile $2^{k-1} \le x < 2^k$ olsun. $x$'i içeren ve blokla kesişen en küçük dyadik aralık $[0, 2^k)$'dır. Demek ki orada $M_d f(x) = 2^{-k}$'dir; bu, $\frac{1}{2x}$ ile $\frac1x$ arasında bir sayıdır. $x < 0$ için hiçbir dyadik aralık hem $x$'i içerip hem de blokla kesişmez, dolayısıyla $M_d f(x) = 0$'dır, oysa $Mf(x) = \frac{1}{2(1 - x)}$'tir.

Demek ki her noktada $Mf \le C M_d f$ olan bir $C$ sabiti yoktur. Kısım 1.4, iki fonksiyonun büyük olduğu kümelerin büyüklüklerini karşılaştırır.

## Zayıf sınır ve $L^p$ sınırı

Bir $\alpha$ yüksekliğini sabit tutalım. $|f|$'nin ortalamasının $\alpha$'nın üstünde olduğu en büyük dyadik küpler ayrıktır ve $M_d^\mu f > \alpha$ olan kümeyi doldururlar. Bu küpler üzerinden bir toplam, hiç kayıp olmadan, zayıf sınırı verir.

Bir kuvvetin integrali için katmanlı pasta formülünü kullanırız. $\mu$ σ-sonlu, $g \ge 0$ ölçülebilir ve $0 < p < \infty$ olsun. $\int g^p \, d\mu = \int_0^\infty \mu\{g^p > t\} \, dt$ (@prop:fub-layer-cake) içinde $t = \alpha^p$ koyun. Bu şunu verir:
$$ \int g^p \, d\mu = p \int_0^\infty \alpha^{p-1} \mu\{g > \alpha\} \, d\alpha . $$ {#eq:hmx-layer-cake}

::: theorem thm:hmx-dyadic (Dyadik maksimal teorem) {lean="none: this library has the dyadic maximal function, but not its bounds"}
$\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü olsun.

1. $f \in L^1_{\mathrm{loc}}(\mu)$ ve $\alpha > 0$ için
$$ \mu\{M_d^\mu f > \alpha\} \le \frac1\alpha \int_{\{M_d^\mu f > \alpha\}} |f| \, d\mu . $$ {#eq:hmx-dyadic-weak}
Özellikle $\mu\{M_d^\mu f > \alpha\} \le \frac1\alpha \lVert f \rVert_{L^1(\mu)}$'dür.
2. $1 < p \le \infty$ ve $f \in L^p(\mu)$ için
$$ \lVert M_d^\mu f \rVert_{L^p(\mu)} \le p' \, \lVert f \rVert_{L^p(\mu)} , \qquad p' = \frac{p}{p - 1} . $$ {#eq:hmx-dyadic-lp}
:::

::: proof
*Madde 1.* En büyük bir küp olmayabilir, bu yüzden önce kenarları sınırlarız. $N \ge 1$ için $\mathcal{F}_N$, kenarı en çok $2^N$ olan, $\mu(Q) > 0$ ve $\int_Q |f| \, d\mu > \alpha \mu(Q)$'yu sağlayan $Q$ dyadik küplerinin ailesi, $E_N$ de onun birleşimi olsun. @prop:hmx-dyadic-cubes gereğince $\mathcal{F}_N$'nin $Q_1, Q_2, \dots$ maksimal küpleri ayrıktır ve birleşimleri $E_N$'dir. Demek ki
$$ \mu(E_N) = \sum_j \mu(Q_j) \le \frac1\alpha \sum_j \int_{Q_j} |f| \, d\mu = \frac1\alpha \int_{E_N} |f| \, d\mu . $$
$E_N$ kümeleri $N$ ile büyür ve birleşimleri $\{M_d^\mu f > \alpha\}$'dır. Bu küme, küplerin sayılabilir bir birleşimidir, dolayısıyla $M_d^\mu f$ bir Borel fonksiyonudur. Şimdi $N \to \infty$ olsun. Monoton yakınsaklık gereğince iki taraf da yakınsar.

*Madde 2.* $p = \infty$ için $|f|$'nin her ortalaması en çok $\lVert f \rVert_\infty$'dur ve $p' = 1$'dir. $1 < p < \infty$ olsun ve $g = M_d^\mu f$ yazın. Önce $f \in L^1(\mu) \cap L^p(\mu)$ olduğunu varsayın. $A > 0$ için $g_A = \min(g, A)$ olsun. O zaman $\{g_A > \alpha\}$, $\alpha < A$ için $\{g > \alpha\}$'dır ve $\alpha \ge A$ için boştur. @eq:hmx-layer-cake, 1. madde ve Tonelli teoremi gereğince
$$ \begin{aligned} \int g_A^p \, d\mu &= p \int_0^A \alpha^{p-1} \mu\{g > \alpha\} \, d\alpha \le p \int_0^A \alpha^{p-2} \int_{\{g > \alpha\}} |f| \, d\mu \, d\alpha \\ &= p \int |f| \int_0^{g_A} \alpha^{p-2} \, d\alpha \, d\mu = p' \int |f| \, g_A^{p-1} \, d\mu . \end{aligned} $$
Hölder eşitsizliği gereğince son integral en çok $\lVert f \rVert_p \lVert g_A \rVert_p^{p-1}$'dir. $\lVert g_A \rVert_p$ normu sonludur, çünkü zayıf sınır $\int g_A^p \, d\mu \le p \int_0^A \alpha^{p-2} \lVert f \rVert_1 \, d\alpha < \infty$ verir. Norm $0$ ise ispatlanacak bir şey yoktur. Değilse $\lVert g_A \rVert_p^{p-1}$'e bölebiliriz. Demek ki $\lVert g_A \rVert_p \le p' \lVert f \rVert_p$'dir ve monoton yakınsaklıkla $A \to \infty$ iddiayı verir.

Genel bir $f \in L^p(\mu)$ için $f_i = |f| \, 1_{B_i(0)}$ olsun. $\mu(B_i(0)) < \infty$ olduğundan Hölder eşitsizliği $f_i \in L^1(\mu)$ olduğunu gösterir. $f_i$'ler büyüyerek $|f|$'ye yakınsar. Demek ki onların her küp üzerindeki ortalamaları $|f|$'nin ortalamasına, $M_d^\mu f_i$ de $M_d^\mu f$'ye büyüyerek yakınsar. Monoton yakınsaklık sınırı taşır.
:::

1\. maddedeki $1$ sabiti, $f = 1_{[0, 1)}$'in $\alpha \to 1$ için gösterdiği gibi, olabilecek en iyisidir. $p'$ sabiti $p \to 1$ için $\frac{1}{p - 1}$ gibi büyür ve @exr:hmx-dyadic-constant gereğince bundan kaçınılamaz.

## Durma küpleri

Maksimal küplerin Lebesgue ölçüsü için bir özelliği daha vardır. $f \in L^1(\mathbb{R}^n)$ olsun. $|f|$'nin bir $Q$ küpü üzerindeki ortalaması en çok $\lVert f \rVert_1 / |Q|$'dur, dolayısıyla ortalaması $\alpha$'nın üstünde olan küplerin kenarları sınırlıdır ve maksimal olanlar vardır. Bunlara $f$'nin $\alpha$ yüksekliğindeki durma küpleri deriz: büyük küplerden alt küplerine inerken, ortalama ilk kez $\alpha$'nın üstüne çıktığında dururuz. Bir $Q$ durma küpünün $Q'$ öncülünün ortalaması en çok $\alpha$'dır ve $|Q'| = 2^n |Q|$'dur. Demek ki
$$ \alpha < \frac{1}{|Q|} \int_Q |f| \, dx \le 2^n \alpha . $$ {#eq:hmx-stopping}
Durma küplerinin dışındaki bir noktayı içeren bir dyadik küpün ortalaması en çok $\alpha$'dır. $x$'i içeren küpler $x$'e iyi biçimde büzülür (@prop:ldiff-nicely), dolayısıyla orada
$$ |f(x)| \le \alpha \qquad \text{durma küplerinin dışındaki hemen her } x \text{ için.} $$ {#eq:hmx-stopping-outside}
@fig:hmx-dyadic içinde, daha büyük yüksekliğin küpleri daha küçük yüksekliğin küplerinin içindedir.

::: figure fig:hmx-dyadic {fig=n13-hmx-dyadic width=0.95}
$[0, 1)^2$ üzerinde, $1024$ küçük kare üzerinde sabit olan bir fonksiyon (solda, daha büyük olduğu yerde daha koyu) ve durma küpleri. $1$ yüksekliğinde $15$, $2$ yüksekliğinde $22$ tane vardır. Her birinin üzerindeki ortalama $\alpha$'nın üstünde ve en çok $4\alpha$'dır. Sağdaki kesikli kareler $1$ yüksekliğine ait olanlardır.
:::

::: check chk:hmx-dyadic
1. Hangi dyadik aralıklar $\frac13$ noktasını içerir ve kenarı en az $\frac14$, en çok $2$'dir?
2. $\mu$, doğru üzerinde, $0$'daki $1$ ve $\frac12$'deki $3$ kütlelerinin toplamı ve $f = 1_{\{0\}}$ olsun. $M_d^\mu f(0)$ ve $M_d^\mu f(\frac12)$'yi bulun.
3. @thm:hmx-dyadic teoreminin 2. maddesinin ispatı $p > 1$'i nerede kullanır?
:::
