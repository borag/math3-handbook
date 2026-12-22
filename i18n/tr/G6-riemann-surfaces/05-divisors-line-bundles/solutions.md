---
title: "Çözümler"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/solutions.md
source_hash: "abb28910"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:divl-examples
1. @eq:divl-rational-divisor gereğince $2 [0] - [1] - \infty$. $(z - i)^2/z$ fonksiyonunun böleni $2 [i] - [0] - \infty$'dur.
2. $\operatorname{div}(1/x) = 2 \infty - P_+ - P_-$'dir ve $x^2/y$'nin $\infty$'daki mertebesi $-4 + 5 = 1$ olduğundan $\operatorname{div}(x^2/y) = 2 P_+ + 2 P_- - Q_0 - \dots - Q_4 + \infty$'dur.
3. $\operatorname{div} x + \operatorname{div}(dx/y) = P_+ + P_- - 2 \infty + 2 \infty = P_+ + P_-$.
:::

::: answer chk:divl-divisors
1. $\deg D = 2 - 3 + 1 = 0$'dır ve $f = (z - 1)^2/z^3$'ün $\infty$'daki mertebesi $3 - 2 = 1$'dir.
2. @prop:divl-torus-classes gereğince bu, ancak ve ancak $\mathbb{C}/\Lambda$ içinde $4a = 0$ ise geçerlidir. Çözümler $0 \leq m, n \leq 3$ olmak üzere $a = \frac{1}{4} (m \omega_1 + n \omega_2)$'dir, dolayısıyla $16$ tanedir.
3. $x - 1$'in $Q_0$'da çift katlı bir sıfırı ve $\infty$'da $x$'in kutbu olduğundan $\operatorname{div}(x - 1) = 2 Q_0 - 2 \infty$'dur. $Q_0 \sim \infty$ olsaydı $X$, $\mathbb{P}^1$'e biholomorf olurdu, ama cinsi $2$'dir.
:::

::: answer chk:divl-spaces
1. $L(2 [0])$ için $1, 1/z, 1/z^2$. $L(\infty - [1])$'deki bir fonksiyon, $1$'de bir sıfırı olan, derecesi en çok $1$ olan bir polinomdur, dolayısıyla $z - 1$ bir tabandır.
2. $1/(\wp - \wp(a))$. @eq:divl-wp gereğince böleni $2 [0] - [a] - [-a]$'dır, dolayısıyla uzayın içindedir. $[a] + [-a] - 2 [0]$ böleni esastır, dolayısıyla boyut $1$'dir.
3. $L(2 \infty)$'daki fonksiyonlar $\alpha + \beta x$'lerdir. $P_+$'daki değer $\alpha$'dır, dolayısıyla $L(2 \infty - P_+)$'nın tabanı $x$'tir. $x$, $P_-$'de de sıfır olduğundan $L(2 \infty - P_+ - P_-)$ aynı uzaydır. İki boyut da $1$'dir.
:::

::: answer chk:divl-bundles
1. $U_0$ üzerinde $f_0 = z - 1$ ve $U_1$ üzerinde $f_1 = 1$'dir, dolayısıyla $g_{10} = 1/(z - 1)$'dir. $f = 1/(z - 1)$ fonksiyonu için $\operatorname{div} f + [1] = \infty$'dur.
2. $\mathbb{C}/\Lambda$'nın $z$ haritaları sabitler kadar farklıdır, dolayısıyla bütün $dz_j/dz_i$'ler $1$'dir. Ayrıca $dz$ sıfırı ve kutbu olmayan bir kesittir, dolayısıyla $K = 0$'dır.
3. Koordinatların oranı olan meromorf bir $f$ fonksiyonuyla $t = f s$'dir. Demek ki $\operatorname{div} t - \operatorname{div} s = \operatorname{div} f$'dir.
:::

