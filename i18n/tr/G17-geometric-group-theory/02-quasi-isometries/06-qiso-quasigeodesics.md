---
title: Kuazi jeodezikler
source: content/G17-geometric-group-theory/02-quasi-isometries/06-qiso-quasigeodesics.md
source_hash: "6df12821"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:qiso-quasi-geodesic (Kuazi jeodezik)
Bir $X$ metrik uzayında, bir $I \subseteq \mathbb{R}$ aralığının $\gamma \colon I \to X$ kuazi izometrik gömmesine **kuazi jeodezik** (quasi-geodesic) denir.
:::

Bir kuazi izometrik gömme, jeodezikleri kuazi jeodeziklere gönderir ve bunların sıçramaları olabilir. Bir kuazi jeodezik bir jeodeziğin yakınında kalmak zorunda değildir (@fig:qiso-spiral).

::: figure fig:qiso-spiral {fig=g17-qiso-spiral width=1.0}
$\gamma(t) = t(\cos \log t, \sin \log t)$ sarmalı, $1 \leq t \leq T$ ve $T = e^{2\pi}$ için, ve $\gamma(1)$ noktasından $\gamma(T)$ noktasına giden doğru parçası. (a) Eğrinin tamamı. Kesikli doğrunun ucu $\gamma(Te^{-\pi/2})$ noktasıdır ve doğru parçasının $0.2079 \, T$ kadar altındadır. (b) $0$ yakınındaki kısım, $e^{\pi} = 23.14$ çarpanıyla büyütülmüş olarak. Bu, $\pi$ kadar döndürülmüş aynı eğridir.
:::

::: proposition prop:qiso-spiral (Logaritmik sarmal)
$\gamma \colon [1, \infty) \to \mathbb{R}^2$, $\gamma(t) = t(\cos \log t, \sin \log t)$ olsun. O zaman şu geçerlidir:
$$ |s - t| \leq |\gamma(s) - \gamma(t)| \leq \sqrt2 \, |s - t| \qquad \text{bütün şu değerler için: } s, t \geq 1 , $$ {#eq:qiso-spiral}
dolayısıyla $\gamma$, $L = \sqrt2$ ve $C = 0$ ile bir kuazi jeodeziktir. Öyle bir $D$ sabiti yoktur ki her $T$ için, $1 \leq t \leq T$ olan $\gamma(t)$ noktaları $\gamma(1)$ noktasından $\gamma(T)$ noktasına giden doğru parçasına en çok $D$ uzaklıkta olsun.
:::

::: proof
$|\gamma(t)| = t$ olduğundan, üçgen eşitsizliği alt sınırı verir. $\gamma'(t) = (\cos \log t, \sin \log t) + (-\sin \log t, \cos \log t)$ türevi iki ortogonal birim vektörün toplamıdır, bu yüzden uzunluğu $\sqrt2$'dir. Bu, üst sınırı verir.

Bir $k \geq 1$ tam sayısı ile $T = e^{2\pi k}$ olsun. O zaman $\gamma(1) = (1, 0)$ ve $\gamma(T) = (T, 0)$ olur. $\gamma(Te^{-\pi/2}) = (0, -Te^{-\pi/2})$ noktasının doğru parçasına uzaklığı en az $e^{-\pi/2} T > 0.2 \, T$ kadardır.
:::

Hiperbolik düzlemde bu olamaz. Bölüm 4, $\mathbb{H}^2$ içindeki bir kuazi jeodeziğin, uçları arasındaki jeodeziğe yalnızca $L$ ve $C$ sabitlerine bağlı bir uzaklık içinde kaldığını gösterir.

::: check chk:qiso-quasigeodesics
1. $t \mapsto (t, \sqrt{t})$, $t \geq 0$, düzlemde bir kuazi jeodezik midir? $t \mapsto (t, t^2)$ bir kuazi jeodezik midir?
2. $\mathbb{Z}^2$ içinde bir yol $n$ adım sağa, sonra $n$ adım yukarı gider. Bu yol kelime metriğinin bir jeodeziğidir. Köşesi, düzlemde uçları arasındaki doğru parçasından ne kadar uzaktadır?
:::
