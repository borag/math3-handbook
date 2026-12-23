---
title: "Rauch teoremi"
source: content/G8-riemannian-geometry/09-comparison-theorems/03-rtop-rauch.md
source_hash: "210c4ac6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hesse karşılaştırması tek bir manifold ve bir sabit hakkında bir ifadedir. Rauch teoremi iki manifoldu karşılaştırır. Bir $\sigma$ düzleminin eğriliği için $K(\sigma)$ yazıyoruz ve ikinci manifoldu bir tilde ile gösteriyoruz.

## Jacobi alanlarının karşılaştırılması

::: theorem thm:rtop-rauch (Rauch)
$M$ ve $\tilde{M}$, boyutları $n, \tilde{n} \ge 2$ olan ve boyutları farklı olabilen Riemann manifoldları olsun. $\gamma \colon [0, b) \to M$ ve $\tilde\gamma \colon [0, b) \to \tilde{M}$ şu koşulu sağlayan birim hızlı jeodezikler olsun:
$$ K(\sigma) \le K(\tilde\sigma) \qquad \text{şu düzlemlerin hepsi için: } \sigma \ni \gamma'(t) , \ \tilde\sigma \ni \tilde\gamma'(t) \text{ ve bütün zamanlar için: } t . $$ {#eq:rtop-order}
$\tilde\gamma$'nın, $0 < t < b$ için, $\tilde\gamma(0)$'a eşlenik noktası olmadığını varsayalım. $J \ne 0$ ve $\tilde{J}$, $\gamma$ ve $\tilde\gamma$ boyunca $J(0) = 0$, $\tilde{J}(0) = 0$ ve $|J'(0)| = |\tilde{J}'(0)|$ olan normal Jacobi alanları olsun. O zaman $(0, b)$ üzerinde
$$ |J| \ge |\tilde{J}| > 0 , \qquad \frac{|J|}{|\tilde{J}|} \text{ artandır} . $$ {#eq:rtop-rauch}
Özel olarak $\gamma$'nın, $0 < t < b$ için, $\gamma(0)$'a eşlenik noktası yoktur.
:::

Bu, **Rauch karşılaştırma teoremi**dir (Rauch comparison theorem): eğriliği küçük olan manifoldda jeodezikler birbirinden daha hızlı uzaklaşır. $J(0) = 0$ olan bir Jacobi alanının teğet bileşeni her manifoldda $t \langle J'(0), \gamma' \rangle \gamma'$'dür (@eq:jac-tangential). Demek ki $\langle J'(0), \gamma' \rangle$ ikisi için aynıysa birinci eşitsizlik normal olmayan alanlar için de geçerlidir.

::: proof
*Plan: $\gamma$ boyunca en büyük eğriliği iki manifoldun arasına koyun ve @thm:rtop-hessian ispatının iki maddesini de kullanın.*

$|J'(0)| = 1$ olduğunu varsayabiliriz. $\gamma'(t)$'yi içeren düzlemler, $\gamma$ boyunca paralel taşımayla, $e \perp \gamma'(0)$ birim vektörlerine aittir. Demek ki bu düzlemlerin en büyük eğriliği olan $\kappa(t)$, sürekli bir fonksiyonun $t$'ye bağlı olmayan kompakt bir küme üzerindeki maksimumudur ve $\kappa$ süreklidir. @eq:rtop-order gereğince bütün $\tilde\sigma \ni \tilde\gamma'(t)$ için $\kappa(t) \le K(\tilde\sigma)$'dır. @eq:rtop-length içindeki gibi
$$ |J|'' + \kappa |J| \ge 0 \qquad \text{şu koşulla: } J \ne 0 . $$
$0 < t_0 < b$ olsun ve $E$, $\tilde\gamma$ boyunca $E(t_0) = \tilde{J}(t_0) / |\tilde{J}(t_0)|$ olan paralel alan olsun. $\tilde\gamma$'nın eşlenik noktası olmadığından $\tilde{U}$, $(0, b)$ üzerinde tanımlıdır. $u = \langle \tilde{U} E, E \rangle$ olsun. @eq:rtop-riccati gereğince $u' + u^2 \le -\kappa$'dır. Dolayısıyla $f = t \exp \int_0^t (u - \frac1s) \, ds$ pozitiftir ve $f'' + \kappa f \le 0$ ve $f'(0) = 1$'dir. @lem:rtop-sturm gereğince, $K$ ve $\kappa$ fonksiyonlarının ikisi için de $\kappa$ alarak, $(0, b)$ üzerinde $|J| \ge f > 0$ elde ederiz. $t_0$'da
$$ \frac{|\tilde{J}|'}{|\tilde{J}|} = \langle \tilde{U} E, E \rangle = \frac{f'}{f} \le \frac{|J|'}{|J|} . $$
Bu, her $t_0$ için geçerlidir. Demek ki $\log \frac{|J|}{|\tilde{J}|}$'nin türevi negatif değildir. $t \to 0$ iken $\frac{|J|}{|\tilde{J}|} \to 1$ olduğundan iddia çıkar.
:::

::: corollary cor:rtop-conjugate-distance (İlk eşlenik nokta)
$n \ge 2$ olsun ve $\gamma \colon [0, T] \to M$ birim hızlı bir jeodezik olsun.

1. $b > 0$ ile $K \le b$ ise $\gamma$ üzerinde $0 < t < \frac{\pi}{\sqrt{b}}$ için $\gamma(0)$'ın eşlenik noktası yoktur.
2. $K \ge a > 0$ ve $T \ge \frac{\pi}{\sqrt{a}}$ ise $0 < t \le \frac{\pi}{\sqrt{a}}$ olan bir eşlenik nokta vardır.
:::

::: proof
1. $\gamma$'yı, eğriliği $b$ olan kürenin bir jeodeziğiyle karşılaştırın. Orada $(0, D_b)$ üzerinde $|\tilde{J}| = \mathrm{sn}_b > 0$'dır.

2. $0 < t < D_a$ için eşlenik nokta olmadığını varsayalım. Eğriliği $a$ olan kürenin bir jeodeziğini, birinci manifoldun rolünde, $\gamma$ ile karşılaştırın. $\gamma$ boyunca $|\tilde{J}'(0)| = 1$ olan bir $\tilde{J}$ normal Jacobi alanı, $(0, D_a)$ üzerinde $|\tilde{J}| \le \mathrm{sn}_a$'yı sağlar. Dolayısıyla $\tilde{J}(D_a) = 0$'dır.
:::

$1$ boyutta normal alan ve eşlenik nokta yoktur, dolayısıyla 2\. madde $n \ge 2$ olmasını gerektirir.

## Eğrilerin uzunlukları

$J(0) = 0$ olan bir Jacobi alanı $\exp_p$'nin türevidir (@prop:jac-dexp). Demek ki Rauch teoremi iki manifoldun üstel dönüşümlerini karşılaştırır (@fig:rtop-rauch).

::: corollary cor:rtop-ball (Bir yuvar üzerinde bir modelle karşılaştırma)
$M$ tam ve bağlantılı, $n \ge 2$, $K \le k$ ve $0 < \rho \le \min(\operatorname{inj}(p), D_k)$ olsun. $M_k^n$ eğriliği $k$ olan model uzay, $o \in M_k^n$ ve $I \colon T_pM \to T_oM_k^n$ doğrusal bir izometri olsun. O zaman $\Phi = \exp_o \circ I \circ \exp_p^{-1}$, $B_\rho(p)$'den $B_\rho(o)$'ya bir difeomorfizmadır ve
$$ |d\Phi(X)| \le |X| \qquad \text{her vektör için: } X . $$ {#eq:rtop-short}
$p$'deki bir menteşenin kenarları $a, b < \rho$, açısı $\alpha$ ve uç uzaklığı $a + b + d < 2\rho$ olan bir $d$ ise $d \ge \operatorname{side}_k(a, b, \alpha)$'dır.
:::

::: proof
$x = \exp_p v \ne p$ ve $X \in T_xM$ olsun. Gauss lemması gereğince iki üstel dönüşüm de bir vektörün radyal bileşenini ve onun geri kalana ortogonalliğini korur. Öyleyse $\gamma$, $p$'den $x$'e giden birim hızlı jeodezik olmak üzere, $X$, $\gamma'$'ye ortogonal olsun. O zaman $J(0) = 0$ olan bir $J$ normal Jacobi alanı için $X = J(|v|)$'dir ve $\tilde{J}(0) = 0$ ve $\tilde{J}'(0) = I J'(0)$ ile $d\Phi(X) = \tilde{J}(|v|)$'dir. Şimdi @thm:rtop-rauch teoremini kullanın.

Menteşenin uçları arasındaki bir en kısa eğri üzerindeki bir $x$ noktası için, eğrinin iki parçası için üçgen eşitsizliği gereğince, $d(p, x) \le \frac12 (a + b + d) < \rho$'dur. Demek ki $\Phi$ bu eğriyi, $d$'den uzun olmayan bir eğriye götürür. Bu eğri, $M_k^n$'de kenarları aynı ve açısı aynı olan bir menteşenin uçlarını birleştirir. Bu menteşe, $M_k^2$'nin tamamen jeodezik olan bir kopyasının içindedir, dolayısıyla uçlarının uzaklığı $\operatorname{side}_k(a, b, \alpha)$'dır.
:::

::: figure fig:rtop-rauch {fig=g8-rtop-rauch width=1.0}
Teğet düzlemdeki, açısı $1.2$ olan $|v| = 1.2$ yayının, iki yüzeyin üstel dönüşümleri altındaki görüntüleri. (a) $0 < K \le 1$ olan $z = \frac12 (x^2 + y^2)$ paraboloidi, en alçak noktasında. Yayın uzunluğu $1.2439$'dur. (b) Birim küre. Yayın uzunluğu $1.1184$'tür, teğet düzlemde ise $1.44$'tür.
:::

$K \ge k$ için aynı akıl yürütme $|d\Phi(X)| \ge |X|$ verir. Ama o zaman $d$ için bir üst sınırı ancak modeldeki en kısa eğri yuvardaki bir eğriden geliyorsa elde ederiz. Toponogov teoreminde böyle bir kısıtlama yoktur.

## Berger'in biçimi

Rauch teoremi tek bir noktadan çıkan jeodezikleri ele alır. Birbirine paralel başlayan jeodezikler için @lem:rtop-sturm lemmasının öbür başlangıç verileri gerekir.

::: proposition prop:rtop-berger (Berger)
$\gamma$ ve $\tilde\gamma$, @eq:rtop-order koşulunu sağlasın. $J \ne 0$ ve $\tilde{J}$, onlar boyunca $J'(0) = 0$, $\tilde{J}'(0) = 0$ ve $|J(0)| = |\tilde{J}(0)|$ olan normal Jacobi alanları olsun. $\tilde\gamma$ boyunca $\tilde{V}'(0) = 0$ olan hiçbir $\tilde{V} \ne 0$ normal Jacobi alanının $(0, b)$'de sıfırı olmadığını varsayalım. O zaman $(0, b)$ üzerinde $|J| \ge |\tilde{J}| > 0$'dır ve $\frac{|J|}{|\tilde{J}|}$ artandır.
:::

Son varsayım, küçük $v \perp \tilde\gamma'(0)$ ile bütün $\exp(v)$'lerin hiperyüzeyinin $\tilde\gamma$ üzerinde $b$'den önce odak noktası olmadığını söyler (@def:jac-focal). İkinci temel formu $\tilde\gamma(0)$'da $0$'dır.

::: proof
Paralel ve ortonormal bir çatıda $B$, $\tilde\gamma$ boyunca normal Jacobi alanlarının $B(0) = 1$ ve $B'(0) = 0$ olan matrisi olsun. $[0, b)$ üzerinde tersinirdir. @lem:jac-wronskian içindeki $B'^{\mathsf{T}} B - B^{\mathsf{T}} B'$ sabiti $0$'dır. Dolayısıyla $\tilde{U} = B' B^{-1}$ simetriktir, $\tilde{U}(0) = 0$'dır ve aynı hesapla, $\tilde\gamma$ boyunca eğrilikle @eq:jac-radial denklemini sağlar. Şimdi @thm:rtop-rauch ispatını bu $\tilde{U}$ ile ve $f(0) = 1$ ve $f'(0) = 0$ olan $f = \exp \int_0^t u \, ds$ ile tekrarlayın.
:::

::: example ex:rtop-parallel (Sabit uzaklıktaki eğriler)
$c \colon [0, L] \to M$ birim hızlı bir jeodezik ve $E \perp c'$, onun boyunca paralel bir birim alan olsun. $c_t(s) = \exp(tE(s))$ eğrilerini ele alın. Sabit tutulan $s$ için, $t \mapsto c_t(s)$ boyunca $J = \partial_s c_t(s)$ alanı $J(0) = c'(s)$ ve $J'(0) = \nabla_{c'} E = 0$'ı sağlar ve normaldir. $M_k^2$'de uzunluğu $\mathrm{cs}_k(t)$'dir. Demek ki $K \le k$ için, $t < \frac12 D_k$ iken $L(c_t) \ge \mathrm{cs}_k(t) L$ elde ederiz. $K \ge k$ için $L(c_t) \le \mathrm{cs}_k(t) L$ elde ederiz, ama yalnızca ilk odak noktasına kadar.

@fig:svar-synge içindeki sferoit üzerinde $0.36 \le K \le \frac{1}{0.36}$'dır. Ekvatorunun uzunluğu $2\pi$'dir ve $0.4$ uzaklığındaki eğrinin uzunluğu $5.153$'tür. Bu, $2\pi \cos\frac{0.4}{0.6} = 4.938$ ile $2\pi \cos(0.6 \cdot 0.4) = 6.103$ arasındadır.
:::

::: check chk:rtop-rauch
1. $K \le 0$ olsun. @thm:rtop-rauch, $\mathbb{R}^n$ ile karşılaştırıldığında, $|J|$ hakkında ne söyler?
2. Teoremdeki manifoldlardan hangisinin eşlenik noktası olmamalıdır? Öbür seçimin yetmeyeceğini görmek için $S^2$'yi $\mathbb{R}^2$ ile karşılaştırın.
3. @cor:rtop-conjugate-distance sonucundaki iki sınırı da $n \ge 2$ olan $\mathbb{C}P^n$ için bulun. Hangi uzaklıklar ortaya çıkar?
:::
