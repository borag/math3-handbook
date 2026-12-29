---
title: Ne zaman durmalı
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/06-eums-divergence.md
source_hash: "84897f02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Seri ıraksar

Sabit bir $m$ terim sayısı için Stirling formülünün hatası $z \to \infty$ iken 0'a yakınsar. Sabit bir $z$ için terim sayısı büyürken ne olur?

::: proposition prop:eums-divergence (Iraksaklık ve en küçük terim) {lean="none: Mathlib has no asymptotic result for the Bernoulli numbers"}
1. $j \to \infty$ iken $|B_{2j}| \Big/ \dfrac{2 (2j)!}{(2\pi)^{2j}} \to 1$'dir. $\sum_{j \ge 1} \frac{B_{2j}}{2j (2j - 1) z^{2j-1}}$ Stirling serisi her $z \ne 0$ için ıraksar ve terimleri sınırlı değildir.
2. $x > 0$ için $A(x) = \min_{j \ge 1} \frac{|B_{2j}|}{2j(2j - 1) x^{2j-1}}$, terimlerin mutlak değerlerinin en küçüğü olsun. O zaman
$$ A(x) \Big/ \frac{e^{-2\pi x}}{\pi \sqrt x} \to 1 \qquad (x \to \infty) . $$ {#eq:eums-least-term}
:::

::: proof
*Madde 1.* @eq:eums-bernoulli-size gereğince oran $\zeta(2j)$'dir ve $\zeta(2j) \to 1$'dir. Demek ki $r = |z|$ ve $u = 2j - 1$ ile $j$ numaralı terimin mutlak değeri şudur:
$$ \frac{2 (2j)! \, \zeta(2j)}{(2\pi)^{2j} \, 2j (2j - 1) \, r^{2j-1}} = \frac{\zeta(2j)}{\pi} \, b_u , \qquad b_u = \frac{(u - 1)!}{y^u} , \quad y = 2\pi r . $$ {#eq:eums-term-size}
$b_{u+1} / b_u = u/y$ oranı sonsuza gider, dolayısıyla $b_u \to \infty$'dur.

*Madde 2.* Plan, önce bütün $u \ge 1$ tam sayıları üzerinden $b_u$'nun en küçük değerini bulmak, sonra tek sayı olan $u$'lara ve $\zeta(2j)$ çarpanına geçmektir. $r = x$ olsun.

*$b_u$'nun en küçük değeri.* $b_{u+1} = \frac uy b_u$'dan, $b_u$'nun $u < y$ olduğu sürece azaldığını, ondan sonra azalmadığını görürüz. Demek ki en küçük değer $v = \lceil y \rceil$'dedir. $0 \le s < 1$ ile $v = y + s$ olsun. $m = 1$ ile @thm:eums-stirling gereğince $(v - 1)! = \Gamma(v) = \sqrt{2\pi / v} \, v^v e^{-v} (1 + O(\frac1v))$'dir, dolayısıyla
$$ b_v = \sqrt{\frac{2\pi}{v}} \Big( 1 + \frac sy \Big)^{y+s} e^{-y-s} \Big( 1 + O \Big( \frac1y \Big) \Big) . $$
Burada, $0 \le s < 1$ için düzgün olarak, $(1 + \frac sy)^{y+s} = e^{s + O(1/y)}$'dir. Bu yüzden $b_v = \sqrt{2\pi / y} \, e^{-y} (1 + O(\frac1y))$'dir ve $y = 2\pi x$ ile bu, $\frac{1}{\sqrt x} e^{-2\pi x} (1 + O(\frac1x))$'dir.

*Tek sayı olan $u$ ve çarpan.* $v$ ve $v + 1$ sayılarından biri tek sayıdır. Ona $u_0 = 2j_0 - 1$ deriz. Oran formülü gereğince $b_{u_0} \le \frac{v}{y} b_v \le (1 + \frac1y) b_v$'dir. Bütün $j$'ler için $\zeta(2j) \ge 1$ olduğundan
$$ \frac{b_v}{\pi} \le A(x) \le \frac{\zeta(2j_0)}{\pi} \, b_{u_0} \le \frac{\zeta(2j_0)}{\pi} \Big( 1 + \frac1y \Big) b_v . $$
$x \to \infty$ iken $j_0 \to \infty$ ve $\zeta(2j_0) \to 1$'dir. İki uçtaki ifade, $\frac{e^{-2\pi x}}{\pi \sqrt x}$'e bölününce, 1'e yakınsar.
:::

İspat en küçük terimin nerede olduğunu da gösterir: $2j - 1$ yaklaşık $2\pi x$'tir, dolayısıyla $j$ yaklaşık $\pi x$'tir. Bu yere kadar terimler azalır, ondan sonra sınırsız büyür. @fig:eums-terms üç $x$ değeri için terimleri gösterir.

::: figure fig:eums-terms {fig=n23-eums-terms width=0.85}
$x = 1$, $x = 3$ ve $x = 10$ için Stirling serisinin $\frac{B_{2j}}{2j(2j-1) x^{2j-1}}$ terimlerinin mutlak değerleri, logaritmik ölçekte. En küçük terimler $j = 4$, $j = 10$ ve $j = 32$'dedir. Büyüklükleri $6.0 \cdot 10^{-4}$, $1.2 \cdot 10^{-9}$ ve $5.2 \cdot 10^{-29}$'dur.
:::

## En iyi durma yeri

$x > 0$ için $n$ terimden sonraki hata 0 ile $n + 1$ numaralı terim arasındadır (@thm:eums-stirling). Demek ki güvenli bir kural şudur: terimleri azaldıkları sürece toplayın ve en küçük terimden önce durun. O zaman hata en çok en küçük terim kadardır ve bu, yaklaşık $e^{-2\pi x}/(\pi \sqrt x)$'tir. Daha çok terim sınırı kötüleştirir ve kısa sürede sonucu da kötüleştirir.

::: example ex:eums-best-stop (1, 3 ve 10'da Stirling serisi)
Her $n$ için $\ln \Gamma(x)$'i serinin $n$ terimiyle, 50 basamakla hesaplar ve hatası en küçük olan $n$'yi ararız. Hata yine kesin değer eksi yaklaşık değerdir.

| $x$ | En iyi $n$ | Hata | En küçük terim | Büyüklüğü | $e^{-2\pi x}/(\pi \sqrt x)$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | $-2.88 \cdot 10^{-4}$ | $j = 4$ | $5.952 \cdot 10^{-4}$ | $5.944 \cdot 10^{-4}$ |
| 3 | 10 | $5.89 \cdot 10^{-10}$ | $j = 10$ | $1.198 \cdot 10^{-9}$ | $1.197 \cdot 10^{-9}$ |
| 10 | 32 | $2.58 \cdot 10^{-29}$ | $j = 32$ | $5.193 \cdot 10^{-29}$ | $5.192 \cdot 10^{-29}$ |

$x = 1$'de kesin değer $\ln \Gamma(1) = 0$'dır. $1, 2, 3, 4, 5$ ve 6 terimle hatalar $-2.3 \cdot 10^{-3}$, $5.1 \cdot 10^{-4}$, $-2.9 \cdot 10^{-4}$, $3.1 \cdot 10^{-4}$, $-5.3 \cdot 10^{-4}$ ve $1.4 \cdot 10^{-3}$'tür. Hiçbir $n$ seçimi $\ln \Gamma(1)$'in dört doğru ondalık basamağını vermez. $x = 10$'da 31 terimle hata $-2.61 \cdot 10^{-29}$'dur. Demek ki en küçük terimden hemen önce durmak neredeyse aynı derecede iyidir.
:::

Her satırda en iyi hata, en küçük terimin yaklaşık yarısıdır. Bunun nedeni, en küçük terimin yakınında ardışık terimlerin büyüklüklerinin neredeyse aynı, işaretlerinin zıt olmasıdır. O zaman kesin değer, ardışık iki kısmi toplamın neredeyse tam ortasındadır.

En küçük terim yeterince küçük değilse hiçbir yeni terim yardım etmez, ama daha büyük bir argüman yardım eder. $\Gamma(z + 1) = z \Gamma(z)$'den, önce $z > 0$ için, sonra @thm:cif-identity gereğince yarıklı düzlemde şu bulunur:
$$ \operatorname{Log} \Gamma(z) = \operatorname{Log} \Gamma(z + n) - \sum_{k=0}^{n-1} \operatorname{Log}(z + k) . $$ {#eq:eums-shift}
$z = 1$ ve $n = 9$ için seriyi $10$'da kullanırız ve $\ln \Gamma(1)$ yalnızca $3 \cdot 10^{-29}$ hatayla çıkar. Bir öteleme $n$ logaritmaya mal olur ve en küçük terimi yaklaşık $e^{-2\pi n}$ ile çarpar; bu, her birim için neredeyse üç ondalık basamaktır. $\Gamma$ için Stirling serisini kullanan bütün iyi programlar bu yolla çalışır.

Bu bölümün öteki serileri de aynı biçimde davranır. @ex:eums-basel içindeki $B_{2j}/N^{2j+1}$ düzeltmelerinin büyüklüğü yaklaşık $2 (2j)! / ((2\pi)^{2j} N^{2j+1})$'dir ve en küçüğü $j = \pi N$ yakınındadır. @ex:eums-basel tablosu bundan çok önce durur.

::: check chk:eums-divergence
1. Stirling serisi, öteleme olmadan, $\ln \Gamma(5)$'in yaklaşık kaç ondalık basamağını verebilir?
2. $x = 1$'de $j = 3$ ve $j = 4$ terimlerinin oranını @eq:eums-stirling-series serisinden hesaplayın. Bu, en küçük terimin yeri hakkında ne söyler?
3. Serinin ıraksaması @thm:eums-stirling ile çelişir mi?
:::
