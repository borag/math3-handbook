---
title: Çözümler
source: content/G2-classical-geometry/10-hyperboloid/solutions.md
source_hash: "ee209aa1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hyb-lorentz
1. $(1, 1, 2)$ için değer $-2$'dir ve zaman benzeridir, $(3, 4, 5)$ için değer $0$'dır ve ışık benzeridir, $(2, 0, 1)$ için değer $3$'tür ve uzay benzeridir.
2. $\langle x, y \rangle = -2$, $\langle x, x \rangle = -1$ ve $\langle y, y \rangle = -2$ olur ve $4 \ge 2$'dir.
3. Örneğin $(1, 0, 0)$. Bu vektör uzay benzeridir, çünkü $e_3$ zaman benzeridir ve form $e_3^{\perp}$ üzerinde pozitiftir.
:::

::: answer chk:hyb-model
1. $(0, 1, \sqrt{2})$; uzaklığı $\operatorname{arcosh} \sqrt{2} \approx 0.881$.
2. $\pm (0, 1, 0)$. Bu vektör iki noktaya da ortogonaldir ve $\langle n, n \rangle = 1$ sağlar.
3. Hayır, $(0, 0, 1)$ zaman benzeridir. Evet, $(1, 1, 1)$ için $\langle n, n \rangle = 1$'dir.
:::

::: answer chk:hyb-lorentz-group
1. $J^{\mathsf{T}} J J = J$ olduğundan $J$, $\mathrm{O}(2,1)$ içindedir. $a_{33} = -1$ elemanı negatiftir, bu yüzden $J$, $\mathrm{O}^+(2,1)$ içinde değildir.
2. $\operatorname{diag}(1, -1, 1)$ ve çarpım $\operatorname{diag}(-1, -1, 1) = R_\pi$ olur.
3. $(\sinh 2, 0, \cosh 2 - 1) = 2 \sinh 1 \, (\cosh 1, 0, \sinh 1)$ vektörü, işaret farkıyla $n = (\cosh 1, 0, \sinh 1)$ verir.
:::

::: answer chk:hyb-classification
1. $\cosh(\ln 2) = 5/4$ olduğundan iz $3.5 > 3$ olur. Bu bir ötelemedir.
2. $\operatorname{diag}(-1, -1, 1) = R_\pi$ ve iz $-1$'dir. Dönüşüm eliptiktir ve $e_3$'ü sabit bırakır.
3. İz $3$'tür ve $P_1$, $(-1, 0, 1)$'i sabit bırakır.
:::

::: answer chk:hyb-trigonometry
1. $\cosh c = \cosh^2 1 \approx 2.381$ olduğundan $c \approx 1.513$ bulunur. Öklid değeri $\sqrt{2} \approx 1.414$'tür.
2. Hayır. Açı toplamı $\pi$ olurdu ve bu @thm:hyb-angle-sum teoremiyle çelişirdi.
3. Her açı $0$'a yakınsar, bu yüzden eksiklik $\pi$'ye yakınsar.
:::

::: answer chk:hyb-parallels
1. $\cosh 1 \approx 1.543 > 1$. Doğrular ultraparaleldir ve aralarındaki uzaklık $1$'dir.
2. $\langle e_3, n \rangle = -\sinh 2$ olduğundan uzaklık $2$'dir.
3. $\sin \Pi = 1 / \cosh(\ln 3) = 0.6$ olduğundan $\Pi = 2 \arctan(1/3) \approx 0.644$ bulunur.
:::

::: answer chk:hyb-compute
1. $n_1 = (\cosh 1, 0, \sinh 1)$, @chk:hyb-lorentz-group içindeki gibi.
2. Determinant $1$, iz $-1$'dir, bu yüzden program eliptik olduğunu bildirir.
3. Yakın noktalarda basamakların yarısını kaybeder.
:::

## Alıştırmalar

::: solution exr:hyb-distance-example
Yükseltilmiş noktalar $(1, 0, \sqrt{2})$ ve $(0, 1, \sqrt{2})$'dir ve $\langle x, y \rangle = -2$ olur. Böylece $d = \operatorname{arcosh} 2 \approx 1.317$ bulunur.
:::

::: solution exr:hyb-vector-type
$(1, 2, 2)$ için değer $1$'dir ve vektör uzay benzeridir. $(2, 1, 3)$ için değer $-4$'tür, vektör zaman benzeridir ve karşılık gelen nokta $(1, 1/2, 3/2)$'dir. $(0, 3, 3)$ ışık benzeridir.
:::