::: answer chk:divl-degree
1. @eq:divl-isomorphic içindeki $\lambda_1 = 1/5$ sabiti onu $z^3$'e çevirir ve bu, $n = -3$ ile @eq:divl-on eşitliğidir. Derece $-3$'tür.
2. $s$'nin böleni efektiftir ve derecesi $0$'dır, dolayısıyla $0$'dır. @thm:divl-bundle-divisor teoreminin 2. maddesi gereğince $L \cong O(0)$'dır, yani aşikâr demettir.
3. $z$ haritalarının geçiş fonksiyonları $1$'dir, dolayısıyla bütün haritalarda $h = 1$, @eq:divl-metric eşitliğini sağlar ve $|dz|^2 = 1$'dir. Eğrilik, $0$ derecesiyle uyumlu olarak, $\bar{\partial} \partial \log 1 = 0$'dır.
:::

::: answer chk:divl-linear-systems
1. $L(2 \infty)$, $a + b z + c z^2$'lerden oluşur, dolayısıyla $|2 \infty|$, koordinatları $(a : b : c)$ olan bir projektif düzlemdir. Elemanları $\mathbb{P}^1$'in nokta çiftleridir. $z$ polinomu $\operatorname{div} z + 2 \infty = [0] + \infty$'u verir.
2. Derecesi $0$ olan efektif bir bölen $0$'dır ve $0 \sim [p] - [q]$, @prop:divl-torus-classes gereğince $p = q$ demek olurdu.
3. Doğrunun böleni $3 [a]$'dır, dolayısıyla $3a = 0$'dır. $0 \leq m, n \leq 2$ olmak üzere $a = \frac{1}{3} (m \omega_1 + n \omega_2)$ biçiminde $9$ tane böyle nokta vardır ve $a = 0$ onlardan biridir. Tersine, $3a = 0$ ise $3 [a] \sim 3 [0]$'dır, dolayısıyla bir doğrunun böleni $3 [a]$'dır.
:::

## Alıştırmalar

::: solution exr:divl-rational
1. $f = (z - 1)(z + 1)/z$'dir, dolayısıyla $\operatorname{div} f = [1] + [-1] - [0] - \infty$'dur ve derecesi $0$'dır.
2. $df = (1 + z^{-2}) \, dz = \frac{z^2 + 1}{z^2} \, dz$'dir. $\pm i$'de basit sıfırları ve $0$'da çift katlı bir kutbu vardır. $\infty$'da $f$ fonksiyonunun basit bir kutbu vardır, dolayısıyla @eq:sdf-order-df gereğince $df$'nin çift katlı bir kutbu vardır. Demek ki $\operatorname{div}(df) = [i] + [-i] - 2 [0] - 2 \infty$'dur ve derecesi $-2$'dir.
:::

::: solution exr:divl-equivalence
1. Esas bölenler, @eq:divl-div-product ve $\operatorname{div} 1 = 0$ gereğince $\operatorname{Div}(X)$'in bir alt grubunu oluşturur. $\sim$ bağıntısı bu alt gruba göre kongrüanstır. Ayrıntılı olarak, $D - D = \operatorname{div} 1$'dir. $D - E = \operatorname{div} f$ ise $E - D = \operatorname{div}(1/f)$'dir. Ayrıca $E - F = \operatorname{div} g$ ise $D - F = \operatorname{div}(fg)$'dir. $D - D' = \operatorname{div} f$ ve $E - E' = \operatorname{div} g$ ise $(D + E) - (D' + E') = \operatorname{div}(fg)$'dir.
2. Bütün katsayılar en az $0$'dır ve toplamları $0$'dır, dolayısıyla her biri $0$'dır.
:::

::: solution exr:divl-sphere-space
1. $1, z, z^2$ ve $l(D) = 3 = 2 + 1$.
2. $0$'da ve $1$'de en çok basit kutupları olan ve $\infty$'da kutbu olmayan bir fonksiyon, basit kesirlere ayırma ile $a + b/z + c/(z - 1)$'dir. Taban $1, 1/z, 1/(z - 1)$'dir ve $l(D) = 3 = 2 + 1$'dir.
3. Bunlar, derecesi en çok $3$ olan ve $(z - 1)^2$'ye bölünebilen polinomlardır. Taban $(z - 1)^2, z (z - 1)^2$'dir ve $l(D) = 2 = 1 + 1$'dir.
:::

