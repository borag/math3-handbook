---
title: Jacobi determinantları
source: content/N20-geometric-measure-theory/03-area-coarea/02-arco-jacobian.md
source_hash: "43645119"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'nin kendi içine bir $L$ doğrusal dönüşümü, her ölçülebilir kümenin ölçüsünü $|\det L|$ ile çarpar (@thm:cvar-linear). Tanım ve hedef uzaylarının boyutları farklıysa $L$'nin determinantı yoktur. Ama $L^{\mathsf T} L$ ve $L L^{\mathsf T}$ çarpımlarından biri doğru mertebededir.

::: definition def:arco-jacobian (Jacobi determinantı)
$L \colon \mathbb{R}^m \to \mathbb{R}^N$ doğrusal olsun. $L$'nin *Jacobi determinantı* şudur:
$$ J_L = \sqrt{\det L^{\mathsf T} L} \quad \text{eğer } m \le N , \qquad J_L = \sqrt{\det L L^{\mathsf T}} \quad \text{eğer } m \ge N . $$ {#eq:arco-jacobian}
$f$, $\mathbb{R}^m$'nin açık bir alt kümesinden $\mathbb{R}^N$'ye bir Lipschitz dönüşümü olsun. $f$'nin türevlenebilir olduğu noktalarda $Jf(x) = J_{Df(x)}$ ile verilen fonksiyona **Lipschitz dönüşümünün Jacobi determinantı** (Jacobian of a Lipschitz map) denir. Öteki noktalarda $Jf(x) = 0$ koyarız.
:::

Her iki matris de simetriktir ve özdeğerleri $\ge 0$'dır, bu yüzden kökler vardır. $m = N$ için her iki formül de $|\det L|$ verir; $L = Df(x)$ ise bu, [[jacobian-determinant|Jacobi determinantının]] mutlak değeridir. Rademacher teoremi (@thm:lipf-rademacher) gereğince, keyfî $0$ değerini alan noktalar ölçüsü $0$ olan bir küme oluşturur. Tanım kümesinin bir alt kümesi üzerindeki hiçbir integral bu seçimi görmez. $Jf$ fonksiyonu, @lem:lipf-borel gereğince bir Borel fonksiyonudur.

$p = \min(m, N)$ olsun. $f$'nin sabiti $L$ ise @eq:arco-jacobian içindeki matrisin $Df(x)$ için özdeğerleri en çok $|Df(x)|^2 \le L^2$'dir. Buna göre
$$ 0 \le Jf \le L^p . $$ {#eq:arco-jacobian-bound}
Ayrıca $J_L > 0$ olması, ancak ve ancak $L$ doğrusal dönüşümünün rankı olabilecek en büyük değer olan $p$ ise geçerlidir.

## Minörlerin kareleri

$m \le N$ olsun. Cauchy ve Binet'nin formülü (@cor:wedge-cauchy-binet), $L^{\mathsf T}$ ve $L$ ile şunu verir:
$$ J_L^2 = \sum_S (\det L_S)^2 , $$ {#eq:arco-minors}
burada $S$, $N$ satırın $m$ elemanlı alt kümelerini dolaşır ve $L_S$ bu satırların oluşturduğu kare matristir. $m \ge N$ için aynısı sütunların $N$ elemanlı alt kümeleriyle geçerlidir, çünkü $J_L = J_{L^{\mathsf T}}$.

::: example ex:arco-parallelogram (Bir paralelkenarın üç gölgesi)
$L(s, t) = s(1, 0, 1) + t(0, 2, 1)$ olsun. Birim karenin görüntüsü, @fig:arco-jacobian içindeki, kenarları $(1, 0, 1)$ ve $(0, 2, 1)$ olan paralelkenardır. $L$'nin [[jacobian-matrix|matrisi]] ve Gram matrisi şunlardır:
$$ L = \begin{pmatrix} 1 & 0 \\ 0 & 2 \\ 1 & 1 \end{pmatrix} , \qquad L^{\mathsf T} L = \begin{pmatrix} 2 & 1 \\ 1 & 5 \end{pmatrix} , \qquad J_L = \sqrt{10 - 1} = 3 . $$
$\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$ satırlarına karşılık gelen minörler $2$, $1$ ve $-2$'dir ve $4 + 1 + 4 = 9$. Bir minör, işaret farkıyla, paralelkenarın bir koordinat düzlemi üzerine izdüşümünün alanıdır. Demek ki @eq:arco-minors, alanlar için bir Pisagor teoremidir.
:::

::: figure fig:arco-jacobian {fig=n20-arco-jacobian width=0.95}
(a) Birim kare. (b) Birim karenin @ex:arco-parallelogram içindeki $L$ dönüşümü altındaki görüntüsü, alanı $J_L = 3$ olan bir paralelkenar. Zemindeki gri paralelkenar, ilk iki koordinatın düzlemi üzerine izdüşümdür. Alanı, üç minörden biri olan $2$'dir.
:::

Dört durum tekrar tekrar ortaya çıkar.

- *Eğriler*, $m = 1$: $Jf = |f'|$, yani hız.
- *Fonksiyonlar*, $N = 1$: $Jf = |Df|$, yani gradyanın uzunluğu.
- *Grafikler*: $f(x) = (x, u(x))$ ve $u \colon \mathbb{R}^m \to \mathbb{R}$ için minörler $1$ ve, işaret farkıyla, $\partial_i u$ kısmi türevleridir. Buna göre $Jf = \sqrt{1 + |Du|^2}$.
- *Uzayda yüzeyler*, $m = 2$ ve $N = 3$: $Jf = \sqrt{|a|^2 |b|^2 - (a \cdot b)^2}$; burada $a = \partial_s f$ ve $b = \partial_t f$. Bu, $a \times b$'nin uzunluğudur.

::: example ex:arco-plane-maps (Düzlemin iki dönüşümü)
$r > 0$ olmak üzere $f(r, \theta) = (r \cos \theta, r \sin \theta)$ için $Df$'nin sütunları ortogonaldir ve uzunlukları $1$ ve $r$'dir. Buna göre $Jf = r$.

$f(z) = z^2$ için $z$'deki türev $2z$ ile çarpmadır, yani bir dönme ve $2|z|$ çarpanıyla bir uzatmadır. Buna göre $Jf(z) = 4|z|^2$. Birim disk üzerinde
$$ \int_D Jf = \int_0^{2\pi} \! \int_0^1 4 r^2 \cdot r \, dr \, d\theta = 2 \pi . $$
Bu, @sec:arco-opening kısmında bulduğumuz gibi, görüntünün alanının iki katıdır.
:::

## Jacobi determinantı görüntüyü ölçer

::: proposition prop:arco-linear (Doğrusal bir dönüşüm altında görüntü)
$1 \le m \le N$ olsun ve $L \colon \mathbb{R}^m \to \mathbb{R}^N$ doğrusal olsun. $S$, $L^{\mathsf T} L$'nin pozitif karekökü olsun. O zaman bütün $v$'ler için $|Lv| = |Sv|$ ve $J_L = \det S$ olur. Her $A \subset \mathbb{R}^m$ kümesi için
$$ \mathcal{H}^m(L(A)) = J_L \, |A| . $$ {#eq:arco-linear}
:::

::: proof
Karekök @thm:spec-square-root gereğince vardır ve $|Sv|^2 = \langle v, L^{\mathsf T} L v \rangle = |Lv|^2$. $\det S \ge 0$ ve $(\det S)^2 = \det L^{\mathsf T} L$ olduğundan $J_L = \det S$ elde ederiz.

*$L$ dönüşümü birebirdir.* O zaman $S$ tersinirdir ve bütün $w \in \mathbb{R}^m$ için $|L S^{-1} w| = |w|$ olur. Demek ki $L S^{-1}$, $\mathbb{R}^m$'den $L$'nin görüntüsü üzerine doğrusal bir izometridir. $S(A)$'yı $L(A)$ üzerine götürür. Bir izometri Hausdorff ölçüsünü değiştirmez (@prop:haus-lipschitz), bu yüzden @thm:hcov-lebesgue gereğince $\mathcal{H}^m(L(A)) = \mathcal{H}^m(S(A)) = |S(A)|$ olur. Ölçülebilir $A$ için bu, @thm:cvar-linear gereğince $\det S \, |A|$'dır. Başka herhangi bir küme için dış ölçü, $U \supset A$ açık kümeleri üzerinden $|U|$'nun infimumudur ve $S(A)$'yı içeren açık kümeler $S(U)$ kümeleridir. Bu yüzden formül bütün $A$'lar için geçerlidir.

*$L$ dönüşümü birebir değildir.* O zaman $J_L = 0$ olur ve $L(A)$, boyutu $m - 1$ olan bir doğrusal alt uzayın içinde kalır. Bu alt uzay $\mathbb{R}^{m-1}$'in izometrik bir kopyasıdır, yani $\mathcal{H}^{m-1}$ ölçüsü sonlu olan kümelerin sayılabilir bir birleşimidir. @thm:haus-jump gereğince $\mathcal{H}^m$ ölçüsü $0$'dır.
:::

$S$ karekökü, $J_L$'nin adını açıklar. Özdeğerleri, birim yuvarın $L$ altındaki görüntüsü olan elipsoidin yarı eksenlerinin uzunluklarıdır. Bunlar $L$'nin [[singular-value|tekil değerleridir]] ve $J_L$ onların çarpımıdır.

$m \ge N$ için Jacobi determinantı başka nicelikleri karşılaştırır. $\ker L$, $\mathbb{R}^n$'den $\mathbb{R}^k$ üzerine bir $L$ doğrusal dönüşümünün çekirdeği olsun. $\ker L$'nin ortogonal tümleyeni üzerinde $L$ dönüşümü $\mathbb{R}^k$ üzerine birebir örten bir dönüşümdür ve $J_L$, bu dönüşümün $k$ boyutlu hacmi çarptığı çarpandır. Bunu @lem:arco-split içinde ispatlarız.

::: check chk:arco-jacobian
1. Rankı $1$ olan bir $L \colon \mathbb{R}^2 \to \mathbb{R}^3$ doğrusal dönüşümü için $J_L$ nedir? $\mathcal{H}^2(L(\mathbb{R}^2))$ nedir?
2. $L \colon \mathbb{R}^3 \to \mathbb{R}$, $L(x) = a \cdot x$ olsun. $J_L$'yi @eq:arco-jacobian eşitliğinden ve minörlerden hesaplayın.
3. $L \colon \mathbb{R}^m \to \mathbb{R}^N$ dönüşümünü bir $c > 0$ sayısıyla çarparsanız $J_L$ nasıl değişir?
:::
