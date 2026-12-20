---
title: Bir çarpımın işareti
source: content/S17-functions-and-graphs/12-sign-charts/01-sgn-chart.md
source_hash: "1b2b81bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(-3) \cdot (-5) \cdot 7 \cdot (-2)$ sayısı pozitif mi, negatif mi? Bunu bilmek için çarpma yapmamız gerekmez. Dört çarpanın üçü negatiftir. Negatif çarpanların her çifti pozitif bir çarpım verir, bu yüzden bir negatif çarpan artar ve çarpım negatiftir. Bu kısımda bu kuralı $x$ içeren ifadeler için kullanacağız. Birinci dereceden bir çarpan işaretini yalnızca bir noktada değiştirir. Bu yüzden birinci dereceden çarpanların çarpımı bu noktalar arasında işaretini korur ve kısa bir tablo işareti her yerde gösterir.

## Çarpımlar ve bölümler

Her gerçek sayı pozitif, negatif ya da 0'dır. Buna sayının işareti deriz. 0'ın işareti 0'dır.

::: proposition prop:sgn-product (Bir çarpımın işareti)
$a_1, a_2, \ldots, a_n$ sayıları 0 olmayan sayılar olsun ve $m$ bunlardan kaçının negatif olduğunu göstersin. O zaman $a_1a_2\cdots a_n$ çarpımı $m$ çiftse pozitif, $m$ tekse negatiftir.
:::

::: proof
@prop:abs-cases ile, $a_i > 0$ ise $a_i = \lvert a_i \rvert$ ve $a_i < 0$ ise $a_i = -\lvert a_i \rvert$ olur. Buna göre şu eşitlik vardır:
$$ a_1a_2\cdots a_n = (-1)^m \, \lvert a_1 \rvert \, \lvert a_2 \rvert \cdots \lvert a_n \rvert. $$
$\lvert a_i \rvert$ sayıları pozitiftir, bu yüzden çarpımları pozitiftir. $(-1)^m$ sayısı $m$ çiftse 1, $m$ tekse $-1$'dir. Böylece çarpım $(-1)^m$'nin işaretini taşır.
:::

Çarpanlardan biri 0 ise çarpım 0'dır. Hiçbir çarpan 0 değilse çarpım 0 değildir. Bu, S15'teki sıfır çarpım özelliğidir (@thm:zp-zero-product). Bir bölüm de çarpımla aynı kurala uyar.

::: proposition prop:sgn-quotient (Bir bölümün işareti)
$a$ ve $b$, $b \ne 0$ olan sayılar olsun. O zaman $\frac{a}{b}$ ile $ab$ aynı işarete sahiptir. Özel olarak, ancak ve ancak $ab > 0$ ise $\frac{a}{b} > 0$ olur, ancak ve ancak $ab < 0$ ise $\frac{a}{b} < 0$ olur.
:::

::: proof
$b \ne 0$ olduğundan $b^2$ sayısı pozitiftir ve şu eşitlik vardır:
$$ \frac{a}{b} = \frac{ab}{b^2}. $$
Pozitif bir sayıya bölmek sıralamayı değiştirmez (@prop:ine-moves). Bu yüzden $ab > 0$ ise $\frac{ab}{b^2} > 0$, $ab < 0$ ise $\frac{ab}{b^2} < 0$ olur. $ab = 0$ ise $\frac{a}{b} = 0$ olur.
:::

Bu yüzden bir bölümün işareti için pay ve paydadaki negatif çarpanları birlikte sayarız. Örneğin $\frac{(-2)(-7)}{(-3) \cdot 5}$ ifadesinde üç negatif çarpan vardır, bu yüzden ifade negatiftir.

## Birinci dereceden çarpanlar

::: lemma lem:sgn-linear (Birinci dereceden bir çarpanın işareti)
$a \ne 0$ ve $b$ sayılar olsun ve $r = -\frac{b}{a}$ olsun. O zaman $ax + b = a(x - r)$ olur. $x > r$ için $ax + b$ sayısı $a$'nın işaretini taşır. $x < r$ için ters işareti taşır ve $x = r$ için 0'dır.
:::

::: proof
$a(x - r) = ax + a \cdot \frac{b}{a} = ax + b$ olur. $x > r$ ise $x - r > 0$ olur, bu yüzden @prop:sgn-product ile $a(x - r)$ sayısı $a$'nın işaretini taşır. $x < r$ ise $x - r < 0$ olur ve çarpım ters işareti taşır. $x = r$ ise $x - r = 0$ olur.
:::