::: solution exr:divl-base-points
$\infty$ noktası ancak ve ancak $l((n - 1) \infty) = l(n \infty)$ ise $|n \infty|$'un bir taban noktasıdır. $n = 0$ için $l(- \infty) = 0$ ve $l(0) = 1$'dir, dolayısıyla taban noktası değildir. @eq:divl-genus-two-dimensions gereğince $n = 0, \dots, 6$ için değerler $1, 1, 2, 2, 3, 4, 5$'tir. Değer $n = 1$ ve $n = 3$ için aynı kalır. Demek ki $\infty$, $n = 1$ ve $n = 3$ için bir taban noktasıdır ve $n = 0, 2, 4, 5, 6$ için değildir. $1 \in L(n \infty)$ sabiti, hiçbir $p \neq \infty$ noktasını içermeyen $n \infty \in |n \infty|$ bölenini verir. Demek ki böyle hiçbir $p$ bir taban noktası değildir.
:::

::: solution exr:divl-sphere-bundle
1. $U_0$ üzerinde $z (z - 1)$ fonksiyonunun $0$'da ve $1$'de basit sıfırları vardır ve başka sıfırı yoktur. $U_1$ üzerinde $1 - w = (z - 1)/z$ fonksiyonu holomorftur, $w = 1$'de, yani $z = 1$'de basit bir sıfırı vardır ve başka sıfırı yoktur. Demek ki ikisi de $[0] + [1]$'in yerel denklemleridir. Geçiş fonksiyonu $g_{10} = f_1/f_0 = \frac{z - 1}{z} \cdot \frac{1}{z (z - 1)} = z^{-2}$'dir ve bu, $n = 2$ ile @eq:divl-on eşitliğidir.
2. Burada $s_1 = w^2 s_0(1/w)$'dir. $s_0 = z^2 + 1$ için bu, $\infty$'daki değeri $1$ olan $1 + w^2$'dir, dolayısıyla bölen $[i] + [-i]$'dir. $s_0 = z$ için $w$'dir, dolayısıyla bölen $[0] + \infty$'dur. $s_0 = 1$ için $w^2$'dir, dolayısıyla bölen $2 \infty$'dur. Hepsinin derecesi $2$'dir.
:::

::: solution exr:divl-torsion
1. $(y - i)(y + i) = y^2 + 1 = x^5$'tir. $P_+$'da $y + i$ çarpanının değeri $2i$'dir ve $x$ bir haritadır, dolayısıyla $y - i$'nin mertebesi $5$'tir. $y - i$'nin bir sıfırında $x = 0$ ve $y = i$'dir, dolayısıyla başka sıfır yoktur. $\infty$'daki kutup $y$'ninkidir ve mertebesi $5$'tir.
2. Madde 1 gereğince sınıfın beş katı $0$'dır. Demek ki mertebesi $1$ ya da $5$'tir. $1$ olsaydı $P_+ \sim \infty$ ve $X$, $\mathbb{P}^1$'e biholomorf olurdu. Ama $X$'in cinsi $2$'dir.
3. $x - 1$'in $Q_0$'da çift katlı bir sıfırı vardır, dolayısıyla $\operatorname{div}(x - 1) = 2 Q_0 - 2 \infty$'dur. $2y \, dy = 5x^4 \, dx$'ten: $y \neq 0$ olduğu yerde $x$ bir haritadır ve $dy = \frac{5 x^4}{2y} \, dx$'in $P_+$ ve $P_-$'de $4$ mertebeli sıfırları vardır. $Q_k$'da $y$ fonksiyonu bir haritadır, dolayısıyla $dy$'nin mertebesi $0$'dır. $\infty$'da mertebe $-5 - 1 = -6$'dır. Demek ki $\operatorname{div}(dy) = 4 P_+ + 4 P_- - 6 \infty$'dur ve derecesi $2 = 2g - 2$'dir.
:::

