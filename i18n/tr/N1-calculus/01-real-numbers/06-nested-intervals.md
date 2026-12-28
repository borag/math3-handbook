---
title: Aralıklar ve iç içe aralıklar
source: content/N1-calculus/01-real-numbers/06-nested-intervals.md
source_hash: "0481366a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkiye bölme yöntemi $\sqrt{2}$ sayısını gitgide kısalan aralıklara hapseder ve her aralık bir öncekinin içindedir. Ondalık gösterim de aynı şeyi $1$, $0.1$, $0.01$ gibi uzunluklardaki aralıklarla yapar. Bu kısım, böyle bir aralıklar zincirinin her zaman bir gerçek sayıya yaklaştığını ve uzunluklar 0'a küçüldüğünde tek bir sayıya yaklaştığını ispatlar.

## Aralıklar

::: definition def:reals-interval (Aralık)
$a \le b$ gerçek sayılar olsun. Uçları $a$ ve $b$ olan sınırlı **aralık** (interval) kümeleri şunlardır:
$$ \begin{gathered} [a, b] = \{ x : a \le x \le b \}, \quad (a, b) = \{ x : a < x < b \}, \\[4pt] [a, b) = \{ x : a \le x < b \}, \quad (a, b] = \{ x : a < x \le b \} . \end{gathered} $$
Birincisi kapalı, ikincisi açıktır ve her birinin uzunluğu $b - a$'dır. Sınırsız aralıklar şu ışınlardır:
$$ [a, \infty) = \{ x : x \ge a \}, \quad (a, \infty) = \{ x : x > a \}, \quad (-\infty, b] = \{ x : x \le b \}, \quad (-\infty, b) = \{ x : x < b \}, $$
ve $(-\infty, \infty) = \mathbb{R}$.
:::

::: lean def:reals-interval
:::

$\infty$ sembolü bir gerçek sayı değildir. $[a, \infty)$ içinde yalnızca kümenin sağ ucu olmadığını söyler. Köşeli parantez ucun kümeye ait olduğunu, yuvarlak parantez ait olmadığını söyler. @eq:reals-abs-interval gereğince, $(c - r, c + r)$ açık aralığı $\lvert x - c \rvert < r$ koşulunu sağlayan $x$ sayılarının kümesidir ve $[c - r, c + r]$ kapalı aralığı $\lvert x - c \rvert \le r$ koşulunu sağlayanların kümesidir.

$[a, b)$ kümesinin supremumu $b$'dir ve $b$ kümede değildir; $[a, b]$ kümesinin supremumu $b$'dir ve bu sayı maksimumdur. $(a, a) = \varnothing$ aralığı boştur ve $[a, a] = \{a\}$ tek bir noktadır.

## İç içe aralıklar

Her biri bir öncekinin içinde olan $I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$ aralıklar zincirine iç içe denir.

::: proposition prop:reals-nested-intervals (İç içe aralık özelliği)
$n = 1, 2, 3, \dots$ için $I_n = [a_n, b_n]$, $I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$ olan kapalı ve sınırlı aralıklar olsun. O zaman bütün $I_n$ aralıklarının kesişimi boş değildir. Kesişim $[\sup_n a_n, \inf_n b_n]$ aralığıdır. Her $\varepsilon > 0$ için uzunluğu $\varepsilon$'dan küçük olan bir $I_n$ varsa, kesişim tek bir noktadan oluşur.
:::

::: proof
İç içe olmak, $a_n \le b_n$ iken $a_1 \le a_2 \le a_3 \le \dots$ ve $b_1 \ge b_2 \ge b_3 \ge \dots$ demektir. Önce her sol uç her sağ ucun altındadır: $n$ ve $m$ için $k$, ikisinin büyüğü olsun. O zaman $a_n \le a_k \le b_k \le b_m$ olur.

Böylece $\{a_n\}$ kümesi boş değildir ve her $b_m$ onun bir üst sınırıdır. Tamlık gereğince kümenin bir $s$ supremumu vardır ve $s$ en küçük üst sınır olduğu için her $m$ için $s \le b_m$ olur. Ayrıca her $n$ için $a_n \le s$ olur. Demek ki $a_n \le s \le b_n$ ve $s$ her $I_n$ aralığındadır.

Aynı biçimde $t = \inf_m b_m$ sayısı her $I_n$ aralığındadır ve $s$, $\{b_m\}$ kümesinin bir alt sınırı olduğu için $s \le t$ olur. Bir $x$ noktası, her $n$ için $a_n \le x \le b_n$ ise bütün $I_n$ aralıklarındadır. Bu, $x$ sayısının $a_n$ sayılarının bir üst sınırı ve $b_n$ sayılarının bir alt sınırı olması demektir, yani $s \le x \le t$ demektir.

Şimdi uzunlukların her $\varepsilon > 0$ sayısından küçük yapılabildiğini varsayalım. $s < t$ ise $\varepsilon = t - s$ alın: bir $I_n$ için $b_n - a_n < t - s$ olur, ama $I_n$ hem $s$'yi hem $t$'yi içerir, dolayısıyla $b_n - a_n \ge t - s$ olur. Bu bir çelişkidir. Bu yüzden $s = t$ ve kesişim $\{s\}$ kümesidir.
:::

::: lean prop:reals-nested-intervals
:::

Üç koşulun hepsi gereklidir. @fig:reals-nested-intervals içindeki resim, bunlar olmadan neyin bozulduğunu gösteriyor.

::: figure fig:reals-nested-intervals {fig=n1-nested-intervals width=1}
İç içe aralıklar. (a) $I_1 \supseteq I_2 \supseteq \dots$ kapalı aralıkları. Sol uçlar yükselir, sağ uçlar alçalır ve $s = \sup a_n$ noktası hepsinin içindedir. (b) $(0, 1/n)$ açık aralıkları da iç içedir ama hepsinde bulunan bir nokta yoktur: aralıklar 0'a yaklaşır ve 0 hiçbirinde değildir.
:::

