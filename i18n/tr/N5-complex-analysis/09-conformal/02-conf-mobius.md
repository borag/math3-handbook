---
title: Möbius dönüşümleri
source: content/N5-complex-analysis/09-conformal/02-conf-mobius.md
source_hash: "8ccb1608"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımdaki dönüşümler, iki doğrusal polinomun oranıdır. Bunlar [[extended-complex-plane]] $\hat{\mathbb{C}} = \mathbb{C} \cup \{\infty\}$ üzerinde tanımlıdır ve her biri $\hat{\mathbb{C}}$'yi kendi üzerine götüren birebir örten bir fonksiyondur.

::: definition def:conf-mobius (Möbius dönüşümü)
$a, b, c, d \in \mathbb{C}$ olsun ve $ad - bc \ne 0$ olsun. Bu katsayılarla verilen **Möbius dönüşümü** (Möbius transformation), şu eşitlikle tanımlanan $T \colon \hat{\mathbb{C}} \to \hat{\mathbb{C}}$ fonksiyonudur:
$$ T(z) = \frac{az + b}{cz + d} . $$ {#eq:conf-mobius}
$c \ne 0$ ise $T(-d/c) = \infty$ ve $T(\infty) = \frac{a}{c}$ alırız. $c = 0$ ise $T(\infty) = \infty$ alırız. $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ matrisi olan fonksiyonu $T_M$ ile yazarız.
:::

::: lean def:conf-mobius
:::

$ad - bc \ne 0$ koşulu, $M$'nin [[determinant]]ının $0$ olmadığını söyler. Bu koşul sabit fonksiyonları dışarıda bırakır: $ad = bc$ ise pay ve payda orantılıdır. $\infty$ ve $-d/c$ noktalarındaki değerler $T(z)$'nin limitleridir, bu yüzden $T$, $\hat{\mathbb{C}}$ üzerinde Bölüm 1'deki kiriş uzaklığına göre süreklidir. $cz + d \ne 0$ olan yerlerde şu eşitlik geçerlidir:
$$ T'(z) = \frac{a (cz + d) - c (az + b)}{(cz + d)^2} = \frac{ad - bc}{(cz + d)^2} \ne 0 , $$ {#eq:conf-mobius-derivative}
Dolayısıyla $T$, kutup çıkarılmış $\mathbb{C}$ üzerinde konformdur.

## Matrisler

$z \in \mathbb{C}$ noktası, $\mathbb{C}^2$ içindeki $\binom{z}{1}$ vektörüne ve onun sıfırdan farklı bütün katlarına karşılık gelir. $\infty$ ise $\binom{1}{0}$ vektörünün katlarına karşılık gelir. Sıfırdan farklı her $\binom{z_1}{z_2}$ vektörü böylece $\hat{\mathbb{C}}$'nin bir noktasını, yani $\frac{z_1}{z_2}$ oranını gösterir. Burada $\frac{z_1}{0} = \infty$ alınır. Bu dilde bir Möbius dönüşümü bir matris çarpımıdır. Şu eşitlik geçerlidir:
$$ M \binom{z}{1} = \binom{az + b}{cz + d} , $$
Bu yüzden $M \binom{z}{1}$ vektörü $T_M(z)$ noktasını, $M \binom{1}{0} = \binom{a}{c}$ vektörü ise $T_M(\infty)$ noktasını gösterir.

::: theorem thm:conf-mobius-group (Möbius dönüşümleri ve matrisler)
$M$ ve $N$, $2 \times 2$ tersinir karmaşık matrisler olsun.

1. $T_M \circ T_N = T_{MN}$ ve $T_I$ birim dönüşümdür.
2. $T_M$, $\hat{\mathbb{C}}$'nin birebir örten bir dönüşümüdür ve tersi $T_{M^{-1}}$'dir. $\frac{az + b}{cz + d}$ dönüşümünün tersi $\frac{dw - b}{-cw + a}$'dır.
3. $T_M = T_N$ eşitliği ancak ve ancak sıfırdan farklı bir $\lambda$ sayısı için $N = \lambda M$ ise sağlanır.

Demek ki Möbius dönüşümleri bileşke ve ters alma altında kapalıdır. Her birinin determinantı $1$ olan bir matrisi vardır ve bu matris işareti farkıyla tektir.
:::

::: proof
1. $v$ vektörü $z$'yi gösteriyorsa $N v$ vektörü $T_N(z)$'yi, $M(Nv) = (MN) v$ vektörü ise $T_M(T_N(z))$'yi gösterir.
2. Birinci madde gereğince $T_M \circ T_{M^{-1}} = T_{M^{-1}} \circ T_M = T_I$ olur. $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$ matrisi $M^{-1}$'in bir katıdır, bu yüzden 3. madde gereğince aynı dönüşümü verir.
3. $N = \lambda M$ ise $Nv$ ve $Mv$ vektörleri orantılıdır. Tersine, $T_M = T_N$ olsun. O zaman $P = M^{-1} N$ için $T_P = T_I$ olur. $T_P$ dönüşümü $0$, $\infty$ ve $1$ noktalarını sabit bırakır. Bu yüzden $P \binom01$ vektörü $\binom01$'in, $P \binom10$ vektörü $\binom10$'ın bir katıdır ve $P$ köşegendir: $P = \operatorname{diag}(\lambda, \mu)$. Sonra $T_P(1) = \frac{\lambda}{\mu} = 1$ olur, yani $P = \lambda I$ ve $N = \lambda M$ bulunur. $\det M = 1$ ise $\lambda M$ matrisinin determinantı ancak ve ancak $\lambda^2 = 1$ ise $1$ olur.
:::

::: lean thm:conf-mobius-group
:::

Cebir diliyle, Möbius dönüşümleri bileşke altında bir grup oluşturur. Bu grup, tersinir matrislerin sıfırdan farklı skaler matrislere göre bölüm grubudur. Bölümün programı bir Möbius dönüşümünü $2 \times 2$ karmaşık bir matris olarak saklar, dönüşümleri [[matrix-product]] ile bileşke yapar ve 2. maddedeki matrisle tersini alır.

## Dört tür çarpan

Her Möbius dönüşümü, dört basit türden dönüşümün bileşkesidir: $z \mapsto z + b$ ötelemeleri, $r > 0$ için $z \mapsto r z$ ölçeklemeleri, $z \mapsto e^{i\theta} z$ dönmeleri ve $z \mapsto \frac{1}{z}$ evirmesi. $c = 0$ ise $T(z) = \frac{a}{d} z + \frac{b}{d}$ olur; bu, bir dönme ve bir ölçeklemenin ardından bir öteleme demektir. $c \ne 0$ ise bölme işlemi şunu verir:
$$ \frac{az + b}{cz + d} = \frac{a}{c} - \frac{ad - bc}{c^2} \cdot \frac{1}{z + d/c} , $$ {#eq:conf-mobius-factors}
Yani $T$ sırasıyla şunlardır: $\frac{d}{c}$ kadar öteleme, evirme, $-\frac{ad - bc}{c^2}$ ile çarpma, sonra $\frac{a}{c}$ kadar öteleme.

## Çemberler ve doğrular

$\hat{\mathbb{C}}$ içinde bir *çember* derken, $\mathbb{C}$ içindeki bir çemberi ya da $\mathbb{C}$ içindeki bir doğruyu $\infty$ noktasıyla birlikte kastederiz. @thm:hol-stereographic-circles gereğince bunlar, [[riemann-sphere]] üzerindeki çemberlerin görüntüleridir. $\hat{\mathbb{C}}$ içindeki her çember, aşağıdaki biçimde bir denklemin $z \in \mathbb{C}$ çözümlerinin kümesidir ($A = 0$ ise bu kümeye $\infty$ da eklenir):
$$ A z \bar z + \bar\beta z + \beta \bar z + D = 0 , \qquad A, D \in \mathbb{R}, \quad \beta \in \mathbb{C}, \quad |\beta|^2 > AD . $$ {#eq:conf-circle}
$A \ne 0$ için bu, merkezi $-\beta/A$ ve yarıçapı $\sqrt{|\beta|^2 - AD}/|A|$ olan çemberdir. $A = 0$ için bir doğrudur. Bu, @eq:hol-circle-equation denkleminin karmaşık biçimidir.

::: theorem thm:conf-circles (Çemberler çemberlere gider) {lean="none: needs the circles of the extended plane and a split of a map into simple maps; the proof is long"}
Bir Möbius dönüşümü, $\hat{\mathbb{C}}$ içindeki her çemberi $\hat{\mathbb{C}}$ içindeki bir çemberin üzerine götürür.
:::

::: proof
@eq:conf-mobius-factors gereğince dört türden çarpanı denetlemek yeter. Ötelemeler, ölçeklemeler ve dönmeler çemberleri çemberlere, doğruları doğrulara götürür. Evirme için @eq:conf-circle denkleminde $z = \frac{1}{w}$ yazın ve $w \bar w$ ile çarpın. Bu, şu denklemi verir:
$$ D w \bar w + \beta w + \bar\beta \bar w + A = 0 , $$
Denklem aynı biçimdedir: $A$ ile $D$ yer değiştirmiş, $\beta$ yerine $\bar\beta$ gelmiştir ve $|\beta|^2 > AD$ koşulu aynı kalır. $z = 0$ ve $z = \infty$ noktaları sırasıyla $w = \infty$ ve $w = 0$ noktalarına gider. Bu noktalar birinci çember üzerinde $D = 0$ ya da $A = 0$ olduğunda yer alır ve görüntüleri de aynı nedenle ikinci çember üzerinde yer alır.
:::

Demek ki bir Möbius dönüşümü, kutbu $-d/c$ noktasından geçen bir çemberi bir doğruya, diğer her çemberi bir çembere götürür. @fig:conf-mobius-grid kare bir ızgaranın görüntüsünü gösteriyor: her ızgara doğrusu, $T(\infty)$ noktasından geçen bir çember yayına gider.

::: figure fig:conf-mobius-grid {fig=n5-conf-mobius-grid width=0.66 panels=2}
(a) $[-1, 1]^2$ karesinde, $-4 \le k \le 4$ için $x = k/4$ ve $y = k/4$ doğrularından oluşan ızgara. (b) Izgaranın $T(z) = \frac{z + 1}{z - 2}$ altındaki görüntüsü. Her ızgara doğrusu $\infty$ noktasından geçen bir doğruya uzanır, bu yüzden görüntüsü $T(\infty) = 1$ noktasından geçen bir çember yayıdır. $y = 0$ doğrusu $2$ kutbundan geçer ve görüntüsü gerçek eksenin bir parçasıdır. Yatay ve düşey doğruların görüntüleri dik açıyla kesişir.
:::

::: check chk:conf-mobius
1. $z \mapsto \frac{z + 1}{z}$ ile $z \mapsto 2z - 1$ dönüşümlerinin bileşkesinin matrisini iki sırayla da bulun.
2. $T(z) = \frac{2z + i}{z - i}$ dönüşümünün tersini bulun.
3. $|z - 1| = 1$ çemberinin $z \mapsto \frac{1}{z}$ altındaki görüntüsünü bulun.
:::
