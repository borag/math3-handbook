---
title: "Çözümler"
source: content/N15-several-complex-variables/01-holomorphic-functions/solutions.md
source_hash: "d3dce69f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hsev-opening
1. $t \ne 0$ için doğru üzerindeki değer $\frac{tx}{x^2 + t^2}$'dir ve 0'a gider. İki eksen üzerinde değer 0'dır. Parabol üzerinde değer her $x \ne 0$ için $\frac{x^4}{2x^4} = \frac12$'dir. Demek ki $g$ orijinde sürekli değildir ve bunu hiçbir doğru göstermez.
2. Ancak ve ancak $\lvert w \rvert > 1$ ise. O zaman $\lvert z^2 + w^2 \rvert \ge \lvert w \rvert^2 - 1 > 0$'dır. $\lvert w \rvert \le 1$ için fonksiyonun kapalı diskte $z = \pm iw$ kutupları vardır ve açık diskte bunların yakınında sınırlı değildir.
3. $(z, 0)$'dan $(z, w)$'ye adım, $w$'nin bir fonksiyonu için @eq:hsev-slope kullanır. Sabit $z \ne 0$ için $g_1$ fonksiyonu $w$'ye göre holomorf değildir, dolayısıyla bu sınır onun için geçerli değildir.
:::

::: answer chk:hsev-space
1. Koordinatlarından tam olarak biri 0 olan bir nokta bir çemberi temsil eder. Orijin bir noktayı temsil eder.
2. Bidisk üzerinde $\lvert z \rvert^2 + \lvert w \rvert^2$ sayıları $2\delta^2$'ye istediğimiz kadar yaklaşır ve ona ulaşmaz. Demek ki koşul $2\delta^2 \le 1$, yani $\delta \le \frac{1}{\sqrt2}$'dir.
3. $L(z, w) = \frac12 z + \frac12 \bar z + \frac12 w - \frac12 \bar w$'dir, çünkü $i \operatorname{Im} w = \frac12 (w - \bar w)$'dir.
:::

::: answer chk:hsev-cauchy
1. $t \to 1$ limitinde. Orada $f$, küçük simitler üzerindeki değerleri $\mathbb{T}(a, r)$ üzerindeki değerlerine yakınsasın diye, kapalı polidisk üzerinde düzgün sürekli olmalıdır.
2. Her sabit $z$ için $w$'ye göre holomorftur. $z$'ye göre yalnızca $w = 0$ için holomorftur. $\bar\partial_1 f = w$ ve $\bar\partial_2 f = 0$'dır, dolayısıyla $f$ ancak ve ancak $(z, 0)$ noktalarında karmaşık türevlenebilirdir. Boş olmayan hiçbir açık küme üzerinde holomorf değildir.
3. Değer 1'dir. Bu, $f = 1$ fonksiyonu ve $(0, 0)$ noktası için Cauchy formülüdür.
:::

::: answer chk:hsev-series
1. $\binom31 / 3^4 = \frac{3}{81} = \frac{1}{27}$'dir. $M = 1$ ile ve hepsi 1 olan yarıçaplarla Cauchy kestirimi yalnızca $\lvert c_{(2,1)} \rvert \le 1$ verir.
2. $P(0, r) \subseteq B_2$ olan bütün yarıçaplar için. Bunlar $r_1^2 + r_2^2 \le 1$ olan yarıçaplardır.
3. Küme, her gerçek $\theta$ için $e^{i\theta} E = E$ koşulunu sağlamalıdır ve $\zeta$ ile birlikte, bütün $\lvert \tau \rvert \le 1$ için $\tau\zeta$'yı içermelidir. $\{ \lvert z \rvert + \lvert w \rvert < 1 \}$ kümesinin iki özelliği de vardır.
:::

::: answer chk:hsev-same
1. Evet. $p \ne q$ kümenin iki noktası olsun. $p + \tau (q - p)$ karmaşık doğrusu üzerinde birinci koordinat $p_1 + \tau (q_1 - p_1)$'dir. Bu, en çok bir $\tau$ için 0'dır ve bu $\tau$, $\tau = 0$ ya da $\tau = 1$ değildir. Bir noktası çıkarılmış düzlem yol bağlantılıdır, dolayısıyla $\tau = 0$'dan $\tau = 1$'e, bu $\tau$'dan kaçınan bir yol vardır.
2. Hayır, $f(z, w) = w$ bir örnektir. İkinci cevap evettir: $\partial_1^k f(0)$, $z \mapsto f(z, 0) = 0$'ın 0'daki $k$. türevidir.
3. $\Delta^2$ üzerinde evet, çünkü bütün $k$'ler için $\lvert f_k \rvert \le 1$'dir. $\mathbb{C}^2$ üzerinde hayır, çünkü $f_k(2, 1) = 2^k$'dir.
:::

