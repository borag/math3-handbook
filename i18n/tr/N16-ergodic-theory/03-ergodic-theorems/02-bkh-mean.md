---
title: "Ortalama ergodik teorem"
source: content/N16-ergodic-theory/03-ergodic-theorems/02-bkh-mean.md
source_hash: "b9adf132"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(\mu)$ uzayının $U_T f = f \circ T$ operatörü doğrusaldır ve normu korur; ayrıca $A_N f = \frac1N \sum_{n<N} U_T^n f$'dir. $L^2$ içinde yakınsaklık bundan fazlasını gerektirmez. $H$ bir Hilbert uzayı olsun ve $U : H \to H$, bütün $f$ için $\lVert Uf \rVert \le \lVert f \rVert$ olan doğrusal bir dönüşüm olsun. Böyle bir $U$'ya $H$'nin bir büzülmesi deriz ve burada da $A_N f = \frac1N \sum_{n=0}^{N-1} U^n f$ yazarız.

İki tür vektör kolaydır. $Uf = f$ ise $A_N f = f$ olur. $f = g - Ug$ ise toplam teleskopiktir ve
$$ A_N f = \frac{g - U^N g}{N} , \qquad \lVert A_N f \rVert \le \frac{2 \lVert g \rVert}{N} . $$ {#eq:bkh-telescope}
İspat, limitler de alındığında bu vektörlerin $H$'yi doldurduğunu gösterir. Bunun için, $\langle Uf, g \rangle = \langle f, U^*g \rangle$ eşitliğini sağlayan $U^*$ eşlenik operatörüne ihtiyacımız var.

::: lemma lem:bkh-fixed (Bir büzülmenin sabit kalan vektörleri)
$H$'nin bir $U$ büzülmesi ve $f \in H$ için ancak ve ancak $U^*f = f$ ise $Uf = f$ olur.
:::

::: proof
Eşlenik operatörün normu aynıdır, dolayısıyla o da bir büzülmedir. $Uf = f$ olsun. O zaman
$$ \lVert U^*f - f \rVert^2 = \lVert U^*f \rVert^2 - 2 \operatorname{Re} \langle f, U^*f \rangle + \lVert f \rVert^2 \le 2 \lVert f \rVert^2 - 2 \operatorname{Re} \langle Uf, f \rangle = 0 . $$
$U^{**} = U$ olduğundan, aynı akıl yürütme $U^*$ için karşıtı verir.
:::

::: theorem thm:bkh-von-neumann (Ortalama ergodik teorem)
$U$ bir $H$ Hilbert uzayının bir büzülmesi olsun ve $P$, kapalı $H^U = \{ f : Uf = f \}$ alt uzayı üzerine ortogonal izdüşüm olsun. O zaman her $f \in H$ için $\lVert A_N f - Pf \rVert \to 0$ olur. Yakınsama başlangıç anına göre düzgündür: bütün $M \ge 0$ ve $N \ge 1$ için
$$ \Big\lVert \frac1N \sum_{n=M}^{M+N-1} U^n f - Pf \Big\rVert \le \lVert A_N f - Pf \rVert . $$ {#eq:bkh-uniform}
:::

Bu, von Neumann'ın **ortalama ergodik teorem**idir (mean ergodic theorem).

::: proof
$R = \{ g - Ug : g \in H \}$ olsun. Bir $f$ vektörü ancak ve ancak bütün $g$ için $\langle g - Ug, f \rangle = \langle g, f - U^*f \rangle = 0$ ise, yani $U^*f = f$ ise $R$'ye ortogonaldir. @lem:bkh-fixed gereğince bu, $Uf = f$ demektir. Demek ki $R^\perp = H^U$ ve @prop:hilb-perp-perp gereğince $(H^U)^\perp = \overline{R}$ olur.

@thm:hilb-decomposition gereğince, $h \in \overline{R}$ olmak üzere $f = Pf + h$ yazabiliriz. O zaman $A_N f - Pf = A_N h$ olur. $\varepsilon > 0$ olsun ve $\lVert h - r \rVert \le \varepsilon$ olan bir $r \in R$ seçin. $A_N$ operatörü büzülmelerin bir ortalamasıdır, dolayısıyla $\lVert A_N h \rVert \le \varepsilon + \lVert A_N r \rVert$ olur ve @eq:bkh-telescope gereğince $A_N r \to 0$ olur. Demek ki her $\varepsilon > 0$ için $\limsup_N \lVert A_N h \rVert \le \varepsilon$'dur.

@eq:bkh-uniform içindeki vektör $U^M(A_N f - Pf)$'dir ve $U^M$ bir büzülmedir.
:::

@fig:bkh-mean, $\mathbb{R}^3$'ün bir dönmesi için bu ayrılışı gösterir.

::: figure fig:bkh-mean {fig=n16-bkh-mean width=0.9}
$\mathbb{R}^3$'ün $H^U$ ekseni çevresindeki bir $U$ dönmesi. $f$'nin yörüngesi bir çember üzerinde kalır. $A_N f$ ortalamaları $f$'den eksen üzerindeki $Pf$ izdüşümüne doğru ilerler.
:::

Bir sistem ve $U = U_T$ için sabit kalan vektörler $L^2$'deki değişmez fonksiyonlardır. @lem:bkh-invariant gereğince bunlar $L^2(X, \mathcal{I}, \mu)$'nün fonksiyonlarıdır ve bu uzay üzerine izdüşüm koşullu beklenen değerdir (@thm:cexp-l2-projection). Demek ki her $f \in L^2$ için $L^2$ içinde $A_N f \to \mathbb{E}[f \mid \mathcal{I}]$ olur. Dönüşümün tersinir olması gerekmez, çünkü $U_T$ her durumda bir büzülmedir.

::: corollary cor:bkh-lp ($L^p$ içinde ortalama ergodik teorem)
$1 \le p < \infty$ ve $f \in L^p(\mu)$ olsun. O zaman $\lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_p \to 0$ olur. Ergodik bir sistemde limit $\int f \, d\mu$'dür.
:::

İspat, $f$'yi bir $K$ yüksekliğinde keser ve sınırlı parça için $p = 2$ durumunu kullanır. Bu, çözümüyle birlikte @exr:bkh-lp alıştırmasıdır. Önerme $p = \infty$ için yanlıştır: ikiye katlama dönüşümü, $f = 1_{[1/2, 1)}$ ve her $N$ için $A_N f$ fonksiyonu, ölçüsü pozitif olan $[0, 2^{-N})$ aralığında $0$'dır, dolayısıyla $\lVert A_N f - \frac12 \rVert_\infty = \frac12$ olur.

## Sınırlı kalan toplamlar

@eq:bkh-telescope içindeki toplam $N$ ile büyümez. $L^2$ içinde bu, başka hiçbir fonksiyon için olmaz.

::: definition def:bkh-coboundary (Eş sınır)
Bir **sistemin eş sınırı** (coboundary of a system), ölçülebilir bir $h$ fonksiyonu için hemen her yerde $f = h \circ T - h$ olan bir $f$ fonksiyonudur. $L^2(\mu)$'de böyle bir $h$ varsa $f$'ye $L^2$ içinde bir eş sınır deriz.
:::

$f = h \circ T - h$ ise $S_N f = h \circ T^N - h$ olur.

::: proposition prop:bkh-coboundary ($L^2$ içinde sınırlı toplamlar)
$f \in L^2(\mu)$ olsun. $N \ge 1$ için $\lVert S_N f \rVert_2$ normları ancak ve ancak $f$, $L^2$ içinde bir eş sınır ise sınırlıdır.
:::

::: proof
$h \in L^2$ ile $f = h \circ T - h$ ise $\lVert S_N f \rVert_2 \le 2 \lVert h \rVert_2$ olur.

Tersine, bütün $N$ için $\lVert S_N f \rVert_2 \le C$ olsun ve $U = U_T$ yazalım. $H_0$, $f, Uf, U^2f, \dots$ fonksiyonlarının gerdiği uzayın kapanışı olsun. Bu, ayrılabilir bir Hilbert uzayıdır ve $U H_0 \subseteq H_0$'dır. $G_N = \frac1N \sum_{n=1}^{N} S_n f$ ortalamaları $H_0$'dadır ve normları en çok $C$'dir.

$u \mapsto \langle u, G_N \rangle$ dönüşümleri $H_0$'ın dual uzayında sınırlı bir dizidir. $H_0$ ayrılabilir olduğundan @prop:wtop-sequential, her $u \in H_0$ için $\langle u, G_{N_j} \rangle \to \varphi(u)$ olan bir $(N_j)$ alt dizisi ve sınırlı bir $\varphi$ doğrusal fonksiyoneli verir. @thm:hilb-riesz-frechet gereğince $\varphi(u) = \langle u, g \rangle$ olan bir $g \in H_0$ vardır. $V$, $U$'nun $H_0$'a kısıtlanışı olsun; $H_0$ üzerindeki eşlenik operatörü $V^*$ olsun. O zaman
$$ \langle u, U G_{N_j} \rangle = \langle V^*u, G_{N_j} \rangle \to \langle V^*u, g \rangle = \langle u, Ug \rangle . $$
Demek ki her $u \in H_0$ için $\langle u, G_{N_j} - U G_{N_j} \rangle \to \langle u, g - Ug \rangle$ olur. Öte yandan $U S_n f = S_{n+1} f - f$'dir ve bu yüzden
$$ G_N - U G_N = \frac1N \sum_{n=1}^{N} \big( S_n f - S_{n+1} f + f \big) = f - \frac{S_{N+1} f - f}{N} . $$
Son terimin normu en çok $\frac{C + \lVert f \rVert_2}{N}$'dir, dolayısıyla normda $G_N - U G_N \to f$ olur. İki limit aynıdır: $f = g - Ug$. $h = -g$ alın.
:::

::: example ex:bkh-interval (Bir dönmenin iyi saydığı bir aralık)
$R_\alpha$, irrasyonel bir $\alpha \in (0, 1)$ kadar dönme ve $x \in [0, 1)$ için $h(x) = x$ olsun. $x$'ten $R_\alpha x$'e giden adım $\alpha$ ekler; $x \ge 1 - \alpha$ ise ayrıca $1$ çıkarır. Demek ki $h \circ R_\alpha - h = \alpha - 1_{[1 - \alpha, 1)}$ olur. $J = [a, a + \alpha)$, çember üzerinde uzunluğu $\alpha$ olan yarı açık bir aralık olsun. Bu aralık, bir dönmeyle taşınmış $[1 - \alpha, 1)$ aralığıdır. Demek ki $J$'ye uğramalar şunu sağlar:
$$ \lvert S_N 1_J(x) - N\alpha \rvert < 1 \qquad \text{şunlar için: bütün } x \text{ ve bütün } N , $$ {#eq:bkh-interval}
çünkü sol taraf, bir $x'$ noktası için $\lvert h(x') - h(R_\alpha^N x') \rvert$'dir.
:::

Uzunluğu başka olan bir aralık için toplamlar başka türlü davranabilir. $\alpha = \frac{\sqrt5 - 1}{2}$ olsun ve $x = 0$'dan başlayın. Tablo, $J = [0, \ell)$ olmak üzere, $n \le N$ için $\lvert S_n 1_J(0) - n \, m(J) \rvert$ ifadesinin en büyük değerini verir.

| $\ell$ | $N = 10^2$ | $N = 10^4$ | $N = 10^6$ |
| --- | --- | --- | --- |
| $\alpha$ | $0.6099$ | $0.6180$ | $0.6180$ |
| $\frac12$ | $1.5$ | $2$ | $3$ |

Sonlu bir tablo ikinci satırın sınırsız olduğunu gösteremez. İki satırın farklı olduğunu gösterir.

::: check chk:bkh-mean
1. $U$, $\ell^2$ üzerinde $U(x_0, x_1, \dots) = (0, x_0, x_1, \dots)$ kaydırması olsun. $H^U$'yu ve $A_N f$'nin limitini bulun.
2. @lem:bkh-fixed ispatı $U$'nun bir büzülme olduğunu nerede kullanır? Satırları $(1, 1)$ ve $(0, 1)$ olan matrisi test edin.
3. İrrasyonel $\alpha$ ile $R_\alpha$ dönmesi için, $k \ne 0$ olan $e_k$, $L^2$ içinde bir eş sınır mıdır?
:::
