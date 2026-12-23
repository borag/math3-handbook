---
title: "Uzay"
source: content/N13-harmonic-analysis/07-bmo/02-hbm-space.md
source_hash: "b4c90014"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:hbm-bmo (Sınırlı ortalama salınım) {lean="none: Mathlib has no functions of bounded mean oscillation"}
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için
$$ \lVert f \rVert_{\mathrm{BMO}} = \sup_Q \frac{1}{|Q|} \int_Q |f - f_Q| \, dx , $$ {#eq:hbm-bmo}
olsun; burada $Q$ bütün küpleri dolaşır. Bu formüldeki ortalamaya $f$'nin $Q$ üzerindeki ortalama salınımı denir. Bu sayı sonluysa $f$'de **sınırlı ortalama salınım** (bounded mean oscillation) vardır. Bu fonksiyonların uzayı **BMO** ya da $\mathrm{BMO}(\mathbb{R}^n)$'dir. $Q$ yalnızca dyadik küpleri dolaşıyorsa $\lVert f \rVert_{\mathrm{BMO}_d}$ yazarız.
:::

Bu sayı bir yarı normdur ve ancak ve ancak hemen her yerde sabit olan fonksiyonlar için $0$'dır. Demek ki $f + \mathbb{C}$ sınıflarının uzayı üzerinde bir normdur. BMO'daki fonksiyonlardan söz ederiz, ama farkları bir sabit olan iki fonksiyon aynı elemandır.

Yarı norm $f \mapsto f(\cdot - h)$ ve $f \mapsto f(r \, \cdot)$ altında değişmez, çünkü bu dönüşümler küpleri küplere gönderir. $f \in L^\infty$ için Cauchy-Schwarz eşitsizliği şunu verir:
$$ \frac{1}{|Q|} \int_Q |f - f_Q| \, dx \le \Big( \frac{1}{|Q|} \int_Q |f|^2 \, dx - |f_Q|^2 \Big)^{1/2} \le \lVert f \rVert_\infty . $$ {#eq:hbm-bounded}
Demek ki $L^\infty \subseteq \mathrm{BMO}$'dur ve her $c$ sabiti için $\lVert f \rVert_{\mathrm{BMO}} \le \lVert f - c \rVert_\infty$'dur.

## Başka sabitler ve başka kümeler

::: proposition prop:hbm-equivalent (Denk yarı normlar) {lean="none: the comparison with any constant is new; Mathlib has no BMO"}
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ olsun.

1. Her $Q$ küpü ve her $c$ sabiti için
$$ \frac{1}{|Q|} \int_Q |f - f_Q| \, dx \le \frac{2}{|Q|} \int_Q |f - c| \, dx . $$ {#eq:hbm-any-constant}
2. $B$ bütün yuvarları dolaşmak üzere $S = \sup_B \frac{1}{|B|} \int_B |f - f_B| \, dx$ olsun. $\frac1C S \le \lVert f \rVert_{\mathrm{BMO}} \le C S$ olan, yalnızca $n$'ye bağlı bir $C$ vardır.
3. $Q \subseteq R$ küplerse $|f_Q - f_R| \le \frac{|R|}{|Q|} \lVert f \rVert_{\mathrm{BMO}}$'dur. $j \ge 1$ için
$$ |f_{2^j Q} - f_Q| \le 2^n j \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-drift}
:::

::: proof
*Madde 1.* $|f - f_Q| \le |f - c| + |c - f_Q|$'dur ve $|c - f_Q|$ en çok $|f - c|$'nin ortalamasıdır. Aynı ispat yuvarlar için de işler.

*Madde 2.* $r$ yarıçaplı bir $B$ yuvarı, kenarı $2r$ olan bir $Q$ küpünün içindedir. $|f - f_Q|$'nun $B$ üzerindeki ortalaması, $Q$ üzerindeki ortalamasının en çok $\frac{|Q|}{|B|}$ katıdır ve bu oran yalnızca $n$'ye bağlıdır. Şimdi $B$ ve $c = f_Q$ için 1. maddeyi kullanın. Aynı biçimde bir $Q$ küpü, yarıçapı $\frac12 \sqrt n \, \ell(Q)$ olan bir yuvarın içindedir.

*Madde 3.* $|f_Q - f_R|$ sayısı en çok $|f - f_R|$'nin $Q$ üzerindeki ortalamasıdır. Bu da $R$ üzerindeki ortalamanın en çok $\frac{|R|}{|Q|}$ katıdır. İkinci iddia için $2^{i-1} Q \subseteq 2^i Q$ çiftlerinin $j$ eşitsizliğini toplayın.
:::

Demek ki küpün her iki katına çıkarılışı ortalamayı sınırlı bir miktarda kaydırır (@fig:hbm-chain). $\log |x|$ ve $Q = [-r, r]$ için ortalama her seferinde tam $\log 2$ kadar kayar, dolayısıyla @eq:hbm-drift içindeki $j$ çarpanı gereklidir.

::: figure fig:hbm-chain {fig=n13-hbm-chain width=0.95}
Solda: $2Q$ ve $4Q$ ile birlikte bir $Q$ karesi. Sağda: kenarı $1$ ve merkezi $0$ olan $Q$ için $\log |x|$'in $2^j Q$ kareleri üzerindeki ortalamaları. Bunlar eğimi $\log 2$ olan bir doğru üzerindedir.
:::

Azalan ağırlıklar $j$ çarpanını bir sabite çevirir. Bu bölümün ispatlarının çoğu sıradaki lemmayı kullanır.

::: lemma lem:hbm-tail (Uzak küpler) {lean="none: new; Mathlib has no BMO"}
$f \in \mathrm{BMO}(\mathbb{R}^n)$ olsun, $Q$, merkezi $z$ olan bir küp olsun ve $\delta > 0$ olsun. Yalnızca $n$ ve $\delta$'ya bağlı, şunu sağlayan bir $C$ vardır:
$$ \int_{\mathbb{R}^n \setminus Q} \frac{|f(y) - f_Q|}{|y - z|^{n + \delta}} \, dy \le C \, \ell(Q)^{-\delta} \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-tail}
:::

::: proof
$j \ge 0$ ve $y \in 2^{j+1} Q \setminus 2^j Q$ için $|y - z| \ge 2^{j-1} \ell(Q)$'dur. @eq:hbm-drift gereğince $|f - f_Q|$'nun $2^{j+1} Q$ üzerindeki integrali en çok $|2^{j+1} Q| \, (1 + 2^n (j + 1)) \, \lVert f \rVert_{\mathrm{BMO}}$'dur. Demek ki sol taraf en çok şudur:
$$ \sum_{j=0}^\infty \big( 2^{j-1} \ell(Q) \big)^{-n-\delta} \, 2^{(j+1)n} \ell(Q)^n \, (1 + 2^n (j + 1)) \, \lVert f \rVert_{\mathrm{BMO}} = \ell(Q)^{-\delta} \, \lVert f \rVert_{\mathrm{BMO}} \sum_{j=0}^\infty 2^{2n + \delta - j \delta} (1 + 2^n (j + 1)) , $$
ve son seri yakınsar.
:::

Merkezi $0$ ve kenarı $1$ olan $Q$ küpü için bu, şunu gösterir:
$$ \int_{\mathbb{R}^n} \frac{|f(x)|}{(1 + |x|)^{n + \delta}} \, dx < \infty \qquad (f \in \mathrm{BMO}, \ \delta > 0) . $$ {#eq:hbm-growth}
Özel olarak $f$'nin Poisson integrali yakınsar.

::: proposition prop:hbm-complete (Tamlık) {lean="none: new; Mathlib has no BMO"}
$\lVert \cdot \rVert_{\mathrm{BMO}}$ normuyla, $f \in \mathrm{BMO}(\mathbb{R}^n)$ olmak üzere $f + \mathbb{C}$ sınıflarının uzayı bir Banach uzayıdır.
:::

İspat @exr:hbm-complete alıştırmasıdır.

## Örnekler

::: example ex:hbm-log (Bütün boyutlarda logaritma)
$\log |x|$ fonksiyonu $\mathrm{BMO}(\mathbb{R}^n)$'dedir. $\log |rx| = \log r + \log |x|$ olduğundan $\ell(Q) = 1$ olan $Q$ küplerini almak yeter. $z$, $Q$'nun merkezi olsun. $|z| \le 2 \sqrt n$ ise $Q$, $|x| \le 3 \sqrt n$ yuvarının içindedir. $c = 0$ ile @eq:hbm-any-constant gereğince ortalama salınım en çok $2 \int_{|x| \le 3 \sqrt n} \big| \log |x| \big| \, dx < \infty$'dur. $|z| > 2 \sqrt n$ ise $x \in Q$ için $\big| |x| - |z| \big| \le \frac12 \sqrt n < \frac14 |z|$'dir. Demek ki $\log |x|$'in $\log |z|$'den farkı en çok $\log \frac43$'tür ve ortalama salınım en çok $2 \log \frac43$'tür.
:::

Doğru üzerinde $\log |x|$'in yarı normu, $(0, r)$ aralıklarının $\frac2e$ değerinden büyüktür. Sayısal olarak en büyük ortalama salınım, $(-0.1374, 1)$ gibi aralıklar için, $0.9306$'dır.

$\varphi \colon \mathbb{C} \to \mathbb{C}$ fonksiyonu $|\varphi(s) - \varphi(t)| \le L |s - t|$'yi sağlasın. $c = \varphi(f_Q)$ ile @eq:hbm-any-constant gereğince
$$ \lVert \varphi \circ f \rVert_{\mathrm{BMO}} \le 2L \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-lipschitz}
Demek ki $|f|$ BMO'dadır ve gerçek $f$ için $f_N = \max(-N, \min(f, N))$ kesimleri, bütün $N$'ler için ortak bir sınırla, BMO'dadır. $x$ değişkeninde bir kesim ise farklıdır.

::: pitfall
BMO'daki bir fonksiyon ile bir gösterge fonksiyonunun çarpımı BMO'da olmayabilir. $x > 0$ için $f(x) = \log x$, $x \le 0$ için $f(x) = 0$ olsun ve $0 < r \le \frac1e$ olsun. $f$'nin $[-r, r]$ üzerindeki ortalaması $m = -\frac12 (1 + \log \frac1r)$'dir. $f > m$ olan noktalar, sıfır ölçülü bir küme farkıyla, $[-r, 0]$'ın noktalarıdır, çünkü $(0, r)$ üzerinde $\log x < -\log \frac1r \le m$'dir. Demek ki ortalama salınım şudur:
$$ \frac{1}{2r} \int_{-r}^r |f - m| \, dx = \frac{2}{2r} \int_{-r}^0 (0 - m) \, dx = \frac{1 + \log \frac1r}{2} , $$ {#eq:hbm-cut}
ve bunun bir sınırı yoktur (@fig:hbm-cut).
:::

::: figure fig:hbm-cut {fig=n13-hbm-cut width=0.95}
$1_{\{x > 0\}} \log x$ ve $\log |x|$ için $[-r, r]$ üzerindeki ortalama salınım, $\log \frac1r$'ye göre. $\log \frac1r \ge 1$ için birincisi $\frac12$ eğimiyle büyür. İkincisi her $r$ için $\frac2e$'dir.
:::

::: check chk:hbm-space
1. $\lVert f \rVert_{\mathrm{BMO}} = 1$ olan bir $f \in \mathrm{BMO}$ alın. @eq:hbm-drift gereğince $Q$ ve $8Q$ üzerindeki ortalamalar birbirinden ne kadar uzak olabilir?
2. @eq:hbm-any-constant, ortalamanın en iyi sabitten en çok $2$ çarpanıyla daha kötü olduğunu neden gösterir?
3. $1_{\{x > 0\}} \log x$, yarı normu $\lVert \cdot \rVert_{\mathrm{BMO}_d}$ olan uzayda mıdır?
:::
