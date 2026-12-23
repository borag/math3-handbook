---
title: "Hemen her yerde düzenli"
source: content/N11-elliptic-equations/12-elliptic-systems/07-esy-partial.md
source_hash: "b9740026"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ölçeklenmiş enerji

$u \in H^1(U; \mathbb{R}^N)$ ve $B_r(x) \subset U$ olsun. Küçük yuvarlardaki enerjiyi şununla ölçeriz:
$$ E(x, r) = r^{2 - n} \int_{B_r(x)} |\nabla u|^2 \, dy . $$ {#eq:esy-scaled-energy}
Bu sayı uzunluk birimine bağlı değildir: $v(y) = u(x + ry)$ için $\int_{B_1} |\nabla v|^2 \, dy$'dir. Poincaré eşitsizliği gereğince, $u_{x,r}$, $u$'nun $B_r(x)$ üzerindeki ortalaması olmak üzere, $u - u_{x,r}$'nin karesinin ortalamasını sınırlar:
$$ \frac{1}{|B_r|} \int_{B_r(x)} |u - u_{x,r}|^2 \, dy \le C_P \, E(x, r) , \qquad C_P = C_P(n) . $$ {#eq:esy-poincare}
Kirpi için bütün $r$'lerde $E(0, r) = 8\pi$'dir. Bütün öteki noktalarda $E(x, r) \to 0$'dır. Genel tablo budur. $E(x, r)$, *bir tek* yarıçap için küçükse yarıçapın bir kuvveti gibi $0$'a yakınsar ve yalnızca küçük bir küme üzerinde $0$'dan uzak kalabilir.

Bu kısımda $A(x, z)$, $x \in U$'ya ve $z \in \mathbb{R}^N$'ye bağlıdır. $a_0$ ile Legendre koşulunu, $a_1$ sınırını ve katsayıların $U \times \mathbb{R}^N$ üzerinde düzgün sürekli olduğunu varsayarız. O zaman $t \to 0$ iken $\chi(t) \to 0$ olan artan içbükey bir $\chi \colon [0, \infty) \to [0, 2 a_1]$ fonksiyonu vardır ve
$$ |A(x, z) - A(y, w)| \le \chi \big( |x - y|^2 + |z - w|^2 \big) . $$ {#eq:esy-modulus}
Onu bulmak için $\chi_0(t)$, $|x - y|^2 + |z - w|^2 \le t$ olan bütün nokta çiftleri üzerinden sol tarafın supremumu olsun. $\chi_0$ artar, en çok $2 a_1$'dir ve $t \to 0$ iken $0$'a yakınsar. $\chi$, $\alpha, \beta \ge 0$ olan ve $\chi_0$'ın üstünde bulunan bütün $\alpha + \beta t$ fonksiyonlarının infimumu olsun. $[0, \delta]$ üzerinde $\chi_0 \le \alpha$ ise $\alpha + \frac{2 a_1}{\delta} t$ bunlardan biridir. Demek ki $\chi(t) \to 0$'dır.

## Küçük enerji yeterlidir

::: lemma lem:esy-meyers (Sistemler için daha yüksek integrallenebilirlik)
$A$, $B_R$ üzerinde ölçülebilir olsun ve $a_0$, $a_1$ sabitleriyle Legendre koşulunu sağlasın. Yalnızca $n$, $N$, $a_0$ ve $a_1$'e bağlı öyle $p > 2$ ve $C$ vardır ki $B_R$'de $\operatorname{div}(A \nabla u) = 0$'ın her $u \in H^1(B_R; \mathbb{R}^N)$ zayıf çözümü için
$$ \Big( \frac{1}{|B_{R/2}|} \int_{B_{R/2}} |\nabla u|^p \, dx \Big)^{1/p} \le C \Big( \frac{1}{|B_R|} \int_{B_R} |\nabla u|^2 \, dx \Big)^{1/2} . $$ {#eq:esy-meyers}
:::

::: proof
@thm:ecz-meyers için olduğu gibi $R = 1$ alabiliriz. Bir $B_{2r}(x) \subset B_1$ yuvarı için, $m$, $u$'nun $B_{2r}(x)$ üzerindeki ortalaması olmak üzere, @lem:esy-caccioppoli (a)'yı kullanın. Sonra her bileşene $s = \frac{2n}{n+2}$ ile @cor:esm-sobolev-poincare sonucunu uygulayın. Elde edilen, $f = 0$ ile @eq:ecz-meyers-reverse ters Hölder eşitsizliğidir ve $g = |\nabla u|^s$, $q = \frac2s$ ve $h = 0$ için @lem:ecz-gehring iddiayı verir.
:::

::: lemma lem:esy-small-energy (Küçük enerji azalır)
$A(x, z)$ yukarıdaki gibi olsun, $u \in H^1(U; \mathbb{R}^N)$, $U$'da $\operatorname{div}(A(x, u) \nabla u) = 0$'ın bir zayıf çözümü olsun ve $0 < \gamma < 1$ olsun. Yalnızca $n$, $N$, $a_0$, $a_1$, $\chi$ ve $\gamma$'ya bağlı, şu özelliği taşıyan $\varepsilon > 0$, $R_0 \in (0, 1]$ ve $C$ vardır. $B_R(x_0) \subset U$, $R \le R_0$ ve $E(x_0, R) \le \varepsilon$ ise
$$ E(x_0, r) \le C \Big( \frac rR \Big)^{2\gamma} E(x_0, R) \qquad \text{şunun için: } 0 < r \le R . $$ {#eq:esy-small-energy}
:::

*Plan.* Katsayıları $x_0$'da ve $u$'nun ortalama değerinde dondurun. Hata yalnızca $u$'nun ortalamasından uzak olduğu yerde büyüktür ve @eq:esy-poincare gereğince bu, yuvarın yalnızca küçük bir parçasında olur. Karesi integrallenebilir bir fonksiyonun bütün enerjisi yine de orada olabilirdi. Ama $|\nabla u|$, $p > 2$ ile $L^p$'dedir ve bu onu dışlar.

::: proof
Bütün yuvarların merkezi $x_0$'dır ve $E(r) = E(x_0, r)$'dir. $\tilde A(x) = A(x, u(x))$ katsayıları ölçülebilirdir. $m$, $u$'nun $B_R$ üzerindeki ortalaması ve $A_0 = A(x_0, m)$ olsun. O zaman $F = (A_0 - \tilde A) \nabla u$ ile $-\operatorname{div}(A_0 \nabla u) = -\operatorname{div} F$'dir.

*Hata.* $g(x) = |x - x_0|^2 + |u(x) - m|^2$ olsun. @eq:esy-modulus gereğince $|F| \le \chi(g) |\nabla u|$'dur. $p$'yi @lem:esy-meyers lemmasından alın. $\frac p2$ ve $\frac{p}{p-2}$ üsleriyle Hölder eşitsizliği gereğince
$$ \int_{B_{R/2}} |F|^2 \, dx \le \Big( \int_{B_{R/2}} |\nabla u|^p \, dx \Big)^{\frac2p} \Big( \int_{B_{R/2}} \chi(g)^{\frac{2p}{p-2}} \, dx \Big)^{\frac{p-2}{p}} . $$
@eq:esy-meyers gereğince birinci çarpan en çok $C R^{n (\frac2p - 1)} \int_{B_R} |\nabla u|^2 \, dx$'tir. İkinci çarpanda $\chi^{\frac{2p}{p-2}} \le C \chi$'dir, çünkü $\chi \le 2 a_1$'dir ve üs $1$'in üstündedir. $\chi$ fonksiyonu içbükeydir ve $x \ne x_0$ için $g > 0$'dır. $-\chi$ için Jensen eşitsizliği (@prop:lsp-jensen) ve @eq:esy-poincare gereğince
$$ \frac{1}{|B_R|} \int_{B_R} \chi(g) \, dx \le \chi \Big( \frac{1}{|B_R|} \int_{B_R} g \, dx \Big) \le \chi \big( R^2 + C_P E(R) \big) . $$
$R$'nin kuvvetleri sadeleşir. $\kappa = \chi \big( R^2 + C_P E(R) \big)^{\frac{p-2}{p}}$ ile
$$ \int_{B_{R/2}} |F|^2 \, dx \le C \kappa \int_{B_R} |\nabla u|^2 \, dx . $$ {#eq:esy-small-error}
*Tek bir adım.* $B_{R/2}$ üzerinde @eq:esy-comparison-size ve @eq:esy-small-error gereğince şunu sağlayan bir $K \ge 1$ sabiti vardır:
$$ \int_{B_r} |\nabla u|^2 \, dx \le K \Big( \Big( \frac rR \Big)^n + \kappa \Big) \int_{B_R} |\nabla u|^2 \, dx \qquad \text{şunun için: } r \le R . $$
$r > \frac R2$ için bu, $K \ge 2^n$ ise aşikârdır. $r = \tau R$ ile $r^{2-n}$ ile çarpın: $E(\tau R) \le K ( \tau^2 + \tau^{2-n} \kappa ) \, E(R)$. Önce $2K \tau^2 \le \tau^{2\gamma}$ olan bir $\tau \in (0, \frac12)$ seçin. $\gamma < 1$ olduğu için bu olanaklıdır. Sonra $\varepsilon$ ve $R_0$'ı, $\chi(R_0^2 + C_P \varepsilon)^{\frac{p-2}{p}} \le \tau^n$ olacak kadar küçük seçin. Şimdi $E(R) \le \varepsilon$ ve $R \le R_0$ şunu gerektirir:
$$ E(\tau R) \le 2 K \tau^2 E(R) \le \tau^{2\gamma} E(R) . $$
*Bütün yarıçaplar.* Sağ taraf yine en çok $\varepsilon$'dur. Demek ki adımı $\tau R$, $\tau^2 R$ ve böylece sonrakiler için tekrarlayabiliriz ve $E(\tau^k R) \le \tau^{2\gamma k} E(R)$'dir. $\tau^{k+1} R < r \le \tau^k R$ için $E(r) \le \tau^{2 - n} E(\tau^k R) \le \tau^{2 - n - 2\gamma} (\frac rR)^{2\gamma} E(R)$'dir.
:::

## Yoğunluğun büyük olduğu küme

::: lemma lem:esy-density-set (Yoğunluğun büyük olduğu küme)
$g \in L^1(U)$ negatif olmasın ve $0 \le s < n$ olsun. O zaman
$$ S = \Big\{ x \in U : \limsup_{r \to 0} \, r^{-s} \int_{B_r(x)} g \, dy > 0 \Big\} \qquad \text{şunu sağlar:} \quad \mathcal{H}^s(S) = 0 . $$ {#eq:esy-density-set}
:::

Burada $\mathcal{H}^s$, N6'nın [[hausdorff-measure|Hausdorff ölçüsüdür]]. $s = 0$ için $S$ kümesi boştur.

::: proof
$g$'yi $0$ ile $\mathbb{R}^n$'ye genişletin. $\eta > 0$ için $S_\eta$, üst limitin $\eta$'nın üstünde olduğu noktaların kümesi olsun. Lebesgue teoremi (@thm:ldiff-lebesgue-differentiation) gereğince hemen hemen her $x$ için integral, küçük $r$ için en çok $C_x r^n$'dir. $s < n$ olduğundan bu noktalar $S$'de değildir. Demek ki $|S_\eta| = 0$'dır.

$\delta, \kappa > 0$ olsun. $|S_\eta| = 0$ olduğundan $S_\eta \subset V \subset U$ ve $\int_V g \, dx < \kappa$ olan bir $V$ açık kümesi vardır. Her $x \in S_\eta$ için $10 r \le \delta$ ve $\int_{B_r(x)} g \, dy > \eta r^s$ olan bir $B_r(x) \subset V$ yuvarı vardır. Vitali lemması (@thm:ldiff-vitali-lemma teoreminin 2. maddesi) gereğince bu yuvarlardan sayılabilir sayıda $B_{r_k}(x_k)$ ayrıktır ve $B_{5 r_k}(x_k)$ yuvarları $S_\eta$'yı örter. Demek ki
$$ \mathcal{H}^s_\delta(S_\eta) \le \sum_k (10 r_k)^s \le \frac{10^s}{\eta} \sum_k \int_{B_{r_k}(x_k)} g \, dy \le \frac{10^s}{\eta} \int_V g \, dy \le \frac{10^s \kappa}{\eta} . $$
Önce $\kappa \to 0$, sonra $\delta \to 0$ alın: $\mathcal{H}^s(S_\eta) = 0$. $S$ kümesi, $j = 1, 2, \dots$ için $S_{1/j}$ kümelerinin birleşimidir.
:::

## Teorem

::: theorem thm:esy-partial (Kısmi düzenlilik)
$U \subset \mathbb{R}^n$ açık olsun. $A(x, z)$, $a_0$ ile Legendre koşulunu sağlasın ve katsayıları $U \times \mathbb{R}^N$ üzerinde sınırlı ve düzgün sürekli olsun. $u \in H^1(U; \mathbb{R}^N)$, $U$'da $\operatorname{div}(A(x, u) \nabla u) = 0$'ın bir zayıf çözümü olsun ve şöyle tanımlayın:
$$ S = \Big\{ x \in U : \limsup_{r \to 0} \, r^{2 - n} \int_{B_r(x)} |\nabla u|^2 \, dy > 0 \Big\} . $$ {#eq:esy-singular-set}
O zaman $S$, $U$'da kapalıdır ve $\mathcal{H}^{n-2}(S) = 0$'dır. Sıfır ölçülü bir küme üzerinde değiştirildikten sonra $u$, $U \setminus S$'nin her kompakt alt kümesi üzerinde, her $\gamma < 1$ üssüyle Hölder süreklidir.
:::

::: proof
*Büyüklük.* Bu, $g = |\nabla u|^2$ ve $s = n - 2$ ile @lem:esy-density-set lemmasıdır.

*Geri kalanı.* $x_0 \in U \setminus S$ ve $0 < \gamma < 1$ olsun ve $\varepsilon$ ile $R_0$'ı @lem:esy-small-energy lemmasından alın. $E(x_0, r) \to 0$ olduğundan $\bar B_R(x_0) \subset U$ ve $E(x_0, R) < \varepsilon$ olan bir $R \le R_0$ vardır. Sabit tutulan $R$ için $|\nabla u|^2$'nin $B_R(y)$ üzerindeki integrali, @thm:mct-dominated gereğince, $y$'ye göre süreklidir. Demek ki bütün $y \in B_\rho(x_0)$'lar için $B_R(y) \subset U$ ve $E(y, R) < \varepsilon$ olacak biçimde bir $\rho > 0$ vardır. Lemma şunu verir:
$$ E(y, r) \le C \varepsilon \Big( \frac rR \Big)^{2\gamma} \qquad \text{şunların hepsi için: } y \in B_\rho(x_0) , \ 0 < r \le R . $$
Özel olarak $B_\rho(x_0)$'ın hiçbir noktası $S$'de değildir, dolayısıyla $S$, $U$'da kapalıdır. @eq:esy-poincare gereğince
$$ \int_{B_r(y)} |u - u_{y,r}|^2 \, dx \le \omega_n r^n \, C_P \, E(y, r) \le C \varepsilon R^{-2\gamma} \, r^{n + 2\gamma} . $$
Bu, $V = B_\rho(x_0)$ ile, her bileşen için @thm:esc-campanato teoreminin varsayımıdır. Demek ki $u$, $x_0$'ın yakınında $\gamma$ üssüyle Hölder süreklidir. $U \setminus S$'nin kompakt bir alt kümesi böyle sonlu sayıda yuvarla örtülür.
:::

Bu tür bir sonucun adı **kısmi düzenlilik**tir (partial regularity): çözüm, küçük olan kapalı bir kümenin dışında düzenlidir. $S$ kümesi, $u$'nun **tekil küme**sidir (singular set). Aynı zamanda, $u$'nun sürekli olduğu hiçbir komşuluğu bulunmayan noktaların kümesidir. Gerçekten de $u$, $x$'in yakınında sürekliyse $m = u(x)$ ile @lem:esy-caccioppoli (a), $E(x, r) \le C \sup_{B_{2r}(x)} |u - u(x)|^2 \to 0$ verir. @fig:esy-density düzenli ve tekil noktaları karşılaştırıyor.

::: figure fig:esy-density {fig=n11-esy-density width=0.95}
$n = 3$ için ölçeklenmiş enerji, logaritmik eksenlerde. (a) $\frac{x}{|x|}$ kirpisi: tekil noktada bütün $r$'ler için $E(0, r) = 8\pi$'dir ve $|x| = 1$ olan bir $x$ noktasında $r^2$ gibi düşer. (b) De Giorgi'nin $x |x|^{-\gamma}$ alanı, $0$'da: burada $E(0, r) = 34.86 \, r^{2 - 2\gamma}$, $r \to 0$ iken büyür.
:::

Kirpi için $S = \{0\}$'dır ve $n \ge 3$ için $\mathcal{H}^{n-2}(\{0\}) = 0$'dır. De Giorgi'nin alanı için de $S = \{0\}$'dır, ama teorem onun sistemini kapsamaz, çünkü $A(x)$ sürekli değildir. Katsayıları sürekli olan doğrusal bir sistem için $g$'de $u$'lu bir terim yoktur, $\kappa$'nın küçüklüğü yalnızca $R$ üzerine bir koşuldur ve $S$ boştur.

::: remark rem:esy-partial-better (İyileştirmeler)
1. $u$ sınırlıysa, sınırlı $U$ ile, $A$'nın $\bar U \times \mathbb{R}^N$ üzerinde sürekli olması yeterlidir. $A$'nın büyük $|z|$ için değerlerinin hiçbir rolü yoktur.
2. Katsayılar $x$ ve $z$'ye göre Hölder sürekliyse $A(x, u(x))$, $U \setminus S$'nin kompakt alt kümeleri üzerinde Hölder süreklidir. @thm:esy-linear gereğince $\nabla u$ orada Hölder süreklidir. $A$ pürüzsüzse $u$, $U \setminus S$'de adım adım pürüzsüzdür.
3. Küme, teoremin söylediğinden biraz daha küçüktür. @lem:esy-meyers lemmasındaki $p$ için Hölder eşitsizliği $E(x, r) \le C \big( r^{p - n} \int_{B_r(x)} |\nabla u|^p \, dy \big)^{2/p}$ verir ve $|\nabla u|^p$ kompakt alt kümeler üzerinde integrallenebilirdir. $p < n$ ise @lem:esy-density-set gereğince $\mathcal{H}^{n-p}(S) = 0$'dır. $p \ge n$ ise $S$ boştur.
:::

::: check chk:esy-partial
1. $n = 3$ olsun. $S$, uzunluğu $1$ olan bir eğri olabilir mi? Boyutu $\frac12$ olan bir Cantor kümesi olabilir mi?
2. Sabit bir $M$ matrisiyle $u(x) = Mx$ için $E(0, r)$'yi hesaplayın.
3. @lem:esy-small-energy lemmasının ispatı $p > 2$'yi nerede kullanır?
4. Neden $A$'nın $z$'ye göre yalnızca sürekliliğine değil, düzgün sürekliliğine ihtiyacımız vardır?
:::
