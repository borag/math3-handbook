---
title: Sonsuza ıraksamak
source: content/N1-calculus/02-sequences/07-seq-infinity.md
source_hash: "a12ed0ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ıraksak dizinin limiti yoktur, ama ıraksak diziler farklı biçimlerde davranır. @fig:seq-divergent-gallery içindeki resim bunlardan üçünü gösteriyor. $(-1)^n$ dizisi sınırlı kalır ve iki değer arasında gidip gelir. Çift $n$ için $n$'ye, tek $n$ için 0'a eşit olan dizi sınırsızdır, ama tekrar tekrar 0'a döner. $\sqrt{n}$ dizisi her yüksekliği geçer ve onun üstünde kalır. Bunlardan yalnızca sonuncusu aşağıdaki anlamda sonsuza ıraksar.

::: figure fig:seq-divergent-gallery {fig=n1-divergent-gallery width=1}
$n = 1$ ile 20 arasında üç ıraksak dizi. (a) $(-1)^n$ sınırlıdır ve limiti yoktur. (b) Çift $n$ için $n$'ye, tek $n$ için 0'a eşit olan dizi sınırsızdır, ama sonsuza ıraksamaz. (c) $\sqrt{n}$ sonsuza ıraksar: $M = 3$ için (noktalı çizgi) $n > 9$ olan bütün terimler $M$'nin üstündedir.
:::

## Tanım

::: definition def:tends-to-infinity (Sonsuza ıraksamak)
Her $M \in \mathbb{R}$ için, bütün $n \ge N$ değerlerinde $a_n > M$ olacak biçimde bir $N$ varsa, $(a_n)$ dizisi **sonsuza ıraksar** (tends to infinity). Bunu $a_n \to \infty$ ya da $\lim_{n \to \infty} a_n = \infty$ diye yazarız. $-a_n \to \infty$ ise dizi $-\infty$'a ıraksar.
:::

::: lean def:tends-to-infinity
:::

Tanım, @def:sequence-limit ile aynı biçimdedir. $\lvert a_n - L \rvert < \varepsilon$ bandı $a_n > M$ yarı doğrusuna dönüşür ve meydan okuyan artık bir $\varepsilon$ genişliği yerine bir $M$ yüksekliği seçer. Sonsuza ıraksayan bir dizi sınırsızdır, bu yüzden @prop:convergent-bounded gereğince ıraksar. $\lim a_n = \infty$ gösterimi $\infty$'u bir gerçek sayı yapmaz; yalnızca ıraksamanın hangi türden olduğunu kısaca söyler.

::: example ex:seq-infinity-proofs (Yüksekliklerle ispatlar)
1. $\sqrt{n} \to \infty$. $M$ verildiğinde $N > M^2$ alın (ve $N \ge 1$ olsun). $n \ge N$ ve $M \ge 0$ için $\sqrt{n} \ge \sqrt{N} > M$ olur. $M < 0$ için her terim $M$'nin üstündedir. $M = 3$ için en küçük $N$, (c) panelindeki gibi 10'dur.
2. $(n^2 + 1)/(n + 5) \to \infty$. $n \ge 5$ için $n + 5 \le 2n$ olduğundan $(n^2 + 1)/(n + 5) > n^2/(2n) = n/2$ olur. $M$ verildiğinde $N > \max(5, 2M)$ alın.
3. $r > 1$ için $r^n \to \infty$. @prop:geometric-sequence-limit için verilen ispat, $h = r - 1$ ile $r^n \ge 1 + nh$ verir ve bu sayı $n > M/h$ için $M$'yi geçer.
:::

::: pitfall pit:seq-unbounded-not-infinity (Sınırsız olmak, sonsuza ıraksamakla aynı şey değildir)
Sınırsız bir dizinin her $M$'nin üstünde terimleri vardır, ama bunlar terimlerin yalnızca bazılarıdır. Sonsuza ıraksamak ise bir $N$'den itibaren bütün terimlerin $M$'nin üstünde olmasını ister. @fig:seq-divergent-gallery içindeki resmin (b) panelindeki dizinin her yüksekliğin üstünde terimleri vardır, ama sonsuz sayıda terimi de 0'a eşittir. Bu dizi sonsuza ıraksamaz.
:::

## Kurallar

