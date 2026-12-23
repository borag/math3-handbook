---
title: "Çözümler"
source: content/A10-homological-algebra/07-lie-hochschild/solutions.md
source_hash: "4696c8de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lieh-opening
1. $(a \ast b) \ast c$'deki $t$ katsayısı $m_1(a, b)c + m_1(ab, c)$'dir. $a \ast (b \ast c)$'de $a\,m_1(b, c) + m_1(a, bc)$'dir. Fark, @eq:lieh-opening-cocycle ifadesidir.
2. $t < 0$ için. O zaman $x^2 - t$'nin gerçek kökü yoktur. $t > 0$ için cebir $\mathbb{R} \times \mathbb{R}$'dir ve $t = 0$ için $x^2 = 0$'dır.
3. Çift doğrusal bir dönüşüm, $m = m_1(1, 1)$ olmak üzere $m_1(a, b) = abm$'dir. $\varphi(a) = am$ alın. O zaman @eq:lieh-opening-coboundary, $abm - abm + abm = abm$'dir.
:::

::: answer chk:lieh-lie
1. Toplamda, $a, b, c$'nin herhangi bir sıradaki, parantezli on iki çarpımı vardır. Altı sıranın her biri, zıt işaretlerle iki kez görünür.
2. $yx = xy - y = (x - 1)y$'den $yx^2 = (x - 1)^2y = x^2y - 2xy + y$ elde ederiz.
3. $xm = \lambda(x)m$ olsun. @eq:lieh-module gereğince $\lambda([x, y]) = \lambda(x)\lambda(y) - \lambda(y)\lambda(x) = 0$'dır ve böyle her $\lambda$ bir modül verir. $\mathfrak{b}$ için bu, herhangi bir $\lambda(x)$ ile $\lambda(y) = 0$ demektir; bunlar $k_\lambda$ modülleridir. $\mathfrak{sl}_2$ için $2 \neq 0$ ise parantezler her şeyi gerer, dolayısıyla $\lambda = 0$'dır.
:::

