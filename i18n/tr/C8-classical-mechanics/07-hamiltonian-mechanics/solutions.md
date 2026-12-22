---
title: "Çözümler"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/solutions.md
source_hash: "df6ff5b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hmec-opening
1. $p = m\ell^2v + b$'dir. Tersi $v = (p - b)/(m\ell^2)$'dir ve pürüzsüzdür. Demek ki $L$ hiperdüzenlidir.
2. $p = mv/\sqrt{1 - v^2/c_0^2}$'dir. Bunun $m(1 - v^2/c_0^2)^{-3/2}$ türevi pozitiftir ve $v \to \pm c_0$ iken $p \to \pm\infty$'dur. Demek ki dönüşüm $\mathbb{R}$ üzerine birebir örtendir. $p^2(1 - v^2/c_0^2) = m^2v^2$'den $v = p/\sqrt{m^2 + p^2/c_0^2}$ elde ederiz.
3. $p_x = mx'$ ve $p_y = my'$ ile $r' = (xx' + yy')/r$ ve $r^2\theta' = xy' - yx'$'dür. Demek ki $p_r = (xp_x + yp_y)/r$ ve $p_\theta = xp_y - yp_x$'tir.
:::

::: answer chk:hmec-legendre
1. $\sinh v = p$, $v = \operatorname{arsinh}p$ ve $\cosh v = \sqrt{1 + p^2}$ verir. Demek ki $g(p) = p\operatorname{arsinh}p - \sqrt{1 + p^2}$'dir.
2. @ex:hmec-quartic gereğince $\frac14v^4$'ün dönüşümü $\frac34\lvert p\rvert^{4/3}$'tür. $v = 2$ için eşitlik yalnızca $p = f'(2) = 8$'de geçerlidir; orada iki taraf da $16$'dır.
3. $p > 0$ için maksimum $v = \ln p$'dedir ve değeri $p\ln p - p$'dir. $p = 0$ için supremum $0$'dır ve ona ulaşılmaz. $p < 0$ için, $v \to -\infty$'un gösterdiği gibi, $+\infty$'dur. Büyüme bozulur: $v \to -\infty$ iken $e^v/\lvert v\rvert \to 0$'dır.
:::

::: answer chk:hmec-equations
1. $q' = p$ ve $p' = -\nu^2q$, $q = a\cos\nu t$ ve $p = -a\nu\sin\nu t$ verir. Durum $\nu^2q^2 + p^2 = \nu^2a^2$ elipsi üzerinde hareket eder. $p > 0$ için $q$ koordinatı artar, dolayısıyla saat yönünde dolaşır.
2. @ex:hmec-quartic ve @prop:hmec-legendre-involution önermesinin 3. maddesi gereğince $L = \frac14v^4 - U(q)$'dur. Düzenli değildir, çünkü $W = 3v^2$, $v = 0$'da $0$'dır. Demek ki @def:hmec-hamiltonian-function onu kapsamaz.
3. Hayır. Her çözüm boyunca $H$ sabittir. $z$'den başlayan çözüm $z_*$'a yakınsıyorsa, $H$ sürekli olduğundan $H(z) = H(z_*)$'dır. Bu, $z_*$'ın yakınındaki bütün $z$'ler için geçerliyse $H$, $z_*$'ın yakınında sabittir ve oradaki bütün durumlar durgundur. Demek ki $z_*$'a yakınsamazlar.
:::

::: answer chk:hmec-symplectic
1. $q' = q$ ve $p' = -p$'dir, dolayısıyla $X_H = q\,\partial_q - p\,\partial_p$'dir ve akış $(q, p) \mapsto (e^tq, e^{-t}p)$'dir. Eğriler, $qp = \text{sabit}$ hiperbollerinin kolları, dört yarı eksen ve $(0, 0)$ durgun durumudur.
2. $F^*(dq \wedge dp) = d(-p) \wedge dq = dq \wedge dp$'dir. $H'$ fonksiyonu $H'(-p, q) = \frac12(p^2 + \nu^2q^2)$'yi sağlamalıdır. Demek ki $H'(q, p) = \frac12(q^2 + \nu^2p^2)$'dir.
3. $\nabla F = u_3e_3$'tür, dolayısıyla $X_H(u) = u_3\,e_3 \times u$'dur. İki kutup ve $u_3 = 0$ ekvatorunun bütün noktaları durgundur. Kürenin iki yarısı zıt yönlerde döner.
:::

