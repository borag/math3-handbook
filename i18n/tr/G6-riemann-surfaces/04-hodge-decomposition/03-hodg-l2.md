---
title: "Kare integrallenebilir formlar"
source: content/G6-riemann-surfaces/04-hodge-decomposition/03-hodg-l2.md
source_hash: "782b72e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, kompakt olan ya da olmayan bir Riemann yüzeyi olsun. $X$ üzerindeki kompakt destekli pürüzsüz $1$-formların karmaşık vektör uzayını $A^1_c(X)$ ile gösterin. Bu uzayda, @def:sdf-inner-product tanımındaki, birinci yuvada doğrusal olan $\langle \omega, \eta \rangle = \int_X \omega \wedge \star \bar\eta$ iç çarpımı ve $\| \omega \|$ normu vardır. Bir haritada, $\omega = P \, dx + Q \, dy$ ve $\eta = R \, dx + S \, dy$ için $\omega \wedge \star \bar\eta = (P \bar R + Q \bar S) \, dx \wedge dy$'dir (@eq:sdf-pointwise). Bu uzay tam değildir, dolayısıyla enerjileri infimuma yaklaşan bir form dizisinin bu uzayda limiti olmayabilir. Limitleri ekleriz.

## Tamlama

::: definition def:hodg-square-integrable (Kare integrallenebilir 1-formlar) {lean="none: Mathlib has no space of square integrable 1-forms on a surface"}
$L^2(X)$ uzayı, $A^1_c(X)$'in $\| \omega - \eta \|$ metriğine göre tamlamasıdır (@def:cmpl-completion). Elemanlarına $X$ üzerinde **kare integrallenebilir 1-formlar** (square integrable 1-forms) denir.
:::

Tamlama @thm:cmpl-completion-exists gereğince vardır ve biriciktir. Onun bir $\xi$ elemanı, $\omega_n \in A^1_c(X)$ formlarının bir limitidir. İki Cauchy dizisinin limiti, aralarındaki uzaklık $0$'a gittiğinde aynıdır. Vektör uzayı işlemleri ve iç çarpım limite geçer: $\xi = \lim \omega_n$ ve $\zeta = \lim \eta_n$ için şunları koyarız:

$$ \xi + \zeta = \lim (\omega_n + \eta_n) , \qquad c \, \xi = \lim c \, \omega_n , \qquad \langle \xi, \zeta \rangle = \lim \langle \omega_n, \eta_n \rangle . $$

Son limit vardır ve dizilere bağlı değildir, çünkü Cauchy-Schwarz eşitsizliği (@thm:cip-cauchy-schwarz) gereğince

