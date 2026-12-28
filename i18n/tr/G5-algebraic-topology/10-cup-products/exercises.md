---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/10-cup-products/exercises.md
source_hash: "dc69a40f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cup-torus-table {level=1}
Simidin @prop:cup-torus önermesindeki Delta kompleksini alın.

1. $x, y \in \{ a, b, c \}$ için dokuz $x^* \smile y^*$ kozincirini hesaplayın.
2. @eq:cup-torus içindeki çarpımları bunlardan çift doğrusallıkla elde edin.
3. $c^*$ bir koçevrim olmadığı hâlde $c^* \smile c^*$'ın $0$ olduğunu gösterin.
:::

::: exercise exr:cup-s2xs2 {level=1}
$u$, $H^2(S^2)$'yi üretsin ve $H^*(S^2 \times S^2)$'de $x = u \times 1$ ve $y = 1 \times u$ olsun.

1. @thm:cup-kunneth ile her grubun bir tabanını bulun ve $x^2 = y^2 = 0$ ve $x y = y x = u \times u$ olduğunu gösterin.
2. $(x + y)^2 = 2 \, u \times u$ olduğunu gösterin.
3. $S^2 \times S^2$ ile $S^2 \vee S^2 \vee S^4$'ün gruplarının aynı olduğunu, ama bu uzayların homotopi denk olmadığını gösterin.
:::

::: exercise exr:cup-odd-square {level=1}
$p$ ve $q$ tek sayılar olsun ve $a \in H^p(X)$ ve $b \in H^q(X)$ olsun.

1. $(a + b)^2 = a^2 + b^2$ ve $(a b)^2 = - a^2 b^2$ olduğunu gösterin.
2. Kısım 10.2'deki $2 a^2 = 0$'ı kullanarak her $k \ge 2$ için $2 a^k = 0$ olduğunu gösterin.
3. $H^2(T^n)$'nin serbest olmasını ya da @prop:cup-tn önermesini kullanarak, her $\alpha \in H^1(T^n)$ için $\alpha \smile \alpha = 0$ olduğunu gösterin.
:::

::: exercise exr:cup-h0 {level=1}
$X$ yol bağlantılı olsun.

1. $H^0(X; R) \cong R$ olduğunu ve bu grubu sabit kozincirin $1$ sınıfının gerdiğini gösterin.
2. $r \in R = H^0(X; R)$ ve her $a$ sınıfı için $r \smile a = r a$ olduğunu gösterin.
3. $X$'in $X_1$ ve $X_2$ olmak üzere iki yol bileşeni olsun ve $e_i \in H^0(X)$, $X_i$ üzerinde $1$ ve öteki bileşen üzerinde $0$ olsun. $e_1 + e_2 = 1$, $e_i^2 = e_i$ ve $e_1 e_2 = 0$ olduğunu gösterin.
:::

::: exercise exr:cup-klein {level=2}
@ex:cup-klein örneğini kullanın.

1. $x \smile x \ne 0$ olan bütün $x \in H^1(K; \mathbb{Z}/2)$ sınıflarını bulun.
2. $H^*(K; \mathbb{Z}/2)$ ve $H^*(T^2; \mathbb{Z}/2)$'nin, grupları aynı olduğu hâlde, halka olarak izomorf olmadığını gösterin.
3. $x \mapsto x \smile x$'in bir $H^1(K; \mathbb{Z}/2) \to H^2(K; \mathbb{Z}/2)$ homomorfizması olduğunu gösterin ve çekirdeğini bulun.
:::

::: exercise exr:cup-genus {level=2}
@prop:cup-surfaces önermesini kullanın.

1. $H^1(M_g)$'deki her $x \ne 0$ için $x \smile y \ne 0$ olan bir $y \in H^1(M_g)$ bulunduğunu gösterin.
2. $g \ge 1$ olsun. $M_g$'nin, $\tilde{H}^*(X) \ne 0$ ve $\tilde{H}^*(Y) \ne 0$ olan iki CW kompleksinin bir $X \vee Y$ kama toplamına homotopi denk olmadığını gösterin.
3. $H^1(M_g)$'den $\operatorname{Hom}(H^1(M_g), H^2(M_g))$'ye giden $x \mapsto (y \mapsto x \smile y)$ dönüşümünün rankını bulun.
:::

::: exercise exr:cup-cpn-maps {level=2}
1. $\mathbb{C}P^3$ ve $S^2 \times S^4$'ün gruplarının aynı, ama halkalarının farklı olduğunu gösterin.
2. Her $S^4 \to \mathbb{C}P^2$ dönüşümünün $H^4$ üzerinde $0$ indüklediğini gösterin.
3. $q \colon \mathbb{C}P^2 \to \mathbb{C}P^2 / \mathbb{C}P^1 \cong S^4$ bölüm dönüşümü olsun. $q s \simeq 1$ olan bir $s \colon S^4 \to \mathbb{C}P^2$ dönüşümü olmadığını gösterin.
:::