::: answer chk:hmec-liouville
1. $q' = p$ ve $p' = 0$'dır, dolayısıyla $\Phi_t(q, p) = (q + tp, p)$'dir. Kare, köşeleri $(0, 0)$, $(1, 0)$, $(1 + t, 1)$ ve $(t, 1)$ olan paralelkenara gider. Alanı $1$'dir.
2. $c = b/m = 0.3$'tür, dolayısıyla çarpan $e^{-3} \approx 0.050$'dir.
3. Evet. Doğrusal bir $M$ dönüşümü formu $\det M\,dq \wedge dp$'ye taşır ve burada $\det M = 1$'dir. $n = 1$ için yönlü alanı korumakla $\omega$'yı korumak aynıdır.
:::

::: answer chk:hmec-recurrence
1. Hayır. $D$ bölgesi doğru olurdu ya da dönüşümün kendi içine gönderdiği $(0, \infty)$ gibi bir küme olurdu ve bunlar sınırlı değildir.
2. $x \in (\frac12, 1)$ için $k \ge 1$ olan bütün $x/2^k$ yinelemeleri $\frac12$'den küçüktür. Hacim hakkındaki varsayım bozulur, çünkü $\lvert\det D\Phi\rvert = \frac12$'dir.
3. $V/a^d = 1/0.01 = 100$'dür, dolayısıyla $1 \le k \le 100$'dür.
:::

::: answer chk:hmec-examples
1. $16m\ell^2\nu = 50.08$, yani yaklaşık $50.1$'dir; birimi kg m$^2$/s'dir, bu da joule çarpı saniye ile aynıdır.
2. $L = \frac12m(r'^2 + r^2\theta'^2 + r^2\sin^2\theta\,\varphi'^2)$'dir. Demek ki $H = \dfrac{1}{2m}\Bigl( p_r^2 + \dfrac{p_\theta^2}{r^2} + \dfrac{p_\varphi^2}{r^2\sin^2\theta} \Bigr)$'dir.
3. $H = \frac12\bigl( p_x^2 + (p_y - x)^2 + p_z^2 \bigr)$, $y$'yi içermez, dolayısıyla $p_y' = 0$'dır. $p_y = y' + x$ olduğundan $y' = p_y - x$'tir. $x = p_y$'de hız vektörünün $y$ bileşeni yoktur. Demek ki $p_y$, çemberin merkezinin birinci koordinatıdır; burada $1$'dir.
:::

## Alıştırmalar

::: solution exr:hmec-polar
$L = \frac12m(r'^2 + r^2\theta'^2) - U(r)$, $p_r = mr'$ ve $p_\theta = mr^2\theta'$ verir. $r' = p_r/m$ ve $\theta' = p_\theta/(mr^2)$ ile
$$ H = p_rr' + p_\theta\theta' - L = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} + U(r) . $$
Hamilton denklemleri şunlardır:
$$ r' = \frac{p_r}{m} , \qquad \theta' = \frac{p_\theta}{mr^2} , \qquad p_r' = \frac{p_\theta^2}{mr^3} - U'(r) , \qquad p_\theta' = 0 . $$
$p_\theta$ momentumu sabittir.
:::

::: solution exr:hmec-shifted-quadratic
$f'(v) = av + b = p$, $v = (p - b)/a$ verir. O zaman
$$ g(p) = pv - \tfrac12av^2 - bv = (p - b)v - \tfrac12av^2 = \frac{(p - b)^2}{2a} . $$
İkinci dönüşüm için $g'(p) = (p - b)/a = v$'yi çözün; $p = av + b$'dir. Değer $pv - g(p) = av^2 + bv - \frac12av^2 = \frac12av^2 + bv = f(v)$'dir.
:::

