---
title: "Aralıklar ve en geniş tanım kümesi"
source: content/S17-functions-and-graphs/01-function-machine/04-dom-domain.md
source_hash: "a14eee8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{1}{x - 2}$ formülü $x = 5$ için bir sayı verir ama $x = 2$ için vermez, çünkü 0'a bölemeyiz. $\sqrt{3 - x}$ formülü $x = -1$ için bir sayı verir ama $x = 7$ için vermez, çünkü negatif bir sayının gerçek sayılar arasında karekökü yoktur. Demek ki bir formül hangi girdileri kabul edeceğine kendisi karar verir. Bu kısımda böyle girdi kümelerini adlandıracağız ve bulacağız.

## Aralıklar

Bu kitaptaki tanım kümeleri çoğunlukla sayı doğrusunun boşluksuz parçalarıdır. Böyle bir parçanın kısa bir adı vardır.

::: definition def:dom-interval (Aralık)
$a < b$ gerçek sayılar olsun. $x$ gerçek sayılarından oluşan aşağıdaki kümelerin her birine **aralık** denir.

| Ad | Koşul | Dâhil olan uçlar |
|---|---|---|
| $[a, b]$ | $a \le x \le b$ | ikisi de |
| $(a, b)$ | $a < x < b$ | hiçbiri |
| $[a, b)$ | $a \le x < b$ | yalnızca $a$ |
| $(a, b]$ | $a < x \le b$ | yalnızca $b$ |
| $[a, \infty)$ | $x \ge a$ | $a$ |
| $(a, \infty)$ | $x > a$ | hiçbiri |
| $(-\infty, b]$ | $x \le b$ | $b$ |
| $(-\infty, b)$ | $x < b$ | hiçbiri |
| $(-\infty, \infty)$ | her gerçek $x$ | hiçbiri |

Köşeli parantez ucu içine alır, yuvarlak parantez ucu dışarıda bırakır.
:::

$[a, b]$ aralığı kapalı, $(a, b)$ aralığı açıktır. $\infty$ işareti “sonsuz” diye okunur. Bir sayı değildir. $[a, \infty)$ aralığının sağ ucu yoktur: sağa doğru sınırsız sürer. Bu yüzden $\infty$ yanındaki parantez her zaman yuvarlaktır. $(-\infty, \infty)$ aralığı bütün sayı doğrusu $\mathbb{R}$'dir.

Sayı doğrusunda bir aralığı kalın bir doğru parçası ya da kalın bir ışın olarak çizeriz. Aralığa dâhil olan uca içi dolu bir nokta, dışarıda kalan uca içi boş bir nokta koyarız (@fig:dom-intervals).

::: figure fig:dom-intervals {fig=s17-dom-intervals width=0.8}
Sayı doğrusunda dört aralık, yukarıdan aşağıya: $[-1, 3]$, $(-1, 3)$, $[2, \infty)$ ve $(-\infty, 1)$. İçi dolu nokta aralığa dâhil olan uçtur, içi boş nokta aralığın dışında kalan uçtur.
:::

Bazı tanım kümelerinde boşluk vardır. 2 dışındaki bütün gerçek sayıların kümesi iki aralıktan oluşur: $(-\infty, 2)$ ve $(2, \infty)$. Bunu $(-\infty, 2) \cup (2, \infty)$ diye yazarız. $\cup$ işareti iki kümeyi birleştirir: bir sayı $P$'de, ya da $Q$'da, ya da ikisinde birden varsa $P \cup Q$ içindedir.

::: pitfall pit:dom-interval-order (Parantezler ve sıra)
Önce küçük sayı gelir: $(-1, 3)$ yazın, $(3, -1)$ yazmayın. $(-1, 3)$ aralığını düzlemdeki $(-1, 3)$ noktasıyla karıştırmayın. Hangisinin kastedildiğini bağlam söyler. Bağlam söylemiyorsa “$(-1, 3)$ aralığı” yazın.
:::

