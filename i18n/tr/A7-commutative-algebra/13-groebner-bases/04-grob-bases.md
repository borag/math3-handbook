---
title: "Gröbner tabanları"
source: content/A7-commutative-algebra/13-groebner-bases/04-grob-bases.md
source_hash: "c61fe8ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$xy - 1$ ve $y^2 - 1$'e bölme $x - y$'yi kaçırdı, çünkü $x$, $xy$'nin ya da $y^2$'nin bir katı değildir. Hiçbir baş tek terimliyi kaçırmayan üreteçler isteriz.

::: definition def:grob-basis (Gröbner tabanı)
Bir tek terimli sıralamasını sabit tutun ve $I$, $P$'nin bir ideali olsun. $I$'nın, baş tek terimlileri $\operatorname{in}(I)$'yı üreten sıfırdan farklı elemanlarının sonlu bir $G$ kümesine $I$'nın bir **Gröbner tabanı** (Gröbner basis) denir.
:::

::: lean def:grob-basis
:::

A4, @lem:noeth-monomial-membership gereğince koşul, sıfırdan farklı her $f \in I$ için, $g \in G$ olmak üzere bir $\mathrm{LM}(g)$'nin $\mathrm{LM}(f)$'yi böldüğünü söyler. Boş küme $(0)$'ın Gröbner tabanıdır ve $\{1\}$, $P$'nin bir Gröbner tabanıdır. Sıfırdan farklı bir $(g)$ esas idealinin $\{g\}$ Gröbner tabanı vardır, çünkü $\mathrm{LM}(hg) = \mathrm{LM}(h)\,\mathrm{LM}(g)$'dir. $\{xy - 1, y^2 - 1\}$ kümesi, ürettiği idealin bir Gröbner tabanı değildir. Tanım sıralamaya bağlıdır.

::: proposition prop:grob-exists (Her idealin bir Gröbner tabanı vardır)
Bir tek terimli sıralamasını sabit tutun ve $I$, $P$'nin bir ideali olsun.

1. $I$'nın bir Gröbner tabanı vardır.
2. $I$'nın her Gröbner tabanı $I$'yı üretir.
:::

::: proof
*Madde 1.* $I = (0)$ ise boş kümeyi alın. Değilse Dickson lemmasını (A4, @thm:noeth-dickson), $f \in I$ sıfırdan farklı olmak üzere $\mathrm{LM}(f)$ tek terimlilerinin kümesine uygulayın. Bunların sonlu sayıda olanı, $g_i \in I$ olmak üzere $\mathrm{LM}(g_1), \dots, \mathrm{LM}(g_s)$, $\operatorname{in}(I)$'yı üretir.

*Madde 2.* $f \in I$ olsun ve $f$'yi, $r$ kalanıyla, $G$ Gröbner tabanının elemanlarına bölün. O zaman $r = f - \sum_i q_i g_i$, $I$'nın içindedir. $r \ne 0$ ise $\mathrm{LM}(r) \in \operatorname{in}(I)$ bir $\mathrm{LM}(g_i)$'ye bölünür; bu, @thm:grob-division teoreminin 1. özelliğiyle çelişir. Demek ki $r = 0$'dır ve $f$, $G$'nin ürettiği idealin içindedir.
:::

::: lean prop:grob-exists
:::

A4 bu argümanı lex'te Hilbert taban teoremini ispatlamak için kullandı (@prop:noeth-leading-terms). $\operatorname{in}(I)$, $I$'nın bütün elemanlarını işe kattığından bu, $G$'yi bulmak için bir yöntem vermez.

::: proposition prop:grob-unique-remainder (Kalan biriciktir)
Bir tek terimli sıralamasını sabit tutun. $G$, bir $I$ idealinin bir Gröbner tabanı ve $f \in P$ olsun.

1. $f - r \in I$ olan ve hiçbir terimi $\operatorname{in}(I)$ içinde olmayan tek bir $r \in P$ vardır.
2. Bu $r$, $G$'nin elemanları hangi sırada olursa olsun, $f$'nin $G$'ye bölünmesinden kalandır.
:::