::: solution exr:hmec-natural
Bir $T_2 = \frac12\sum W_{ij}v^iv^j$ kuadratik formu için $\sum v^i\,\partial T_2/\partial v^i = 2T_2$, doğrusal bir form için $\sum v^i\,\partial T_1/\partial v^i = T_1$'dir. Bir doğal sistem için $E = 2T - (T - U) = T + U$'dur ve $H$, $(q, p)$ değişkenlerinde bu fonksiyondur. $L = T_2 + T_1 - U$ için şunu elde ederiz:
$$ E = 2T_2 + T_1 - (T_2 + T_1 - U) = T_2 + U . $$
Doğrusal terim $E$'de geçmez. Ama momentumları değiştirir, böylece $H(q, p)$'yi de değiştirir.
:::

::: solution exr:hmec-half-time
Diverjans $-0.2$'dir, dolayısıyla alan ilk alanın $e^{-0.2t}$ katıdır. $t = 5\ln2 \approx 3.47$'de onun yarısıdır. $n = 1$ ve $c = 0.2$ ile @prop:hmec-damped gereğince çarpan her bölge için aynıdır.
:::

::: solution exr:hmec-involution
$f'' > 0$ olduğundan $f'$ kesin artandır ve her gerçek değeri alır. Demek ki $f'(v) = p$'nin tam olarak bir $v(p)$ çözümü vardır ve ters fonksiyon teoremi gereğince $v$, $v'(p) = 1/f''(v(p))$ ile $C^1$ sınıfındandır. O zaman
$$ g'(p) = v + pv'(p) - f'(v)v'(p) = v , \qquad g''(p) = v'(p) = \frac{1}{f''(v)} > 0 . $$
$g'$ fonksiyonu her gerçek $v$ değerini, $p = f'(v)$'de alır. Demek ki formül $g$ için kullanılabilir. $v$'deki değeri, $g'(p) = v$, yani $p = f'(v)$ olmak üzere, $vp - g(p)$'dir. Bu da $vp - (pv - f(v)) = f(v)$'dir.
:::

::: solution exr:hmec-charge
$v_i = (p_i - eA_i)/m$ yazın. Hamilton denklemlerinin birinci yarısı $x_i' = \partial H/\partial p_i = v_i$'dir. İkinci yarısı şudur:
$$ p_i' = -\frac{\partial H}{\partial x_i} = e\sum_jv_j\frac{\partial A_j}{\partial x_i} - e\frac{\partial\phi}{\partial x_i} . $$
Hareket boyunca $\frac{d}{dt}A_i = \partial A_i/\partial t + \sum_jv_j\,\partial A_i/\partial x_j$'dir. $mv_i = p_i - eA_i$'den
$$ mv_i' = e\Bigl( -\frac{\partial\phi}{\partial x_i} - \frac{\partial A_i}{\partial t} \Bigr) + e\sum_jv_j\Bigl( \frac{\partial A_j}{\partial x_i} - \frac{\partial A_i}{\partial x_j} \Bigr) . $$
Birinci parantez, elektrik alanının $E_i$ bileşenidir. $i = 1$ için toplam $v_2(\partial_1A_2 - \partial_2A_1) - v_3(\partial_3A_1 - \partial_1A_3) = v_2B_3 - v_3B_2$, yani $\mathbf{v} \times \mathbf{B}$'nin birinci bileşenidir. Öbür ikisi, indislerin döngüsel değişimiyle çıkar.
:::

::: solution exr:hmec-levels
$\frac12p^2 \ge 0$ ve $-\cos q \ge -1$ olduğundan şu durumlar vardır.

