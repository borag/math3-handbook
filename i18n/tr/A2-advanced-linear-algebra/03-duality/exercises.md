---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/03-duality/exercises.md
source_hash: "a5f87875"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dual-basis-r2 {level=1}
$\mathbb{R}^2$ uzayının $b_1 = (1, 2)$, $b_2 = (3, 4)$ tabanının dual tabanını bulun. Dört $\varphi_i(b_j)$ değerini kontrol edin ve dual tabanı kullanarak $(5, 6)$ vektörünün koordinatlarını bulun.
:::

::: exercise exr:dual-basis-r3 {level=1}
$\mathbb{R}^3$ uzayının $(1, 0, 0)$, $(1, 1, 0)$, $(1, 1, 1)$ tabanının dual tabanını bulun. Sonra $\varphi(x, y, z) = x + y + z$ fonksiyonelini bu dual tabanda yazın.
:::

::: exercise exr:dual-annihilator-compute {level=1}
1. $\mathbb{R}^3$ içinde $(1, 2, 3)$ vektörünün gerdiği doğrunun sıfırlayanının bir tabanını bulun.
2. $\mathbb{R}^3$ içinde $x + y + z = 0$ düzleminin sıfırlayanının bir tabanını bulun.
3. @eq:dual-annihilator-dimension bağıntısını iki durumda da kontrol edin.
:::

::: exercise exr:dual-functionals-polys {level=1}
$\mathcal{P}_2$ uzayından $\mathbb{R}$'ye giden aşağıdaki dönüşümlerden hangileri doğrusal fonksiyoneldir? Fonksiyonel olan her biri için satırını $1, x, x^2$ tabanında yazın.

1. $p \mapsto p(2)$.
2. $p \mapsto p(0)^2$.
3. $p \mapsto p'(1)$.
4. $p \mapsto \int_0^1 x \, p(x) \, dx$.
5. $p \neq 0$ için $p \mapsto \deg p$ ve $0 \mapsto 0$.
:::

::: exercise exr:dual-derivative {level=2}
$D$, $\mathcal{P}_3$ üzerindeki türev olsun. $\varphi_0, \dots, \varphi_3$ de $1, x, x^2, x^3$ tabanının dual tabanı olsun; yani $\varphi_k$, $x^k$'nin katsayısını okur.

1. $D'(\operatorname{ev}_1)$ fonksiyonelini $\varphi_0, \dots, \varphi_3$ tabanında yazın.
2. $D'$ dönüşümünün matrisini $\varphi_0, \dots, \varphi_3$ tabanında bulun ve bunun $D$ matrisinin devriği olduğunu kontrol edin.
3. $\ker D'$ ve $D'$ dönüşümünün rankını bulun, @eq:dual-kernel bağıntısını kontrol edin.
:::

::: exercise exr:dual-lagrange-nodes {level=2}
$\mathbb{R}$ içinde $-1, 0, 1$ düğümlerini alın.

1. Bu düğümler için $\mathcal{P}_2$ uzayının $l_{-1}, l_0, l_1$ Lagrange tabanını yazın.
2. Düğümlerde 2, 1, 4 değerlerini alan, derecesi en çok 2 olan polinomu bulun.
3. $\mathcal{P}_2$ üzerindeki $p \mapsto p'(0)$ fonksiyonelini $\operatorname{ev}_{-1}$, $\operatorname{ev}_0$ ve $\operatorname{ev}_1$ fonksiyonellerinin bir bileşimi olarak yazın.
:::

::: exercise exr:dual-onto-injective {level=2}
$T \colon V \to W$ doğrusal olsun ve $V$ ile $W$ sonlu boyutlu olsun. Ancak ve ancak $T$ birebir ise $T'$ dönüşümünün örten olduğunu gösterin. @thm:dual-map-rank teoremini kullanın.
:::

::: exercise exr:dual-rules {level=2}
$V$ ve $W$ vektör uzayları olsun.

1. $S, T \colon V \to W$ doğrusal dönüşümleri ve $c$ skaleri için $(S + T)' = S' + T'$ ve $(cT)' = c T'$ olduğunu gösterin.
2. $T \mapsto T'$ dönüşümünün $\operatorname{Hom}(V, W)$ uzayından $\operatorname{Hom}(W^{*}, V^{*})$ uzayına giden doğrusal bir dönüşüm olduğu sonucunu çıkarın.
3. Bu dönüşümün birebir olduğunu ve $V$ ile $W$ sonlu boyutlu olduğunda bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:dual-quadrature-compute {level=2 compute=true}
$[0, 3]$ aralığında $0, 1, 2, 3$ düğümleri için `examples/A2/dual` programını ya da kendi programınızı, kesin rasyonel aritmetikle kullanın.

1. $\mathcal{P}_3$ üzerinde kesin olan $\int_0^3 p = \sum_i w_i p(i)$ kuralının ağırlıklarını bulun.
2. Kuralın $x^3$ için kesin olduğunu kontrol edin ve $x^4$ için hatayı hesaplayın.
:::

::: exercise exr:dual-lean {level=2 lean=true}
Lean ve Mathlib'de `Module.Dual K V` dual uzaydır ve `b.dualBasis`, bir `b` tabanının dual tabanıdır. Bir `f` doğrusal dönüşümünün dual dönüşümü `f.dualMap`, bir `U` alt uzayının sıfırlayanı ise `U.dualAnnihilator` ile gösterilir. Bir `K` cismi ve üzerindeki `V`, `W` uzayları için aşağıdakileri ifade edin ve ispatlayın.

