---
title: "Sikloit"
source: content/N24-integral-equations/04-abel-radon/05-abeq-tautochrone.md
source_hash: "5dfa6b7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boncuğa dönüyoruz. Bir *kaydırak*, $[0, H]$ üzerinde mutlak sürekli bir $x$ fonksiyonuyla verilir. Kaydırağın $y$ yüksekliğindeki noktası $(x(y), y)$'dir. $y$ yüksekliğine kadar olan uzunluk ve iniş süresi şunlardır:
$$ S(y) = \int_0^y \sqrt{1 + x'(\eta)^2} \, d\eta , \qquad T(h) = \int_0^h \frac{S'(y)}{\sqrt{2g(h - y)}} \, dy . $$ {#eq:abeq-slide-time}
Demek ki $S$ mutlak süreklidir, $S(0) = 0$'dır ve hemen her yerde $S' = \sqrt{1 + x'^2} \ge 1$'dir. $\alpha = \frac12$ ve $f = \sqrt{2g} \, T$ ile @thm:abeq-inversion gereğince $T$ fonksiyonu $S'$'yü hemen her yerde belirler. Tersine, bir $T$ fonksiyonu ancak ve ancak @eq:abeq-descent denkleminin $S' \ge 1$ olan bir $S' \in L^1$ çözümü varsa, hemen her yükseklik için bir kaydırağın süresidir. O zaman $x' = \sqrt{S'^2 - 1}$ alınabilir.

::: example ex:abeq-straight (Süre, yüksekliğin kökünün bir katıdır)
$T(h) = c \sqrt h$ olsun. O zaman $f(t) = c \sqrt{2g} \, \sqrt t$'dir ve @ex:abeq-powers gereğince çözüm $S' = c \sqrt{\frac g2}$ sabitidir. Demek ki $x'$'nün büyüklüğü sabittir ve $x'$'sü sürekli olan bir kaydırak bir doğrudur. Yerle yaptığı $\vartheta$ açısı için $\frac{1}{\sin \vartheta} = c \sqrt{\frac g2}$'dir. Bu, $c \ge \sqrt{2/g}$ olmasını gerektirir ve $c = \sqrt{2/g}$ için boncuk dümdüz aşağı düşer.

$g = 9.81$ için en küçük $c$, $0.4515$'tir. $c = 0.8$ için $S' = 1.7718$ ve $\vartheta = 34.4^\circ$ elde ederiz.
:::

::: definition def:abeq-tautochrone (Eş zaman eğrisi) {lean="none: Mathlib has no curve of this kind"}
$[0, H]$ üzerinde bir kaydırak için $T(h)$, bütün $h \in (0, H]$ için aynı sayıysa ona **eş zaman eğrisi** (tautochrone) denir.
:::

İngilizce “tautochrone” sözcüğü Yunancadır ve “aynı zaman” demektir.

::: theorem thm:abeq-tautochrone (Eş zaman eğrisi bir sikloittir) {lean="none: Mathlib has no Abel equation"}
$x$, $[0, H]$ üzerinde bir kaydırak ve $T_0 > 0$ olsun. $R = \frac{g T_0^2}{\pi^2}$ alın; o zaman $T_0 = \pi \sqrt{\frac Rg}$'dir.

1. Bütün $h \in (0, H]$ için $T(h) = T_0$ olması için gerek ve yeter koşul şudur:
$$ S(y)^2 = \frac{8 g T_0^2}{\pi^2} \, y = 8Ry \qquad \text{şunun için: } 0 \le y \le H . $$ {#eq:abeq-tautochrone-length}
Bu durumda $H \le 2R$'dir ve hemen her $y$ için $x'(y)^2 = \frac{2R - y}{y}$'dir.
2. Ayrıca $x'$, $(0, H]$ üzerinde sürekliyse kaydırak, şu sikloidin bir yayıdır:
$$ x = \pm R (\varphi + \sin \varphi) + x(0) , \qquad y = R (1 - \cos \varphi) , \qquad 0 \le \varphi \le \varphi_H \le \pi . $$ {#eq:abeq-cycloid}
Tersine, böyle her yay, süresi $\pi \sqrt{\frac Rg}$ olan bir eş zaman eğrisidir.
:::

::: proof
*Madde 1.* Bütün $h \in (0, H]$ için $T(h) = T_0$ olsun. O zaman $f = \sqrt{2g} \, T_0$ sabittir ve @eq:abeq-smooth-data, hemen her $y$ için $S'(y) = \frac{\sqrt{2g} \, T_0}{\pi \sqrt y}$ verir. İntegral alıp karesini alarak @eq:abeq-tautochrone-length ifadesini elde edin. Tersine, @eq:abeq-tautochrone-length, $y > 0$ için $S'(y) = \sqrt{\frac{2R}{y}}$ verir ve her $h \in (0, H]$ için şu geçerlidir:
$$ T(h) = \sqrt{\frac Rg} \int_0^h \frac{dy}{\sqrt{y (h - y)}} = \sqrt{\frac Rg} \; B \big( \tfrac12, \tfrac12 \big) = \pi \sqrt{\frac Rg} = T_0 . $$
$1 + x'^2 = S'^2 = \frac{2R}{y}$'den hemen her yerde $x'^2 = \frac{2R - y}{y}$ elde ederiz. Bu negatif değildir, dolayısıyla $H \le 2R$'dir.

*Madde 2.* $x'$ fonksiyonu $(0, H]$ üzerinde süreklidir ve $y < 2R$ için 0 değildir. Demek ki orada tek bir işareti vardır; $+$ diyelim. $\varphi_H \in (0, \pi]$, $y = H$'ye ait olmak üzere, $0 < \varphi \le \varphi_H$ için $y = R(1 - \cos \varphi)$ alın. O zaman $\sin \varphi = \sqrt{(1 - \cos \varphi)(1 + \cos \varphi)}$ olduğundan
$$ \frac{dx}{d\varphi} = \sqrt{\frac{2R - y}{y}} \; \frac{dy}{d\varphi} = \sqrt{\frac{1 + \cos \varphi}{1 - \cos \varphi}} \; R \sin \varphi = R (1 + \cos \varphi) , $$
olur. Bu, $x = R(\varphi + \sin \varphi) + x(0)$ verir. Tersine, böyle bir yay üzerinde $x'(y)^2 = \frac{2R - y}{y}$'dir, dolayısıyla $S'(y) = \sqrt{2R/y}$ ve $S(y)^2 = 8Ry$'dir. Şimdi madde 1'i kullanın.
:::

Sikloidi, $y = 2R$ doğrusunun altında yuvarlanan $R$ yarıçaplı bir çemberin bir noktası çizer. $y = 2R$'de yayın düşey bir teğeti vardır ve oradan yere kadar olan yolun uzunluğu $S(2R) = 4R$'dir. $R = 1$ metre için süre her yükseklikten $1.0030$ saniyedir. Süre 1 saniye olacaksa $R = \frac{g}{\pi^2} = 0.9940$ metredir ve kaydırağın yüksekliği en çok $1.988$ metre olabilir.

Sürelerin eşit olmasının mekanikte bir nedeni vardır. $s(t)$, $t$ anında boncuğun önünde kalan uzunluk olsun. Sikloitte yüksekliği @eq:abeq-tautochrone-length gereğince $y = \frac{s^2}{8R}$'dir, dolayısıyla enerji yasası şudur:
$$ \frac12 \Big( \frac{ds}{dt} \Big)^2 + \frac{g}{8R} \, s^2 = gh . $$
Tel boyunca kuvvet $s'' = -\frac{g}{4R} \, s$ verir. Bu, bir yaya bağlı bir kütlenin denklemidir ve boncuk $s(0) = S(h)$'de durgun hâlden başlar. Demek ki boncuk $s(t) = S(h) \cos \frac{\pi t}{2T_0}$ gibi hareket eder ve bir yayın periyodu genliğe bağlı değildir. Yükseklik $y(t) = h \cos^2 \frac{\pi t}{2T_0}$'dir ve bunu, bölümün başındaki @fig:abeq-cycloid üç boncuk için gösterir.

::: pitfall pit:abeq-folded (Süre yönü görmez)
$x'$'nün sürekliliği olmadan sikloit tek cevap değildir. @eq:abeq-slide-time integrali yalnızca $x'^2$'yi içerir. Demek ki kaydırağın herhangi bir yüksekliğin üstünde kalan parçasını yansıtabiliriz ve bunu birçok yükseklikte yapabiliriz. O zaman boncuk bir ileri bir geri gider ve aynı süreye gerek duyar. $T$'nin belirlediği şey eğri değil, $S(y)$ uzunluğudur.
:::

::: check chk:abeq-tautochrone
1. $T_0$ süresi iki katına çıkacaksa $R$ nasıl değişmelidir?
2. $c > 0$ ile $T(h) = ch$ olan, $[0, H]$ üzerinde bir kaydırak var mıdır?
3. Sikloit üzerindeki bir boncuk, $T_0$ süresinin ne kadarından sonra yolunun yarısını almış olur?
:::
