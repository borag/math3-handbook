---
title: İki Hilbert-Schmidt operatörünün çarpımları
source: content/N24-integral-equations/02-fredholm-determinant/09-fdet-trace-class.md
source_hash: "01a7ed2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzenlileştirilmiş determinant birçok operatör için vardır, ama çarpımlar için kuralında fazladan bir çarpan bulunur (@eq:fdet-det2-product). Daha küçük bir operatör sınıfı için izi geri koyabiliriz. Bu kitapta böyle bir operatör her zaman iki Hilbert-Schmidt operatörünün bir $T = AB$ çarpımı olarak gelir, örneğin Bölüm 10'da iki Hankel operatörünün çarpımı olarak.

Bütün Hilbert uzayları ayrılabilir ve karmaşıktır, $\lVert \cdot \rVert_{\mathrm{HS}}$ ise Hilbert-Schmidt normudur. $A : H_2 \to H_1$ ve $B : H_1 \to H_2$ operatörleri iki farklı uzay arasında olabilir. $S$ sınırlı ve $T$ bir Hilbert-Schmidt operatörüyse bir $(e_n)$ ortonormal tabanı için $|STe_n| \le \lVert S \rVert \, |Te_n|$'dir, dolayısıyla @def:cst-hilbert-schmidt gereğince $\lVert ST \rVert_{\mathrm{HS}} \le \lVert S \rVert \, \lVert T \rVert_{\mathrm{HS}}$'dir. Eşlenik operatörün Hilbert-Schmidt normu aynıdır, dolayısıyla $\lVert TS \rVert_{\mathrm{HS}} \le \lVert S \rVert \, \lVert T \rVert_{\mathrm{HS}}$ de geçerlidir.

::: proposition prop:fdet-trace (Bir çarpımın izi) {lean="none: the library has the trace only for operators of finite rank"}
$A : H_2 \to H_1$ ve $B : H_1 \to H_2$ Hilbert-Schmidt operatörleri ve $T = AB$ olsun. $H_1$'in her $(e_n)$ ortonormal tabanı için
$$ \operatorname{tr} T = \sum_n \langle e_n, T e_n \rangle $$
serisi mutlak yakınsar ve toplamı tabana bağlı değildir. Ayrıca $|\operatorname{tr} AB| \le \lVert A \rVert_{\mathrm{HS}} \lVert B \rVert_{\mathrm{HS}}$ ve $\operatorname{tr} AB = \operatorname{tr} BA$'dır.
:::

::: proof
$\langle e_n, ABe_n \rangle = \langle A^*e_n, Be_n \rangle$'dir. Cauchy-Schwarz eşitsizliği gereğince $\sum_n |\langle A^*e_n, Be_n \rangle| \le \lVert A^* \rVert_{\mathrm{HS}} \lVert B \rVert_{\mathrm{HS}}$'dir ve $\lVert A^* \rVert_{\mathrm{HS}} = \lVert A \rVert_{\mathrm{HS}}$'dir. Bu, mutlak yakınsaklığı ve sınırı verir.

$(f_m)$, $H_2$'nin bir ortonormal tabanı olsun. Parseval özdeşliği gereğince
$$ \langle A^*e_n, Be_n \rangle = \sum_m \langle A^*e_n, f_m \rangle \langle f_m, Be_n \rangle = \sum_m \langle B^*f_m, e_n \rangle \langle e_n, Af_m \rangle . $$
$n$ ve $m$ üzerinden çift seri mutlak yakınsar, çünkü $\sum_{n,m} |\langle e_n, Af_m \rangle|^2 = \lVert A \rVert_{\mathrm{HS}}^2$'dir ve aynısı $B$ için de geçerlidir. Demek ki önce $n$ üzerinden toplayabiliriz. Bu, $\sum_m \langle B^*f_m, Af_m \rangle = \sum_m \langle f_m, BAf_m \rangle$ verir ve buradan
$$ \sum_n \langle e_n, ABe_n \rangle = \sum_m \langle f_m, BAf_m \rangle . $$
Sağ taraf $(e_n)$'yi içermez, dolayısıyla sol taraf her taban için aynıdır. Bu, $\operatorname{tr} AB = \operatorname{tr} BA$'dır.
:::