- $E < -1$ için küme boştur.
- $E = -1$ için $(0, 0)$ durgun durumudur; bu bir yörüngedir.
- $-1 < E < 1$ için, $(0, 0)$ etrafında, $\lvert q\rvert \le \arccos(-E)$ olan bir kapalı eğridir. Üzerinde durgun durum yoktur, dolayısıyla bir yörüngedir, bir salınımdır.
- $E = 1$ için $(\pi, 0)$ durgun durumu ile $p = \pm2\cos(q/2)$, $\lvert q\rvert < \pi$ ile verilen iki eğridir. Bunlar üç yörüngedir. Birlikte, silindirin etrafına çizilmiş bir sekiz rakamına benzerler.
- $E > 1$ için iki $p = \pm\sqrt{2(E + \cos q)}$ grafiğinden, yani silindirin etrafını dolaşan iki kapalı eğriden oluşur. Bunlar iki yörüngedir, iki yöndeki dönmelerdir.
:::

::: solution exr:hmec-linear
$H(\mathbf{x}) = \frac12\mathbf{x} \cdot S\mathbf{x}$ alın. $S$ simetrik olduğundan $\nabla H = S\mathbf{x}$ ve $\mathbf{x}' = J\nabla H = JS\mathbf{x}$'tir. Bir matrisin izi ile devriğinin izi eşittir, dolayısıyla
$$ \operatorname{tr}(JS) = \operatorname{tr}\bigl( (JS)^{\mathsf T} \bigr) = \operatorname{tr}(SJ^{\mathsf T}) = -\operatorname{tr}(SJ) = -\operatorname{tr}(JS) . $$
Buradan $\operatorname{tr}(JS) = 0$ ve @eq:dep-det-exp gereğince $\det e^{tJS} = e^{t\operatorname{tr}(JS)} = 1$ çıkar.
:::