Örneğin $2x - 6 = 2(x - 3)$ ifadesi $x < 3$ için negatif, $x > 3$ için pozitiftir. Ama $6 - 2x = -2(x - 3)$ ifadesi, katsayısı $-2$ negatif olduğu için, $x < 3$ için pozitif, $x > 3$ için negatiftir. @fig:sgn-factors iki doğruyu gösteriyor.

::: figure fig:sgn-factors {fig=s17-sgn-factors width=0.8}
$y = 2x - 6$ ve $y = 6 - 2x$ doğruları. İkisi de $x$ eksenini 3'te keser. Birincisi 3'ün solunda eksenin altında, sağında üstündedir. İkincisi bunun tersini yapar.
:::

## Kökler arasında sabit işaret

Sıradaki teorem bütün bölümün temelidir. İçindeki kökler tekrar edebilir.

::: theorem thm:sgn-constant (Bir çarpım kökler arasında işaretini korur)
$c \ne 0$ ve $r_1 \le r_2 \le \cdots \le r_n$ olmak üzere $f$ şöyle olsun:
$$ f(x) = c(x - r_1)(x - r_2)\cdots(x - r_n), $$
$r_0 = -\infty$ ve $r_{n+1} = \infty$ alalım. O zaman 0'dan $n$'ye kadar her $k$ için, $(r_k, r_{k+1})$ aralığının her noktasında $f(x)$ sayısı $(-1)^{n-k}c$'nin işaretini taşır. Özel olarak, $(r_n, \infty)$ üzerinde $f(x)$ sayısı $c$'nin işaretini taşır.
:::

::: proof
$x$, $(r_k, r_{k+1})$ aralığında bir sayı olsun, yani $r_k < x < r_{k+1}$. $i \le k$ için $r_i \le r_k < x$ olur, bu yüzden $x - r_i > 0$ olur. $i \ge k + 1$ için $x < r_{k+1} \le r_i$ olur, bu yüzden $x - r_i < 0$ olur. Böylece $x - r_1, \ldots, x - r_n$ çarpanlarından tam olarak $n - k$ tanesi negatiftir ve hiçbiri 0 değildir. @prop:sgn-product ile bu çarpım $(-1)^{n-k}$'nin işaretini taşır. O zaman bu çarpanın $c$ ile çarpımı olan $f(x)$ sayısı $(-1)^{n-k}c$'nin işaretini taşır. $k = n$ için üs 0'dır ve işaret $c$'nin işaretidir.
:::

İki kök eşitse, örneğin $r_k = r_{k+1}$ ise, $(r_k, r_{k+1})$ aralığı boştur ve teorem bu aralık hakkında bir şey söylemez. Kısım 2 bu tekrar eden köklere bakar.

::: corollary cor:sgn-alternate (Basit köklerde işaretler dönüşümlü olur)
@thm:sgn-constant içindeki kökler birbirinden farklıysa, yani $r_1 < r_2 < \cdots < r_n$ ise, $f$ fonksiyonu $(r_n, \infty)$ üzerinde $c$'nin işaretini taşır ve işareti her kökte değişir.
:::

::: proof
$(r_k, r_{k+1})$ aralığından solundaki $(r_{k-1}, r_k)$ aralığına geçerken $n - k$ üssü 1 artar. Bu yüzden $(-1)^{n-k}c$'nin işareti değişir.
:::

Bu yüzden birinci dereceden çarpanların bir çarpımının işaretini bilmek için hiç deneme noktasına ihtiyacımız yoktur. Her aralıktaki işaret, çarpanları saymaktan gelir.

## İşaret tabloları

::: definition def:sgn-chart (İşaret tablosu)
Bir ifade, işaretlerini bildiğimiz çarpanların bir çarpımı ya da bölümü olsun. İfadenin **işaret tablosu** bir tablodur. Üst satırı, bir çarpanın 0 olduğu noktaları artan sırayla ve bu noktalar arasındaki açık aralıkları sıralar. Sonraki her satır, bir çarpanın her aralıktaki ve her noktadaki işaretini verir. Son satır bütün ifadenin işaretini verir.
:::

Paydadaki bir çarpanın 0 olduğu noktada son satır “tanımsız” der, çünkü ifadenin orada değeri yoktur. Bir eşitsizliği çözmek için tabloyu okuruz: $f(x) > 0$ eşitsizliğinin çözümleri son satırda $+$ olan aralıklardır, $f(x) \ge 0$ eşitsizliğinin çözümleri ise 0 olan noktaları da içerir.

::: example ex:sgn-chart-cubic (Açılıştaki tablo)
$(x + 2)(x - 1)(x - 3) > 0$ ve $(x + 2)(x - 1)(x - 3) \le 0$ eşitsizliklerini çözün.

