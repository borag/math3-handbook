---
title: "Dönmelerin matrisleri"
source: content/G12-lie-groups/06-representations-su2/07-sutw-wigner.md
source_hash: "7023337d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:sutw-wigner (Wigner matrisi) {lean="none: the definition uses the representations V_m of SU(2), which this library has not defined yet"}
$D^m(g)$ **Wigner matrisi** (Wigner matrix), $g \in SU(2)$'nin $V_m$ üzerinde, @eq:sutw-basis içindeki $p_0, \dots, p_m$ tabanındaki matrisidir; satırlar ve sütunlar $0$'dan başlayarak numaralanır:
$$ gp_k = \sum_{j=0}^m D^m_{jk}(g) \, p_j . $$ {#eq:sutw-wigner}
:::

Demek ki $D^m(gh) = D^m(g)D^m(h)$'dir ve $D^m(g)$ üniterdir (@prop:sutw-scalar-product). @ex:sutw-small gereğince $D^1(g) = g$'dir. @eq:sutw-torus-action gereğince $D^m(d(t))$, elemanları $e^{i(m-2j)t}$ olan köşegen bir matristir. $d(\alpha/2)\,r(\beta)\,d(\gamma/2)$ çarpımı için $a = e^{i(\alpha+\gamma)/2}\cos\frac\beta2$ ve $b = -e^{i(\alpha-\gamma)/2}\sin\frac\beta2$'dir. Demek ki her $g$, $0 \le \beta \le \pi$ ve gerçek $\alpha$ ve $\gamma$ ile bu biçimdedir. Bunlar $\rho(g)$'nin Euler açılarıdır (@ex:lhaa-euler ile karşılaştırın). O hâlde $D^m_{jk}(g) = e^{i(m-2j)\alpha/2}\,D^m_{jk}(r(\beta))\,e^{i(m-2k)\gamma/2}$'dir ve yalnızca $y$ ekseni çevresindeki $r(\beta)$ dönmeleri iş gerektirir.

::: theorem thm:sutw-wigner-formula (Elemanlar) {lean="none: the statement uses Wigner matrices, which this library has not defined yet"}
@eq:sutw-element içindeki $g$ için
$$ D^m_{jk}(g) = \sqrt{(m-j)!\,j!\,(m-k)!\,k!} \; \sum_s \frac{a^{m-k-s}\,(-\bar b)^s\,\bar a^{\,j-s}\,b^{k-j+s}}{(m-k-s)!\;s!\;(j-s)!\;(k-j+s)!} , $$ {#eq:sutw-wigner-formula}
burada $s$, hiçbir faktöriyelin argümanının negatif olmadığı tam sayıları dolaşır. $r(\beta)$ için $a = \cos\frac\beta2$ ve $b = -\sin\frac\beta2$ koyun.
:::

::: proof
$u = -z_1$ yazın. @eq:sutw-action gereğince $g$, $z_2$ yerine $az_2 - \bar bu$ ve $u$ yerine $bz_2 + \bar au$ koyar. Demek ki
$$ gp_k = \frac{(az_2 - \bar bu)^{m-k}(bz_2 + \bar au)^k}{\sqrt{(m-k)!\,k!}} . $$
$u$'yu birinci kuvvetin $s$ çarpanından ve ikincinin $j - s$ çarpanından alırız. Demek ki paydaki $z_2^{m-j}u^j$'nin katsayısı $\sum_s \binom{m-k}{s}\binom{k}{j-s}\,a^{m-k-s}(-\bar b)^s\,b^{k-j+s}\,\bar a^{\,j-s}$'dir. $z_2^{m-j}u^j = \sqrt{(m-j)!\,j!}\,p_j$ olduğundan bu, @eq:sutw-wigner-formula formülünü verir.
:::

$D^m(r(\beta))$ matrisleri gerçektir, dolayısıyla ortogonaldir. $90^\circ$ açılı dönme ve $m = 4$ için
$$ D^4\big( r(\tfrac\pi2) \big) = \begin{pmatrix} \frac14 & -\frac12 & \frac{\sqrt6}4 & -\frac12 & \frac14 \\ \frac12 & -\frac12 & 0 & \frac12 & -\frac12 \\ \frac{\sqrt6}4 & 0 & -\frac12 & 0 & \frac{\sqrt6}4 \\ \frac12 & \frac12 & 0 & -\frac12 & -\frac12 \\ \frac14 & \frac12 & \frac{\sqrt6}4 & \frac12 & \frac14 \end{pmatrix} . $$ {#eq:sutw-ninety}

## Ortadaki elemanlar

$l$ dereceli Legendre polinomu $P_l(x) = \frac{1}{2^l\,l!}\,\frac{d^l}{dx^l}(x^2 - 1)^l$'dir. Demek ki $P_0 = 1$, $P_1 = x$ ve $P_2 = \frac12(3x^2 - 1)$'dir.

::: proposition prop:sutw-middle (Ortadaki elemanlar) {lean="none: the statement uses Wigner matrices, which this library has not defined yet"}
1. $D^{2l}_{ll}(r(\beta)) = P_l(\cos\beta)$'dır.
2. $S^2$ üzerindeki $P_l(z)$ fonksiyonu $\mathcal{H}_l$'dedir ve bir çarpan farkıyla, $\mathcal{H}_l$'nin $z$ ekseni çevresindeki bütün dönmelerin koruduğu biricik elemanıdır.
:::

::: proof
*Madde 1.* $x = \cos\beta$ olsun; o zaman $\cos^2\frac\beta2 = \frac{1+x}2$ ve $\sin^2\frac\beta2 = \frac{1-x}2$'dir. $m = 2l$ ve $j = k = l$ için formül şudur:
$$ D^{2l}_{ll}(r(\beta)) = \frac{1}{2^l} \sum_{s=0}^l \binom ls^2 (x+1)^{l-s}(x-1)^s . $$
$(x-1)^l(x+1)^l$'nin $l$. türevi için çarpım kuralı, $P_l(x)$ için aynı toplamı verir.

*Madde 2.* $\mathbf{e}_3 = (0, 0, 1)$ olsun ve $j = 0, \dots, 2l$ için $f_j(\rho(g)\mathbf{e}_3) = \overline{D^{2l}_{jl}(g)}$ tanımlayın. $\mathbf{e}_3$'ü koruyan dönmeler $d(t)$'lerden gelir. Bunlar $p_l$ üzerinde $1$ ile etki eder, dolayısıyla $D^{2l}(g\,d(t))$'nin $l$ numaralı sütunu $D^{2l}(g)$'ninkidir ve $f_j$ iyi tanımlıdır. $h \in SU(2)$ için $D^{2l}(h^{-1}g) = D^{2l}(h)^*D^{2l}(g)$, dolayısıyla $hf_j = \sum_k D^{2l}_{kj}(h)f_k$'dir. O hâlde $p_j \mapsto f_j$, $V_{2l}$'den $S^2$ üzerindeki sürekli fonksiyonlara bir $G$-dönüşümüdür. $f_l(\mathbf{e}_3) = 1$ olduğundan $0$ değildir. Demek ki görüntüsü $V_{2l}$'ye izomorftur. @lem:sutw-orthogonal gereğince bu görüntü $k \ne l$ için $\mathcal{H}_k$'ye diktir ve @thm:sutw-harmonics gereğince $\mathcal{H}_l$'nin içindedir. $f_l$ fonksiyonu $p_l$'ye karşılık gelir, dolayısıyla $z$ ekseni çevresindeki dönmeler onu korur. $\alpha$ ve $\gamma$ açıları ortadaki bir elemanı değiştirmediğinden, 1. madde gereğince $z = \cos\beta$ yüksekliğindeki değeri $P_l(z)$'dir. $0$ ağırlığı $V_{2l}$'de bir kez bulunur, dolayısıyla bu biriciktir.
:::

::: example ex:sutw-ninety ($\mathcal{H}_2$ üzerinde $90^\circ$ açılı dönme)
$5 \times 5$ matrisin ortadaki elemanı $P_2(0) = -\frac12$'dir. Bunu polinomlarla kontrol ederiz. Dönme $2z^2 - x^2 - y^2$'yi $2x^2 - y^2 - z^2 = -\frac12(2z^2 - x^2 - y^2) + \frac32(x^2 - y^2)$'ye götürür. @fig:sutw-wigner elemanları bütün açılar için gösterir.
:::

::: figure fig:sutw-wigner {fig=g12-sutw-wigner width=1.0}
$0 \le \beta \le \pi$ için $D^4(r(\beta))$'nın elemanları. Sol: $k = 0, \dots, 4$ için $j = 0$ satırı. Sağ: ortadaki $j = 2$ satırı. Bunun $k = 2$ için elemanı $P_2(\cos\beta)$'dır ve $\beta = 90^\circ$'deki değeri $-\frac12$'dir (nokta). Kesikli eğriler $k = 3$ ve $k = 4$'e aittir. Sağda $k = 0$ ve $k = 4$ eğrileri aynıdır.
:::

::: pitfall pit:sutw-conventions (Başka kitaplardaki tablolar)
Basılı bir tabloyu kullanmadan önce onu $m = 1$ üzerinde test edin. Kitaplar, taban vektörlerinin sırasında ve işaretlerinde ve dönmenin yönünde farklılık gösterir. Her değişiklik $D^m$ yerine başka bir matris, çoğu kez de onun devriğini koyar.
:::

::: check chk:sutw-wigner
1. $D^2_{11}(r(\beta))$'yı @eq:sutw-wigner-formula ve @prop:sutw-middle ile hesaplayın.
2. $D^m(r(\beta))$'nın hangi elemanları $\beta = 0$'da $0$ değildir, hangileri $\beta = \pi$'de $0$ değildir?
3. $D^m(g)$ cinsinden $\chi_m(g)$ nedir? Bunu $m = 4$ ve $y$ ekseni çevresinde $90^\circ$ açılı dönme için test edin.
:::
