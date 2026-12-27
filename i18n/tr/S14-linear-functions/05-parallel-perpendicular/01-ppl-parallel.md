---
title: Paralel doğruların eğimleri eşittir
source: content/S14-linear-functions/05-parallel-perpendicular/01-ppl-parallel.md
source_hash: "4f5baba2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir demir yolunun rayları birbirinden hep aynı uzaklıkta kalmalıdır, bu yüzden hiç kesişmezler. Bir ızgara üzerinde iki ray, $y = \tfrac{1}{2}x + 3$ ve $y = \tfrac{1}{2}x - 1$ doğruları olabilir. Bölüm 3'te, eğimleri aynı ve $y$-kesenleri farklı olan iki doğrunun hiç kesişmediğini ispatladık. Burada bunun karşıtını da ispatlıyoruz: hiç kesişmeyen iki doğrunun eğimi aynıdır. Yani düşey olmayan doğrular için “paralel” ile “eğimleri eşit” aynı şeyi söyler.

## Paralel doğrular

S12'den hatırlayın: bir düzlemdeki iki doğru, hiç kesişmiyorsa paraleldir. Bu kitapta bir doğru kendisine paralel değildir: paralel doğrulardan yalnızca birbirinden farklı iki doğru için söz ederiz. @fig:ppl-parallel eğimi $\tfrac{1}{2}$ olan dört paralel doğruyu gösteriyor.

::: figure fig:ppl-parallel {fig=s14-ppl-parallel width=0.6}
$b = -3$, $-1$, 1 ve 3 için $y = \tfrac{1}{2}x + b$ doğruları. Eğimleri aynıdır, $\tfrac{1}{2}$, ve hiç kesişmezler. Her biri, $y = \tfrac{1}{2}x - 3$ doğrusunun yukarı ötelenmiş hâlidir.
:::

::: theorem thm:ppl-parallel (Paralel doğrular ve eğimler)
$L_1$ doğrusu $y = m_1 x + b_1$, $L_2$ doğrusu $y = m_2 x + b_2$ olsun ve bu doğrular farklı olsun. O zaman $L_1$ ve $L_2$, ancak ve ancak $m_1 = m_2$ ise paraleldir.
:::

::: proof
Bir $(x, y)$ noktası, ancak ve ancak $y = m_1 x + b_1$ ve $y = m_2 x + b_2$ ise iki doğru üzerinde de bulunur. Yani doğrular, ancak ve ancak şu eşitlik sağlanırsa birinci koordinatı $x$ olan bir noktada kesişir:
$$m_1 x + b_1 = m_2 x + b_2, \quad \text{yani} \quad (m_1 - m_2)x = b_2 - b_1.$$

$m_1 \neq m_2$ olsun. O zaman $x = \frac{b_2 - b_1}{m_1 - m_2}$ bu denklemi sağlar. $y = m_1 x + b_1$ alın. $(x, y)$ noktası $L_1$ üzerindedir ve $m_2 x + b_2 = m_1 x + b_1 = y$ olduğu için $L_2$ üzerinde de bulunur. Yani doğrular kesişir ve paralel değildir.

$m_1 = m_2$ olsun. Doğrular farklıdır, bu yüzden Bölüm 3'teki doğrunun denklemi teoremine göre $b_1 \neq b_2$ olur. Denklem $0 \times x = b_2 - b_1$ biçimine gelir. Sol tarafı her $x$ için 0'dır, sağ tarafı ise 0 değildir. Bu yüzden denklemin çözümü yoktur ve doğrular hiç kesişmez. Paraleldirler.

Demek ki $m_1 = m_2$ iken doğrular paraleldir, $m_1 \neq m_2$ iken kesişir.
:::

İspat teoremden fazlasını verir. Eğimler farklı olduğunda doğruların kesiştiği noktayı bulur. $y = 2x + 1$ ve $y = -x + 7$ için $2x + 1 = -x + 7$ olur, yani $3x = 6$, $x = 2$ ve $y = 5$. Doğrular $(2, 5)$ noktasında kesişir. Bölüm 6, 7 ve 8 böyle kesişme noktalarını daha ayrıntılı inceler.

## Düşey doğrular

Teorem düşey doğrular için bir şey söylemez, çünkü onların eğimi tanımsızdır. Farklı iki düşey doğru $x = k_1$ ve $x = k_2$, $k_1 \neq k_2$ iken hiç kesişmez: ikisi üzerinde de olan bir noktanın birinci koordinatı aynı anda hem $k_1$ hem $k_2$ olurdu. Yani farklı herhangi iki düşey doğru paraleldir. Bir düşey doğru $x = k$ ile bir $y = mx + b$ doğrusu her zaman $(k, mk + b)$ noktasında kesişir. Yani bir düşey doğru, eğimi olan bir doğruya hiçbir zaman paralel değildir.

Bütün durumları tek cümlede toplayabiliriz. Farklı iki doğru, ancak ve ancak ikisi de düşeyse ya da ikisinin de eğimi varsa ve eğimler eşitse paraleldir.

## Paralellik testi

::: example ex:ppl-test (Doğrular paralel mi?)
$2x + 3y = 6$ ve $4x + 6y = 5$ doğrularının paralel olup olmadığına karar verin.