::: answer chk:hsev-maps
1. Türev $F'(z, w) = \begin{pmatrix} 1 & 2w \\ 0 & 1 \end{pmatrix}$, ters dönüşüm ise $(u, v) \mapsto (u - v^2, v)$'dir. $J_F = 1$ olduğundan $F$ bütün hacimleri korur.
2. $\partial_2 F = 2w$'dir. $(1, 1)$'de bu 2'dir, dolayısıyla teorem uygulanır ve $g(z)$, $z = 1$ yakınında $z$'nin $g(1) = 1$ olan kareköküdür. $(0, 0)$'da 0'dır, dolayısıyla teorem uygulanmaz.
3. Evet, boyutu 1'dir. $h = z^2 + w^2 - 1$ için matris $(2z \;\; 2w)$'dir. Yalnızca orijinde 0'dır ve orijin kümede değildir. Demek ki @prop:hsev-equations her noktada uygulanır.
:::

::: answer chk:hsev-forms
1. $\partial (z \bar z w) = \bar z w \, dz + z \bar z \, dw$ ve $\bar\partial (z \bar z w) = z w \, d\bar z$'dir.
2. $(1, 1)$ tipinden $3 \cdot 3 = 9$ tane vardır. Derecesi 2 olan $\binom62 = 15$ taban formu vardır.
3. Evet, $u = w \bar z$ bir çözümdür.
:::

::: answer chk:hsev-ball
1. $F^m$'nin bileşenleri için $R$ sınırında. Bu sınır bütün $m$'ler için aynıdır ve Cauchy kestiriminin sağ yanında durur.
2. Birincisi değildir: $(-2.9, 0)$ kümededir, $(2.9, 0)$ değildir. İkincisi öyledir.
3. $(z, w) \mapsto (w, z)$ dönüşümü doğrusaldır ve normu korur, dolayısıyla $B_2$'nin bir otomorfizmasıdır. $(0, \frac12)$'yi $(\frac12, 0)$'a taşır.
4. $n = 1$ için ikinci bir $e_2$ vektörü yoktur. $\Delta$'nın sınırı bir çemberdir ve hiçbir düz disk içermez.
:::

## Alıştırmalar

::: solution exr:hsev-square
$f = \sum_j z_j \bar z_j$'dir, dolayısıyla $\bar\partial_j f = z_j$ ve
$$ \bar\partial f = \sum_j z_j \, d\bar z_j , \qquad \partial\bar\partial f = \sum_j dz_j \wedge d\bar z_j . $$
Fonksiyon pürüzsüzdür, dolayısıyla ancak ve ancak bütün $\bar\partial_j f = z_j$'lerin 0 olduğu yerde karmaşık türevlenebilirdir. Bu yalnızca orijindir.
:::

::: solution exr:hsev-ellipsoid
Kümeye $E$ deyin. $\rho_1 = \lvert z \rvert$ ve $\rho_2 = \lvert w \rvert$ ile @eq:hsev-volume şunu verir:
$$ \lambda(E) = 4\pi^2 \int_0^a \rho_1 \int_0^{b \sqrt{1 - \rho_1^2/a^2}} \rho_2 \, d\rho_2 \, d\rho_1 = 2\pi^2 b^2 \int_0^a \Bigl( \rho_1 - \frac{\rho_1^3}{a^2} \Bigr) d\rho_1 = 2\pi^2 b^2 \cdot \frac{a^2}{4} = \frac{\pi^2 a^2 b^2}{2} . $$
Ayrıca $T(z, w) = (az, bw)$ için $E = T(B_2)$'dir. $\det T' = ab$'dir, dolayısıyla gerçek determinant $a^2 b^2$ ve $\lambda(E) = a^2 b^2 \lambda(B_2) = a^2 b^2 \frac{\pi^2}{2}$'dir.
:::

::: solution exr:hsev-product-series
@eq:hsev-geometric gereğince seri, $\lvert z \rvert < 1$ ve $\lvert w \rvert < 1$ için $\sum_{j, k \ge 0} z^j w^k$'dir. Bütün katsayılar 1'dir. $\Delta^2$ bidiski üzerinde mutlak yakınsar.

Başka hiçbir noktada yakınsamaz. $\lvert z \rvert \ge 1$ ise $k = 0$ olan $z^j$ terimleri 0'a gitmez. $\lvert w \rvert \ge 1$ ise $w^k$ terimleri 0'a gitmez. Demek ki küme $\Delta^2$'nin kendisidir.
:::

::: solution exr:hsev-closed-forms
*Birinci form.* $\bar\partial f = d\bar w \wedge d\bar z + d\bar z \wedge d\bar w = 0$'dır, dolayısıyla form kapalıdır. Bir çözüm $u = \bar z \bar w$'dir.

