---
title: "Bağlantı: bir disk üzerinde ve bir yuvar içinde dalgalar"
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/10-bsfn-link-boundary-value-problems.md
source_hash: "ab1a50b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:bsfn-opening kısmında davulun modlarını N4'ten aldık. Burada zarın denkleminden modlara giden yol vardır. Aynı yol uzaydaki bir yuvar için de geçerlidir ve orada @sec:bsfn-addition kısmındaki $n + \frac12$ mertebeleri kendiliğinden ortaya çıkar.

## Bir disk üzerinde ve bir yuvar içinde dalgalar {#sec:bsfn-link-ball link=N9}

$B$ birim diski üzerindeki bir zar, hızın 1 olduğu birimlerde, kenarda $u = 0$ ile $u_{tt} = \Delta u$'ya göre hareket eder. [[separation-of-variables-pde|Değişkenlerine ayırma]], $u = R(r) \, \Theta(\theta) \, T(t)$ çözümlerini arar. O zaman üç çarpanın kendi denklemleri vardır:
$$ T'' = -\lambda T , \qquad \Theta'' = -n^2 \, \Theta , \qquad r^2 R'' + r R' + (\lambda r^2 - n^2) R = 0 . $$
$2\pi$ periyodu $n$'yi tam sayı yapar. @thm:psv-disc ispatının gösterdiği gibi yalnızca $\lambda > 0$ olabilir. 0'da sınırlı olan bir $R$ çözümü $J_n(\sqrt\lambda \, r)$'nin bir katıdır ve kenar $\sqrt\lambda = j_{n,k}$ verir (@sec:psv-disc). @thm:psv-disc, modların tam olduğunu kompakt bir operatör için spektral teoremle ispatlar. Bizim @thm:bsfn-complete teoremimiz aynı sonucu karmaşık analizle verir ve bütün $\nu > -1$ mertebeleri için geçerlidir. Uzaydaki yuvar için tam sayı olmayan mertebeler gerekir.

Şimdi $B$, $\mathbb{R}^3$'teki birim yuvar ve $S$ onun sınırı olsun. $\cos n\theta$ ve $\sin n\theta$ yerine derecesi $l$ olan bir $Y$ [[spherical-harmonic|küresel harmoniğini]] alırız. $Y$, ışınlar üzerinde sabit bir fonksiyon olarak $-\Delta Y = \frac{l(l+1)}{r^2} Y$ eşitliğini sağlar (@prop:psv-dimension). Demek ki $u = R(r) \, Y$ için $-\Delta u = \lambda u$ denklemi şuna dönüşür:
$$ r^2 R'' + 2r R' + \big( \lambda r^2 - l(l + 1) \big) R = 0 . $$
$\kappa > 0$ olan $\lambda = \kappa^2$ için bu, @def:bsfn-spherical tanımındaki $j_l(\kappa r)$ fonksiyonunun denklemidir. Demek ki $J_{l+1/2}$'nin sıfırlarıyla şu modları elde ederiz:
$$ u(x) = j_l(j_{l+1/2,k} \, r) \; Y\big( \tfrac xr \big) , \qquad -\Delta u = j_{l+1/2,k}^2 \, u , \qquad u = 0 \text{ şurada: } S . $$ {#eq:bsfn-ball-modes}
0'da da bütün mertebelerden türevleri vardır. Çünkü $j_l(\kappa r)$, $r^l$ çarpı $r^2$'nin bir kuvvet serisidir ve $r^l \, Y(x/r)$ bir polinomdur.

*Bütün modlar.* $Y$, her derecenin küresel harmoniklerinin bir ortonormal tabanını dolaşsın. @eq:bsfn-ball-modes modlarının $L^2(B)$'de tam olduğunu gösteririz. $f \in L^2(B)$ hepsine ortogonal olsun ve derecesi $l$ olan bir $Y$ için $g(r) = \int_S f(r\omega) \, \overline{Y(\omega)} \, dS(\omega)$ koyalım. Cauchy-Schwarz eşitsizliği gereğince $\int_0^1 |g(r)|^2 r^2 \, dr < \infty$'dur, dolayısıyla $\sqrt r \, g(r)$, $L^2((0, 1), r \, dr)$'dedir. Her $k$ için, bir $c_k \ne 0$ sabitiyle,
$$ 0 = \int_0^1 g(r) \, j_l(j_{l+1/2,k} r) \, r^2 \, dr = c_k \int_0^1 \sqrt r \, g(r) \; J_{l+1/2}(j_{l+1/2,k} r) \, r \, dr . $$
$\nu = l + \frac12$ ile @thm:bsfn-complete gereğince hemen hemen her yerde $g = 0$'dır. Bu, sayılabilir sayıdaki $Y$'nin her biri için geçerlidir. Demek ki hemen hemen her $r$ için $f(r\omega)$ fonksiyonu bütün küresel harmoniklere ortogonaldir ve @thm:psv-spherical-harmonics gereğince $S$ üzerinde hemen hemen her yerde 0'dır. Demek ki $f = 0$'dır.

Demek ki sınırda $u = 0$ olan bir yuvarın tonları, $J_{l+1/2}$ fonksiyonlarının, her birinin katlılığı $2l + 1$ olan sıfırlarıdır:

| $l$ | en düşük $j_{l+1/2,k}$ | katlılık | en düşük tona oran |
|---|---|---|---|
| 0 | $j_{1/2,1} = \pi = 3.14159$ | 1 | $1$ |
| 1 | $j_{3/2,1} = 4.49341$ | 3 | $1.43030$ |
| 2 | $j_{5/2,1} = 5.76346$ | 5 | $1.83457$ |
| 0 | $j_{1/2,2} = 2\pi = 6.28319$ | 1 | $2$ |

$l = 0$ olan tonların oranı, bir teldeki gibi $1 : 2 : 3 : \cdots$'tür. Nedeni şudur: $u$ yalnızca $r$ ve $t$'ye bağlıysa $r u$ telin denklemini çözer. Davulun tonları böyle bir oranda değildir ve @ex:psv-drum bundan kulak için ne çıktığını gösterir.

Sonraki hiçbir şey bu kısma bağlı değildir.

::: check chk:bsfn-link-ball
1. $R$ üzerinde $r = 0$'daki hangi koşul, yuvardaki $R$ denkleminin ikinci çözümünü dışarıda bırakır? $l = 0$ için ikinci çözüm nasıldır?
2. Sınırdaki koşul şimdi, kapalı bir yuvardaki ses için olduğu gibi, $\frac{\partial u}{\partial r} = 0$'dır. $l = 0$ olan tonları hangi denklem verir?
:::
