---
title: "Pozitif tanımlı matrislerin uzayı"
source: content/G8-riemannian-geometry/11-symmetric-spaces/07-rsym-spd.md
source_hash: "e5918c97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tersi olan kovaryans matrisleri ve Gram matrisleri ile difüzyon tensörleri, pozitif tanımlı simetrik $n \times n$ matrislerin $\mathcal{P}_n$ uzayının noktalarıdır. $V, W \in \operatorname{Sym}(n) = T_A\mathcal{P}_n$ için şöyle tanımlayalım:
$$ \langle V, W \rangle_A = \operatorname{tr} (A^{-1} V A^{-1} W) . $$ {#eq:rsym-spd-metric}
Bu metriğe **afin değişmez metrik** (affine-invariant metric) denir; normu @ex:rsym-inverse örneğindedir. Ad, $\mathbb{R}^n$'nin $A \mapsto gAg^{\mathsf{T}}$ ile etki eden her koordinat değişimi altındaki değişmezlikten gelir.

::: theorem thm:rsym-spd (Pozitif tanımlı matrisler)
$n \ge 1$ olsun ve $G$, $\mathrm{GL}(n, \mathbb{R})$ içinde $1$'in bileşeni olsun.

1. $g \in \mathrm{GL}(n, \mathbb{R})$ için $A \mapsto gAg^{\mathsf{T}}$ dönüşümleri izometridir ve $G$ geçişlidir. $\mathcal{P}_n = G/\mathrm{SO}(n)$, $s_P(A) = PA^{-1}P$ olan bir simetrik uzaydır.
2. $\exp_1(V) = e^V$'dir. $A, B \in \mathcal{P}_n$ için $\gamma(0) = A$ ve $\gamma(1) = B$ olan tam olarak bir $\gamma$ jeodeziği vardır:
$$ \gamma(t) = A^{1/2} \big( A^{-1/2} B A^{-1/2} \big)^t A^{1/2} , \qquad d(A, B) = \Big( \sum_{i=1}^n (\log \lambda_i)^2 \Big)^{1/2} , $$ {#eq:rsym-spd-distance}
burada $\lambda_1, \dots, \lambda_n$, $A^{-1}B$'nin özdeğerleridir.
3. $1$ noktasında $R(V, W)Z = -\frac{1}{4}[[V, W], Z]$'dir, dolayısıyla ortonormal $V, W$ için $K(V, W) = \frac{1}{4} \operatorname{tr} \big( [V, W]^2 \big) \le 0$'dır. $\mathcal{P}_n$ uzayı bir Hadamard manifoldudur.
:::

::: proof
*Madde 1.* $A' = gAg^{\mathsf{T}}$ ve $V' = gVg^{\mathsf{T}}$ ile $A'^{-1}V' = (g^{\mathsf{T}})^{-1}A^{-1}Vg^{\mathsf{T}}$'dir. Demek ki izler uyuşur. Her $A \in \mathcal{P}_n$, $g = A^{1/2} = \exp(\frac{1}{2}\log A) \in G$ ile $gg^{\mathsf{T}}$'dir. @ex:rsym-inverse gereğince $s_1(A) = A^{-1}$, $1$'deki simetridir. $\varphi(A) = P^{1/2}AP^{1/2}$ ile @eq:rsym-conjugate gereğince $s_P(A) = PA^{-1}P$ elde ederiz.

$G$ üzerinde $\sigma(g) = (g^{\mathsf{T}})^{-1}$ olsun. $G$ üzerinde determinant pozitiftir, dolayısıyla $G^\sigma = G \cap \mathrm{O}(n) = \mathrm{SO}(n)$'dir. Bu, aynı zamanda $1$'in sabitleyenidir. Demek ki $(G, \mathrm{SO}(n))$ bir simetrik çifttir, $\mathfrak{p} = \operatorname{Sym}(n)$'dir ve @thm:lgp-homogeneous gereğince $G/\mathrm{SO}(n) \to \mathcal{P}_n$, $g \mapsto gg^{\mathsf{T}}$ bir difeomorfizmadır. Bir $X \in \mathfrak{p}$ elemanı şu teğet vektördür:
$$ \tfrac{d}{dt}\Big|_{t=0} e^{tX} \cdot 1 \cdot (e^{tX})^{\mathsf{T}} = 2X . $$ {#eq:rsym-two}

*Madde 3, eğrilik.* $V = 2X$, $W = 2Y$ ve $Z = 2T$ olsun. @eq:rsym-curvature gereğince $R(V, W)Z = -2[[X, Y], T] = -\frac{1}{4}[[V, W], Z]$'dir. Ortonormal $V, W$ için
$$ K(V, W) = -\tfrac{1}{4}\operatorname{tr}([[V, W], W]V) = -\tfrac{1}{4}\operatorname{tr}([V, W][W, V]) = \tfrac{1}{4}\operatorname{tr}([V, W]^2) . $$
$C = [V, W]$ matrisi çarpık simetriktir, dolayısıyla $\operatorname{tr}(C^2) = -\operatorname{tr}(CC^{\mathsf{T}}) \le 0$'dır. Homojenlik gereğince hiçbir kesit eğriliği pozitif değildir.

*Madde 2.* @thm:rsym-curvature ve @eq:rsym-two gereğince $1$'den $V = 2X$ hızıyla çıkan jeodezik $e^{tX}e^{tX} = e^{tV}$'dir. Demek ki $\exp_1(V) = e^V$'dir. Spektral teorem gereğince $V \mapsto e^V$, $\operatorname{Sym}(n)$'den $\mathcal{P}_n$ üzerine, tersi $\log$ olan birebir örten bir dönüşümdür. Demek ki $1$'den $B$'ye tam olarak bir jeodezik vardır ve bu $B^t$'dir. En kısa olan odur ve $d(1, B) = |\log B|$, $B$'nin özdeğerleri için $(\log \lambda_i)^2$ karelerinin toplamının kareköküdür. $g = A^{1/2}$'nin verdiği izometri bunu $A$'ya taşır. $A^{-1/2}BA^{-1/2}$ matrisinin özdeğerleri $A^{-1}B$'ninkilerdir. @thm:chad-cartan-hadamard gereğince $\exp_1$ bir örtüdür. Birebirdir, dolayısıyla $\mathcal{P}_n$ basit bağlantılıdır ve bir Hadamard manifoldudur.
:::

Eğrilikteki $\frac{1}{4}$ sayısı @eq:rsym-two içindeki $2$ çarpanından gelir. @fig:rsym-cone uzayı $n = 2$ için gösterir.

::: figure fig:rsym-cone {fig=g8-rsym-cone width=0.85}
$x = \frac{1}{2}(a_{11} - a_{22})$, $y = a_{12}$, $z = \frac{1}{2}(a_{11} + a_{22})$ koordinatlarıyla $\mathcal{P}_2$ konisi; burada $\det A = z^2 - x^2 - y^2$'dir. Yüzey, $1$ matrisinden $1.6$ uzaklığına kadar $\det A = 1$'dir. Eğriler $1$'den çıkan $e^{tV}$ jeodezikleridir. $\operatorname{tr} V = 0$ için (mavi) yüzeyde kalırlar. Kesikli doğru $e^t \cdot 1$'dir. Koninin ön kısmı çizilmemiştir.
:::

## Determinantı ayırmak

::: proposition prop:rsym-spd-one (Determinant bir)
$n \ge 2$ ve $\mathcal{P}_n^1 = \{A \in \mathcal{P}_n : \det A = 1\}$ olsun.

1. $(t, A) \mapsto e^{t/\sqrt{n}}A$ dönüşümü $\mathbb{R} \times \mathcal{P}_n^1$'den $\mathcal{P}_n$ üzerine bir izometridir.
2. $\mathcal{P}_n^1 = \mathrm{SL}(n, \mathbb{R})/\mathrm{SO}(n)$, kompakt olmayan tipten bir simetrik uzay ve bir Hadamard manifoldudur.
:::

::: proof
*Madde 1.* Ters dönüşüm $B \mapsto (\frac{1}{\sqrt{n}}\log\det B, (\det B)^{-1/n}B)$'dir. $\mathcal{P}_n^1$'in $A$'daki teğet vektörleri, $\operatorname{tr}(A^{-1}V) = 0$ olan $V$'lerdir. Dönüşümün türevi $(r, V)$'yi, $A' = e^{t/\sqrt{n}}A$'da, $A'^{-1}V' = \frac{r}{\sqrt{n}} + A^{-1}V$ olan bir $V'$ vektörüne götürür. Bunun karesinin izi $r^2 + |V|_A^2$'dir.

*Madde 2.* Bir çarpımın bir çarpanı tamamen jeodeziktir, burada kapalıdır ve $\det P = 1$ için $s_P$, $\mathcal{P}_n^1$'i kendisine götürür. Demek ki $\mathcal{P}_n^1$ bir simetrik uzaydır. $\log$ ile $\{V \in \operatorname{Sym}(n) : \operatorname{tr} V = 0\}$'a difeomorftur, dolayısıyla bir Hadamard manifoldudur. Her $g \in \mathrm{SL}(n, \mathbb{R})$, $k \in \mathrm{SO}(n)$ ile $(gg^{\mathsf{T}})^{1/2}k$'dir. Demek ki bu grup bağlantılıdır ve @thm:rsym-spd teoreminin ispatı, $\mathfrak{p} = \{X \in \operatorname{Sym}(n) : \operatorname{tr} X = 0\}$ ile çifti verir. Hiçbir kesit eğriliği pozitif olmadığından $\operatorname{Ric}(X, X) = 0$, yalnızca bütün $Y \in \mathfrak{p}$ için $[X, Y] = 0$ ise geçerlidir. O zaman $X$, $1$'in izi $0$ olan bir katıdır, dolayısıyla $X = 0$'dır. Demek ki $\operatorname{Ric} < 0$'dır.
:::

::: example ex:rsym-spd2 (İkiye iki)
$\mathcal{P}_2^1$'de $1$ noktasında $V = \frac{1}{\sqrt{2}}\operatorname{diag}(1, -1)$ ve $W = \frac{1}{\sqrt{2}}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olsun. $\operatorname{tr} V^2 = \operatorname{tr} W^2 = 1$ olduğundan ortonormaldirler. $[V, W] = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$'ın karesinin izi $-2$'dir. Demek ki $K(V, W) = -\frac{1}{2}$'dir ve $\mathcal{P}_2^1$, bütün uzunlukları $\sqrt{2}$ ile çarpılmış hiperbolik düzlemdir.

Uzaklıklar uyuşur. $g = \operatorname{diag}(e^{1/2}, e^{-1/2})$ matrisi $i$'yi, $\mathbb{H}^2$'de $1$ uzaklığındaki $ei$'ye götürür. $\mathcal{P}_2^1$'de $1$'i, $\sqrt{1 + 1} = \sqrt{2}$ uzaklığındaki $\operatorname{diag}(e, \frac{1}{e})$'ye götürür.
:::

Bir jeodezik boyunca determinant $\det \gamma(t) = (\det A)^{1-t}(\det B)^t$'dir (@exr:rsym-determinant). $A$'dan $B$'ye doğru parçasının determinantı, @fig:rsym-ellipses içinde görüldüğü gibi, arada daha büyüktür.

::: figure fig:rsym-ellipses {fig=g8-rsym-ellipses width=1.0}
$\{A^{1/2}u : |u| = 1\}$ elipsleri olarak çizilmiş biçimde, $A$'dan $B$'ye. İkisinin de alanı $\pi$, yarı eksenleri $2$ ve $\frac{1}{2}$'dir ve uzun eksenleri arasında $60°$'lik açı vardır. Üstte: $t = 0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ için @eq:rsym-spd-distance jeodeziği. Bütün alanlar $\pi$'dir. Altta: $(1 - t)A + tB$ doğru parçası. Ortadaki elipsinin alanı $1.907\pi$'dir.
:::

## Başka matris uzayları

Aynı adımlar tablodaki uzayları verir. Tablonun $G/K$ sütununda involüsyon, işaretlerden oluşan bir $D$ köşegen matrisiyle $g \mapsto DgD$ ya da $g \mapsto \bar{g}$ ya da iki çarpanın yer değiştirmesidir.

| Uzay | $G/K$ | Boyut | Rank | Dual uzay |
| --- | --- | --- | --- | --- |
| $S^n$ küresi | $\mathrm{SO}(n + 1)/\mathrm{SO}(n)$ | $n$ | $1$ | $\mathbb{H}^n$ |
| $\mathbb{C}P^n$ | $\mathrm{SU}(n + 1)/\mathrm{S}(\mathrm{U}(1) \times \mathrm{U}(n))$ | $2n$ | $1$ | $\mathrm{SU}(1, n)/K$ |
| $\mathbb{R}^{p+q}$'daki yönlendirilmiş $p$-düzlemler | $\mathrm{SO}(p + q)/(\mathrm{SO}(p) \times \mathrm{SO}(q))$ | $pq$ | $\min(p, q)$ | $\mathrm{SO}(p, q)_0/K$ |
| $\mathrm{SU}(n)$ grubu | $\mathrm{SU}(n)^2/\mathrm{SU}(n)$ | $n^2 - 1$ | $n - 1$ | $\mathrm{SL}(n, \mathbb{C})/\mathrm{SU}(n)$ |
| $\mathrm{SU}(n)/\mathrm{SO}(n)$ | aynısı | $\frac{(n - 1)(n + 2)}{2}$ | $n - 1$ | $\mathcal{P}_n^1$ |

Rankı sıradaki kısım tanımlar. Son satır $\mathcal{P}_n^1$ için $\mathfrak{g}^*$'dır: $U$ çarpık simetrik, $X$ ise izi $0$ olan simetrik bir matris olmak üzere $U + iX$ matrisleri $\mathfrak{su}(n)$'yi oluşturur.

::: check chk:rsym-spd
1. $d(1, 4 \cdot 1)$'i $\mathcal{P}_2$'de ve $\mathcal{P}_3$'te hesaplayın.
2. $1$ noktasında hangi $V, W \in \operatorname{Sym}(n)$ için $K(V, W) = 0$'dır?
3. $B = 4 \cdot 1$ için ve $B = \operatorname{diag}(1, 4)$ için, $(1 - t) \cdot 1 + tB$ doğru parçası, parametresi farkıyla bir jeodezik midir?
:::