*İkinci form.* $\bar\partial f = d\bar w \wedge d\bar z - d\bar z \wedge d\bar w = -2 \, d\bar z \wedge d\bar w \ne 0$'dır. Form kapalı değildir. Demek ki @eq:hsev-compatible gereğince $C^2$ sınıfından bir çözüm yoktur.

*Üçüncü form.* $e^z w \bar z$ katsayısı $\bar z$'ye yalnızca $\bar z$ çarpanı aracılığıyla bağlıdır, dolayısıyla $\bar\partial f = e^z w \, d\bar z \wedge d\bar z = 0$'dır. Bir çözüm $u = \frac12 e^z w \bar z^2$'dir: gerçekten $\bar\partial_1 u = e^z w \bar z$ ve $\bar\partial_2 u = 0$'dır.
:::

::: solution exr:hsev-cusp
*Birebir eşleme.* $(t^3, t^2)$ noktaları $M$'dedir. $(z, w) \in M$ olsun. $w = 0$ ise $z = 0$'dır ve bu noktayı yalnızca $t = 0$ verir. $w \ne 0$ ise $t$, $z / w$ olmak zorundadır. Bu seçim işe yarar: $t^2 = z^2 / w^2 = w$ ve $t^3 = t \cdot t^2 = z$'dir.

*Altmanifold.* $h = z^2 - w^3$ için türevlerin matrisi $(2z \;\; -3w^2)$'dir ve yalnızca orijinde 0'dır. Şimdi @prop:hsev-equations önermesini orijini içermeyen bir komşulukta kullanın.

*Grafik değildir.* Orijin yakınında $M$'nin, $g$ 0 yakınında holomorf olmak üzere, $w = g(z)$ olduğunu varsayın. O zaman bütün küçük $t$'ler için $g(t^3) = t^2$'dir. Demek ki $g \ne 0$ ve $g(0) = 0$'dır. $g$'nin 0 olmayan ilk teriminin derecesi $m \ge 1$ ise sol yanın $t = 0$'daki sıfırının mertebesi $3m$'dir. Sağ yanın sıfırının mertebesi 2'dir. Bu olanaksızdır. $M$, $z = g(w)$ ise $g(t^2) = t^3$'tür ve $2m = 3$ de olanaksızdır.
:::

::: solution exr:hsev-modulus-only
$a_1 \ne 0$ olan bir $a \in \Omega$ alın. Küçük gerçek $\theta$'lar için $a(\theta) = (e^{i\theta} a_1, a_2, \ldots, a_n)$ noktası $\Omega$ içindedir ve $f(a(\theta)) = f(a)$'dır. $\theta = 0$'daki türev $0 = i a_1 \partial_1 f(a)$'dır. Demek ki $\partial_1 f(a) = 0$'dır.

$\Omega$'nın $a_1 \ne 0$ olan noktaları $\Omega$ içinde yoğundur ve $\partial_1 f$ süreklidir. Demek ki $\Omega$ üzerinde $\partial_1 f = 0$'dır.
:::

::: solution exr:hsev-growth
@thm:hsev-taylor gereğince $\mathbb{C}^2$ üzerinde $f(z, w) = \sum c_{jk} z^j w^k$'dir. Yarıçapları $R$ ve $S$ olan polidisk üzerindeki Cauchy kestirimi şunu verir:
$$ \lvert c_{jk} \rvert \le C \, \frac{(1 + R)^\alpha}{R^j} \cdot \frac{(1 + S)^\beta}{S^k} \qquad \text{bütün şu değerler için: } R, S > 0 . $$
$j > \alpha$ ise $S = 1$ alın ve $R \to \infty$ alın: o zaman $c_{jk} = 0$'dır. $k > \beta$ ise $R = 1$ alın ve $S \to \infty$ alın. Demek ki yalnızca $j \le \alpha$ ve $k \le \beta$ olan terimler kalır.
:::

::: solution exr:hsev-ball-automorphisms
*Üniter dönüşümler.* $U$ üniter ise $\lvert Uz \rvert = \lvert z \rvert$'dir ve aynısı $U^{-1}$ için de geçerlidir. Demek ki $U$, $B_n$'yi $B_n$ üzerine gönderir ve $U$ ile $U^{-1}$ doğrusaldır, dolayısıyla holomorftur.

