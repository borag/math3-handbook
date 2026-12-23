---
title: "Beta ve binom"
source: content/P2-statistics/07-bayesian-inference/02-conj-beta-binomial.md
source_hash: "84879d3b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $p$ olasılığı için, @def:beta-law içindeki beta dağılımları $[0, 1]$ üzerinde esnek bir önsel dağılım ailesidir. $\alpha$ harfini düzeyler için ayırmak amacıyla $\operatorname{Beta}(a, b)$ yazarız, burada $a, b > 0$. Dağılımın ortalaması $\frac{a}{a+b}$, varyansı $\frac{ab}{(a+b)^2(a+b+1)}$'dir. Beta önsel ve binom veri ile sonsal dağılım yine bir beta dağılımıdır.

::: theorem thm:conj-beta-binomial (Beta önsel, binom veri)
$p \sim \operatorname{Beta}(a, b)$ olsun ve $p$ verildiğinde $K$ rastgele değişkeni $\operatorname{Bin}(n, p)$ dağılımına sahip olsun. $K = k$ verildiğinde $p$'nin sonsal dağılımı $\operatorname{Beta}(a + k, b + n - k)$'dir. Aynı sonuç, sırası ne olursa olsun $k$ başarı içeren $n$ bağımsız Bernoulli($p$) denemesi için de geçerlidir.
:::

::: proof
@eq:conj-proportional gereğince, $0 < p < 1$ için,
$$ \pi(p \mid k) \propto p^{a-1}(1-p)^{b-1} \cdot \binom{n}{k} p^k (1-p)^{n-k} \propto p^{a+k-1}(1-p)^{b+n-k-1} . $$
Sağ taraf, bir sabit çarpan farkıyla, $a + k$ ve $b + n - k$ parametreli beta yoğunluğudur. Orantılı olan iki yoğunluk eşittir, çünkü ikisinin de integrali 1'dir. $k$ başarılı bir Bernoulli denemeleri dizisinin olabilirlik fonksiyonu $p^k(1-p)^{n-k}$'dir. Bunun binom olabilirlik fonksiyonundan tek farkı $\binom nk$ çarpanıdır.
:::

::: lean thm:conj-beta-binomial
:::

Güncelleme, başarı sayısını $a$'ya, başarısızlık sayısını $b$'ye ekler. Yani $a$ ve $b$, daha önceki başarıların ve başarısızlıkların sayısı gibi davranır ve $a + b$, önselin gözlem birimleriyle ağırlığıdır. $\operatorname{Beta}(1, 1)$ önseli düzgündür ve her türden birer tane olmak üzere iki gözlem yerine geçer.