Toplam yalnızca $T$'yi kullanır, dolayısıyla $A$ ve $B$ çarpanlarına da bağlı değildir.

Bir $T = A_1B_1 + \dots + A_rB_r$ toplamı da bir tane çarpımdır. $A : H_2^r \to H_1$, $(y_1, \dots, y_r) \mapsto \sum_i A_i y_i$ operatörü, $B : H_1 \to H_2^r$ de $x \mapsto (B_1x, \dots, B_rx)$ operatörü olsun. O zaman $T = AB$'dir ve ikisi de Hilbert-Schmidt operatörüdür. $C$ sınırlıysa $CT = (CA)B$ ve $TC = A(BC)$ yine çarpımdır. Demek ki bu operatörler iki yanlı bir ideal oluşturur ve iz doğrusaldır.

N7, $\sum_n s_n(T) < \infty$ olan kompakt bir operatöre [[trace-class-operator|iz sınıfı operatör]] der (@def:cst-trace-class). Bu, aynı sınıftır. @thm:cst-schmidt teoremindeki gibi $Tx = \sum_n s_n \langle e_n, x \rangle f_n$ ise $Bx = \sum_n s_n^{1/2} \langle e_n, x \rangle e_n$ ve $Ax = \sum_n s_n^{1/2} \langle e_n, x \rangle f_n$ olsun. O zaman $T = AB$ ve $\lVert A \rVert_{\mathrm{HS}}^2 = \lVert B \rVert_{\mathrm{HS}}^2 = \sum_n s_n$'dir. Tersine, $T = AB$ olsun. O zaman $\sum_n s_n = \sum_n \langle f_n, Te_n \rangle = \sum_n \langle A^*f_n, Be_n \rangle \le \lVert A \rVert_{\mathrm{HS}} \lVert B \rVert_{\mathrm{HS}}$'dir.

::: definition def:fdet-trace-class-determinant (Birim operatör ile iz sınıfı bir operatörün toplamının determinantı)
$T = AB$ iki Hilbert-Schmidt operatörünün bir çarpımı olsun.
$$ \det(I + T) = \det\nolimits_2(I + T) \, e^{\operatorname{tr} T} $$
sayısı **birim operatör ile iz sınıfı bir operatörün toplamının determinantı**dır (determinant for trace class operators), kısaca iz sınıfı operatörler için determinanttır. Burada $\det_2(I + T)$, $A' = -T$ operatörü için $\det_2(I - A')$ düzenlileştirilmiş determinantıdır.
:::

$T$'nin rankı sonluysa bu, $\det_2$'nin tanımı gereğince, bildiğimiz determinanttır. Sağdaki iki çarpan yalnızca $T$'ye bağlıdır. Demek ki değer, $T$'yi yazdığımız $AB$ çarpımına bağlı değildir.

::: theorem thm:fdet-trace-class-determinant (Determinant için kurallar) {lean="none: the library has no determinants of operators on spaces of infinite dimension"}
$S$ ve $T = AB$'nin her biri iki Hilbert-Schmidt operatörünün çarpımı olsun.