::: exercise exr:cup-s1xs2 {level=2}
1. $H^*(S^1 \times S^2)$ halkasını @thm:cup-kunneth ile bulun.
2. $S^1 \times S^2$ ve $S^1 \vee S^2 \vee S^3$'ün gruplarının aynı olduğunu gösterin.
3. Halkalarının farklı olduğunu ve temel gruplarının onları birbirinden ayırmadığını gösterin.
:::

::: exercise exr:cup-torus-degree {level=2}
$f \colon T^2 \to T^2$ bir dönüşüm olsun ve @prop:cup-torus önermesindeki tabanda $f^* \alpha = k \alpha + l \beta$ ve $f^* \beta = m \alpha + n \beta$ olsun.

1. $f^* \gamma = (k n - l m) \gamma$ olduğunu gösterin.
2. Simidin, $H^1$ üzerinde birim dönüşüm olan bir dönüşümünün $H^2$ üzerinde de birim dönüşüm olduğu sonucunu çıkarın.
3. $f^* \gamma = 5 \gamma$ olan bir dönüşüm bulun.
:::

::: exercise exr:cup-compute {level=2 compute=true}
`examples/G5/cup/cup.go` dosyasındaki `FromFacets`, `Cup`, `Coboundary` ve `Table` fonksiyonlarını kullanın.

1. @eq:cup-leibniz formülünü ve birleşmeliliği, $7$ köşeli simidin rastgele kozincirleri üzerinde kontrol edin.
2. @alg:cup-table algoritmasının matrisini simit ve $M_2$ için $2$ ve $3$ modülünde, $6$ köşeli $\mathbb{R}P^2$ ve Klein şişesi için $2$ modülünde hesaplayın. Kısım 10.3 ile karşılaştırın ve `Table`'ın son ikisi için $3$ modülünde neden başarısız olduğunu açıklayın.
3. `Polygon` ile, $a a b b c c$ kelimesinin $N_3$ yüzeyi için $2$ modülünde matrisi hesaplayın. Sonucu, @prop:cup-surfaces ispatındaki gibi, bir $N_3 \to \mathbb{R}P^2 \vee \mathbb{R}P^2 \vee \mathbb{R}P^2$ bölüm dönüşümüyle açıklayın.
:::

::: exercise exr:cup-lean-square {level=2 lean=true}
$\mathbb{Z}$ üzerindeki dış cebirde $1$ dereceli bir sınıfın karesi $0$'dır. Bunu `ExteriorAlgebra.ι_sq_zero` ile ispatlayın, sonra $1$ dereceli iki sınıfın, @prop:cup-tn önermesindeki gibi, ters değişmeli olduğunu ispatlayın.

```lean
import Mathlib.LinearAlgebra.ExteriorAlgebra.Basic

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ x = 0 := by
  sorry

example {M : Type*} [AddCommGroup M] [Module ℤ M] (x y : M) :
    ExteriorAlgebra.ι ℤ x * ExteriorAlgebra.ι ℤ y =
      -(ExteriorAlgebra.ι ℤ y * ExteriorAlgebra.ι ℤ x) := by
  sorry
```
:::

::: lean exr:cup-lean-square
:::

::: exercise exr:cup-commutative-proof {level=3}
Bu alıştırma @thm:cup-commutative teoremini tamamlar.

1. $\varepsilon_n = (-1)^n \varepsilon_{n-1}$ olduğunu kontrol edin ve ispatın 1. adımını bitirin.
2. $(p+q)(p+q+1)/2 = p(p+1)/2 + q(q+1)/2 + p q$ eşitliğini ve tersine çevrilmiş simpleksin 3. adımda kullanılan yüzlerini kontrol edin.
3. Adım 2'deki $D$ dönüşümlerinin $C_\bullet(A)$'yı $C_\bullet(A)$'nın içine gönderdiğini gösterin ve $H^*(X, A; R)$ için teoremi çıkarın.
:::

::: exercise exr:cup-rpn-proof {level=3}
Bu alıştırma, 1. maddeyi ispatlayarak @thm:cup-projective teoremini tamamlar.

1. $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \to H^k(\mathbb{R}P^{n-1}; \mathbb{Z}/2)$ kısıtlamasının $k \le n - 1$ için bir izomorfizma olduğunu gösterin.
2. $1 \le i \le n - 1$ için $P \cong \mathbb{R}P^i$, $Q \cong \mathbb{R}P^{n-i}$, $A$, $B$ ve $U \cong \mathbb{R}^n$'yi Kısım 10.5'teki gibi tanımlayın ve @eq:cup-projective-diagram diyagramını yazın.
3. @lem:cup-local lemmasını $\mathbb{Z}/2$ katsayılarıyla kullanarak düşey dönüşümlerin izomorfizma olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:cup-borsuk-ulam-proof {level=3}
Bu alıştırma @thm:cup-borsuk-ulam teoremini öteki biçimleriyle tamamlar.

