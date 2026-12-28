---
title: Orijinden uzak noktalar
source: content/P8-high-dimensional-probability/02-random-vectors/01-rvd-opening.md
source_hash: "39e9d674"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük $n$ için $\lvert g \rvert$ neden neredeyse sabittir? Uzunluğun karesi, bağımsız terimlerin bir toplamıdır:
$$ \lvert g \rvert^2 = g_1^2 + \cdots + g_n^2 , \qquad \mathbb{E} \lvert g \rvert^2 = n , \qquad \operatorname{Var} \lvert g \rvert^2 = n \operatorname{Var}(g_1^2) = n (3 - 1) = 2n . $$ {#eq:rvd-square-moments}
Böyle bir toplam, beklenen değerinden $\sqrt n$ mertebesinde bir terim kadar farklıdır. $n$ yakınında, $\lvert g \rvert^2$ içindeki $s$ kadarlık bir değişim $\lvert g \rvert$ değerini yaklaşık $s / (2 \sqrt n)$ kadar değiştirir. Böylece karedeki $\sqrt n$ mertebesinde bir değişim, uzunlukta $1$ mertebesinde bir değişime dönüşür.

::: example ex:rvd-gaussian-length (Uzunluğun beklenen değeri ve varyansı)
@prop:cvar-sphere-area ve kutupsal koordinatlar (@thm:cvar-polar) gereğince $\lvert g \rvert$ bir $p_n$ yoğunluğuna sahiptir ve bu yoğunluk şudur:
$$ p_n(r) = \frac{\sigma(S^{n-1})}{(2\pi)^{n/2}} \, r^{n-1} e^{-r^2/2} = \frac{r^{n-1} e^{-r^2/2}}{2^{n/2 - 1} \, \Gamma(n/2)} \qquad (r > 0) . $$ {#eq:rvd-length-density}
$r \, p_n(r)$ ifadesinin integrali, $n$ yerine $n + 1$ konmuş aynı türden bir integraldir. Buna göre
$$ \mathbb{E} \lvert g \rvert = \sqrt2 \; \frac{\Gamma\big(\frac{n+1}{2}\big)}{\Gamma\big(\frac n2\big)} , \qquad \operatorname{Var} \lvert g \rvert = n - \big( \mathbb{E} \lvert g \rvert \big)^2 . $$ {#eq:rvd-mean-length}

| $n$ | $\sqrt n$ | $\mathbb{E} \lvert g \rvert$ | $\operatorname{Var} \lvert g \rvert$ | standart sapma |
| --- | --- | --- | --- | --- |
| $3$ | $1.732$ | $1.596$ | $0.4535$ | $0.673$ |
| $100$ | $10$ | $9.975$ | $0.4987$ | $0.706$ |
| $1000$ | $31.623$ | $31.615$ | $0.4999$ | $0.707$ |

Varyans $\frac12$ değerine yakınsar (@exr:rvd-variance-half). Her boyutta $1$'in altındadır.
:::

$g$'nin yoğunluğu orijinde en büyüktür, ama $r$ ve $r + dr$ yarıçapları arasındaki kabuğun hacmi $r^{n-1}$ gibi büyür. @eq:rvd-length-density içindeki iki çarpanın çarpımı maksimumunu $r = \sqrt{n - 1}$ noktasında alır. Büyük $n$ için bir yuvarın hacminin neredeyse tamamı sınırının yakınındadır.

::: example ex:rvd-ball-shell (Bir yuvarın hacmi sınırının yakınındadır)
$B$, $\mathbb{R}^n$ uzayının birim yuvarı olsun. Yarıçapı $1 - \frac1n$ olan yuvarın hacmi $(1 - \frac1n)^n \, m(B)$ olur. Buna göre sınırdaki $\frac1n$ kalınlığındaki kabuğun hacimdeki payı $1 - (1 - \frac1n)^n$ olur ve bu pay $1 - \frac1e = 0.632$ değerine yakınsar. $n = 1000$ için $0.001$ kalınlığındaki bir katman, yuvarın $\%63.2$'sini içerir.
:::

Bağımsız iki Gauss vektörü $g$ ve $h$ arasındaki açı için $h$'yi sabit tutalım. $\langle g, h \rangle$ çarpımı, bağımsız normal değişkenlerin bir toplamıdır ve bu toplamın varyansı $\lvert h \rvert^2$'dir, bu yüzden $\lvert h \rvert$ mertebesindedir. Kosinüs, bu çarpımın $\lvert g \rvert \lvert h \rvert$ ile bölümüdür, bu yüzden $1/\sqrt n$ mertebesindedir. $n = 1000$ için bu değer $0.032$ olur ve açı, $1.8$ derecelik bir standart sapma farkıyla $90$ derecedir. Sonraki kısım, normal dağılımın yerine bağımsız alt Gauss koordinatların herhangi bir dağılımını koyar.

::: check chk:rvd-opening
1. Hangi $t$ kalınlığı için $1 - t < \lvert x \rvert \le 1$ kabuğu, $1000$ boyuttaki birim yuvarın hacminin yarısına sahiptir?
2. $n = 2$ için $\lvert g \rvert$ uzunluğunun en olası değeri nedir? Sabit bir küçük alan için $g$'nin kendisinin en olası bölgesi nedir?
:::
