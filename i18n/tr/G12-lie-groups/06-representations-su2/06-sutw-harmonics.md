---
title: "Küre üzerindeki fonksiyonlar"
source: content/G12-lie-groups/06-representations-su2/06-sutw-harmonics.md
source_hash: "b13ada2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$SO(3)$, $\mathbb{R}^3$ üzerindeki ve $S^2$ birim küresi üzerindeki fonksiyonlar üzerinde $(gf)(v) = f(g^{-1}v)$ ile etki eder. Karmaşık katsayılı polinomlarla başlarız. $\mathcal{P}_l$, $\mathbb{R}^3$ üzerindeki $l$ dereceli homojen polinomların, $0$ ile birlikte, uzayı olsun. Boyutu $\frac12(l + 1)(l + 2)$'dir. $L = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$ [[laplacian|Laplasyen]] ve $v = (x, y, z)$ için $|v|^2 = x^2 + y^2 + z^2$ olsun. Zincir kuralı bir $g$ dönmesi için $L(gf) = g(Lf)$ verir.

::: definition def:sutw-harmonic-polynomial (Harmonik polinom)
$l$ dereceli bir **harmonik polinom** (harmonic polynomial), $Lp = 0$ olan homojen bir $p \in \mathcal{P}_l$ polinomudur. Bunların uzayı $\mathcal{H}_l$'dir.
:::

::: lean def:sutw-harmonic-polynomial
:::

$\mathcal{H}_l$ uzayı değişmezdir. Bütün sabitler ve bütün doğrusal fonksiyonlar harmoniktir. Bir kuadratik form, matrisinin izi $0$ ise harmoniktir ve $\mathcal{H}_2$'nin bir tabanı $xy$, $yz$, $xz$, $x^2 - y^2$, $2z^2 - x^2 - y^2$'dir (@fig:sutw-harmonics).

::: figure fig:sutw-harmonics {fig=g12-sutw-harmonics width=1.0}
Küre üzerinde harmonik polinomlar, her $l = 0, 1, 2, 3$ derecesi için bir satır. Gölgeli bölümde pozitiftirler. $l$ satırı $\mathcal{H}_l$'nin bir tabanıdır. $z$ ekseni yukarıyı gösterir.
:::

## Ayrışım

::: theorem thm:sutw-harmonics (Harmonik polinomlar) {lean="none: this library has harmonic polynomials, but not this decomposition"}
1. $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{H}_{l-2} \oplus |v|^4\mathcal{H}_{l-4} \oplus \cdots$'dir; burada son terim $|v|^l\mathcal{H}_0$ ya da $|v|^{l-1}\mathcal{H}_1$'dir.
2. $\dim\mathcal{H}_l = 2l + 1$'dir ve $\mathcal{H}_l$, $SO(3)$ altında indirgenemezdir ve $V_{2l}$'ye izomorftur.
3. $\mathcal{H}_l$'nin $S^2$'ye kısıtlanması birebirdir. $k \ne l$ için $\mathcal{H}_k$ ve $\mathcal{H}_l$'nin kısıtlamaları $L^2(S^2)$'de ortogonaldir. Bütün $l$'ler üzerinden toplamları yoğundur, dolayısıyla her $f \in L^2(S^2)$'nin, $f_l \in \mathcal{H}_l$ olan ve $L^2$'de yakınsayan biricik bir $f = \sum_l f_l$ açılımı vardır.
:::

::: proof
*Madde 1.* $p, q \in \mathcal{P}_l$ için $\langle p, q \rangle = \bar p(\partial)q$ olsun: $\bar p$'de $x, y, z$ yerine kısmi türevleri koyun ve operatörü $q$'ya uygulayın. Farklı tek terimliler $0$ verir ve $\langle x^ay^bz^c, x^ay^bz^c \rangle = a!\,b!\,c!$'dir. Demek ki bu bir iç çarpımdır. $|v|^2$ çarpanı $L$ operatörüne dönüşür. O hâlde $p \in \mathcal{P}_{l-2}$ ve $q \in \mathcal{P}_l$ için $\langle |v|^2p, q \rangle = \langle p, Lq \rangle$'dur. Demek ki $\mathcal{H}_l$, $|v|^2\mathcal{P}_{l-2}$'nin dik tümleyenidir ve $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{P}_{l-2}$'dir. Bunu $\mathcal{P}_{l-2}$ için yineleyin.

