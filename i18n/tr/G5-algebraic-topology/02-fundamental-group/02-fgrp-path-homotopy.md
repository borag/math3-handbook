---
title: "Yol homotopisi"
source: content/G5-algebraic-topology/02-fundamental-group/02-fgrp-path-homotopy.md
source_hash: "59778118"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, yolların uçları sabit tutan deformasyonlarını tanımlar. Yolların bir çarpımını ve bir tersini kurar ve bunlar için grup kurallarını deformasyon farkıyla ispatlar. Her kural, yol boyunca bir hız değişiminden gelir.

## Uçları sabit homotopi

::: definition def:fgrp-path-homotopy (Yol homotopisi)
$f$ ve $g$, $X$'te $x_0$'dan $x_1$'e giden yollar olsun. $f$'den $g$'ye bir **yol homotopisi** (path homotopy), şu koşulları sağlayan bir $H \colon I \times I \to X$ dönüşümüdür:
$$ H(s, 0) = f(s) , \quad H(s, 1) = g(s) , \quad H(0, t) = x_0 , \quad H(1, t) = x_1 $$
Bunlar her $s, t \in I$ için sağlanmalıdır. Böyle bir dönüşüm varsa $f$ ile $g$ yol homotoptur ve $f \simeq_p g$ yazarız.
:::

::: lean def:fgrp-path-homotopy
:::

Bir yol homotopisi, @def:htpy-rel anlamında $\{ 0, 1 \}$'e göre bir homotopidir. Bu yüzden, o tanımdan sonraki açıklama gereğince $\simeq_p$, $x_0$'dan $x_1$'e giden yollar üzerinde bir denklik bağıntısıdır. $f$'nin sınıfı onun yol sınıfı $[f]$'dir. @fig:fgrp-path-homotopy, $H$'yi bir kare olarak çizer: alt kenar $f$, üst kenar $g$'dir ve $H$ sol kenarı $x_0$'a, sağ kenarı $x_1$'e gönderir. Her $t = \text{sabit}$ yatay doğrusu, $x_0$'dan $x_1$'e bir yoldur.

::: figure fig:fgrp-path-homotopy {fig=g5-fgrp-path-homotopy width=0.9}
Bir yol homotopisi. (a) Dört kenarıyla $I \times I$ karesi: altta $f$, üstte $g$, solda ve sağda $x_0$ ile $x_1$'deki sabit yollar. (b) Bir diski çıkarılmış düzlemdeki görüntü: $H(\cdot, t)$ yolları, iki uç sabit kalarak $f$'den $g$'ye kadar olan arayı süpürür. Deliğin üzerinden geçmezler.
:::

İlk örneği dışbükey bir kümeye giden yollar verir. $C \subseteq \mathbb{R}^n$ dışbükey olsun ve $f$ ile $g$, $C$'de $x_0$'dan $x_1$'e giden yollar olsun. $0$ ve $1$'de aynı değeri alırlar. Bu yüzden @prop:htpy-convex gereğince $H(s, t) = (1 - t) f(s) + t g(s)$ doğru homotopisi bir yol homotopisidir. $C$'de uçları aynı olan herhangi iki yol, yol homotoptur.

## Çarpım ve ters yol

