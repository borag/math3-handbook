---
title: Doğrusal dönüşümler
source: content/N6-measure/11-change-of-variables-rn/01-cvar-linear.md
source_hash: "4377cdd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$T : \mathbb{R}^n \to \mathbb{R}^n$ doğrusal dönüşümü birim küpü bir paralelyüze taşır ve A1 bu paralelyüzün hacminin $|\det T|$ olduğunu gösterdi (@thm:det-volume). N2 bunu Jordan ölçülebilir kümelere genişletti (@thm:linear-change-volume) ve bu kümelerde Jordan içeriği Lebesgue ölçüsüdür (@prop:omeas-jordan). Burada bunu bütün Lebesgue ölçülebilir kümeler için ispatlayacağız. Önce düzlemin @fig:cvar-linear içindeki iki dönüşümüne bakalım.

::: example ex:cvar-shear-scaling
$S(x, y) = (x + y, y)$ kayması, $[0, 1]^2$ birim karesini köşeleri $(0, 0)$, $(1, 0)$, $(2, 1)$ ve $(1, 1)$ olan paralelkenara taşır. $y$ yüksekliğindeki doğru kareyi uzunluğu $1$ olan bir doğru parçasında keser ve $S$ bu doğru parçasını $y$ kadar sağa kaydırır. Yani görüntünün her yatay kesitinin uzunluğu $1$'dir ve Tonelli teoremi gereğince görüntünün alanı $1 = \det S$ olur. $D(x, y) = (2x, 1.5y)$ ölçeklemesi kareyi $[0, 2] \times [0, 1.5]$ dikdörtgenine taşır, bunun alanı $3 = \det D$'dir.
:::

::: figure fig:cvar-linear {fig=n6-cvar-linear width=0.85}
Birim kare (dış çizgi) ve @ex:cvar-shear-scaling içindeki $S$ kaymasının (solda) ve $D$ ölçeklemesi (sağda) altındaki görüntüleri. İki durumda da alan $|\det|$'dir.
:::

