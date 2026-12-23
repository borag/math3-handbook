---
title: "Logaritma"
source: content/N13-harmonic-analysis/07-bmo/01-hbm-opening.md
source_hash: "d64bcc3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(0, 1)$ üzerinde $f = \log x$ olsun. $\int_0^1 \log x \, dx = -1$ olduğundan ortalama $-1$'dir ve ancak ve ancak $x > \frac1e$ ise $\log x > -1$'dir. $\log x + 1$'in $0$'ın üstündeki ve altındaki parçalarının integrali aynıdır, dolayısıyla
$$ \int_0^1 |\log x + 1| \, dx = 2 \int_0^{1/e} (-1 - \log x) \, dx = -2 \big[ x \log x \big]_0^{1/e} = \frac2e . $$ {#eq:hbm-log-oscillation}

Şimdi $(0, r)$'yi alın ve $x = ry$ koyun. $\log(ry) = \log r + \log y$ olduğundan fonksiyon yalnızca bir sabit kadar değişir. Bu, ortalamayı kaydırır ve ondan uzaklığı değiştirmez. Demek ki bütün $r > 0$ için
$$ \frac1r \int_0^r \Big| \log x - (\log r - 1) \Big| \, dx = \frac2e . $$ {#eq:hbm-log-scaling}
Sınırlı bir fonksiyon büyük değerler hiç alamaz. Logaritma büyük değerler alır, ama o ölçekteki ortalamadan başlayarak ölçtüğümüzde, bunlar her ölçekte seyrektir.

::: example ex:hbm-log-levels (Düzey kümeleri)
$\log x$, $(0, 1)$ üzerindeki ortalamasından ne sıklıkta uzaktadır? $t \ge 1$ için $\log x + 1 > t$ eşitsizliğinin hiçbir $x < 1$ çözümü yoktur. Demek ki $|\log x + 1| > t$, $\log x < -1 - t$ demektir ve
$$ |\{ x \in (0, 1) : |\log x + 1| > t \}| = e^{-1-t} \qquad (t \ge 1) . $$ {#eq:hbm-log-levels}
$t$'de uzunluğu $1$ olan her adım ölçüyü $e$'ye böler. @eq:hbm-log-scaling gereğince, her $r$ için, $(0, r)$'nin aynı payı $(0, r)$ üzerindeki ortalamadan uzaktadır.
:::

Logaritma nereden gelir? $1$ ile sınırlı olan $f = \operatorname{sgn}$'yi alın. $\frac1\pi \int \frac{\operatorname{sgn} y}{x - y} \, dy$ integrali sonsuzda ıraksar. $f$'yi $|y| = R$'de keseriz. $1_{[a, b]}$'nin dönüşümü $\frac1\pi \log \big| \frac{x - a}{x - b} \big|$'dir, dolayısıyla
$$ H(\operatorname{sgn} \cdot 1_{[-R, R]})(x) = \frac1\pi \log \frac{x^2}{|x^2 - R^2|} = \frac2\pi \log |x| - \frac2\pi \log R - \frac1\pi \log \Big| 1 - \frac{x^2}{R^2} \Big| . $$ {#eq:hbm-sgn}
$R \to \infty$ iken son terim, sınırlı $x$'ler için düzgün olarak, $0$'a yakınsar. $\frac2\pi \log R$ sabiti $\infty$'a ıraksar. Demek ki limit yalnızca sabitleri göz ardı edersek vardır ve o zaman $\frac2\pi \log |x|$'tir. Kısım 7.4 bunu bütün sınırlı fonksiyonlar için kesinleştirir.

::: check chk:hbm-opening
1. $f(x) = x$'in $(0, r)$ üzerindeki ortalamasından ortalama uzaklığını bulun. Bu, $r$'ye göre sınırlı mıdır?
2. $0 < t < 1$ için @eq:hbm-log-levels içindeki küme ne kadar büyüktür?
3. $3 \log x + 5$'in $(0, r)$ üzerindeki ortalamasından ortalama uzaklığı nedir?
:::