::: solution exr:divl-degree-zero
1. $f \in L(D)$, $0$ değilse $\operatorname{div} f + D$ efektiftir ve derecesi $0$'dır, dolayısıyla @exr:divl-equivalence gereğince $0$'dır ve $D = \operatorname{div}(1/f)$ esastır. Demek ki $D$ esas değilse $l(D) = 0$'dır. $D$ esas ise $D \sim 0$ ve $l(D) = l(0) = 1$'dir.
2. $K$'nin derecesi $2g - 2 = 0$'dır. @prop:divl-canonical-bundle gereğince $\dim \Omega(X) = l(K)$'dir. Madde 1 gereğince bu, $K$ esas ise $1$, aksi hâlde $0$'dır. $\omega \in \Omega(X)$, $0$ değilse $\operatorname{div} \omega$ efektiftir ve derecesi $0$'dır, dolayısıyla $0$'dır ve $\omega$'nın sıfırı yoktur.
:::

::: solution exr:divl-tensor
1. Aynı $U_i$ kümeleri üzerinde $D$'nin $f_i$ ve $E$'nin $e_i$ yerel denklemleri olan bir örtü alın. O zaman $f_i e_i$, $D + E$'nin bir yerel denklemidir. $O(D + E)$'nin geçiş fonksiyonu $f_i e_i/(f_j e_j)$, yani $f_i/f_j$ ile $e_i/e_j$'nin çarpımıdır ve bu, $O(D) \otimes O(E)$'nin geçiş fonksiyonudur.
2. $f f_i$ ve $g e_i$ kesitlerinin çarpımı $f g \, f_i e_i$'dir. Demek ki dönüşüm $(f, g) \mapsto fg$'dir. $\mathbb{P}^1$ üzerinde $D = - \infty$ ve $E = \infty$ için $L(D) = 0$'dır, dolayısıyla bütün çarpımlar $0$'dır, ama $L(D + E) = L(0) = \mathbb{C}$'dir.
:::

::: solution exr:divl-torus-functions
1. @thm:divl-dimension-bound teoreminin 3. maddesi gereğince $l(n [0])$, $l((n - 1) [0])$'a eşittir ya da ondan bir fazladır ve ancak ve ancak $[0]$'da $n$ mertebeli bir kutbu olan ve başka kutbu olmayan bir fonksiyon varsa bir fazladır. $l(0) = 1$'dir. $n = 1$ için böyle bir fonksiyon yoktur (@cor:ell-no-order-one). $n = 2, 3, 4$ için $\wp$, $\wp'$ ve $\wp^2$ fonksiyonları örneklerdir. Demek ki $n = 0, \dots, 4$ için değerler $1, 1, 2, 3, 4$'tür.
2. $\wp'^2 = 4 \wp^3 - g_2 \wp - g_3$'ün türevini alın ve $2 \wp'$'ye bölün. Bu, $\wp'' = 6 \wp^2 - \frac{g_2}{2}$ verir. Demek ki $\wp^2 = \frac{1}{6} \wp'' + \frac{g_2}{12}$'dir.
3. Şunu alın:
$$ f(z) = \det \begin{pmatrix} 1 & \wp(z) & \wp'(z) \\ 1 & \wp(a) & \wp'(a) \\ 1 & \wp(b) & \wp'(b) \end{pmatrix} . $$
Bu, $L(3 [0])$ içindedir ve iki satırın eşit olduğu $a$ ve $b$'de sıfır olur. $\wp'$'nün katsayısı $\wp(b) - \wp(a)$'dır ve $b \neq \pm a$ olduğundan $0$ değildir. Demek ki $f$'nin $3$ mertebeli bir kutbu vardır ve @prop:divl-torus-classes gereğince $a + b + c = 0$ ile $\operatorname{div} f = [a] + [b] + [c] - 3 [0]$'dır. $c$, $a$ ya da $b$ ise o sıfır çift katlıdır.
:::

