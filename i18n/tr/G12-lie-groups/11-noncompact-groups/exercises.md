---
title: "Alıştırmalar"
source: content/G12-lie-groups/11-noncompact-groups/exercises.md
source_hash: "7f6521e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ncss-shear {level=1}
$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisinin $kan$, $kp$ ve $k_1Dk_2$ biçiminde çarpanlara ayrılışlarını bulun.
:::

::: exercise exr:ncss-sopq {level=1}
$p, q \ge 1$, $p + q \ge 3$ ve $p$ tane $+$ işaretiyle $S = \operatorname{diag}(1, \dots, 1, -1, \dots, -1)$ olsun. $\theta X = SXS$'nin $\mathfrak{so}(p, q)$'nun bir Cartan involüsyonu olduğunu gösterin. $\mathfrak{k}$'yi, $\mathfrak{p}$'yi ve boyutlarını bulun.
:::

::: exercise exr:ncss-ranks {level=1}
Kısım 11.8'deki tabloyu kullanmadan, $SL(n, \mathbb{C})$, $SO(1, n)_0$ ve $SU(p, q)$ için $\mathfrak{p}$'nin maksimal değişmeli bir alt uzayını ve gerçek rankı bulun.
:::

::: exercise exr:ncss-permutation {level=1}
$g = \begin{pmatrix} 1 & 0 & 1 \\ 2 & 2 & 1 \\ 1 & 1 & 1 \end{pmatrix}$ için $g \in BwB$ olan $w$'yi, köşelerin ranklarından ve ayrıca sütun işlemleriyle bulun. Hücresinin boyutu nedir?
:::

::: exercise exr:ncss-so12 {level=2}
$x_0, x_1, x_2$ koordinatlarıyla $G = SO(1, 2)_0$ ve $v = e_0 + e_1$ olsun. $a_s$, $a_sv = e^sv$ ve $a_se_2 = e_2$ olan boost dönüşümü olsun ve şöyle yazalım:
$$ n_x = \begin{pmatrix} 1 + \frac{x^2}{2} & -\frac{x^2}{2} & x \\ \frac{x^2}{2} & 1 - \frac{x^2}{2} & x \\ x & -x & 1 \end{pmatrix} . $$

1. $n_x$'lerin $G$'nin bir alt grubunu oluşturduğunu, $n_xv = v$ olduğunu ve $a_sn_xa_s^{-1} = n_{e^sx}$ olduğunu gösterin. Bu gruplarla neden $G = KAN$'dir?
2. $g = ka_sn_x$ için $e^s$'nin $gv$'nin birinci koordinatı olduğunu gösterin. $e_0$ ve $e_2$'nin düzleminde $u$ kadar boost dönüşümünün çarpanlarını bulun.
:::

::: exercise exr:ncss-half-plane {level=2}
$G = SL(2, \mathbb{R})$, yarı düzlem üzerinde ve $\mathbb{R} \cup \{\infty\}$ üzerinde $\tau \mapsto \frac{a\tau + b}{c\tau + d}$ ile etki etsin.

1. $B$'nin $\infty$'un sabitleyeni olduğunu ve $K$'nin $\mathbb{R} \cup \{\infty\}$ üzerinde geçişli olarak etki ettiğini gösterin. Demek ki $G/B$ bir çemberdir.
2. Yarı düzlemdeki her $\tau$ için $AN$'nin tek bir elemanının $i$'yi $\tau$'ya götürdüğünü gösterin. Onu $\tau = 3 + 4i$ için bulun.
:::

::: exercise exr:ncss-roots-su21 {level=2}
$H = E_{13} + E_{31} \in \mathfrak{su}(2, 1)$ olsun. $\operatorname{ad} H$'nin özuzaylarını bulun ve @ex:ncss-su21 örneğindeki iddiaları kontrol edin.
:::

::: exercise exr:ncss-order-three {level=2}
$c = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ matrisi, $SL(2, \mathbb{R})$'de mertebesi $3$ olan bir $C$ grubu üretir. $S = \frac13\sum_{b \in C} bb^T$'yi hesaplayın ve $p \mapsto \operatorname{tr}(Sp^{-1})$'in, determinantı $1$ olan pozitif matrisler üzerindeki minimumunu bulun. Bunu, $C$'yi eşlemeyle $SO(2)$'nin içine taşımak için kullanın.
:::

