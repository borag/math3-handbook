---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/04-lie-correspondence/solutions.md
source_hash: "0ff5e29d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcor-opening
1. Kuaterniyon $\cos(\theta/2) + \sin(\theta/2)\mathbf{n}$'dir. $\theta = 6\pi$ için bu, $\cos 3\pi = -1$'dir. Tek sayıda tam tur $-1$'de biter.
2. Yalnızca $q \mapsto I$ homomorfizması. Bunun diferansiyeli $0$'dır ve $SU(2)$ bağlantılıdır, dolayısıyla başkası yoktur.
3. $c$ tam sayıları için. Diferansiyeli bu olan bir homomorfizma $e^{ix}$'i $e^{icx}$'e götürür. $x = 2\pi$ için bu $e^{2\pi ic} = 1$ verir, dolayısıyla $c \in \mathbb{Z}$'dir. Tersine $z \mapsto z^c$, her $c$ tam sayısı için bir homomorfizmadır.
:::

::: answer chk:lcor-subgroups
1. $SL(n, \mathbb{R})$ grubu. Bu, cebiri $\mathfrak{sl}(n, \mathbb{R})$ olan bağlantılı bir Lie alt grubudur (@prop:gliea-connected) ve @thm:lcor-subgroup teoreminin 2. maddesi gereğince böyle yalnız bir alt grup vardır.
2. $\exp \mathfrak{h}_1 \subseteq \exp \mathfrak{h}_2$ olduğundan $H_1 \subseteq H_2$'dir. $H_2$'nin üstel dönüşümü $\exp$'in kısıtlamasıdır. Demek ki $H_1$ aynı zamanda $H_2$'nin, cebiri $\mathfrak{h}_1$ olan bağlantılı Lie alt grubudur.
3. Adım 1'de; orada $X * Y$, $X$ ve $Y$'nin parantezlerinin bir serisidir, dolayısıyla $\mathfrak{h}$ içindedir. Geçiş dönüşümleri ve çarpım bunu kullanır. Adım 4 bunu $\operatorname{Ad}(\exp Z)\mathfrak{h} = \mathfrak{h}$ için yeniden kullanır.
:::

::: answer chk:lcor-universal-cover
1. Grup, $\mathbb{R}^n \to \mathbb{R}^n/\mathbb{Z}^n$ izdüşümüyle $\mathbb{R}^n$'dir ve çekirdek $\mathbb{Z}^n$'dir.
2. Grup bağlantılı olmalıdır. G5'in evrensel örtüsü yol bağlantılı uzaylar için vardır. İspat ayrıca, iki yükseltmeyi karşılaştırdığı her seferde örtünün bağlantılı olduğunu kullanır.
3. Hayır. Uzayın homotopi tipi sekiz şeklininkidir ve sekiz şeklinin temel grubu değişmeli değildir (@ex:svk-figure-eight). @prop:lcor-pi1-abelian gereğince bir Lie grubu için bu olamaz.
:::

::: answer chk:lcor-integrate
1. Yalnızca aşikâr olanı. $\varphi$ diferansiyeli $\varphi([X, Y]) = [\varphi(X), \varphi(Y)] = 0$ eşitliğini sağlar, çünkü $\mathfrak{h}$ değişmelidir. $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$ olduğundan $\varphi = 0$'dır.
2. $G = H = \mathbb{R}/\mathbb{Z}$ ve $\varphi(x) = \sqrt2 \, x$ olsun. O zaman $K$, $G \times H$ simidi üzerinde $(0, 0)$'dan geçen, eğimi $\sqrt2$ olan doğrudur. Bu doğru yoğundur ve kapalı değildir.
3. $\gamma$'nın sol hızı $2\pi i$'dir. Demek ki $h^{-1}h' = 2\pi ic$ ve $h(t) = e^{2\pi ict}$'dir. $\gamma$ ilmeği $\pi_1(U(1))$'i üretir. Dolayısıyla $\varphi$, ancak ve ancak $h(1) = e^{2\pi ic} = 1$, yani $c \in \mathbb{Z}$ ise integrallenir.
:::

