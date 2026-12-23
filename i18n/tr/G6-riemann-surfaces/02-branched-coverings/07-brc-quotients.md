---
title: "Sonlu gruplara göre bölüm uzayları"
source: content/G6-riemann-surfaces/02-branched-coverings/07-brc-quotients.md
source_hash: "e13aa94b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım kompakt bir $X$ Riemann yüzeyini otomorfizmaların sonlu bir grubuna böler. Bölüm uzayı yine kompakt bir Riemann yüzeyidir ve Riemann-Hurwitz, grubun büyüklüğünü $X$'in cinsiyle sınırlar.

## Sabitleyenler devirlidir

$G$, kompakt bir $X$ Riemann yüzeyinin otomorfizmalarının sonlu bir grubu olsun ve $p \in X$ için $G_p$, $p$'nin sabitleyeni olsun. $h \circ k$ için $hk$ yazarız.

::: lemma lem:brc-stabilizer-cyclic (Sabitleyenler devirlidir) {lean="none: the proof needs a chart that the stabilizer keeps, made by an average over the stabilizer, and Mathlib has no such construction"}
$p \in X$ ve $m = |G_p|$ olsun. $p$'de, $w(p) = 0$ olan, tanım kümesi $G_p$'nin kendisi üzerine gönderdiği bir $|w| < \varepsilon$ diski olan bir $w$ haritası ve $G_p$'nin $w \circ h_0 = e^{2 \pi i / m} w$ olan bir $h_0$ üreteci vardır. Özel olarak $G_p$ devirlidir ve $G_p \ne 1$ olan bir $p$ noktası, $h \ne 1$ olan her $h \in G_p$'nin yalıtılmış bir sabit noktasıdır.
:::

