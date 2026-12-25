---
title: "Alıştırmalar"
source: content/A10-homological-algebra/05-ext-tor/exercises.md
source_hash: "1d297ef0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:exto-table {level=1}
$(\mathbb{Z}/12, \mathbb{Z}/18)$, $(\mathbb{Z}/12, \mathbb{Z})$ ve $(\mathbb{Z}, \mathbb{Z}/12)$ çiftleri ve bütün $i$ için $\operatorname{Tor}_i^{\mathbb{Z}}$ ve $\operatorname{Ext}_{\mathbb{Z}}^i$'yi hesaplayın.
:::

::: exercise exr:exto-sums {level=1}
$M = \bigoplus_a M_a$, sağ modüllerin bir direkt toplamı olsun. $\operatorname{Tor}_i^R(M, N) \cong \bigoplus_a \operatorname{Tor}_i^R(M_a, N)$ olduğunu gösterin. Serbest bir $M$ modülü için $\operatorname{Tor}_i^R(M, N)$ nedir?
:::

::: exercise exr:exto-koszul-two {level=1}
$S = k[x, y]$ üzerinde $(x, y)$'nin Koszul kompleksini bütün işaretleriyle yazın ve $d^2 = 0$ olduğunu kontrol edin. Sonra bütün $i$ için $H_i(x, y; S/(xy))$'yi, her sınıf için bir çevrimle hesaplayın.
:::

::: exercise exr:exto-free-quotient {level=1}
$B$ bir değişmeli grup olsun. $\mathbb{Z}$'nin $B$ ile her genişlemesinin parçalandığını gösterin. $B$; $\mathbb{Z}$, $\mathbb{Q}$ ya da $\mathbb{Z}/m$ olduğunda $\mathbb{Z}/m$'nin $B$ ile genişlemelerinin kaç sınıfı vardır?
:::

::: exercise exr:exto-filtered {level=2}
$\operatorname{Tor}_i^R(M, -)$'nin filtreli kolimitleri koruduğunu gösterin. Buradan, düz modüllerin filtreli bir kolimitinin düz olduğunu çıkarın. (İpucu: @thm:exto-tor-balance ve @prop:lexh-filtered kullanın.)
:::

::: exercise exr:exto-four {level=2}
1. $\mathbb{Z}/4$'ün $\mathbb{Z}/2$ ile genişlemelerinin sınıflarını ve gruplarını listeleyin.
2. Aynısını $\mathbb{Z}/4$'ün $\mathbb{Z}/4$ ile genişlemeleri için yapın. $\operatorname{Ext}^1$'de hangi sınıfların mertebesi $2$'dir ve grubu $\mathbb{Z}/16$ olan iki genişlemenin Baer toplamı nedir?
:::

::: exercise exr:exto-truncated {level=2}
$R = k[x]/(x^3)$ olsun. Bütün $n$ için $\operatorname{Ext}_R^n(k, k)$'yi hesaplayın. $k$'nin Ext cebirinin, $\xi$, $1$ derecesinde ve $\eta$, $2$ derecesinde olmak üzere, $k[\xi, \eta]/(\xi^2)$ olduğunu gösterin. (İpucu: iki sınıfı da çözülümün morfizmalarına kaldırın.)
:::

::: exercise exr:exto-order {level=2}
$R = k[x, y, z]$ olsun. $x,\ y(1 - x),\ z(1 - x)$ dizisinin $R$ üzerinde düzenli olduğunu, $y(1 - x),\ z(1 - x),\ x$ dizisinin ise düzenli olmadığını gösterin. İkisinin Koszul homolojisi nedir?
:::