1. Sonlu bir tür ile indislenmiş bir `b` tabanı için `b.dualBasis i (b j)`, `j = i` ise `1`, aksi hâlde `0` olur.
2. `f.dualMap ψ v = ψ (f v)`.
3. `V` sonlu boyutluysa `finrank K U + finrank K U.dualAnnihilator = finrank K V` olur.
:::

::: lean exr:dual-lean
:::

::: exercise exr:dual-annihilator-basis-proof {level=3}
$V$ uzayının boyutu $n$ olsun. Bir $W$ alt uzayının $b_1, \dots, b_k$ tabanını, $V$ uzayının $b_1, \dots, b_n$ tabanına genişletin ve dual taban $\varphi_1, \dots, \varphi_n$ olsun. $\varphi_{k+1}, \dots, \varphi_n$ listesinin $W^0$ için bir taban olduğunu gösterin. Bu, @eq:dual-annihilator-dimension bağıntısının ikinci bir ispatını verir.
:::

::: exercise exr:dual-trace-form {level=3}
$n \times n$ matrislerin $F^{n \times n}$ uzayı üzerindeki her fonksiyonelin, tek bir $A$ matrisi için $X \mapsto \operatorname{tr}(AX)$ biçiminde olduğunu gösterin. Bunu kullanarak @prop:dual-trace-unique önermesinin ikinci bir ispatını verin.
:::

::: exercise exr:dual-gauss-two-point {level=3}
$0 < s \le 1$ olmak üzere $\int_{-1}^{1} p = w_0 \, p(-s) + w_1 \, p(s)$ biçiminde bir kural arayın.

1. Her $s$ için kuralın ancak ve ancak $w_0 = w_1 = 1$ ise $\mathcal{P}_1$ üzerinde kesin olduğunu gösterin.
2. Bu durumda kuralın ancak ve ancak $s = 1/\sqrt{3}$ ise $\mathcal{P}_3$ üzerinde kesin olduğunu gösterin.
3. İki düğümlü hiçbir kuralın $\mathcal{P}_4$ üzerinde kesin olmadığını gösterin. $(x - t_0)^2 (x - t_1)^2$ polinomunu kullanın.
:::

::: exercise exr:dual-intersection-annihilator {level=3}
$W_1$ ve $W_2$, sonlu boyutlu bir $V$ uzayının alt uzayları olsun. @prop:dual-annihilator-match önermesinin ikinci formülünü, $(W_1 \cap W_2)^0 = W_1^0 + W_2^0$ eşitliğini ispatlayın. Önce $\supseteq$ içermesini gösterin, sonra boyutları karşılaştırın.
:::

::: exercise exr:dual-span-criterion {level=3}
$\varphi, \varphi_1, \dots, \varphi_m$, herhangi bir boyuttaki bir $V$ vektör uzayı üzerinde fonksiyoneller olsun. $\varphi$ fonksiyonelinin, ancak ve ancak $\ker \varphi_1 \cap \dots \cap \ker \varphi_m$ üzerinde sıfır ise $\varphi_1, \dots, \varphi_m$ fonksiyonellerinin bir bileşimi olduğunu gösterin. $\Phi \colon V \to F^m$, $\Phi(v) = (\varphi_1(v), \dots, \varphi_m(v))$ dönüşümünü kullanın.
:::

::: exercise exr:dual-erdos-kaplansky {level=4 source=roman2008}
$V$, $B$ tabanına sahip sonsuz boyutlu bir vektör uzayı olsun.

1. $B$ üzerine kısıtlamanın, $V^{*}$ uzayından $B$'den $F$'ye giden bütün fonksiyonların $F^B$ uzayına bir izomorfizma olduğunu gösterin.
2. Sonsuz boyutlu her $V$ vektör uzayı için $|V| = \max(|F|, \dim V)$ olduğunu gösterin.
3. $B$ sayılabilir olsun. Her $a \in F$ için $u_a$, $F^B$ içindeki $(1, a, a^2, \dots)$ dizisi olsun. $u_a$ elemanlarının bağımsız olduğunu gösterin ve $\dim V^{*} = |F|^{\aleph_0}$ sonucunu çıkarın. Özellikle $\dim V^{*} > \dim V$ olur.
:::

::: exercise exr:dual-trace-form-field {level=4 source=lang2002}
$K = \mathbb{Q}(\sqrt 2)$, $\mathbb{Q}$ üzerinde $1, \sqrt 2$ tabanıyla 2 boyutlu bir vektör uzayı olsun. $c \in K$ için $\operatorname{Tr}(c)$, $K$ üzerindeki $\mathbb{Q}$-doğrusal $x \mapsto cx$ dönüşümünün izi olsun.

1. $\operatorname{Tr}(a + b\sqrt 2) = 2a$ olduğunu gösterin.
2. $K$ üzerindeki her $\mathbb{Q}$-doğrusal fonksiyonelin, $K$ içindeki tek bir $c$ için $x \mapsto \operatorname{Tr}(cx)$ biçiminde olduğunu gösterin. $a + b\sqrt 2 \mapsto b$ fonksiyoneli için $c$ elemanını bulun.
3. $F = \mathbb{F}_2(t)$ ve $s^2 = t$ olmak üzere $K = F(s)$ olsun. Burada $\operatorname{Tr}$ dönüşümünün $K$ üzerinde her yerde sıfır olduğunu ve bu yüzden madde 2'deki ifadenin geçersiz olduğunu gösterin.
:::
