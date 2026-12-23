---
title: "Daha çok türev ve doğrusal olmayan terimler"
source: content/N11-elliptic-equations/06-schauder-estimates/08-esc-bootstrap.md
source_hash: "166f0001"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pürüzsüz veriler, pürüzsüz çözümler

Verilerin $k$ türevi daha varsa denklemin $k$ kez türevini alırız. Bir çözümün türevi aynı türden bir denklemi çözer ve kestirim yeniden uygulanır.

::: theorem thm:esc-higher (Yüksek türevler)
$k \ge 0$ bir tam sayı olsun. $L$, katsayıları $C^{k,\gamma}(\bar U)$'da olmak üzere $U$ üzerinde düzgün eliptik olsun ve $f \in C^{k,\gamma}(\bar U)$ olsun.

1. $u \in C^2(U)$ sınırlıysa ve $U$'da $Lu = f$ ise her açık $V \Subset U$ için $u \in C^{k+2,\gamma}(\bar V)$'dır.
2. $U$ sınırlı ve sınırı $C^{k+2,\gamma}$ sınıfından olsun ve $G \in C^{k+2,\gamma}(\bar U)$ olsun. $u \in C^2(\bar U)$, $U$'da $Lu = f$ ve $\partial U$ üzerinde $u = G$ ise $u \in C^{k+2,\gamma}(\bar U)$'dır.

İki durumda da $u$'nun normu en çok $C \big( \sup_U |u| + \lVert f \rVert_{C^{k,\gamma}} \big)$'dır; 2. durumda buna $\lVert G \rVert_{C^{k+2,\gamma}}$ terimi eklenir. Burada $C$; $u$, $f$ ve $G$'ye bağlı değildir.
:::

::: proof
$k = 0$ için bunlar @eq:esc-interior-set eşitsizliği ve @thm:esc-global teoremidir. $k \ge 1$ olsun ve teorem $k - 1$ için geçerli olsun.