*Varlık.* $F$, $B_n$'nin bir otomorfizması olsun. $a = F^{-1}(0)$ ve $G = F \circ \varphi_a$ koyun. O zaman $G$, $G(0) = F(a) = 0$ olan bir otomorfizmadır. @cor:hsev-circular gereğince $G$, bir $U$ doğrusal dönüşümünün kısıtlamasıdır ve $U$ tersinirdir. $z \ne 0$ ve $0 < t < 1 / \lvert z \rvert$ olsun. O zaman $tz \in B_n$'dir, dolayısıyla $t \lvert Uz \rvert < 1$'dir. $t \to 1 / \lvert z \rvert$ alın: bu, $\lvert Uz \rvert \le \lvert z \rvert$ verir. Aynı argüman $G^{-1}$ için $\lvert U^{-1} z \rvert \le \lvert z \rvert$ verir. Demek ki bütün $z$'ler için $\lvert Uz \rvert = \lvert z \rvert$'dir ve @thm:cip-unitary-equivalent gereğince $U$ üniterdir. $\varphi_a \circ \varphi_a = \mathrm{id}$ olduğundan $F = U \circ \varphi_a$'dır.

*Teklik.* $F = U \circ \varphi_a$ ise $F(a) = U0 = 0$'dır. Demek ki $a = F^{-1}(0)$'dır ve o zaman $B_n$ üzerinde $U = F \circ \varphi_a$'dır.
:::

::: solution exr:hsev-torus-maximum
*Polidisk.* $m$, $\lvert f \rvert$'nin $\mathbb{T}(a, r)$ üzerindeki maksimumu olsun ve $z \in P(a, r)$ olsun. Her $k \ge 1$ için $f^k$ fonksiyonu @thm:hsev-cauchy teoreminin varsayımlarını sağlar. İntegralin büyüklüğü en çok şudur:
$$ \lvert f(z) \rvert^k \le C m^k , \qquad C = \prod_{j=1}^n \frac{r_j}{r_j - \lvert z_j - a_j \rvert} , $$
burada $C$, $k$'ye bağlı değildir. Demek ki $\lvert f(z) \rvert \le C^{1/k} m$'dir. $k \to \infty$ alın: $\lvert f(z) \rvert \le m$. Süreklilik gereğince bu, $\overline{P}(a, r)$ üzerinde geçerlidir.

*Yuvar.* $S \ne \partial B_n$ olduğundan $p \notin S$ olan bir $p \in \partial B_n$ vardır. $f(z) = 1 + \langle z, p \rangle$ olsun. $\overline{B_n}$ üzerinde $\lvert f(z) \rvert \le 2$ ve $f(p) = 2$'dir. $\lvert f(z) \rvert = 2$ ise $\langle z, p \rangle = 1$'dir. Demek ki $\lvert z - p \rvert^2 = \lvert z \rvert^2 + 1 - 2 \operatorname{Re} \langle z, p \rangle \le 0$ ve $z = p$'dir. Dolayısıyla $\lvert f \rvert$ maksimumunu yalnızca $p$'de alır, $S$ üzerinde almaz.
:::

::: solution exr:hsev-schwarz-ball
$z \ne 0$ ve $F(z) \ne 0$ olan bir $z \in B_n$ alın. $v = z / \lvert z \rvert$ ve $w = F(z) / \lvert F(z) \rvert$ koyun. $g(\tau) = \langle F(\tau v), w \rangle$ fonksiyonu $\Delta$ üzerinde holomorftur. $\lvert g(\tau) \rvert \le \lvert F(\tau v) \rvert < 1$ ve $g(0) = 0$'dır. @thm:conf-schwarz-lemma gereğince $\lvert g(\tau) \rvert \le \lvert \tau \rvert$'dur. $\tau = \lvert z \rvert$ için bu, $\lvert F(z) \rvert \le \lvert z \rvert$ der.

Türev için $v \in \mathbb{C}^n$ olsun. O zaman gerçek $t \to 0$ için $F(tv) = t F'(0) v + o(t)$'dir. Demek ki $\lvert F'(0) v \rvert = \lim_{t \to 0} \lvert F(tv) \rvert / \lvert t \rvert \le \lvert v \rvert$'dir.
:::

::: solution exr:hsev-hurwitz
*Madde 1.* $f \ne 0$ ve $f(a) = 0$ olduğunu varsayın. $B(a, \varepsilon) \subseteq \Omega$ olsun. @thm:hsev-identity gereğince $f$ bu yuvarın tamamında 0 değildir. Demek ki $\lvert v \rvert = 1$ olan öyle bir $v$ vektörü vardır ki $g(\tau) = f(a + \tau v)$, $\lvert \tau \rvert < \varepsilon$ diski üzerinde özdeş olarak 0 değildir. $g_k(\tau) = f_k(a + \tau v)$ fonksiyonlarının sıfırı yoktur ve bunlar $g$'ye yerel düzgün yakınsar. @thm:argp-hurwitz teoreminin 2 numaralı maddesi gereğince $g$'nin sıfırı yoktur. Ama $g(0) = 0$'dır.

