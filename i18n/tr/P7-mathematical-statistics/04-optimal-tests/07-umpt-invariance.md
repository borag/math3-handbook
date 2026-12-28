---
title: Bir simetriye uyan testler
source: content/P7-mathematical-statistics/04-optimal-tests/07-umpt-invariance.md
source_hash: "186b3b65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yansız testler üzerine teorem tek bir $\theta$ sayısı hakkındadır. P2'nin F testi birkaç ortalamanın eşit olup olmadığını sorar. Bu problemin bir simetrisi vardır: veriyi uygun biçimde döndürür, öteler ya da yeniden ölçeklersek problem değişmez.

## Değişmez testler

Bir $G$ grubu, $\mathcal{X}$ örnek uzayı üzerinde ölçülebilir $x \mapsto g x$ dönüşümleriyle etki etsin. İki koşul altında *test probleminin değişmez* olduğunu söyleriz. Her $g$ ve her $\theta$ için, $g X$'in $P_\theta$ altındaki dağılımı yine modelin bir $P_{\bar g \theta}$ dağılımıdır. Ayrıca $\bar g$, $\Theta_0$'ı $\Theta_0$'ın ve $\Theta_1$'i $\Theta_1$'in üzerine gönderir. O zaman bir karar birimlerle değişmemelidir: farklı birimler kullanan iki kişi aynı karara varmalıdır. Bir $x$ noktasının *yörüngesi*, $g \in G$ olan bütün $g x$ noktalarının kümesidir.

