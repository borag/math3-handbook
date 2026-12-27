---
title: Alıştırmalar
source: content/G4-manifolds/06-vector-bundles/exercises.md
source_hash: "79ab74f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:vbd-ts1-angle {level=1}
$\partial_\theta$, $S^1$ üzerinde $(-y, x)$ alanı olsun. $TS^1 \to S^1 \times \mathbb{R}$, $(p, c\,\partial_\theta|_p) \mapsto (p, c)$ dönüşümünün vektör demetlerinin bir izomorfizması olduğunu gösterin. Tersini, $TS^1 \subseteq S^1 \times \mathbb{R}^2$ alarak, $S^1 \times \mathbb{R}^2$ içine giden bir dönüşüm olarak yazın.
:::

::: exercise exr:vbd-mobius-not-cylinder {level=1}
Silindir $E_0$'dan ve Möbius şeridi $E_1$'den sıfır kesitini çıkarın.

1. $E_0$'dan geriye kalanın iki bileşeni olduğunu gösterin: $v > 0$ olan noktalar ve $v < 0$ olan noktalar.
2. $E_1$'den geriye kalanın bağlantılı olduğunu gösterin: $[t, 1]$ noktasını $[t, -1]$ noktasına, sıfır kesitinden kaçınan bir yolla birleştirin.
3. $E_0$ ile $E_1$'in izomorf olmadığı sonucunu bir kez daha çıkarın.
:::

::: exercise exr:vbd-rank-sum {level=1}
$M$'nin boyutu $n$ olsun. Her demetin rankını ve toplam uzayının boyutunu verin: $TM \oplus T^*M$; $\mathrm{Hom}(TM, TM)$; $TM \otimes TM \otimes T^*M$; $\mathbb{R}P^n$ üzerinde $\gamma^1_n$; $\mathrm{Gr}(2, \mathbb{R}^5)$ üzerinde $\gamma^2(\mathbb{R}^5)$; $\mathbb{R}^5$ içindeki bir yüzeyin normal demeti.
:::

::: exercise exr:vbd-frames {level=2}
$M = \mathbb{R}^2 \setminus \{ \mathbf{0} \}$ üzerinde $X_1 = (x\,\partial/\partial x + y\,\partial/\partial y)/r$ ve $X_2 = -y\,\partial/\partial x + x\,\partial/\partial y$ olsun; burada $r = \sqrt{x^2 + y^2}$.

1. $X_1, X_2$ ikilisinin $TM$ için bir global çatı olduğunu gösterin.
2. $\Phi$, bu çatı için @thm:vbd-frame-trivial içindeki aşikârlaştırma olsun; $\Psi$ da $\partial/\partial x, \partial/\partial y$ çatısının aşikârlaştırması olsun. $\Psi \circ \Phi^{-1}(p, \mathbf{c}) = (p, g(p)\mathbf{c})$ eşitliğini sağlayan $g(p)$ matrisini ve determinantını bulun.
3. $\theta \mapsto g(\cos\theta, \sin\theta)$ döngüsünün dolanım sayısı nedir?
:::

::: exercise exr:vbd-tt2 {level=2}
$T^2$, $0 < b < a$ için @eq:smf-torus ile verilen dönel simit olsun.

1. $\mathbf{x}_u$ ve $\mathbf{x}_v$ alanlarının, $T^2$ üzerinde alan olarak okunduğunda, $u$ ve $v$ açıları yalnızca $2\pi$ farkıyla tanımlı olsa da, iyi tanımlı ve pürüzsüz olduğunu gösterin.
2. Bu alanların her teğet düzlemin bir tabanı olduğunu, dolayısıyla $T^2$'nin paralelleştirilebilir olduğunu gösterin.
3. $T^n = S^1 \times \dots \times S^1$ simitinin paralelleştirilebilir olduğunu gösterin.
:::