::: proof
$z$, $p$'de $z(p) = 0$ olan bir harita olsun. Her $h \in G_p$, $p$'yi sabit bırakır, bu yüzden $p$ yakınında $z \circ h = a_h z + O(z^2)$ yazabiliriz; $h$'nin holomorf bir tersi olduğundan $a_h \ne 0$'dır. Zincir kuralı gereğince $a_{hk} = a_h a_k$ olur. $p$ yakınında şunu alın:
$$ w = \frac{1}{m} \sum_{k \in G_p} a_k^{-1} \, (z \circ k) . $$ {#eq:brc-average-chart}
O zaman $w = z + O(z^2)$'dir, bu yüzden $w$, $p$'nin bir komşuluğu üzerinde bir haritadır. $h \in G_p$ için toplamda $k$'nin yerine $kh$ koymak $w \circ h = a_h w$ verir. Demek ki $h \mapsto a_h$, $G_p$'den $\mathbb{C}^\ast$'a giden bir homomorfizmadır ve $a_h^m = a_{h^m} = 1$ olduğundan $|a_h| = 1$'dir. $a_h = 1$ ise $h$, $p$ yakınında birim dönüşümdür, bu yüzden @prop:rsurf-identity gereğince $h = 1$'dir. Görüntü, $\mathbb{C}^\ast$'ın $m$ mertebeli bir alt grubudur ve elemanlarının her biri $u^m = 1$'in bir köküdür. Bu polinomun $m$ kökü vardır, bu yüzden görüntü, $e^{2 \pi i / m}$'nin ürettiği, $m$'inci dereceden birim köklerin grubudur. $h_0$, $a_{h_0} = e^{2 \pi i / m}$ olan eleman olsun. Küçük $\varepsilon$ için, $|a_h| = 1$ olmak üzere $w \circ h = a_h w$ olduğundan, $|w| < \varepsilon$ diskini her $h \in G_p$ korur. $h \ne 1$ için $w \mapsto a_h w$ dönüşümü yalnızca $0$'ı sabit bırakır.
:::

Demek ki sabitleyeni aşikâr olmayan noktalar, kompakt $X$'in ayrık topolojili bir alt kümesini oluşturur ve sonlu sayıdadır.

## Bölüm yüzeyi

::: theorem thm:brc-quotient (Sonlu bir gruba göre bölüm uzayı) {lean="none: Mathlib has no complex structure on the quotient of a surface by a finite group with fixed points, and no Riemann-Hurwitz formula"}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi, $G$, $X$'in otomorfizmalarının sonlu bir grubu ve $q \colon X \to Y = X / G$, yörünge uzayına (@def:spq-orbit-space) giden dönüşüm olsun. O zaman $Y$ kompakt bir Riemann yüzeyidir, $q$ holomorftur ve derecesi $|G|$'dir, her $p \in X$ için de $e_p = |G_p|$ olur. $Y$'nin cinsi $h$ ise ve $y_1, \dots, y_r$, $q$'nun dal noktalarıysa, $y_i$'nin üzerindeki $p$ için $m_i = |G_p|$ olmak üzere
$$ 2g - 2 = |G| \Big( 2h - 2 + \sum_{i=1}^{r} \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:brc-quotient-rh}
:::

::: proof
*Uzay.* $q$ dönüşümü sürekli ve açıktır (@prop:spq-orbit-open), bu yüzden $Y$ kompakt ve bağlantılıdır; $X$'in sayılabilir bir tabanının görüntüleri de $Y$'nin sayılabilir bir tabanını oluşturur. $Gp \ne Gp'$ iki yörünge olsun. Bunlar sonludur, bu yüzden ayrık $W$ ve $W'$ açık komşulukları vardır. $\bigcap_{h \in G} h W$ ve $\bigcap_{h \in G} h W'$ kümeleri açıktır, ayrıktır, $G$ tarafından korunur ve iki yörüngeyi içerir. Görüntüleri $Y$ içinde ayrık açık kümelerdir, bu yüzden $Y$ Hausdorff'tur.

*Haritalar.* $p \in X$, $m = |G_p|$ olsun ve $w$, @lem:brc-stabilizer-cyclic lemmasındaki harita olsun. $\varepsilon$'u, $\Delta = \{ |w| < \varepsilon \}$ diski $h \notin G_p$ için $h \Delta$ ile kesişmeyecek biçimde küçültün. O zaman $\Delta$'nın iki noktası, ancak ve ancak $G_p$'nin aynı yörüngesindeyse, yani $w$ değerleri $m$'inci dereceden bir birim kök çarpanı kadar farklıysa aynı yörüngededir. Bu, ancak ve ancak $u = w^m$ değerleri aynıysa sağlanır. Demek ki $u$, $q(\Delta)$ açık kümesinden $|u| < \varepsilon^m$ diski üzerine bir homeomorfizma indükler. $Y$ üzerinde harita olarak bu dönüşümleri alın. $u'$, $w'$ haritalı bir $\Delta'$ diskinden gelen böyle ikinci bir harita olsun. $p$'den başka bir $x \in \Delta$ noktasının sabitleyeni aşikârdır, bu yüzden $q$, $x$'in çevresindeki küçük bir diski homeomorfizmayla $q(x)$'in bir komşuluğu üzerine gönderir. Orada geçiş dönüşümü, $v$, $w^m$'nin yerel bir tersi olmak ve $h \in G$, $x$'i $\Delta'$ içine taşımak üzere, $w'^{m'} \circ h \circ v$'dir, dolayısıyla holomorftur. Haritaların merkezlerinde süreklidir, bu yüzden orada da holomorftur (@thm:laur-riemann-removable).

*Dönüşüm.* $w$ ve $u$ haritalarında $q$ dönüşümü $w \mapsto w^m$'dir. Demek ki $q$ holomorftur ve $e_p = m = |G_p|$'dir. $q(p)$'nin üzerindeki lif, yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer) gereğince $|G| / m$ noktası olan $Gp$ yörüngesidir ve $G_{hp} = h G_p h^{-1}$ olduğundan bu noktaların hepsinin sabitleyeninin mertebesi aynıdır: $m$. Demek ki $q(p)$'nin üzerindeki katlılıkların toplamı $|G|$'dir ve @thm:brc-degree gereğince $\deg q = |G|$'dir. $y_i$'nin üzerinde, her birinde $e_p - 1 = m_i - 1$ olan $|G| / m_i$ nokta vardır. Bunların @eq:brc-riemann-hurwitz içindeki toplama katkısı $|G| (1 - 1/m_i)$'dir ve bu @eq:brc-quotient-rh eşitliğini verir.
:::

$(h; m_1, \dots, m_r)$ listesi etkinin imzasıdır. $Y$'den dal noktalarının çıkarılmasıyla elde edilen kümenin üzerinde $G$ serbest etki eder ve $q$, @thm:covr-orbit teoremindeki, güverte grubu $G$ olan normal örtüdür. Kısım 2.6'da bir gruptan kurulan örtüler, $Y = \mathbb{P}^1$ ile, bu türdendir.

::: example ex:brc-quotient-examples (İki involüsyon)
$E = \mathbb{C} / \Lambda$ simidi üzerinde $z \mapsto -z$ dönüşümü $2$ mertebeli bir otomorfizmadır. Sabit noktaları $2z \in \Lambda$'nın çözümleridir: $0$ noktası ve @eq:brc-half-periods içindeki üç yarım periyot. Demek ki @eq:brc-quotient-rh, $0 = 2 (2h - 2 + 4 \cdot \frac{1}{2})$ olarak okunur ve $h = 0$'dır (@fig:brc-quotient). $\wp$ fonksiyonu çift fonksiyondur, bu yüzden yörüngeler üzerinde sabittir ve derecesi $1$ olan bir $E / \{ \pm 1 \} \to \mathbb{P}^1$ dönüşümü, yani biholomorf bir dönüşüm indükler.

Cinsi $g$ olan ve $y^2 = h(x)$ ile verilen hipereliptik bir yüzey üzerinde $\iota(x, y) = (x, -y)$ dönüşümü $2$ mertebeli bir otomorfizmadır: hipereliptik involüsyon. Yörüngeleri $x$'in lifleridir, dolayısıyla $X / \langle \iota \rangle$, $\mathbb{P}^1$'dir; sabit noktaları da $x$'in $2g + 2$ dallanma noktasıdır (@prop:brc-hyperelliptic-genus). Formül $2g - 2 = 2 (-2 + (2g + 2) \cdot \frac{1}{2})$ olarak okunur.
:::

::: figure fig:brc-quotient {fig=g6-brc-quotient width=0.8}
Bir simidin $z \mapsto -z$'ye göre bölüm uzayı. Solda, dört sabit noktayla, yani $0$ ve üç yarım periyotla birlikte periyot paralelkenarı; dönüşüm $z$'yi $-z$ ile eşler, bu yüzden paralelkenarın yarısı bir temel bölgedir. Sağda, sabit noktaların dört görüntüsü dal noktaları olan bölüm küresi.
:::

## Hurwitz sınırı

::: theorem thm:brc-hurwitz-bound (Hurwitz otomorfizma teoremi) {lean="none: the proof needs quotients of surfaces by finite groups and the Riemann-Hurwitz formula, which Mathlib does not have"}
$X$, cinsi $g \ge 2$ olan kompakt bir Riemann yüzeyi ve $G$, $X$'in otomorfizmalarının sonlu bir grubu olsun. O zaman $|G| \le 84 (g - 1)$ olur. Eşitlik ancak ve ancak $X / G$'nin cinsi $0$ ve imza $(0; 2, 3, 7)$ ise sağlanır.
:::

::: proof
$A = 2h - 2 + \sum_i (1 - 1/m_i)$ olsun. @eq:brc-quotient-rh gereğince $|G| A = 2g - 2 > 0$'dır, dolayısıyla $A > 0$ ve $|G| = (2g - 2) / A$ olur. $A \ge 1/42$ olduğunu ve eşitliğin yalnızca $(0; 2, 3, 7)$'de sağlandığını gösteriyoruz. Her $m_i \ge 2$'dir, bu yüzden her $1 - 1/m_i$ terimi en az $1/2$'dir.

$h \ge 2$ ise $A \ge 2$'dir. $h = 1$ ise $A = \sum_i (1 - 1/m_i) > 0$'dır, dolayısıyla $r \ge 1$ ve $A \ge 1/2$'dir. $h = 0$ olsun; o zaman $A = -2 + \sum_i (1 - 1/m_i)$'dir. Her terim $1$'den küçüktür, bu yüzden $r \ge 3$'tür. $r \ge 5$ ise $A \ge -2 + 5/2 = 1/2$'dir. $r = 4$ ise $m_i$'lerin hepsi birden $2$ değildir, çünkü o zaman $A = 0$ olur; bu yüzden $A \ge -2 + 3/2 + 2/3 = 1/6$'dır.

$m_1 \le m_2 \le m_3$ olmak üzere $r = 3$ olsun; o zaman $A = 1 - (1/m_1 + 1/m_2 + 1/m_3)$'tür. $m_1 \ge 3$ ise üçlü $(3, 3, 3)$ değildir, bu yüzden $m_3 \ge 4$ ve $A \ge 1 - (1/3 + 1/3 + 1/4) = 1/12$'dir. $m_1 = 2$ ise $1/m_2 + 1/m_3 < 1/2$'dir, dolayısıyla $m_2 \ge 3$'tür. $m_2 \ge 5$ için $A \ge 1 - (1/2 + 1/5 + 1/5) = 1/10$'dur. $m_2 = 4$ için $m_3 \ge 5$ ve $A \ge 1 - (1/2 + 1/4 + 1/5) = 1/20$'dir. $m_2 = 3$ için $m_3 \ge 7$ ve $A \ge 1 - (1/2 + 1/3 + 1/7) = 1/42$'dir; eşitlik yalnızca $m_3 = 7$ için sağlanır. Demek ki $A \ge 1/42$'dir ve $|G| \le 42 (2g - 2) = 84 (g - 1)$ olur.
:::

Bu, **Hurwitz otomorfizma teoremi**dir (Hurwitz's automorphism theorem) [@hurwitz1893] ve $84 (g - 1)$, Hurwitz sınırıdır. @fig:brc-hurwitz-values, $h = 0$ ve $r = 3$ için $A$'nın değerlerini gösterir. Sonraki bir bölüm, cinsi $g \ge 2$ olan bir yüzeyin bütün otomorfizmalarının grubunun sonlu olduğunu gösterir, bu yüzden teorem onu sınırlar.

::: figure fig:brc-hurwitz-values {fig=g6-brc-hurwitz-values width=0.8}
$2 \le m_1 \le m_2 \le m_3$ üçlüleri için $A = 1 - (1/m_1 + 1/m_2 + 1/m_3)$'ün $0 < A \le 1/6$ değerleri, $m_3 \le 36$ için $0$'dan $1/6$'ya bir doğru üzerinde çentikler olarak çizilmiştir. $(2, 3, m_3)$'ün $1/6 - 1/m_3$ değerleri $1/6$'da yığılır ve $m_3 > 36$ olanlar boyalı bandı doldurur. En küçük üç değer $(2, 3, 7)$'de $1/42$, $(2, 3, 8)$'de $1/24$ ve $(2, 4, 5)$'te $1/20$'dir; $m_1 = 3$ olanların en küçüğü $(3, 3, 4)$'te $1/12$'dir. Demek ki $|G| = (2g - 2)/A$, $(2, 3, 7)$ için en büyüktür.
:::

## Klein kuartiği

Klein kuartiği, $\mathbb{P}^2$ içindeki
$$ K \colon \; x^3 y + y^3 z + z^3 x = 0 $$ {#eq:brc-klein}
düzlem eğrisidir [@klein1879]. $\zeta = e^{2 \pi i / 7}$ olsun.

::: proposition prop:brc-klein-automorphisms (Klein kuartiğinin otomorfizmaları)
$K$ eğrisi pürüzsüzdür ve cinsi $3$'tür.
$$ \alpha (x : y : z) = (\zeta x : \zeta^4 y : \zeta^2 z) , \qquad \beta (x : y : z) = (y : z : x) $$ {#eq:brc-klein-maps}
dönüşümleri, $K$'nin mertebeleri $7$ ve $3$ olan otomorfizmalarıdır; $\beta \alpha \beta^{-1} = \alpha^4$ olur ve $21$ mertebeli bir grup üretirler. $\alpha$ dönüşümü $K$'nin üç noktasını sabit bırakır ve $K / \langle \alpha \rangle$'nın cinsi $0$'dır. $\beta$ dönüşümü iki noktayı sabit bırakır ve $K / \langle \beta \rangle$'nın cinsi $1$'dir.
:::

::: proof
$K$ eğrisi @prop:rsurf-fermat-klein-smooth gereğince pürüzsüzdür, bu yüzden @prop:brc-plane-curve-genus gereğince cinsi $(4 - 1)(4 - 2)/2 = 3$'tür. $F = x^3 y + y^3 z + z^3 x$ olsun.

$\alpha$ altında $F$'nin üç tek terimlisi, hepsi $1$'e eşit olan $\zeta^{3 + 4}$, $\zeta^{12 + 2}$ ve $\zeta^{6 + 1}$ ile çarpılır. $\beta$ altında devirli olarak permüte edilirler. Demek ki iki dönüşüm de $K$'yi korur; bunlar $\mathbb{P}^2$'nin, $K$'nin otomorfizmalarına kısıtlanan otomorfizmalarıdır. $\alpha^k$ kuvveti koordinatları $\zeta^k$, $\zeta^{4k}$ ve $\zeta^{2k}$ ile çarpar. $k \not\equiv 0 \pmod 7$ için bunlar birbirinden farklı üç sayıdır, bu yüzden $\alpha^k \ne 1$'dir ve $\mathbb{P}^2$ içindeki sabit noktaları, $K$ üzerinde olan $(1 : 0 : 0)$, $(0 : 1 : 0)$ ve $(0 : 0 : 1)$ özdoğrularıdır. Sonra $\beta \alpha \beta^{-1} (x : y : z) = \beta (\zeta z : \zeta^4 x : \zeta^2 y) = (\zeta^4 x : \zeta^2 y : \zeta z)$ olur ve $\zeta^{16} = \zeta^2$ ve $\zeta^8 = \zeta$ olduğundan bu $\alpha^4$'tür. Demek ki $\langle \alpha \rangle$, mertebesi $7 \cdot 3 = 21$ olan $\langle \alpha, \beta \rangle$ içinde normaldir.

$\alpha$'nın üç sabit noktasının sabitleyeni, mertebesi $7$ olan $\langle \alpha \rangle$'dır; öteki noktaların sabitleyeni aşikârdır. Demek ki @eq:brc-quotient-rh, $4 = 7 (2h - 2 + 3 \cdot \frac{6}{7}) = 14 h + 4$ olarak okunur ve $h = 0$'dır. $\beta$'nın sabit noktaları $(y, z, x) = \lambda (x, y, z)$ olan noktalardır, yani $\lambda^3 = 1$ olan $(1 : \lambda : \lambda^2)$ noktalarıdır. $F(1, \lambda, \lambda^2) = \lambda + \lambda^5 + \lambda^6$, $\lambda = 1$ için $3$, $\lambda = e^{\pm 2 \pi i / 3}$ için $0$ olduğundan bunların ikisi $K$ üzerindedir. Demek ki $4 = 3 (2h - 2 + 2 \cdot \frac{2}{3}) = 6 h - 2$'dir ve $h = 1$'dir.
:::

::: lean prop:brc-klein-automorphisms
:::

$21$ mertebeli grup, $K$'nin bütün otomorfizmalarının grubunun bir alt grubudur. Klein bu grubun mertebesinin $168$ olduğunu ve $\operatorname{PSL}(2, \mathbb{F}_7)$'ye izomorf olduğunu gösterdi [@klein1879; @elkies1999]; bunu ispatsız belirtiyoruz. $168 = 84 (3 - 1)$ olduğundan Klein kuartiği Hurwitz sınırına ulaşır ve @thm:brc-hurwitz-bound gereğince bölüm uzayı, $(0; 2, 3, 7)$ imzasıyla $\mathbb{P}^1$'dir.

::: check chk:brc-quotients
1. $z \mapsto i z$'nin $\mathbb{C} / (\mathbb{Z} + i \mathbb{Z})$'nin bir otomorfizması olduğunu gösterin; sabit noktalarını, sabitleyenleri ve bölüm uzayının imzasını bulun.
2. $\langle \iota \rangle$'nın $y^2 = x^5 - 1$'in yüzeyi üzerindeki etkisinin ve $\zeta_5 = e^{2 \pi i / 5}$ olmak üzere $(x, y) \mapsto (\zeta_5 x, y)$ dönüşümünün imzasını bulun.
3. Bir $G$ grubu, cinsi $g \ge 2$ olan bir yüzey üzerinde $h = 0$ ve $r = 4$ ile etki ediyor. $|G| \le 12 (g - 1)$ olduğunu gösterin.
:::