::: proposition prop:seq-reciprocal-infinity (Çarpmaya göre tersler)
1. $a_n \to \infty$ ise $1/a_n \to 0$.
2. $a_n \to 0$ ve bütün $n$ için $a_n > 0$ ise $1/a_n \to \infty$.
:::

::: proof
1. $\varepsilon > 0$ olsun. $n \ge N$ için $a_n > 1/\varepsilon$ olmasını sağlayan bir $N$ alın. O zaman $n \ge N$ için $0 < 1/a_n < \varepsilon$ olur.
2. $M > 0$ olsun. $n \ge N$ için $\lvert a_n \rvert < 1/M$ olmasını sağlayan bir $N$ alın. O zaman $0 < a_n < 1/M$ olur, yani $n \ge N$ için $1/a_n > M$ olur. $M \le 0$ için her $1/a_n$ terimi $M$'nin üstündedir.
:::

::: lean prop:seq-reciprocal-infinity
:::

Madde 2'deki $a_n > 0$ koşulu gereklidir. $(-1)^n/n$ dizisi 0'a yakınsar, ama $1/a_n = (-1)^n n$ büyük pozitif ve büyük negatif değerler alır ve ne $\infty$'a ne de $-\infty$'a ıraksar.

::: proposition prop:seq-infinity-rules (Sonsuz limitler için kurallar)
$a_n \to \infty$ olsun.

1. $(b_n)$ alttan sınırlıysa $a_n + b_n \to \infty$. Özellikle bu, $b_n \to \infty$ ya da $(b_n)$ yakınsak olduğunda geçerlidir.
2. $n \ge N_0$ için $b_n \ge c$ olmasını sağlayan bir $c > 0$ ve bir $N_0$ varsa $a_n b_n \to \infty$. Özellikle bu, $b_n \to b > 0$ ya da $b_n \to \infty$ olduğunda geçerlidir.
3. Bütün $n$ için $b_n \ge a_n$ ise $b_n \to \infty$.
:::

::: proof
1. Bütün $n$ için $b_n \ge K$ olsun. $M$ verildiğinde, $n \ge N$ için $a_n > M - K$ olmasını sağlayan bir $N$ alın. O zaman $n \ge N$ için $a_n + b_n > M$ olur. Yakınsak bir dizi sınırlıdır (@prop:convergent-bounded) ve sonsuza ıraksayan bir dizinin 0'ın altında yalnızca sonlu sayıda terimi vardır, bu yüzden her iki durumda da $(b_n)$ alttan sınırlıdır.
2. $M > 0$ verildiğinde, $n \ge N$ için $a_n > M/c$ olmasını sağlayan bir $N \ge N_0$ alın. O zaman $a_n b_n > (M/c) c = M$ olur. $b_n \to b > 0$ ise $\varepsilon = b/2$ alın; bir $N_0$ indisinden itibaren $b_n > b/2 = c$ olur.
3. $M$ verildiğinde, $(a_n)$ için işe yarayan $N$ aynı zamanda $(b_n)$ için de işe yarar.
:::

::: lean prop:seq-infinity-rules
:::

$\infty - \infty$ için ya da $0 \cdot \infty$ için bir kural yoktur. $a_n = n$ ile $(n + c) - n = c$, $n^2 - n$ ve $n - n^2$ farklarından ilki $c$'ye yakınsar, öbür ikisi sırasıyla sonsuza ve $-\infty$'a ıraksar. $(1/n) \cdot n^2$, $(1/n^2) \cdot n$ ve $(c/n) \cdot n$ çarpımlarından ilki sonsuza ıraksar, öbür ikisi sırasıyla 0'a ve $c$'ye yakınsar. Bu tür biçimlere belirsiz biçimler denir: parçaların limitleri sonucun limitini belirlemez.

::: check chk:seq-infinity
1. $n^2 - 10n \to \infty$ olduğunu tanımdan ispatlayın.
2. $a_n \to \infty$ ve $b_n \to \infty$ olan, ama $a_n - b_n$ dizisinin ne sonlu ne de sonsuz bir limitinin olduğu bir dizi çifti verin.
3. ($\sin$ ve $\pi$ okuldaki gibi kullanılır; Bölüm 16 bunları tanımlar.) $n \sin(n\pi/2)$ sonsuza ıraksar mı? Sınırlı mıdır?
:::