::: answer chk:lcor-third
1. Basit bağlantılı olanı $\mathbb{R}$'dir. Ayrık alt grupları $a \ge 0$ olmak üzere $a\mathbb{Z}$'dir ve $a > 0$ için $x \mapsto x/a$, $a\mathbb{Z}$'yi $\mathbb{Z}$'ye götürür. Demek ki gruplar $\mathbb{R}$ ve $\mathbb{R}/\mathbb{Z} \cong U(1)$'dir.
2. $[\mathfrak{g}, \mathfrak{g}] \ne \mathfrak{g}$'de; bu, koboyutu $1$ olan $\mathfrak{n}$ idealini verir. İdeal yine çözülebilirdir, dolayısıyla tümevarım sürebilir.
3. Evet. $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$'nin çekirdeği, bağlantılı $G$ grubunun merkezidir (@cor:gliea-center). Demek ki $\operatorname{Ad}$ birebirdir ve $G$, $GL(\mathfrak{g})$'nin bir Lie alt grubuna izomorftur.
:::

::: answer chk:lcor-spin
1. Elemanlar $(i, i)$ ve $(-i, -i)$'dir. Dönüşüm $1$ ve $i$'yi sabit bırakır. $j$'yi $ij\bar i = -iji = -j$'ye, $k$'yi $-k$'ye götürür.
2. Hayır. İkisinin de cebiri $\mathfrak{so}(4)$'tür ve @ex:lcor-so4-groups bunların izomorf olmadığını gösterir.
3. İki matris: $\operatorname{diag}(e, e^{-1})$ ve $-\operatorname{diag}(e, e^{-1})$.
:::

::: answer chk:lcor-not-matrix
1. Basit bağlantılı olmasını. $\varphi_{\mathbb{C}}$ yalnızca bu nedenle integrallenir.
2. Evet. @ex:lcor-un-cover gereğince bu grup $SU(n) \times \mathbb{R}$'dir. $(A, t)$ çifti, blokları $A$ ve $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ olan blok matrise gider.
3. Evet. Cebir, matrislerden oluşan $\mathfrak{sl}(2, \mathbb{R})$'dir.
:::

::: answer chk:lcor-unitary-trick
1. Cebirden gruba giden iki adım: $\mathfrak{su}(n)$'den $SU(n)$'ye ve $\mathfrak{sl}(n, \mathbb{C})$'den $SL(n, \mathbb{C})$'ye. Diğer adımlar yalnızca grupların bağlantılı olmasını gerektirir.
2. Evet. $F$, $U(1)$'in $dF(i) = iB$ olan sürekli bir temsili olsun. O zaman $e^{2\pi iB} = I$'dır, dolayısıyla $B$ köşegenleştirilebilir ve özdeğerleri tam sayıdır. Demek ki $F$, $k \in \mathbb{Z}$ olmak üzere $z \mapsto z^k$ dönüşümlerinin bir toplamıdır ve bunlar $\mathbb{C}^\times$'a genişler. Diferansiyeli karmaşık doğrusal olduğundan genişleme biriciktir. Cebirler için ifade yanlıştır: $ix \mapsto icx$ yalnızca $c \in \mathbb{Z}$ için integrallenir.
3. Boyutları $1$, $3$ ve $5$ olan $V_0$, $V_2$ ve $V_4$.
:::

::: answer chk:lcor-computing
1. $\cos 540° + \sin 540° \, \mathbf{n} = -1$'de, çünkü bunlar üç tam turdur.
2. $(a + d, c - b)$ vektörü $(2, -2)$'dir. Demek ki $\theta = -45°$'dir.
3. $0$'dır. Simetrik pozitif tanımlı bir $g$ için $g = R(0)g$'dir, dolayısıyla her an $\theta = 0$'dır.
:::

## Alıştırmalar

::: solution exr:lcor-so3-groups
Basit bağlantılı grup $SU(2)$'dir ve merkezi $\{1, -1\}$'dir (@ex:gliea-center-sun). Bu grubun iki alt grubu vardır: $\{1\}$ ve $\{1, -1\}$. @cor:lcor-equivalence gereğince gruplar $SU(2)$ ve $SU(2)/\{1, -1\} \cong SO(3)$'tür. Bunlar izomorf değildir, çünkü temel gruplarının sırasıyla bir ve iki elemanı vardır.
:::

::: solution exr:lcor-spin4-kernel
İki çift, ancak ve ancak $(1, 1)$ ya da $(-1, -1)$ çarpanı farkıyla aynı ise aynı dönüşümü verir. Demek ki her dönüşüm için bir çift bulmak yeter.

$(1, -1)$ çifti $x \mapsto -x$ verir, $(-1, 1)$ de öyle. $\overline{(\bar p)} = p$ olduğundan $(\bar p, \bar p)$ çifti $x \mapsto \bar pxp$ verir, $(-\bar p, -\bar p)$ de öyle. $(p, q)$ çifti, ancak ve ancak $p\bar q = 1$, yani $p = q$ ise $1$'i sabit bırakır.
:::

