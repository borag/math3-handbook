---
title: "Aynı anda birçok toplam"
source: content/T3-analytic-number-theory/10-large-sieve/01-anls-opening.md
source_hash: "36b15aa5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$ bir tam sayı ve $N \ge 1$ olsun; $M < n \le M + N$ için $a_n$ karmaşık sayılar olsun. Bu bölümde
$$ S(\alpha) = \sum_{n = M + 1}^{M + N} a_n \, e(n\alpha) . $$ {#eq:anls-sum}
$S$ fonksiyonunun periyodu 1'dir, dolayısıyla $\alpha$, uzunluğu 1 olan bir çemberin bir noktasıdır.

## Bir nokta, bütün noktalar, bazı noktalar

Bir nokta için Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz) şunu verir:
$$ |S(\alpha)|^2 \le N \sum_n |a_n|^2 , $$ {#eq:anls-trivial}
$a_n = e(-n\alpha)$ için eşitlik vardır. Bütün noktalar üzerinden ortalama için çarpımı açarız. $e((n - m)\alpha)$'nın $[0, 1]$ üzerindeki integrali $n = m$ için 1, aksi hâlde 0'dır, dolayısıyla
$$ \int_0^1 |S(\alpha)|^2 \, d\alpha = \sum_n |a_n|^2 . $$ {#eq:anls-parseval}
Ortalama, mümkün olan en büyük değerin $N$'de biridir. Şimdi $R$ tane $\alpha_1, \dots, \alpha_R$ noktası alın. Şunu sağlayan en küçük $\Delta$ sayısını ararız:
$$ \sum_{r = 1}^R |S(\alpha_r)|^2 \le \Delta \sum_{n = M + 1}^{M + N} |a_n|^2 \quad\text{şunların hepsi için: } a_n . $$ {#eq:anls-ls}
Bu biçimdeki bir eşitsizliğe **büyük elek eşitsizliği** (large sieve inequality) denir. Aşikâr sınır $\Delta \le RN$'dir.

::: example
$N = 4$'ü ve $0$ ile $\frac12$ noktalarını alın. $u = a_2 + a_4$ ve $v = a_1 + a_3$ koyun. O zaman $S(0) = u + v$, $S(\frac12) = u - v$ ve
$$ |S(0)|^2 + |S(\tfrac12)|^2 = 2|u|^2 + 2|v|^2 \le 4 \sum_n |a_n|^2 . $$
En iyi sabit 4, aşikâr olan ise 8'dir.
:::

## Yüz terim ve 32 nokta

Sonraki tablo, @fig:anls-opening içindeki 32 kesri ve $N = 100$ olan beş diziyi alır. Son sütun $\sum_r |S(\alpha_r)|^2$'nin $\sum_n |a_n|^2$'ye oranıdır.

| $1 \le n \le 100$ için $a_n$ katsayıları | $\sum_n \lvert a_n \rvert^2$ | Oran |
| --- | --- | --- |
| $a_n = 1$ | 100 | 100.40 |
| $a_n = \Lambda(n)$ | 321.49 | 82.68 |
| $n$ asalsa $a_n = 1$, değilse 0 | 25 | 78.32 |
| $n$ bir kareyse $a_n = 1$, değilse 0 | 10 | 62.00 |
| rastgele işaretler, $a_n = \pm 1$ | 100 | 33.92 |

Oran için aşikâr sınır $32 \cdot 100 = 3200$'dür. Bu noktalar için en iyi sabit 137.05'tir (Kısım 10.9); Kısım 10.3'ün teoremi 189 verir.

Bu büyüklükte bir sınırın bir nedeni şudur. $N$ terimli bir toplam, $\alpha$, $\frac1N$'den çok daha az hareket ettiğinde az değişir. Demek ki $\alpha_r$'deki büyük bir değer, $|S|^2$'yi $\alpha_r$ çevresinde uzunluğu yaklaşık $\frac1N$ olan bir aralıkta büyük yapar. Bu aralıklar ayrıksa @eq:anls-parseval, $\Delta$'nın yaklaşık $N$ olacağını düşündürür. Noktaların uzaklığı $\delta < \frac1N$ ise yalnız $\delta$ uzunluğundaki aralıklar ayrıktır ve bu, $\Delta$'nın yaklaşık $\frac1\delta$ olacağını düşündürür. Sonuç, $\Delta = N + \frac1\delta$'nın her zaman yettiğidir.

## Neden bir elektir?

$\mathcal Z$, $(M, M + N]$ aralığındaki tam sayıların bir kümesi olsun; $n \in \mathcal Z$ için $a_n = 1$, aksi hâlde $a_n = 0$ olsun. O zaman $S(0)$ da $\sum |a_n|^2$ de elemanların $Z$ sayısıdır. $\mathcal Z$'nin bütün elemanları tek sayıysa $S(\frac12) = -Z$'dir. Aynı biçimde, $p$ modülünde bir sınıfa hiç uğramayan bir küme için $|S(\frac ap)| \ge \frac{Z}{p - 1}$ eşitsizliği, $p$ ile aralarında asal olan en az bir $a$ için sağlanır. Birçok asal katkı veriyorsa @eq:anls-ls, $Z^2$ çarpı büyük bir şeyin en çok $\Delta Z$ olduğunu söyler. Demek ki $Z$ küçüktür.

Linnik bunu 1941'de buldu [@linnik1941]. Eleği *büyüktü*, çünkü her asal modülünde birçok sınıfı, örneğin sınıfların yarısını eleyebiliyordu.

::: check chk:anls-opening
1. $N = 2$ olsun ve $0$ ile $\frac12$ noktalarını alın. En iyi $\Delta$ sabitini bulun.
2. $1 \le r \le N$ için $N$ tane $\frac rN$ noktasını alın. $\sum_r |S(\frac rN)|^2 = N \sum_n |a_n|^2$ olduğunu gösterin.
:::