::: solution exr:hmec-linear-term
$p = v + A(q)$'dur ve pürüzsüz tersi $v = p - A(q)$'dur. Demek ki $L$ hiperdüzenlidir ve
$$ H = p \cdot v - \tfrac12\lvert v\rvert^2 - A \cdot v = \tfrac12\lvert v\rvert^2 = \tfrac12\lvert p - A(q)\rvert^2 . $$
Lagrange denklemleri $v = q'$'de $\frac{d}{dt}(q' + A(q)) = \nabla_q(A(q) \cdot v)$'dir. Sol taraf $q'' + DA\,q'$, sağ taraf $DA^{\mathsf T}q'$'dür. Demek ki $q'' = (DA^{\mathsf T} - DA)q'$'dür. $A = \nabla\chi$ ise $DA$, $\chi$'nin Hesse matrisidir ve simetriktir. Demek ki $q'' = 0$'dır ve hareketler doğrular üzerindeki düzgün hareketlerdir.
:::

::: solution exr:hmec-scaling
$F^*(dq \wedge dp) = d(aq) \wedge d(p/a) = dq \wedge dp$'dir, dolayısıyla $F$ her $a$ için $\omega$'yı korur. $H'(q, p) = \frac12\nu(q^2 + p^2)$ olsun. O zaman $H' \circ F = \frac12(\nu a^2q^2 + \nu p^2/a^2)$'dir ve bu, $a = \sqrt\nu$ için $H$'dir. @prop:hmec-coordinates önermesinin 2. maddesi gereğince $F$, $H$'nin hareketlerini $H'$'nün hareketlerine taşır. $H'$'nün $E$ enerjili yörüngesi, alanı $2\pi E/\nu$ olan $\sqrt{2E/\nu}$ yarıçaplı çemberdir. $F$ alanı koruduğundan $H$'nin yörüngesinin içindeki alan da $2\pi E/\nu$'dür. Periyot $2\pi/\nu$'dür; bu, alanın $E$'ye göre türevidir.
:::

::: solution exr:hmec-equations
$(t, q, v)$ değişkenlerinde, $p_i = \partial L/\partial v^i$ ile,
$$ dH = \sum_i\Bigl( v^i\,dp_i + p_i\,dv^i - \frac{\partial L}{\partial q^i}dq^i - \frac{\partial L}{\partial v^i}dv^i \Bigr) - \frac{\partial L}{\partial t}dt = \sum_i\Bigl( v^i\,dp_i - \frac{\partial L}{\partial q^i}dq^i \Bigr) - \frac{\partial L}{\partial t}dt . $$
$L$ hiperdüzenli olduğundan $(t, q, p)$ de koordinatlardır ve bunlarla
$$ dH = \sum_i\Bigl( \frac{\partial H}{\partial p_i}dp_i + \frac{\partial H}{\partial q^i}dq^i \Bigr) + \frac{\partial H}{\partial t}dt . $$
Koordinatların diferansiyelleri bağımsızdır. Demek ki $\partial H/\partial p_i = v^i$, $\partial H/\partial q^i = -\partial L/\partial q^i$ ve $\partial H/\partial t = -\partial L/\partial t$'dir.

Madde 1: $(q, p)(t) = \mathbb{F}L(q, q')$ boyunca $v = q'$'dür, dolayısıyla $q'^i = \partial H/\partial p_i$ her zaman geçerlidir. $p_i' = -\partial H/\partial q^i$ denklemi $\frac{d}{dt}\partial L/\partial v^i = \partial L/\partial q^i$ der; bu, Lagrange denklemidir. Madde 3: $dH$'nin ikinci formülüne bir çözüm koyun. O zaman $dH/dt = \sum(q'^ip_i' - p_i'q'^i) + \partial H/\partial t = \partial H/\partial t$'dir.
:::

::: solution exr:hmec-recurrence
$U$ simidin boş olmayan açık bir alt kümesi, $K \subseteq U$ da kenarı $a < 1$ olan bir kapalı küp olsun. $K, \Phi(K), \dots, \Phi^N(K)$ görüntülerinin her birinin hacmi $a^d$'dir. Bunu görmek için $K$'yi, görüntüleri haritaların içinde kalan sonlu sayıda küçük küpe bölün ve @thm:change-of-variables ile @prop:volume-additive kullanın. $N + 1 > 1/a^d$ ise, simidin hacmi $1$ olduğundan, görüntüler ikişer ikişer ayrık olamaz. Demek ki $i < j \le N$ ve $x, x' \in K$ ile $\Phi^i(x') = \Phi^j(x)$'tir. $\Phi^i$ birebir olduğundan $\Phi^{j-i}(x) \in K$'dir. Bu 1. maddedir. $\Phi^m$ kuvvetleri aynı varsayımları sağlar. Demek ki 2. maddenin ispatındaki iç içe yuvarlar aynı yolla seçilebilir ve bunlar simidin kompakt alt kümeleridir. Bu, $\Phi^{k_i}(y) \to y$ olan $y \in U$ ve $k_1 < k_2 < \cdots$ verir.

$\Phi(x) = x + \alpha$ için, simit üzerinde her $x$ için $\Phi^k(x) - x = k\alpha$'dır. $\Phi^{k_i}(y) \to y$'den simit üzerinde $k_i\alpha \to 0$ elde ederiz. Demek ki her $x$ için, aynı $k_i$ sayılarıyla, $\Phi^{k_i}(x) = x + k_i\alpha \to x$'tir.
:::

::: solution exr:hmec-liouville
Hamilton denklemleri $z' = J\nabla H(t, z)$'dir. Sağ tarafın $z$'ye göre türevi $JS(t)$'dir; burada $S(t)$, $H(t, \cdot)$'nin $\Phi_{t,s}(z)$ noktasındaki Hesse matrisidir. @thm:dep-differentiable gereğince $X' = JS(t)X$ ve $X(s) = I$'dır. $J^{\mathsf T} = -J$, $J^2 = -I$ ve $S^{\mathsf T} = S$'yi kullanırız:
$$ (X^{\mathsf T}JX)' = X^{\mathsf T}SJ^{\mathsf T}JX + X^{\mathsf T}JJSX = X^{\mathsf T}SX - X^{\mathsf T}SX = 0 . $$
Demek ki $X^{\mathsf T}JX$ ilk değeri olan $J$'yi korur. Determinant alırsak, $\det J \ne 0$ ile $(\det X)^2\det J = \det J$, dolayısıyla $\det X = \pm1$ olur. $\det X(t)$ fonksiyonu süreklidir ve $t = s$'de $1$'dir, dolayısıyla $1$'dir.

$\Phi_{t,s}$ dönüşümü açık $P_{t,s}$ kümesinden $P_{s,t}$ üzerine bir difeomorfizmadır. Kompakt Jordan ölçülebilir bir $D \subseteq P_{t,s}$ kümesi için, $f = 1$ ile @thm:change-of-variables, $\operatorname{vol}\Phi_{t,s}(D) = \int_D\lvert\det D\Phi_{t,s}\rvert = \operatorname{vol}D$ verir.
:::

::: solution exr:hmec-damped
$H = \lvert p\rvert^2/(2m) + U(q)$ olsun ve $R = \begin{pmatrix} 0 & 0 \\ 0 & I \end{pmatrix}$ momentumlar üzerine izdüşüm olsun. Sistem $z' = J\nabla H - cRz$'dir, dolayısıyla $H$'nin $S$ Hesse matrisiyle $X' = (JS - cR)X$'tir. Son çözümdeki gibi $S$'li terimler birbirini götürür ve
$$ (X^{\mathsf T}JX)' = -c\,X^{\mathsf T}(RJ + JR)X . $$
$RJ = \begin{pmatrix} 0 & 0 \\ -I & 0 \end{pmatrix}$ ve $JR = \begin{pmatrix} 0 & I \\ 0 & 0 \end{pmatrix}$ hesaplarız, dolayısıyla $RJ + JR = J$'dir. Buradan, $Z = X^{\mathsf T}JX$'in $Z' = -cZ$ ve $Z(0) = J$'yi sağladığı çıkar; bu da $Z = e^{-ct}J$ verir. $\omega(a, b) = a \cdot Jb$ olduğundan bu, $\Phi_t^*\,\omega = e^{-ct}\omega$'dır.

Matrislerin boyutu $2n$'dir, dolayısıyla determinantlar $(\det X)^2 = e^{-2nct}$ verir. $\det X$ sürekli olduğundan, hiçbir zaman $0$ olmadığından ve $t = 0$'da $1$ olduğundan $\det X = e^{-nct}$ elde ederiz. @thm:change-of-variables gereğince $\Phi_t(D)$'nin hacmi $e^{-nct}\operatorname{vol}(D)$'dir.
:::

::: solution exr:hmec-liouville1838
1. $\rho_i$, elemanları $\partial x^{(i-1)}/\partial a_k$ olan $i$. satır olsun. Bir determinantın türevi, bir satırın yerine türevinin konduğu $n$ determinantın toplamıdır. $i < n$ için $\rho_i' = \rho_{i+1}$'dir, dolayısıyla bu determinantın iki eşit satırı vardır ve $0$'dır. $x^{(n)} = P$ denkleminin $a_k$'ye göre türevini alırız. Bu şunu verir:
    $$ \rho_n' = \sum_{j=1}^n\frac{\partial P}{\partial x^{(j-1)}}\,\rho_j . $$
    $j < n$ olan terimler, orantılı iki satırı olan determinantlar verir. Yalnızca $j = n$ kalır ve $u' = u\,\partial P/\partial x^{(n-1)}$'dir.
2. $P$, $x^{(n-1)}$'i içermiyorsa $u' = 0$'dır. $a_k = x^{(k-1)}(t_0)$ ise matris $t_0$'da birim matristir, dolayısıyla $u(t_0) = 1$'dir ve bütün anlarda $u = 1$'dir.
3. Burada $n = 2$'dir ve $P = F(t, q)/m$, $q'$'yü içermez. Sabitler olarak $q$ ve $q'$'nün başlangıç değerlerini alın. 2\. madde gereğince, başlangıçtaki $(q, q')$'den $t$ anındaki $(q, q')$ durumuna giden dönüşümün türevinin determinantı $1$'dir. $q'$'den $p = mq'$'ye geçiş, başlangıçta da $t$ anında da, bütün alanları $m$ ile çarpar. Demek ki $q$ ve $p$ düzlemindeki dönüşümün determinantı da $1$'dir ve @thm:change-of-variables gereğince alanı korur.
:::

