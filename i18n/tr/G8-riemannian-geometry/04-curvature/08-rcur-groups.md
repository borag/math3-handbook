---
title: "Gruplar ve batırmalar"
source: content/G8-riemannian-geometry/04-curvature/08-rcur-groups.md
source_hash: "88a9d241"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki yanlı değişmez metrikler

::: proposition prop:rcur-biinvariant (İki yanlı değişmez bir metriğin eğriliği)
$G$, iki yanlı değişmez bir metriği olan bir Lie grubu olsun. Lie cebirindeki ortonormal $X, Y$ için
$$ K(X, Y) = \tfrac{1}{4} \, |[X, Y]|^2 . $$ {#eq:rcur-biinvariant}
:::

::: proof
@exr:lcc-lie-group gereğince $R(X, Y)Y = -\frac{1}{4} [[X, Y], Y] = \frac{1}{4} [Y, [X, Y]]$'dir. Metrik iki yanlı değişmezdir, dolayısıyla @prop:lcc-biinvariant ispatındaki gibi $\langle [Y, Z], X \rangle = -\langle Z, [Y, X] \rangle$'tir. $Z = [X, Y]$ ile bu, $\langle R(X, Y) Y, X \rangle = -\frac{1}{4} \langle [X, Y], [Y, X] \rangle = \frac{1}{4} |[X, Y]|^2$ verir.
:::

Demek ki $K \ge 0$'dır ve $K(X, Y) = 0$ ancak ve ancak $X$ ile $Y$ değişmeli ise geçerlidir. Birim küre olan, @ex:rmet-su2 içindeki metrikle $SU(2)$ üzerinde $K = 1$'dir. Dolayısıyla her ortonormal çift için $|[X, Y]| = 2$'dir.

## O'Neill formülü

$\pi \colon M \to N$ bir [[riemannian-submersion|Riemann batırması]] olsun ve $M$'nin bir vektörünün yatay ve düşey bileşenleri için $v = v^H + v^V$ yazın. $N$ üzerindeki bir $X$ alanı için $\bar{X}$ onun yatay yükseltmesi olsun.

::: lemma lem:rcur-lifts (Alanların yükseltmeleri)
$X, Y$, $N$ üzerinde alanlar ve $V$ düşey bir alan olsun.

1. $[\bar{X}, V]$ alanı düşeydir.
2. $\nabla_{\bar{X}} \bar{Y} = \overline{\nabla_X Y} + \frac{1}{2} [\bar{X}, \bar{Y}]^V$'dir.
3. $[\bar{X}, \bar{Y}]^V$'nin bir noktadaki değeri yalnızca $\bar{X}$ ile $\bar{Y}$'nin oradaki değerlerine bağlıdır.
:::

::: proof
$\bar{X}$ alanı $X$ ile, $V$ ise $0$ ile $\pi$-ilişkilidir (@def:vff-related). Dolayısıyla $[\bar{X}, V]$, $[X, 0] = 0$ ile, $[\bar{X}, \bar{Y}]$ ise $[X, Y]$ ile $\pi$-ilişkilidir. Bu 1'dir ve $[\bar{X}, \bar{Y}]^H = \overline{[X, Y]}$ olduğunu gösterir.

2 için Koszul formülünü (@eq:lcc-koszul) kullanın. Üçüncü bir $\bar{Z}$ yükseltmesi için formülün bütün terimleri, $\langle \bar{X}, \bar{Y} \rangle = \langle X, Y \rangle \circ \pi$ olduğundan, $N$ üzerinde $X, Y, Z$ için olan terimlerdir. Dolayısıyla $\langle \nabla_{\bar{X}} \bar{Y}, \bar{Z} \rangle = \langle \nabla_X Y, Z \rangle \circ \pi$'dir. Düşey bir $V$ için $\langle \bar{X}, \bar{Y} \rangle$ fonksiyonu lifler boyunca sabittir ve $V$'li parantezler düşeydir. Geriye yalnızca $2 \langle \nabla_{\bar{X}} \bar{Y}, V \rangle = \langle [\bar{X}, \bar{Y}], V \rangle$ kalır.

3 için $\varphi$, $M$ üzerinde bir fonksiyon olsun. O zaman $[\bar{X}, \varphi \bar{Y}]^V = \varphi [\bar{X}, \bar{Y}]^V + (\bar{X}\varphi) \bar{Y}^V$ ve $\bar{Y}^V = 0$'dır. Demek ki parantezin düşey bileşeni, yatay alanlar üzerinde fonksiyonlara göre doğrusaldır.
:::

3 gereğince bir noktadaki iki yatay vektör için $[u, v]^V$ yazabiliriz.

::: theorem thm:rcur-oneill (O'Neill formülü)
$x, y$, $N$'nin bir noktasında, $M$'nin bir noktasına yatay yükseltmeleri $\bar{x}, \bar{y}$ olan ortonormal vektörler olsun. O zaman
$$ K_N(x, y) = K_M(\bar{x}, \bar{y}) + \tfrac{3}{4} \, \big| [\bar{x}, \bar{y}]^V \big|^2 . $$ {#eq:rcur-oneill}
:::

::: proof
$x, y$'yi noktanın yakınında değişmeli $X, Y$ alanlarına genişletin. O zaman $A = [\bar{X}, \bar{Y}]$ düşeydir. Şu eşitlikte
$$ \langle R(\bar{X}, \bar{Y}) \bar{Y}, \bar{X} \rangle = \langle \nabla_{\bar{X}} \nabla_{\bar{Y}} \bar{Y}, \bar{X} \rangle - \langle \nabla_{\bar{Y}} \nabla_{\bar{X}} \bar{Y}, \bar{X} \rangle - \langle \nabla_A \bar{Y}, \bar{X} \rangle $$
lemmayı kullanırız. Birinci terim, $[\bar{Y}, \bar{Y}] = 0$ olduğundan $\langle \nabla_X \nabla_Y Y, X \rangle$'tir. İkinci terimde $\nabla_{\bar{X}} \bar{Y} = \overline{\nabla_X Y} + \frac{1}{2} A$ ve $\langle \nabla_{\bar{Y}} A, \bar{X} \rangle = -\langle A, \nabla_{\bar{Y}} \bar{X} \rangle = \frac{1}{2} |A|^2$'dir. Dolayısıyla ikinci terim $-\langle \nabla_Y \nabla_X Y, X \rangle - \frac{1}{4} |A|^2$'dir. Üçüncü terimde $\nabla_A \bar{Y} = \nabla_{\bar{Y}} A + [A, \bar{Y}]$'dir ve parantez düşeydir. Dolayısıyla bu terim $-\frac{1}{2} |A|^2$'dir. Toplam $K_M(\bar{x}, \bar{y}) = K_N(x, y) - \frac{3}{4} |A|^2$'dir.
:::

Bu, **O'Neill formülü**dür (O'Neill's formula) [@oneill1966]. Bir Riemann batırması, yatay bir düzlemin eğriliğini hiçbir zaman düşürmez. Özel olarak $G$, iki yanlı değişmez bir metriği olan kompakt bir Lie grubu olsun ve $G \to N$ örten bir Riemann batırması olsun. O zaman @prop:rcur-biinvariant gereğince $N$ için $K \ge 0$'dır. Bölüm 11'de böyle birçok bölüm uzayı vardır.

## Karmaşık projektif uzay

::: corollary cor:rcur-cpn ($\mathbb{C}P^n$'nin eğriliği)
$\mathbb{C}P^n$'ye @def:rmet-fubini-study tanımındaki metriği verin. $u, v$, $z \in S^{2n+1}$'de ortonormal yatay vektörler olsun ve $\langle \cdot, \cdot \rangle$ gerçek iç çarpım olsun. Görüntülerinin düzlemi için
$$ K = 1 + 3 \langle iu, v \rangle^2 . $$ {#eq:rcur-cpn}
$n = 1$ için bu $4$'tür. $n \ge 2$ için $1$'den $4$'e kadar bütün değerleri alır. Metrik, $\operatorname{Ric} = 2(n+1) \, g$ olan bir Einstein metriğidir.
:::

::: proof
Düşey uzayı $iz$ birim vektörü gerer. $u, v$'yi yatay $U, V$ alanlarına genişletin. $z \mapsto iz$'nin $U$ boyunca türevi $iU$'dur ve $\langle V, iz \rangle = 0$'dır. Dolayısıyla
$$ \langle [U, V], iz \rangle = \langle \bar{\nabla}_U V - \bar{\nabla}_V U, iz \rangle = -\langle V, iU \rangle + \langle U, iV \rangle = -2 \langle iU, V \rangle , $$
burada $\bar{\nabla}$, $\mathbb{C}^{n+1}$'deki türevdir. Küre için $K = 1$'dir, dolayısıyla @eq:rcur-oneill, $1 + \frac{3}{4} \cdot 4 \langle iu, v \rangle^2$ verir.

$iu$ vektörü yataydır ve $u$'ya ortogonaldir. $n = 1$ için yatay uzayın boyutu $2$'dir, dolayısıyla $v = \pm iu$'dur. $n \ge 2$ için $u$'ya ve $iu$'ya ortogonal bir yatay $w$ birim vektörü vardır ve $v = \cos t \, iu + \sin t \, w$, $1 + 3 \cos^2 t$ verir. Ricci eğriliği için bir $u, iu, w_1, \dots, w_{2n-2}$ ortonormal tabanı alın. Eğriliklerin toplamı $4 + (2n - 2)$'dir.
:::

Karmaşık bir doğru için $K = 4$'tür. $\langle iu, v \rangle = 0$ olan gerçek bir düzlem için $K = 1$'dir.

## Berger küreleri

::: example ex:rcur-berger (Berger küreleri)
$S^3 = SU(2)$ üzerinde $d\sigma^1 = -2 \sigma^2 \wedge \sigma^3$ ve bunun devirli kopyalarını sağlayan sol değişmez ortonormal $1$-formlar vardır ve $\sigma^3$, Hopf lifleri boyunca birim alanın dualidir. $\varepsilon > 0$ için $\theta^1 = \sigma^1$, $\theta^2 = \sigma^2$, $\theta^3 = \varepsilon \sigma^3$ olsun. $g_\varepsilon = \sum_i (\theta^i)^2$ metriği liflerin uzunluklarını $\varepsilon$ ile çarpar. Birinci yapı denklemini şunlar için kontrol edebilirsiniz:
$$ \omega^1_2 = \big( \varepsilon - \tfrac{2}{\varepsilon} \big) \theta^3 , \qquad \omega^2_3 = -\varepsilon \, \theta^1 , \qquad \omega^3_1 = -\varepsilon \, \theta^2 . $$
O zaman $\Omega^1_2 = (4 - 3\varepsilon^2) \, \theta^1 \wedge \theta^2$, $\Omega^2_3 = \varepsilon^2 \, \theta^2 \wedge \theta^3$ ve $\Omega^3_1 = \varepsilon^2 \, \theta^3 \wedge \theta^1$'dir. Demek ki lif yönünü içeren düzlemler için $K = \varepsilon^2$, yatay düzlem için $K = 4 - 3\varepsilon^2$'dir (@fig:rcur-berger). $\varepsilon < 1$ için bütün düzlemlerin değeri bu ikisinin arasındadır, çünkü birim normal vektörü $\nu$ olan bir düzlemin değeri, üç değerin $\nu_i^2$ ağırlıklı ortalamasıdır. Taban her zaman $K = 4$ olan $S^2(\frac{1}{2})$'dir. Bu, @eq:rcur-oneill ile uyuşur: $|[e_1, e_2]^V| = 2\varepsilon$ ve $4 - 3\varepsilon^2 + \frac{3}{4} (2\varepsilon)^2 = 4$'tür.
:::

::: figure fig:rcur-berger {fig=g8-rcur-berger width=1.0}
Berger küreleri. (a) Lif yönünü içeren düzlemlerin $\varepsilon^2$ eğriliği ve yatay düzlemin $4 - 3\varepsilon^2$ eğriliği. Şerit bütün kesit eğriliklerini içerir. (b) Programın verdiği değerlerle (noktalar) $8 - 2\varepsilon^2$ skaler eğriliği ve $2\pi^2 \varepsilon$ hacmi.
:::

$\varepsilon \to 0$ iken hacim $0$'a yakınsar, ama bütün eğrilikler $0$ ile $4$ arasında kalır.

::: check chk:rcur-groups
1. İki yanlı değişmez bir çarpım metriğiyle $SU(2) \times SU(2)$'nin hangi sol değişmez düzlemleri düzdür?
2. $\pi \colon M \to N$, $K_N \le 0$ olan bir Riemann batırması olsun. Yatay düzlemler üzerinde $K_M$ hakkında ne biliyorsunuz?
3. Hangi $\varepsilon$ değerleri için $g_\varepsilon$ metriğinde $\operatorname{Ric} > 0$'dır?
:::
