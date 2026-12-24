---
title: Teorem
source: content/G9-differential-topology/01-sard-theorem/04-msrd-theorem.md
source_hash: "1ced40a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:msrd-morse-sard (Morse-Sard teoremi) {lean="none: Mathlib has the theorem for equal dimensions only (MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero)"}
$M$ ve $N$, boyutları $m$ ve $n$ olan pürüzsüz manifoldlar olsun. $f \colon M \to N$, bir $k \geq \max(m - n + 1, 1)$ tam sayısı için $C^k$ sınıfından bir dönüşüm olsun. O zaman $f$'nin kritik değerlerinin kümesi $N$'de sıfır ölçülüdür.
:::

Bu teoreme **Morse-Sard teoremi** (Morse-Sard theorem) denir. Teoremi A. P. Morse fonksiyonlar için, Sard ise bütün $n$ değerleri için ispatladı [@morse1939; @sard1942]. Küçük boyutlarda teoremin gerektirdiği sınıflar şunlardır.

| $m$ | $n = 1$ | $n = 2$ | $n = 3$ |
| --- | --- | --- | --- |
| $1$ | $C^1$ | $C^1$ | $C^1$ |
| $2$ | $C^2$ | $C^1$ | $C^1$ |
| $3$ | $C^3$ | $C^2$ | $C^1$ |
| $4$ | $C^4$ | $C^3$ | $C^2$ |

Bir kritik noktada $df_p$'nin rankı, $r \leq m$ koşulunu sağlayan herhangi bir $r < n$ sayısı olabilir. $r = 0$ ile başlarız ve öbür rankları bu duruma indirgeriz.

## Rankı sıfır olan noktalar

::: proposition prop:msrd-rank-zero (Diferansiyelin sıfır olduğu noktalar) {lean="none: Mathlib has no theorem of Morse and Sard for different dimensions"}
$m \geq n \geq 1$ ve $k \geq m - n + 1$ olsun. $U \subseteq \mathbb{R}^m$ açık, $f \colon U \to \mathbb{R}^n$ de $C^k$ sınıfından olsun ve $A$, $Df(p) = 0$ koşulunu sağlayan $p \in U$ noktalarının kümesi olsun. O zaman $f(A)$ sıfır ölçülüdür.
:::