::: solution exr:hyb-reflection-branch
$\langle p(t), n \rangle = \sinh(t - s)$ olur. $2 \sinh A \cosh B = \sinh(A + B) + \sinh(A - B)$ eşitliğiyle $r_n p(t)$'nin ilk koordinatı $\sinh t - 2 \sinh(t - s) \cosh s = \sinh(2s - t)$ olur. Aynı biçimde son koordinat $\cosh(2s - t)$ olur.
:::

::: solution exr:hyb-lightlike-product
$w, w' \in \mathbb{R}^2$ olmak üzere $\ell = (w, |w|)$ ve $\ell' = (w', |w'|)$ yazın. O zaman $\langle \ell, \ell' \rangle = w \cdot w' - |w| \, |w'| \le 0$ olur ve eşitlik ancak ve ancak bir $a > 0$ için $w' = a w$ ise sağlanır.
:::

::: solution exr:hyb-transitive
Burada $\cosh r = \sqrt{3}$, $\sinh r = \sqrt{2}$ ve $\phi = \pi / 4$'tür. Böylece $A = R_{\pi/4} B_r$ matrisinin satırları $(\sqrt{6}/2, -\sqrt{2}/2, 1)$, $(\sqrt{6}/2, \sqrt{2}/2, 1)$ ve $(\sqrt{2}, 0, \sqrt{3})$ olur.
:::

::: solution exr:hyb-translation-distance
$B_t x = (\sinh t \cosh y, \sinh y, \cosh t \cosh y)$ olduğundan $-\langle x, B_t x \rangle = \cosh t \cosh^2 y - \sinh^2 y$ olur, istenen budur. Eksenin noktaları, yani $y = 0$ olanlar, en az yer değiştirir ve bu miktar $t$'dir.
:::

::: solution exr:hyb-pythagoras-compare
@thm:hyb-pythagoras gereğince $f(c^2) = f(a^2) + f(b^2)$ olur. $f'(u) = \tanh(\sqrt{u}) / (2 \sqrt{u})$ azaldığından $f$ kesin içbükeydir ve $f(0) = 0$'dır. Bu yüzden $u, v > 0$ için $f(u + v) < f(u) + f(v)$ olur. Dolayısıyla $f(a^2 + b^2) < f(c^2)$ olur ve $f$ artandır.
:::

::: solution exr:hyb-equilateral
@ex:hyb-equilateral gereğince $\cosh s / (1 + \cosh s) = 1 / \sqrt{2}$ olur, yani $\cosh s = 1 + \sqrt{2}$ ve $s \approx 1.529$ bulunur. Eksiklik $\pi / 4$'tür.
:::

::: solution exr:hyb-two-reflections-type
@prop:hyb-two-reflections gereğince: $c = \cosh 1$ için $2$ kadar bir öteleme elde edilir. $c = 0$ için $e_3$ etrafında $\pi$ kadar bir dönme elde edilir. $n = (1, 1, 1)$ birim bir normaldir ve $c = 1$ olduğundan çarpım paraboliktir, ortak ideal nokta $(0, 1, 1)$'dir.
:::

::: solution exr:hyb-solve-sss
Solve, $\alpha \approx 0.3295$, $\beta \approx 0.6264$, $\gamma \approx 1.6237$ ve eksiklik $0.5620$ verir. Öklid açıları $0.505$, $0.812$ ve $1.823$'tür. Üç $\sin \alpha / \sinh a$ oranının hepsi $0.27534$'tür.
:::

::: solution exr:hyb-classification-proof
$\ell_3 > 0$ olan ışık benzeri bir $\ell$ için $\langle \ell, e_3 \rangle < 0$ olur, dolayısıyla $\langle A \ell, A e_3 \rangle < 0$ olur ve $A \ell$'nin son koordinatı pozitiftir. Böylece $A$ ideal noktaları ideal noktalara götürür.

Öteleme: $m$ uzay benzeri olmak üzere $A m = m$ olsun. O zaman $A$, $m^{\perp}$ düzlemini ve onun iki ideal noktası olan $\ell_1, \ell_2$'yi korur. $A \ell_1 = a \ell_2$ ve $A \ell_2 = b \ell_1$ olsaydı $a b = 1$ olurdu ve $\ell_1 + a \ell_2$ sabit kalan zaman benzeri bir vektör olurdu (@exr:hyb-lightlike-product). Bu yüzden $A \ell_1 = e^t \ell_1$ ve $A \ell_2 = e^{-t} \ell_2$ olur; gerekirse ikisinin yerini değiştirerek $t > 0$ alırız. $\langle \ell_1, \ell_2 \rangle = -2$ olacak biçimde ölçekleyin. $e_2$, $(1, 0, 1)$, $(-1, 0, 1)$ vektörlerini $m$, $\ell_1$, $\ell_2$'ye götüren $G$ matrisi bir taban üzerinde formu korur ve $\mathrm{O}^+(2,1)$ içindedir. O zaman $G^{-1} A G$ bu taban üzerinde $B_t$ ile aynı biçimde etki eder.