*Madde 2.* $a = 0$ alabiliriz. $h(z, w) = f(z, w, 0, \ldots, 0)$ koyun. Bir $\varepsilon > 0$ için $h$ fonksiyonunun, iki yarıçapı da $\varepsilon$ olan kapalı bidiskin yakınında holomorf olduğunu ve orada orijin dışında sıfırı olmadığını varsayın. $g_k(z) = h(z, \varepsilon / k)$ fonksiyonlarının $\lvert z \rvert < \varepsilon$ diskinde sıfırı yoktur. $h$ kapalı bidisk üzerinde düzgün sürekli olduğundan bunlar $g(z) = h(z, 0)$'a düzgün yakınsar. Bu fonksiyon $z = 0$'da 0'dır, öteki noktalarda 0 değildir. Bu, @thm:argp-hurwitz ile çelişir. Demek ki $h$'nin, orijinin her komşuluğunda başka sıfırları vardır.
:::

::: solution exr:hsev-fold
$(z, w) \in \Delta^2$ için $(u, v) = (z, zw)$ olsun. $z \ne 0$ ise $0 < \lvert u \rvert < 1$ ve $\lvert v \rvert < \lvert u \rvert$'dur. Böyle her $(u, v)$, $(u, v/u) \in \Delta^2$'nin görüntüsüdür. $z = 0$ ise görüntü orijindir. Demek ki
$$ F(\Delta^2) = \{ (u, v) : \lvert v \rvert < \lvert u \rvert < 1 \} \cup \{ (0, 0) \} . $$
Bu küme orijini içerir ve $(0, \frac1k)$ noktalarının hiçbirini içermez. Demek ki açık değildir.

$\{ z \ne 0 \}$ kümesi üzerinde ters $(u, v) \mapsto (u, v/u)$'dur. $u \ne 0$ için holomorftur, dolayısıyla $F$ orada biholomorftur. $z = 0$ doğrusunun ve orijinin ölçüsü 0'dır. $J_F = \lvert z \rvert^2$ ile hacim şudur:
$$ \lambda(F(\Delta^2)) = \int_{\Delta^2} \lvert z \rvert^2 \, d\lambda = \Bigl( 2\pi \int_0^1 \rho^3 \, d\rho \Bigr) \cdot \pi = \frac{\pi^2}{2} . $$
İkinci bir yol: sabit $u$ için $v$ noktaları, alanı $\pi \lvert u \rvert^2$ olan bir diski doldurur ve $\lvert u \rvert < 1$ üzerinden integral yine $\frac{\pi^2}{2}$'dir.
:::

::: solution exr:hsev-lines
*Süreklidir.* Orijinin dışında $f$, sürekli fonksiyonların bir oranıdır ve payda 0 değildir. Orijinde $\lvert f(z, w) \rvert \le \lvert z \rvert$ eşitsizliğini kullanın.

*0'dan geçen doğrular.* $(a, b) \ne (0, 0)$ ve bütün $\tau \in \mathbb{C}$ için
$$ f(\tau a, \tau b) = \tau \, \frac{a \lvert b \rvert^2}{\lvert a \rvert^2 + \lvert b \rvert^2} . $$
Bu, $\tau$'ya göre doğrusaldır, dolayısıyla holomorftur.

*Holomorf değildir.* $z \ne 0$'ı sabitleyin. $f$, 0 yakınında holomorf ise ve $z$ küçükse $w \mapsto f(z, w) / z = \lvert w \rvert^2 / (\lvert z \rvert^2 + \lvert w \rvert^2)$, $w = 0$ yakınında holomorftur. Değerleri gerçektir, dolayısıyla @thm:argp-open-mapping gereğince sabittir. Ama yalnızca $w = 0$'da 0'dır.

*0'da gerçek anlamda türevlenebilir değildir.* $f(z, 0) = 0$ ve $f(0, w) = 0$'dır. Demek ki 0'daki bir gerçek türev, iki koordinat doğrusu üzerinde 0'dır ve doğrusallıkla 0'dır. Ama gerçek $t$ için $f(t, t) = \frac t2$'dir ve bu $o(t)$ değildir.
:::

::: solution exr:hsev-torus
*Madde 1, tek değişken.* $g$, $\lvert \zeta \rvert \le R$ diskini içeren bir açık küme üzerinde holomorf olsun ve bu disk üzerinde $\lvert g \rvert \le M$ olsun. $0 < r < R$ ve $\lvert z \rvert < r$ olsun; $q < 1$ de hem $\lvert z \rvert / r$'den hem $r / R$'den küçük olmasın. $z = ru$ yazın ve $\omega$, $\omega^N = 1$ olan $N$ sayıyı dolaşsın. O zaman
$$ T_N g(z) = \frac1N \sum_\omega \frac{g(r\omega)}{1 - u / \omega} = \sum_{l=0}^\infty u^l \, \frac1N \sum_\omega \omega^{-l} g(r\omega) . $$
$g = \zeta^m$ için içteki ortalama, $N$, $m - l$'yi bölüyorsa $r^m$'dir, bütün öteki $l$'ler için 0'dır. $s$, $m$'nin $N$'ye bölümünden kalan olsun. O zaman
$$ T_N(\zeta^m)(z) = r^m (u^s + u^{s+N} + \cdots) = \frac{r^m u^s}{1 - u^N} . $$
$m < N$ için $s = m$'dir ve $z^m = r^m u^m$'ye göre hata $r^m u^{m+N} / (1 - u^N)$'dir. Bunun büyüklüğü en çok $r^m q^N / (1 - q^N)$'dir. $m \ge N$ için hatanın büyüklüğü en çok $r^m \bigl( \frac{1}{1 - q^N} + 1 \bigr) \le \frac{2 r^m}{1 - q^N}$'dir.