::: proof
$\partial_j f^i$ kısmi türevleri $C^{k-1}$ sınıfındandır ve $A$ üzerinde sıfırdır. @lem:msrd-flat ifadesini $A$'ya ve $k - 1 \geq 0$ sayısına uygulayın. Sayılabilir $A_0$ kümesinin görüntüsü sayılabilirdir. $A_i$ başka bir parça olsun; $d \leq m$ boyutlu bir yuvarın $C^1$ gömmesi olan $\psi \colon B \to U$ da bu parçaya ait olsun. $\varepsilon > 0$ olsun. Sonlu sayıdaki $\partial_j f^i$ fonksiyonları için @eq:msrd-flat içindeki gibi ortak bir $\delta > 0$ vardır. $x, y \in B$ noktaları $\psi(y) \in A_i$ ve $|x - y| < \delta$ koşullarını sağlasın. $f$'nin her bileşeni için, @eq:msrd-flat-integral içindeki gibi, $y$'den $x$'e giden doğru parçası boyunca integral alırız. Bu şunu verir:
$$ |f(\psi(x)) - f(\psi(y))| \leq c \, \varepsilon |x - y|^k , $$ {#eq:msrd-rank-zero}
burada $c$ yalnızca $m$, $n$ ve $\psi$'ye bağlı bir sabittir. Böylece $f \circ \psi$ dönüşümü, sınırlı $E = \psi^{-1}(A_i) \subseteq \mathbb{R}^d$ kümesi üzerinde @lem:msrd-cubes varsayımını $k$ üssüyle sağlar. Şu eşitsizlik geçerlidir:
$$ kn - m \geq (m - n + 1)n - m = (m - n)(n - 1) \geq 0 . $$ {#eq:msrd-order}
Demek ki $kn \geq m \geq d$ olur ve $f(A_i) = (f \circ \psi)(E)$ sıfır ölçülüdür. Parçaların sayısı sayılabilirdir.
:::

$n = 1$ için $A$ kümesi bütün kritik noktaları içerir ve teorem fonksiyonlar için ispatlanmış olur.

## Rankı daha yüksek olan noktalar

::: proof
@thm:msrd-morse-sard için ispat. Rankı $r$ olan bir noktada $f$'nin $r$ bileşenini koordinat yapar ve bunları sabit tutarız. O zaman her dilim üzerinde rank $0$ olur ve @prop:msrd-rank-zero uygulanır.

$M$ boşsa ya da $n = 0$ ise kritik nokta yoktur. $m < n$ ise, @sec:msrd-small-sets kısmında gördüğümüz gibi, $f(M)$ sıfır ölçülüdür. Bu yüzden $m \geq n \geq 1$ olsun. $M$'nin, $f$ altındaki görüntüleri $N$'nin haritalarının içinde kalan sayılabilir sayıda haritası $M$'yi örter. Dolayısıyla $M = U$'nun $\mathbb{R}^m$'de açık olduğunu ve $N = \mathbb{R}^n$ olduğunu varsayabiliriz.

$0 \leq r < n$ için $S_r$, $U$'nun $Df$'nin rankının tam olarak $r$ olduğu noktalarının kümesi olsun. Kritik noktalar bu kümelerin birleşimidir. $f(S_0)$ kümesi @prop:msrd-rank-zero gereğince sıfır ölçülüdür. $1 \leq r < n$ ve $p \in S_r$ olsun. $\mathbb{R}^m$'deki ve $\mathbb{R}^n$'deki koordinatların permütasyonlarından sonra, $1 \leq i, j \leq r$ olmak üzere $(\partial_j f^i(p))$ matrisi tersinirdir. Şu dönüşüm
$$ \eta(x) = \bigl( f^1(x), \dots, f^r(x), x^{r+1}, \dots, x^m \bigr) $$
$C^k$ sınıfındandır ve $p$'de tersinir bir türevi vardır. Bu yüzden $p$'nin bir $V$ komşuluğunu açık bir $V'$ kümesine birebir örten olarak götürür ve tersi $C^k$ sınıfındandır (@thm:inverse-function, @rem:inv-ck). $V'$'nin bir noktasını, $u \in \mathbb{R}^r$ ve $v \in \mathbb{R}^{m-r}$ olmak üzere $(u, v)$ diye yazın. O zaman şunlar geçerlidir:
$$ f \circ \eta^{-1}(u, v) = \bigl( u, g(u, v) \bigr) , \qquad D(f \circ \eta^{-1}) = \begin{pmatrix} 1 & 0 \\ \ast & D_v g \end{pmatrix} , $$ {#eq:msrd-normal-form}
burada $g \colon V' \to \mathbb{R}^{n-r}$ dönüşümü $C^k$ sınıfındandır. Bu matrisin rankı, $r$ ile $D_v g$'nin rankının toplamıdır. Demek ki $T = \eta(S_r \cap V)$ kümesi $D_v g = 0$ denklemiyle verilir. Bu küme $V'$'de kapalıdır.

Dolayısıyla $T$, kompakt kümelerin sayılabilir bir birleşimidir ve $f(S_r \cap V) = (f \circ \eta^{-1})(T)$ de öyledir. $u \in \mathbb{R}^r$'yi sabit tutalım. $f(S_r \cap V)$'nin $u$'daki dilimi, $(u, v) \in T$ olmak üzere $g(u, v)$ değerlerinin kümesidir. Bunlar, $g(u, \cdot)$ dönüşümünün, türevinin $0$ olduğu noktalardaki değerleridir. Bu dönüşüm $\mathbb{R}^{m-r}$'nin açık bir kümesinden $\mathbb{R}^{n-r}$'ye gider ve şunlar geçerlidir:
$$ k \geq m - n + 1 = (m - r) - (n - r) + 1 , \qquad m - r \geq n - r \geq 1 . $$
@prop:msrd-rank-zero gereğince dilim sıfır ölçülüdür. @lem:msrd-slices gereğince $f(S_r \cap V)$ kümesi sıfır ölçülüdür. $V$ kümelerinin sayılabilir sayıda olanı $S_r$'yi örter, bu yüzden $f(S_r)$ sıfır ölçülüdür.
:::

::: example ex:msrd-cusp (Düzlemde bir sivri nokta)
$f(x, y) = (x, \, y^3 - 3xy)$ olsun. Bu dönüşüm, $u = x$ ve $g(x, y) = y^3 - 3xy$ ile @eq:msrd-normal-form biçimindedir. $\partial_y g = 3y^2 - 3x$ türevi $x = y^2$ parabolü üzerinde $0$'dır. Demek ki kritik noktalar pürüzsüz bir eğri oluşturur ve kritik değerler şu noktalardır:
$$ f(y^2, y) = (y^2, \, -2y^3) . $$
Bunlar, orijinde sivri noktası olan bir eğri oluşturur (@fig:msrd-cusp). Bir $(a, b)$ noktasının ters görüntülerinin sayısı, $y^3 - 3ay = b$ denkleminin gerçek köklerinin sayısı kadardır: $b^2 < 4a^3$ ise üç, $b^2 > 4a^3$ ise bir. $b^2 = 4a^3$ için iki tane vardır, ama orijinde yalnızca bir tane vardır.
:::

::: figure fig:msrd-cusp {fig=g9-msrd-cusp width=0.95}
$(x, y) \mapsto (x, y^3 - 3xy)$ dönüşümü. (a) $(x, y)$ düzleminde kritik noktaların parabolü. (b) Kritik değerler. Sivri noktalı eğrinin içindeki bir noktanın üç ters görüntüsü, dışındaki bir noktanın bir ters görüntüsü vardır. Sayılar ters görüntülerin sayısını gösterir.
:::

$n \geq 1$ için teorem birçok regüler değer verir, ama böyle bir değerin ters görüntüsü boş olabilir.

::: check chk:msrd-theorem
1. Teorem, $\mathbb{R}^{3 \times 3} \to \mathbb{R}$ determinantı için ve $\mathbb{R}^9$'dan $\mathbb{R}^8$'e giden bir dönüşüm için kaç türev gerektirir?
2. İspat, $T$'nin kompakt kümelerin sayılabilir bir birleşimi olduğunu hangi adımda kullanır?
3. @ex:msrd-cusp içindeki dönüşüm için $df$'nin orijindeki rankını hesaplayın. Öbür kritik noktalarda rank kaçtır?
4. $f \colon \mathbb{R}^3 \to \mathbb{R}^2$, $C^2$ sınıfından olsun. Rankı $0$ olan noktalar için @lem:msrd-flat içine hangi $k - 1$ üssü girer ve $kn - m$ ne kadar büyüktür?
:::