*Madde 1.* $u$'nun, kompakt alt kümeler üzerinde, bir sınırla birlikte, $C^{k+1,\gamma}$'da olduğunu biliyoruz. $v = \partial_l u$ olsun. $v$, $C^2$ sınıfındansa
$$ L v = \partial_l f + \sum_{i,j} (\partial_l a_{ij}) \, \partial_{ij} u - (\partial_l b) \cdot \nabla u - (\partial_l c) \, u . $$ {#eq:esc-derivative-equation}
Sağ taraf kompakt alt kümeler üzerinde $C^{k-1,\gamma}$'dadır. $k - 1$ için olan teorem gereğince $v \in C^{k+1,\gamma}$, dolayısıyla $u \in C^{k+2,\gamma}$ elde ederiz. $k \ge 2$ için $v$ fonksiyonu tümevarım varsayımı gereğince $C^2$ sınıfındandır.

$k = 1$ için fark bölümlerini kullanın. $v_h = D_l^h u$ ve $g^h(x) = g(x + h e_l)$ olsun. @lem:edq-rules gereğince
$$ L v_h = D_l^h f + \sum_{i,j} (D_l^h a_{ij}) \, (\partial_{ij} u)^h - (D_l^h b) \cdot (\nabla u)^h - (D_l^h c) \, u^h . $$
$g \in C^{1,\gamma}$ için $D_l^h g(x) = \int_0^1 \partial_l g(x + \tau h e_l) \, d\tau$'dur. Demek ki $D_l^h g$'nin $C^{0,\gamma}$'daki normu, en çok $\partial_l g$'nin biraz daha büyük bir küme üzerindeki normudur. Bu nedenle sağ taraf, bütün küçük $h$'ler için, kompakt alt kümeler üzerinde $C^{0,\gamma}$'da sınırlıdır ve $\sup |v_h|$ de öyledir. @eq:esc-interior-set gereğince $v_h$ fonksiyonları $U$'daki her yuvar üzerinde $C^{2,\gamma}$'da sınırlıdır. @prop:esc-compact gereğince, $h_j \to 0$ olan bir $v_{h_j}$ dizisi yuvarın $C^2$'sinde yakınsar ve limit $\partial_l u$'dur. Demek ki $\partial_l u$, $C^2$ sınıfındandır.

*Madde 2.* @thm:esc-global teoreminin ispatındaki gibi $G = 0$ olsun ve sınırı düzleştirin. @eq:esc-flat-operator katsayıları $\Psi$'nin en çok iki türevini içerir, dolayısıyla $C^{k,\gamma}$'dadırlar. $w$, yarım yuvardaki çözüm olsun. $k$ üzerinden tümevarımla şunu gösteriyoruz: $w \in C^2(\bar B_1^+)$ düz yüz üzerinde $0$ ise ve $\tilde f$ ve katsayılar $C^{k,\gamma}(\bar B_1^+)$'da olmak üzere $\tilde L w = \tilde f$ ise, $\sup |w|$ ve $\tilde f$'nin normuyla bir sınırla birlikte, $w \in C^{k+2,\gamma}(\bar B_{1/2}^+)$'dır. Bir ölçek değişikliği ve bir örtüyle aynısı her $s < 1$ için $\bar B_s^+$ için geçerlidir. $k = 0$ için bu, @lem:esc-half-ball lemmasıdır. $k \ge 1$ olsun. $l < n$ için $\partial_l w$ ve $D_l^h w$ fonksiyonları düz yüz üzerinde $0$'dır. Demek ki 1. maddenin akıl yürütmesi, iç kestirimin yerine @lem:esc-half-ball ve teoremin yerine $k - 1$ için olan iddia konarak, onlar için de işler. Bu, daha küçük bir yarım yuvarda $\partial_l w \in C^{k+1,\gamma}$ verir. @eq:esc-last eşitliğinin sağ tarafındaki bütün terimler artık $C^{k,\gamma}$'dadır, dolayısıyla $\partial_{nn} w$ de öyledir. Buradan $w \in C^{k+2,\gamma}$ çıkar.
:::

Katsayılar, $f$, $G$ ve sınır pürüzsüzse teorem bütün $k$'ler için geçerlidir ve $u \in C^\infty(\bar U)$'dur. @cor:edq-smooth sonucundaki gibi, hiçbir adımda bir şey yitirilmez: $f$'nin $k$ türevi $u$'nun $k + 2$ türevini verir.

## Bir merdiveni tırmanmak

Asıl güç, sağ taraf çözüme bağlı olduğunda görülür.

::: proposition prop:esc-semilinear (Sınırlı çözümler pürüzsüzdür)
$f \in C^\infty(\mathbb{R})$ olsun ve $u \in H^1(U)$, $U$'da $-\Delta u = f(u)$'nun sınırlı bir zayıf çözümü olsun. O zaman, sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra, $u \in C^\infty(U)$'dur.
:::

::: proof
*Birinci adım.* $f(u)$ fonksiyonu sınırlıdır. $A = I$ ve $F = 0$ ile, küçük yuvarlar üzerinde uygulanan @thm:esc-divergence gereğince $u$, her $V \Subset U$ üzerinde $C^{1,\gamma}$ sınıfındandır. @prop:emx-classical gereğince $u$, $C^2$ sınıfındandır ve denklem her noktada sağlanır.

*Sonraki adımlar.* Bir $m \ge 1$ ile, her $V \Subset U$ için $u \in C^{m,\gamma}(\bar V)$ olduğunu varsayın. Zincir kuralı ve @prop:esc-rules gereğince $f(u)$'nun da aynı özelliği vardır. $k = m$ ile @thm:esc-higher gereğince her $V \Subset U$ için $u \in C^{m+2,\gamma}(\bar V)$ elde ederiz. Demek ki $m$'nin yerine $m + 2$ konabilir ve yeniden başlarız.
:::

Buna **adım adım düzenlilik artırma** (bootstrapping) denir: $u$'nun az bir pürüzsüzlüğü $f(u)$ sağ tarafını daha pürüzsüz yapar, denklem $u$'ya iki türev daha verir ve bunlar sağ tarafa geri gider. Merdiven şudur:
$$ L^\infty \to C^{1,\gamma} \to C^{3,\gamma} \to C^{5,\gamma} \to \dots . $$
Her adım doğrusal bir teoremin bir uygulamasıdır. Özen gerektiren adım birincisidir, çünkü hiçbir pürüzsüzlük olmadan başlar.

::: pitfall pit:esc-unbounded (Birinci adım bir sınır gerektirir)
$n \ge 3$ ve $B_1$'de $u = -2 \log |x|$ olsun. O zaman $-\Delta u = \frac{2(n-2)}{|x|^2} = 2(n-2) \, e^u$'dur ve $u \in H^1(B_1)$ bir zayıf çözümdür (@chk:esc-bootstrap). $f(s) = 2(n-2) e^s$ fonksiyonu pürüzsüzdür. Ama $u$ sınırlı bile değildir. Düzenlilik artırma ancak $f(u)$, doğrusal teorinin daha iyi bir şey verdiği bir uzaydaysa başlar. Bölüm 8, $f(u) = |u|^{p-1} u$ için buna geri döner.
:::

Katsayıları $\nabla u$'ya bağlı olan denklemler için merdivenin en altında kırık bir basamak daha vardır. Dondurma Hölder sürekli katsayılar ister, dolayısıyla $\nabla u$ birinci adımdan önce Hölder sürekli olmalıdır. Bölüm 9 bu adımı yeni bir fikirle sağlar ve Bölüm 11 parçaları bir araya getirir.

::: check chk:esc-bootstrap
1. @pit:esc-unbounded içindeki iddiaları ispatlayın. $n \ge 3$ nerede kullanılır?
2. $f(s) = |s|^{1/2}$ olsun. Merdiven, sınırlı bir $u$ çözümünü $u \ne 0$ olan bir noktanın yakınında ve $u = 0$ olan bir noktanın yakınında ne kadar pürüzsüz yapar?
3. @thm:esc-higher teoreminin 2. maddesinin ispatında $D_n^h w$ neden işe yaramaz?
4. $u$, $-\Delta u = \lambda u$'nun sınırlı bir zayıf çözümü olsun. Kaç adım $C^{10}$'a götürür?
:::