::: exercise exr:vbd-tm-cocycle {level=2}
$(U_\alpha, \varphi_\alpha)$, $M$'nin bir atlasının haritaları olsun; $g_{\alpha\beta}(p)$ da @ex:vbd-tangent-transition içindeki gibi, $\varphi_\alpha \circ \varphi_\beta^{-1}$ dönüşümünün $\varphi_\beta(p)$ noktasındaki Jacobi matrisi olsun.

1. Bu matrisler için @eq:vbd-cocycle bağıntısını, @thm:vbd-cocycle kullanmadan, zincir kuralıyla ispatlayın.
2. $h_{\alpha\beta} = (g_{\alpha\beta}^{-1})^{\mathsf T}$ matrislerinin de bir koçevrim olduğunu gösterin.
3. $\det g_{\alpha\beta}$ değerlerinin $1 \times 1$ matrislerden oluşan bir koçevrim olduğunu gösterin. Bunu $S^2$'nin iki stereografik haritası için hesaplayın ve kesişimin tamamında negatif olduğunu gösterin.
:::

::: exercise exr:vbd-tautological-rp1 {level=2}
@eq:vbd-tautological-transition içinde $n = 1$ alın.

1. $\mathbb{R}P^1$'in $U_1$ ve $U_2$ haritalarını tarif edin ve $U_1 \cap U_2$ kümesinin iki bileşeni olduğunu gösterin.
2. $g_{12} = x^1/x^2$ ifadesinin bir bileşende pozitif, öbüründe negatif olduğunu gösterin.
3. Bunu, @prop:vbd-tautological-mobius içindeki $h$ difeomorfizması aracılığıyla @eq:vbd-mobius-cocycle ile karşılaştırın. Hangi bileşen $A$'ya, hangisi $B$'ye karşılık gelir?
:::

::: exercise exr:vbd-pullback-double {level=2}
$f \colon S^1 \to S^1$, $f(z) = z^2$ olsun. $q = (\cos s, \sin s)$ yazın.

1. @eq:vbd-mobius-operations kullanarak $\sigma(q) = (q, [2s, 1])$ ifadesinin $f^*E_1$ demetinin iyi tanımlı bir kesiti olduğunu gösterin.
2. $f^*E_1$ demetinin aşikâr olduğu sonucunu çıkarın.
3. $f(z) = z^3$ için $f^*E_1$ aşikâr mıdır? @thm:vbd-line-bundles-circle içindeki işaret çarpımını ya da bir kesit kullanın.
:::

::: exercise exr:vbd-normal-level-set {level=2}
$F \colon \mathbb{R}^n \to \mathbb{R}^{n - m}$ pürüzsüz olsun, $c$ de $F$'nin bir regüler değeri olsun ve $M = F^{-1}(c)$ alın.

1. $\nabla F^1, \dots, \nabla F^{n - m}$ gradyanlarının $NM$ için bir global çatı olduğunu, dolayısıyla $NM$'nin aşikâr olduğunu gösterin.
2. $S^{n-1} \subseteq \mathbb{R}^n$ için ve $(\sqrt{x^2 + y^2} - 2)^2 + z^2 = 1$ simiti için çatıyı verin.
3. $\mathbf{N}(t)$, @eq:vbd-mobius-surface ile verilen Möbius yüzeyinin $(t, 0)$ noktasındaki birim normali $\mathbf{x}_t \times \mathbf{x}_s / \lvert \mathbf{x}_t \times \mathbf{x}_s \rvert$ olsun. $\mathbf{N}(t + 2\pi) = -\mathbf{N}(t)$ olduğunu gösterin ve bu yüzeyin $\mathbb{R}^3 \to \mathbb{R}$ biçiminde bir fonksiyonun regüler seviye kümesi olmadığı sonucunu çıkarın.
:::

::: exercise exr:vbd-tsn-sum {level=2}
$TS^n \oplus \varepsilon^1 \to S^n \times \mathbb{R}^{n+1}$, $(p, v, c) \mapsto (p, v + cp)$ dönüşümünün bir izomorfizma olduğunu gösterin. $TS^n \oplus NS^n$ demetinin aşikâr olduğu sonucunu ve $TS^n$ demetinin her $n$ için kararlı biçimde aşikâr olduğu sonucunu çıkarın. Hangi $n$ için $TS^n$'nin kendisinin aşikâr olduğunu biliyorsunuz?
:::