::: example ex:conj-seeds (Minh'in tohumları)
Minh'in önseli $\operatorname{Beta}(2, 2)$'dir ve ortalaması $\frac12$'dir. $\frac12$ yakınındaki bir oranın 0 ya da 1 yakınındaki bir orandan daha olası olduğunu düşünüyor. 20 tohumda 14 çimlenmeden sonra sonsal dağılım $\operatorname{Beta}(16, 8)$ olur (@fig:conj-opening). Ortalaması $\frac{16}{24} = 0.667$, modu $\frac{15}{22} = 0.682$ ve standart sapması $0.094$'tür. Önselin standart sapması $0.224$ idi.
:::

::: proposition prop:conj-posterior-mean-weights (Sonsal ortalama bir ağırlıklı ortalamadır)
@thm:conj-beta-binomial teoreminde sonsal ortalama şudur:
$$ E(p \mid k) = \frac{a + k}{a + b + n} = w_n \frac{k}{n} + (1 - w_n) \frac{a}{a + b} , \qquad w_n = \frac{n}{a + b + n} . $$
:::

::: proof
$a + k = n \cdot \frac{k}{n} + (a + b) \cdot \frac{a}{a+b}$ yazın ve $a + b + n$'ye bölün.
:::

::: lean prop:conj-posterior-mean-weights
:::

Sonsal ortalama, en çok olabilirlik kestirimi $\frac kn$ ile önsel ortalamanın arasında yer alır ve veri $w_n$ ağırlığını alır. @ex:conj-seeds örneğinde $w_{20} = \frac{20}{24}$ ve $0.667 = \frac{5}{6} \cdot 0.7 + \frac16 \cdot 0.5$'tir. $n$ büyüdükçe $w_n \to 1$ olur ve önsel giderek daha az önem taşır (@fig:conj-weights). Sonsal varyans en çok $\frac{1}{4(a + b + n + 1)}$'dir, bu yüzden 0'a yakınsar. @sec:conj-large-samples bu iki olguyu, sonsal dağılımın gerçek $p$ etrafında yoğunlaştığının ispatına dönüştürür.

::: figure fig:conj-weights {fig=p2-conj-weights width=0.8}
Gerçek $p = 0.3$ ve $\operatorname{Beta}(10, 10)$ önseli ile simüle edilmiş atışlar. Sonsal ortalama (düz çizgi) önsel ortalama 0.5'ten başlar ve o ana kadarki $\frac kn$ oranına (noktalar) doğru ilerler. Verinin $w_n = \frac{n}{n + 20}$ ağırlığı $n = 20$ için $\frac12$, $n = 200$ için $0.91$'dir. Bant, sonsal ortalamanın iki sonsal standart sapma altından iki sonsal standart sapma üstüne kadar uzanır.
:::

## Her seferinde bir gözlemle güncelleme

Verinin iki parça hâlinde geldiğini, önce $x$, sonra $y$ olduğunu ve bunların $\theta$ verildiğinde bağımsız olduğunu varsayın. Sonsal dağılımı bütün veriden bir seferde bulabiliriz. Önce $\pi(\theta \mid x)$'i bulup $y$ için önsel olarak da kullanabiliriz.

::: proposition prop:conj-sequential (Ardışık güncelleme)
$X$ ve $Y$, $\theta$ verildiğinde bağımsızsa,
$$ \pi(\theta \mid x, y) \propto \pi(\theta \mid x) \, f(y \mid \theta) . $$
Yani $\pi(\cdot \mid x)$ önseli ile $y$ sonrasındaki sonsal dağılım, $\pi$ önseli ile $(x, y)$ sonrasındaki sonsal dağılımdır.
:::

::: proof
Bağımsızlıktan $f(x, y \mid \theta) = f(x \mid \theta) f(y \mid \theta)$ olur. Dolayısıyla $\pi(\theta \mid x, y) \propto \pi(\theta) f(x \mid \theta) f(y \mid \theta) \propto \pi(\theta \mid x) f(y \mid \theta)$, çünkü $\pi(\theta \mid x)$, $\pi(\theta) f(x \mid \theta)$'in bir sabite bölünmüş hâlidir.
:::

::: lean prop:conj-sequential
:::

Beta önsel için her başarı $a$'ya 1 ekler, her başarısızlık $b$'ye 1 ekler. Bütün denemelerden sonra sıranın önemi yoktur. Dünkü sonsal dağılım bugünün önselidir ve her gün güncelleyen biri, bütün verinin gelmesini bekleyen biriyle aynı inanca ulaşır. @fig:conj-sequential, 0, 1, 5, 20 ve 100 atıştan sonraki sonsal dağılımı gösteriyor.

::: figure fig:conj-sequential {fig=p2-conj-sequential width=0.8}
Gerçek $p = 0.6$ olan simüle edilmiş bir madenî paranın tura gelme olasılığı $p$ için düzgün önselden başlayan sonsal dağılım. 0, 1, 5, 20 ve 100 atıştan sonra sonsal dağılım sırasıyla $\operatorname{Beta}(1, 1)$, $\operatorname{Beta}(2, 1)$, $\operatorname{Beta}(4, 3)$, $\operatorname{Beta}(13, 9)$ ve $\operatorname{Beta}(61, 41)$'dir. Her eğri öncekinden daha dardır ve sonuncusunun standart sapması 0.048'dir.
:::

## Ardışıklık kuralı

Bir sonraki denemenin başarılı olma olasılığı nedir? $p$ verildiğinde bu olasılık $p$'dir. Veri verildiğinde sonsal dağılım üzerinden ortalama alın: toplam olasılık kuralından $P(\text{başarı} \mid k) = E(p \mid k)$.

::: proposition prop:conj-rule-of-succession (Laplace'ın ardışıklık kuralı)
Düzgün önsel ile $n$ bağımsız denemede $k$ başarıdan sonra, $(n + 1)$'inci denemenin başarılı olma olasılığı $\frac{k + 1}{n + 2}$'dir.
:::

::: proof
Sonsal dağılım $\operatorname{Beta}(k + 1, n - k + 1)$'dir ve ortalaması $\frac{k+1}{n+2}$'dir. $p$ ve veri verildiğinde $(n + 1)$'inci deneme $p$ olasılığıyla başarılı olur, bu yüzden öngörü olasılığı $\int_0^1 p \, \pi(p \mid k) \, dp = E(p \mid k)$'dir.
:::

::: lean prop:conj-rule-of-succession
:::

20 tohumda 14 çimlenmeden sonra kural $\frac{15}{22} = 0.682$ verir. $n$ denemede $n$ başarıdan sonra kural 1 değil, $\frac{n+1}{n+2}$ verir. Laplace'ın 1774 tarihli makalesi, beyaz bilet oranı bilinmeyen bir torbadan çekilen biletler için bu problemi çözer [@laplace1774; @stigler1986, Bölüm 3]. Kural düzgün bir önsel varsayar ve ancak bu varsayım kadar iyidir.

::: pitfall pit:conj-succession-zero (Sıfır başarı, sıfır olasılık demek değildir)
Yeni bir ilaç 30 hastada hiçbir yan etki yapmıyor. $\hat p = 0$ kestirimi riskin 0 olduğunu söyler. Ardışıklık kuralı $\frac{1}{32}$ verir ve $\operatorname{Beta}(1, 31)$ sonsal dağılımı $P(p > 0.05 \mid \text{veri}) = 0.95^{31} = 0.20$ verir. Otuz temiz sonuç riskin küçük olduğunu göstermez.
:::

::: check chk:conj-beta-binomial
1. $\operatorname{Beta}(3, 7)$ önseli, 10 denemede 8 başarıyla karşılaşıyor. Sonsal dağılımı, ortalamasını ve $w_n$ ağırlığını bulun.
2. Başarıların ve başarısızlıkların sırası sonsal dağılımı neden değiştirmez?
:::