::: exercise exr:exto-product-ring {level=2}
$R, R' \neq 0$ halkaları için $\operatorname{gl.dim}(R \times R') = \max(\operatorname{gl.dim} R, \operatorname{gl.dim} R')$ olduğunu gösterin.
:::

::: exercise exr:exto-two-quadrics {level=2}
$S$, $q_1$ ve $q_3$, @ex:exto-cubic örneğindeki gibi olsun.

1. $S/(q_1, q_3)$'ün minimal dereceli serbest çözülümünü ve Hilbert serisini bulun.
2. $\dim (S/(q_1, q_3))_j$'yi $\dim (S/I)_j$ ile karşılaştırın. Farkı projektif uzaydaki hangi doğru açıklar?
:::

::: exercise exr:exto-yoneda-product {level=3}
@prop:exto-yoneda-product önermesini ispatlayın. (İpucu: 2. madde için $\varphi\colon P \to X$ ve $\psi\colon Q \to Y$, @lem:exto-yoneda-class lemmasındaki gibi kaldırmalar olsun ve $t\colon P \to Q$ dereceyi $p$ kadar düşürsün ve $\varphi_p$'yi kaldırsın. Sonra $\varphi$ ve $\psi t$'yi $Y \circ X$ için bir kaldırma hâlinde birleştirin.)
:::

::: exercise exr:exto-multiplicity {level=3}
$R$ değişmeli bir Noether halkası, $x \in R$ ve $M$, $M/xM$'nin uzunluğu sonlu olan sonlu üreteçli bir $R$-modülü olsun. $x$'in $M$ üzerindeki çekirdeğinin uzunluğunun sonlu olduğunu ve bütün büyük $n$'ler için şunun doğru olduğunu gösterin:
$$ \ell(M/x^{n+1}M) - \ell(M/x^nM) = \ell(H_0(x; M)) - \ell(H_1(x; M)) . $$
(İpucu: $x^n$'nin $M$ üzerindeki çekirdekleri sabitleşir.)
:::

::: exercise exr:exto-flat-sequences {level=3}
1. $0 \to N' \to N \to N'' \to 0$, $N''$ düz olmak üzere tam olsun. Bu dizinin her $M$ sağ modülü için $M \otimes_R -$'den sonra tam kaldığını ve $N'$'nin ancak ve ancak $N$ düz ise düz olduğunu gösterin.
2. $C$, büyük $i$'ler için $C^i = 0$ olan, düz modüllerin asiklik bir kompleksi olsun. Her $M$ için $M \otimes_R C$'nin asiklik olduğunu gösterin.
3. $\mathbb{Z}/4$ üzerinde serbest modüllerin, 2. maddenin sınır olmadan geçerli olmadığını gösteren asiklik bir kompleksini verin.
:::

::: exercise exr:exto-p-inverted {level=3}
$p$ bir asal olsun. $\mathbb{Z}_p$, $p$-adik tam sayıların grubu olmak üzere, $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}[1/p], \mathbb{Z}) \cong \mathbb{Z}_p/\mathbb{Z}$ olduğunu gösterin. (İpucu: $1, 1/p, 1/p^2, \dots$ için $e_0, e_1, \dots$ üreteçleri olan bir serbest çözülüm bulun.)
:::

::: exercise exr:exto-whitehead {level=4 source=shelah1974}
Whitehead, $\operatorname{Ext}^1(A, \mathbb{Z}) = 0$ olan her $A$ değişmeli grubunun serbest olup olmadığını sordu. Böyle bir grubun burulmasız olduğunu ve sonlu üreteçli alt gruplarının serbest olduğunu gösterin. Sonra sayılabilir $A$ için neyin doğru olduğunu ve Shelah'ın sayılamaz $A$ için neyi ispatladığını literatürde bulun.
:::

::: exercise exr:exto-monomial {level=4 source=andre2018}
$R$, boyutu $d$ olan değişmeli bir yerel Noether halkası olsun ve $x_1, \dots, x_d$, maksimal idealin bir kuvvetini içeren bir ideal üretsin. Hochster'ın tek terimli sanısı, bütün $t \geq 0$ için $(x_1 \cdots x_d)^t \notin (x_1^{t+1}, \dots, x_d^{t+1})$ olduğunu söyler. Bunu, $x_1, \dots, x_d$ bir düzenli dizi olduğunda ispatlayın. O zaman $x_i$'lerin kuvvetlerinin her sırada bir düzenli dizi oluşturduğunu kullanabilirsiniz. Sonra büyük bir Cohen-Macaulay modülünün genel durumu nasıl verdiğini ve André'nin neyi ispatladığını bulun.
:::

::: exercise exr:exto-cycles {level=2 compute=true}
$I_n \subseteq \mathbb{F}_p[x_1, \dots, x_n]$'yi $x_1x_2, x_2x_3, \dots, x_nx_1$ üretsin. $3 \leq n \leq 8$ için $S/I_n$'nin dereceli Betti sayılarını @alg:exto-betti ile hesaplayın. Hangi $n$'ler için çözülümün son modülü $S(-n)$'dir? $p = 2$ ile $p = 3$'ü karşılaştırın.
:::

::: exercise exr:exto-lean {level=2 lean=true}
@prop:exto-tor-z gereğince $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n)$ grubu, $m$'nin $\mathbb{Z}/n$ üzerindeki çekirdeğidir. $n \geq 1$ için bu çekirdeğin $\gcd(m, n)$ elemanı olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:exto-lean
:::