Parabolik: $\ell$ ışık benzeri olmak üzere $A \ell = \ell$ olsun. $A$'nın $1$'den farklı bir özdeğeri olsaydı, $W$, $A - I$'nın üzerinde tersinir olduğu düzlem olsun. $\langle \ell, A w \rangle = \langle A \ell, A w \rangle = \langle \ell, w \rangle$ eşitliğinden $W \subseteq \ell^{\perp}$ çıkar, yani $W = \ell^{\perp}$ olur ve $W$, $\ell$'yi içerir; bu bir çelişkidir. Bu yüzden iz $3$'tür. $\ell = (-1, 0, 1)$ olacak biçimde döndürün. O zaman $a \ne 0$ olmak üzere $A e_2 = e_2 + a \ell$ olur ve bu, $P_a e_2$'dir. Böylece $P_a^{-1} A$, $\ell^{\perp}$ düzlemini sabit bırakır ve @lem:hyb-fixed-vector gereğince $A = P_a$ olur.
:::

::: solution exr:hyb-ultraparallel-distance
$k$ vektörü $m$ ve $n$'ye ortogonaldir ve uzay benzeridir. $L_k$'yi $L_{e_2}$ eksenine götürün. O zaman $m = \pm (\cosh u, 0, \sinh u)$ ve $n = \pm (\cosh v, 0, \sinh v)$ olur ve $\langle p(t), m \rangle = \pm \sinh(t - u)$ bulunur. Böylece $L_m$ eksenle $p(u)$ noktasında, $L_n$ ise $p(v)$ noktasında kesişir; bu noktalar arasındaki uzaklık $|u - v|$'dir ve $|c| = \cosh(u - v)$ olur. Normalleri ortogonal olduğundan doğrular birbirine diktir.
:::

::: solution exr:hyb-aaa
@thm:hyb-dual-law-cosines teoremini $\cosh c$ için çözün. Böylece açılar kenarları belirler. @lem:hyb-transitive gereğince $C$'yi $e_3$'e götürün ve $C$'den çıkan ışınlar çakışacak biçimde döndürün. O zaman $A$ ve $B$ çakışır.
:::

::: solution exr:hyb-plane-separation
Doğru parçasının doğrusu $L_n$ ile iki kez kesişseydi, @prop:hyb-unique-line gereğince iki doğru çakışırdı. Bu yüzden $\langle \gamma(t), n \rangle$ ifadesinin en çok bir sıfırı vardır ve iddia ara değer teoreminden çıkar. $L_n$, $A$, $B$, $C$ noktalarının hiçbirinden geçmiyor ve $AB$ doğru parçasını kesiyorsa, $A$ ve $B$ noktalarındaki işaretler farklıdır. $C$ noktasındaki işaret bunlardan birinden farklıdır, dolayısıyla $L_n$, $AC$ ya da $BC$ doğru parçasını keser.
:::

::: solution exr:hyb-lobachevsky-unit
$\Pi(d) = 2 \arctan e^{-d}$ fonksiyonu $\pi / 2$'den $0$'a sürekli azalır ve $e^{-d_1 - d_2} = e^{-d_1} e^{-d_2}$ olur. Yeni birimdeki bir $x$ uzunluğu bizim birimimizde $k x$'tir, bu yüzden $a^{-x} = e^{-k x}$ ve $a = e^k$ olur.
:::

::: solution exr:hyb-circle-length
$\gamma(\phi) = (\sinh r \cos \phi, \sinh r \sin \phi, \cosh r)$ alın; bunların hepsi $e_3$'e $r$ uzaklığındadır. O zaman $\langle \gamma', \gamma' \rangle = \sinh^2 r$ olur ve uzunluk $2 \pi \sinh r > 2 \pi r$ bulunur.
:::

::: solution exr:hyb-stereographic
Ters dönüşüm, $\rho^2 = u^2 + v^2 < 1$ olmak üzere $(u, v) \mapsto (2u, 2v, 1 + \rho^2) / (1 - \rho^2)$'dir. $L_n$ doğrusu $2 n_1 u + 2 n_2 v = n_3 (1 + \rho^2)$ olur. $n_3 = 0$ için bu bir çaptır. Aksi hâlde merkezi $(n_1, n_2) / n_3$ ve yarıçapının karesi $1 / n_3^2$ olan çemberdir. Merkezinin $0$'a uzaklığının karesi $1 + 1/n_3^2$'dir, bu yüzden birim çemberi dik keser. Bu modeli Bölüm 11 inceler.
:::