::: solution exr:divl-degree-two
1. Derecesi $2$ olan efektif bir bölen $[p] + [q]$'dur. @prop:divl-torus-classes gereğince bu, ancak ve ancak $p + q = S(D)$ ise $D$'ye denktir.
2. @prop:divl-torus-spaces gereğince $l(D) = 2$'dir ve $D - p$'nin derecesi $1$ olduğundan her $p$ için $l(D - p) = 1$'dir. Demek ki @eq:divl-base-point-free gereğince $|D|$ taban noktasızdır. $f_0, f_1$, $L(D)$'nin bir tabanı olsun. $E_0 = \operatorname{div} f_0 + D$ ve $E_1 = \operatorname{div} f_1 + D$ bölenlerinin ortak noktası yoktur, çünkü ortak bir nokta bir taban noktası olurdu: bir $a_0 f_0 + a_1 f_1$ bileşimi bütün $a_0, a_1$ için $L(D - p)$ içinde olurdu. $f_0/f_1$ fonksiyonunun böleni $E_0 - E_1$'dir, dolayısıyla iki sıfırı vardır. Derecesi $2$'dir ve bu fonksiyon $\varphi_D$'dir.
3. @thm:divl-linear-system-map gereğince $\mathbb{P}^1$'in bir noktasının üzerindeki lif, $|D|$ içinde bir $[p] + [q]$ bölenidir. $p$ noktası ancak ve ancak $q = p$, yani $2p = S(D)$ ise bir dallanma noktasıdır. Bu denklemin $\mathbb{C}/\Lambda$ içinde, yarım periyotlar kadar farklı olan dört çözümü vardır.
:::

::: solution exr:divl-dimension-equality
Bir $p$ noktası seçin ve $E = D - (d - 1) p$ olsun; bu, derecesi $1$ olan bir bölendir. @thm:divl-dimension-bound teoreminin 3. maddesi gereğince her adım boyutu en çok $1$ düşürür, dolayısıyla $l(E) \geq d + 1 - (d - 1) = 2$'dir. $f_0, f_1 \in L(E)$ doğrusal bağımsız olsun. $\operatorname{div} f_j + E$ bölenleri efektiftir ve dereceleri $1$'dir, dolayısıyla $q_0$ ve $q_1$ noktalarıdır. $f_0$ ve $f_1$ orantılı olmadığından bu noktalar farklıdır (@thm:divl-principal-degree). $f_0/f_1$ fonksiyonunun böleni $q_0 - q_1$'dir. Demek ki tam olarak bir kutbu vardır, bunun mertebesi $1$'dir ve @cor:brc-simple-pole gereğince $X$, $\mathbb{P}^1$'e biholomorftur.
:::

::: solution exr:divl-trivial-bundle
1. Aşikâr demetten $L$'ye bir izomorfizma, $1$ kesitini sıfırı olmayan holomorf bir kesite taşır. Tersine, $s$, koordinatları $s_i$ olan böyle bir kesit olsun. O zaman $g_{ij} = s_i s_j^{-1}$'dir ve bu, $\lambda_i = s_i$ ve aşikâr $1$ geçiş fonksiyonlarıyla @eq:divl-isomorphic eşitliğidir. Demek ki $L$ aşikârdır.
2. $L$ aşikâr ise $L^{-1}$ de aşikârdır ve ikisinin de $1$ kesiti vardır. Tersine, $s$ ve $t$, $L$ ve $L^{-1}$'in sıfırdan farklı holomorf kesitleri olsun. O zaman $s_i t_i = (g_{ij} s_j)(g_{ij}^{-1} t_j) = s_j t_j$'dir, dolayısıyla bu çarpımlar $X$ üzerinde tek bir holomorf fonksiyon oluşturur. @thm:rsurf-compact-constant gereğince bu fonksiyon sabittir. $s$ ve $t$'nin sonlu sayıda sıfırı olduğundan $0$ değildir. Demek ki $s$'nin sıfırı yoktur ve madde 1 uygulanır.
3. $L$'den kendisine bir izomorfizma, sıfırı olmayan holomorf $\lambda_i$ fonksiyonlarıyla ve $g_{ij} = \lambda_i g_{ij} \lambda_j^{-1}$ ile verilir. Demek ki kesişimlerde $\lambda_i = \lambda_j$'dir. Bunlar $X$ üzerinde tek bir holomorf fonksiyon oluşturur ve bu fonksiyon sabittir.
:::

