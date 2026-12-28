---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/11-regular-local-rings/exercises.md
source_hash: "0afb82c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rlr-cusp {level=1}
$A$, $y^2 = x^3$ sivri noktasının orijindeki yerel halkası olsun. Tanımlardan $\operatorname{edim} A = 2$ ve $\dim A = 1$ olduğunu gösterin. Uzunluğu $1$ olan bir asallar zinciri verin.
:::

::: exercise exr:rlr-dvr-examples {level=1}
$\mathbb{Z}_{(p)}$ ve $k[[x]]$'in, boyutu $1$ olan düzenli yerel halkalar olduğunu gösterin. Her biri için iki farklı düzenli parametre sistemi verin.
:::

::: exercise exr:rlr-cone-vertex {level=1}
$xz = y^2$ konisinin orijindeki yerel halkasının gömme boyutunun $3$, boyutunun $2$ olduğunu gösterin. Sonra $(1, 1, 1)$ noktasında iki sayıyı da hesaplayın.
:::

::: exercise exr:rlr-table {level=1}
Dört yerel halka için $\dim A$ ve $\operatorname{edim} A$'yı hesaplayın ve hangilerinin düzenli olduğunu söyleyin: $\mathbb{Z}/8$, $k[x, y]/(xy)$ eksenlerinin $(0, 0)$ ve $(1, 0)$'daki yerel halkaları ve $k[x, y]/(x^2, xy)$'nin $(0, 0)$'daki yerel halkası.
:::

::: exercise exr:rlr-polynomial-local {level=2}
@prop:rlr-polynomial-local önermesinin ispatını, $x \mapsto \sqrt 2$, $y \mapsto \sqrt 3$ ve $z \mapsto \sqrt 6$ olan $\mathbb{Q}[x, y, z] \to \mathbb{R}$'nin $\mathfrak{n}$ çekirdeği için izleyin.

1. $K_1$, $K_2$ ve $K_3$ cisimlerini ve $\mathfrak{n}$'nin $h_1, h_2, h_3$ üreteçlerini bulun.
2. Genel ispatta $K_{i-1}[x_i] \to K_i$, indüklenen dönüşüm olsun. Çekirdeğinin, $x_i$'nin sınıfının $K_{i-1}$ üzerindeki minimal polinomuyla üretildiğini gösterin.
3. $\dim_k P/\mathfrak{n}$'nin bu minimal polinomların derecelerinin çarpımı olduğunu çıkarın.
:::

::: exercise exr:rlr-dimension-one {level=2}
$A$, $(\pi)$ maksimal ideali esas olan bir yerel Noether halkası olsun.

1. $A$'nın sıfırdan farklı her elemanının, $u$ tersinir ve $r \ge 0$ olmak üzere $u\pi^r$ olduğunu gösterin.
2. $\pi^n = 0$ ve $\pi^{n-1} \ne 0$ olduğunu varsayın. $A$'nın ideallerini listeleyin ve $\dim A = 0$ ve $\ell(A) = n$ olduğunu gösterin. Her $n \ge 1$ için bir örnek verin.
3. @prop:rlr-dimension-one önermesini @thm:rlr-domain ve @thm:dede-dvr teoremlerinden yeniden ispatlayın.
:::

::: exercise exr:rlr-quotient {level=2}
$A = k[x, y, z]_{(x, y, z)}$ olsun.

1. $k$ içinde $2 \ne 0$ olmak üzere, $A/(x + yz, y)$, $A/(z - xy)$, $A/(xy, z)$ ve $A/(x - y^2, x + y^2)$ halkalarından hangilerinin düzenli olduğuna @prop:rlr-quotient ile karar verin.
2. $B$, boyutu $d$ olan düzenli bir yerel halka ve $x_1, \dots, x_d$ düzenli bir parametre sistemi olsun. Her $i$ için $(x_1, \dots, x_i)$'nin, yüksekliği $i$ olan bir asal olduğunu gösterin.
3. $I$ ve $J$, $B$'nin, $B/I$ ve $B/J$ düzenli ve boyutları $a$ ve $b$ olacak biçimde idealleri olsun ve $I + J = \mathfrak{m}$ olduğunu varsayın. $a + b \le d$ olduğunu gösterin.
:::

::: exercise exr:rlr-node {level=2}
$f = y^2 - x^2 - x^3$, cebirsel kapalı bir $k$ cismi üzerinde olsun. $f = 0$'ın, Jacobi matrisinin rankı $0$ olan bütün noktalarını bulun. Karakteristik $2$ ve $3$'ü de ele alın. Sonra karakteristik $0$'da $(3, 6)$'daki teğet doğrusunu bulun.
:::

::: exercise exr:rlr-twisted-cubic {level=2}
$k$ cebirsel kapalı ve $X = \{(t, t^2, t^3)\} \subset k^3$ olsun.