::: solution exr:hmec-poincare1890
1. $x, z \in A$ ve $i < j$ ile $\Phi^i(x) = \Phi^j(z)$ olduğunu varsayalım. $\Phi^i$ birebir olduğundan $x = \Phi^{j-i}(z)$'dir. Ama $x \in K$ ve $j - i \ge 1$'dir, dolayısıyla $z$, $A$'da değildir. Bu bir çelişkidir.
2. $C \subseteq A$ kompakt ve Jordan ölçülebilir, hacmi $\kappa$ olsun. 1\. madde gereğince $C, \Phi(C), \dots, \Phi^N(C)$ kümeleri ikişer ikişer ayrıktır. @thm:change-of-variables gereğince her birinin hacmi $\kappa$'dır. Hacmi $V$ olan bir kutunun içindedirler, dolayısıyla her $N$ için $(N + 1)\kappa \le V$'dir. Buradan $\kappa = 0$ çıkar.
3. $\Phi$'nin yerine $\Phi^h$ dönüşümünü kullanın. Yeni kümenin bir $x$ noktası, bütün $k \ge 1$'ler için $(\Phi^h)^k(x) \notin K$'yi sağlar. Demek ki yeni küme, $\Phi^h$'ye ait $A$ kümesinin içindedir ve 2. madde uygulanır.