::: example ex:reals-nested-fail (Kesişim boş olduğunda)
1. Açık aralıklar: $(0, 1)$, $(0, \tfrac12)$, $(0, \tfrac13)$ ve böyle devam edenler iç içedir. Hepsinde bulunan bir $x$ için $x > 0$ ve her $n$ için $x < 1/n$ olur. @cor:reals-one-over-n buna izin vermez. Dolayısıyla kesişim boştur.
2. Sınırsız aralıklar: $[1, \infty) \supseteq [2, \infty) \supseteq [3, \infty) \supseteq \dots$ aralıklarının kesişimi, @thm:reals-archimedean gereğince boştur.
3. Rasyonel aralıklar: @alg:reals-bisection-sqrt içindeki ikiye bölme aralıkları $\mathbb{Q}$ içinde alınırsa, $\mathbb{Q}$ içinde iç içe kapalı ve sınırlı aralıklardır. $\mathbb{R}$ içindeki tek ortak noktaları $\sqrt{2}$'dir, bu yüzden $\mathbb{Q}$ içinde ortak noktaları yoktur. Özellik $\mathbb{Q}$ içinde sağlanmaz, çünkü ispattaki supremum orada var olmayabilir.
:::

Üçüncü madde, iç içe aralık özelliğinin tamlığın bir biçimi olduğunu gösterir. @exr:reals-nested-implies-complete karşıtını ispatlar: iç içe aralık özelliğini sağlayan ve Arşimet özelliği olan bir sıralı cisim tamdır. Bu özellik varken ikiye bölme yöntemi, $n = 2$ durumunda @thm:reals-nth-root için ikinci bir ispat verir. $\sqrt{x}$ için ikiye bölme aralıkları iç içedir ve $(b - a)/2^k$ uzunlukları her $\varepsilon$ sayısından küçük olur, bu yüzden aralıklar tek bir $y$ noktasında kesişir. @exr:reals-bisection-proof $y^2 = x$ olduğunu gösterir.

## Ondalık gösterim

Ondalık gösterim, uzunlukları $10^{-k}$ olan iç içe aralıklar zinciridir. $x = \sqrt{2}$ alın. Tam kısmı 1'dir, yani $x \in [1, 2]$. İlk ondalık basamağı, $1 + d/10 \le x$ koşulunu sağlayan en büyük $d$ basamağıdır ve bu 4'tür, yani $x \in [1.4, 1.5]$. Sonraki basamak 1'dir, yani $x \in [1.41, 1.42]$ ve böyle devam eder.

Genel olarak $x \ge 0$ için $D_k = \lfloor 10^k x \rfloor / 10^k$ olsun; bu, $x$ sayısının $k$ ondalık basamaktan sonra kesilmiş hâlidir. O zaman şu eşitsizlik geçerlidir:
$$ D_k \le x < D_k + 10^{-k} , $$
ve $[D_k, D_k + 10^{-k}]$ aralıkları iç içedir, çünkü $k + 1$ ondalık basamaktan sonra kesmek ilk $k$ basamağı korur. Uzunlukları 0'a küçülür, bu yüzden $x$ onların tek ortak noktasıdır. $k$. ondalık basamak $d_k = 10^k (D_k - D_{k-1})$ sayısıdır, 0 ile 9 arasında bir basamaktır ve $d_0 = \lfloor x \rfloor$ olmak üzere $x = d_0 . d_1 d_2 d_3 \dots$ yazarız.

Tersine, her $d_0 . d_1 d_2 \dots$ basamak listesi bir gerçek sayının ondalık gösterimidir: $D_k = d_0 . d_1 \dots d_k$ olmak üzere $[D_k, D_k + 10^{-k}]$ aralıkları iç içedir, çünkü $D_{k+1} + 10^{-(k+1)} \le D_k + 10^{-k}$ olur ($d_{k+1}$ en çok 9'dur). Böylece @prop:reals-nested-intervals gereğince tek bir noktada kesişirler. İki liste aynı noktayı verebilir: $0.999\dots$ için aralıklar $[0.9, 1]$, $[0.99, 1]$, $[0.999, 1]$ ve böyle devam eder ve tek ortak noktaları 1'dir. Yani $0.999\dots = 1$ ve yukarıdaki kesme kuralı $1.000\dots$ gösterimini seçer.

::: example ex:reals-decimal-intervals (1/7 sayısının ondalık basamakları)
$x = 1/7$ için ilk kesmeler $D_1 = 0.1$, $D_2 = 0.14$, $D_3 = 0.142$, $D_4 = 0.1428$ olur, çünkü $10^4/7 = 1428.57\dots$. Basamaklar 6 basamaklık bir periyotla tekrar eder: $1/7 = 0.142857\,142857\dots$. F1, Bölüm 11, her rasyonel sayının ondalık basamaklarının bir yerden sonra tekrar ettiğini gösterir. Dolayısıyla hiç tekrar etmeyen bir ondalık gösterim irrasyonel bir sayıdır. Her blokta bir 0 daha olan $0.101001000100001\dots$ bir örnektir.
:::

::: check chk:nested-intervals
1. $\{x : \lvert x - 3 \rvert \le 0.5\}$ ve $\{x : x^2 < 4\}$ kümelerini aralık olarak yazın.
2. $n = 1, 2, 3, \dots$ için $[-1/n, 1/n]$ aralıklarının kesişimi nedir?
3. $x = 2/3$ için ilk üç iç içe ondalık aralığı bulun.
:::