::: proof
$f$'yi, $r$ kalanıyla, $G$'ye bölün. O zaman @eq:grob-division gereğince $f - r \in I$ olur. $r$'nin hiçbir terimi, $g \in G$ olmak üzere bir $\mathrm{LM}(g)$'ye bölünmez. Bu tek terimliler $\operatorname{in}(I)$'yı üretir, dolayısıyla $r$'nin hiçbir terimi $\operatorname{in}(I)$ içinde değildir. Bu, varlığı ispatlar.

$r'$ aynı iki özelliği taşısın. O zaman $r - r' = (f - r') - (f - r)$, $I$'nın içindedir. $0$ değilse baş tek terimlisi $\operatorname{in}(I)$ içindedir. Ama bu tek terimli $r$'de ya da $r'$'de bulunur; bu bir çelişkidir. Demek ki $r = r'$ olur. Bu, 1. maddeyi ispatlar. Kalan, $G$'nin her sırası için iki özelliği taşır; bu da 2. maddeyi ispatlar.
:::

::: lean prop:grob-unique-remainder
:::

1\. madde $G$'den söz etmez. Demek ki $r$ yalnızca $f$'ye, $I$'ya ve tek terimli sıralamasına bağlıdır ve ona *$f$'nin $I$ modülünde kalanı* deriz.

::: corollary cor:grob-membership (Üyelik)
$G$, $I$'nın bir Gröbner tabanı ve $f, f' \in P$ olsun. O zaman ancak ve ancak $f$'nin $G$'ye bölünmesinden kalan $0$ ise $f \in I$'dır. Daha genel olarak, ancak ve ancak $f$ ve $f'$'nün kalanı aynı ise $f - f' \in I$'dır.
:::

::: proof
$r, r'$ iki kalan olsun. $r = r'$ ise $f - f' = (f - r) - (f' - r')$, $I$'nın içindedir. $f - f' \in I$ ise $f - r'$ de $I$'nın içindedir, dolayısıyla $r'$, $f$'nin kalanının iki özelliğini de taşır ve $r' = r$ olur. $f' = 0$ için $r' = 0$'dır; bu, birinci iddiadır.
:::

::: lean cor:grob-membership
:::

## Bir merdiven

$k[x, y]$ içinde grlex ile $I = (x^3 - y^2,\ xy^2 - x)$ olsun. Şu denklem
$$ x^2(xy^2 - x) - (y^2 - 1)(x^3 - y^2) = y^4 - y^2 $$ {#eq:grob-staircase}
baş tek terimlisi olan $y^4$, $x^3$'ün ya da $xy^2$'nin katı olmayan bir eleman verir. @sec:grob-buchberger, $x^3 - y^2$, $xy^2 - x$, $y^4 - y^2$'nin bir Gröbner tabanı oluşturduğunu gösterecektir. Demek ki $\operatorname{in}(I) = (x^3, xy^2, y^4)$ olur. @fig:grob-staircase, $\operatorname{in}(I)$'nın tek terimlilerini bir merdivenle sınırlanan bir bölge olarak çizer. $I$ modülünde bir kalan, merdivenin altındaki sekiz tek terimlinin, yani $1, y, y^2, y^3, x, xy, x^2, x^2y$'nin bir bileşimidir.

::: figure fig:grob-staircase {fig=a7-grob-staircase width=0.6}
$(a, b)$ noktası $x^a y^b$'yi temsil eder. Gölgeli bölgede $\operatorname{in}(I) = (x^3, xy^2, y^4)$'ün tek terimlileri vardır. Köşelerindeki içi dolu noktalar üç elemanın baş tek terimlileridir. İçi boş sekiz nokta, $\operatorname{in}(I)$'nın dışındaki tek terimlilerdir.
:::

Örneğin bölme $x^4$'ü $xy^2$'ye, sonra $x$'e çevirir; $y^5$'i ise $y^3$'e çevirir. Demek ki $x^4 + y^5$'in kalanı $x + y^3$'tür ve $x^4 + y^5$, $I$'nın içinde değildir.

::: check chk:grob-bases
1. $\{x - y,\ x - z\}$, lex'te, ürettiği idealin bir Gröbner tabanı mıdır?
2. $G$, $I$'nın bir Gröbner tabanı ve $g \in I$ sıfırdan farklı olsun. $G \cup \{g\}$, $I$'nın bir Gröbner tabanı mıdır?
3. $x^3y^2 - y^2$'nin $I = (x^3 - y^2, xy^2 - x)$ içinde olup olmadığına merdivenle karar verin.
:::