$K$'nin yalnızca sonlu kez geri gelen noktaları, 3. maddenin kümelerinin bütün $h$'ler üzerinden birleşimidir. Bu birleşimin hacminin $0$ olduğunu işe yarar bir anlamda söylemek için, N6'daki gibi, küme dizileri için toplamsal olan bir ölçü gerekir.
:::

::: solution exr:hmec-compute
Paketin `PhaseArea(Circle(Point{0, 1.4}, 0.5), Flow(Pendulum(0), 5, 500), 2000, 0)` çağrısı $0.785394$ alanını verir. $\pi/4 = 0.785398$'den farkı $10^{-5}$'ten azdır. Sınırın bu andaki uzunluğu $6.82$'dir ve iki komşu arasındaki en büyük uzaklık $0.008$'dir. Hatanın çoğu Runge-Kutta yönteminden değil, çokgenden gelir.

`Pendulum(0.2)` ve $8000$ noktayla alan $0.288932$'dir. Bu, yazılan basamaklarıyla $e^{-1}\pi/4$'tür.
:::

::: solution exr:hmec-lean
$AJA^{\mathsf T} = J$'de determinant alın. $\det J$ tersinir eleman olduğundan $(\det A)^2 = 1$'dir. $2 \times 2$ matrisler için $A^{\mathsf T}JA = J$'nin birinci satır ve ikinci sütunundaki eleman $ad - bc = 1$'dir. Mathlib'de genel $\det A = 1$ ifadesi de `SymplecticGroup.det_eq_one` olarak vardır.

```lean
open Matrix

/-- A symplectic matrix has an invertible determinant. -/
theorem unit_det {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix (n ⊕ n) (n ⊕ n) ℝ) (hA : A ∈ symplecticGroup n ℝ) :
    IsUnit A.det := by
  have h := congrArg det (SymplecticGroup.mem_iff.mp hA)
  rw [det_mul, det_mul, det_transpose] at h
  have hJ : IsUnit (J n ℝ).det := isUnit_det_J n ℝ
  have h1 : A.det * A.det = 1 := by
    apply mul_right_cancel₀ hJ.ne_zero
    linarith
  exact IsUnit.of_mul_eq_one _ h1

/-- For one degree of freedom the determinant is 1. -/
theorem det_two (a b c d : ℝ)
    (h : !![a, b; c, d]ᵀ * !![0, 1; -1, 0] * !![a, b; c, d] = !![0, 1; -1, 0]) :
    a * d - b * c = 1 := by
  have h01 := congrFun (congrFun h 0) 1
  simp [Matrix.mul_apply, Fin.sum_univ_two] at h01
  linarith

/-- The general case is in Mathlib. -/
theorem det_one {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix (n ⊕ n) (n ⊕ n) ℝ) (hA : A ∈ symplecticGroup n ℝ) :
    A.det = 1 :=
  SymplecticGroup.det_eq_one hA
```
:::