## En geniş tanım kümesi

Bir fonksiyonun bir tanım kümesi olmalıdır. Bir problem yalnızca bir formül verdiğinde standart bir anlaşmayı kullanırız.

::: definition def:dom-natural (En geniş tanım kümesi)
Bir fonksiyon $x$ cinsinden bir formülle verilsin. Formülün bir gerçek sayı verdiği bütün $x$ gerçek sayılarının kümesine fonksiyonun **en geniş tanım kümesi** denir.
:::

Bu düzeyde bir formülde iki şey ters gidebilir. Bir payda 0 olabilir ve bir karekökün içindeki sayı negatif olabilir. Bu yüzden en geniş tanım kümesini iki adımda buluruz. Önce her payda için ($\ne 0$) ve her karekök için ($\ge 0$) bir koşul yazın. Sonra bütün koşulları birlikte çözün.

::: example ex:dom-natural
(a) $f(x) = \frac{1}{x - 2}$. Koşul $x - 2 \ne 0$'dır, bu yüzden en geniş tanım kümesi $(-\infty, 2) \cup (2, \infty)$'dur.

(b) $g(x) = \sqrt{3 - x}$. Koşul $3 - x \ge 0$, yani $x \le 3$'tür. En geniş tanım kümesi $(-\infty, 3]$'tür. @fig:dom-natural iki grafiği de gösteriyor.

(c) $h(x) = \frac{\sqrt{x}}{x - 4}$. Koşullar $x \ge 0$ ve $x \ne 4$'tür. En geniş tanım kümesi $[0, 4) \cup (4, \infty)$'dur.

(d) $k(x) = \sqrt{x - 1} + \sqrt{5 - x}$. Koşullar $x \ge 1$ ve $x \le 5$'tir. En geniş tanım kümesi $[1, 5]$'tir.

(e) $m(x) = \frac{1}{x^2 + 1}$. $x^2 \ge 0$ olduğundan payda her $x$ için en az 1'dir. Hiçbir koşul yoktur ve en geniş tanım kümesi $\mathbb{R}$'dir.
:::

::: figure fig:dom-natural {fig=s17-dom-natural width=1}
(a) $y = \sqrt{3 - x}$ grafiği $(3, 0)$ noktasında biter. Grafiğin $x$ eksenindeki gölgesi, yani en geniş tanım kümesi $(-\infty, 3]$ işaretlenmiştir. (b) $y = \frac{1}{x - 2}$ grafiğinin iki parçası vardır. $x = 2$ düşey doğrusu grafikle kesişmez ve en geniş tanım kümesinde 2'de bir boşluk vardır.
:::

## İki çarpanın çarpımı

Birçok koşul ikinci dereceden bir eşitsizliğe varır. Çarpımlarla ilgili bir özellik basit olanları çözmeye yeter.

::: proposition prop:dom-two-factors ($(x - a)(x - b)$ çarpımının işareti)
$a < b$ olsun. Bu durumda $x < a$ ya da $x > b$ ise $(x - a)(x - b) > 0$, $a < x < b$ ise $(x - a)(x - b) < 0$'dır.
:::

::: proof
Sıfırdan farklı iki sayının çarpımı, işaretleri aynıysa pozitif, işaretleri ters ise negatiftir. $x < a$ ise $x < b$ de olur, bu yüzden iki çarpan da negatiftir ve çarpım pozitiftir. $x > b$ ise $x > a$ da olur, bu yüzden iki çarpan da pozitiftir ve çarpım pozitiftir. $a < x < b$ ise $x - a > 0$ ve $x - b < 0$'dır, bu yüzden çarpım negatiftir.
:::

Çarpım $x = a$ ve $x = b$ için 0'dır. Bölüm 12 bu önermeyi çok çarpanlı çarpımlara genişletir.