::: solution exr:lcor-abelian-groups
Basit bağlantılı grup, toplamayla $\mathbb{R}^n$'dir. Kendi merkezidir. Ayrık bir alt grup, doğrusal bağımsız vektörlerle $\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$'dir (@lem:gexp-discrete). $\mathbb{R}^n$'nin doğrusal bir otomorfizması $v_1, \dots, v_k$'yi standart tabanın ilk $k$ vektörüne götürür. Demek ki @cor:lcor-equivalence gereğince grup, $0 \le k \le n$ olmak üzere $\mathbb{R}^n/(\mathbb{Z}^k \times \{0\}) = (\mathbb{R}/\mathbb{Z})^k \times \mathbb{R}^{n - k}$'ye izomorftur. Değişmeli bağlantılı bir grubun cebiri değişmelidir, dolayısıyla bunlar hepsidir.

Farklı $k$'ler için bunlar izomorf değildir, çünkü temel grup $\mathbb{Z}^k$'dir. Bu, yeniden @thm:gexp-abelian teoremidir.
:::

::: solution exr:lcor-not-product
$K = \{(q, q) : q \in SU(2)\}$ alın. İki koordinatın eşit olduğu küme olduğundan kapalıdır. $SU(2)$'nin görüntüsü olarak bağlantılıdır. $K = H_1 \times H_2$ ise $H_1$ ve $H_2$, $K$'nin iki izdüşüm altındaki görüntüleridir, dolayısıyla ikisi de $SU(2)$'dir. Ama $(1, -1) \notin K$'dir. Lie cebiri $\{(X, X) : X \in \mathfrak{su}(2)\}$'dir.
:::

::: solution exr:lcor-so3-su2
$F \colon SO(3) \to SU(2)$ bir homomorfizma olsun. $dF_I$'nın çekirdeği, basit olan $\mathfrak{so}(3)$'ün bir idealidir. Çekirdek $\mathfrak{so}(3)$'ün tamamı ise $dF_I = 0$'dır ve $SO(3)$ bağlantılı olduğundan $F$ aşikârdır.

Çekirdeğin $0$ olduğunu varsayın. O zaman her iki boyut da $3$ olduğundan $dF_I$ birebir örtendir. $SU(2)$ grubu basit bağlantılıdır, dolayısıyla @lem:lcor-covering-hom gereğince $F$ bir izomorfizmadır. $\pi_1(SO(3))$'ün iki elemanı olduğundan bu yanlıştır.
:::

