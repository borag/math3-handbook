---
title: "Fonksiyonel denklemin açık bıraktığı"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/01-anzf-opening.md
source_hash: "0a155774"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün programı $|\zeta(\sigma + it)|$'yi üç düşey doğru üzerinde hesaplar.

| $t$ | $\sigma = 2$ | $\sigma = \frac12$ | $\sigma = -1$ | $(t/2\pi)^{3/2}$ |
|---|---|---|---|---|
| $10$ | $1.2006$ | $1.5492$ | $2.4226$ | $2.0078$ |
| $100$ | $1.1920$ | $2.6927$ | $75.6882$ | $63.4936$ |
| $1000$ | $0.9597$ | $0.9978$ | $1926.8716$ | $2007.8451$ |

Birinci sütun $1$'e yakın kalır. $\sigma = 2$ için serinin her teriminde $|n^{-s}| = n^{-2}$'dir, dolayısıyla $|\zeta(2 + it)| \le \zeta(2) = 1.6449\ldots$ olur. [[euler-product|Euler çarpımı]] alttan bir sınır verir. Her çarpan için $|1 - p^{-s}|^{-1} \ge (1 + p^{-2})^{-1}$'dir ve bu sayıların çarpımı $\zeta(4)/\zeta(2) = 0.6579\ldots$'dur, çünkü $(1 + p^{-2})^{-1} = (1 - p^{-2})/(1 - p^{-4})$'tür.

Üçüncü sütun sonuncusu gibi büyür ve bunun nedeni fonksiyonel denklemdir. Ortadaki sütun hiçbir kural göstermez. Bu bölüm o sütun hakkındadır.

## Bir çarpan olarak fonksiyonel denklem

@eq:gz-asymmetric formülünde $s$ yerine $1 - s$ koyun. O zaman
$$ \zeta(s) = X(s) \, \zeta(1 - s) , \qquad X(s) = 2 (2\pi)^{s - 1} \sin\Big( \frac{\pi s}{2} \Big) \Gamma(1 - s) . $$ {#eq:anzf-factor}
Simetrik biçim @eq:gz-functional-equation aynı çarpanı başka bir şekilde verir,
$$ X(s) = \pi^{s - 1/2} \, \frac{\Gamma\big( \frac{1 - s}{2} \big)}{\Gamma\big( \frac s2 \big)} , $$ {#eq:anzf-factor-symmetric}
ve $X(s) X(1 - s) = 1$ olduğunu gösterir.

::: example ex:anzf-minus-one (Solda bir değer)
$s = -1$'de çarpan $X(-1) = 2 (2\pi)^{-2} \sin(-\frac\pi2) \, \Gamma(2) = -\frac{1}{2\pi^2}$'dir. Demek ki $\zeta(-1) = -\frac{1}{2\pi^2} \cdot \frac{\pi^2}{6} = -\frac1{12}$'dir. $\sigma = -1$ doğrusunda $|\zeta(2 - it)|$ çarpanı $0.65$ ile $1.65$ arasında kalır. Demek ki üçüncü sütun $X(-1 + it)$'nin büyüklüğünü gösterir. Kısım 2.4 bunun $(t/2\pi)^{3/2}$'ye yakın olduğunu ispatlar.
:::

Demek ki $\sigma > 1$ için seri, $\sigma < 0$ için @eq:anzf-factor vardır. Aradaki şeritte hem $s$ hem de $1 - s$ serinin yarı düzleminin dışındadır.

## Kritik şerit ve sıfırları

::: definition def:anzf-critical-strip (Kritik şerit, kritik doğru)
$0 < \operatorname{Re} s < 1$ olan $s$'lerin kümesine **kritik şerit** (critical strip) denir. $\operatorname{Re} s = \frac12$ doğrusuna **kritik doğru** (critical line) denir. $-2, -4, -6, \dots$ sayılarına $\zeta$'nın **aşikâr sıfır**ları (trivial zeros) denir. $\zeta$'nın kritik şeritteki bir sıfırına **aşikâr olmayan sıfır** (nontrivial zero) denir ve bu sıfır $\rho = \beta_\rho + i\gamma_\rho$ biçiminde yazılır.
:::

Bunlar bütün sıfırlardır ve ispatın çoğu N5, Kısım 12.7'dedir. Bunu tek bir ifadede topluyoruz.

::: proposition prop:anzf-zeros (Sıfırların yeri)
1. $\zeta$'nın kritik şeridin dışındaki sıfırları aşikâr sıfırlardır ve bunların her biri basittir.
2. $\rho$ aşikâr olmayan bir sıfır ise $\bar\rho$, $1 - \rho$ ve $1 - \bar\rho$ da aynı mertebeden aşikâr olmayan sıfırlardır.
:::

::: proof
@thm:gz-euler-product gereğince $\sigma > 1$ için, @thm:gz-no-zeros-line gereğince de $\sigma = 1$ için sıfır yoktur. $\sigma \le 0$ ve $s \neq 0$ olsun. @eq:anzf-factor formülündeki $1 - s$ sayısının gerçek kısmı $1 - \sigma \ge 1$'dir ve bu sayı $1$ değildir. Demek ki $\zeta(1 - s)$ sonludur ve $0$ değildir; @cor:gz-gamma-no-zeros gereğince $\Gamma(1 - s)$ de sonludur ve $0$ değildir. Dolayısıyla $\zeta(s) = 0$ olması tam olarak $\sin\frac{\pi s}{2} = 0$ olduğunda, yani $s = -2, -4, \dots$ noktalarında gerçekleşir; sinüsün sıfırları da basittir. $s = 0$'da değer $\zeta(0) = -\frac12$'dir.

İkinci madde için: $\overline{\zeta(\bar s)}$ ve $\zeta(s)$, $s \neq 1$ için holomorftur ve $s > 1$ için aynıdır, dolayısıyla eşittir. Bu, $\bar\rho$'yu mertebesiyle birlikte verir. Kritik şeritte $X(s)$ holomorftur ve $0$ değildir, çünkü orada $\sin\frac{\pi s}{2} \neq 0$'dır ve $\Gamma(1 - s)$ sonludur ve $0$ değildir. Demek ki $\zeta(s)$ ile $\zeta(1 - s)$'nin $\rho$'da aynı mertebeden sıfırları vardır.
:::

@fig:anzf-opening içinde şeritteki bütün sıfırlar kritik doğru üzerindedir. Orada $1 - \bar\rho = \rho$'dur, dolayısıyla bir sıfır başka bir sıfırla birlikte gelir. Doğrunun dışındaki bir sıfır ise başka üç sıfırla birlikte gelirdi. [[riemann-hypothesis|Riemann hipotezi]] bunun olmadığını söyler. Bu bölümde hiçbir şey onu varsaymaz.

::: check chk:anzf-opening
1. $\zeta(4) = \frac{\pi^4}{90}$'dan ve @eq:anzf-factor formülünden $\zeta(-3)$'ü bulun.
2. $0.7 + 100i$'nin $\zeta$'nın bir sıfırı olduğunu varsayın. Başka hangi üç sıfır olurdu?
3. @eq:anzf-factor neden $\zeta(\frac12 + it)$ için bir sınır vermez?
:::