::: definition def:umpt-invariant (Değişmez testler ve maksimal değişmezler)
Bütün $x$ ve bütün $g$ için $\phi(g x) = \phi(x)$ ise teste **değişmez test** (invariant test) denir. $\mathcal{X}$ üzerinde ölçülebilir bir $M$ dönüşümüne, $M(x) = M(x')$ eşitliği ancak ve ancak $x$ ve $x'$, $G$'nin aynı yörüngesi üzerinde ise geçerliyse, **maksimal değişmez** (maximal invariant) denir.
:::

::: proposition prop:umpt-maximal-invariant (Maksimal değişmezden testler) {lean="none: Mathlib has group actions and orbits, but no invariant tests"}
$M : \mathcal{X} \to \mathcal{Y}$, değişmez bir test problemi için bir maksimal değişmez olsun.

1. Bir $\phi$ testi ancak ve ancak $M(\mathcal{X})$ üzerindeki bir $\psi$ fonksiyonu için $\phi = \psi \circ M$ ise değişmezdir.
2. Her $x \in \mathcal{X}$ için $s(M(x))$, $x$'in yörüngesi üzerinde olacak biçimde ölçülebilir bir $s : \mathcal{Y} \to \mathcal{X}$ bulunduğunu varsayın. O zaman $\psi$ ölçülebilir ve $\mathcal{Y}$'nin tamamı üzerinde tanımlı seçilebilir.
3. $M(X)$'in dağılımı $\theta$ ve $\bar g \theta$ için aynıdır.
:::

::: proof
*Madde 1.* $\psi \circ M$ fonksiyonu yörüngeler üzerinde sabittir. $\phi$ yörüngeler üzerinde sabitse $\psi(M(x)) = \phi(x)$ olsun. Bu iyi tanımlıdır, çünkü $M$'nin eşit değerleri aynı yörünge demektir. *Madde 2.* $\psi = \phi \circ s$ fonksiyonu ölçülebilirdir ve $\psi(M(x)) = \phi(s(M(x))) = \phi(x)$'tir. *Madde 3.* $M(gX) = M(X)$'tir ve $X$'in dağılımı $P_\theta$ ise $gX$'in dağılımı $P_{\bar g \theta}$'dır.
:::

$s$ dönüşümü her yörünge üzerinde bir nokta seçer. $\mathbb{R}^n$'nin $x \mapsto x + c \mathbf{1}$ ötelemeleri için bir maksimal değişmez, $s(y) = (0, y_1, \ldots, y_{n - 1})$ ile, $M(x) = (x_2 - x_1, \ldots, x_n - x_1)$'dir. Seçim yalnızca, bütün $g$'lerin kendisine gönderdiği bir sıfır kümesinin dışında yapılabiliyorsa önce bu kümeyi çıkarın. $\phi(gx) = \phi(x)$ denklemi *bütün* $x$'ler için istenir. Yalnızca hemen her $x$ için, $g$'ye bağlı bir sıfır kümesiyle geçerliyse madde 1 kullanılamaz.

Madde 3 gereğince $M$'nin dağılımı yalnızca parametrenin yörüngesine bağlıdır. Sık sık geriye tek bir sayı kalır ve monoton bir olabilirlik oranı bir en iyi testi verir.

## F testi

$Y$'nin dağılımı $N(\mu, \sigma^2 \mathbf{1}_n)$ olsun; burada $\mu$, $\mathbb{R}^n$'nin boyutu $p$ olan bir $V$ doğrusal alt uzayındadır ve $\sigma > 0$ bilinmez (@def:nlm-normal-linear-model). Hipotez, boyutu $p - q$ olan bir $V_0 \subset V$ doğrusal alt uzayı için $\mu \in V_0$ olduğunu söyler. $q \ge 1$ ve $p < n$ olsun. $Z_1$, $Z_2$ ve $Z_3$, $Y$'nin sırasıyla $V$'nin $V_0$'a ortogonal olan parçasına, $V_0$'a ve $V$'ye ortogonal olan uzaya ortogonal izdüşümleri olsun. @thm:nlm-f-test içindeki F istatistiği şudur:
$$ F = \frac{\lvert Z_1 \rvert^2 / q}{\lvert Z_3 \rvert^2/(n - p)} . $$ {#eq:umpt-f}

$G$, $c > 0$, $b \in V_0$ ve $V$'yi $V$'nin, $V_0$'ı $V_0$'ın üzerine gönderen bir ortogonal $K$ matrisi ile bütün $y \mapsto c K y + b$ dönüşümlerinin grubu olsun. $\mu$'yü $c K \mu + b$'ye ve $\sigma$'yı $c \sigma$'ya dönüştürür, bu yüzden problem değişmezdir. @fig:umpt-orbits en küçük durumda üç yörünge gösteriyor.

::: figure fig:umpt-orbits {fig=p7-umpt-orbits width=0.62}
$q = 1$ ve $n - p = 1$ için $(Z_1, Z_3)$ düzleminde yörüngeler. Grup düzlemi yeniden ölçekler ve iki eksende yansıtır. Üç yörüngenin her biri, $0$'dan geçen bir doğru çiftidir, $0$ noktası olmadan. Kesikli, noktalı ve düz doğrular $F = 0.25$, $1$ ve $4$'e karşılık gelir. $F > 4$ için reddeden test açık renkli bölgede reddeder.
:::

::: lemma lem:umpt-noncentral-mlr (Merkezî olmayan F dağılımlarının monoton oranı vardır) {lean="none: Mathlib has no F laws"}
$q, m \ge 1$ olsun. $F(q, m, \lambda)$, $\lambda \ge 0$ dağılımlarının monoton olabilirlik oranı vardır: $\lambda < \lambda'$ için yoğunlukların oranı $(0, \infty)$ üzerinde kesin artandır.
:::

::: proof
$f$'nin dağılımı, @def:nlm-noncentral-chi-squared içindeki $F(q, m, \lambda)$ olsun. @prop:nlm-noncentral-mean gereğince pay bir karışımdır: $J$, ortalaması $\lambda/2$ olan Poisson dağılımlıysa, $J = j$ verildiğinde pay $\chi^2_{q + 2j}$'nin $q$'ya bölümüdür. Demek ki $J = j$ verildiğinde $y = \frac{q f}{q f + m}$ değişkeninin dağılımı, parametreleri $\frac q2 + j$ ve $\frac m2$ olan beta dağılımıdır. Yoğunluğu şudur:
$$ e^{-\lambda/2} \, y^{q/2 - 1} (1 - y)^{m/2 - 1} \sum_{j = 0}^\infty b_j \lambda^j y^j , \qquad b_j = \frac{\Gamma(\frac{q + m}{2} + j)}{2^j \, j! \; \Gamma(\frac q2 + j) \, \Gamma(\frac m2)} > 0 . $$
Seri bütün $y$'ler için yakınsar. Demek ki $\lambda'$ ve $\lambda$ için oran, bir sabit çarpı $r(y) = \sum_j b_j \lambda'^j y^j \big/ \sum_j b_j \lambda^j y^j$'dir. $\lambda = 0$ için payda $b_0$'dır ve $r$ kesin artandır. $\lambda > 0$ olsun. O zaman $r(y) = E_y (\lambda'/\lambda)^J$'dir; burada $J$'nin olasılıkları artık $b_j \lambda^j y^j$ ile orantılıdır. $y < y'$ için $g(j)$, $j$'nin $y'$ ve $y$ için olasılıklarının oranı olsun. Bu, bir sabit çarpı $(y'/y)^j$'dir, bu yüzden $j$'ye göre kesin artandır ve $r(y') - r(y)$, $g(J)$ ve $(\lambda'/\lambda)^J$'nin $y$ için kovaryansıdır. @eq:umpt-two-copies gereğince pozitiftir. Son olarak $y$, $f$'nin kesin artan bir fonksiyonudur ve değişken değiştirmesinden gelen çarpanlar oranda birbirini götürür.
:::