::: exercise exr:vbd-ts3-quaternion {level=3}
$S^3$ üzerinde, sağdan çarpımla, $Y_1(q) = qi$, $Y_2(q) = qj$, $Y_3(q) = qk$ olsun.

1. $Y_1, Y_2, Y_3$ alanlarını koordinatlarla yazın ve bunların $TS^3$ için bir global çatı olduğunu gösterin.
2. $Y_m(q) = \sum_l A_{lm}(q) X_l(q)$ olduğunu gösterin; burada $X_l$ alanları @eq:vbd-s3-frame içindeki alanlardır ve $A(q)$, sanal kuaterniyonlar üzerinde $v \mapsto qv\bar{q}$ dönüşümünün $i, j, k$ tabanındaki matrisidir.
3. $q = \cos\alpha + i\sin\alpha$ için $A(q)$ matrisini hesaplayın ve bunun bir dönme olduğunu gösterin. Hangi eksen etrafında ve hangi açıyla?
:::

::: exercise exr:vbd-tube-curve {level=3}
$\mathbf{c} \colon \mathbb{R} \to \mathbb{R}^3$, birim hızlı ve $L$ periyotlu pürüzsüz bir eğri olsun; görüntüsü $C$ gömülü bir çember olsun. $T = \mathbf{c}'$ alın.

1. $U$, $U(0) \perp T(0)$ ve $\lvert U(0) \rvert = 1$ koşullarıyla $U' = -(U \cdot T')\,T$ denklemini çözsün. Her $t$ için $U(t) \perp T(t)$ ve $\lvert U(t) \rvert = 1$ olduğunu, ayrıca $W = T \times U$ alanının $W' = -(W \cdot T')\,T$ denklemini sağladığını gösterin.
2. Bir $\alpha$ açısı için $U(L) = \cos\alpha \, U(0) + \sin\alpha \, W(0)$ olduğunu gösterin.
3. $V(t) = \cos(\alpha t/L)\,U(t) - \sin(\alpha t/L)\,W(t)$ olsun. $V(L) = V(0)$ olduğunu gösterin ve $V$ ile $T \times V$ alanlarının $NC$ için bir global çatı verdiği sonucunu çıkarın.
4. @thm:vbd-tubular teoremini kullanarak $C$ çevresindeki ince bir tüpün $S^1 \times D^2$ ile difeomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:vbd-line-bundles {level=3}
1. $L$, bir $M$ manifoldu üzerinde, geçiş fonksiyonlarının hepsi pozitif olan yerel aşikârlaştırmaları bulunan bir doğru demeti olsun. @thm:vbd-line-bundles-circle ispatındaki gibi bir birimin ayrışımı kullanarak $L$'nin aşikâr olduğunu gösterin.
2. Her manifold üzerindeki her $L$ doğru demeti için $L \otimes L$ demetinin aşikâr olduğu sonucunu çıkarın.
3. $[t, (v, w)] = [t + 2\pi, (-v, -w)]$ olmak üzere, $s_1[t] = [t, (\cos\tfrac{t}{2}, \sin\tfrac{t}{2})]$ ve $s_2[t] = [t, (-\sin\tfrac{t}{2}, \cos\tfrac{t}{2})]$ ifadelerinin $E_1 \oplus E_1$ demetinin iyi tanımlı kesitleri olduğunu gösterin. $E_1$ aşikâr olmadığı hâlde $E_1 \oplus E_1$ demetinin aşikâr olduğu sonucunu çıkarın.
:::

::: exercise exr:vbd-clutching-ts2 {level=3}
$S^2$'nin $\varphi_S$ haritasını $\bar\varphi_S = \rho \circ \varphi_S$ ile değiştirin; burada $\rho(u^1, u^2) = (u^1, -u^2)$.