$g = \sum_m c_m \zeta^m$ olsun. Cauchy kestirimi gereğince $\lvert c_m \rvert r^m \le M (r/R)^m \le M q^m$'dir. Demek ki seri çember üzerinde düzgün yakınsar ve
$$ \lvert T_N g(z) - g(z) \rvert \le \frac{M}{1 - q^N} \Bigl( q^N \sum_{m < N} q^m + 2 \sum_{m \ge N} q^m \Bigr) \le \frac{3 M q^N}{(1 - q)(1 - q^N)} . $$

*Madde 1, çok değişken.* $T_j$, $j$ numaralı değişkende, $r_j$ yarıçapı ve $z_j$ noktasıyla bu toplam olsun. O zaman $T_N f = T_1 T_2 \cdots T_n f$ ve
$$ T_N f - f = \sum_{j=1}^n T_1 \cdots T_{j-1} (T_j f - f) . $$
$j$ numaralı terimde ilk $j - 1$ koordinat kendi çemberleri üzerindedir, son $n - j$ koordinat ise $z_{j+1}, \ldots, z_n$'dir. $j$ numaralı koordinatın fonksiyonu olarak $f$, yarıçapı $R_j$ olan diskin yakınında holomorftur ve büyüklüğü en çok $M$'dir, çünkü bu noktalar $E_j$ içindedir. Demek ki $\lvert T_j f - f \rvert \le \frac{3 M q^N}{(1 - q)(1 - q^N)}$'dir.

Her $T_i$ bir sınırı en çok $\frac{1}{1 - q}$ ile çarpar, çünkü çember üzerinde $\lvert \zeta_i / (\zeta_i - z_i) \rvert \le \frac{1}{1 - q}$'dur. Demek ki $j$ numaralı terim en çok $\frac{3 M q^N}{(1 - q)^j (1 - q^N)}$'dir. $n$ terimi toplayın ve $(1 - q)^j \ge (1 - q)^n$ eşitsizliğini kullanın.

*Madde 2.* $z = 0$'da toplam, $f$'nin ızgara üzerindeki ortalamasıdır. $\zeta^\nu$'nün ortalaması, $N$ hem $\nu_1$'i hem $\nu_2$'yi bölüyorsa 1, bölmüyorsa 0'dır. Demek ki hata, $(j, k) \ne (0, 0)$ olan $c_{(jN, kN)}$ katsayılarının toplamıdır; burada $c_{(j,k)} = \binom{j+k}{j} / 3^{j+k+1}$'dir. Kısım 1.3'ün `Value` fonksiyonu şunları verir:

| $N$ | hata | $c_{(N,N)}$ | $c_{(N,0)} + c_{(0,N)}$ |
| --- | --- | --- | --- |
| 4 | $1.27 \cdot 10^{-2}$ | $3.56 \cdot 10^{-3}$ | $8.23 \cdot 10^{-3}$ |
| 8 | $2.03 \cdot 10^{-4}$ | $9.97 \cdot 10^{-5}$ | $1.02 \cdot 10^{-4}$ |
| 16 | $1.24 \cdot 10^{-7}$ | $1.08 \cdot 10^{-7}$ | $1.55 \cdot 10^{-8}$ |
| 32 | $1.78 \cdot 10^{-13}$ | $1.78 \cdot 10^{-13}$ | $3.60 \cdot 10^{-16}$ |

Küçük $N$ için arı kuvvetler de önemlidir. Büyük $N$ için hatayı $(zw)^N$'nin katsayısı belirler. Stirling formülü gereğince
$$ c_{(N,N)} = \binom{2N}{N} \frac{1}{3^{2N+1}} \approx \frac{1}{3 \sqrt{\pi N}} \Bigl( \frac49 \Bigr)^N . $$
Bu, madde 1'deki sınırdan daha hızlı azalır. Orada her $R_j$ 2'den küçük olmalıdır, dolayısıyla $q > \frac12$'dir.
:::