::: example ex:dom-quadratic-condition
$f(x) = \frac{1}{\sqrt{x^2 - 4}}$ fonksiyonunun en geniş tanım kümesini bulun.

Kök için $x^2 - 4 \ge 0$ gerekir, payda için de $\sqrt{x^2 - 4} \ne 0$ gerekir. İkisi birlikte $x^2 - 4 > 0$ verir. Şimdi $x^2 - 4 = (x + 2)(x - 2)$'dir ve @prop:dom-two-factors, $a = -2$ ve $b = 2$ ile, $x < -2$ ya da $x > 2$ sonucunu verir. En geniş tanım kümesi $(-\infty, -2) \cup (2, \infty)$'dur.
:::

::: example ex:dom-quadratic-root
$g(x) = \sqrt{6 + x - x^2}$ fonksiyonunun en geniş tanım kümesini bulun.

$6 + x - x^2 \ge 0$ olmalıdır, yani $x^2 - x - 6 \le 0$, ya da $(x + 2)(x - 3) \le 0$. @prop:dom-two-factors gereğince çarpım $-2 < x < 3$ için negatiftir ve uçlarda 0'dır. Bu yüzden en geniş tanım kümesi $[-2, 3]$'tür.
:::

## Bir durumdan gelen tanım kümeleri

Gerçek bir durumu anlatan formülün tanım kümesi, çoğu zaman en geniş tanım kümesinden daha küçüktür. Durum karar verir.

::: example ex:dom-situation
(a) Kenarı $s$ cm olan bir karenin alanı $A(s) = s^2$ cm$^2$'dir. Formül her gerçek $s$'yi kabul eder. Bir kenar pozitif olmalıdır, bu yüzden tanım kümesi $(0, \infty)$'dur.

(b) Bir top yukarı fırlatılıyor. $t$ saniye sonra yüksekliği, yere düşene kadar, $h(t) = 20t - 5t^2$ metredir. Top, $20t - 5t^2 = 5t(4 - t) = 0$ olduğunda, yani $t = 4$'te yere düşer. Bu yüzden tanım kümesi $[0, 4]$'tür. $t = 5$ için formül $-25$ verir ama top yerin 25 m altında değildir.

(c) 20 cm × 20 cm'lik kare bir kâğıttan kapaksız bir kutu yapılıyor. Her köşeden kenarı $x$ cm olan bir kare kesilir ve kenarlar yukarı katlanır. Hacim $V(x) = x(20 - 2x)^2$ cm$^3$'tür. Kutu için $x > 0$ ve $20 - 2x > 0$ gerekir, bu yüzden tanım kümesi $(0, 10)$'dur.
:::

::: pitfall pit:dom-simplify-first (Sadeleştirmeyi tanım kümesinden sonra yapın)
$\frac{x^2 - 4}{x - 2}$ ve $x + 2$ formülleri aynı fonksiyon değildir. Birincisi $x = 2$'de tanımlı değildir, ikincisi tanımlıdır. $x^2 - 4 = (x - 2)(x + 2)$ olduğundan, diğer her $x$'te aynı değeri verirler. Bu yüzden bir çarpanı sadeleştirmeden önce tanım kümesini bulun. Bölüm 11, birinci formülün grafiğinin bir noktası eksik bir doğru olduğunu gösterir.
:::

::: check chk:dom-domain
1. Aralık olarak yazın: (a) $-2 < x \le 5$ (b) $x \ge 0$ (c) $x < -1$.
2. En geniş tanım kümesini bulun: (a) $\frac{3}{2x + 1}$ (b) $\sqrt{2x - 6}$ (c) $\frac{x}{\sqrt{4 - x}}$.
3. $\sqrt{x^2 - 9}$ ifadesinin en geniş tanım kümesini bulun.
4. Bir dikdörtgenin çevresi 24 cm ve eni $w$ cm'dir. Alanını $w$'nin fonksiyonu olarak yazın ve tanım kümesini durumdan çıkarın.
:::