::: theorem thm:umpt-f-test (F testi en iyi değişmez testtir) {lean="none: Mathlib has no F laws and no normal linear model"}
$0 < \alpha < 1$, $q \ge 1$ ve $p < n$ olsun. $\mu \in V_0$'ı $F > F_{q, n - p, \alpha}$ için reddeden test, $G$ altında değişmez olan bütün testler arasında $\alpha$ düzeyinde UMP'dir.
:::

::: proof
*Maksimal değişmez.* $Z_3 \ne 0$ ise $M(y) = F$, $Z_3 = 0 \ne Z_1$ ise $M(y) = \infty$ ve $Z_1 = Z_3 = 0$ ise $M(y) = -1$ olsun. Grup $\lvert Z_1 \rvert$ ve $\lvert Z_3 \rvert$'ü aynı $c$ sayısıyla çarpar, bu yüzden $M$ değişmezdir. İzdüşümleri $Z_i$ ve $Z_i'$ olan $y$ ve $y'$ için $M(y) = M(y')$ olsun. O zaman bir $c > 0$ için $\lvert Z_1' \rvert = c \lvert Z_1 \rvert$ ve $\lvert Z_3' \rvert = c \lvert Z_3 \rvert$'tür. $V_0$ üzerinde birim dönüşüm olan ve, her biri kendi alt uzayının içinde kalmak üzere, $c Z_1$'i $Z_1'$'ne ve $c Z_3$'ü $Z_3'$'ne gönderen ortogonal bir $K$ matrisi vardır. $b = Z_2' - c Z_2$ ile $c K y + b = y'$ elde ederiz. Demek ki $M$ bir maksimal değişmezdir.

*Bir noktanın seçimi.* $e_1$ ve $e_3$, $Z_1$ ve $Z_3$'ün alt uzaylarında sabit birim vektörler olsun. $0 \le f < \infty$ için $s(f) = \sqrt{q f/(n - p)} \, e_1 + e_3$, ayrıca $s(\infty) = e_1$ ve $s(-1) = 0$ olsun. Bu dönüşüm ölçülebilirdir ve $M(s(f)) = f$'dir. @prop:umpt-maximal-invariant gereğince her değişmez test, ölçülebilir bir $\psi$ ile $\psi(M)$ biçimindedir.

*En iyi test.* Hemen hemen kesin olarak $Z_3 \ne 0$'dır. Demek ki $M = F$'nin dağılımı, $P_0$, $V_0$'a izdüşüm ve $\lambda = \lvert \mu - P_0 \mu \rvert^2/\sigma^2$ olmak üzere, $F(q, n - p, \lambda)$'dır. Hipotez $\lambda = 0$'dır. @lem:umpt-noncentral-mlr ve @thm:hyt-karlin-rubin gereğince büyük $F$ için reddeden test, yalnızca $F$'yi kullanan bütün testler arasında UMP'dir.
:::

$q = 1$ için bu, iki yönlü t testidir ve @prop:umpt-t önermesininkine benzer bir ispatla UMPU'dur da. $q \ge 2$ için teorem onu yalnızca değişmez testlerle karşılaştırır.

