---
title: "Herhangi bir sınırlı açık küme üzerinde ısı ve dalgalar"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/06-psv-evolution.md
source_hash: "c2ab9b23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U$ sınırlı, açık ve boş olmayan bir küme olsun ve $\lambda_k$ ile $\varphi_k$, @thm:psv-eigenfunctions teoremindeki gibi olsun. $U$'yu buza koyuyoruz: $t > 0$ için $U$'da $u_t = \Delta u$, $\partial U$ üzerinde $u = 0$ ve başlangıç $g \in L^2(U)$'dur. Çarpımlar $e^{-\lambda_k t} \varphi_k(x)$'tir ve seri şudur:
$$ u(x, t) = \sum_{k=1}^\infty c_k \, e^{-\lambda_k t} \varphi_k(x) , \qquad c_k = \langle g, \varphi_k \rangle . $$ {#eq:psv-heat-series}
$\varphi_k$'lerin $U$'nun içindeki türevleri için bir sınıra ihtiyacımız var. Onu $U \times \mathbb{R}$'ye geçiş verir.

::: lemma lem:psv-interior (İçeride bir sınır) {lean="none: Mathlib has no interior elliptic regularity for weak eigenfunctions"}
$K \subset U$ kompakt, $0 < \varepsilon < \mathrm{dist}(K, \partial U)$ ve $\partial^\alpha$, $x$'e göre bir türev olsun. Öyle bir $C$ sabiti vardır ki her sonlu $f = \sum b_k \varphi_k$ toplamı için şu geçerlidir:
$$ \max_K |\partial^\alpha f| \le C \Big( \sum b_k^2 \, e^{2\varepsilon\sqrt{\lambda_k}} \Big)^{1/2} . $$
:::

::: proof
$h(x, s) = \sum b_k e^{\sqrt{\lambda_k} s} \varphi_k(x)$ fonksiyonu $U \times \mathbb{R}$'de harmoniktir ve $h(x, 0) = f(x)$'tir. $\rho_\varepsilon$, $\mathbb{R}^{n+1}$ üzerinde, $\varepsilon$ yarıçaplı yuvarın dışında $0$ olan radyal bir yumuşatıcı olsun. $K$'nin yakınındaki $x$ için @eq:plp-mollified gereğince $f(x) = \int h(y, s) \rho_\varepsilon(x - y, -s) \, dy \, ds$'dir. $\partial^\alpha$ türevi $\rho_\varepsilon$'un üzerine düşer. Cauchy-Schwarz eşitsizliği gereğince $|\partial^\alpha f(x)|^2$, en çok bir sabit çarpı $\int_{-\varepsilon}^{\varepsilon} \int_U h^2 \, dy \, ds$'dir. İçteki integral $\sum b_k^2 e^{2\sqrt{\lambda_k} s} \le \sum b_k^2 e^{2\varepsilon\sqrt{\lambda_k}}$'dir.
:::

::: proposition prop:psv-heat-general (Sınırlı bir açık küme üzerinde ısı) {lean="none: needs the Dirichlet eigenfunctions of a bounded open set, which Mathlib does not have"}
$g \in L^2(U)$ olsun.

1. @eq:psv-heat-series serisi ve bütün türev serileri $U \times (0, \infty)$'un kompakt alt kümeleri üzerinde düzgün yakınsar. Demek ki $u$ orada $C^\infty$ sınıfındandır ve $u_t = \Delta u$'dur.
2. Her $t > 0$ için $u(\cdot, t)$ fonksiyonu $V(U)$'dadır ve $D(u, u) \le \frac{\lVert g \rVert^2}{2et}$'dir. $t \to 0$ iken $L^2(U)$'da $u(\cdot, t) \to g$ olur.
3. Bütün $t > 0$ için $\lVert u(\cdot, t) \rVert \le e^{-\lambda_1 t} \lVert g \rVert$'dir.
4. $v \in C^2(U \times (0, \infty))$ fonksiyonu $v_t = \Delta v$'yi, $t > 0$ için $v(\cdot, t) \in V(U)$'yu ve $t \to 0$ iken $L^2(U)$'da $v(\cdot, t) \to g$'yi sağlasın. $D(v(\cdot, t), v(\cdot, t))$, $(0, \infty)$'un kompakt alt kümeleri üzerinde sınırlı olsun. O zaman $v = u$'dur.
:::

Demek ki sıfır sınır değerleri $V(U)$ anlamında, başlangıç ise $L^2(U)$ anlamında alınır. Pürüzlü bir küme ya da sıçramaları olan veriler için daha fazlasını isteyemeyiz.

::: proof
*Madde 1.* $N < k \le M$ olan terimlerin bir $\partial_t^j \partial^\alpha$ türevi, $b_k = c_k (-\lambda_k)^j e^{-\lambda_k t}$ olan sonlu bir toplamın $\partial^\alpha$'sıdır. $t \ge \tau > 0$ için lemma onu $K$ üzerinde şununla sınırlar:
$$ C \Big( \sum_{k > N} c_k^2 \, \lambda_k^{2j} e^{-2\lambda_k \tau + 2\varepsilon\sqrt{\lambda_k}} \Big)^{1/2} . $$
$\lambda_k \to \infty$ olduğundan $c_k^2$'den sonraki çarpanlar sınırlıdır ve $\sum c_k^2 < \infty$'dur. Demek ki sınır $N \to \infty$ iken $0$'a yakınsar ve terim terim türevlere izin vardır.

*Madde 2 ve 3.* Bütün $\lambda > 0$ için $\lambda e^{-2\lambda t} \le \frac{1}{2et}$'dir. Demek ki $\sum \lambda_k c_k^2 e^{-2\lambda_k t} \le \frac{1}{2et} \sum c_k^2$'dir ve @thm:psv-eigenfunctions teoreminin 3. maddesi uygulanır. Ayrıca $\lVert u(\cdot, t) - g \rVert^2 = \sum c_k^2 (1 - e^{-\lambda_k t})^2$'dir. Her terim $0$'a yakınsar ve en çok $c_k^2$'dir, dolayısıyla toplam $0$'a yakınsar. Son olarak $\sum c_k^2 e^{-2\lambda_k t} \le e^{-2\lambda_1 t} \sum c_k^2$'dir.

*Madde 4.* $a_k(t) = \langle v(\cdot, t), \varphi_k \rangle$ olsun. $U$ üzerindeki bir $\psi$ test fonksiyonu ve $0 < t_1 < t_2$ için integralin altında türev alabiliriz, çünkü $\psi$ kompakt bir kümenin dışında $0$'dır. @eq:psv-gradient ile şunu elde ederiz:
$$ \langle v(\cdot, t_2), \psi \rangle - \langle v(\cdot, t_1), \psi \rangle = \int_{t_1}^{t_2} \int_U v \, \Delta\psi \, dx \, dt = -\int_{t_1}^{t_2} D(v(\cdot, t), \psi) \, dt . $$
$\psi$, $V(U)$'da $\varphi_k$'ye yakınsasın. O zaman $D(v(\cdot, t), \psi)$, $t_1 \le t \le t_2$ için düzgün olarak, $D(v(\cdot, t), \varphi_k) = \lambda_k a_k(t)$'ye yakınsar, çünkü $D(v, v)$ orada sınırlıdır. Demek ki $a_k(t_2) - a_k(t_1) = -\lambda_k \int_{t_1}^{t_2} a_k \, dt$ ve $a_k(t) = a_k(0^+) e^{-\lambda_k t}$'dir. $t \to 0$ iken $a_k(t) \to \langle g, \varphi_k \rangle = c_k$ olur. Demek ki her $t$ için $v$ ve $u$'nun katsayıları aynıdır.
:::

## Sonsuz boyutlu bir doğrusal sistem

$\mathbb{R}^N$'deki bir $c' = Ac$ doğrusal sisteminin çözümü $e^{tA} c(0)$'dır ve özvektörlerden oluşan bir tabanda sistem $c_k' = -\lambda_k c_k$ denklemlerine ayrılır. Isı denklemi, sonsuz çoklukta koordinatla, aynı şeydir. $u(\cdot, t)$'nin $\varphi_1, \varphi_2, \dots$ tabanındaki koordinatları $c_k(t) = c_k e^{-\lambda_k t}$'dir. Bu yüzden şöyle yazılır:
$$ u(\cdot, t) = e^{t\Delta} g , \qquad e^{t\Delta} \varphi_k = e^{-\lambda_k t} \varphi_k , \qquad e^{(s+t)\Delta} = e^{s\Delta} e^{t\Delta} \quad (s, t \ge 0) . $$ {#eq:psv-semigroup}
Yeni olan bir şey vardır. $-\lambda_k$ sayıları alttan sınırlı değildir, dolayısıyla $e^{t\Delta}$ yalnızca $t \ge 0$ için sınırlı bir operatördür. Isı geriye doğru işleyemez.

Büyük $t$ için ilk terim kazanır. $U$ bağlantılı ve $c_1 \ne 0$ ise, başlangıç ne olursa olsun, $L^2(U)$'da $e^{\lambda_1 t} u(\cdot, t) \to c_1 \varphi_1$ olur. Demek ki $\lambda_1$, $U$'nun soğuma hızıdır.

Dalgalar aynı yolla işler. $c = 1$, $g \in V(U)$ ve $h \in L^2(U)$ olsun; katsayıları $a_k$ ve $b_k$ olsun. Her $t$ için $u = \sum \big( a_k \cos \sqrt{\lambda_k} t + \frac{b_k}{\sqrt{\lambda_k}} \sin \sqrt{\lambda_k} t \big) \varphi_k$ serisi $V(U)$'da, $t$'ye göre türev serisi de $L^2(U)$'da yakınsar. Her koordinat $a'' = -\lambda_k a$ denklemini çözer. Şu enerji
$$ \tfrac12 \lVert u_t \rVert^2 + \tfrac12 D(u, u) = \tfrac12 \sum_{k=1}^\infty ( \lambda_k a_k^2 + b_k^2 ) $$
$t$'ye bağlı değildir. Demek ki bir dalga azalmaz ve $u$ genel olarak verilerinden daha pürüzsüz değildir.

::: check chk:psv-evolution
1. $\langle g, \varphi_1 \rangle = 0$ ise azalma hızını @eq:psv-heat-series serisinin hangi terimi verir?
2. @prop:psv-heat-general önermesinin 3. maddesi keskin midir?
3. Madde 1'in ispatı $t = 0$ için neden bozulur?
:::
