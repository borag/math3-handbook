---
title: "Bağlantı: Dirichlet serileri ve toplamlar"
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/10-melh-link-dirichlet-series.md
source_hash: "64f23efa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Analitik sayı teorisi, bir $\sum_{n \le x} a_n$ toplamının büyüklüğünü $\sum a_n n^{-s}$ serisinin kutuplarından okur. Bunu bu bölümün harmonik toplamlarıyla karşılaştıralım.

## Bir ters dönüşüm olarak Perron formülü {#sec:melh-link-perron link=T3}

$a_n \in \mathbb{C}$ olsun ve $\Lambda(s) = \sum_{n \ge 1} a_n n^{-s}$, $\operatorname{Re} s = c > 0$ için mutlak yakınsasın. $g$, $(0, 1)$'in gösterge fonksiyonu olsun, dolayısıyla $\operatorname{Re} s > 0$ için $g^*(s) = \frac1s$'dir. Harmonik toplam ve dönüşümü şudur:
$$ G(u) = \sum_{n=1}^\infty a_n \, g(nu) = \sum_{n < 1/u} a_n , \qquad G^*(s) = \frac{\Lambda(s)}{s} , $$ {#eq:melh-cutoff-sum}
Dönüşümün formülü @thm:melh-harmonic teoremindendir. $x = \frac1u$ ile @thm:melh-inversion teoreminin formülü şöyle olurdu:
$$ \sum_{n < x} a_n = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \Lambda(s) \, \frac{x^s}{s} \, ds . $$ {#eq:melh-perron}
Bu, [[perron-formula|Perron formülüdür]]. Ama $G$'nin sıçramaları vardır ve $\frac{1}{s}$ doğru üzerinde integrallenebilir değildir, dolayısıyla @thm:melh-inversion uygulanamaz. Formül üç değişiklik gerektirir; T3 bunları @lem:anxf-perron-kernel içindeki çekirdekle ispatlar. İntegral, $c - iT$'den $c + iT$'ye integrallerin limitidir. $x$ bir tam sayıysa son terim $\frac12$ çarpanıyla sayılır. Sonlu bir $T$ için de açık bir sınırı olan bir hata vardır (@thm:anxf-perron).

| | bu bölüm | sayı teorisi |
| --- | --- | --- |
| ağırlık | pürüzsüz bir $g$ ile $g(nu)$ | $n < x$ |
| ağırlığın dönüşümü | düşey doğrular üzerinde hızlı azalır | $\frac1s$ |
| ters dönüşüm | mutlak yakınsak | $T \to \infty$ için limit |
| parametre | $u \to 0+$ | $x = \frac1u \to \infty$ |

*Pürüzsüz ağırlıklar.* Yavaş azalmadan kurtulmanın alışılmış yolu, $g$'nin yerine kompakt destekli pürüzsüz bir $w$ fonksiyonu koymaktır. T3'te böyle $w$'ler için, $w$ $C^2$ sınıfından olmak üzere, [[mellin-inversion-holomorphic|Mellin dönüşümünün tersine çevrilmesinin]] ayrı bir ifadesi vardır (@prop:anxf-mellin-inversion). Orada dönüşüm $|s|^{-2}$ gibi azalır. @thm:melh-inversion daha azını ister: dönüşümü integrallenebilir olan sürekli bir fonksiyon. Dönüşümün iki tanımı aynıdır. $\sum a_n w(\frac nx)$ toplamı, $w$'nin $u = \frac1x$'teki harmonik toplamıdır.

*Kutuplar.* $a_n = d(n)$ olsun, dolayısıyla $\Lambda = \zeta^2$'dir. $\zeta(s)^2 \, \frac{x^s}{s}$'nin $s = 1$'deki çift katlı kutbunun rezidüsü $x \ln x + (2\gamma - 1) x$'tir; bu, $\sum_{n \le x} d(n)$ için ana terimdir. Kesmenin yerine $e^{-n/x}$ ağırlığı konursa rezidü, @prop:melh-divisors gereğince, $x \ln x + \gamma x$'tir. Birinci terimler aynıdır. İkinciler değildir, çünkü $\Gamma(s)$ ve $\frac1s$'nin $s = 1$'deki türevleri farklıdır.

$a_n$ von Mangoldt fonksiyonu olsun; bu fonksiyon, $n$, $k \ge 1$ ile bir $p$ asalının bir $p^k$ kuvvetiyse $\ln p$, yoksa 0'dır. Dirichlet serisi $-\frac{\zeta'(s)}{\zeta(s)}$'dir. Devamının, $\zeta$'nın her $\rho$ sıfırında bir kutbu vardır. Doğru sola kaydığında her sıfır bir $-\frac{x^\rho}{\rho}$ terimi verir. $0 < \operatorname{Re} s < 1$ şeridindeki sıfırlar sonsuz sayıdadır. Onlar üzerindeki toplam yalnızca koşullu yakınsar ve sıfırlardan uzak duran yatay doğrular gerekir. @ex:melh-binary içindeki ikili toplam için böyle doğruları elle seçtik. T3'te bu seçim ispatın bir parçasıdır.

Sonraki hiçbir şey bu kısma bağlı değildir.

::: check chk:melh-link-dirichlet-series
1. $a_n = 1$ ve $c > 1$ için @eq:melh-perron formülünü biçimsel olarak kullanın. $s = 1$ ve $s = 0$'daki kutuplar hangi terimleri verir ve hatanın bir periyot üzerindeki ortalaması nedir?
2. $0 < x < 1$ için $g(x) = 1 - x$ ve $x \ge 1$ için $g(x) = 0$ olsun. $g^*$'ı hesaplayın. $\Lambda$ doğru üzerinde mutlak yakınsıyorsa @thm:melh-inversion, $\sum_n a_n g(nu)$'ya uygulanabilir mi?
:::