Adım 1. Her denklemi $y$ için çözün. Birincisi $3y = -2x + 6$ verir, yani $y = -\tfrac{2}{3}x + 2$. İkincisi $6y = -4x + 5$ verir, yani $y = -\tfrac{2}{3}x + \tfrac{5}{6}$.

Adım 2. Eğimleri karşılaştırın. İkisi de $-\tfrac{2}{3}$'dir.

Adım 3. $y$-kesenlerini karşılaştırın. 2 ve $\tfrac{5}{6}$'tir, yani doğrular farklıdır.

Adım 4. @thm:ppl-parallel gereğince doğrular paraleldir.
:::

Adım 3 önemlidir. $2x + 3y = 6$ ve $4x + 6y = 12$ denklemleri de aynı eğimi verir, ama ikincisi birincinin iki tarafının da iki katıdır. $y$-kesenleri de aynıdır, 2, ve iki paralel doğruyu değil, tek bir doğruyu anlatırlar.

::: example ex:ppl-not-parallel (Örnek olmayan bir durum)
$y = 3x + 1$ ve $y = -3x + 1$ doğruları birbirine benzer görünür: dikliği aynıdır ve $y$-kesenleri aynıdır. Ama eğimleri 3 ve $-3$'tür, yani farklıdır. Bu yüzden paralel değildirler. $(0, 1)$ noktasında kesişirler; birisi sağa doğru yükselir, öbürü alçalır. Aynı dikliğe sahip olmak yetmez: eğimler işaretleriyle birlikte eşit olmalıdır.
:::

## Bir noktadan geçen paralel doğru

S12'nin söylediği gibi, bir doğrunun dışındaki bir noktadan o doğruya tam olarak bir paralel geçer. Eğimlerle bunu yeniden ispatlayabilir ve paralel doğrunun denklemini yazabiliriz.

::: proposition prop:ppl-parallel-through (Bir noktadan geçen paralel doğru)
$L$ doğrusu $y = mx + b$ olsun ve $P = (x_1, y_1)$ noktası $L$ üzerinde olmasın. $P$'den geçen ve $L$'ye paralel olan doğru şudur:
$$y - y_1 = m(x - x_1).$$
:::

::: proof
Bu denklemin doğrusu $K$, Bölüm 4'teki nokta-eğim biçimine göre $P$'den geçer ve eğimi $m$'dir. $K$, $L$ değildir, çünkü $P$ noktası $K$ üzerindedir ama $L$ üzerinde değildir. Yani $K$ ve $L$ eğimleri aynı olan iki farklı doğrudur ve @thm:ppl-parallel gereğince paraleldirler. $P$'den geçen ve $L$'ye paralel olan başka bir doğru ya düşeydir, o zaman $L$ ile kesişir, ya da eğimi vardır. @thm:ppl-parallel gereğince eğimi $m$ olmalıdır. O hâlde $P$'den geçen ve eğimi $m$ olan doğrudur, yani $K$'dir.
:::

::: example ex:ppl-through (Paralel bir doğrunun denklemini yazmak)
$(4, -1)$ noktasından geçen ve $y = -\tfrac{3}{4}x + 5$ doğrusuna paralel olan doğrunun denklemini yazın.

Adım 1. Verilen doğrunun eğimi $-\tfrac{3}{4}$'tür, yani yeni doğrunun eğimi de $-\tfrac{3}{4}$'tür.

Adım 2. Nokta-eğim biçimi: $y - (-1) = -\tfrac{3}{4}(x - 4)$, yani $y + 1 = -\tfrac{3}{4}x + 3$.

Adım 3. $y$ için çözün: $y = -\tfrac{3}{4}x + 2$.

Adım 4. Noktayı kontrol edin: $(-\tfrac{3}{4}) \times 4 + 2 = -3 + 2 = -1$. Ayrıca $y$-keseni 2, 5'ten farklıdır, yani iki doğru farklıdır.
:::

::: pitfall pit:ppl-same-b ($y$-keseni aynı, ama paralel değil)
Tuan, “ikisinde de 4 var” diye $y = 2x + 4$ ve $y = 5x + 4$ doğrularının paralel olduğunu düşünüyor. Ama 4, $y$-kesenidir: iki doğru da $(0, 4)$ noktasından geçer, yani orada kesişirler. $y$-kesenleri aynı, eğimleri farklı olan doğrular her zaman düşey eksen üzerinde kesişir. Paralel doğrular için $x$'in önündeki sayılara bakın, sonda eklenen sayılara değil.
:::

::: check chk:ppl-parallel
1. Şu doğrulardan hangileri $y = 4x - 3$ doğrusuna paraleldir: $y = 4x + 7$, $y = -4x - 3$, $y = 3 + 4x$, $8x - 2y = 1$?
2. $x - 2y = 4$ ve $3x - 6y = 12$ doğruları paralel midir? Açıklayın.
3. $(-2, 5)$ noktasından geçen ve $y = 3x - 1$ doğrusuna paralel olan doğrunun denklemini yazın.
4. $(6, 2)$ noktasından geçen ve düşey eksene paralel olan doğrunun denklemini, ayrıca $(6, 2)$ noktasından geçen ve yatay eksene paralel olan doğrunun denklemini yazın.
:::