1. $I(X) = (y - x^2, z - x^3)$ ve $k[X] \cong k[t]$ olduğunu gösterin. $X$'in her noktada düzenli olduğunu türevler olmadan çıkarın.
2. $y - x^2$ ve $(z - x^3)^2$ polinomlarının sıfır kümesi aynı $X$'tir. $X$'in noktalarında bunların Jacobi matrisinin rankını hesaplayın. Bu neden @thm:rlr-jacobian ile çelişmez?
:::

::: exercise exr:rlr-sqrt3 {level=2}
$A = \mathbb{Z}[\sqrt{-3}]$ ve $\mathfrak{p} = (2, 1 + \sqrt{-3})$ olsun.

1. $A/\mathfrak{p} \cong \mathbb{F}_2$ ve $\mathfrak{p}^2 = 2\mathfrak{p}$ olduğunu gösterin.
2. $\mathfrak{p}/\mathfrak{p}^2$'nin $4$ elemanı olduğunu ve $A_{\mathfrak{p}}$'nin boyutunun $1$, gömme boyutunun $2$ olduğunu çıkarın.
3. Aynısını $\mathbb{Z}[\sqrt{-5}]$ içindeki $\mathfrak{q} = (2, 1 + \sqrt{-5})$ için yapın. $\mathfrak{q}^2 = (2)$ olduğunu ve $\mathfrak{q}$'daki yerelleştirmenin düzenli olduğunu gösterin.
:::

::: exercise exr:rlr-domain {level=3}
@thm:rlr-domain teoremini @thm:rlr-graded teoreminden yeniden ispatlayın. $A$ bir yerel Noether halkası ve $G = \operatorname{gr}_{\mathfrak{m}}(A)$ olsun.

1. Sıfırdan farklı her $a \in A$ için $a \in \mathfrak{m}^r$ olan en büyük bir $r$ bulunduğunu gösterin. $a$'nın baş formu, $a$'nın $\mathfrak{m}^r/\mathfrak{m}^{r+1}$ içindeki sınıfıdır.
2. $G$ bir tamlık bölgesi ise $A$'nın da bir tamlık bölgesi olduğunu gösterin ve teoremi çıkarın.
3. $G$ bir tamlık bölgesi değilken $A$'nın bir tamlık bölgesi olabileceğini sivri noktayla gösterin.
:::

::: exercise exr:rlr-graded {level=3}
$(A, \mathfrak{m}, k)$, boyutu $d \ge 1$ olan ve $\mathfrak{m} = (x_1, \dots, x_d)$ olan bir yerel Noether halkası olsun. Bu alıştırma @thm:rlr-graded teoremini elemanlarla ifade eder.

1. $g$, $S = k[X_1, \dots, X_d]$ içinde derecesi $s \ge 1$ olan bir form ve $g \neq 0$ olsun. $\varphi(g) = 0$ varsayımı altında @eq:rlr-too-small eşitsizliğini ispatlayın ve sağ tarafının baş terimini bulun.
2. $F \in A[X_1, \dots, X_d]$, derecesi $s$ olan ve $F(x_1, \dots, x_d) = 0$ olan bir form olsun. $F$'nin bütün katsayılarının $\mathfrak{m}$ içinde olduğunu gösterin.
3. $d = 2$ için, $A$ içinde $ax_1 = bx_2$ olmasının, bir $c \in A$ için $a = cx_2$ ve $b = cx_1$ olmasını zorunlu kıldığını gösterin.
:::

::: exercise exr:rlr-completion {level=3}
$(A, \mathfrak{m}, k)$, $A \to k$ dönüşümünün $k$ üzerine izomorf olarak götürdüğü bir $K$ cismi içeren, boyutu $d$ olan düzenli bir yerel halka olsun. $x_1, \dots, x_d$ düzenli bir parametre sistemi olsun.

1. $X_i \mapsto x_i$'nin bir $\psi : K[[X_1, \dots, X_d]] \to \hat A$ homomorfizması tanımladığını gösterin.
2. Bir serinin terimlerini derece derece bularak $\psi$'nin örten olduğunu gösterin.
3. $\hat A$ için @thm:rlr-graded ile $\psi$'nin birebir olduğunu gösterin. Demek ki $A$ bir formal kuvvet serileri halkasına gömülür.
4. $\mathbb{Q}$ üzerinde $x^2 + (y - 1)^2 = 1$ çemberi için orijinde $y$'yi $x$'in bir kuvvet serisi olarak $3$. mertebeye kadar yazın.
:::

::: exercise exr:rlr-hypersurface {level=3}
$k$ cebirsel kapalı, $f \in P = k[x_1, \dots, x_n]$ indirgenemez ve $X = V(f)$ olsun.

