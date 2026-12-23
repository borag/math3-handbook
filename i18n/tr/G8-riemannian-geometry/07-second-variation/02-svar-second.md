---
title: "İkinci varyasyon"
source: content/G8-riemannian-geometry/07-second-variation/02-svar-second.md
source_hash: "a6fbc0ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Formül

$\gamma \colon [a, b] \to M$, hızı $\ell > 0$ olan bir jeodezik olsun ve $f$, @thm:rgeo-first-variation içindeki gibi $\gamma$'nın bir varyasyonu olsun: $f(0, t) = \gamma(t)$'dir ve $f$ süreklidir ve sonlu sayıda zamanın arasındaki şeritler üzerinde pürüzsüzdür. $c_s = f(s, \cdot)$ yazarız. $V(t) = \partial_s f(0, t)$ varyasyon alanı, $Z(t) = D_s \partial_s f(0, t)$ ise $s \mapsto f(s, t)$ eğrisinin $s = 0$'daki ivmesi olsun. İkisi de süreklidir, çünkü iki şerit arasındaki bir zamanda bu eğri ikisi için de aynıdır. $\gamma$ boyunca bir alan üzerindeki üs işareti $D_t$'dir ve $R_\gamma X = R(X, \gamma')\gamma'$'dür. $\gamma$ boyunca bir *parçalı pürüzsüz alan* süreklidir ve $[a, b]$'nin bir bölüntüsünün parçaları üzerinde pürüzsüzdür.

::: definition def:svar-index-form (İndeks formu)
$\gamma$ boyunca parçalı pürüzsüz $V, W$ alanları için şöyle olsun:
$$ I(V, W) = \int_a^b \big( \langle V', W' \rangle - \langle R_\gamma V, W \rangle \big) \, dt . $$ {#eq:svar-index-form}
Buna **jeodeziğin indeks formu** (index form of a geodesic) denir. @eq:jac-symmetric gereğince simetrik ve çift doğrusaldır. $\mathcal{V}$, $\gamma$ boyunca, $V \perp \gamma'$ ve $V(a) = 0$, $V(b) = 0$ olan parçalı pürüzsüz $V$ alanlarının uzayı olsun.
:::

Bir $E \perp \gamma'$ birim alanı için $\langle R_\gamma E, E \rangle = \ell^2 K(E, \gamma')$'dür. Demek ki pozitif eğrilik $I$'yı küçültür.

::: theorem thm:svar-second-variation (Enerjinin ve uzunluğun ikinci varyasyonu)
$V^\perp$, $V$'nin $\gamma'$'ye ortogonal bileşeni olsun. **Enerjinin ikinci varyasyonu** (second variation of energy) şudur:
$$ \frac{d^2}{ds^2} E(c_s) \Big|_{s=0} = I(V, V) + \langle Z, \gamma' \rangle \Big|_a^b , $$ {#eq:svar-energy}
uzunluk için ise şudur:
$$ \frac{d^2}{ds^2} L(c_s) \Big|_{s=0} = \frac{1}{\ell} \Big( I(V^\perp, V^\perp) + \langle Z, \gamma' \rangle \Big|_a^b \Big) . $$ {#eq:svar-length}
Ayrıca
$$ I(V, V) = I(V^\perp, V^\perp) + \frac{1}{\ell^2} \int_a^b \langle V', \gamma' \rangle^2 \, dt . $$ {#eq:svar-tangential}
$f$ uçları sabit tutuyorsa $Z$'li terimler $0$'dır.
:::

::: proof
*Plan: $|\partial_t f|^2$'nin iki kez türevini alın ve $D_s$ ile $D_t$'nin sırasını eğriliği kullanarak değiştirin.*

*Enerji.* Bir şerit üzerinde $S = \partial_s f$ ve $T = \partial_t f$ olsun. @eq:lcc-symmetry gereğince $D_s T = D_t S$'dir ve @eq:jac-commute gereğince $D_s D_t S = D_t D_s S + R(S, T) S$'dir. Dolayısıyla
$$ \tfrac12 \partial_s^2 |T|^2 = |D_s T|^2 + \langle D_s D_s T, T \rangle = |D_t S|^2 + \langle D_t D_s S, T \rangle + \langle R(S, T) S, T \rangle . $$ {#eq:svar-energy-density}
$s = 0$'da, $R$'nin simetrileri gereğince $\langle R(V, \gamma') V, \gamma' \rangle = -\langle R_\gamma V, V \rangle$'dir. $D_t \gamma' = 0$ olduğundan ortadaki terim $\langle Z, \gamma' \rangle'$'dür. Şeritler üzerinde integral alıyoruz. $\gamma'$ hız vektörü ve $Z$ süreklidir, dolayısıyla ara zamanlardaki terimler birbirini götürür ve @eq:svar-energy elde edilir.

*Uzunluk.* $s = 0$'ın yakınında $\lambda = |T|$ hızı pozitiftir, dolayısıyla her kapalı şerit üzerinde pürüzsüzdür. $\lambda^2 = |T|^2$'den $\lambda \, \partial_s \lambda = \langle D_t S, T \rangle$ ve $(\partial_s \lambda)^2 + \lambda \, \partial_s^2 \lambda = \frac12 \partial_s^2 |T|^2$ elde ederiz. $s = 0$'da $\lambda = \ell$'dir, dolayısıyla birinci denklem $\partial_s \lambda = \frac{1}{\ell} \langle V', \gamma' \rangle$ verir ve @eq:svar-energy-density ile ikincisi şunu verir:
$$ \ell \, \partial_s^2 \lambda = |V'|^2 - \frac{1}{\ell^2} \langle V', \gamma' \rangle^2 - \langle R_\gamma V, V \rangle + \langle Z, \gamma' \rangle' . $$ {#eq:svar-speed-two}
$V = V^\perp + \varphi \gamma'$ yazın. O zaman $V' = (V^\perp)' + \varphi' \gamma'$ ve $(V^\perp)' \perp \gamma'$'dür. Dolayısıyla $\langle V', \gamma' \rangle = \ell^2 \varphi'$'dür ve
$$ |V'|^2 = |(V^\perp)'|^2 + \frac{1}{\ell^2} \langle V', \gamma' \rangle^2 . $$ {#eq:svar-split}
Ayrıca $R_\gamma \gamma' = 0$'dır ve $R_\gamma V^\perp$, $\gamma'$'ye ortogonaldir, dolayısıyla $\langle R_\gamma V, V \rangle = \langle R_\gamma V^\perp, V^\perp \rangle$'dir. @eq:svar-speed-two eşitliğinin integrali @eq:svar-length formülüdür ve @eq:svar-split eşitliğinin integrali @eq:svar-tangential formülünü verir.

*Sabit uçlar.* O zaman $s \mapsto f(s, a)$ ve $s \mapsto f(s, b)$ sabittir, dolayısıyla $Z(a) = 0$ ve $Z(b) = 0$'dır.
:::

$V$'nin teğet bileşeni yalnızca parametreyi değiştirir, dolayısıyla uzunluk onu hissetmez. Enerjiye ise hiçbir zaman negatif olmayan bir terim ekler (@eq:svar-tangential). $S^2$ üzerinde @sec:svar-opening kısmındaki itme için @eq:svar-length, $\frac{L}{2}(\frac{\pi^2}{L^2} - 1)$ verir. Bunun yarısı, @eq:svar-sphere-length içindeki katsayıdır.

::: corollary cor:svar-minimum (Bir jeodeziğin yakınında daha kısa eğriler)
$V$, $\gamma$ jeodeziği boyunca $V(a) = 0$, $V(b) = 0$ ve $I(V, V) < 0$ olan parçalı pürüzsüz bir alan olsun. O zaman her küçük $s \ne 0$ için $c_s(t) = \exp(sV(t))$ eğrisi $\gamma$'dan kısadır ve uçları aynıdır. Özel olarak $\gamma$, uçları arasında bir en kısa eğriyse böyle bütün $V$'ler için $I(V, V) \ge 0$'dır.
:::

::: proof
@cor:rgeo-critical sonucunun ispatındaki gibi, $f(s, t) = \exp(sV(t))$ dönüşümü $\gamma$'nın, uçları sabit ve alanı $V$ olan bir varyasyonudur. $e(s) = E(c_s)$ fonksiyonu için, $\gamma$ bir jeodezik olduğundan $e'(0) = 0$'dır ve $e''(0) = I(V, V) < 0$'dır. Demek ki küçük $s \ne 0$ için $e(s) < e(0)$'dır. Cauchy ve Schwarz eşitsizliği $L(c_s)^2 \le 2(b - a) E(c_s) < 2(b - a) E(\gamma) = L(\gamma)^2$ verir.
:::

## Uçları altmanifoldlar üzerinde olan eğriler

$A$ ve $B$, $\gamma(a) \in A$ ve $\gamma(b) \in B$ olan gömülü altmanifoldlar olsun ve $\gamma$ ikisine de ortogonal olsun. Bütün $s$'ler için $f(s, a) \in A$ ve $f(s, b) \in B$ olsun. $\alpha(s) = f(s, a)$ eğrisinin $M$'deki ivmesi, $\gamma'(a)$'ya ortogonal olan $A$'daki ivmesi ile $\mathrm{II}_A(\alpha', \alpha')$'nün toplamıdır. $b$'de de aynısı geçerlidir. Demek ki uç terimleri şunlardır:
$$ \langle Z, \gamma' \rangle \Big|_a^b = \langle \mathrm{II}_B(V, V), \gamma' \rangle(b) - \langle \mathrm{II}_A(V, V), \gamma' \rangle(a) . $$ {#eq:svar-ends}
$A$ ve $B$ tamamen jeodezikse bunlar $0$'dır.

$V$, $a = t_0 < t_1 < \dots < t_k = b$ bölüntüsünün parçaları üzerinde pürüzsüz olsun ve $\Delta V'(t_i) = V'(t_i^+) - V'(t_i^-)$ bir ara zamandaki sıçrama olsun. Her parça üzerinde $\langle V', W' \rangle = \langle V', W \rangle' - \langle V'', W \rangle$'dir, dolayısıyla
$$ I(V, W) = \langle V', W \rangle \Big|_a^b - \sum_{i=1}^{k-1} \langle \Delta V'(t_i), W(t_i) \rangle - \int_a^b \langle V'' + R_\gamma V, W \rangle \, dt . $$ {#eq:svar-parts}
Yalnızca başlangıçta bir $A$ ve $W(b) = 0$ alın. $V(a) \in T_{\gamma(a)}A$ olan bir $V \perp \gamma'$ Jacobi alanı için, @eq:svar-length içindeki çift doğrusal form, $\ell$ ile çarpılmış olarak ve uç terimiyle birlikte, şudur:
$$ I(V, W) - \langle \mathrm{II}_A(V, W), \gamma' \rangle(a) = -\langle V'(a) + S_{\gamma'} V(a), W(a) \rangle . $$ {#eq:svar-focal-term}
Bu, bütün $W(a) \in T_{\gamma(a)}A$ için $0$ ise, yani $V'(a) + S_{\gamma'} V(a) \perp T_{\gamma(a)}A$ ise $V$ alanına *kritik* deriz. Bu, @def:jac-focal içindeki koşuldur: kritik alanlar, $\gamma'$'ye ortogonal olan $A$-Jacobi alanlarıdır.

::: example ex:svar-circle (Bir çembere uzaklık)
$\mathbb{R}^2$'de $A$, yarıçapı $\rho$ olan bir çember olsun ve $\gamma$, $A$'da başlasın, dümdüz merkeze gitsin ve $b$ uzunluğundan sonra bir $q$ noktasında bitsin. Sabit bir $E \perp \gamma'$ birim vektörüyle $V(t) = (1 - \frac{t}{b}) E$ alanı $t = 0$'da $A$'ya teğettir. Orada $\mathrm{II}_A(E, E)$ merkezi gösterir ve uzunluğu $\frac{1}{\rho}$'dur. Demek ki uzunluğun ikinci türevi $\frac{1}{b} - \frac{1}{\rho}$'dur ve bu, $b > \rho$ için negatiftir. Merkezin arkasında doğru parçası en kısa değildir, çemberden $q$'ya yakındaki eğriler arasında bile. Merkez, odak noktasıdır (@ex:jac-centres).
:::

## Sıfır uzayı

$I$'nın $\mathcal{V}$ üzerindeki *sıfır uzayı*, bütün $W \in \mathcal{V}$ için $I(V, W) = 0$ olan bütün $V \in \mathcal{V}$'lerin uzayıdır.

::: lemma lem:svar-null (İndeks formunun sıfır uzayı)
$I$'nın $\mathcal{V}$ üzerindeki sıfır uzayı, $\gamma$ boyunca $J(a) = 0$ ve $J(b) = 0$ olan $J$ Jacobi alanlarından oluşur. Boyutu, $\gamma(b)$'nin $\gamma$ boyunca $\gamma(a)$'nın eşlenik noktası olarak katlılığıdır; $\gamma(b)$ eşlenik değilse $0$'dır.
:::

::: proof
İki uçta da $0$ olan bir $J$ Jacobi alanı $\gamma'$'ye ortogonaldir (@exr:jac-two-zeros), dolayısıyla $J \in \mathcal{V}$'dir ve @eq:svar-parts, $W \in \mathcal{V}$ için $I(J, W) = 0$ verir.

Tersine, $V$ sıfır uzayında ve bir bölüntünün parçaları üzerinde pürüzsüz olsun. $\chi \ge 0$, $[a, b]$ üzerinde, yalnızca $t_0, \dots, t_k$ zamanlarında $0$ olan pürüzsüz bir fonksiyon olsun. $W = \chi (V'' + R_\gamma V)$ alanı $\mathcal{V}$'dedir ve @eq:svar-parts, $\int \chi |V'' + R_\gamma V|^2 \, dt = 0$ verir. Demek ki $V$ her parça üzerinde bir Jacobi alanıdır. Şimdi $0 < i < k$ için $W(t_i) = \Delta V'(t_i)$ olan bir $W \in \mathcal{V}$ alın. O zaman $\sum_i |\Delta V'(t_i)|^2 = 0$'dır. Demek ki $V'$'nün sıçraması yoktur ve doğrusal denklem için teklik gereğince parçalar aynı Jacobi alanına aittir. Son iddia @def:jac-conjugate tanımıdır.
:::

::: check chk:svar-second
1. $\mathbb{R}^n$'de $\gamma$, uzunluğu $L$ olan birim hızlı bir doğru parçası ve $V = \sin\frac{\pi t}{L} E$ olsun. Uzunluğun ikinci varyasyonunu hesaplayın.
2. $\varphi(a) = \varphi(b) = 0$ ile $V = \varphi \gamma'$ olsun. $E$'nin ve $L$'nin ikinci varyasyonları nedir?
3. $S^2$ üzerinde $\gamma$, bir $A$ büyük çemberi üzerinde ona ortogonal olarak başlasın ve $b$ uzunluğundan sonra bir noktada bitsin. $V = \cos\frac{\pi t}{2b} E$'yi kullanın. Hangi $b$ için $\gamma$, $A$'dan ucuna en kısa yol değildir?
:::