::: solution exr:lcor-heisenberg-groups
$\mathrm{Heis}$'in manifoldu $\mathbb{R}^3$'tür, dolayısıyla $\mathrm{Heis}$ basit bağlantılı gruptur. @eq:gliea-heisenberg gereğince $(x, y, z)$ ve $(x', y', z')$ elemanları, ancak ve ancak $xy' = x'y$ ise birbiriyle değişmelidir. Demek ki merkez $\{(0, 0, z)\} \cong \mathbb{R}$'dir. Ayrık alt grupları $\{0\}$ ve $c > 0$ olmak üzere $\Gamma_c = \{(0, 0, cm) : m \in \mathbb{Z}\}$'dir (@lem:gexp-discrete).

$s \ne 0$ için $(x, y, z) \mapsto (x, sy, sz)$ dönüşümü $\mathrm{Heis}$'in bir otomorfizmasıdır, çünkü $s(z + z' + xy') = sz + sz' + x(sy')$'dür. $s = 1/c$ için $\Gamma_c$'yi $\Gamma_1$'e götürür. Demek ki @cor:lcor-equivalence gereğince izomorfizma farkıyla iki grup vardır: $\mathrm{Heis}$ ve $\mathrm{Heis}/\Gamma_1$. Bunların temel grupları aşikâr grup ve $\mathbb{Z}$'dir.
:::

::: solution exr:lcor-derivation
$\alpha_t(x, y, z) = (e^tx, e^{-t}y, z)$ olsun. $(e^tx)(e^{-t}y') = xy'$ olduğundan bu bir homomorfizmadır ve $\alpha_{-t}$ onun tersidir. $e$'deki diferansiyelinin matrisi $\operatorname{diag}(e^t, e^{-t}, 1) = e^{tD}$'dir. $\mathrm{Heis}$ bağlantılı olduğundan diferansiyeli bu olan başka bir otomorfizma yoktur.

$\mathrm{Heis} \rtimes \mathbb{R}$'de $(h, s)$ merkezde olsun. $(e, s')$ ile ancak ve ancak $\alpha_{s'}(h) = h$ ise değişmelidir. Bütün $s'$ için bu, $h = (0, 0, z)$ verir. O zaman $h$, $\mathrm{Heis}$ içinde merkezîdir ve $(h, s)$, $(h', 0)$ ile ancak ve ancak $\alpha_s(h') = h'$ ise değişmelidir. Bütün $h'$ için bu, $s = 0$ verir. Demek ki merkez $\{((0, 0, z), 0) : z \in \mathbb{R}\} \cong \mathbb{R}$'dir.
:::

::: solution exr:lcor-light-cone
1\. $X^* = X$, $\det X = 0$ ve $\operatorname{tr} X > 0$ olan bir $X$ matrisinin özdeğerleri $0$ ve $\lambda = \operatorname{tr} X > 0$'dır. $u$, $\lambda$ için bir birim özvektör olsun. O zaman $v = \sqrt\lambda \, u$ olmak üzere $X = \lambda uu^* = vv^*$'dır. Tersine $vv^*$'ın rankı $1$, izi $|v|^2 > 0$'dır. $vv^* = ww^*$ ise görüntüler eşittir, dolayısıyla $w = cv$'dir ve $|c|^2vv^* = vv^*$, $|c| = 1$ verir. Tersine $|c| = 1$ olmak üzere $w = cv$, $ww^* = vv^*$ verir.

2\. Bir ışık doğrusu $X$ ve $-X$'ten izi pozitif olan yalnız birini içerir, çünkü $X \ne 0$'ın izi, onun sıfırdan farklı özdeğeridir. Demek ki ışık doğruları $\mathbb{C}^2$ içindeki $\mathbb{C}v$ karmaşık doğrularına, bunlar da $\zeta = v_1/v_2$ sayılarına karşılık gelir. $A(vv^*)A^* = (Av)(Av)^*$'dır. Demek ki $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ için etki şudur:
$$ \zeta \mapsto \frac{a\zeta + b}{c\zeta + d} , \qquad \infty \mapsto \frac{a}{c} , $$
burada paydası $0$ olan bir kesir $\infty$'dur.

3\. Çekirdeğin bir $A$ elemanı her ışık doğrusunu sabit bırakır, dolayısıyla $\mathbb{C}^2$ içindeki her karmaşık doğruyu kendisine gönderir. Buradan $A = cI$ ve $c^2 = \det A = 1$'dir. $I$ ve $-I$'nın ikisi de çekirdektedir.
:::

::: solution exr:lcor-wedge
1\. Derecesi $2$ olan elemanlar $\omega \wedge \eta = \eta \wedge \omega$ eşitliğini sağlar, dolayısıyla $B$ simetriktir. $e_{ij} = e_i \wedge e_j$ olsun. O zaman
$$ B(e_{12}, e_{34}) = 1 , \quad B(e_{13}, e_{24}) = -1 , \quad B(e_{14}, e_{23}) = 1 , $$
ve iki farklı taban elemanının diğer bütün çarpımları ile bütün $B(e_{ij}, e_{ij})$'ler $0$'dır. Demek ki $B$ dejenere değildir. Bir $A$ matrisi $\Lambda^4\mathbb{C}^4$ üzerinde $\det A$ ile etki eder. Demek ki $B(A\omega, A\eta) = \det A \cdot B(\omega, \eta)$'dır ve $SL(4, \mathbb{C})$, $B$'yi korur.

2\. $\Lambda^2\mathbb{R}^4$ gerçek uzayı üzerinde üç çiftin her biri, $B$'nin bir artı işareti ve bir eksi işareti olan bir düzlem gerer: $e_{12} \pm e_{34}$'ü alın, diğerleri de böyledir. Demek ki $B$'nin imzası $(3, 3)$'tür. $SL(4, \mathbb{R})$ grubu bağlantılıdır, dolayısıyla $SO(3, 3)_0$'ın içine gider. $A$ birim dönüşüm olarak etki ediyorsa bütün $u$ ve $v$ için $(Au) \wedge (Av) = u \wedge v$'dir. Demek ki $A$ her düzlemi kendisine, iki düzlemin kesişimi olarak her doğruyu da kendisine gönderir. Buradan $A = cI$ ve $c^2 = 1$'dir. Demek ki çekirdek $\{I, -I\}$'dır ve diferansiyel birebirdir (@prop:gliea-constant-rank). Her iki boyut da $15$'tir. @lem:lcor-covering-hom gereğince dönüşüm örtendir.
:::

::: solution exr:lcor-un-characters
$\mathfrak{u}(1)$ cebiri değişmelidir, dolayısıyla $\varphi$ bütün parantezler üzerinde $0$'dır. $\varphi$'nin $\mathfrak{su}(n)$ üzerinde $0$ olduğunu gösteriyoruz. $n = 1$ için bu cebir $0$'dır. $n \ge 2$ için $\mathfrak{sl}(n, \mathbb{C})$ cebiri yarı basittir (@ex:kill-semisimple), dolayısıyla parantezleriyle gerilir (@cor:kill-ideals). Bu cebir $\mathfrak{su}(n) + i \, \mathfrak{su}(n)$'dir (@eq:gliea-skew-hermitian) ve parantezleri $[\mathfrak{su}(n), \mathfrak{su}(n)]$ ile $i[\mathfrak{su}(n), \mathfrak{su}(n)]$'nin toplamının içindedir. Demek ki $\mathfrak{su}(n) = [\mathfrak{su}(n), \mathfrak{su}(n)]$'dir ve $\varphi$ orada $0$'dır. İz, $\mathfrak{u}(n)$'yi, çekirdeği $\mathfrak{su}(n)$ olmak üzere $i\mathbb{R}$ üzerine gönderir. Buradan $c \in \mathbb{R}$ olmak üzere $\varphi = c \operatorname{tr}$'dir ve böyle her dönüşüm bir homomorfizmadır.

$\gamma(t) = \operatorname{diag}(e^{2\pi it}, 1, \dots, 1)$ ilmeği, $X = \operatorname{diag}(2\pi i, 0, \dots, 0)$ olmak üzere $\exp(tX)$'tir. $F$, diferansiyeli $\varphi$ olan bir homomorfizma ise $F(\gamma(t)) = e^{t\varphi(X)} = e^{2\pi ict}$'dir. $t = 1$ için $e^{2\pi ic} = 1$ elde ederiz. Demek ki $\varphi$, ilmek üzerinde ancak ve ancak $c \in \mathbb{Z}$ ise integrallenir ve bu gereklidir. Yeterlidir de: $c \in \mathbb{Z}$ için $F(A) = (\det A)^c$ homomorfizmasının diferansiyeli $c \operatorname{tr}$'dir. Demek ki $U(n) \to U(1)$ homomorfizmaları, $c \in \mathbb{Z}$ olmak üzere $\det^c$ kuvvetleridir.
:::

::: solution exr:lcor-su2-gl2r
$F$ sürekli bir homomorfizma olsun. Pürüzsüzdür (@thm:gexp-continuous-smooth). $\varphi \colon \mathfrak{su}(2) \to \mathfrak{gl}(2, \mathbb{R})$ onun diferansiyeli olsun. $\mathfrak{su}(2)$ basit olduğundan parantezlerle gerilir ve $\ker \varphi$ ya $0$ ya da $\mathfrak{su}(2)$'nin tamamıdır. Bir komütatörün izi $0$'dır, dolayısıyla $\varphi$'nin görüntüsü $\mathfrak{sl}(2, \mathbb{R})$ içindedir. $\ker \varphi = 0$ ise her iki boyut da $3$ olduğundan $\varphi$, $\mathfrak{su}(2)$'den $\mathfrak{sl}(2, \mathbb{R})$'ye bir izomorfizmadır. Bu, @prop:gliea-two-real-forms ile çelişir. Demek ki $\varphi = 0$'dır ve $SU(2)$ bağlantılı olduğundan $F$ aşikârdır.
:::

::: solution exr:lcor-center-sl2
$\widetilde G$'nin cebirini $dp$ ile $\mathfrak{sl}(2, \mathbb{R})$ ile özdeşleştirin. O zaman $x \in \widetilde G$ için $\operatorname{Ad}(x) = \operatorname{Ad}(p(x))$'tir, çünkü $p \circ C_x = C_{p(x)} \circ p$'dir. Bağlantılı bir grubun merkezi $\operatorname{Ad}$'nin çekirdeğidir (@cor:gliea-center). Demek ki $Z(\widetilde G) = p^{-1}(Z(SL(2, \mathbb{R})))$'dir. $SL(2, \mathbb{R})$'nin tamamıyla değişmeli olan bir matris $\operatorname{diag}(2, \frac12)$ ile ve $R(\pi/2)$ ile değişmelidir. Demek ki $cI$'dır ve $c^2 = 1$'dir. Buradan $Z(\widetilde G) = p^{-1}(\{I, -I\})$'dir.

$r \colon \mathbb{R} \to \widetilde G$, $\theta \mapsto R(\theta)$'nın $r(0) = \tilde e$ olan yükseltmesi olsun. Bu bir homomorfizmadır, yani aynı cebir dönüşümünün integralidir. Kısım 4.7 gereğince $p$'nin çekirdeği, üreteci $r(2\pi)$ olan sonsuz devirli bir gruptur. $p(r(\pi)) = -I$ olduğundan $p^{-1}(-I)$ kümesi $r(\pi)\ker p$'dir. Demek ki $Z(\widetilde G) = \ker p \cup r(\pi)\ker p$ ve $r(\pi)^2 = r(2\pi)$'dir. Dolayısıyla $r(\pi)$, $Z(\widetilde G)$'yi üretir. Mertebesi sonsuzdur, çünkü karesininki öyledir. $\ker p$ alt grubu, üssü çift sayı olan kuvvetlerden oluşur, dolayısıyla indeksi $2$'dir.
:::

::: solution exr:lcor-automorphisms
*$\operatorname{Aut}(\mathfrak{g})$ grubu.* Bu, bütün $X$ ve $Y$ için $a[X, Y] = [aX, aY]$ olan $a \in GL(\mathfrak{g})$'lerin kümesidir, dolayısıyla kapalı bir alt gruptur. @thm:gsub-closed-subgroup gereğince bir Lie grubudur ve cebiri, her $t$ için $e^{tD} \in \operatorname{Aut}(\mathfrak{g})$ olan $D \in \mathfrak{gl}(\mathfrak{g})$'lerden oluşur. $D$ böyle bir dönüşüm ise $e^{tD}[X, Y] = [e^{tD}X, e^{tD}Y]$'nin $t = 0$'daki türevi $D$'nin bir türetme olduğunu gösterir. Tersine, bir $D$ türetmesi için @lem:lcor-semidirect ispatının 1. adımı gereğince her $e^{tD}$ bir otomorfizmadır. Demek ki cebir $\operatorname{Der}(\mathfrak{g})$'dir.

*$\operatorname{Aut}(G)$ grubu.* @cor:lcor-equivalence sonucunun 3. maddesi gereğince $f \mapsto df_e$ dönüşümü, $\operatorname{Aut}(G)$'den $\operatorname{Aut}(\mathfrak{g})$'ye bir grup izomorfizmasıdır. $\operatorname{Aut}(G)$'ye, bu dönüşümü Lie gruplarının bir izomorfizması yapan pürüzsüz yapıyı veriyoruz. O zaman $df_e$, $f$'nin pürüzsüz bir fonksiyonudur. $H$'nin yerine $\operatorname{Aut}(G)$ ve $N$'nin yerine $G$ alınarak @lem:lcor-semidirect ispatının 3. adımı, $(f, g) \mapsto f(g)$'nin pürüzsüz olduğunu gösterir. O adım yalnızca $a_h$'nin $h$'nin pürüzsüz bir fonksiyonu olduğunu ve $N$'nin bağlantılı olduğunu kullanır.
:::

::: solution exr:lcor-ideal-closed
$\mathfrak{g}/\mathfrak{n}$ bölüm cebiri bir Lie cebiridir. @thm:lcor-lie-third gereğince cebiri bu olan basit bağlantılı bir $Q$ grubu vardır. Genel bir bölüm cebiri için bu, Ado teoremini kullanır. @thm:lcor-integrate gereğince $\mathfrak{g} \to \mathfrak{g}/\mathfrak{n}$ izdüşümü bir $F \colon G \to Q$ homomorfizmasına integrallenir. $F$'nin çekirdeği, cebiri $\mathfrak{n}$ olan kapalı bir normal alt gruptur (@prop:gliea-constant-rank). $N$, $\ker F$'nin birim bileşeni olsun. $\ker F$ içinde, dolayısıyla $G$ içinde kapalıdır. $G$'nin, cebiri $\mathfrak{n}$ olan bağlantılı bir Lie alt grubudur. Demek ki @thm:lcor-subgroup teoremindeki alt gruptur. $g \in G$ ile eşleme, $\ker F$'nin $e$'yi sabit bırakan bir homeomorfizmasıdır, dolayısıyla $N$'yi kendisine gönderir ve $N$ normaldir.

$\mathbb{R}^2/\mathbb{Z}^2$ simidinde cebirin her alt uzayı bir idealdir. $\mathbb{R}(1, \sqrt2)$ doğrusu, kapalı olmayan yoğun bir alt grup verir.
:::

::: solution exr:lcor-heisenberg-not-matrix
$\mathrm{Heis}$ grubu @eq:gliea-heisenberg gereğince bir matris grubudur. @exr:lcor-heisenberg-groups alıştırmasındaki gibi, $c > 0$ olmak üzere $\Gamma = \{(0, 0, cm) : m \in \mathbb{Z}\}$ olsun. $F \colon \mathrm{Heis}/\Gamma \to GL(n, \mathbb{C})$ bir homomorfizma olsun. $F$'nin birebir olmadığını gösteriyoruz. İspat, $F$'nin sürekli olmasını gerektirmez.

Bir $p > n$ asal sayısı alın ve $u$, $(0, 0, c/p)$'nin sınıfı olsun. Merkezdedir ve $u^p$ birim elemandır. Aynı zamanda $(1, 0, 0)$'ın $x$ sınıfı ile $(0, c/p, 0)$'ın $y$ sınıfının $xyx^{-1}y^{-1}$ komütatörüdür.

$F(u) \ne I$ olduğunu varsayın. $F(u)^p = I$ olduğundan $F(u)$ matrisi köşegenleştirilebilir ve $\zeta^p = 1$ olan bir $\zeta \ne 1$ özdeğeri vardır. $W$ bunun özuzayı olsun. $F(x)$ ve $F(y)$ matrisleri $F(u)$ ile değişmelidir, dolayısıyla $W$'yi kendisine gönderirler. $W$ üzerinde $F(x)$ ve $F(y)$'nin komütatörünün determinantı $1$'dir. Bu komütatör aynı zamanda, determinantı $\zeta^{\dim W}$ olan $\zeta I$'dır. Demek ki $\zeta^{\dim W} = 1$'dir ve $p$, $\dim W$'yi böler. Ama $1 \le \dim W \le n < p$'dir; bu bir çelişkidir.

Demek ki $F(u) = I$'dır. $0 < c/p < c$ olduğundan $u$ sınıfı birim eleman değildir. Dolayısıyla $F$ birebir değildir.
:::

::: solution exr:lcor-solvable-subgroups
$\dim G$ üzerinden tümevarım kullanıyoruz. $0$ boyutu için ispatlanacak bir şey yoktur. $\dim G \ge 1$ olsun, $\mathfrak{h}$, $\mathfrak{g}$'nin bir alt cebiri olsun ve $H$ onun bağlantılı Lie alt grubu olsun.

*$G$ grubu.* @thm:lcor-lie-third ispatının 2. durumundaki gibi $\mathfrak{n}$, $[\mathfrak{g}, \mathfrak{g}]$'yi içeren ve koboyutu $1$ olan bir ideal olsun. $N$, cebiri $\mathfrak{n}$ olan basit bağlantılı grup olsun. Basit bağlantılı grup biricik olduğundan $G = N \rtimes \mathbb{R}$ alabiliriz. $N = \{(n, 0)\}$ kümesi $G$ içinde kapalıdır ve cebiri çözülebilirdir.

*Durum 1: $\mathfrak{h} \subseteq \mathfrak{n}$.* O zaman $H$, $N$'nin bağlantılı bir Lie alt grubudur. Tümevarımla $N$ içinde kapalı ve basit bağlantılıdır.

*Durum 2: $\mathfrak{h}$, $\mathfrak{n}$ içinde değildir.* $\mathbb{R}$'deki bileşeni $1$ olan bir $y \in \mathfrak{h}$ seçin ve $\mathfrak{h}' = \mathfrak{h} \cap \mathfrak{n}$ olsun. O zaman $\mathfrak{h} = \mathfrak{h}' \oplus \mathbb{R}y$'dir ve $\mathfrak{h}'$, $\mathfrak{h}$'nin bir idealidir. $H'$, $N$'nin, cebiri $\mathfrak{h}'$ olan bağlantılı Lie alt grubu olsun. Tümevarımla $N$ içinde kapalı ve basit bağlantılıdır. Özel olarak gömülü bir altmanifolddur (@prop:gsub-embedded-closed).

$G \to \mathbb{R}$ izdüşümü bir homomorfizmadır, dolayısıyla $N$ içinde pürüzsüz bir $c$ eğrisiyle $\exp ty = (c(t), t)$'dir. Şu dönüşüm
$$ \Psi \colon N \times \mathbb{R} \to G , \qquad \Psi(n, t) = n \exp ty = (n \, c(t), \, t) $$
tersi $(n, t) \mapsto (n \, c(t)^{-1}, t)$ olan bir difeomorfizmadır. Demek ki $H'' = \Psi(H' \times \mathbb{R})$, $G$ içinde kapalıdır ve $H' \times \mathbb{R}$'ye difeomorftur. Bağlantılı ve basit bağlantılıdır.

$H''$ kümesi bir alt gruptur: $\operatorname{Ad}(\exp ty) = e^{t \operatorname{ad} y}$, $\mathfrak{h}$'nin $\mathfrak{h}'$ idealini kendisine gönderir, dolayısıyla $\exp ty$, $H'$'yü normaller. Kapalı $H''$ alt grubunun Lie cebiri $\mathfrak{h}'$'yü ve $y$'yi içerir ve boyutu $\dim \mathfrak{h}' + 1 = \dim \mathfrak{h}$'dir. Demek ki bu cebir $\mathfrak{h}$'dir ve @thm:lcor-subgroup gereğince $H'' = H$'dir.
:::

::: solution exr:lcor-ten-paths
Program şunları verir:
$$ 0, \; -2, \; -6, \; -12, \; -20, \; -30, \; -42, \; -56, \; -72, \; -90 , $$
bu değerler her yol için $4000$ eşit adımla elde edilir. Bu sayılar $j - j^2$'dir. Gerçekten de birinci çarpan pozitif yönde $j$ kez dolanır. İkinci çarpan $R(-2\pi j^2t)$'ye deforme edilebilir ve dolanım sayısı $-j^2$'dir. @eq:lcor-winding-sum gereğince çarpımın dolanım sayısı $j - j^2$'dir.

$100$ eşit adımla algoritma $\gamma_{10}$ için $10$ verir. Bir adımda ikinci çarpan yalnız bir tam tur yapar, dolayısıyla bütün örnek noktalarında $I$'dır. Algoritma yalnızca $R(20\pi t)$ yolunu görür. Açı bir adımda $\pi$'den çok değişir, dolayısıyla bu girdiye izin yoktur. `TestTenPaths` testinde her iki sonuç da vardır.
:::

::: solution exr:lcor-lean-kernel
$a^2 + b^2 + c^2 + d^2 = 1$ olmak üzere $q = a + bi + cj + dk$ olsun. $qi\bar q$ içinde $i$'nin katsayısı $a^2 + b^2 - c^2 - d^2$'dir ve varsayım gereğince $1$'dir. Demek ki $c = d = 0$'dır. $qj\bar q$ içinde $j$'nin katsayısı $a^2 - b^2 + c^2 - d^2 = 1$'dir, dolayısıyla $b = 0$'dır. O zaman $a^2 = 1$'dir.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

theorem kernel_conj (q : ℍ[ℝ]) (hq : normSq q = 1)
    (h : ∀ x : ℍ[ℝ], q * x * star q = x) : q = 1 ∨ q = -1 := by
  have h1 := congrArg QuaternionAlgebra.imI (h ⟨0, 1, 0, 0⟩)
  have h2 := congrArg QuaternionAlgebra.imJ (h ⟨0, 0, 1, 0⟩)
  rw [normSq_def'] at hq
  simp at h1 h2
  have hb : q.imI ^ 2 = 0 := by nlinarith [sq_nonneg q.imI, sq_nonneg q.imK]
  have hc : q.imJ ^ 2 = 0 := by nlinarith [sq_nonneg q.imJ, sq_nonneg q.imK]
  have hd : q.imK ^ 2 = 0 := by nlinarith [sq_nonneg q.imJ, sq_nonneg q.imK]
  have ha : (q.re - 1) * (q.re + 1) = 0 := by nlinarith
  have hb' := pow_eq_zero_iff two_ne_zero |>.1 hb
  have hc' := pow_eq_zero_iff two_ne_zero |>.1 hc
  have hd' := pow_eq_zero_iff two_ne_zero |>.1 hd
  rcases mul_eq_zero.1 ha with h3 | h3
  · left
    have h4 : q.re = 1 := by linarith
    ext <;> simp [h4, hb', hc', hd']
  · right
    have h4 : q.re = -1 := by linarith
    ext <;> simp [h4, hb', hc', hd']
```
:::
