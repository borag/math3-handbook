---
title: Hangi dönüşümler kararlıdır
source: content/N10-dynamical-systems/04-structural-stability/01-sst-idea.md
source_hash: "3f8aa824"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir model hiçbir zaman tam değildir ve ondan çıkarılan bir sonuç, ancak modeldeki küçük bir değişiklikten sonra da geçerli kalıyorsa işe yarar. Bu kısım, dönüşümler için “küçük değişiklik” ve “geçerli kalmak” kavramlarını kesinleştirir ve bir değişikliğin büyüklüğünün türevlerle ölçülmesi gerektiğini gösterir.

## $C^1$ uzaklığı

Kapalı bir aralığın, $S^1 = \mathbb{R}/\mathbb{Z}$ çemberinin, $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ simidinin ve $\mathbb{R}^n$ içindeki açık kümelerin dönüşümleriyle çalışırız. Çember ve simit üzerinde bir dönüşüm bir yükseltmeyle tanımlanır (@def:orb-lift) ve aynı dereceli iki dönüşümün yükseltmelerinin farkı periyodiktir.

::: definition def:sst-c1-distance ($C^1$ uzaklığı)
$f$ ve $g$, kapalı bir aralığın ya da $U \subseteq \mathbb{R}^n$ açık kümesinin $C^1$ dönüşümleri olsun. Bunların **$C^1$ uzaklığı** (C^1 distance) şudur:
$$ d_1(f, g) = \sup_x \lVert f(x) - g(x) \rVert + \sup_x \lVert Df(x) - Dg(x) \rVert , $$ {#eq:sst-c1-distance}
Supremumlar tanım kümesi üzerinden alınır ve bu uzaklık sonsuz olabilir. $S^1$ ya da $T^2$ dönüşümleri için $d_1(f, g)$, $F - G$ periyodik olacak biçimde $f$'nin $F$ yükseltmeleri ve $g$'nin $G$ yükseltmeleri üzerinden @eq:sst-c1-distance ifadesinin aldığı en küçük değerdir. Böyle yükseltmeler yoksa $d_1(f, g) = \infty$ olur.
:::

Birinci terim değerlerin ne kadar kaydığını, ikinci terim türevlerin ne kadar kaydığını ölçer. Bir aralığın $f(x) = \frac x2$ ve $g(x) = \frac x2 + 0.01 \sin 10x$ dönüşümleri için birinci terim $0.01$, ikinci terim $0.1$'dir (@exr:sst-c1-distance). Çember için yükseltmeler üzerindeki koşul, $f$ ve $g$'nin aynı dereceye sahip olduğunu söyler ve yükseltmeler üzerinden en küçük değeri almak bir tam sayı seçimini ortadan kaldırır.

## Yapısal kararlılık

@thm:orb-conjugacy-keeps teoremine göre bir eşleniklik yörüngeleri yörüngelere, periyodik noktaları aynı periyotlu periyodik noktalara taşır ve yoğunluğu ile yakınsamayı korur. Eşlenik iki dönüşüm, farklı koordinatlarda okunan aynı dinamiğe sahiptir. Kendisine yakın her dönüşüm bu anlamda aynı dinamiğe sahipse dönüşüm kararlıdır.

::: definition def:sst-structurally-stable (Yapısal kararlılık)
$M$, kapalı bir aralık, $S^1$ ya da $T^2$ olsun. $M$'nin bir $C^1$ dönüşümü $f$ için, $d_1(f, g) < \varepsilon$ koşulunu sağlayan $M$'nin her $C^1$ dönüşümü $g$, $M$'nin bir homeomorfizmasıyla $f$'ye eşlenik olacak biçimde bir $\varepsilon > 0$ varsa $f$'ye **yapısal kararlı** (structurally stable) denir (@def:orb-conjugacy). Difeomorfizmalar için $g$, $M$'nin difeomorfizmaları üzerinde değişir.
:::

Eşleniklik bir homeomorfizmadır, difeomorfizma değildir. Pürüzsüz bir eşleniklik bütün periyodik noktaların çarpanlarını korurdu, $f$'nin küçük bir değişikliği ise onları değiştirir. Bu yüzden pürüzsüz eşleniklik, kararlılık için fazla katı bir koşuldur.

Çemberin bir dönmesi yapısal kararlı değildir. $\alpha$ rasyonelse $R_\alpha$'nın her noktası periyodiktir, $\alpha$ irrasyonelse hiçbir nokta periyodik değildir (@thm:orb-irrational-rotation). Her $R_\alpha$ dönmesinin istenildiği kadar yakınında, $\beta$ öbür türden olmak üzere $R_\beta$ dönmeleri vardır; $|\alpha - \beta| \le \frac12$ olduğunda aradaki uzaklık $d_1(R_\alpha, R_\beta) = |\alpha - \beta|$ olur. $[0, 1]$ aralığındaki birim dönüşüm de kararlı değildir: her nokta sabittir, $x \mapsto x + \varepsilon x(1 - x)$ dönüşümünün ise sabit noktaları yalnızca $0$ ve $1$'dir.

## Türev neden yakın olmalı

$f$'nin değişimini yalnızca @eq:sst-c1-distance içindeki birinci terimle, yani $C^0$ uzaklığıyla ölçebilir miydik? Sonraki örnek, bu uzaklığın çok fazla şeye izin verdiğini gösterir.

::: example ex:sst-c0-too-weak (Yakın değerler, çok sayıda sabit nokta)
$\mathbb{R}$ üzerinde $f(x) = \frac x2$ olsun ve $0 < \varepsilon < 1$ için $g_\varepsilon$ şu dönüşüm olsun:
$$ g_\varepsilon(x) = \frac x2 + \varepsilon \sin \frac{x}{\varepsilon^2} . $$
Bu durumda $\sup |g_\varepsilon - f| = \varepsilon$ olur, yani $C^0$ uzaklığında $g_\varepsilon \to f$ olur. $f$ dönüşümünün tek bir sabit noktası vardır: $0$ çukuru. $g_\varepsilon$'un bir sabit noktası $\frac x2 = \varepsilon \sin(x/\varepsilon^2)$ denklemini sağlar, dolayısıyla $[-2\varepsilon, 2\varepsilon]$ içinde yer alır. Bu aralıkta sinüs yaklaşık $4\varepsilon / (2\pi\varepsilon^2) = 2/(\pi\varepsilon)$ periyot tamamlar. $\frac x2$ doğrusu, uçlardaki periyotlar dışında, her periyodu iki kez keser. Bu yüzden $g_\varepsilon$'un yaklaşık $4/(\pi\varepsilon)$ sabit noktası vardır. Bir eşleniklik sabit noktaların sayısını korur, dolayısıyla $g_\varepsilon$, $f$'ye eşlenik değildir. $g_\varepsilon'(x) = \frac12 + \varepsilon^{-1} \cos(x/\varepsilon^2)$ türevi $\varepsilon^{-1}$ kadar büyük olabilir ve $d_1(f, g_\varepsilon) = \varepsilon + \varepsilon^{-1}$ büyüktür.
:::

$C^1$ uzaklığı böyle dönüşümleri engeller, çünkü türevdeki küçük bir değişiklik, $|f'| \le \frac12$ olan bir dönüşümü eğimleri $\pm\varepsilon^{-1}$ olan bir dönüşüme çeviremez.

## Bölümün planı

@sec:sst-persistence, hiperbolik bir sabit noktanın dönüşümün küçük bir $C^1$ değişikliğinde varlığını sürdürdüğünü gösterir ve bu, bir aralıkta yapısal kararlılık verir. Simidin kedi dönüşümü (@sec:sst-cat-map) ve çemberin genişleyen dönüşümleri (@sec:sst-expanding) sonsuz sayıda periyodik noktaya sahiptir ve buna rağmen kararlıdır. Son iki kısım, düzlemdeki ve yüzeylerdeki akışları (@sec:sst-peixoto) ve bütün boyutlardaki Morse-Smale sistemlerini (@sec:sst-morse-smale) ele alır.

::: check chk:sst-idea
1. $[0, 1]$ üzerinde $f(x) = x^2$ ve $g(x) = x^2 + 0.1x$ için $d_1(f, g)$ değerini bulun.
2. $\mathbb{R}$ üzerinde $x \mapsto 2x$ dönüşümü $x \mapsto 3x$ dönüşümüne eşlenik midir? Bu, pürüzsüz bir eşlenikliğin çarpanları koruduğu yönündeki açıklamayla çelişir mi?
3. Çemberin her dönmesinin, $C^1$ uzaklığında istenildiği kadar yakınında, kendisine eşlenik olmayan dönmeler olduğunu gösterin.
:::