1. Hilbert-Schmidt normunda $A_n \to A$ ve $B_n \to B$ ise $\det(I + A_nB_n) \to \det(I + AB)$'dir. Özel olarak $\Pi_n$, bir ortonormal tabanın ilk $n$ vektörü olan $e_1, \dots, e_n$'nin gerdiği uzay üzerine ortogonal izdüşümse
$$ \det \big( \delta_{ij} + \langle e_i, T e_j \rangle \big)_{i, j \le n} = \det(I + \Pi_n T \Pi_n) \to \det(I + T) . $$
2. $\det \big( (I + S)(I + T) \big) = \det(I + S) \det(I + T)$.
3. $\det(I + AB) = \det(I + BA)$.
4. Ancak ve ancak $I + T$ tersinir değilse $\det(I + T) = 0$'dır.
5. Açık bir aralıktaki $t$ için $T(t) = A(t)B(t)$ olsun; burada $A(t)$ ve $B(t)$ Hilbert-Schmidt normunda türevlenebilirdir. O zaman $T' = A'B + AB'$'dür. $I + T(t)$'nin tersinir olduğu her $t$'de $\det(I + T(t))$ türevlenebilirdir ve
$$ \frac{1}{\det(I + T(t))} \, \frac{d}{dt} \det(I + T(t)) = \operatorname{tr} \big( (I + T(t))^{-1} \, T'(t) \big) . $$ {#eq:fdet-log-derivative}
:::

@eq:fdet-log-derivative eşitliğinin sol tarafı, logaritmanın her dalı için $\log\det(I + T(t))$'nin türevidir.

::: proof
*Madde 1.* $\lVert A_nB_n - AB \rVert_{\mathrm{HS}} \le \lVert A_n - A \rVert_{\mathrm{HS}} \lVert B_n \rVert_{\mathrm{HS}} + \lVert A \rVert_{\mathrm{HS}} \lVert B_n - B \rVert_{\mathrm{HS}} \to 0$'dır. Demek ki @thm:fdet-regularized gereğince $\det_2(I + A_nB_n) \to \det_2(I + AB)$'dir. $\operatorname{tr} A_nB_n - \operatorname{tr} AB$ sayısı $\operatorname{tr} (A_n - A)B_n + \operatorname{tr} A(B_n - B)$'dir ve aynı sınırla 0'a yakınsar. Bu, limiti verir. Özel durum için $A_n = \Pi_n A$ ve $B_n = B\Pi_n$ olsun. Hilbert-Schmidt normunda $\Pi_n A \to A$'dır, çünkü $\lVert A - \Pi_n A \rVert_{\mathrm{HS}}^2 = \sum_{j > n} |A^*e_j|^2 \to 0$'dır. Aynı biçimde $B\Pi_n \to B$'dir. Matris, $\Pi_nT\Pi_n$'nin, uzayının $e_1, \dots, e_n$ tabanındaki matrisidir.

*Madde 2.* $S = A_1B_1$ ve $T = A_2B_2$ olsun. O zaman $(I + S)(I + T) = I + U$'dur; burada
$$ U = S + T + ST = A_1B_1 + A_2B_2 + A_1 (B_1T) . $$
Bu, üç çarpımın toplamıdır, dolayısıyla çarpanları $\mathcal{A} = (A_1, A_2, A_1)$ ve $\mathcal{B} = (B_1, B_2, B_1T)$ olan bir tane $\mathcal{A}\mathcal{B}$ çarpımıdır. $T$'nin içinde de olmak üzere, $A_i$'nin yerine $\Pi_nA_i$ ve $B_i$'nin yerine $B_i\Pi_n$ koyun. Bütün çarpanlar Hilbert-Schmidt normunda yakınsar. Her $n$ için operatörlerin rankı sonludur ve kural matrisler için doğrudur. 1\. madde gereğince üç determinantın hepsi yakınsar ve kural limitte geçerlidir.

*Madde 3.* Önce $A$ ve $B$'nin rankları sonlu olsun. $V_1$ ve $V_2$, $\operatorname{ran} A$'yı ve $\operatorname{ran} B$'yi içeren sonlu boyutlu uzaylar olsun. O zaman $A : V_2 \to V_1$ ve $B : V_1 \to V_2$ matristir ve iddia, $P = -A$ ve $Q = B$ ile @lem:fdet-sylvester lemmasıdır. Genel durum için $A_n = \Pi_nA$ ve $B_n = B\Pi_n$ alın ve 1. maddeyi $A_nB_n$ ve $B_nA_n$ için kullanın.

*Madde 4*, @thm:fdet-regularized teoreminin 3. maddesidir, çünkü $e^{\operatorname{tr} T} \ne 0$'dır.

*Madde 5.* Önce $I$ yakınındaki determinanta ihtiyacımız var. $X$, $\eta = \lVert X \rVert_{\mathrm{HS}} \le \frac12$ olan bir Hilbert-Schmidt operatörü olsun ve $f(z) = \det_2(I + zX)$ olsun. Sonlu ranklı $X$ için $f(0) = 1$ ve $f'(0) = 0$'dır, çünkü $f(z) = \det(I + zX)e^{-z\operatorname{tr}X}$'tir. @thm:cif-weierstrass gereğince bu her $X$ için doğru kalır. @thm:fdet-regularized teoreminin 1. maddesi gereğince $|z| \le \frac1\eta$ için $|f(z)| \le e^{1/2}$'dir. Demek ki Cauchy kestirimleri $z^n$'nin katsayısını $e^{1/2}\eta^n$ ile sınırlar ve
$$ |\det\nolimits_2(I + X) - 1| \le e^{1/2} \sum_{n \ge 2} \eta^n \le 2 e^{1/2} \eta^2 . $$ {#eq:fdet-near-one}

Şimdi $t$'yi sabitleyin ve $A = A(t)$, $B = B(t)$, $T = AB$ ve $T_h = T(t + h)$ yazın. O zaman
$$ \frac{T_h - T}{h} = \frac{A(t + h) - A}{h} \, B(t + h) + A \, \frac{B(t + h) - B}{h} . $$ {#eq:fdet-difference-quotient}
Bütün çarpanlar Hilbert-Schmidt normunda yakınsar, dolayısıyla bu, $T' = A'B + AB'$'ye yakınsar. $I + T$, tersi $Q$ ile tersinir olsun. O zaman $X_h = Q(T_h - T)$ ile $I + T_h = (I + T)(I + X_h)$'dir. 2\. madde gereğince
$$ \frac{\det(I + T_h)}{\det(I + T)} = \det(I + X_h) = \det\nolimits_2(I + X_h) \, e^{\operatorname{tr} X_h} . $$
@eq:fdet-difference-quotient gereğince küçük $h$ için $\lVert X_h \rVert_{\mathrm{HS}} \le C|h|$'dir, dolayısıyla @eq:fdet-near-one gereğince $\det_2(I + X_h) = 1 + O(h^2)$'dir. @prop:fdet-trace önermesindeki iz sınırı ve @eq:fdet-difference-quotient, $\frac1h \operatorname{tr} X_h \to \operatorname{tr} (QT')$ verir. Buradan oran $1 + h \operatorname{tr}(QT') + o(h)$'dir ve bu, @eq:fdet-log-derivative eşitliğidir.
:::

## Üç determinant

$[a, b]$ üzerindeki bir $k$ çekirdeği ve onun $K$ operatörü için artık $\lambda$'nın üç fonksiyonu var.

| Fonksiyon | Neye ihtiyaç duyar | Sıfırlar |
| --- | --- | --- |
| $D(\lambda)$ | $k(x, x)$ değerleriyle birlikte sürekli bir çekirdek | karakteristik değerler, katlılıklarıyla |
| $\det_2(I - \lambda K)$ | $L^2$'de bir çekirdek | karakteristik değerler |
| $\det(I - \lambda K)$ | $K$, iki Hilbert-Schmidt operatörünün çarpımıdır | karakteristik değerler |

Üçü de varsa
$$ \det\nolimits_2(I - \lambda K) = D(\lambda) \, e^{\lambda \int_a^b k(x, x) \, dx} = \det(I - \lambda K) \, e^{\lambda \operatorname{tr} K} . $$ {#eq:fdet-three}
Demek ki ancak ve ancak $\operatorname{tr} K = \int_a^b k(x, x) \, dx$ ise her $\lambda$ için $D(\lambda) = \det(I - \lambda K)$'dir. Sürekli $a$ ve $b$ çekirdekleriyle $k(x, y) = \int_a^b a(x, z) \, b(z, y) \, dz$ durumu için bir ispat şöyledir. $\lVert B \rVert_{\mathrm{HS}}^2 = \iint |b|^2$ normu $\sum_n \langle A^*e_n, Be_n \rangle = \iint a(y, x) \, b(x, y) \, dx \, dy$ iç çarpımına aittir, çünkü bir norm kendi iç çarpımını belirler. Demek ki $\operatorname{tr} AB = \int_a^b k(y, y) \, dy$'dir. $\operatorname{tr} K = \int_a^b k(x, x) \, dx$ denklemi, iz sınıfı bir operatörün her sürekli çekirdeği için doğrudur [@bornemann2010, Kısım 2]. Bunu ispatsız ifade ediyoruz.

::: example ex:fdet-factors (Bir çekirdek, iki çarpan)
$M$, $L^2[0, 1]$ üzerinde, çekirdeği $y \le x$ için 1 ve $y > x$ için 0 olan operatör olsun. Bu bir Hilbert-Schmidt operatörüdür, $M^{\mathsf T}$ de öyledir. $MM^{\mathsf T}$'nin çekirdeği $\int_0^1 \mathbf{1}_{z \le x} \mathbf{1}_{z \le y} \, dz = \min(x, y)$, $M^{\mathsf T}M$'nin çekirdeği ise $1 - \max(x, y)$'dir. @thm:fdet-trace-class-determinant teoreminin 3. maddesi gereğince iki çekirdeğin determinantı aynıdır: $\det(I - \lambda MM^{\mathsf T}) = \det(I - \lambda M^{\mathsf T}M)$. $MM^{\mathsf T}$'nin izi $\iint \mathbf{1}_{z \le x} \, dz \, dx = \frac12$'dir ve bu aynı zamanda $\int_0^1 x \, dx$'tir. Demek ki bu determinant, @ex:fdet-min-kernel örneğindeki $D(\lambda) = \cos\sqrt\lambda$'dır.

Şimdi $A(t) = -tM$ ve $B = M^{\mathsf T}$ alın. @eq:fdet-log-derivative gereğince $\log \cos \sqrt t$'nin türevi, $K = MM^{\mathsf T}$ ile, $- \operatorname{tr} \big( (I - tK)^{-1} K \big)$'dir. $t = 0$'da iki taraf da $-\frac12$'dir.
:::

::: pitfall pit:fdet-commutator ($AB - BA$'nın izi)
$\operatorname{tr} AB = \operatorname{tr} BA$ kuralı iki Hilbert-Schmidt operatörü ya da bir iz sınıfı operatör ile bir sınırlı operatör gerektirir. $AB - BA$'nın rankının sonlu olması yetmez. $\ell^2$ üzerinde $S(x_1, x_2, \dots) = (0, x_1, x_2, \dots)$ olsun. O zaman $S^*S - SS^*$ birinci koordinat üzerine izdüşümdür ve izi 0 değil, 1'dir.
:::

::: check chk:fdet-trace-class
1. $T = AB$ iki Hilbert-Schmidt operatörünün bir çarpımı ve $C$ sınırlı olsun. $\operatorname{tr} CT = \operatorname{tr} TC$ olduğunu gösterin.
2. $T$, $\ell^2$ üzerinde $\sum_n |t_n| < \infty$ ile $(x_n) \mapsto (t_n x_n)$ köşegen operatörü olsun. $\det(I + T) = \prod_n (1 + t_n)$ olduğunu gösterin.
3. $I + T$ tersinir olsun. İz sınıfı bir $S$ operatörüyle $(I + T)^{-1} = I + S$ olduğunu gösterin ve $\det(I + S)$'yi bulun.
:::