::: solution exr:divl-canonical-metric
1. $dw = - dz/z^2$'den $|dw|^2 = |z|^{-4} (1 + |z|^2)^2 = (1 + |z|^{-2})^2 = (1 + |w|^2)^2$ elde ederiz. Bu, $w = 0$'da pürüzsüz ve pozitiftir.
2. $dz$ çatısında metrik $h = (1 + |z|^2)^2$'dir, dolayısıyla @prop:divl-fubini-study önermesinin $h_0$'ı ile $\log h = -2 \log h_0$'dır. Eğrilik $h_0$'ınkinin $-2$ katıdır, dolayısıyla integral $-2 = 2 \cdot 0 - 2$'dir.
3. $\alpha = \partial \log h_0 = - \bar{z} \, dz/(1 + |z|^2)$ formu disk üzerinde pürüzsüzdür ve $d \alpha = \Theta$'dır. $|z| = R$ üzerinde $\bar{z} \, dz = R^2 \, dz/z$'dir. Demek ki
$$ \int_{|z| < R} \Theta = \oint_{|z| = R} \alpha = - \frac{R^2}{1 + R^2} \, 2 \pi i , \qquad \frac{i}{2 \pi} \int_{|z| < R} \Theta = \frac{R^2}{1 + R^2} . $$
:::

::: solution exr:divl-quartic
1. Fonksiyonların $[0]$'da $0, 2, 3, 4$ mertebeli kutupları vardır ve başka kutupları yoktur. Demek ki $L(4 [0])$ içindedirler ve doğrusal bağımsızdırlar; @prop:divl-torus-spaces gereğince $l(4 [0]) = 4$'tür.
2. $0$ yakınında $\wp^2$'ye bölün. Dönüşüm $(1/\wp^2 : 1/\wp : \wp'/\wp^2 : 1)$'dir, dolayısıyla $\varphi(0) = (0 : 0 : 0 : 1)$'dir. $\wp'/\wp^2 = -2z + \cdots$ koordinatının $0$'daki türevi sıfırdan farklıdır. $[0]$'ın dışında birinci koordinat $1$'dir, dolayısıyla $\varphi(0)$ değeri yalnızca $0$'da alınır. Orada $\wp$ ve $\wp'$ koordinatları @prop:ell-torus-curve gereğince noktaları ayırır ve @prop:divl-torus-cubic önermesinin ispatındaki gibi $\wp'$, $\wp''$'den biri $0$ değildir. Demek ki $\varphi$ bir gömmedir.
3. Görüntü, @thm:ell-differential-equation gereğince iki denklemi de sağlar. Tersine, $(X_0 : X_1 : X_2 : X_3)$ bunları sağlasın. $X_0 = 0$ ise $X_1 = 0$'dır, o zaman $X_2 = 0$'dır ve nokta $\varphi(0)$'dır. $X_0 = 1$ ise $X_3 = X_1^2$ ve $X_2^2 = 4 X_1^3 - g_2 X_1 - g_3$'tür. @prop:ell-torus-curve gereğince $\wp(z) = X_1$ ve $\wp'(z) = X_2$ olan bir $z \notin \Lambda$ vardır.
:::

::: solution exr:divl-dedekind-weber
İki olgu kullanırız. $v(a) < v(b)$ ise $v(a + b) = v(a)$'dır, çünkü aksi hâlde $v(a) \geq \min(v(a + b), v(-b)) > v(a)$ olurdu. Ayrıca @prop:divl-hyperelliptic-basis gereğince $\mathbb{C}[x, y]$, $M$'nin $\infty$'un dışında kutbu olmayan fonksiyonlarının halkasıdır. Her $f \in M$, böyle fonksiyonların $q_2 \neq 0$ olan bir $q_1/q_2$ oranıdır, çünkü $x$'in, $f$'nin sonlu kutuplarında yüksek mertebeli sıfırları olan bir $q_2$ polinomu bu kutupları giderir.