::: answer chk:lieh-complex
1. $d(1 \otimes x \wedge y) = x \otimes y - y \otimes x - 1 \otimes [x, y]$'dir. Sıradaki $d$, $U$'da $xy - yx - [x, y] = 0$ verir.
2. @eq:lieh-low gereğince $(df)(e, f', h) = -f(h, h) + f([e, h], f') - f([f', h], e)$'dir; burada $f'$, $\mathfrak{sl}_2$'nin taban elemanıdır. Bu, $0 - 2f(e, f') - 2f(f', e) = 0$'dır.
3. $1$'dir. Bütün diferansiyeller $0$'dır ve $C^n$'nin boyutu $1$'dir.
:::

::: answer chk:lieh-low
1. $x \mapsto x$, $y \mapsto 0$, $z \mapsto z$ alın. İç türetmelerin değerleri $kz$'dedir, dolayısıyla bu bir iç türetme değildir.
2. Aşikâr etki için evet, çünkü @ex:lieh-affine gereğince $H^2(\mathfrak{b}, k) = 0$'dır.
3. Bir $x$ taban elemanı üzerindeki bir $s$ kesiti bir homomorfizmadır, çünkü $[s(x), s(x)] = 0$'dır. Bir türetme herhangi bir $f(x) \in M$ ile verilir. Demek ki $H^1(\mathfrak{g}, M) = M/xM$'dir.
:::

::: answer chk:lieh-whitehead
1. Burada $e = E_{12}$, $f = E_{21}$ ve $h = E_{11} - E_{22}$'dir. Demek ki $ef + fe = 1$ ve $h^2 = 1$'dir ve $c = \tfrac32 = \tfrac12 \cdot 1 \cdot 3$'tür.
2. @cor:lieh-reducible gereğince $M$, basit modüllerin bir toplamıdır. Aşikâr olanların toplamı $M^{\mathfrak{sl}_2}$'dir ve ötekilerin kohomolojisi yoktur.
3. $\lambda, \lambda + 2, \lambda + 4, \dots$'nin birbirinden farklı olduğunu, $m + 1 \neq 0$ olduğunu ve $m \geq 1$ için $m(m + 2) \neq 0$ olduğunu kullanır.
:::

::: answer chk:lieh-hochschild
1. $(b^2m)(a, a') = a(a'm - ma') - (aa'm - maa') + (am - ma)a' = 0$.
2. $0$ derecesi, her $a$ için $af = fa$ olan $f$'lerden oluşur. Bunlar $A$-modüllerinin homomorfizmalarıdır.
3. $e = (1, 0)$ için $D(e) = 2eD(e)$ elde ederiz. Her çarpanda bu, $d = 2d$ ya da $d = 0$'dır. Demek ki $D(e) = 0$ ve $D(1) = 0$'dır. Buradan $HH^1(k \times k) = 0$ çıkar.
:::

::: answer chk:lieh-deformation
1. Çarpım $(m, a)(n, b) = (mb + an, ab)$'dir. $M$ bir çift modül olduğundan birleşmelidir ve $(0, 1)$ birimdir.
2. $a \ast b = ab + tm_1(a, b)$ çarpımı, başka terim olmadan birleşmelidir. Demek ki $i \geq 2$ için $m_i = 0$ olan bir formel deformasyondur.
3. $HH^2(k) = 0$'dır, dolayısıyla hepsi $k[t]/(t^2)$'nin çarpımına denktir.
:::

::: answer chk:lieh-forms
1. Komütatörler $kE_{12}$'yi gerer. Demek ki $\dim HH_0 = 2$'dir.
2. $a_0\,da_1$ formu $a_0 \otimes a_1$'in sınıfına gider.
3. Burada $x^2 - 1 = (x - 1)^2$'dir. Demek ki cebir $k[x]/(x^2)$'ye izomorftur ve bütün boyutlar $2$'dir.
:::

::: answer chk:lieh-semisimple
1. $\mathfrak{r}$ skaler matrislerin kümesidir ve $\mathfrak{s} = \mathfrak{sl}_n$'dir.
2. Hayır. $v \in \mathfrak{r}$ için, $a \in \mathfrak{s}$ olan $a + [a, v]$ elemanları aynı özelliği olan başka bir alt cebir oluşturur.
:::

## Alıştırmalar

::: solution exr:lieh-abelian
@eq:lieh-ce içindeki toplamların ikisi de $0$'dır. Demek ki $H^q(\mathfrak{g}, k) = C^q(\mathfrak{g}, k)$'nin boyutu $\binom{n}{q}$'dur.
:::

::: solution exr:lieh-d-squared
$f = dm$ koyun, yani $f(x) = xm$ olsun. O zaman @eq:lieh-module gereğince $(df)(x, y) = x(ym) - y(xm) - [x, y]m = 0$'dır. Parantez, $df$'nin üçüncü terimindedir. O terim olmadan toplam yalnızca $x$ ve $y$'nin etkileri değişmeli olduğunda $0$'dır.
:::

::: solution exr:lieh-center
$m$ bütün matrislerle değişmeli olsun. $E_{ij}m = mE_{ij}$'den $l \neq j$ için $m_{jl} = 0$ ve $m_{jj} = m_{ii}$ elde ederiz. Demek ki $m$ bir skaler matristir ve $HH^0(M_n(k)) = k$'dir.
:::

::: solution exr:lieh-kxk
$e' \ast e' = e + t(\alpha + \beta e) + 2te(\gamma + \delta e) = e + t(\alpha + (\beta + 2\gamma + 2\delta)e)$'dir. $\gamma = \alpha$ ve $\delta = -\beta - 2\alpha$ olduğunda bu $e'$'dür. $1 \mapsto 1$ ve $e \mapsto e'$ olan dönüşüm, $m_1 = 0$ olan çarpımdan $\ast$'a bir denkliktir.
:::

::: solution exr:lieh-commutator
Bütün matrisler için parantezlerin izi $0$'dır. Ayrıca $i \neq j$ için $E_{ij} = [E_{ii}, E_{ij}]$ ve $E_{ii} - E_{jj} = [E_{ij}, E_{ji}]$'dir. Demek ki parantezler izi $0$ olan matrisleri gerer ve $\dim H^1 = 1$'dir. İkinci cebirde $l - i \geq 2$ olmak üzere $[E_{ij}, E_{jl}] = E_{il}$'dir ve böyle her $E_{il}$ bir parantezdir. Demek ki $\dim H^1 = n - 1$, yani $E_{i,i+1}$'lerin sayısıdır.
:::

::: solution exr:lieh-inner
$a = E_{rs}$ olsun. $aD(E_{i1}) = D(aE_{i1}) - D(a)E_{i1}$ olduğundan şunu elde ederiz:
$$ ab = \sum_i D(E_{rs}E_{i1})E_{1i} - D(a)\sum_i E_{i1}E_{1i} = D(E_{r1})E_{1s} - D(a) . $$
Ayrıca $ba = \sum_i D(E_{i1})E_{1i}E_{rs} = D(E_{r1})E_{1s}$'dir. Demek ki $ba - ab = D(a)$'dır. Türetmeler, $M_n(k)$'nin merkeze göre bölüm uzayıdır ve boyutları $n^2 - 1$'dir.
:::

::: solution exr:lieh-euler
Sonlu boyutlu bir kompleksin kohomolojisinin boyutlarının alterne toplamı, terimlerininkidir. Demek ki $n \geq 1$ için bu, $\dim M \cdot \sum_q (-1)^q\binom{n}{q} = \dim M \cdot (1 - 1)^n = 0$'dır.
:::

::: solution exr:lieh-affine
$w$, $k_1$'in bir tabanı olsun. $f(x, y) = w$ olan koçevrimi alın. O zaman $[x, w] = w$, $[y, w] = 0$ ve $[x, y] = y + w$'dir. Bir parçalanma için $s(x) = x + \beta w$ ve $s(y) = y + \alpha w$'dir. Ama $[s(x), s(y)] = y + w + \alpha w$, $s(y)$ değildir. Demek ki parçalanma yoktur.
:::

::: solution exr:lieh-trace
@exr:lieh-commutator alıştırmasındaki gibi, $[A, A]$ uzayı izin çekirdeğidir. İz $k$ üzerine örtendir, dolayısıyla $HH_0(M_n(k)) \cong k$'dir. $k[G]$ için $gh - hg$ elemanları $[A, A]$'yı gerer. $u = gh$ ile bu, $u - g^{-1}ug$'dir. Demek ki $HH_0(k[G])$'nin, $G$'nin her eşlenik sınıfı için yalnız bir taban elemanı vardır.
:::

::: solution exr:lieh-product
$C = A \times B$ olsun. O zaman $C^e$ şu halkaların çarpımıdır: $A^e$, $B^e$, $A \otimes B^{\mathrm{op}}$ ve $B \otimes A^{\mathrm{op}}$. Halkaların bir çarpımı üzerindeki bir modül, modüllerin bir çarpımıdır ve $\operatorname{Ext}$ her çarpanda hesaplanır. $C$ modülü birinci çarpan üzerinde $A$, ikinci üzerinde $B$ ve öteki ikisi üzerinde $0$'dır.
:::

::: solution exr:lieh-truncated
Burada $A^e = k[x, y]/(x^m, y^m)$'nin boyutu $m^2$'dir. $v = \sum_{i=0}^{m-1} x^iy^{m-1-i}$ olsun, dolayısıyla $(x - y)v = x^m - y^m = 0$'dır. $A^e/(x - y) = A$ bölüm halkasının boyutu $m$'dir, dolayısıyla $x - y$'nin çekirdeğinin boyutu $m$'dir. Bu çekirdek $(v)$'yi içerir. $xv = yv$ olduğundan $(v)$ idealini $y^jv$'ler gerer ve bunlar $j < m$ için bağımsızdır, çünkü $y^jv$'deki $x^{m-1}$ katsayısı $y^j$'dir. Demek ki $x - y$'nin çekirdeği $(v)$'dir. $v$'nin çekirdeğinin boyutu $m^2 - m$'dir ve bu çekirdek, boyutu aynı olan $(x - y)$'yi içerir. Buradan $\cdots \xrightarrow{v} A^e \xrightarrow{x - y} A^e \to A$'nın bir çözülüm olduğu çıkar. $A$ üzerinde $x - y$ elemanı $0$ olarak, $v$ ise $mx^{m-1}$ olarak etki eder.

$k$'de $m \neq 0$ ise $mx^{m-1}$'in çekirdeği, boyutu $m - 1$ olan $(x)$'tir ve görüntüsünün boyutu $1$'dir. Demek ki boyutlar $m, m - 1, m - 1, \dots$'dir. $k$'de $m = 0$ ise bütün boyutlar $m$'dir. Demek ki hepsi ancak ve ancak $k$'nin karakteristiği $m$'yi bölüyorsa eşittir.
:::

::: solution exr:lieh-obstructed
$D$ ve $E$, $S$'nin türetmeleri olsun ve $f(a, b) = D(a)E(b)$ olsun. O zaman
$$ (bf)(a, b, c) = aD(b)E(c) - D(ab)E(c) + D(a)E(bc) - D(a)E(b)c = 0 . $$
$y\,\partial/\partial y$ bir türetme olduğundan $m_1$ dönüşümü böyle iki dönüşümün toplamıdır. $\{a, b\} = m_1(a, b) - m_1(b, a)$ koyun. O zaman $\{x, y\} = 1$, $\{y, z\} = y$ ve $\{x, z\} = 0$'dır.

$\ast$, $t^3$ modülünde bu $m_1$'li birleşmeli bir çarpım olsun. $[a, b] = a \ast b - b \ast a$ komütatörü Jacobi özdeşliğini sağlar. $[a, b] = t\{a, b\} + t^2(\cdots)$ olduğundan $t^2$ katsayısı $\{\ ,\ \}$ için Jacobi özdeşliğini verir. Ama
$$ \{\{x, y\}, z\} + \{\{y, z\}, x\} + \{\{z, x\}, y\} = \{1, z\} + \{y, x\} + 0 = -1 . $$
Bu bir çelişkidir.
:::

::: solution exr:lieh-char-p
Karakteristik $p$'de $e(v^p) = pu v^{p-1} = 0$'dır ve ayrıca $e(u^p) = 0$'dır. Aynı biçimde $f$ ve $h$, $u^p$ ve $v^p$ üzerinde $0$ olarak etki eder. Demek ki $W$ aşikârdır. Bir $W'$ alt modülü için $V = W \oplus W'$ olduğunu varsayın. $u^{p-1}v = w + w'$ yazın. O zaman $ew' = e(u^{p-1}v) - ew = u^p$'dir. Demek ki $u^p \in W' \cap W = 0$'dır; bu bir çelişkidir. @cor:lieh-reducible sonucunun ispatı gereğince $H^1(\mathfrak{sl}_2, \operatorname{Hom}_k(V/W, W)) \neq 0$'dır.
:::

::: solution exr:lieh-morita
$B = M_r(A)$ olsun. Bir $M$ $A$-çift modülüne, elemanları $M$'de olan matrislerin $M_r(M)$ $B$-çift modülünü eşleriz. Bir $N$ $B$-çift modülüne $E_{11}NE_{11}$ $A$-çift modülünü eşleriz. $\sum_i E_{i1}E_{1i} = 1$ olduğundan $N$'nin bir $n$ elemanı, $E_{1i}nE_{j1} \in E_{11}NE_{11}$ elemanlarıyla verilir. Demek ki iki funktör birbirinin tersi olan denkliklerdir. İki yandan tamdırlar, projektif modülleri korurlar ve $A$, $B$'ye gider. Demek ki $\operatorname{Ext}^n_{A^e}(A, A) \cong \operatorname{Ext}^n_{B^e}(B, B)$'dir.
:::

::: solution exr:lieh-poisson
Her değişkene göre bir türetme olan bir $\{a, b\}$ dönüşümü $\sum_{i,j} \{x_i, x_j\}\,\partial_ia\,\partial_jb$'dir. Bu, $D(a)E(b)$ dönüşümlerinin bir toplamıdır, dolayısıyla @exr:lieh-obstructed alıştırmasının çözümü gereğince bir koçevrimdir. Bütün $c_{ij} = \{x_i, x_j\}$'ler sabitse $\mu$, $S$'nin çarpımı olsun ve $P$, $S \otimes S$ üzerinde $P = \sum c_{ij}\,\partial_i \otimes \partial_j$ olsun. $a \ast b = \mu\exp(\tfrac{t}{2}P)(a \otimes b)$ koyun. $\partial_i$ operatörleri birbiriyle değişmelidir ve türetmedir, dolayısıyla $(a \ast b) \ast c$ de $a \ast (b \ast c)$ de, $P_{rs}$'nin $r$ ve $s$ çarpanları üzerinde etki ettiği $\exp(\tfrac{t}{2}(P_{12} + P_{13} + P_{23}))(a \otimes b \otimes c)$'nin üç çarpanının çarpımıdır. Genel bir parantez için teorem, $m_2, m_3, \dots$'nin her engel sınıfı $0$ olacak biçimde seçilebileceğini söyler. @exr:lieh-obstructed alıştırmasının çözümü gereğince ilk adım için Jacobi özdeşliği gereklidir.
:::

::: solution exr:lieh-happel
Bağıntılar her kelimeyi $1$, $x$, $y$ ya da $yx$'in bir katına getirir. Tabanı bu olan bir uzay üzerindeki soldan çarpmaların matrislerinden görüldüğü gibi bunlar bağımsızdır. $J$, $(x, y)$ ideali olsun. $J$ nilpotenttir ve $A/J = k$'dir. $k$'nin sonlu bir projektif çözülümü olduğunu varsayın. $A$ üzerindeki sonlu boyutlu projektif modüller serbesttir ve çözülümü $d(P_n) \subseteq JP_{n-1}$ olan minimal bir çözülüm alabiliriz. $P_n \neq 0$ son terim olsun. $k$ projektif olmadığından $n \geq 1$'dir. $s = yx$ için $sJ = 0$'dır, dolayısıyla $P_n$'nin bir $e$ taban elemanı için $d(se) = sd(e) = 0$'dır. Bu, $d$'nin birebir olmasıyla çelişir. Demek ki global boyut sonsuzdur.

$1$ ve $yx$ elemanları merkezîdir. $m = \alpha x + \beta y$ için $my - ym = -\alpha(q + 1)yx$ ve $xm - mx = -\beta(q + 1)yx$ elde ederiz. $q \neq -1$ olduğundan bu yalnızca $\alpha = \beta = 0$ için $0$'dır. Demek ki $\dim HH^0(A) = 2$'dir.

Makalenin örneği bu $A$ cebiridir. Yazarlar $HH^n(A)$'nın boyutunun $n = 0, 1, 2$ için $2$, $2$ ve $1$ olduğunu ve $n \geq 3$ için $0$ olduğunu ispatlar. Demek ki kohomoloji sona erer, ama $A$'nın global boyutu sonsuzdur.
:::

::: solution exr:lieh-nilpotent
$q = 0, \dots, 4$ için boyutlar dört cismin hepsi üzerinde aynıdır.

| Cebir | $\dim H^q(\mathfrak{g}, k)$ |
| --- | --- |
| değişmeli | 1, 4, 6, 4, 1 |
| $\mathfrak{h} \oplus k$ | 1, 3, 4, 3, 1 |
| $[x, y] = z$, $[x, z] = w$ | 1, 2, 2, 2, 1 |

$q$ ve $4 - q$ için sayılar aynıdır. İşaretlerle alınan toplam, @exr:lieh-euler alıştırmasındaki gibi $0$'dır.
:::

::: solution exr:lieh-lean
`maxTrivSubmodule` alt modülünün bir elemanı değişmez bir elemandır. $x \in \mathfrak{g}$ için $x f(m) = f(xm) = f(0) = 0$'dır ve ispat bunu üç adımda söyler.

```lean
import Mathlib

variable {R L M N : Type*} [CommRing R] [LieRing L] [LieAlgebra R L]
  [AddCommGroup M] [Module R M] [LieRingModule L M] [LieModule R L M]
  [AddCommGroup N] [Module R N] [LieRingModule L N] [LieModule R L N]

theorem map_invariants (f : M →ₗ⁅R,L⁆ N) {m : M}
    (hm : m ∈ LieModule.maxTrivSubmodule R L M) :
    f m ∈ LieModule.maxTrivSubmodule R L N := by
  rw [LieModule.mem_maxTrivSubmodule] at hm ⊢
  intro x
  rw [← LieModuleHom.map_lie, hm x, map_zero]
```
:::