*Madde 2.* $|v|^2$ ile çarpma birebirdir. Demek ki $\dim\mathcal{H}_l = \frac12(l + 1)(l + 2) - \frac12(l - 1)l = 2l + 1$'dir. $(x - iy)^l$ polinomu harmoniktir, çünkü $x$'e ve $y$'ye göre ikinci türevlerinin toplamı $l(l - 1)(1 + i^2)(x - iy)^{l-2} = 0$'dır. $z$ ekseni çevresinde $\theta = 2t$ açılı dönme $x - iy$'yi $e^{i\theta}(x - iy)$'ye götürür (@ex:sutw-small). Demek ki $\mathcal{H}_l$'nin indirgenemez $V_m$ parçalarından birinin $2l$ ağırlığı vardır. O zaman $m \ge 2l$'dir ve bu parçanın boyutu en az $2l + 1 = \dim\mathcal{H}_l$'dir. Demek ki $\mathcal{H}_l \cong V_{2l}$'dir.

*Madde 3.* $p \in \mathcal{H}_l$, $S^2$ üzerinde $0$ ise bütün $v \ne 0$ için $p(v) = |v|^lp(v/|v|) = 0$'dır. $S^2$'nin yüzey ölçüsü dönmeler altında değişmezdir (@thm:cvar-polar), dolayısıyla $L^2(S^2)$'nin iç çarpımı değişmezdir. $k \ne l$ için $\mathcal{H}_k$ ve $\mathcal{H}_l$'nin kısıtlamaları, boyutları farklı indirgenemez temsillerdir. Demek ki @lem:sutw-orthogonal gereğince ortogonaldirler.

$S^2$ üzerinde $|v|^2 = 1$'dir. 1. madde gereğince her polinomun kısıtlaması harmonik olanların bir toplamıdır. Karmaşık katsayılı polinomlar $S^2$ üzerinde, $1$'i ve her elemanın eşleniğini içeren ve noktaları ayıran bir fonksiyonlar cebiri oluşturur. Demek ki bu cebir, maksimum normuna göre $C(S^2)$'de yoğundur (@thm:sw-complex). $S^2$'nin alanı sonlu olduğundan bu normun bir sabitle çarpımı $L^2$ normunu sınırlar ve $C(S^2)$, $L^2(S^2)$'de yoğundur (@thm:rmk-cc-dense). Demek ki $\mathcal{H}_l$'lerin toplamı yoğundur. $f_l$, $f$'nin $\mathcal{H}_l$ üzerine dik izdüşümü olsun. O zaman $f_0 + \dots + f_n$, $f$'nin $\mathcal{H}_0 \oplus \dots \oplus \mathcal{H}_n$'deki en iyi yaklaşımıdır, dolayısıyla $f$'ye yakınsar.
:::

$L^2(S^2)$ uzayı @def:sutw-representation anlamında bir temsildir. Sürekli $f$ için $g \to e$ iken $gf$ fonksiyonları $f$'ye düzgün yakınsar. $f \in L^2(S^2)$ için $\|f - f'\| < \varepsilon$ olan sürekli bir $f'$ seçin. Dönüşümler üniterdir, dolayısıyla $e$'ye yakın $g$'ler için $\|gf - f\| \le 2\varepsilon + \|gf' - f'\| < 3\varepsilon$'dur.

::: example ex:sutw-cubic (Kübik formlar)
$3$. derece için 1. madde $\mathcal{P}_3 = \mathcal{H}_3 \oplus |v|^2\mathcal{H}_1$, dolayısıyla $10 = 7 + 3$'tür. $p$'nin parçalarını bulmak için $q \in \mathcal{H}_1$ olmak üzere $p = h + |v|^2q$ yazın. $L(|v|^2q) = 6q + 4q = 10q$ olduğundan $q = \frac{1}{10}Lp$ elde ederiz. $p = x^3$ için bu $q = \frac35x$ ve $x^3 = \big( x^3 - \frac35x|v|^2 \big) + \frac35x|v|^2$'dir.
:::

::: example ex:sutw-sum ($|z|$ için kısmi toplamlar)
$S^2$ üzerinde $f = |z|$ olsun. Yalnızca çift sayı olan $l$'ler bulunur ve $f_0 = \frac12$, $f_2 = \frac{5}{16}(3z^2 - 1)$, $f_4 = -\frac{3}{128}(35z^4 - 30z^2 + 3)$'tür. $|f|^2$'nin küre üzerindeki ortalaması $\frac13$'tür. $f_0^2$, $f_2^2$ ve $f_4^2$'nin ortalamaları $\frac14$, $\frac{5}{64}$ ve $\frac{1}{256}$'dır. Demek ki $f_0 + f_2 + f_4$'ün hatasının kareler ortalaması $\frac{1}{768}$, bunun karekökü ise yaklaşık $0.036$'dır (@fig:sutw-sum).
:::

