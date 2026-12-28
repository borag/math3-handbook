---
title: "Basamak fonksiyonları ve tam değer fonksiyonu"
source: content/S17-functions-and-graphs/04-absolute-value-functions/05-abs-steps.md
source_hash: "cb193766"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:dom-fare içindeki taksi, başlangıçta 10 lira ve başlanan her kilometre için 2 lira alır. 3.2 km'lik bir yolculuk 4 kilometre sayılır. “Tam sayı değilse bir sonraki tam sayıya yuvarla” kuralı, sonsuz sayıda parçası olan bir parçalı fonksiyondur. Bu kısımda ona ve eşi olan “aşağı yuvarla” kuralına bir ad ve bir formül veriyoruz.

## Bir sayının tam değeri

::: definition def:abs-floor (Tam değer)
$x$ gerçek sayısının tam değeri, $x$'e eşit ya da ondan küçük olan en büyük tam sayıdır. Bunu $\lfloor x \rfloor$ diye yazarız.
:::

Tanım kümesi $\mathbb{R}$ olan $x \mapsto \lfloor x \rfloor$ fonksiyonuna **tam değer fonksiyonu** denir. Ders kitaplarında aynı değer $[\![x]\!]$ ile gösterilir. Örneğin $\lfloor 3.7 \rfloor = 3$, $\lfloor 5 \rfloor = 5$, $\lfloor \pi \rfloor = 3$ ve $\lfloor -3.7 \rfloor = -4$. Son değere dikkat etmek gerekir. $-3.7$'den küçük ya da ona eşit tam sayılar $-4$, $-5$, $-6$ diye devam eder; bunların en büyüğü $-4$'tür. Tam değer aşağı, yani sayı doğrusunda sola doğru yuvarlar; 0'a doğru değil.

Her gerçek sayının bir tam değeri vardır: $x$'ten büyük olmayan tam sayılar vardır ve bunların arasında en büyük olan bir tam sayı vardır. Bu bilgiyi burada ispatsız kullanıyoruz. N1, Bölüm 1 bunu gerçek sayıların aksiyomlarından ispatlar.

::: proposition prop:abs-floor-char (Eşitsizliklerle tam değer)
$x$ bir gerçek sayı ve $n$ bir tam sayı olsun.

1. $\lfloor x \rfloor = n$ eşitliği, ancak ve ancak $n \le x < n + 1$ ise sağlanır.
2. $x - 1 < \lfloor x \rfloor \le x$.
3. Her $k$ tam sayısı için $k \le x$ eşitsizliği, ancak ve ancak $k \le \lfloor x \rfloor$ ise sağlanır.
:::

::: proof
1. $\lfloor x \rfloor = n$ olsun. Tanım gereği $n \le x$ olur. $n + 1$ tam sayısı $n$'den büyüktür, bu yüzden $x$'e eşit ya da $x$'ten küçük olamaz; yani $x < n + 1$ olur. Tersine, $n \le x < n + 1$ olsun. O zaman $n$, $x$'ten büyük olmayan bir tam sayıdır. $m \le x$ olan her $m$ tam sayısı için $m < n + 1$ olur, dolayısıyla $m \le n$ çıkar, çünkü $n$ ile $n + 1$ arasında (uçlar dışında) hiçbir tam sayı yoktur. Demek ki $n$ en büyüğüdür ve $\lfloor x \rfloor = n$ olur.
2. $n = \lfloor x \rfloor$ alınırsa 1. madde $\lfloor x \rfloor \le x < \lfloor x \rfloor + 1$ verir. Sağdaki eşitsizlik $x - 1 < \lfloor x \rfloor$ sonucunu verir.
3. $k \le x$ ise $k$, $x$'ten büyük olmayan tam sayılardan biridir, bu yüzden $k \le \lfloor x \rfloor$ olur. $k \le \lfloor x \rfloor$ ise 2. madde gereği $k \le x$ olur.
:::

Önermenin 1. maddesi, tam değerli denklemleri tam değer içermeyen eşitsizliklere çevirir; 3. maddesi ise tam sayıları saymaya yarar.

::: example ex:abs-floor-solve (Tam değerli bir denklem)
$\lfloor 2x - 1 \rfloor = 3$ denklemini çözün.

@prop:abs-floor-char gereği denklem ancak ve ancak $3 \le 2x - 1 < 4$ ise sağlanır. Bu, $4 \le 2x < 5$, yani $2 \le x < 2.5$ demektir. Çözüm kümesi $[2, 2.5)$ aralığıdır. Kontrol: $x = 2.4$ için $\lfloor 3.8 \rfloor = 3$, $x = 2.5$ için $\lfloor 4 \rfloor = 4$.
:::

::: example ex:abs-floor-count (Katları sayma)
$1, 2, \dots, 100$ sayılarından kaçı 7'nin katıdır?

Katlar, $k \ge 1$ tam sayısı için $7k$ biçimindedir ve $7k \le 100$, yani $k \le \frac{100}{7}$ olmalıdır. @prop:abs-floor-char önermesinin 3. maddesi gereği bu, $k \le \left\lfloor \frac{100}{7} \right\rfloor = 14$ demektir, çünkü $\frac{100}{7} = 14.28\dots$ Yani $k = 1, 2, \dots, 14$ olur ve 7'nin 14 tane katı vardır. Genel olarak, $N$ ve $d$ pozitif tam sayı ise $1, 2, \dots, N$ sayıları arasında $d$'nin tam olarak $\left\lfloor \frac Nd \right\rfloor$ tane katı vardır.
:::

## Tam sayılar tam değerin dışına çıkar

