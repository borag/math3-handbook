---
title: "Zarflar"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/03-phj-envelopes.md
source_hash: "88944615"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrusal bir denklemde yeni çözümler kurmak için bilinen çözümleri toplarız. Doğrusal olmayan bir denklemde toplamlar işe yaramaz, ama başka bir yol vardır. @eq:phj-general denklemi yalnızca $u$'nun bir noktadaki değerini ve eğimini içerir. Bir çözüm ailesi alın. Her noktada ailenin bir üyesiyle aynı değere ve aynı eğime sahip olan bir fonksiyon da bir çözümdür.

::: proposition prop:phj-envelope (Çözümlerin bir zarfı bir çözümdür) {lean="none: needs the chain rule with the condition on the derivative in the parameter, a computation not done here"}
$N \subseteq \mathbb{R}^n$ ve $A \subseteq \mathbb{R}^m$ açık, $u(x; a)$ da $N \times A$ üzerinde $C^1$ sınıfından olsun. Her $a \in A$ için $u(\cdot; a)$, $N$ üzerinde $F(\nabla u, u, x) = 0$'ı çözsün. $\phi \colon N \to A$, $C^1$ sınıfından olsun ve şunu sağlasın:
$$ \frac{\partial u}{\partial a_k}(x; \phi(x)) = 0 \qquad (x \in N, \; 1 \le k \le m) . $$ {#eq:phj-envelope}
O zaman $v(x) = u(x; \phi(x))$, aynı denklemin bir $C^1$ çözümüdür. Her $x$ noktasında $v$'nin değeri ve gradyanı, $a = \phi(x)$ ile $u(\cdot; a)$'nınkilerle aynıdır.
:::

::: proof
Zincir kuralı gereğince $v_{x_i}(x) = u_{x_i}(x; \phi(x)) + \sum_k u_{a_k}(x; \phi(x)) \, (\phi_k)_{x_i}(x)$'tir ve toplam $0$'dır. Demek ki $a = \phi(x)$ ile $\nabla v(x) = \nabla u(x; a)$ ve $F(\nabla v, v, x) = F(\nabla u(x; a), u(x; a), x) = 0$ olur.
:::

$v$ fonksiyonuna **çözümlerin zarfı** (envelope of solutions) denir. $u(\cdot; \cdot)$, $C^2$ sınıfındansa ve $a$'ya göre ikinci türevlerin matrisi @eq:phj-envelope koşulunun sağlandığı bir noktada tersinirse, kapalı fonksiyon teoremi o noktanın yakınında $\phi$'yi verir.

Pürüzsüz bir ailenin $a$ üzerinden, $A$'nın içindeki bir noktada, bir maksimumu ya da minimumu olduğu yerde, $a$'ya göre türevi $0$'dır. Örneğin $x_1 \cos \theta + x_2 \sin \theta$ düzlem cepheleri $|\nabla u| = 1$'i çözer; $x \ne 0$ için, bunların $\theta$ üzerinden maksimumu olan $|x|$ de çözer. Demek ki bir çözüm ailesi üzerinden alınan bir minimum çoğu zaman bir çözümdür. @sec:phj-hopf-lax kısmının formülü böyle bir minimumdur.

## Clairaut denklemi

$f$, $C^1$ sınıfından olmak üzere, bir değişkenli bir fonksiyon için şu denklem
$$ u = xu' + f(u') $$ {#eq:phj-clairaut}
Clairaut denklemidir. Her $a$ sayısı için $u = ax + f(a)$ doğrusu bir çözümdür; bunu $u' = a$ koyarak hemen görürüz. @eq:phj-envelope koşulu $x + f'(a) = 0$'dır.

::: example ex:phj-clairaut (Bir parabolün teğetleri)
$f(a) = -\frac{a^2}{4}$ olsun. Doğrular $u = ax - \frac{a^2}{4}$'tür ve koşul $a = 2x$ verir. Zarf $u = 2x^2 - x^2 = x^2$'dir. @fig:phj-envelope içindeki resmin gösterdiği gibi, doğrular bu parabolün teğetleridir. $u = xu' - \frac14 u'^2$ denklemi $(u' - 2x)^2 = 4(x^2 - u)$'dur. Demek ki parabolün altındaki bir noktanın yakınında, bu noktadan geçen tam iki çözüm vardır, iki teğet. Parabolün yukarısında çözüm yoktur.
:::

::: figure fig:phj-envelope {fig=n9-phj-envelope width=0.7}
$a = -3, -\frac52, \dots, 3$ için, hepsi $u = xu' - \frac14 u'^2$'nin çözümü olan $u = ax - \frac{a^2}{4}$ doğruları ve bunların $u = x^2$ zarfı. Her doğrunun $x = \frac a2$ noktasındaki değeri ve eğimi zarfınkilerle aynıdır.
:::

Bir çözüm bir süre parabolü izleyip sonra ondan bir teğet boyunca ayrılabilir de. Bu fonksiyon $C^1$ sınıfındandır ve denklemi her yerde sağlar. Demek ki parabolün bir noktasındaki değer bir $C^1$ çözümü belirlemez. Orada @eq:phj-clairaut denklemini $u'$ için çözemeyiz, çünkü $F_p = x + f'(p)$ ancak ve ancak zarf üzerinde $0$'dır.

Doğrulardan ve zarflardan başka $C^2$ çözüm yoktur. @eq:phj-clairaut denkleminin türevi $(x + f'(u'))u'' = 0$'dır. Birinci çarpanın $0$ olmadığı yerde $u'$ sabittir ve $u$ bir doğrudur.

Daha çok değişkende, $u(x; a) = a \cdot x + f(a)$ düzlem ailesi $u = x \cdot \nabla u + f(\nabla u)$'yu çözer ve bu ailenin zarfları eğri çözümler verir (@exr:phj-clairaut-plane).

::: check chk:phj-envelopes
1. $x > 0$ için, $u = ax + \frac1a$, $a > 0$ doğrularının zarfını bulun. Zarf hangi denklemi çözer?
2. $u(x, t; a) = ax - \frac{a^2}{2}t$ fonksiyonları $u_t + \frac12 (u_x)^2 = 0$'ı çözer. $t > 0$ için bunların zarfını bulun.
:::