1. $2 v(y) = v(h(x)) \geq 0$'dan $v(y) \geq 0$ elde ederiz. Demek ki $\mathbb{C}[x, y]$'nin sıfırdan farklı elemanları üzerinde $v \geq 0$'dır. Bütün $a \in \mathbb{C}$ için $v(x - a) = 0$ olduğunu varsayalım. O zaman $x$'in sıfırdan farklı polinomları üzerinde, dolayısıyla $\mathbb{C}(x)$ üzerinde $v = 0$'dır ve $v(y) = 0$'dır. Her $f \in M$, $a, b \in \mathbb{C}(x)$ olmak üzere $a + b y$'dir, dolayısıyla bütün $f \neq 0$ için $v(f) \geq 0$'dır. $1/f$ ile $v(f) \leq 0$ da olur. Bu, $v$'nin örten olmasıyla çelişir. Demek ki $v(x - a) > 0$ olan bir $a$ vardır. $b^2 = h(a)$ olsun. O zaman $(y - b)(y + b) = h(x) - h(a)$, $x - a$'nın bir katıdır, dolayısıyla $v(y - b) > 0$ ya da $v(y + b) > 0$'dır. $b$'nin işaretini $v(y - b) > 0$ olacak biçimde seçin ve $P = (a, b)$ olsun. Her $q \in \mathbb{C}[x, y]$, $q', q'' \in \mathbb{C}[x, y]$ olmak üzere $q(P) + (x - a) q' + (y - b) q''$'dür. Demek ki $q(P) \neq 0$ ise $v(q) = 0$'dır ve $q(P) = 0$ ise $q \in I$'dır.
2. Yukarıdaki gibi $f = q_1/q_2$ olsun. $\operatorname{ord}_P f = 0$ olduğundan $q_1$ ve $q_2$'nin $P$'deki mertebesi aynı $m \geq 0$ sayısıdır. $r = (y + b)/(x - a)$ olsun. $b \neq 0$ ise $r$'nin $P$'deki mertebesi $-1$'dir ve $y + b$'nin sıfır olduğu, $x - a$'nın ise basit bir sıfırının bulunduğu $(a, -b)$'de kutbu yoktur. $b = 0$ ise $r$'nin $P$'deki mertebesi $1 - 2 = -1$'dir. İki durumda da $r$'nin $\infty$'un dışında başka kutbu yoktur. Demek ki $q_1 r^m$ ve $q_2 r^m$, $\mathbb{C}[x, y]$ içindedir, $P$'de sıfırları yoktur ve oranları $f$'dir. Madde 1 gereğince $v(f) = 0$'dır. Şimdi $b \neq 0$ ise $t = x - a$ ve $b = 0$ ise $t = y$ olsun. O zaman $\operatorname{ord}_P t = 1$ ve $v(t) > 0$'dır. $k = \operatorname{ord}_P f$ olan $f \in M$ için $f t^{-k}$ fonksiyonunun $P$'deki mertebesi $0$'dır, dolayısıyla $v(f) = k \, v(t)$'dir. $v$ örten olduğundan $v(t) = 1$ ve $v = \operatorname{ord}_P$'dir.
3. $v(x) = -m < 0$ olsun. Birinci olgu gereğince $v(h(x)) = -(2g + 1) m$'dir ve bu, $2 v(y)$'dir. Demek ki bir $e \geq 1$ tam sayısıyla $m = 2e$ ve $v(x^i y^j) = - e (2i + (2g + 1) j) = e \operatorname{ord}_\infty(x^i y^j)$'dir. $j \leq 1$ için bu sayılar farklı $(i, j)$'ler için farklıdır. Demek ki birinci olgu gereğince sıfırdan farklı her $q \in \mathbb{C}[x, y]$ için ve sonra her $f \in M$ için $v(q) = e \operatorname{ord}_\infty q$'dur. $v$ örten olduğundan $e = 1$'dir. Farklı noktalar farklı değerlemeler verir: $\operatorname{ord}_\infty$, $x$ üzerinde negatiftir ve $P = (a, b)$, $x - a$ ve $y - b$'nin ikisinin de mertebesinin pozitif olduğu biricik noktadır.
:::

