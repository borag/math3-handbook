---
title: Antipot
source: content/F14-monoidal-categories/04-hopf-algebras/05-hpfm-antipode.md
source_hash: "e524f0a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bicebirde bir monoidin parçaları vardır. Bir grubun $g \mapsto g^{-1}$ tersinin yerini ne tutar? $K[G]$ üzerinde $S$, $S(g) = g^{-1}$ olan doğrusal dönüşüm olsun. $g^{-1} g = 1$'in sol yanı $g$'ye göre doğrusal değildir, çünkü $g$ iki kez geçer. Ama $\Delta(g) = g \otimes g$ iki kopyayı sağlar. Dolayısıyla onu doğrusal dönüşümlerin bir eşitliği olarak yazabiliriz: önce $\Delta$, sonra $S \otimes 1$, sonra $\mu$.

## Tanım

Bir $H$ bicebiri için $\operatorname{Hom}(H, H)$ uzayı evrişim altında bir cebirdir (@prop:hpfm-convolution). Birimi $\eta \circ \varepsilon$'dur, $1_H$ birim dönüşümü değildir.

::: definition def:hpfm-hopf-algebra (Hopf cebiri)
Bir **Hopf cebiri** (Hopf algebra), $1_H$'nin evrişim altında bir $S \colon H \to H$ tersinin bulunduğu bir $H$ bicebiridir. $S$ dönüşümüne $H$ **Hopf cebirinin antipodu** (antipode of a Hopf algebra) denir. Demek ki $S$ doğrusaldır ve bütün $x \in H$ için
$$ \sum S(x_1) x_2 = \varepsilon(x) 1 = \sum x_1 S(x_2) . $$ {#eq:hpfm-antipode}
:::

@fig:hpfm-antipode içinde $x$'in ipi ayrılır ve $S$ iki parçadan birine etki ettikten sonra parçalar yeniden buluşur.

::: figure fig:hpfm-antipode {fig=f14-hpfm-antipode width=0.95}
Antipodun aksiyomu. Ayırın, iki ipten birine $S$'yi uygulayın ve çarpın. Sonuç, kobirim ve ardından gelen birimdir, yani ip kesilir.
:::

Bir $S$ dönüşümünü test etmek için üreteçlere bakmak yeterlidir.

::: lemma lem:hpfm-generators (Üreteçler üzerinde test)
$H$ bir bicebir, $S \colon H \to H$ de $S(1) = 1$ ve $S(xy) = S(y) S(x)$ olan bir doğrusal dönüşüm olsun. @eq:hpfm-antipode, $H$'yi cebir olarak üreten bir küme üzerinde geçerliyse $H$ üzerinde geçerlidir.
:::

::: proof
@eq:hpfm-antipode eşitliğini sağlayan $x$ elemanları, 1'i içeren bir alt uzay oluşturur. $x$ ve $y$ bu alt uzaydaysa $xy$ de oradadır, çünkü
$$ \sum S(x_1 y_1) x_2 y_2 = \sum S(y_1) S(x_1) x_2 y_2 = \varepsilon(x) \sum S(y_1) y_2 = \varepsilon(x) \varepsilon(y) 1 , $$
ve ikinci eşitlik aynıdır. Demek ki bu alt uzay bir alt cebirdir ve üreteçleri içerir.
:::

::: example ex:hpfm-antipodes (Dört antipot)
1. *Grup cebirleri.* $K[G]$ üzerinde $S(g) = g^{-1}$ dönüşümü, $G$ tabanında @eq:hpfm-antipode eşitliğini sağlar.
2. *Fonksiyonlar.* Sonlu bir $G$ grubu için @ex:hpfm-bialgebras örneğindeki $K^G$ bicebirinde $S(f)(g) = f(g^{-1})$'dir. $f \mapsto \sum S(f_1) f_2$ dönüşümü $f$'yi $g \mapsto f(g^{-1} g) = f(1)$ fonksiyonuna gönderir.
3. *Polinomlar.* $x$ ilkel olmak üzere $K[x]$ üzerinde $S(f)(x) = f(-x)$ olsun. Üreteç için $S(x) \cdot 1 + S(1) \cdot x = -x + x = 0 = \varepsilon(x)$ olur.
4. *Laurent polinomları.* $K[x, x^{-1}]$ cebiri, $\mathbb{Z}$'nin üreteci $x$ olmak üzere $K[\mathbb{Z}]$'dir. Demek ki $\Delta(x) = x \otimes x$ ve $S(x) = x^{-1}$'dir; antipot $3x^2 - x^{-1}$'i $3x^{-2} - x$'e gönderir.
:::

## Aksiyomdan çıkanlar

Bir grupta $(gh)^{-1} = h^{-1} g^{-1}$ ve $(g^{-1})^{-1} = g$'dir. Birinci yasa her Hopf cebirinde geçerlidir. İkincisi bir koşul gerektirir ve @sec:hpfm-taft bunun sağlanmayabileceğini gösterir.

::: theorem thm:hpfm-antipode (Antipodun özellikleri)
$H$, antipodu $S$ olan bir Hopf cebiri olsun.

1. $S$, @eq:hpfm-antipode eşitliğini sağlayan tek doğrusal dönüşümdür.
2. $S(xy) = S(y) S(x)$ ve $S(1) = 1$'dir.
3. $\Delta(S(x)) = \sum S(x_2) \otimes S(x_1)$ ve $\varepsilon(S(x)) = \varepsilon(x)$'tir.
4. $f \colon H \to H'$, Hopf cebirleri arasında bir bicebir dönüşümü ise $f \circ S = S' \circ f$ olur.
5. $H$ değişmeli ya da kodeğişmeli ise $S \circ S = 1_H$ olur.
:::

::: proof
Beş maddenin hepsi monoidler üzerine bir olguyu kullanır. $e$ birimi için $L * m = e$ ve $m * R = e$ ise $L = L * (m * R) = (L * m) * R = R$ olur. Demek ki aynı elemanın bir sol tersi ile bir sağ tersi eşittir. Her maddede bir evrişim monoidi ve onun içinde iki ters seçeriz.

*Madde 1.* $\operatorname{Hom}(H, H)$ monoidinde $1_H$'nin tersi tektir.

*Madde 2.* $H \otimes H$ uzayı @eq:hpfm-tensor-coalgebra gereğince bir kocebirdir. $\operatorname{Hom}(H \otimes H, H)$ içinde $L(x \otimes y) = S(xy)$ ve $R(x \otimes y) = S(y) S(x)$ olsun. Her ikisi de $\mu$'nün tersidir, çünkü
$$ (L * \mu)(x \otimes y) = \sum S(x_1 y_1) x_2 y_2 = \sum S((xy)_1) (xy)_2 = \varepsilon(xy) 1 = \varepsilon(x) \varepsilon(y) 1 , $$
$$ (\mu * R)(x \otimes y) = \sum x_1 y_1 S(y_2) S(x_2) = \sum x_1 \varepsilon(y) S(x_2) = \varepsilon(x) \varepsilon(y) 1 . $$
Sağ yanlar $\operatorname{Hom}(H \otimes H, H)$'nin birimidir, dolayısıyla $L = R$ olur. $x = 1$'deki aksiyom $S(1) \cdot 1 = 1$ der.

*Madde 3.* $\operatorname{Hom}(H, H \otimes H)$ içinde $L(x) = \Delta(S(x))$ ve $R(x) = \sum S(x_2) \otimes S(x_1)$ olsun. Her ikisi de $\Delta$'nın tersidir. $\Delta$ bir homomorfizma olduğundan $(L * \Delta)(x) = \Delta\bigl( \sum S(x_1) x_2 \bigr) = \varepsilon(x) \, 1 \otimes 1$ olur. Öbür çarpımda dört çarpan geçer ve aksiyomu önce ortadaki ikisi için kullanırız:
$$ (\Delta * R)(x) = \sum x_1 S(x_4) \otimes x_2 S(x_3) = \sum x_1 S(x_3) \otimes \varepsilon(x_2) 1 = \sum x_1 S(x_2) \otimes 1 = \varepsilon(x) \, 1 \otimes 1 . $$
Demek ki $L = R$ olur. Kobirim için $\sum S(x_1) x_2 = \varepsilon(x) 1$ eşitliğine $\varepsilon$'u uygulayın. Sol yan $\varepsilon\bigl( S\bigl( \sum x_1 \varepsilon(x_2) \bigr) \bigr) = \varepsilon(S(x))$'tir.

*Madde 4.* $\operatorname{Hom}(H, H')$ içinde her iki dönüşüm de $f$'nin tersidir. @prop:hpfm-convolution gereğince $(f \circ S) * f = f \circ (S * 1_H)$ ve $f * (S' \circ f) = (1_{H'} * S') \circ f$ olur ve her ikisi de birimdir.

*Madde 5.* $H$ değişmeli olsun. O zaman $S$, madde 2 gereğince bir cebir homomorfizmasıdır. Demek ki $S * (S \circ S) = S \circ (1_H * S)$, $\operatorname{Hom}(H, H)$'nin birimidir. $H$ kodeğişmeli olsun. O zaman $S$, madde 3 gereğince bir kocebir morfizmasıdır ve $S * (S \circ S) = (1_H * S) \circ S$ yine birimdir. Her iki durumda da $S \circ S$, $S$'nin bir sağ tersidir. $1_H$ dönüşümü $S$'nin bir sol tersidir. Demek ki $S \circ S = 1_H$ olur.
:::

Madde 1, bir bicebirin ya bir Hopf cebiri olduğunu ya da olmadığını söyler. Antipot, bir monoiddeki tersler gibi, bir özelliktir, bir seçim değildir. Monoid cebirleri için iki özellik aynıdır.

::: proposition prop:hpfm-monoid-algebra (Hangi monoid cebirleri Hopf cebiridir)
$M$ bir monoid olsun. $K[M]$ bicebiri, ancak ve ancak $M$ bir grup ise bir Hopf cebiridir.
:::

::: proof
$M$ bir grup ise @ex:hpfm-antipodes örneğini kullanın. Tersine, $S$ bir antipot ve $m \in M$ olsun. $m$'deki aksiyom $S(m) m = 1 = m S(m)$'dir. @thm:hpfm-antipode içindeki madde 3 gereğince $\Delta(S(m)) = S(m) \otimes S(m)$ ve $\varepsilon(S(m)) = 1$'dir. Demek ki $S(m)$ grup benzeridir ve @prop:hpfm-grouplike gereğince $M$'nin bir elemanıdır. Buna göre $m$'nin $M$ içinde bir tersi vardır.
:::

Argüman daha fazlasını gösterir. Her Hopf cebirinde $G(H)$ monoidi, $g^{-1} = S(g)$ ile bir gruptur. İlkel bir $x$ için aksiyom $S(x) + x = 0$ verir. Demek ki $S$, grup benzeri elemanları terslerine, ilkel elemanları ise eksi işaretlilerine gönderir.

$M = \mathbb{N}$ için $K[M]$ cebiri, $\Delta(x) = x \otimes x$ ile $K[x]$'tir. Antipodu yoktur, çünkü $x$'in tersi yoktur. $x$'in ilkel olduğu aynı cebirin ise antipodu vardır. Demek ki koçarpım önemlidir.

::: check chk:hpfm-antipode
1. $T(V)$ tensör cebirinde $S$, iki vektörün $v w$ çarpımı üzerinde nedir?
2. @thm:hpfm-antipode içindeki hangi madde, Abel grubu olmayan bir grubun grup cebirinde $S \circ S = 1$ olduğunu gösterir?
3. Bir Hopf cebirinde $\sum S(x_1) x_2 S(x_3)$'ü hesaplayın.
:::
