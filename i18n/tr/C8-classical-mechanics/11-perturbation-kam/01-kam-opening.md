---
title: "İntegrallenebilir bir sistemin yakınında"
source: content/C8-classical-mechanics/11-perturbation-kam/01-kam-opening.md
source_hash: "6e44e9bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğadaki sistemlerin pek azı integrallenebilirdir. Ama birçoğu integrallenebilir bir sisteme yakındır. Gezegenler birbirini biraz bozar ve bir saat, titreyen bir destek üzerinde sallanır. Bu bölüm, küçük bir değişikliğin Bölüm 10'un torlarına ne yaptığını sorar.

## Problem

$T^n \times D$, açıları $\varphi$ ve etkileri $I \in D \subseteq \mathbb{R}^n$ olan, @thm:larn-action-angle teoremindeki gibi bir etki-açı değişkenleri kümesi olsun. Şu Hamilton fonksiyonunu inceleriz:
$$ H(\varphi, I) = H_0(I) + \varepsilon H_1(\varphi, I) , \qquad 0 < \varepsilon \ll 1 , $$ {#eq:kam-perturbed}
burada $H_0$ ve $H_1$ pürüzsüzdür. $H_0$ fonksiyonu integrallenebilir kısım, $\varepsilon H_1$ ise pertürbasyondur. @def:larn-frequency-map tanımındaki $\nu(I) = \partial H_0/\partial I$ frekans dönüşümüyle Hamilton denklemleri şunlardır:
$$ \varphi' = \nu(I) + \varepsilon\frac{\partial H_1}{\partial I} , \qquad I' = -\varepsilon\frac{\partial H_1}{\partial\varphi} . $$ {#eq:kam-equations}
$\varepsilon = 0$ için etkiler sabittir ve her $I = \text{sabit}$ toru değişmezdir. $\varepsilon > 0$ için etkiler hareket eder, ama yavaşça. $\lvert\partial H_1/\partial\varphi\rvert \le C$ ise
$$ \lvert I(t) - I(0)\rvert \le C\varepsilon t . $$ {#eq:kam-trivial}
Bu sınır, $1/\varepsilon$'a göre kısa olan sürelerde hiçbir şey olmadığını söyler. $1/\varepsilon$ anında $1$ büyüklüğünde bir değişime izin verir. Demek ki iki soru vardır.

1. Etkiler $1/\varepsilon$ anına kadar ne yapar? Ortalamalar bunu @sec:kam-averaging ve @sec:kam-adiabatic kısımlarında cevaplar.
2. Bütün zamanlar için ne yaparlar? KAM teoremi bunu torların çoğu için @sec:kam-theorem kısmında cevaplar.

## İki model

::: example ex:kam-planets (Gezegenler)
Kütleleri $\varepsilon m_1$ ve $\varepsilon m_2$ olan iki gezegen, kütlesi $1$ olan bir güneşin etrafında hareket etsin. Gezegenler birbirine etki etmeseydi her biri bir Kepler elipsi üzerinde hareket ederdi. Bu, @prop:hjac-delaunay önermesinin Delaunay değişkenlerinde $H_0$'ı verir. Gezegenler arasındaki kuvvet, güneşin kuvvetinden $\varepsilon$ çarpanıyla küçüktür. Jüpiter için bu çarpan yaklaşık $1/1000$'dir. Modelin bir güçlüğü vardır: @prop:hjac-delaunay gereğince bir Kepler elipsinin enerjisi $\Lambda$'ya bağlıdır, ama öteki iki etkiye bağlı değildir. Demek ki $H_0$ dejeneredir.
:::

::: example ex:kam-extended (Periyodu olan bir kuvvet)
$H(q, p, t)$'nin $t$'ye göre periyodu $2\pi$ olsun. Bir $s$ açısı ile bir $P$ momentumu ekleriz ve şunu koyarız:
$$ \hat H(q, s, p, P) = H(q, p, s) + P . $$ {#eq:kam-extended}
Hamilton denklemleri $s' = 1$ verir ve $s(0) = 0$ için $q$ ve $p$'nin denklemleri eskileridir. Demek ki periyodik bir kuvveti olan bir serbestlik derecesi, zamana bağlı olmayan iki serbestlik dereceli bir sistemdir. Kuvvet, Kısım 11.2'de sarkacı sarsar, Kısım 11.6'da rotora darbe vurur.
:::

## Kuvvet serileri neden başarısız olur?

İlk düşünce, çözümü $\varepsilon$'un bir kuvvet serisi olarak yazmaktır. Aşağıdaki örnek, bunun aynı anda hem doğru hem yararsız olabileceğini gösterir.

::: example ex:kam-secular (Seküler bir terim)
$x(0) = 1$ ve $x'(0) = 0$ olan $x'' + (1 + \varepsilon)^2x = 0$ osilatörünün çözümü şudur:
$$ x(t) = \cos\bigl( (1 + \varepsilon)t \bigr) = \cos t - \varepsilon t\sin t - \tfrac12\varepsilon^2t^2\cos t + \cdots $$ {#eq:kam-secular}
Seri bütün $t$ ve $\varepsilon$ için yakınsar. Ama çözüm sınırlıdır, birinciden sonraki her sonlu toplam ise sınırlı değildir. $t = \pi/\varepsilon$'da ilk iki terimin büyüklüğü $\pi$ olabilir. $t$ çarpanı, frekanstaki küçük bir hatadan gelir.
:::

$t$ ile bu biçimde büyüyen bir terime seküler denir. Çare, frekansı çözümle birlikte düzeltmektir ve bunu @sec:kam-small-divisors kısmında yaparız. İki ya da daha çok frekansla ikinci bir güçlük ortaya çıkar. O zaman serinin, $z \in \mathbb{Z}^n$ olmak üzere, $\langle z, \nu\rangle$ paydaları vardır. Bunlar [[resonant-torus|rezonanslı bir torda]] $0$'dır ve @prop:larn-resonant-dense gereğince, dejenere olmayan bir $H_0$ için rezonanslı torlar yoğundur. Demek ki etkilerin her açık kümesi üzerinde, payları sıfır olmadıkça, bazı terimler sonsuzdur.

::: check chk:kam-opening
1. @eq:kam-equations denklemlerini $H_0 = \nu I$, $H_1 = \cos\varphi$ ve $n = 1$ için çözün. @eq:kam-trivial büyük $t$ için iyi bir sınır mıdır?
2. Onları $H_0 = I_1$, $H_1 = \cos\varphi_2$ ve $n = 2$ için çözün. @eq:kam-trivial şimdi ne der?
3. $t = 1/\varepsilon$'da $10^{-3}$'ten küçük bir hata için @eq:kam-secular serisinin kaç terimi yeter?
:::
