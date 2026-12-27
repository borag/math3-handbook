---
title: Alıştırmalar
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/exercises.md
source_hash: "33fd9b18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dbak-three-fifths {level=1}
$h(\frac35)$ değerini $\mathbb{Q}$'nun yerlerinden ve minimal polinomdan bulun.
:::

::: exercise exr:dbak-root-two {level=1}
$h(\sqrt2)$ değerini iki yolla bulun.
:::

::: exercise exr:dbak-height-zero {level=1}
$h(\alpha) = 0$ eşitliğinin ancak ve ancak $\alpha$ sayısı $0$ ya da bir birim kök ise sağlandığını gösterin.
:::

::: exercise exr:dbak-mahler-quadratic {level=1}
$x^2 - 4x + 1$ polinomunun Mahler ölçüsünü ve köklerinin yüksekliğini bulun.
:::

::: exercise exr:dbak-height-inverse {level=2 lean=true}
$h(1/\alpha) = h(\alpha)$ eşitliğini $\alpha \neq 0$ için polinomdan yola çıkarak gösterin.
:::

::: exercise exr:dbak-largest-coefficient {level=2}
$P \in \mathbb{C}[x]$ polinomunun derecesi $d$ olsun. $H(P)$ katsayılarının mutlak değerlerinin en büyüğü, $L(P)$ ise mutlak değerlerin toplamı olsun.

1. $H(P) \leq \binom{d}{\lfloor d/2\rfloor}M(P)$ olduğunu ve her $d$ için eşitliğin mümkün olduğunu gösterin.
2. $\log\lvert z - a\rvert$ ifadesinin birim çember üzerindeki ortalamasının $\lvert a\rvert = 1$ için $0$ olduğunu gösterin. Buradan $M(P) \leq L(P)$ sonucunu çıkarın.
:::

::: exercise exr:dbak-height-sum {level=2}
$h(\alpha_1 + \dots + \alpha_k) \leq h(\alpha_1) + \dots + h(\alpha_k) + \log k$ olduğunu gösterin. $\log k$ yerine daha küçük bir sayı konabilir mi?
:::

::: exercise exr:dbak-degree-one {level=2}
Derecesi $1$ olan kaç cebirsel sayının yüksekliği en çok $\log10$ olur?
:::

::: exercise exr:dbak-trivial {level=2}
$a, b \geq 1$ tam sayılar olsun. $\lvert a\log2 - b\log3\rvert > \frac12 3^{-b}$ olduğunu gösterin.
:::

::: exercise exr:dbak-integral {level=2}
$\int_0^1\frac{dx}{1 + x^3}$ integralinin aşkın olduğunu gösterin.
:::

::: exercise exr:dbak-pi-log-two {level=2}
$\pi + \log2$ sayısının aşkın olduğunu gösterin.
:::

::: exercise exr:dbak-reduction-fails {level=2}
$\nu = a + b\tau$ olsun; burada $a, b$ tam sayılardır ve $\lvert b\rvert \leq M$ sağlanır. @lem:dbak-reduction içindeki $\varepsilon$ için, her $q$ değerinde $\varepsilon \leq 0$ olduğunu gösterin. $-M \leq b \leq 0$ ise bu neden şaşırtıcı değildir?
:::

::: exercise exr:dbak-powers-diverge {level=2}
@thm:dbak-quantitative (ifade edildi) sonucundan, $\max(a, b) \to \infty$ iken $\lvert2^a - 3^b\rvert \to \infty$ olduğunu çıkarın.
:::

::: exercise exr:dbak-constant-shape {level=2}
@thm:dbak-matveev (ifade edildi) içindeki $K$'yi ve $\alpha_1, \dots, \alpha_{n-1}$ sayılarını sabit tutun; yalnızca $\alpha_n$ ve $b_i$ sayıları değişsin. $\alpha_n$'ye ve $b_i$ sayılarına bağlı olmayan bir $C$ sayısıyla $\log\lvert\Gamma\rvert > -C\max(1, h(\alpha_n))(1 + \log B)$ olduğunu gösterin. Bir $\alpha^k$ çarpanı $\alpha_n = \alpha^k$, $b_n = 1$ olarak ya da $\alpha_n = \alpha$, $b_n = k$ olarak okunabilir. Büyük $k$ için hangisi daha iyidir?
:::

::: exercise exr:dbak-nonreciprocal {level=3}
$P \in \mathbb{Z}[x]$ polinomunun derecesi $d \geq 1$ olsun; $P(0) \neq 0$ ve $P^*(x) = x^dP(1/x)$ için $P^* \neq \pm P$ olsun. $M(P) \geq \frac{\sqrt5}2$ olduğunu gösterin. İpucu: $P(0) = \pm1$ ve baş katsayı $1$ iken $P(0)P/P^*$ ifadesini bir kuvvet serisi olarak ve birim çember üzerinde mutlak değeri $1$ olan iki fonksiyonun bölümü olarak yazın.
:::

::: exercise exr:dbak-alternating {level=3}
En az iki basamaklı olan ve basamakları $a \neq b$ olmak üzere $abab\dots$ biçiminde dizilen bütün Fibonacci sayılarını bulun.
:::

::: exercise exr:dbak-two-logs {level=4}
$\alpha_1, \alpha_2 > 0$ çarpımsal olarak bağımsız gerçek cebirsel sayılar olsun. Bu bölümün yöntemiyle, öyle bir hesaplanabilir $C > 0$ sayısının var olduğunu gösterin ki
$$ \lvert b_1\log\alpha_1 - b_2\log\alpha_2\rvert > e^{-C(\log B)^9} $$
eşitsizliği, en az biri $0$'dan farklı olan ve $\lvert b_i\rvert \leq B$ koşulunu sağlayan bütün $b_1, b_2$ tam sayıları için geçerli olsun; burada $B \geq 3$ alınır.
:::

::: exercise exr:dbak-near-powers {level=3 compute=true}
@thm:dbak-two-logs (ifade edildi) sonucunu ve $\frac{\log3}{\log2}$ sayısının sürekli kesrini kullanarak $0 < \lvert2^a - 3^b\rvert < 100$ koşulunu sağlayan bütün $a, b \geq 0$ tam sayılarını bulun.
:::