1. Madde 2'nin madde 1'i gerektirdiğini, dolayısıyla iki maddenin denk olduğunu gösterin.
2. $S^n$, $F_1, \ldots, F_{n+1}$ kapalı kümelerinin birleşimi ise bir $F_i$'nin bir $x$, $-x$ ikilisini içerdiğini gösterin. $f(x) = (d(x, F_1), \ldots, d(x, F_n))$'yi kullanın.
3. Her $g \colon S^n \to \mathbb{R}^n$ tek dönüşümünün bir sıfırı olduğunu gösterin.
:::

::: exercise exr:cup-ham-sandwich {level=3}
Bu alıştırma @cor:cup-ham-sandwich sonucunu tamamlar.

1. $\triangle$ simetrik fark olmak üzere, $|f_i(u) - f_i(v)| \le \operatorname{vol}(A_i \cap (S_u \triangle S_v))$ olduğunu gösterin.
2. $A_i$, yarıçapı $r$ olan yuvarın içinde olsun. Hem $u' \ne 0$ için hem de $u = (\pm 1, 0)$ için, $v \to u$ iken $\operatorname{vol}(A_i \cap (S_u \triangle S_v)) \to 0$ olduğunu gösterin ve $f$'nin sürekli olduğu sonucunu çıkarın.
3. Düzlemde sonlu iki nokta kümesi verilsin. İki kümenin her birini iki yarıya ayıran bir doğru bulunduğunu gösterin; burada doğrunun üzerindeki noktalar iki yandan herhangi birinde sayılabilir.
:::

::: exercise exr:cup-tn-cover {level=3}
$U \to X$ içerme dönüşümü sabit bir dönüşüme homotop ise bir $U \subseteq X$ açık kümesi $X$'te büzülebilirdir.

1. $H^n(T^n)$'de $\alpha_1 \alpha_2 \cdots \alpha_n \ne 0$ olduğunu ve $H^*(T^n)$'de pozitif dereceli $n + 1$ sınıfın her çarpımının $0$ olduğunu gösterin.
2. $U \subseteq X$ açık ve $X$'te büzülebilir olsun ve $k \ge 1$ olmak üzere $a \in H^k(X; R)$ olsun. $a$'nın, $H^k(X, U; R)$'nin bir sınıfının görüntüsü olduğunu gösterin.
3. Her $U_i$ açık ve $X$'te büzülebilir olmak üzere $X = U_1 \cup \cdots \cup U_m$ olsun. Pozitif dereceli $m$ sınıfın her çarpımının $0$ olduğunu gösterin. $T^n$'nin böyle $n$ kümenin bir birleşimi olmadığı sonucunu çıkarın.
:::

::: exercise exr:cup-whitney1938b {level=4 source=whitney1938b}
Whitney, köşeleri sıralı bir simpleksel kompleks üzerindeki kozincirlerin çarpımlarını ön yüzler ve arka yüzlerle tanımladı.

1. Bir dörtyüzlünün sınırının köşelerinin iki sıralamasını ve çarpımları bu iki sıralama için farklı olan iki $1$-kozincir verin.
2. İki çarpımın kohomolojide aynı olduğunu @thm:cup-properties teoreminin 3. maddesiyle gösterin.
3. Whitney ayrıca bir kozincir ile bir zincirin bir çarpımını tanımladı. $\varphi \frown \sigma = \varphi(\sigma | [v_0, \ldots, v_p]) \, \sigma | [v_p, \ldots, v_n]$ diye tanımlayın ve $\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$ olduğunu gösterin.
:::

::: exercise exr:cup-hopf1931 {level=4 source=hopf1931}
Hopf değişmezini iki noktanın ters görüntülerinin bağlanma sayılarıyla tanımladı.

1. $h^{-1}([1 : 0])$ ve $h^{-1}([0 : 1])$'in $S^3$'teki $C_1 = \{ (\lambda, 0) \}$ ve $C_2 = \{ (0, \lambda) \}$ çemberleri olduğunu gösterin.
2. $(0, -1) \in \mathbb{C}^2$'den stereografik izdüşüm, $C_2$'nin o nokta dışındaki kısmını bir doğruya, $C_1$'i ise bir çembere gönderir. Doğrunun, çemberin sınırladığı bir diskle tek bir noktada kesiştiğini gösterin.
3. $S^3 \setminus C_1$'in $C_2$ üzerine bir deformasyon retraksiyonu olduğunu gösterin ve $C_2$'nin, $C_1$'in tümleyeninde bir noktaya büzülemeyeceği sonucunu çıkarın.
:::