1. $I(X) = (f)$ ve $\dim k[X] = n - 1$ olduğunu gösterin. $X$ için @thm:rlr-jacobian teoremini @cor:rlr-hypersurface ve @eq:rlr-taylor sonuçlarından ispatlayın.
2. Bütün $\partial f/\partial x_j$'lerin $X$ üzerinde sıfır olduğunu varsayın. Polinom olarak $0$ olduklarını gösterin.
3. $\operatorname{char} k = p > 0$ olduğunu ve $f$'nin bir $p$'inci kuvvet olduğunu çıkarın; bu yanlıştır. Demek ki $X$'in düzenli bir noktası vardır.
:::

::: exercise exr:rlr-zariski {level=4 source=zariski1947}
Mükemmel olmayan bir cisim üzerinde, türevlerle yapılan test başarısız olduğunda bir yerel halka düzenli olabilir. $\operatorname{char} k = p > 0$ olsun ve $t \in k$'nin $k$ içinde $p$'inci kökü olmasın. $P = k[x, y]$ içinde $f = y^2 - x^p + t$ ve $\mathfrak{n} = (y, x^p - t)$ koyun.

1. $\mathfrak{n}$'nin, $f$'yi içeren bir maksimal ideal olduğunu ve $(P/(f))_{\mathfrak{n}}$'nin, yerel üreteci $y$ olan bir DVR olduğunu gösterin.
2. $\partial f/\partial x$ ve $\partial f/\partial y$'nin $\mathfrak{n}$ içinde olduğunu gösterin. Demek ki Jacobi matrisinin $P/\mathfrak{n}$ üzerindeki rankı $0$'dır.
3. $K$, $k$'nin bir cebirsel kapanışı ve $\tau \in K$, $\tau^p = t$ olan bir eleman olsun. $K[x, y]/(f)$'nin $(\tau, 0)$'daki yerel halkasının düzenli olmadığını gösterin.
4. $k$ herhangi bir cisim, $\mathfrak{n}$, $k[x_1, \dots, x_n]$'nin kalan sınıfı cismi $\kappa$ olan bir maksimal ideali ve $I = (f_1, \dots, f_m) \subseteq \mathfrak{n}$ olsun. $r$, $(\partial f_i/\partial x_j)$'nin $\kappa$ üzerindeki rankı olsun. $P/I$'nın $\mathfrak{n}$'deki $A$ yerel halkası için $\operatorname{edim} A \le n - r$ olduğunu gösterin. Demek ki $r = n - \dim A$ olması, $A$'nın düzenli olmasını gerektirir.
:::

::: exercise exr:rlr-ufd {level=4 source=auslanderbuchsbaum1959}
Auslander ve Buchsbaum her düzenli yerel halkanın bir tek türlü çarpanlama bölgesi olduğunu ispatladı. $(A, \mathfrak{m}, k)$, boyutu $d \ge 2$ olan düzenli bir yerel halka ve $\mathfrak{p}$, yüksekliği $1$ olan bir asal olsun.

1. $\mathfrak{m}^2$'nin dışında ve $\mathfrak{p}$'nin dışında bir $x \in \mathfrak{m}$ bulunduğunu ve $B = A/(x)$'in, boyutu $d - 1$ olan düzenli bir yerel halka olduğunu gösterin.
2. $\mathfrak{p}$'nin $B$ içindeki görüntüsünün bir esas ideal olduğunu varsayın. $\mathfrak{p}$'nin esas ideal olduğunu gösterin.
3. $d = 2$ olsun. $A$'nın bir tek türlü çarpanlama bölgesi olduğunu gösterin.
4. $d = 3$ için 3. maddenin hangi adımı bozulur?
:::

::: exercise exr:rlr-compute {level=2 compute=true}
$\mathbb{Q}$ üzerinde $y^2 = x^3 + x^2$, $y^2 = x^3$ ve $y^2 = x^3 - x$ eğrilerini alın.

1. Her eğri üzerinde, $a$ ve $b$'nin paylarının ve paydalarının mutlak değeri en çok $12$ olan $(a, b)$ noktalarını listeleyin. Bunların her birinde @alg:rlr-jacobian algoritmasını çalıştırın ve tekil olanları bulun.
2. Bu arama sonlu sayıda rasyonel noktayı görür. Eğrilerin, koordinatları $\mathbb{Q}$'nun bir cebirsel kapanışında olanlar arasında bile, başka tekil noktası olmadığını elle gösterin.
3. Üçüncü eğrinin hangi karakteristiklerde tekil bir noktası vardır?
:::

::: exercise exr:rlr-lean {level=2 lean=true}
Mathlib bir yerel halkanın kotanjant uzayını `CotangentSpace` olarak yazar. Bu uzayın ancak ve ancak yerel Noether halkası bir cisim ise sıfır olduğunu ispatlayın.

```lean
import Mathlib

open IsLocalRing

example (R : Type*) [CommRing R] [IsLocalRing R] [IsNoetherianRing R] :
    Module.finrank (ResidueField R) (CotangentSpace R) = 0 ↔ IsField R := by
  sorry
```
:::

::: lean exr:rlr-lean
:::
