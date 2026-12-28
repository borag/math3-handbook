---
title: Kabul edilebilir kurallar
source: content/P7-mathematical-statistics/02-decision-theory/05-dcsn-admissibility.md
source_hash: "6e332f58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Colin Blyth, normal verilerin ortalaması gibi genelleştirilmiş bir Bayes kuralı için, böyle bir kuralı bir Bayes kuralları dizisiyle karşılaştıran bir yöntem buldu [@blyth1951].

## Blyth yöntemi

@eq:dcsn-bayes-risk tanımını $\pi(\Theta) \ne 1$ olan sonlu $\pi$ ölçüleri için de kullanıyoruz. $\pi$'yi $c > 0$ ile çarparsak $r(\pi, \delta)$ ve $r(\pi)$ de $c$ ile çarpılır, Bayes kuralları ise aynı kalır.

::: theorem thm:dcsn-blyth (Blyth yöntemi) {lean="none: Mathlib has no admissible rules"}
Risk fonksiyonu sonlu olan her kuralın risk fonksiyonunun sürekli olduğunu varsayın. $\delta$, risk fonksiyonu sonlu olan bir kural olsun ve $\pi_1, \pi_2, \ldots$, $\Theta$ üzerinde şu özellikleri taşıyan sonlu ölçüler olsun.

1. Her $j$ için $r(\pi_j, \delta) < \infty$'dur.
2. $\Theta$'nın boş olmayan her $U$ açık alt kümesi için, bütün $j \ge j_0$ değerlerinde $\pi_j(U) \ge c$ olacak şekilde bir $c > 0$ ve bir $j_0$ vardır.
3. $j \to \infty$ iken $r(\pi_j, \delta) - r(\pi_j) \to 0$ olur.

O zaman $\delta$ kabul edilebilirdir.
:::