::: figure fig:sutw-sum {fig=g12-sutw-sum width=1.0}
Küre üzerinde $|z|$ fonksiyonu ve $0$, $2$ ve $4$ derecelerine kadarki kısmi toplamlar. Daha koyu bir ton daha büyük bir değerdir. Aşağıda, $z$ yüksekliğine göre aynı fonksiyonlar: kesikli çizgi $|z|$'dir.
:::

## Casimir elemanı

$X_1, X_2, X_3 \in \mathfrak{su}(2)$, $\exp(\theta X_k)$ üstelleri $x$, $y$ ve $z$ eksenleri çevresinde $\theta$ açılı dönmelere giden elemanlar olsun. @eq:sutw-rotation gereğince
$$ X_1 = \tfrac{i}{2}(E + F) , \qquad X_2 = \tfrac12(F - E) , \qquad X_3 = \tfrac{i}{2}H . $$ {#eq:sutw-generators}
Bir temsilde $C = X_1^2 + X_2^2 + X_3^2$'yi oluştururuz. $X_1, X_2, X_3$, $\beta$ için ortonormal olduğundan bu, $\beta(X, Y) = -2\operatorname{tr}(XY)$ değişmez formu için @def:ssla-casimir tanımındaki [[casimir-element|Casimir elemanıdır]]. Demek ki $C$ cebirle değişmelidir (@prop:ssla-casimir-commutes) ve $V_m$ üzerinde bir sayıyla etki eder.

::: proposition prop:sutw-casimir (Casimir elemanı ve küre) {lean="none: the statement uses the Casimir element and the Laplace operator of the sphere, which Mathlib does not have"}
1. $C$, $V_m$ üzerinde $-\frac14m(m + 2)$ ile, dolayısıyla $V_{2l}$ üzerinde $-l(l + 1)$ ile etki eder.
2. $S^2$ üzerindeki her pürüzsüz $f$ fonksiyonu için, $L_S$, $\mathbb{R}^3$'ün metriğiyle $S^2$'nin [[laplace-beltrami|Laplace-Beltrami operatörü]] olmak üzere $Cf = L_Sf$'dir. Özel olarak $f \in \mathcal{H}_l$ için $L_Sf = -l(l + 1)f$'dir.
:::

::: proof
*Madde 1.* @eq:sutw-generators gereğince $C = -\frac14\big( H^2 + 2EF + 2FE \big)$'dir. Bunu $p_0$'a uygularız. @eq:sutw-ladder gereğince $Hp_0 = mp_0$, $Ep_0 = 0$ ve $EFp_0 = mp_0$'dır. Demek ki sayı $-\frac14(m^2 + 2m)$'dir.

*Madde 2.* $Y_k$, $S^2$ üzerinde $Y_k(v) = \mathbf{e}_k \times v$ vektör alanı olsun. Akışı $k$. eksen çevresindeki dönmedir. $(\exp(\theta X_k)f)(v)$, $f$'nin $-\theta$ açısıyla döndürülmüş noktadaki değeri olduğundan $X_kf = -Y_kf$ ve $Cf = \sum_k Y_k(Y_kf)$'dir. $v \in S^2$'deki bir $u$ teğet vektörü için
$$ \sum_k \langle Y_k(v), u \rangle Y_k(v) = \sum_k \langle \mathbf{e}_k, v \times u \rangle \, \mathbf{e}_k \times v = (v \times u) \times v = u . $$
$u = \operatorname{grad} f$ alır ve $\operatorname{grad} f = \sum_k (Y_kf)Y_k$ elde ederiz. $Y_k$'nin akışı alan formunu korur, dolayısıyla $\operatorname{div} Y_k = 0$'dır (@eq:stk-divergence). $\operatorname{div}(hY) = Yh + h\operatorname{div} Y$ çarpım kuralı @eq:stk-divergence-chart eşitliğinden çıkar. Demek ki $L_Sf = \operatorname{div}\operatorname{grad} f = \sum_k Y_k(Y_kf) = Cf$'dir.
:::

Başka bir değişmez form sayıyı bir çarpanla değiştirir. $\operatorname{tr}(XY)$ iz formu, değeri $\frac12m(m + 2)$ olan, @eq:sltw-c içindeki $c = -2C$ elemanını verir.

::: check chk:sutw-harmonics
1. $\mathbb{R}^3$ üzerindeki $4$ dereceli homojen polinomların uzayının ve bu uzayın indirgenemez parçalarının boyutlarını bulun.
2. $x^2$'yi bir harmonik polinom artı $|v|^2$'nin bir katı olarak yazın.
3. $z$ ekseni çevresindeki bütün dönmelerin koruduğu $4$ dereceli bir harmonik polinom var mıdır? Bir çarpan farkıyla kaç tane vardır?
:::