::: example ex:umpt-batches (Partiler farklı mı?)
Bir boyar maddenin beşer numuneli altı partisi, partiler arasında $11271.5$ ve partilerin içinde $2451.25$ kareler ortalamasını verir. Bunlar @sec:unbi-random-effects kısmındaki verilerdir [@davies1972]. $X_{ij} = m + A_i + \varepsilon_{ij}$ modelinde bütün $A_i$'lerin dağılımı $N(0, \sigma_A^2)$ ve bütün $\varepsilon_{ij}$'lerin dağılımı $N(0, \sigma^2)$'dir ve hepsi bağımsızdır. Parti ortalamaları birbirinden bağımsızdır, varyansları $\sigma_A^2 + \sigma^2/5$'tir ve partilerin içindeki değişimden de bağımsızdırlar. Demek ki $F = 4.60$ olan F testi kesindir: $F \big/ (1 + 5 \sigma_A^2/\sigma^2)$'nin dağılımı $F_{5, 24}$'tür. $\sigma_A = 0$ için $4.60$ ya da daha büyük bir değerin olasılığı $0.0044$'tür. $0.05$ büyüklüğü için kesim noktası $2.621$'dir. İki varyans eşitse güç $P(F_{5, 24} > 2.621/6) = 0.818$'dir. Bu, @thm:umpt-f-test teoreminin modeli değildir ve testin burada en iyi olduğunu öne sürmüyoruz.
:::

## Hunt ve Stein

Yalnızca değişmez testlerle bir şey kaybeder miyiz? Bir testi en küçük gücüyle yargılarsak, bazı gruplar için kaybetmeyiz. $G$ grubu yerel kompakt olsun ve tam, ayrılabilir bir metriği bulunsun. Haar ölçüsü pozitif olan öyle kompakt $A_1, A_2, \ldots$ kümeleri varsa ki her $g \in G$ için $A_k$'nin $g A_k$ içinde kalan payı $1$'e yakınsar, gruba *amenabl* denir. $[-k, k]$ aralıkları bunu $\mathbb{R}$'nin ötelemeleri için gösterir. Kompakt gruplar ve değişmeli gruplar amenabldır, ama $d \ge 2$ için bütün tersinir $d \times d$ matrislerin grubu amenabl değildir [@perezortiz2024].

::: theorem thm:umpt-hunt-stein (Hunt ve Stein, [@orbanz2024] kaynağından, yalnızca ifade) {lean="none: stated here without a proof"}
$G$ grubu amenabl olsun ve bir Öklid uzayında bir Borel kümesi olan veri üzerinde, $(g, x) \mapsto g x$ ölçülebilir olacak biçimde etki etsin. $\{P_\theta : \theta \in \Theta_0\}$ ve $\{P_\theta : \theta \in \Theta_1\}$ dağılım kümelerinin her biri $G$ tarafından kendi üzerine gönderilsin. Bütün bu dağılımların, $G$'nin değiştirmediği σ-sonlu bir $\mu$ ölçüsüne göre yoğunlukları olduğunu varsayın. Bir testin $\inf_{\theta \in \Theta_1} E_\theta \phi$ değeri, $\alpha$ düzeyindeki bütün testler arasında en büyük olsun. O zaman aynı özelliği taşıyan ve her $g \in G$ için, $\mu$'ye göre hemen her $x$ için $\phi'(gx) = \phi'(x)$ olan bir $\phi'$ testi vardır.
:::

@exr:umpt-hunt-stein teoremi bir doğru boyunca ötelemeler için, $\phi(gx)$'in gittikçe büyüyen $g$ kümeleri üzerindeki ortalamalarıyla ispatlar. F testinin grubu amenabldır: iki değişmeli gruptan, yani $V_0$ ile ötelemelerden ve $c > 0$ ölçeklerinden, ve dönmelerle yansımaların kompakt bir grubundan kurulur. $\lvert Z_3 \rvert^{-n} \, dy$ ölçüsü σ-sonludur, grup altında değişmez ve modelin bütün dağılımlarının ona göre yoğunlukları vardır. Demek ki teorem şu ifadeye götürür [@lehmann2009]: $\alpha$ düzeyindeki hiçbir testin, $\lambda \ge \delta$ olan alternatifler üzerindeki en küçük gücü F testininkinden büyük değildir. Bunu ispatlamıyoruz. İki adım daha gerekir: bir en iyi testin var olması ve hemen hemen değişmez bir testin hemen her yerde değişmez bir testle aynı olması.

::: check chk:umpt-invariance
1. $G$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'nin $0$ etrafındaki bütün dönmelerinin grubu olsun. Bir maksimal değişmez ve bir $s$ dönüşümü söyleyin.
2. $n \ge 2$ olsun. $q = 1$, $V_0 = \{0\}$ ve $V$, $(1, \ldots, 1)$'den geçen doğru ise F istatistiği neye dönüşür?
3. Büyük $\lvert Z_1 \rvert$ için reddeden bir test neden F testinin $G$ grubu altında değişmez değildir?
:::
