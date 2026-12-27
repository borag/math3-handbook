---
title: Keskin Sobolev eşitsizliği
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/05-isop-sobolev.md
source_hash: "489b83db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p = 1$ için Sobolev eşitsizliği, $u$'nun $L^{n/(n-1)}$ içindeki normunu $|\nabla u|$'nun integraliyle sınırlar. N11 bunu $\frac{1}{2\sqrt n}$ sabitiyle ispatlar. $u = 1_E$ için iki taraf $|E|^{(n-1)/n}$ ve $P(E)$ olur. Demek ki kümeler için en iyi sabit bilinmektedir ve koalan formülü onu fonksiyonlara taşır.

::: theorem thm:isop-sobolev ($p = 1$ için keskin Sobolev eşitsizliği)
$u \in BV(\mathbb{R}^n)$ olsun. O zaman $u \in L^{n/(n-1)}(\mathbb{R}^n)$ olur ve
$$ \lVert u \rVert_{n/(n-1)} \le \frac{1}{n \omega_n^{1/n}} \, |Du|(\mathbb{R}^n) . $$ {#eq:isop-sobolev}
Bir $B$ yuvarı ile $u = 1_B$ için eşitlik vardır, bu yüzden daha küçük bir sabit mümkün değildir.
:::

::: proof
$p = \frac{n}{n-1}$ ve $\kappa = \frac{1}{n \omega_n^{1/n}}$ olsun.

*Adım 1: $u \ge 0$.* $g \ge 0$ ve $\lVert g \rVert_n = 1$ olsun. Sonlu ölçülü bir $A$ kümesi için Hölder eşitsizliği $\int_A g \le |A|^{1/p}$ verir. $t > 0$ olmak üzere $\{u > t\}$ kümelerinin ölçüsü sonludur. O hâlde Tonelli teoremi, @thm:isop-inequality ve @thm:fper-coarea gereğince
$$ \int u g \, dx = \int_0^\infty \int_{\{u > t\}} g \, dx \, dt \le \int_0^\infty |\{u > t\}|^{1/p} \, dt \le \kappa \int_0^\infty P(\{u > t\}) \, dt = \kappa \, |Du|(\mathbb{R}^n) . $$ {#eq:isop-layers}
$m > 0$ olmak üzere $w = \min(u, m)$ olsun. Bu fonksiyon sınırlı ve integrallenebilirdir, dolayısıyla $w \in L^p$ olur. $w \ne 0$ ise $g = w^{p-1} / \lVert w \rVert_p^{p-1}$ alın. $(p - 1) n = p$ olduğundan $\lVert g \rVert_n = 1$ sağlanır. Demek ki $\lVert w \rVert_p = \int w g \le \int u g \le \kappa |Du|(\mathbb{R}^n)$ olur. $m \to \infty$ alın.

*Adım 2: herhangi bir $u$.* $t > 0$ için $\{|u| > t\}$ kümesi, $\{u > t\}$ ile $\{u < -t\}$ kümelerinin birleşimidir. İkinci kümenin tümleyeni $\{u \ge -t\}$ kümesidir. Bu küme, sayılabilir sayıda $t$ dışında bütün $t$ değerleri için $\{u > -t\}$ kümesinden bir sıfır kümesi kadar farklıdır. @prop:fper-union ve @thm:fper-coarea gereğince
$$ |D|u||(\mathbb{R}^n) \le \int_0^\infty P(\{u > t\}) \, dt + \int_0^\infty P(\{u > -t\}) \, dt = |Du|(\mathbb{R}^n) . $$ {#eq:isop-absolute-value}
O hâlde $|u|$ için @eq:isop-sobolev, onu $u$ için de verir. $u = 1_B$ durumu, @thm:isop-inequality içindeki eşitlik durumudur.
:::

İki eşitsizlik denktir. Fonksiyonlar için olanı kümeler için olandan ispatladık. @eq:isop-sobolev içinde $u = 1_E$ koyarsak kümeler için olanı geri elde ederiz. Kısım 7.3'ün ispatı aynı adımı öbür yönde atmıştı: @prop:isop-functions, $C_c^1(\mathbb{R}^n)$ içindeki negatif olmayan fonksiyonlar için @eq:isop-sobolev eşitsizliğidir.

| $n$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- |
| en iyi sabit $\frac{1}{n \omega_n^{1/n}}$ | $0.2821$ | $0.2068$ | $0.1677$ |
| N11'in sabiti $\frac{1}{2 \sqrt n}$ | $0.3536$ | $0.2887$ | $0.2500$ |

$W^{1,1}(\mathbb{R}^n)$ içinde olan ve $0$ olmayan bir fonksiyon hiçbir zaman eşitlik vermez, çünkü @exr:isop-extremal gereğince yalnızca $1_B$'nin katları eşitlik verir. Ama sabit bu fonksiyonlar için de en iyisidir. $u_\varepsilon(x) = \min \big( 1, \frac1\varepsilon (1 + \varepsilon - |x|)^+ \big)$ alın; bu fonksiyon $1$'den $0$'a, $1$ ve $1 + \varepsilon$ yarıçapları arasında iner. O zaman $\int |\nabla u_\varepsilon| = \frac{\omega_n}{\varepsilon} \big( (1 + \varepsilon)^n - 1 \big) \to n \omega_n$ ve $\lVert u_\varepsilon \rVert_{n/(n-1)} \to \omega_n^{(n-1)/n}$ olur.

$\nabla u$'nun $L^p$ içindeki normu için, $1 < p < n$ olduğunda, en iyi sabit başka bir sabittir ve eşitliği sağlayan fonksiyonlar vardır. Talenti onu bir sonraki kısımdaki yeniden düzenlemeyle buldu [@talenti1976].

::: check chk:isop-sobolev
1. $u$, @eq:isop-sobolev içinde eşitlik veriyorsa @eq:isop-layers içindeki hangi iki eşitsizlik eşitlik olmak zorundadır?
2. @eq:isop-sobolev eşitsizliğini $n = 2$ ve $u(x) = (1 - |x|)^+$ konisi için kontrol edin.
3. Yarıçapları aynı ve kapanışları ayrık olan iki yuvar için $u = 1_{B} - 1_{B'}$ olsun. @eq:isop-sobolev içinde eşitlik var mıdır?
:::