::: exercise exr:ncss-finite-field {level=2}
$\mathbb{F}$, $q$ elemanlı bir cisim olsun. $SL(n, \mathbb{F})$'de $|BwB| = q^{\ell(w)}|B|$ olduğunu gösterin. $\mathbb{F}^n$'nin bayraklarını iki yoldan sayın ve şunu ispatlayın:
$$ \sum_w q^{\ell(w)} = \prod_{i = 1}^n \frac{q^i - 1}{q - 1} . $$ {#eq:ncss-flag-count}
:::

::: exercise exr:ncss-ball-growth {level=2}
@ex:ncss-ball örneğindeki yuvarlar için $\mu_G(B_r)/(\pi e^{2r}) \to 1$ olduğunu gösterin. Sonra $\lVert g \rVert$ yerine $|g| = (\sum g_{ij}^2)^{1/2}$ kullanın ve $\{g : \log|g| \le r\}$'nin hacmini tam olarak hesaplayın.
:::

::: exercise exr:ncss-big-cell {level=2}
$w_0$, $j \mapsto n + 1 - j$ permütasyonu olsun. $g \in SL(n, \mathbb{R})$'nin ancak ve ancak her $j < n$ için sol alt $j \times j$ köşesinin determinantı $0$ değilse $Bw_0B$'de olduğunu gösterin.
:::

::: exercise exr:ncss-p-generates {level=3}
$\mathfrak{g}$ basit olsun ve kompakt olmasın. $[\mathfrak{p}, \mathfrak{p}] = \mathfrak{k}$ olduğunu gösterin. Demek ki $\mathfrak{p}$, $\mathfrak{g}$'yi üretir. $\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ için ne olur?
:::

::: exercise exr:ncss-overgroups {level=3}
$G = SL(3, \mathbb{R})$ olsun. $G$'nin, $B = MAN$'yi içeren kapalı bir $Q$ alt grubunun dört $P_I$ grubundan biri olduğunu gösterin.
:::

::: exercise exr:ncss-normalizer {level=3}
$K$'nin $G$ içinde kendi normalleyeni olduğunu gösterin.
:::

::: exercise exr:ncss-kostant {level=4 source=kostant1973}
$SL(n, \mathbb{R})$'de $H = \operatorname{diag}(t_1, \dots, t_n)$ ve $t_1 \ge \dots \ge t_n$ ile $a = \exp H$ olsun. $k \in K$ için $y(k) \in \mathfrak{a}$, $ak$'nin $A$ kısmının logaritması olsun.

1. $n = 2$ için $y(k)$'lerin tam olarak $\operatorname{diag}(t_1, t_2)$ ile $\operatorname{diag}(t_2, t_1)$ arasındaki doğru parçasını doldurduğunu gösterin.
2. Her $n$ için $y(k)$'nin, $w \in W$ olan $wH$ noktalarının dışbükey örtüsünde olduğunu gösterin.

Kostant, $y(k)$'lerin dışbükey örtünün tamamını doldurduğunu, üstelik bunu her yarı basit $G$ için ispatlar.
:::

::: exercise exr:ncss-self-adjoint {level=4 source=mostow1955}
$G \subseteq GL(n, \mathbb{R})$, $\mathfrak{g} \ne 0$ Lie cebiri yarı basit olan bağlantılı bir Lie alt grubu olsun. $hGh^{-1}$'in her $g$ ile birlikte $g^T$'yi içerdiği bir $h \in GL(n, \mathbb{R})$ olduğunu gösterin. ($\mathfrak{k} \oplus i\mathfrak{p}$'ye bakın. @thm:ccls-weyl-finite teoremini kullanın.) Mostow bunu, gerçek matrislerden oluşan ve tam indirgenebilir olan bütün cebirsel gruplar için ispatlar.
:::

::: exercise exr:ncss-hexagon {level=2 compute=true}
$SL(3, \mathbb{R})$'de $a = \exp\operatorname{diag}(1, \frac14, -\frac54)$ için, $2000$ rastgele $k$ dönmesiyle $ak$'lerin $A$ kısımlarını hesaplayın. Logaritmalarını $y_1 + y_2 + y_3 = 0$ düzleminde çizin ve @exr:ncss-kostant ile karşılaştırın.
:::

::: exercise exr:ncss-lean {level=2 lean=true}
$F$ bir cisim ve $g \in SL(2, F)$ olsun. $g$'nin üst üçgen olduğunu ya da $w = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve determinantı $1$ olan üst üçgen $b, b'$ ile $g = bwb'$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:ncss-lean
:::