$$ | \langle \omega_n, \eta_n \rangle - \langle \omega_m, \eta_m \rangle | \le \| \omega_n - \omega_m \| \, \| \eta_n \| + \| \omega_m \| \, \| \eta_n - \eta_m \| . $$ {#eq:hodg-pairing-limit}

Bir iç çarpımın kuralları limite geçer ve $\langle \xi, \xi \rangle = \lim \| \omega_n \|^2$ yalnızca $\xi = 0$ için $0$'dır. Demek ki $L^2(X)$, $\mathbb{C}$ üzerinde bir tam iç çarpım uzayıdır ve $A^1_c(X)$ onun içinde yoğundur. Özel olarak, bütün $\varphi \in A^1_c(X)$ için $\langle \xi, \varphi \rangle = 0$ olan bir $\xi$ elemanı $0$'dır. Yıldız normu korur, dolayısıyla $\star \star = -1$ ve $\langle \star \xi, \star \zeta \rangle = \langle \xi, \zeta \rangle$ ile $L^2(X)$'e genişler.

$L^2(X)$'in bir elemanı şimdilik yalnızca Cauchy dizilerinin bir sınıfıdır. Bir noktada değeri yoktur ve pürüzsüz bir formdan gelmeyebilir. Kare simit üzerinde $h_n(x)$, periyodu $1$ olan ve değerleri $[0, 1]$'de bulunan pürüzsüz fonksiyonlar olsun. Bunlar $(0, \frac{1}{2})$ üzerinde $1$'e, $(\frac{1}{2}, 1)$ üzerinde $0$'a yakınsasın ve $m > n$ için $h_n \ne h_m$ yalnızca toplam uzunluğu en çok $4/n$ olan aralıklarda geçerli olsun. O zaman $\| h_n \, dx - h_m \, dx \|^2 \le 4/n$ olur ve limit bir basamaktır, sürekli bir form değildir.

## Eleman olarak pürüzsüz formlar

Kompakt bir yüzey üzerinde her pürüzsüz form $L^2(X)$'in bir elemanıdır. Genel bir $X$ üzerinde normu sonlu olan formlar öyledir. $\omega$ pürüzsüz bir $1$-form olsun. $\omega \wedge \star \bar\omega$ $2$-formu bir haritada $(|P|^2 + |Q|^2) \, dx \wedge dy$'dir, dolayısıyla $\ge 0$'dır. Kompakt destekli bütün pürüzsüz $\chi \colon X \to [0, 1]$ fonksiyonları üzerinden

$$ \| \omega \|^2 = \sup_\chi \int_X \chi \; \omega \wedge \star \bar\omega \in [0, \infty] , $$ {#eq:hodg-norm}

koyun. $\omega \in A^1_c(X)$ için bu eski normdur.

::: lemma lem:hodg-embed (Normu sonlu olan pürüzsüz formlar) {lean="none: the statement uses the space of square integrable 1-forms on a surface, which Mathlib does not have"}
$\omega$, $X$ üzerinde $\| \omega \| < \infty$ olan pürüzsüz bir $1$-form olsun. Şu eşitliği sağlayan tek bir $\xi \in L^2(X)$ vardır:

$$ \langle \xi, \varphi \rangle = \int_X \omega \wedge \star \bar\varphi \qquad \text{şunların hepsi için: } \varphi \in A^1_c(X) . $$ {#eq:hodg-represents}

Bunun normu $\| \xi \| = \| \omega \|$'dır. $\omega \mapsto \xi$ dönüşümü doğrusaldır ve birebirdir.
:::

::: proof
Biriciklik, $A^1_c(X)$ yoğun olduğundan geçerlidir. Varlık için, birleşimi $X$ olan ve $K_n \subseteq \operatorname{int} K_{n+1}$ olan $K_1 \subseteq K_2 \subseteq \cdots$ kompakt kümelerini (@lem:pou-compact-exhaustion) ve $K_n$ üzerinde $\chi_n = 1$ olan, desteği $\operatorname{int} K_{n+1}$ içinde bulunan pürüzsüz $\chi_n \colon X \to [0, 1]$ fonksiyonlarını (@prop:pou-cutoff) alın. $I(\chi) = \int_X \chi \, \omega \wedge \star \bar\omega$ olsun. O zaman $\chi_n \le \chi_{n+1}$'dir, dolayısıyla $I(\chi_n)$ sayıları artar ve en çok $\| \omega \|^2$'dir. @eq:hodg-norm eşitliğindeki her $\chi$'nin desteği bir $K_n$ içindedir, dolayısıyla $I(\chi) \le I(\chi_n)$ ve $I(\chi_n) \to \| \omega \|^2$ olur.

$m > n \ge 2$ için $\chi_m - \chi_n$ fonksiyonu $K_n$ üzerinde ve $K_{m+1}$'in dışında $0$'dır. Demek ki her noktada $(\chi_m - \chi_n)^2 \le \chi_{m+1} - \chi_{n-1}$ ve

$$ \| \chi_m \omega - \chi_n \omega \|^2 \le I(\chi_{m+1}) - I(\chi_{n-1}) \to 0 . $$

Demek ki $(\chi_n \omega)$ bir Cauchy dizisidir. $\xi$ onun limiti olsun. $\varphi \in A^1_c(X)$ için, bütün büyük $n$'ler için $\varphi$'nin desteği üzerinde $\chi_n = 1$'dir, dolayısıyla $\langle \xi, \varphi \rangle = \lim \langle \chi_n \omega, \varphi \rangle = \int_X \omega \wedge \star \bar\varphi$ olur. $\chi_{n-1} \le \chi_n^2 \le \chi_n$ olduğundan $\| \chi_n \omega \|^2 = I(\chi_n^2)$ normu $\| \omega \|^2$'ye gider.

@eq:hodg-represents gereğince dönüşüm doğrusaldır. $\omega(p) \ne 0$ ise $p$'de bir $\psi$ tümsek fonksiyonu alın. O zaman $\langle \xi, \psi \omega \rangle = I(\psi) > 0$'dır, dolayısıyla $\xi \ne 0$'dır.
:::

$\xi$ elemanı için de $\omega$ yazarız. Daha genel olarak, $U \subseteq X$ açık ve $\omega$, $U$ üzerinde pürüzsüz bir form olsun. @eq:hodg-represents, desteği $U$ içinde olan bütün $\varphi \in A^1_c(X)$ için sağlanıyorsa $\xi \in L^2(X)$, *$U$ üzerinde $\omega$ formudur* ya da $\xi$, $U$ üzerinde pürüzsüzdür deriz. İspatın son adımı gereğince o zaman $\omega$ biriciktir. Demek ki $\xi$ bir açık örtünün her kümesi üzerinde pürüzsüz ise yerel formlar kesişimlerde uyuşur ve bir birimin ayrışımı, $\xi$'nin birleşim üzerinde pürüzsüz olduğunu gösterir.

## Ortogonal izdüşüm

Ana araç her tam iç çarpım uzayında geçerlidir (@fig:hodg-projection). Bir $K$ alt uzayı, $K$'deki her yakınsak dizinin limitini içeriyorsa kapalıdır ve $K^\perp$, bütün $k \in K$ için $\langle z, k \rangle = 0$ olan bütün $z$'lerin kümesidir.

::: theorem thm:hodg-projection (İzdüşüm teoremi)
$V$, $\mathbb{R}$ ya da $\mathbb{C}$ üzerinde bir tam iç çarpım uzayı ve $K$ kapalı bir alt uzay olsun.

1. Her $x \in V$ için, öyle tek bir $k \in K$ vardır ki bütün $k' \in K$'ler için $\| x - k \| \le \| x - k' \|$ olur.
2. Bu $k$, $K$'nin $x - k \in K^\perp$ olan biricik elemanıdır. Demek ki $V = K \oplus K^\perp$'tir.
:::

::: proof
1. $\delta = \inf_{k' \in K} \| x - k' \|$ olsun ve $\| x - k_n \| \to \delta$ olan $k_n \in K$ seçin. Bir iç çarpım uzayında soldaki iki kareyi açmak paralelkenar yasasını verir:
$$ \| u + v \|^2 + \| u - v \|^2 = 2 \| u \|^2 + 2 \| v \|^2 . $$ {#eq:hodg-parallelogram}
Bunu $u = x - k_n$ ve $v = x - k_m$'ye uygulayın. O zaman $\frac{1}{2} (k_n + k_m) \in K$ olmak üzere $u + v = 2 (x - \frac{1}{2}(k_n + k_m))$'dir, dolayısıyla $\| u + v \|^2 \ge 4 \delta^2$ ve
$$ \| k_n - k_m \|^2 \le 2 \| x - k_n \|^2 + 2 \| x - k_m \|^2 - 4 \delta^2 \to 0 . $$ {#eq:hodg-minimizing}
Demek ki $(k_n)$ bir Cauchy dizisidir. $V$ tam olduğundan bunun bir $k$ limiti vardır ve $K$ kapalı olduğundan $k \in K$'dir. Norm süreklidir, dolayısıyla $\| x - k \| = \delta$'dır. $k'$, $\delta$ uzaklığında ikinci bir nokta ise $k$ ve $k'$ için aynı kestirim $\| k - k' \|^2 \le 0$ verir.
2. $z = x - k$ ve $k' \ne 0$ olmak üzere $k' \in K$ olsun, ayrıca $c = \langle z, k' \rangle / \| k' \|^2$ olsun. O zaman
$$ \delta^2 \le \| z - c k' \|^2 = \| z \|^2 - \frac{| \langle z, k' \rangle |^2}{\| k' \|^2} = \delta^2 - \frac{| \langle z, k' \rangle |^2}{\| k' \|^2} , $$
dolayısıyla $\langle z, k' \rangle = 0$'dır. Böylece $z \in K^\perp$ olmak üzere $x = k + z$ olur. Bu türden $x = k_1 + z_1$ de sağlanıyorsa $k - k_1 = z_1 - z$, $K$'nin de $K^\perp$'in de içindedir. Demek ki kendisine ortogonaldir ve $0$'dır.
:::

::: lean thm:hodg-projection
:::

::: figure fig:hodg-projection {fig=g6-hodg-projection width=0.9}
İzdüşüm teoreminin ispatı. (a) $K$'nin $x$'e en yakın $k$ noktası dikmenin ayağıdır; $k'$, $K$'nin başka bir noktasıdır. (b) $K$'nin neredeyse en yakın olan iki $k_n$ ve $k_m$ noktası. Kenarları $x - k_n$ ve $x - k_m$ olan paralelkenarın köşegenleri, $b$, $k_n$ ile $k_m$'nin orta noktası olmak üzere $2(x - b)$ ve $k_n - k_m$'dir. $\| x - b \| \ge \delta$ olduğundan ikinci köşegen kısadır.
:::

Tamlık bir kez, $(k_n)$'nin limiti için kullanılır; Riemann'ın akıl yürütmesinde eksik olan adım budur.

## İki ortogonal alt uzay

Kompakt destekli pürüzsüz $f \colon X \to \mathbb{C}$ fonksiyonları için $C^\infty_c(X)$ yazın.

::: definition def:hodg-exact-closure (E ve E⋆ uzayları) {lean="none: the definition uses the space of square integrable 1-forms on a surface, which Mathlib does not have"}
$E \subseteq L^2(X)$ uzayı $\{ df : f \in C^\infty_c(X) \}$'in kapanışı, $E^\star$ ise $\{ \star df : f \in C^\infty_c(X) \}$'in kapanışıdır.
:::

İkisi de kapalı alt uzaylardır ve $\star E = E^\star$, $\star E^\star = E$'dir. Sonraki formüller, pürüzsüz bir formun bunlara ortogonal olmasının ne demek olduğunu söyler.

::: proposition prop:hodg-orthogonal (Ortogonallik) {lean="none: the statement uses closures of spaces of exact forms among the square integrable 1-forms on a surface, which Mathlib does not have"}
1. $E$ ve $E^\star$ ortogonaldir.
2. $\omega$, bir $U \subseteq X$ açık kümesi üzerinde pürüzsüz bir $1$-form ve $f \in C^\infty_c(U)$ olsun. O zaman
$$ \int_U \omega \wedge \star \overline{df} = - \int_U \bar f \, d \star \omega , \qquad \int_U \omega \wedge \star \overline{\star df} = - \int_U \bar f \, d\omega . $$ {#eq:hodg-by-parts}
3. $U$ üzerindeki pürüzsüz bir $\omega$ $1$-formu ancak ve ancak @eq:hodg-by-parts içindeki iki integral de bütün $f \in C^\infty_c(U)$ için $0$ ise harmoniktir.
:::

::: proof
*Madde 2.* Haritadaki formül gereğince $\omega \wedge \star \eta$ çarpımı $\omega$ ve $\eta$'ya göre simetriktir. Demek ki birinci integrand $d\bar f \wedge \star \omega = d(\bar f \star \omega) - \bar f \, d \star \omega$'dır. $\star \star = -1$ olduğundan ikincisi $- \omega \wedge d\bar f = d\bar f \wedge \omega = d(\bar f \omega) - \bar f \, d\omega$'dır. $\bar f \star \omega$ ve $\bar f \omega$ formlarının $U$ içinde kompakt destekleri vardır, dolayısıyla Stokes teoremi (@thm:stk-stokes) gereğince $d(\bar f \star \omega)$ ve $d(\bar f \omega)$'nın integralleri $0$'dır.

*Madde 1.* $g, f \in C^\infty_c(X)$ için, $\omega = dg$ ile ikinci formül $\langle dg, \star df \rangle = - \int_X \bar f \, d(dg) = 0$ verir. @eq:hodg-pairing-limit gereğince bu, kapanışlara geçer.

*Madde 3.* $\omega$ harmonik ise iki sağ taraf da $0$'dır. Tersine, $h(p) \ne 0$ olan bir $p$ noktasının yakınında $d\omega = h \, dx \wedge dy$ olsun. $p$'de desteği küçük olan bir $\psi$ tümsek fonksiyonu ve $f = \psi h$ için $\int \bar f \, d\omega = \int \psi |h|^2 \, dx \, dy > 0$ olur. Aynı akıl yürütme $d \star \omega$ için de geçerlidir.
:::

$E \oplus E^\star$ toplamı kapalıdır. Çünkü $e_n + e_n^\star$ yakınsıyorsa $\| e_n - e_m \|^2 + \| e_n^\star - e_m^\star \|^2 = \| (e_n + e_n^\star) - (e_m + e_m^\star) \|^2 \to 0$ olur, dolayısıyla iki parça da yakınsar. $\mathcal{H}(X) = (E \oplus E^\star)^\perp$ olsun. @thm:hodg-projection gereğince (@fig:hodg-three-spaces)

$$ L^2(X) = E \oplus E^\star \oplus \mathcal{H}(X) . $$ {#eq:hodg-three-spaces}

@prop:hodg-orthogonal gereğince normu sonlu olan pürüzsüz bir form ancak ve ancak harmonik ise $\mathcal{H}(X)$ içindedir: $\omega$ bütün $df$ ve $\star df$'lere ortogonal ise kapanışlara da ortogonaldir. Ama $\mathcal{H}(X)$'in bir elemanı soyut bir uzayda bir limittir ve henüz hiçbir şey onun bir form olduğunu söylemez.

::: figure fig:hodg-three-spaces {fig=g6-hodg-three-spaces width=0.62}
Üç ortogonal eksen olarak çizilmiş @eq:hodg-three-spaces ayrışması. Kare integrallenebilir bir $\omega$ formu, $e$, $e^\star$ ve $h$ izdüşümlerinin toplamıdır. Kapalı bir form, $E$ ile $\mathcal{H}(X)$'in düzlemindedir. Gerçekte $E$ ve $E^\star$'ın boyutu sonsuzdur ve kompakt bir yüzey üzerinde $\mathcal{H}(X)$'in boyutu $2g$'dir.
:::

::: check chk:hodg-l2
1. $dx$, $dz/z$, $dz/z^2$ ve $e^{-|z|^2} dz$ formlarından hangilerinin $\{ |z| > 1 \}$ üzerindeki normu sonludur?
2. Kare simit üzerinde $\omega = (1 + \cos 2 \pi x + \cos 2 \pi y) \, dx$'in $E$, $E^\star$ ve $\mathcal{H}(X)$ içindeki parçalarını bulun.
3. @thm:hodg-projection teoreminin ispatı $K$'nin bir alt uzay olduğunu nerede, kapalı olduğunu nerede kullanır?
:::
