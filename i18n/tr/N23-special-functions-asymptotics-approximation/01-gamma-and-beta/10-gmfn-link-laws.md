---
title: "Bağlantı: gama fonksiyonundan gelen dağılımlar"
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/10-gmfn-link-laws.md
source_hash: "baadd906"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümün üç integralini P1'deki olasılık dağılımları olarak gösterir. Sonraki hiçbir şey buna bağlı değildir.

## Euler integrallerinden yoğunluklar {#sec:gmfn-link-densities link=P1}

İntegrali sonlu olan pozitif bir fonksiyon, integraline böldüğümüzde bir yoğunluk olur. Bu bölümün fonksiyonları bu yolla üç aile verir.

*Gama dağılımı.* Euler integralinde $t = \lambda s$ ile $\int_0^\infty s^{\alpha - 1} e^{-\lambda s} \, ds = \Gamma(\alpha) / \lambda^\alpha$'dır. Demek ki şekil parametresi $\alpha$, hız parametresi $\lambda$ olan [[gamma-distribution]] için yoğunluk, @def:gamma-law tanımındaki yoğunluktur. Bu dağılıma sahip bir $X$ rastgele değişkeni ve $x > 0$ için iki tam olmayan fonksiyon şunu verir:
$$ \mathbb{P}(X \le x) = \frac{\gamma(\alpha, \lambda x)}{\Gamma(\alpha)} , \qquad \mathbb{P}(X > x) = \frac{\Gamma(\alpha, \lambda x)}{\Gamma(\alpha)} . $$
Tam sayı olan bir $n$ şekil parametresi için @eq:gmfn-incomplete-integer ikinci olasılığı $e^{-\lambda x} \sum_{k < n} \frac{(\lambda x)^k}{k!}$'ye çevirir. Bu, ortalaması $\lambda x$ olan bir Poisson dağılımında $n$'den az olay olasılığıdır. @eq:gmfn-gamma-derivatives gereğince $\ln X$'in ortalaması $\psi(\alpha) - \ln \lambda$'dır.

*Normal dağılım.* $Z$ standart normalse $\mathbb{P}(Z > x) = \frac12 \operatorname{erfc}(x / \sqrt2)$'dir. @prop:gmfn-erfc-bounds önermesindeki üst sınır, $x > 0$ için $\mathbb{P}(Z > x) < \frac{1}{x \sqrt{2\pi}} \, e^{-x^2/2}$ biçimini alır. $x = 3 \sqrt2 = 4.243$ için olasılık $1.1045 \cdot 10^{-5}$'tir.

*Beta dağılımı ve bir simpleks üzerindeki biçimi.* [[beta-distribution]] için yoğunluk, $(0, 1)$ üzerinde $x^{\alpha - 1} (1 - x)^{\beta - 1} / B(\alpha, \beta)$'dır (@def:beta-law). @thm:gmfn-dirichlet, pozitif $a_0, \dots, a_d$ sayılarıyla, $S_d$ simpleksi üzerinde şu yoğunluğu verir:
$$ \frac{\Gamma(a_0 + \dots + a_d)}{\Gamma(a_0) \cdots \Gamma(a_d)} \, x_1^{a_1 - 1} \cdots x_d^{a_d - 1} \, (1 - x_1 - \dots - x_d)^{a_0 - 1} . $$
Bu yoğunluğun dağılımı *Dirichlet dağılımı* adını taşır. $d = 1$ için beta dağılımıdır. $S_d$'nin bir noktası, $x_0 = 1 - x_1 - \dots - x_d$ ile birlikte, toplamı 1 olan $d + 1$ pozitif sayının bir listesidir. Demek ki bu dağılım bir bütünün rastgele paylarını tasvir eder. Teoremin ispatı daha fazlasını söyler: $s = a_0 + \dots + a_{d-1}$ ile, son koordinat $x_d$'nin dağılımı $\operatorname{Beta}(a_d, s)$'dir ve kalanın payları olan $x_i / (1 - x_d)$'ler ondan bağımsızdır.