::: solution exr:divl-brill-noether
1. $f \omega_i$ diferansiyelinin en çok basit kutupları vardır ve bunlar yalnızca $p_k$ noktalarındadır. Orada $f \omega_i = (c_k/z_k + \cdots)(w_i(p_k) + \cdots) \, dz_k$'dır, dolayısıyla rezidüsü $c_k B_{ik}$'dir. @thm:sdf-residue-theorem gereğince rezidülerin toplamı $0$'dır.
2. $L(D) \to \mathbb{C}^d$, $f \mapsto (c_1, \dots, c_d)$ dönüşümü doğrusaldır. Çekirdeği holomorf fonksiyonlardan, yani sabitlerden oluşur ve boyutu $1$'dir. Madde 1 gereğince görüntüsü, $B c = 0$ olan $c$'lerin, boyutu $d - \operatorname{rank} B$ olan uzayının içindedir. Demek ki $l(D) \leq 1 + d - \operatorname{rank} B$'dir.
3. $K = 2 \infty$ ile @prop:divl-canonical-bundle gereğince $dx/y$ ve $x \, dx/y$, $\Omega(X)$'in bir tabanını oluşturur. $x(p) = x(q)$ ise $q = \sigma(p)$'dir ve $x - x(p)$'nin böleni $p + q - 2 \infty$'dur. Demek ki $D \sim 2 \infty$ ve $l(D) = 2$'dir. $x(p) \neq x(q)$ olsun. $dx/y$ diferansiyelinin $\infty$'un dışında sıfırı yoktur, dolayısıyla $p$'deki $e_1$ ve $q$'daki $e_2$ katsayıları $0$ değildir. Matris şudur:
$$ B = \begin{pmatrix} e_1 & e_2 \\ x(p) \, e_1 & x(q) \, e_2 \end{pmatrix} , \qquad \det B = e_1 e_2 (x(q) - x(p)) \neq 0 . $$
Demek ki $\operatorname{rank} B = 2$ ve $l(D) \leq 1$'dir. Sabitler $L(D)$ içindedir, dolayısıyla $l(D) = 1$'dir.
:::

::: solution exr:divl-compute
1. $n = 0, 1, \dots, 10$ için boyutlar $1, 1, 2, 2, 3, 4, 5, 6, 7, 8, 9$'dur ve $n + 1 - g = n - 1$, $-1, 0, 1, \dots, 9$ değerlerini alır. Sayılar $n = 0, 1, 2$ için farklıdır; burada $l(n \infty)$ sırasıyla $2$, $1$ ve $1$ kadar daha büyüktür. $3 \leq n \leq 10$ için uyuşurlar. $n = 10$ için taban, kutupların sırasına göre, $1, x, x^2, y, x^3, xy, x^4, x^2 y, x^5$'tir.
2. Program $x$ için $P_+ + P_- - 2 \infty$'u, $y$ için beş $Q_k$ noktasını ve $-5 \infty$'u, $x - 1 + y$ için $Q_0$ noktasını, $r^4 + r^3 + r^2 + 2 = (r^2 - r + 1)(r^2 + 2r + 2) = 0$ olan dört $(r, 1 - r)$ noktasını ve $-5 \infty$'u yazdırır. Bütün dereceler $0$'dır. Paketin testi bunu kontrol eder.
:::

::: solution exr:divl-lean
İki teorem, iki ifadenin kendisidir. İkincisi $c \neq 0$'ı gerektirir, çünkü $c = 0$ için çarpım sıfır fonksiyonudur ve Mathlib ona $0$ bölenini verir.

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.Meromorphic.Divisor

open MeromorphicOn

example (c : ℂ) (U : Set ℂ) : divisor (fun _ : ℂ => c) U = 0 := by
  exact divisor_const c

example (c : ℂ) (hc : c ≠ 0) (f : ℂ → ℂ) (U : Set ℂ) :
    divisor (c • f) U = divisor f U := by
  exact divisor_const_smul hc
```
:::