::: theorem thm:cvar-linear (Doğrusal değişken değiştirme)
$T : \mathbb{R}^n \to \mathbb{R}^n$ doğrusal olsun ve $E \subseteq \mathbb{R}^n$ Lebesgue ölçülebilir olsun. O zaman $T(E)$ Lebesgue ölçülebilirdir ve
$$ m(T(E)) = |\det T| \, m(E) . $$ {#eq:cvar-linear}
:::

İspat $T$'yi elemanter dönüşümlere ayırır. Bir elemanter matris (@def:elementary-matrix) iki koordinatın yerini değiştirir, bir koordinatı $c \ne 0$ sayısıyla çarpar ya da bir koordinata başka bir koordinatın $c$ katını ekler. @fig:cvar-elementary her türden bir dönüşümü gösteriyor.

::: figure fig:cvar-elementary {fig=n6-cvar-elementary width=0.95}
$[1, 2] \times [0.25, 1.25]$ karesi (kesikli) ve üç elemanter dönüşüm altındaki görüntüsü (boyalı). Ok, alt kenarın görüntüsüdür. (a) $(x, y) \mapsto (y, x)$ yer değiştirmesi, $|\det| = 1$. (b) $(x, y) \mapsto (2x, y)$ ölçeklemesi, $|\det| = 2$. (c) $(x, y) \mapsto (x, y + x)$ kayması, $|\det| = 1$.
:::

::: proof
Plan dört adımdan oluşur. Tekil bir $T$'nin görüntüsü sıfır ölçülü bir hiperdüzlemin içinde kalır. Tersinir bir $T$, Borel kümelerinin ölçüsünü bir $c_T$ sabitiyle çarpar. Sabitler çarpılır, bu yüzden elemanter dönüşümler yeter. Sonra sıfır ölçülü kümeler sonucu bütün ölçülebilir kümelere genişletir.

Önce $\det T = 0$ olsun. O zaman $T(\mathbb{R}^n)$, $a \ne 0$ olmak üzere $H = \{ y : a \cdot y = 0 \}$ hiperdüzleminde yer alır. $a_n \ne 0$ olduğunu varsayalım. Sabit $y_1, \dots, y_{n-1}$ için $H$'nin $y_n$ yönündeki kesiti tek bir noktadır ve ölçüsü $0$'dır. Yani Tonelli teoremi gereğince (@thm:fub-tonelli) $m(H) = 0$ olur. Lebesgue ölçüsü tam olduğundan $H$'nin alt kümesi $T(E)$ ölçülebilirdir ve ölçüsü $0$'dır.

Şimdi $T$ tersinir olsun. O zaman $T$ bir homeomorfizmadır, dolayısıyla Borel kümelerini Borel kümelerine taşır. Bir $B$ Borel kümesi için $\mu(B) = m(T(B))$ alalım. $T$ birebir olduğundan $\mu$ bir ölçüdür. $T(B + x) = T(B) + T(x)$ olduğundan $\mu$ öteleme altında değişmezdir. $T((0, 1]^n)$ kümesi sınırlıdır, bu yüzden $\mu((0, 1]^n) < \infty$ olur. @thm:omeas-translation-unique gereğince her $B$ Borel kümesi için $m(T(B)) = c_T \, m(B)$ olacak şekilde bir $c_T \ge 0$ sayısı vardır.

Tersinir $S$ ve $T$ için $m(ST(B)) = c_S c_T \, m(B)$ elde ederiz, yani $c_{ST} = c_S c_T$ olur. Ayrıca $|\det ST| = |\det S| \, |\det T|$ olur (@thm:det-product). Her tersinir matris elemanter matrislerin çarpımıdır (@thm:invertible-elementary), bu yüzden elemanter bir $T$ için $c_T = |\det T|$ olduğunu ispatlamak yeter. Bir yer değiştirme $(0, 1]^n$ kümesini kendisine taşır, yani $c_T = 1$. Bir koordinatın $c$ ile ölçeklenmesi $(0, 1]^n$ kümesini bir kenarı $|c|$, diğerleri $1$ olan bir kutuya taşır, yani $c_T = |c|$. $T$, $i \ne j$ için $x_i$'ye $c x_j$ eklesin. $x_i$ dışındaki bütün koordinatları sabitleyin. $T((0, 1]^n)$ kümesinin $x_i$ yönündeki kesiti, $c x_j$ kadar kaydırılmış, uzunluğu $1$ olan bir aralıktır. Yani Tonelli teoremi gereğince $c_T = 1$ olur.

Son olarak $E$ ölçülebilir olsun. @thm:omeas-regularity ispatı $\mathbb{R}^n$ içinde de çalışır (@sec:omeas-rn), bu yüzden $B$ bir $F_\sigma$ kümesi ve $m(N) = 0$ olmak üzere $E = B \cup N$ yazılır. $N \subseteq Z$ ve $m(Z) = 0$ olan bir Borel kümesi $Z$ vardır. O zaman $m(T(Z)) = c_T \cdot 0 = 0$ olur, yani $T(N)$ sıfır ölçülü bir kümedir. Böylece $T(E) = T(B) \cup T(N)$ ölçülebilirdir ve $m(T(E)) = m(T(B)) = |\det T| \, m(E)$ olur.
:::

Teorem, Jordan ölçülebilir olmayan kümeleri de kapsar. $[0, 1]^n$ içinde koordinatları rasyonel olan noktaların kümesi bunun bir örneğidir. Ortogonal bir dönüşüm uzaklıkları korur ve Lebesgue ölçüsünü de korur.

::: proposition prop:cvar-rotation (Dönmeler Lebesgue ölçüsünü korur)
$R : \mathbb{R}^n \to \mathbb{R}^n$ doğrusal olsun ve her $x$ için $|Rx| = |x|$ olsun. O zaman her ölçülebilir $E$ kümesi için $m(R(E)) = m(E)$ olur.
:::

::: proof
$R$ birebirdir ve $B(0, 1)$ açık birim yuvarını kendi üzerine taşır. @eq:cvar-linear gereğince $m(B(0, 1)) = |\det R| \, m(B(0, 1))$ olur ve $0 < m(B(0, 1)) < \infty$'dur. Yani $|\det R| = 1$ olur.
:::

::: check chk:cvar-linear
1. $\{ x^2 + y^2 \le 1 \}$ diskinin $T(x, y) = (3x, x + 2y)$ altındaki görüntüsünün alanını bulun.
2. $T(x, y) = (x + y, 2x + 2y)$ için $T(\mathbb{R}^2)$ neden sıfır ölçülü bir kümedir?
3. $T(x, y) = (y, x)$ yer değiştirmesi için $\det T = -1$'dir. $m(T(E))$ değerini $m(E)$ cinsinden bulun.
:::
