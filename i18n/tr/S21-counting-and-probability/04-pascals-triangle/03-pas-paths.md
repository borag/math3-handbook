---
title: "Izgara üzerindeki yollar"
source: content/S21-counting-and-probability/04-pascals-triangle/03-pas-paths.md
source_hash: "f594664b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasabanın sokakları kare bir ızgara oluşturur. Mia, $(0, 0)$ köşesinden $(4, 3)$ köşesine yürür: 4 blok doğuya, 3 blok kuzeye. Yürüyüşü kısa tutmak için her blok doğuya ya da kuzeye gider. Kaç farklı yürüyüş vardır?

Izgarayı, koordinatları tam sayı olan $(x, y)$ noktalarıyla düzlemde çizeriz. Sağa atılan bir adım $x$'e 1 ekler, yukarı atılan bir adım $y$'ye 1 ekler.

::: definition def:pas-path (Kafes yolu)
Her adımı bir birim sağa ya da bir birim yukarı giden, ızgara üzerinde bir noktadan başka bir noktaya giden yola **kafes yolu** denir. Sağa atılan adımı R, yukarı atılan adımı U ile yazarız.
:::

Yani bir kafes yolu, R ve U harflerinden oluşan bir dizgidir. RRURUUR yürüyüşü 2 blok sağa, 1 blok yukarı, 1 blok sağa, 2 blok yukarı ve 1 blok sağa gider. $(4, 3)$ noktasında biter.

::: theorem thm:pas-paths (Kafes yollarının sayısı)
$a$ ve $b$, $a, b \ge 0$ olan doğal sayılar olsun. $(0, 0)$ noktasından $(a, b)$ noktasına giden kafes yollarının sayısı şudur:
$$ \binom{a + b}{a} = \frac{(a + b)!}{a! \, b!}. $$
:::

::: proof
$(0, 0)$ noktasından $(a, b)$ noktasına giden bir kafes yolunun tam $a$ tane R adımı ve tam $b$ tane U adımı vardır, yani $a + b$ adımı vardır. Dizgisi $a + b$ harflidir ve bunların $a$ tanesi R'dir. Farklı yolların dizgileri farklıdır ve böyle her dizgi $(a, b)$ noktasında biten bir yol verir. Yani yollar dizgilerle eşleşir.

$a + b$ harfli ve $a$ tane R içeren bir dizgi, R harflerinin yerleriyle belirlenir. Bu yerler, $a + b$ yerin $a$ elemanlı bir alt kümesini oluşturur, bu yüzden $\binom{a + b}{a}$ dizgi vardır. Formül hem @thm:cmb-formula hem de @thm:pmn-repeats gereğince elde edilir.
:::

Mia için $a = 4$ ve $b = 3$ olduğundan $\binom{7}{4} = 35$ yürüyüş vardır.

## Izgara ve üçgen

Yolları saymanın ikinci bir yolu, her noktaya bir sayı yazmaktır. $x, y \ge 1$ olmak üzere $(x, y)$ noktasına giden bir yol, son adımıyla ulaşır. Son adım R ise yol $(x - 1, y)$ noktasından gelir. Son adım U ise yol $(x, y - 1)$ noktasından gelir. Böylece toplama yoluyla sayma ilkesine göre şu eşitlik vardır:
$$ \text{(şu noktaya giden yollar: } (x, y)) = \text{(şu noktaya giden yollar: } (x - 1, y)) + \text{(şu noktaya giden yollar: } (x, y - 1)). $$
$x = 0$ ve $y = 0$ kenarlarında her noktaya giden tek bir yol vardır. @fig:pas-paths, Mia'nın ızgarası için sayıları gösteriyor.

::: figure fig:pas-paths {fig=s21-pas-paths width=0.6}
$(0, 0)$ noktasından ızgaranın her noktasına giden kafes yollarının sayısı. Her sayı, solundaki sayı ile altındaki sayının toplamıdır. RRURUUR yolu renklidir.
:::

$n = x + y$ ve $k = x$ ile bu toplam, Pascal kuralıdır: $\binom{x + y}{x} = \binom{x + y - 1}{x - 1} + \binom{x + y - 1}{x}$. Izgaranın her $x + y = n$ eğik doğrusu üzerindeki sayılar, Pascal üçgeninin $n$. satırıdır. Yani ızgara, $45^\circ$ döndürülmüş üçgendir.

::: example ex:pas-through (Bir köşeden geçen yollar)
Mia'nın yürüyüşlerinden kaçı $(2, 2)$ köşesinden geçer? $(2, 2)$ noktasından geçen bir yürüyüşün iki parçası vardır. $(0, 0)$ noktasından $(2, 2)$ noktasına $\binom{4}{2} = 6$ yol vardır. $(2, 2)$ noktasından $(4, 3)$ noktasına yürüyüş 2 R adımı ve 1 U adımı ister, yani $\binom{3}{2} = 3$ yol vardır. Çarpma yoluyla sayma ilkesine göre $(2, 2)$ noktasından geçen $6 \cdot 3 = 18$ yürüyüş vardır. Diğer $35 - 18 = 17$ yürüyüş $(2, 2)$ noktasından geçmez.
:::

$(p, q)$ noktasından $(p + a, q + b)$ noktasına giden kafes yollarının sayısı da $\binom{a + b}{a}$ olur, çünkü yalnızca R ve U adımlarının sayıları önemlidir.

::: example ex:pas-blocked (Kapalı bir sokak)
$(1, 1)$ noktasından $(2, 1)$ noktasına giden blok kapalıdır. $(0, 0)$ noktasından $(3, 2)$ noktasına giden yollardan kaçı bu bloğu kullanmaz? Bütün yollar: $\binom{5}{3} = 10$. Bloğu kullanan bir yol, $(0, 0)$ noktasından $(1, 1)$ noktasına 2 yolla, $(2, 1)$ noktasından $(3, 2)$ noktasına 2 yolla gider. Yani kapalı bloğu $2 \cdot 2 = 4$ yol kullanır ve $10 - 4 = 6$ yol kullanmaz.
:::

::: pitfall pit:pas-not-power ($2^{a + b}$ değildir)
Her adım R ya da U'dur ve $(a, b)$ noktasına giden bir yolun $a + b$ adımı vardır. Ama yolların sayısı $2^{a + b}$ değildir. $a + b$ harfli R ve U dizgileri $2^{a + b}$ tanedir ve bunların çoğunda tam $a$ tane R yoktur. $(2, 2)$ için $2^4 = 16$ dizgi var ama yalnızca $\binom{4}{2} = 6$ yol var.
:::

::: check chk:pas-paths
1. $(0, 0)$ noktasından $(3, 3)$ noktasına kaç kafes yolu gider?
2. URRURRU yolunu çizin. Yol nerede biter?
3. $(0, 0)$ noktasından $(5, 2)$ noktasına kaç kafes yolu gider? Sayıyı iki yolla bulun: @thm:pas-paths ile ve ızgaranın noktalarına yazılan sayılarla.
4. $(0, 0)$ noktasından $(4, 4)$ noktasına giden kafes yollarından kaçı $(1, 3)$ noktasından geçer?
:::