$f$, $x_0$'dan $x_1$'e ve $g$, $x_1$'den $x_2$'ye bir yol olsun. Bunların çarpımı, $x_0$'dan $x_2$'ye giden şu yoldur:
$$ (f \cdot g)(s) = \begin{cases} f(2s) & 0 \le s \le \tfrac12 , \\ g(2s - 1) & \tfrac12 \le s \le 1 . \end{cases} $$ {#eq:fgrp-product}
Bu yol önce $f$'yi, sonra $g$'yi, her birini iki kat hızla gider. $s = \tfrac12$'de iki formül de $x_1$ verir. Bu yüzden $f \cdot g$, yapıştırma lemması (@thm:tmap-pasting) gereğince süreklidir. $f$'nin ters yolu, $x_1$'den $x_0$'a giden $\bar{f}(s) = f(1 - s)$ yoludur.

::: lemma lem:fgrp-product-classes (Sınıflar çarpılır)
$f \simeq_p f'$ ve $g \simeq_p g'$ ise ve $f(1) = g(0)$ ise, $f \cdot g \simeq_p f' \cdot g'$ ve $\bar{f} \simeq_p \bar{f'}$ olur.
:::

::: proof
$F$, $f$'den $f'$'ye ve $G$, $g$'den $g'$'ye bir yol homotopisi olsun. $s \le \tfrac12$ için $H(s, t) = F(2s, t)$ ve $s \ge \tfrac12$ için $H(s, t) = G(2s - 1, t)$ alın. $F$ ve $G$ uçları sabit tuttuğundan $s = \tfrac12$'de ikisi de $f(1) = g(0)$ verir. Böylece $H$ yapıştırma lemması gereğince süreklidir ve $f \cdot g$'den $f' \cdot g'$'ye bir yol homotopisidir. $(s, t) \mapsto F(1 - s, t)$ dönüşümü, $\bar{f}$'den $\bar{f'}$'ye bir yol homotopisidir.
:::

::: lean lem:fgrp-product-classes
:::

Demek ki yol sınıflarının $[f] [g] = [f \cdot g]$ çarpımı ve $[f]^{-1} = [\bar{f}]$ tersi iyi tanımlıdır.

## Yeniden parametrizasyonla kurallar

Başka bir hızla gidilen bir $f$ yolu $f \circ \varphi$'dir; burada $\varphi \colon I \to I$, $\varphi(0) = 0$ ve $\varphi(1) = 1$ olan bir dönüşümdür. Bu, sınıfı değiştirmez.

::: lemma lem:fgrp-reparametrize (Hız değişimi)
$f$ bir yol olsun ve $\varphi \colon I \to I$, $\varphi(0) = 0$ ve $\varphi(1) = 1$ olan bir dönüşüm olsun. O zaman $f \circ \varphi \simeq_p f$ olur.
:::

::: proof
$I$ aralığı dışbükeydir ve $\varphi$, $0$ ve $1$'de $\mathrm{id}_I$ ile aynı değeri alır. @prop:htpy-convex gereğince $(s, t) \mapsto (1 - t) \varphi(s) + t s$ dönüşümü, $\varphi$'den $\mathrm{id}_I$'ya $\{ 0, 1 \}$'e göre bir homotopidir. $f$ ile bileşkesi, $f \circ \varphi$'den $f$'ye bir yol homotopisidir.
:::

::: lean lem:fgrp-reparametrize
:::

::: proposition prop:fgrp-path-laws (Yollar için kurallar)
$f$, $x$'ten $y$'ye, $g$, $y$'den $z$'ye ve $h$, $z$'den $u$'ya bir yol olsun. O zaman

1. $(f \cdot g) \cdot h \simeq_p f \cdot (g \cdot h)$;
2. $c_x \cdot f \simeq_p f \simeq_p f \cdot c_y$;
3. $f \cdot \bar{f} \simeq_p c_x$ ve $\bar{f} \cdot f \simeq_p c_y$.
:::

::: proof
1. $\varphi$; $[0, \tfrac14]$, $[\tfrac14, \tfrac12]$ ve $[\tfrac12, 1]$ üzerinde doğrusal olan ve $\varphi(0) = 0$, $\varphi(\tfrac14) = \tfrac12$, $\varphi(\tfrac12) = \tfrac34$ ve $\varphi(1) = 1$ koşullarını sağlayan dönüşüm olsun. $[0, \tfrac14]$ üzerinde hem $(f \cdot g) \cdot h$ hem de $(f \cdot (g \cdot h)) \circ \varphi$, $f(4s)$'dir. $[\tfrac14, \tfrac12]$ üzerinde ikisi de $g(4s - 1)$'dir ve $[\tfrac12, 1]$ üzerinde ikisi de $h(2s - 1)$'dir. Demek ki $(f \cdot g) \cdot h = (f \cdot (g \cdot h)) \circ \varphi$ olur ve @lem:fgrp-reparametrize uygulanır.
2. $\varphi(s) = \max(0, 2s - 1)$ olsun. O zaman $c_x \cdot f = f \circ \varphi$ olur. $\psi(s) = \min(2s, 1)$ olsun. O zaman $f \cdot c_y = f \circ \psi$ olur.
3. Şunu tanımlayın:
$$ H(s, t) = \begin{cases} f(2s(1 - t)) & 0 \le s \le \tfrac12 , \\ f((2 - 2s)(1 - t)) & \tfrac12 \le s \le 1 . \end{cases} $$
$s = \tfrac12$'de ikisi de $f(1 - t)$ verir, bu yüzden $H$ süreklidir. $H(s, 0) = (f \cdot \bar{f})(s)$, $H(s, 1) = x$ ve $H(0, t) = H(1, t) = x$ olur. Demek ki $H$, $f \cdot \bar{f}$'den $c_x$'e bir yol homotopisidir. $t$ anında yol, $f$ boyunca $f(1 - t)$'ye kadar gider ve geri döner. $\bar{f}$'nin ters yolu $f$ olduğundan, ikinci iddia birinci iddianın $\bar{f}$ için olan hâlidir.
:::

::: lean prop:fgrp-path-laws
:::

@fig:fgrp-associativity, 1. maddedeki homotopiyi karede çizer. Alt kenar $\tfrac14$ ve $\tfrac12$'de, üst kenar $\tfrac12$ ve $\tfrac34$'te bölünür. Bölme noktalarını birleştiren doğru parçaları üzerinde homotopi $f$, $g$ ya da $h$'nin aynı noktasından geçer. Böylece kare, her yol için bir tane olmak üzere üç parçaya ayrılır.

::: figure fig:fgrp-associativity {fig=g5-fgrp-associativity width=0.75}
Alttaki $(f \cdot g) \cdot h$'den üstteki $f \cdot (g \cdot h)$'ye giden homotopi. Eğik doğru parçaları $\tfrac14$ ve $\tfrac12$ bölme noktalarını $\tfrac12$ ve $\tfrac34$'e bağlar. Her yatay doğru, karenin üç parçasının verdiği hızlarla sırayla $f$, $g$ ve $h$'den geçer.
:::

Bu üç kural, yol sınıflarının, her oku tersinir olan bir kategorinin okları gibi, yani F6 anlamındaki bir grupoidin okları gibi bileştiğini söyler. Kısım 2.3, çarpımın her zaman tanımlı olduğu, tek bir noktadaki ilmekleri seçer.

::: check chk:fgrp-path-homotopy
1. $f(s) = (\cos \pi s, \sin \pi s)$ ve $g(s) = (\cos \pi s, -\sin \pi s)$, $(1, 0)$'dan $(-1, 0)$'a giden iki yol olsun. $\mathbb{R}^2$'de yol homotop mudurlar? Doğru homotopisi $\mathbb{R}^2 \setminus \{ 0 \}$ içinde kalır mı?
2. $(f \cdot g) \cdot h$, bir dönüşüm olarak $f \cdot (g \cdot h)$'ye eşit midir? $(f \cdot g) \cdot h$, $s = \tfrac12$ anında hangi noktadadır?
3. $f \cdot c_y$'yi $f \circ \psi$ olarak yazın ve $\psi$'nin formülünü $[0, \tfrac12]$ ve $[\tfrac12, 1]$ üzerinde kontrol edin.
:::