Çarpanlar $-2$, 1 ve 3'te 0 olur. @lem:sgn-linear ile her çarpan sıfırının solunda negatif, sağında pozitiftir. @fig:sgn-chart tabloyu gösteriyor. Son satırda soldan sağa $-$, $+$, $-$, $+$ işaretleri vardır, @cor:sgn-alternate de böyle söyler. Böylece birinci eşitsizliğin çözüm kümesi şudur:
$$ (-2, 1) \cup (3, \infty). $$
İkinci eşitsizlik $-$ ya da 0 ister, bu yüzden çözüm kümesi $(-\infty, -2] \cup [1, 3]$ olur. Kökler bu kümeye aittir, çünkü $\le$ 0 değerine izin verir.
:::

::: figure fig:sgn-chart {fig=s17-sgn-chart width=0.85}
$(x + 2)(x - 1)(x - 3)$ ifadesinin işaret tablosu. Kesikli çizgiler $-2$, 1 ve 3 sıfırlarındadır. Her satır bir çarpanın işaretini verir. Son satırda her aralıkta $+$ ya da $-$ vardır, her sıfırda 0 vardır.
:::

::: example ex:sgn-chart-constant (Negatif bir sabit)
$-2x(x + 1)(x - 4) \ge 0$ eşitsizliğini çözün.

Sıfırlar $-1$, 0 ve 4'tür ve sabit $c = -2$'dir. İşte tablo.

| | $(-\infty, -1)$ | $-1$ | $(-1, 0)$ | $0$ | $(0, 4)$ | $4$ | $(4, \infty)$ |
|---|---|---|---|---|---|---|---|
| $-2$ | $-$ | $-$ | $-$ | $-$ | $-$ | $-$ | $-$ |
| $x$ | $-$ | $-$ | $-$ | $0$ | $+$ | $+$ | $+$ |
| $x + 1$ | $-$ | $0$ | $+$ | $+$ | $+$ | $+$ | $+$ |
| $x - 4$ | $-$ | $-$ | $-$ | $-$ | $-$ | $0$ | $+$ |
| çarpım | $+$ | $0$ | $-$ | $0$ | $+$ | $0$ | $-$ |

$(4, \infty)$ üzerinde işaret $c$'nin işaretidir, yani $-$'dir ve işaretler sola doğru dönüşümlü olur. Çözüm kümesi $(-\infty, -1] \cup [0, 4]$ olur. Deneme olarak, $x = 1$ için değer $-2 \cdot 1 \cdot 2 \cdot (-3) = 12 > 0$'dır.
:::

::: example ex:sgn-chart-sum (Karşı örnek: bir toplam çarpım değildir)
$g(x) = x(x - 2) + 1$ olsun. $x$ ve $x - 2$ çarpanlarının tablosu $x(x - 2)$ ifadesinin işaretini verir: bu ifade $(0, 2)$ üzerinde negatiftir. Ama bu $g$ hakkında hiçbir şey söylemez, çünkü $g$ bir çarpım değil, bir toplamdır. Gerçekten de $g(1) = -1 + 1 = 0$'dır ve her $x$ için şu eşitsizlik vardır:
$$ g(x) = x^2 - 2x + 1 = (x - 1)^2 \ge 0 $$
Tablo yapmadan önce bütün ifadeyi tek bir çarpım ya da tek bir bölüm olarak yazmalıyız.
:::

::: pitfall pit:sgn-reversed-factor ($r - x$ biçimindeki bir çarpan)
$(3 - x)(x + 2)$ ifadesinin tablosunda sık görülen bir hata, $3 - x$ satırına $x - 3$ için olduğu gibi 3'ün soluna $-$, sağına $+$ yazmaktır. Ama $3 - x$ ifadesi, @fig:sgn-factors içinde olduğu gibi, $x < 3$ için pozitif, $x > 3$ için negatiftir. @lem:sgn-linear lemmasını $a = -1$ ile kullanın. Ya da $3 - x = -(x - 3)$ yazın ve eksi işaretini sabite taşıyın: $(3 - x)(x + 2) = -(x - 3)(x + 2)$. O zaman $(3, \infty)$ üzerindeki işaret $-1$'in işaretidir.
:::

::: check chk:sgn-chart
1. Hesap yapmadan $\frac{(-2)^3 \cdot 5 \cdot (-4)}{-7}$ sayısının işaretini bulun.
2. $(x + 3)(x - 2)(x - 5)$ ifadesinin işaret tablosunu yapın ve $(x + 3)(x - 2)(x - 5) < 0$ eşitsizliğini çözün.
3. $x(5 - x) \ge 0$ eşitsizliğini çözün.
:::