1. $\varphi_N$ ve $\bar\varphi_S$ haritaları için $TS^2$'nin yapıştırma fonksiyonunun $\rho \, c_{TS^2}(\theta)$ olduğunu ve bunun $\pi - 2\theta$ açılı dönme olduğunu gösterin.
2. Determinantı $1$ olmak üzere, dolanım sayısının $-2$ olduğu sonucunu çıkarın.
3. İşaretin neden değiştiğini açıklayın. Sabit bir $B$ yansıması için $w(BA) = -w(A)$ ve $w(AB) = w(A)$ olduğunu gösterin.
4. Karmaşık gösterimde $\bar\varphi_S \circ \varphi_N^{-1}(u) = 1/u$ olur. Yapıştırma fonksiyonunu, $\lvert u \rvert = 1$ çemberi üzerinde $1/u$ fonksiyonunun karmaşık türeviyle çarpma olarak okuyun.
:::

::: exercise exr:vbd-steenrod {level=4 source=steenrod1951}
Steenrod'un *The Topology of Fibre Bundles* [@steenrod1951] kitabının I. Kesiminin koordinat demetleri hakkındaki ilk kısımlarını ve II. Kesiminin küreler üzerindeki demetler hakkındaki kısmını okuyun. Steenrod $g_{ji}$ koordinat dönüşümlerini nasıl yazıyor ve onlardan hangi koşulları istiyor? Bunları @eq:vbd-cocycle ile karşılaştırın. Verilen koordinat dönüşümlerinden bir demeti nasıl kuruyor? $S^n$ üzerindeki bir demetin karakteristik dönüşümü nedir ve bu, @def:vbd-clutching içindeki yapıştırma fonksiyonuyla nasıl ilişkilidir?
:::

::: exercise exr:vbd-milnorstasheff {level=4 source=milnorstasheff1974}
Milnor ve Stasheff'in *Characteristic Classes* [@milnorstasheff1974] kitabının Kısım 2 ve 3'ünü okuyun. Vektör demetlerinin hangi örneklerini ilk olarak veriyorlar? $\mathbb{R}P^n$ üzerindeki kanonik doğru demetinin aşikâr olmadığını nasıl ispatlıyorlar ve bu ispat @prop:vbd-tautological-nontrivial ispatıyla nasıl karşılaştırılır? Whitney toplamını Kartezyen çarpım ve bir geri çekme aracılığıyla nasıl tanımlıyorlar ve bu neden @def:vbd-whitney-sum ile uyuşuyor?
:::

::: exercise exr:vbd-compute {level=2 compute=true}
`examples/G4/bundle` paketinde `Transition`, `CocycleDefect`, `Mul`, `Winding`, `TS2Clutching` ve `Rotation` vardır.

1. $n = 3, 4, 5, 8$ ve $100$ için `Winding(TS2Clutching(1), n)` çalıştırın. Her çıktıyı açının gerçek adımı olan $4\pi/n$ ile açıklayın. $n = 4$ neden bir sınır durumudur?
2. @exr:vbd-clutching-ts2 içindeki yapıştırma fonksiyonunun dolanım sayısını, `Mul` kullanarak `Winding` ile hesaplayın.
3. $\theta \mapsto R_1(\theta) \, \operatorname{diag}(1, -1) \, R_1(\theta)^{-1}$ döngüsünü yazın. `Winding` ne döndürür ve neden?
:::

::: exercise exr:vbd-lean {level=2 lean=true}
Mathlib'de `Bundle.Trivial B F`, $B \times F$ çarpım demetidir ve $B$ üzerinde lifi $F$ olan bir demet olarak görülür. `VectorBundle ℝ F E` sınıfı, lifleri $F$ normlu uzayında olan bir `E` demetinin topolojik bir vektör demeti olduğunu söyler. Çarpım demetinin bir vektör demeti olduğunu gösterin.

```lean
example (B F : Type*) [TopologicalSpace B] [NormedAddCommGroup F] [NormedSpace ℝ F] :
    VectorBundle ℝ F (Bundle.Trivial B F) := by
  sorry
```
:::

::: lean exr:vbd-lean
:::