::: solution exr:hsev-cartan-fails
*Madde 1.* Tümevarımla $F^m(z, w) = (z, w + m z^2)$'dir. Demek ki, @thm:hsev-cartan ispatındaki gibi, 2. dereceden terim $m$ ile büyür. Ama $\mathbb{C}^2$'nin noktalarının bileşenleri için ortak bir $R$ sınırı yoktur. Dolayısıyla Cauchy kestirimi bir çelişki vermez.

*Madde 2.* $\Omega$, $\mathbb{C}^2$ ya da $\Delta \times \mathbb{C}$ olsun. İki durumda da $F$, $\Omega$'yı kendi üzerine gönderir ve holomorf tersi $(z, w) \mapsto (z, w - z^2)$'dir. $D$ sınırlı bir bölge olmak üzere $\Phi \colon \Omega \to D$'nin biholomorf olduğunu varsayın. $G = \Phi \circ F \circ \Phi^{-1}$ ve $p = \Phi(0)$ koyun. O zaman $G \colon D \to D$, $G(p) = p$ ile holomorftur ve $G'(p) = \Phi'(0) \, I \, \Phi'(0)^{-1} = I$'dır. @thm:hsev-cartan gereğince $G$ birim dönüşümdür, dolayısıyla $F$ de öyledir. Bu yanlıştır.
:::

::: solution exr:hsev-polydisc-automorphisms
$F$, $\Delta^n$'nin bir otomorfizması ve $b = F(0)$ olsun. @prop:hsev-automorphisms gereğince $G = \psi_b \circ F$, $G(0) = 0$ olan bir otomorfizmadır. @cor:hsev-circular gereğince $G$, $L(\Delta^n) = \Delta^n$ olan tersinir bir $L$ doğrusal dönüşümünün kısıtlamasıdır. @exr:hsev-ball-automorphisms içindeki gibi, bütün $z$'ler için $\lvert Lz \rvert_\infty = \lvert z \rvert_\infty$ olduğu çıkar.

$(l_{ij})$, $L$'nin matrisi olsun. Bir $i$ satırı için, bütün $j$'lerde $\lvert z_j \rvert = 1$ ve $l_{ij} z_j = \lvert l_{ij} \rvert$ olacak biçimde $z$ seçin. O zaman $\sum_j \lvert l_{ij} \rvert = \lvert (Lz)_i \rvert \le 1$'dir. Bir $j$ sütunu için $\max_i \lvert l_{ij} \rvert = \lvert L e_j \rvert_\infty = 1$'dir. Demek ki her $j$ sütununun, bir $i$ satırında mutlak değeri 1 olan bir elemanı vardır. Bu satırın bütün öteki elemanları 0'dır, çünkü satırın toplamı en çok 1'dir. Demek ki farklı sütunların satırları farklıdır. $n$ sütun ve $n$ satır vardır, dolayısıyla her $i$ satırının 0 olmayan tam olarak bir elemanı vardır. Bu eleman $\sigma(i)$ yerindeki $c_i$ olsun. O zaman $\lvert c_i \rvert = 1$'dir ve $\sigma$ bir permütasyondur.

Demek ki $G(z)_i = c_i z_{\sigma(i)}$'dir. $F = \psi_b \circ G$ olduğundan $F$'nin $i$ numaralı bileşeni, şu $g_i$ ile $g_i(z_{\sigma(i)})$'dir:
$$ g_i(t) = \frac{b_i - c_i t}{1 - \bar b_i c_i t} . $$
Bu, $\Delta$'nın bir dönmesi ve ardından $\Delta$'nın bir otomorfizmasıdır.
:::

::: solution exr:hsev-shears
*Madde 1.* $S_h(S_k(z, w)) = (z, w + k(z) + h(z))$'dir, dolayısıyla $S_h \circ S_k = S_{h+k}$'dir ve $S_{-h}$, $S_h$'nin tersidir. Ayrıca $S_h(0) = 0$'dır ve $h'(0) = 0$ olduğundan $S_h'(0) = I$'dır. $S_h$ birim dönüşümse $h = 0$'dır. $c_2 z^2 + \cdots + c_{N+1} z^{N+1}$ polinomları, böyle $h$'lerden bir $\mathbb{C}^N$ grubu oluşturur.

*Madde 2.* $S(z, w) = (z, w + z^2)$ ve $T(z, w) = (z + w^2, w)$ olsun. İkisi de $G$'dedir. O zaman $S(T(0, 1)) = S(1, 1) = (1, 2)$ ve $T(S(0, 1)) = T(0, 1) = (1, 1)$'dir.