::: proposition prop:abs-floor-shift (Tam sayı eklemek)
Her $x$ gerçek sayısı ve her $m$ tam sayısı için $\lfloor x + m \rfloor = \lfloor x \rfloor + m$.
:::

::: proof
$n = \lfloor x \rfloor$ olsun. @prop:abs-floor-char gereği $n \le x < n + 1$ olur. $m$ eklersek $n + m \le x + m < (n + m) + 1$ buluruz. $n + m$ bir tam sayıdır, bu yüzden @prop:abs-floor-char, $\lfloor x + m \rfloor = n + m$ sonucunu verir.
:::

::: pitfall pit:abs-floor-sum (Bir toplamın tam değeri)
Tam değerin dışına yalnızca tam sayılar çıkar. Genel olarak $\lfloor x + y \rfloor \ne \lfloor x \rfloor + \lfloor y \rfloor$: $x = y = 0.5$ için sol taraf $\lfloor 1 \rfloor = 1$, sağ taraf $0 + 0 = 0$'dır. Aynı biçimde genel olarak $\lfloor -x \rfloor \ne -\lfloor x \rfloor$: $\lfloor -3.7 \rfloor = -4$ ama $-\lfloor 3.7 \rfloor = -3$.
:::

## Basamak fonksiyonları

Tam değer fonksiyonunun grafiği, @fig:abs-floor içindeki gibi bir merdivendir. Her $[n, n + 1)$ aralığında değer $n$ sabitidir. Her tam sayıda grafik 1 birim yukarı sıçrar. İçi dolu nokta her basamağın sol ucunda, içi boş nokta sağ ucundadır.

::: figure fig:abs-floor {fig=s17-abs-floor width=0.7}
$-3 \le x < 3$ için $y = \lfloor x \rfloor$ grafiği. Her basamak sol ucunu (içi dolu nokta) içerir, sağ ucunu (içi boş nokta) içermez.
:::

::: definition def:abs-step (Basamak fonksiyonu)
Bir fonksiyonun tanım kümesi çakışmayan aralıklara ayrılmışsa ve fonksiyon her aralıkta sabitse, bu fonksiyon bir basamak fonksiyonudur.
:::

Bir **basamak fonksiyonu**nun grafiği yatay parçalardan oluşur. Tam değer fonksiyonu bunlardan biridir, bir önceki kısmın $0 \le m \le 100$ üzerindeki telefon tarifesi de öyledir. Taksi ücreti için “yukarı yuvarla” gerekir. $x$'in tavanı $\lceil x \rceil$, $x$'e eşit ya da ondan büyük olan en küçük tam sayıdır. Yani $\lceil 3.2 \rceil = 4$, $\lceil 3 \rceil = 3$ ve $\lceil -3.2 \rceil = -3$. @exr:abs-ceiling alıştırmasında $\lceil x \rceil = -\lfloor -x \rfloor$ eşitliğini ispatlayacaksınız.

::: example ex:abs-fare-formula (Taksi ücreti tek bir formülle)
$d > 0$ olmak üzere $d$ km'lik bir yolculuğun lira olarak ücreti $F(d) = 10 + 2\lceil d \rceil$ olur. $d = 3$ için $10 + 6 = 16$, $d = 3.2$ için $10 + 8 = 18$ bulunur, tıpkı @ex:dom-fare içindeki gibi. $3 < d \le 4$ gibi her aralıkta ücret sabittir, bu yüzden $F$ bir basamak fonksiyonudur. Grafiği @fig:abs-opening içindeki (b) resmidir. Burada içi dolu noktalar basamakların sağ uçlarındadır.
:::

## Kesirli kısım

$x - \lfloor x \rfloor$ farkı, $x$'in kesirli kısmıdır. @prop:abs-floor-char önermesinin 2. maddesi gereği bu fark $[0, 1)$ aralığındadır. $x = 3.7$ için 0.7, $x = -3.7$ için $-3.7 - (-4) = 0.3$ olur. @prop:abs-floor-shift gereği $(x + 1) - \lfloor x + 1 \rfloor = x - \lfloor x \rfloor$. Yani kesirli kısım her 1 birimlik adımdan sonra kendini tekrarlar ve grafiği, @fig:abs-frac içindeki gibi eşit dişlerden oluşan bir sıradır.

::: figure fig:abs-frac {fig=s17-abs-frac width=0.7}
$-2 \le x < 3$ için kesirli kısım $y = x - \lfloor x \rfloor$ grafiği. Her diş, 0 yüksekliğindeki içi dolu bir noktadan 1 yüksekliğindeki içi boş bir noktaya yükselir.
:::

Tam değer, en yakın tam sayıya yuvarlamak için de kullanılır. $\left\lfloor x + \frac12 \right\rfloor$ sayısı, $x$'e en yakın tam sayıdır ve yarımlar yukarı yuvarlanır. $x = 2.3$ için bu $\lfloor 2.8 \rfloor = 2$, $x = 2.6$ için $\lfloor 3.1 \rfloor = 3$ olur.

::: check chk:abs-steps
1. $\lfloor 7.99 \rfloor$, $\lfloor -0.2 \rfloor$, $\lfloor -6 \rfloor$, $\lceil 7.01 \rceil$ ve $\lceil -0.2 \rceil$ değerlerini bulun.
2. $\lfloor x \rfloor = -2$ ve $\lfloor 3x \rfloor = 4$ denklemlerini çözün.
3. $1, 2, \dots, 250$ sayılarından kaç tanesi 6'nın katıdır?
4. 5.25, $-5.25$ ve $\frac{17}{3}$ sayılarının kesirli kısımlarını bulun.
:::
