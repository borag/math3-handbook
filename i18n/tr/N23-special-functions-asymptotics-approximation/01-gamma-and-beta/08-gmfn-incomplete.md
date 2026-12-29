---
title: Tam olmayan gama fonksiyonları ve hata fonksiyonu
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/08-gmfn-incomplete.md
source_hash: "a28267fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım ve seri

Olasılığın ve fiziğin birçok integrali, $e^{-t} t^{a-1}$'in yarı doğrunun bir parçası üzerindeki integralidir.

::: definition def:gmfn-incomplete (Tam olmayan gama fonksiyonları) {lean="none: Mathlib has no name for the upper function"}
$x > 0$ olsun. Alt ve üst **tam olmayan gama fonksiyonu** (incomplete gamma function) şunlardır:
$$ \gamma(a, x) = \int_0^x e^{-t} t^{a-1} \, dt \quad (\operatorname{Re} a > 0) , \qquad \Gamma(a, x) = \int_x^\infty e^{-t} t^{a-1} \, dt \quad (a \in \mathbb{C}) . $$ {#eq:gmfn-incomplete}
:::

İki argümanlı $\gamma$ harfi bir fonksiyondur, argümansız $\gamma$ ise yine Euler sabitidir. $\operatorname{Re} a > 0$ için
$$ \gamma(a, x) + \Gamma(a, x) = \Gamma(a) . $$ {#eq:gmfn-incomplete-sum}
$-e^{-t} t^a$'nın türevi $e^{-t} t^a - a e^{-t} t^{a-1}$ olduğundan, integral almak iki indirgeme bağıntısını verir:
$$ \gamma(a + 1, x) = a \, \gamma(a, x) - x^a e^{-x} , \qquad \Gamma(a + 1, x) = a \, \Gamma(a, x) + x^a e^{-x} . $$ {#eq:gmfn-incomplete-recurrence}

$a \in \mathbb{C}$ ve bir $n \ge 0$ tam sayısı için **Pochhammer sembolü** (Pochhammer symbol) şudur:
$$ (a)_n = a (a + 1) \cdots (a + n - 1) , \qquad (a)_0 = 1 . $$ {#eq:gmfn-pochhammer}
Demek ki $(1)_n = n!$'dir ve $a$, $\{0, -1, -2, \dots\}$ içinde değilse $(a)_n = \Gamma(a + n)/\Gamma(a)$'dır. Bu, artan çarpımdır. El kitabının başka ciltleri onu başka biçimde yazar, bazı kitaplar da aynı sembolü $a (a - 1) \cdots (a - n + 1)$ çarpımı için kullanır.

::: proposition prop:gmfn-incomplete-series (Alt fonksiyon için seri) {lean="none: Mathlib does not have this series"}
$\operatorname{Re} a > 0$ ve $x > 0$ için
$$ \gamma(a, x) = x^a e^{-x} \sum_{n=0}^{\infty} \frac{x^n}{(a)_{n+1}} . $$ {#eq:gmfn-incomplete-series}
:::

::: proof
Birinci indirgeme bağıntısı $\gamma(a, x) = \frac1a \big( x^a e^{-x} + \gamma(a + 1, x) \big)$ der. Onu $N$ kez kullanırız:
$$ \gamma(a, x) = x^a e^{-x} \sum_{n=0}^{N-1} \frac{x^n}{(a)_{n+1}} + \frac{\gamma(a + N, x)}{(a)_N} . $$
$\alpha = \operatorname{Re} a > 0$ olsun. O zaman $|\gamma(a + N, x)| \le \int_0^x t^{\alpha + N - 1} \, dt = \frac{x^{\alpha + N}}{\alpha + N}$'dir; $|a + k| \ge \alpha + k$ olduğundan $|(a)_N| \ge (\alpha)_N$'dir. Demek ki son terimin modülü en çok $x^{\alpha + N} / (\alpha)_{N+1}$'dir. Ardışık iki terimin oranı $\frac{x}{\alpha + N + 1} \to 0$ olduğundan bu, 0'a yakınsar.
:::

Bir $a = n \ge 1$ tam sayısı için üst fonksiyon elementerdir. $\Gamma(1, x) = e^{-x}$'ten ve ikinci indirgeme bağıntısından tümevarımla şu bulunur:
$$ \Gamma(n, x) = (n - 1)! \, e^{-x} \sum_{k=0}^{n-1} \frac{x^k}{k!} . $$ {#eq:gmfn-incomplete-integer}

::: example ex:gmfn-incomplete-numbers (Bir sayıya iki yol)
$n = 3$ ve $x = 2$ için @eq:gmfn-incomplete-integer şunu verir: $\Gamma(3, 2) = 2 e^{-2} (1 + 2 + 2) = 10 e^{-2} = 1.3533528$. Demek ki $\gamma(3, 2) = 2 - 10 e^{-2} = 0.6466472$'dir. @eq:gmfn-incomplete-series serisi $8 e^{-2} \big( \frac13 + \frac{2}{12} + \frac{4}{60} + \frac{8}{360} + \cdots \big)$ verir. Bu dört terimle değer $0.6375796$, on terimle $0.6466468$'dir.
:::

## Hata fonksiyonu

::: definition def:gmfn-erf (Hata fonksiyonu) {lean="none: Mathlib has no name for this function"}
$x \in \mathbb{R}$ için **hata fonksiyonu** (error function) ve tamamlayıcı hata fonksiyonu şunlardır:
$$ \operatorname{erf}(x) = \frac{2}{\sqrt\pi} \int_0^x e^{-t^2} \, dt , \qquad \operatorname{erfc}(x) = 1 - \operatorname{erf}(x) = \frac{2}{\sqrt\pi} \int_x^\infty e^{-t^2} \, dt . $$ {#eq:gmfn-erf}
:::

$\operatorname{erfc}$ için verilen iki ifade @thm:gaussian-integral gereğince eşittir. $\operatorname{erf}$ tek fonksiyondur ve $-1$'den $1$'e artar. $x > 0$ için $s = t^2$ değişken değiştirmesi şunu verir:
$$ \operatorname{erf}(x) = \frac{1}{\sqrt\pi} \, \gamma \big( \tfrac12, x^2 \big) , \qquad \operatorname{erfc}(x) = \frac{1}{\sqrt\pi} \, \Gamma \big( \tfrac12, x^2 \big) . $$ {#eq:gmfn-erf-gamma}
Bunu, $(\frac12)_{n+1} = \frac{1 \cdot 3 \cdots (2n + 1)}{2^{n+1}}$ ile, @eq:gmfn-incomplete-series içine koyarız:
$$ \operatorname{erf}(x) = \frac{2}{\sqrt\pi} \, e^{-x^2} \sum_{n=0}^{\infty} \frac{2^n \, x^{2n+1}}{1 \cdot 3 \cdots (2n + 1)} , \qquad x \in \mathbb{R} . $$ {#eq:gmfn-erf-series}
Bütün terimlerin işareti aynıdır, dolayısıyla basamak kaybı olmaz. İntegrandın kuvvet serisi ikinci bir seri verir: $\operatorname{erf}(x) = \frac{2}{\sqrt\pi} \sum_{n \ge 0} \frac{(-1)^n x^{2n+1}}{n! \, (2n + 1)}$. Bu serinin terimleri işaret değiştirir ve $x = 5$ için, $\frac{2}{\sqrt\pi}$ çarpanıyla birlikte, en büyük terim $6 \cdot 10^8$'in üstündedir, toplam ise 1'den küçüktür.

Büyük $x$ için $\operatorname{erfc}(x)$ sayısı o kadar küçüktür ki $1 - \operatorname{erf}(x)$ basamaklarını yitirir. İki basit fonksiyon onu aralarına alır.

::: proposition prop:gmfn-erfc-bounds (Tamamlayıcı hata fonksiyonu için sınırlar) {lean="none: Mathlib has no error function"}
Her $x > 0$ için
$$ \frac{x \, e^{-x^2}}{\sqrt\pi \, (x^2 + \frac12)} < \operatorname{erfc}(x) < \frac{e^{-x^2}}{x \sqrt\pi} . $$ {#eq:gmfn-erfc-bounds}
:::

::: proof
Üç fonksiyon da $x \to \infty$ iken 0'a yakınsar. İki farkın $(0, \infty)$ üzerinde kesin azalan olduğunu gösteririz. Limiti 0 olan kesin azalan bir fonksiyon pozitiftir.

$V(x)$ sağ taraf olsun. O zaman $V'(x) = -\frac{e^{-x^2}}{\sqrt\pi} \big( 2 + \frac{1}{x^2} \big)$ ve $\operatorname{erfc}'(x) = -\frac{2 e^{-x^2}}{\sqrt\pi}$'dir. Demek ki $(V - \operatorname{erfc})'(x) = -\frac{e^{-x^2}}{\sqrt\pi \, x^2} < 0$'dır.

$W(x)$ sol taraf olsun. Türevi şudur:
$$ W'(x) = \frac{e^{-x^2}}{\sqrt\pi} \Big( \frac{\frac12 - x^2}{(x^2 + \frac12)^2} - \frac{2x^2}{x^2 + \frac12} \Big) = \frac{e^{-x^2}}{\sqrt\pi} \Big( \frac{1}{(x^2 + \frac12)^2} - 2 \Big) . $$
İkinci eşitlik için $\frac{2x^2}{x^2 + 1/2} = 2 - \frac{1}{x^2 + 1/2}$ yazarız. Demek ki $(\operatorname{erfc} - W)'(x) = -\frac{e^{-x^2}}{\sqrt\pi \, (x^2 + \frac12)^2} < 0$'dır.
:::

Üst sınırın alt sınıra oranı $1 + \frac{1}{2x^2}$'dir. Demek ki her sınırın bağıl hatası $\frac{1}{2x^2}$'den küçüktür. @fig:gmfn-erfc bunu logaritmik ölçekte gösterir.

::: figure fig:gmfn-erfc {fig=n23-gmfn-erfc width=0.92}
Solda: $0.3 \le x \le 4$ için $\operatorname{erfc}(x)$'in (düz çizgi) ve iki sınırının (kesikli) $\log_{10}$'u. Sağda: iki sınırın $\operatorname{erfc}(x)$'e oranları. Bu oranlar 1'e iki taraftan yaklaşır.
:::

::: example ex:gmfn-erfc-three (3'teki değer)
$x = 3$ için $e^{-9} = 1.2340980 \cdot 10^{-4}$'tür. Sınırlar $2.19873 \cdot 10^{-5}$ ve $2.32088 \cdot 10^{-5}$, değer $\operatorname{erfc}(3) = 2.20905 \cdot 10^{-5}$'tir. Alt sınır değerin $\%0.47$ altında, üst sınır $\%5.1$ üstündedir.
:::

::: check chk:gmfn-incomplete
1. $(\frac12)_3$ ve $(-2)_4$'ü hesaplayın.
2. $\int_0^\infty e^{-t^2} \, dt$ ve $\int_x^\infty e^{-t^2/2} \, dt$ integrallerini $\operatorname{erfc}$ ile ifade edin.
3. $\Gamma$'nın 0'da bir kutbu olduğu hâlde $\Gamma(0, x)$ neden tanımlıdır? $x \to 0^+$ iken ne olur?
:::