*Madde 3.* $H = \frac{1}{k+1} (w p - z q)$ koyun. $k$. dereceden homojen bir $p$ polinomu için $z \partial_1 p + w \partial_2 p = k p$'dir: bu, her $z^i w^{k-i}$ terimi için geçerlidir. $\partial_2 q = -\partial_1 p$ ile şunu elde ederiz:
$$ (k+1) \, \partial_2 H = p + w \partial_2 p - z \partial_2 q = p + w \partial_2 p + z \partial_1 p = (k + 1) p . $$
Aynı biçimde $(k+1) \, \partial_1 H = w \partial_1 p - q - z \partial_1 q = -q - w \partial_2 q - z \partial_1 q = -(k+1) q$'dur.

*Madde 4.* Madde 3'teki $H$'yi alın ve onu, $\ell_l = \alpha_l z + \beta_l w$ olmak üzere, sonlu bir $H = \sum_l c_l \ell_l^{k+1}$ toplamı olarak yazın. Şunu koyun:
$$ F_l(z, w) = (z, w) + (k + 1) c_l \, \ell_l(z, w)^k \, (\beta_l, -\alpha_l) . $$
$\alpha_l \beta_l - \beta_l \alpha_l = 0$ olduğundan $\ell_l$'nin $F_l(z, w)$'deki ve $(z, w)$'deki değerleri aynıdır. Demek ki $-c_l$ ile aynı formül ters dönüşümü verir. $k \ge 2$ olduğundan $F_l \in G$'dir.

Eklenen terim $c_l \bigl( \partial_2 \ell_l^{k+1}, -\partial_1 \ell_l^{k+1} \bigr)$'dir. Bu terimlerin $l$ üzerinden toplamı $(\partial_2 H, -\partial_1 H) = (p, q)$'dur.

Geriye, bir bileşkenin $k$. dereceden terimleri topladığını görmek kalır. $A$ ve $B$, $k$. dereceden homojen olsun ve iki dönüşüm, $O(\lvert x \rvert^{k+1})$ farkıyla, $x + A(x)$ ve $x + B(x)$ olsun. Bileşkeleri, $O(\lvert x \rvert^{k+1})$ farkıyla, $x + B(x) + A(x + O(\lvert x \rvert^k))$'dir. @eq:hsev-iterates ispatındaki gibi $A(x + O(\lvert x \rvert^k)) = A(x) + O(\lvert x \rvert^{2k-1})$ ve $2k - 1 \ge k + 1$'dir. Demek ki bütün $F_l$'lerin bileşkesi aranan $F$ dönüşümüdür.

[@forstnerickutzschebauch2022] derleme makalesi, kaymaların böyle bileşkelerinin ne kadar ileri gittiğini anlatır.
:::

::: solution exr:hsev-lean
```lean
import Mathlib.Analysis.Complex.CauchyIntegral

open Metric Topology

theorem eq_zero_on_disc {g : ℂ → ℂ} {r : ℝ}
    (hg : DifferentiableOn ℂ g (ball 0 r)) (h0 : ∀ᶠ z in 𝓝 0, g z = 0) :
    ∀ z ∈ ball (0 : ℂ) r, g z = 0 := by
  intro z hz
  have hr : (0 : ℂ) ∈ ball (0 : ℂ) r := mem_ball_self (pos_of_mem_ball hz)
  exact (hg.analyticOnNhd isOpen_ball).eqOn_of_preconnected_of_eventuallyEq
    analyticOnNhd_const (convex_ball 0 r).isPreconnected hr h0 hz

theorem eq_zero_on_bidisc {f : ℂ × ℂ → ℂ} {r s : ℝ}
    (hf : DifferentiableOn ℂ f (ball 0 r ×ˢ ball 0 s))
    (h0 : ∀ᶠ p in 𝓝 ((0 : ℂ), (0 : ℂ)), f p = 0) :
    ∀ p ∈ ball (0 : ℂ) r ×ˢ ball (0 : ℂ) s, f p = 0 := by
  rintro ⟨z, w⟩ ⟨hz, hw⟩
  have hr : ball (0 : ℂ) r ∈ 𝓝 0 := ball_mem_nhds 0 (pos_of_mem_ball hz)
  have h1 : ∀ᶠ a in 𝓝 (0 : ℂ), f (a, w) = 0 := by
    filter_upwards [h0.curry_nhds, hr] with a ha har
    exact eq_zero_on_disc (g := fun b => f (a, b))
      (hf.comp (by fun_prop) fun b hb => ⟨har, hb⟩) ha w hw
  exact eq_zero_on_disc (g := fun a => f (a, w))
    (hf.comp (by fun_prop) fun a ha => ⟨ha, hw⟩) h1 z hz
```

Sabit $w$'li dilim için birinci teorem, dilimin $z = 0$ yakınında 0 olmasını ister. Bu, `h1` adımıdır. 0'a yakın $z$ için sabit $z$'li dilim $w = 0$ yakınında 0'dır, dolayısıyla birinci teorem onu bütün disk üzerinde, verilen $w$'de de, 0 yapar.
:::
