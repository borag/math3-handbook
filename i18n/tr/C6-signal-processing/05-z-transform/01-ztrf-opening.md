---
title: "Bir yankıyı geri almak"
source: content/C6-signal-processing/05-z-transform/01-ztrf-opening.md
source_hash: "4805b388"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D \ge 1$ örnek cinsinden gecikme, $a$ da yankının büyüklüğü olsun. Kayıt şudur:
$$ y[n] = x[n] + a\, x[n-D] . $$ {#eq:ztrf-echo}
$y$, $a$ ve $D$'yi biliyoruz ve $x$'i istiyoruz.

## Tek satır kod

Küçük sayılarla deneyin. $D = 2$ ve $a = \frac12$ olsun, ses de $0$ ve $1$ zamanlarında $x = (1, 2)$ olsun. O zaman $y = (1, 2, \frac12, 1)$'dir. $0$ ve $1$ zamanlarında henüz yankı gelmemiştir, dolayısıyla $x[0] = 1$ ve $x[1] = 2$'dir. $2$ zamanında $x[0]$'ın yankısı oradadır ve büyüklüğünü biliyoruz: $x[2] = \frac12 - \frac12 \cdot 1 = 0$. Aynı yolla $x[3] = 0$'dır. Ses geri gelmiştir.

Genel olarak @eq:ztrf-echo eşitliğini $x[n]$ için çözeriz:
$$ x[n] = y[n] - a\, x[n-D] . $$ {#eq:ztrf-echo-inverse}
Sağ taraf $x$'in zaten bilinen bir değerini kullanır. Demek ki bu, girdisi $y$ olan bir özyinelemedir (@alg:ltis-filter).

Özyineleme $y$'deki bir hataya ne yapar? Darbe $0$ zamanında $1$ verir. $D$ adım sonra $-a$ çarpanıyla, $2D$ adım sonra $(-a)^2$ ile geri gelir. Demek ki $g$ darbe yanıtı şudur:
$$ g[kD] = (-a)^k \quad (k \ge 0), \qquad g[n] = 0 \ \text{ şunlar için: öteki bütün } n , \qquad \lVert g \rVert_1 = \sum_{k \ge 0} |a|^k . $$ {#eq:ztrf-echo-taps}
$|a| < 1$ için toplam $\frac{1}{1 - |a|}$'dır. @thm:ltis-stability gereğince ters filtre kararlıdır ve her $y[n]$'deki en çok $\varepsilon$ büyüklüğünde bir hata, her $x[n]$'de en çok $\frac{\varepsilon}{1 - |a|}$ kadar bir hata verir. $a = 0.6$ için çarpan $2.5$'tir. Bkz. @fig:ztrf-echo.

## Sesten daha gür bir yankı

$a = 2$ olsun. @eq:ztrf-echo-inverse özyinelemesi kesin sayılar için hâlâ doğrudur, ama $\lVert g \rVert_1 = \infty$'dur ve $y[0]$'daki $10^{-6}$'lık bir hata, $40$ gecikme sonra $2^{40} \cdot 10^{-6}$'lık bir hata verir; bu, bir milyondan fazladır.

Başka bir yol vardır. Denklemi daha eski örnek için çözün:
$$ x[n] = \frac1a\, y[n+D] - \frac1a\, x[n+D] . $$ {#eq:ztrf-echo-future}
Kaydın, $x$'in $0$ olduğu sonundan başlayın ve zamanda geriye gidin. Her adım eski bir hatayı $2$'ye böler. Bu tersin katsayıları $-D, -2D, -3D, \dots$ zamanlarında $\frac1a, -\frac{1}{a^2}, \frac{1}{a^3}, \dots$'dir ve mutlak değerlerinin toplamı $\frac{1}{|a| - 1}$'dir. Demek ki ters filtre kararlıdır, ama nedensel değildir: kaydın geleceğini gerektirir. Saklanmış bir kayıt için bunun zararı yoktur.

$|a| = 1$ için iki yol da kararlı değildir ve başka hiçbir yol yardım etmez. $a = 1$ ve $\omega = \frac{\pi}{D}$ ile $x[n] = e^{i\omega n}$ tonunu alın. Yankı yarım periyot geç gelir, dolayısıyla $y = 0$'dır. Hiç kimse bu kaydı sessizlikten ayırt edemez.

## Polinom olarak filtreler

@ex:ltis-polynomial örneğinde sonlu bir filtre bir polinom, evrişim de çarpım oldu. Şimdi değişken için, yani bir adımlık bir gecikme için, $z^{-1}$ yazın. Yankı $H(z) = 1 + a\, z^{-D}$ polinomudur. Filtreyi geri almak için $\frac{1}{H(z)}$'yi seriye açarız ve bunu yapmanın iki yolu vardır:
$$ \frac{1}{1 + a z^{-D}} = \sum_{k \ge 0} (-a)^k z^{-kD} , \qquad \frac{1}{1 + a z^{-D}} = \frac{a^{-1} z^D}{1 + a^{-1} z^D} = \sum_{k \ge 1} (-1)^{k-1} a^{-k} z^{kD} . $$ {#eq:ztrf-two-expansions}
Birinci serinin katsayıları @eq:ztrf-echo-inverse özyinelemesininkiler, ikincininkiler @eq:ztrf-echo-future özyinelemesininkilerdir. Birinci seri $|z|^D > |a|$ için, ikincisi $|z|^D < |a|$ için yakınsar. Demek ki formül bir filtreyi ancak serinin yakınsadığı yerle birlikte belirler. Bu yer $|z| = 1$ birim çemberini içeriyorsa filtre kararlıdır, çünkü $\sum_n |g[n]|$, terimlerin oradaki mutlak değerlerinin toplamıdır.

::: check chk:ztrf-opening
1. Bir kayıtta, $n \ge 3$ için $y[n] = 0$ olmak üzere, $y = (4, 0, 3, 0, \dots)$'dır ve yankı için $a = -\frac12$ ve $D = 1$'dir. @eq:ztrf-echo-inverse ile $x[0], \dots, x[4]$'ü bulun.
2. Bir sokağın iki duvarı, $0 < D < E$ ile $y[n] = x[n] + a\, x[n-D] + b\, x[n-E]$ verir. İki yankıyı da kaldıran özyinelemeyi yazın. $|a| + |b| < 1$ ise bunun kararlı olduğunu gösterin.
3. $1 + a z^{-D}$ filtresinin hangi $a$'lar için kararlı bir tersi vardır ve hangi $a$'lar için bu ters nedenseldir?
:::
