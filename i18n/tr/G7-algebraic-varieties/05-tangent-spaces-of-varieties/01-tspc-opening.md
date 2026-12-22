---
title: "Türevsiz bir köşe"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/01-tspc-opening.md
source_hash: "19589705"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktadan geçen doğrular

Bir doğru bir eğriyle $p$'de çift katlı bir sıfırla kesişiyorsa ona $p$'de değer. Bunun için yalnızca polinomlar gerekir. $F = xz - y^2$ olmak üzere $X = V(F) \subseteq \mathbb{A}^3$ konisini ve $X$'in bir $p$ noktasından geçen, yönü $v = (a, b, c) \ne 0$ olan bir doğruyu alın. Doğrunun $p + tv$ noktalarını denkleme koyarız ve $t$'nin kuvvetlerine bakarız.

$p = (1, 1, 1)$'de şunu elde ederiz:
$$ F(p + tv) = (1 + ta)(1 + tc) - (1 + tb)^2 = t(a + c - 2b) + t^2(ac - b^2) . $$ {#eq:tspc-cone-line}
$p$, $X$ üzerinde olduğundan sabit terim yoktur. Doğrunun $t = 0$'da ancak ve ancak $a + c = 2b$ ise çift katlı bir sıfırı vardır. Bu yönler bir düzlem, $p$'deki teğet düzlemi oluşturur. Karakteristik $2$'de koşul $a + c = 0$'dır ve bu da bir düzlemdir.

$o = (0, 0, 0)$ tepe noktasında $F(tv) = t^2(ac - b^2)$ elde ederiz. Şimdi $o$'dan geçen her doğrunun, koniden hemen ayrılan doğruların da, en az çift katlı bir sıfırı vardır. Demek ki koşul bir düzlem değil, $k^3$'ün tamamını seçer.

Yüzeyin boyutu her yerde $2$'dir, dolayısıyla tepe noktasında gereğinden çok teğet yön vardır. Bu bölüm $2$'den $3$'e sıçrayışı ölçer.

## Düzlem eğrileri

::: example ex:tspc-orders (Orijinde değme mertebeleri)
$\operatorname{char} k \ne 2$ ve $v = (a, b) \ne 0$ olsun. $(ta, tb)$'yi orijinden geçen üç eğrinin denklemine koyarız (@fig:tspc-lines).

- $y - x^2 = 0$ parabolü $tb - t^2a^2$ verir. Sıfır basittir; yalnızca $b = 0$ doğrusu üzerinde çift katlıdır. Demek ki tek bir teğet doğru vardır: $x$ ekseni.
- $y^2 - x^2 - x^3 = 0$ düğümlü eğrisi $t^2(b^2 - a^2) - t^3a^3$ verir. Her doğrunun en az çift katlı bir sıfırı vardır. $b = \pm a$ doğrularının üç katlı bir sıfırı vardır. Bunlar orijinde kesişen iki yayın teğetleridir.
- $y^2 - x^3 = 0$ sivri noktalı eğrisi $t^2b^2 - t^3a^3$ verir. Her doğrunun en az çift katlı bir sıfırı vardır ve $b = 0$'ın üç katlı bir sıfırı vardır.
:::

::: figure fig:tspc-lines {fig=g7-tspc-lines width=0.95}
Orijinden geçen doğrular ve bunların bir parabolle, düğümlü bir eğriyle ve sivri noktalı bir eğriyle değme mertebeleri. Kesikli doğruların mertebesi genel bir doğrununkinden yüksektir.
:::

Parabol için teğet yönler bir doğru, öteki iki eğri için $k^2$ düzlemini oluşturur. Düğümde eğrinin iki yayı kesişir. Sivri noktada hiçbir şey kesişmez, yine de türev bir köşe bulur: $y^2 - x^3$'ün bütün birinci türevleri orijinde $0$'dır.

Sıfırının mertebesi $3$ ya da daha yüksek olan doğrular daha ince bilgi verir ve Bölüm 6 bunu kullanır. Bu bölümde yalnızca doğrusal kısım önemlidir.

::: check chk:tspc-opening
1. $(1, 1)$'den geçen doğru hangi yönler için $y^2 = x^3$ sivri noktalı eğrisine bu noktada değer? $2$ ve $3$ karakteristiklerine de bakın.
2. Orijinden geçen ve üzerinde $x^2 + y^2 - 2x$'in orijinde en az çift katlı bir sıfırı olan bütün doğruları her karakteristikte bulun.
3. $\{ (0, 0, t) \}$ doğrusu $xz = y^2$ konisinin üzerindedir. $F(tv)$'nin bu doğru üzerindeki sıfırının mertebesi nedir ve bu, $(0, 0, 1)$ noktasında bir teğet doğru mudur?
:::