::: proof
$\delta'$'nün $\delta$'dan daha iyi olduğunu varsayın. O zaman $\delta'$'nün de risk fonksiyonu sonludur ve iki risk fonksiyonu da süreklidir. @prop:dcsn-bayes-admissible önermesinin ispatındaki gibi, $\theta \in U$ için $R(\theta, \delta') \le R(\theta, \delta) - \varepsilon$ olacak şekilde bir $\varepsilon > 0$ ve boş olmayan bir $U$ açık kümesi vardır. Başka her yerde $R(\theta, \delta') \le R(\theta, \delta)$'dır. $\pi_j$'ye göre integral alın. $j \ge j_0$ için şu geçerlidir:
$$ r(\pi_j, \delta) - r(\pi_j) \ge r(\pi_j, \delta) - r(\pi_j, \delta') \ge \varepsilon \, \pi_j(U) \ge \varepsilon c > 0 , $$
Bu, 3. özellikle çelişir. Farklar 1. özellik gereğince anlamlıdır.
:::

Bu, **Blyth yöntemi**dir (Blyth's method). 2. özellik, ölçülerin $\Theta$'nın hiçbir parçasında sönmediğini söyler.

## Bir boyutta ortalama

::: theorem thm:dcsn-mean-admissible (Normal verilerin ortalaması kabul edilebilirdir) {lean="none: Mathlib has no admissible rules"}
$X_1, \ldots, X_n$, $\theta \in \mathbb{R}$ ve bilinen bir $\sigma^2 > 0$ ile $N(\theta, \sigma^2)$'den bir örneklem olsun. Kare kayıp için $\bar X$ kabul edilebilirdir.
:::

::: proof
*İndirgeme.* $\bar X$ ortalaması yeterlidir. @prop:dcsn-sufficient-rules gereğince $\bar X$'i yalnızca $\bar X$'i kullanan kurallarla karşılaştırmak yeter. Uzunluk biriminin değiştirilmesi $\bar X$'i varyansı $1$ olan bir değişkene dönüştürür ve bütün riskleri aynı sayıyla çarpar. Bu yüzden $X$'in dağılımı $N(\theta, 1)$ ve $\delta(X) = X$ olsun; bunun riski $1$'dir.

*Sonlu risk fonksiyonları süreklidir.* Bir kuralın riski bütün $\theta$ değerleri için sonlu olsun. Riski şudur:
$$ R(\theta) = \int_{\mathbb{R}} h(\theta, x) \, \varphi_0(x - \theta) \, dx , \qquad h(\theta, x) = \int (a - \theta)^2 \, \delta'(x, da) . $$
$b < c$ sayılarını sabitleyin ve $\theta \in [b, c]$ olsun. Gerçek $x$ için $e^{\theta x} \le e^{bx} + e^{cx}$'tir, dolayısıyla $\varphi_0(x - \theta) \le C \, (\varphi_0(x - b) + \varphi_0(x - c))$ olacak şekilde yalnızca $b$ ve $c$'ye bağlı bir $C$ sabiti vardır. Ayrıca $(a - \theta)^2 \le 2 (a - b)^2 + 2 (c - b)^2$'dir ve aynısı, birinci terimde $b$ yerine $c$ yazıldığında da geçerlidir. Demek ki integrand en çok şudur:
$$ C \, \big( 2 h(b, x) + 2 (c - b)^2 \big) \varphi_0(x - b) + C \, \big( 2 h(c, x) + 2 (c - b)^2 \big) \varphi_0(x - c) , $$
Bu, $R(b)$ ve $R(c)$ sonlu olduğundan integrallenebilirdir. Hemen her $x$ için $h(\cdot, x)$ fonksiyonu $\theta$'ya göre bir polinomdur, dolayısıyla integrand $\theta$'ya göre süreklidir. Baskın yakınsaklık (@thm:mct-dominated) gereğince $R$, $[b, c]$ üzerinde süreklidir.

*Ölçüler.* $\pi_j = \sqrt j \cdot N(0, j)$ olsun; bu, kütlesi $\sqrt j$ olan bir ölçüdür. $d = n = \sigma = 1$ ve $\tau^2 = j$ ile @eq:dcsn-normal-bayes-risk gereğince $N(0, j)$ önseli için Bayes riski $\frac{j}{1 + j}$'dir. $X$ kuralının riski her yerde $1$'dir. Dolayısıyla şu geçerlidir:
$$ r(\pi_j, \delta) - r(\pi_j) = \sqrt j \, \Big( 1 - \frac{j}{1 + j} \Big) = \frac{\sqrt j}{1 + j} \to 0 . $$ {#eq:dcsn-blyth-gap}
$\pi_j$ ölçüsünün yoğunluğu $\sqrt j \cdot \frac{1}{\sqrt{2 \pi j}} \, e^{-\theta^2/(2j)} = \frac{1}{\sqrt{2\pi}} \, e^{-\theta^2/(2j)}$'dir; burada $\pi$ sayıdır. Bu, $j$ ile büyür. Demek ki boş olmayan her $U$ açık kümesi ve bütün $j$'ler için $\pi_j(U) \ge \pi_1(U) > 0$'dır. @thm:dcsn-blyth teoreminin bütün varsayımları sağlanır.
:::

$N(0, j)$ için Bayes kuralı $\frac{j}{1 + j} X$'tir. Bu kuralın riski $0$ yakınında $X$'inkinden küçük, $0$'dan uzakta ise büyüktür (@fig:dcsn-blyth).

::: figure fig:dcsn-blyth {fig=p7-dcsn-blyth width=1.0 panels=2}
(a) $X$'in $1$ olan riski (kalın doğru) ve $j = 1$, $4$ ve $16$ için $N(0, j)$ önsellerinin Bayes kurallarının $(j^2 + \theta^2)/(1 + j)^2$ riskleri. (b) $0$ noktasındaki yoğunlukları her $j$ için $(2\pi)^{-d/2}$ olan $j^{d/2} \cdot N(0, j \mathbf{1}_d)$ ölçüleri için Bayes risklerinin farkı. Bir boyutta fark $\sqrt j/(1 + j)$'dir ve $0$'a yakınsar. İki boyutta $2j/(1 + j)$'dir ve $2$'ye yakınsar.
:::

## İki ve daha çok boyut

$d = 2$ için aynı ölçüler işe yaramaz. $0$ noktasındaki yoğunluğu koruyan ölçü $j \cdot N(0, j \mathbf{1}_2)$'dir ve Bayes risklerinin farkı $j \cdot \frac{2}{1 + j} \to 2$ olur. Ortalama $d = 2$ için yine de kabul edilebilirdir. Charles Stein bunu 1956'da ispatladı [@stein1956a]. Blyth yöntemiyle bir ispat, yoğunlukları normal bir yoğunluktan daha yavaş azalan önseller ister ve @exr:dcsn-plane bu ispatı bütünüyle verir. $d \ge 3$ için önsellerin hiçbir seçimi işe yaramaz, çünkü ifade yanlıştır.

::: pitfall pit:dcsn-admissible-good (Kabul edilebilir olmak iyi olmakla aynı şey değildir)
Sabit $3$ kuralı kabul edilebilirdir ve yararsızdır. Daha iyi olan her kuralın hesaplanması zorsa, kabul edilemez bir kural makul bir seçim olabilir. İki kabul edilebilir kural arasında seçim yapmak için bir önsele, en büyük riske ya da @sec:dcsn-equivariance kısmındaki gibi bir simetri koşuluna ihtiyacımız var.
:::

::: check chk:dcsn-admissibility
1. $N(\theta, 1)$ için $\frac{j}{1 + j} X$ kuralının riskini hesaplayın. Hangi $\theta$ için $1$'den küçüktür?
2. $\pi_j = N(0, j)$ olasılık ölçüleri için @thm:dcsn-blyth teoreminin hangi özelliği sağlanmaz? $\pi_j = j \cdot N(0, j)$ için hangisi sağlanmaz?
3. $X$'in dağılımı $N(\theta, 1)$ ve $\Theta = [0, \infty)$ olsun. $X$ kare kayıp için kabul edilebilir midir?
:::
