---
title: "Terimler birbirini ne kadar götürür?"
source: content/T3-analytic-number-theory/09-exponential-sums/01-anex-opening.md
source_hash: "f06f8218"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu biçimdeki bir toplama **üstel toplam** (exponential sum) denir:
$$ S = \sum_{n \in I} a_n \, e(f(n)) $$ {#eq:anex-sum}
Burada toplam bir $I$ aralığındaki tam sayılar üzerindendir, $a_n$ katsayıları karmaşıktır ve $f$ gerçek bir fonksiyondur; $f$'ye toplamın *fazı* denir. Çoğu zaman bütün $a_n$'ler 1'dir. O zaman her terimin mutlak değeri 1'dir ve $|S|$ en çok terimlerin sayısıdır. Bu, *aşikâr sınır*dır.

## Üç büyüklük

Tablo, $\alpha = \frac{\sqrt 5 - 1}{2}$ için @fig:anex-opening içindeki üç yürüyüşü sürdürür. Son sütunda, $\log p$ ağırlıklarıyla $p \le N$ asalları vardır. Asal sayı teoremine göre bu toplamın aşikâr sınırı yaklaşık $N$'dir.

| $N$ | $\sqrt N$ | $\lvert \sum_{n \le N} e(n\alpha) \rvert$ | $\lvert \sum_{n \le N} e(n^2\alpha) \rvert$ | $\lvert \sum_{p \le N} \log p \; e(p\alpha) \rvert$ |
| --- | --- | --- | --- | --- |
| $10^3$ | 31.6 | 0.11 | 32.83 | 64.4 |
| $10^4$ | 100.0 | 0.94 | 45.97 | 167.2 |
| $10^5$ | 316.2 | 1.02 | 62.19 | 882.4 |

İlk toplam sınırlı kalır. İkincinin $\sqrt N$'ye oranı 1.038, 0.460 ve 0.197'dir. Üçüncüsü daha büyüktür, ama $N$'nin yanında yine küçüktür. Şimdi $\alpha$'nın yerine $\frac13$ koyun. Üç terimlik bir blok $1 + 2e(\frac13) = i\sqrt3$ verir. Bütün bloklar aynı yönü gösterir ve $N = 10^4$ için toplamın büyüklüğü $5774 = 0.577 N$'dir.

Bu bölümde bir toplam ancak bir nedeni varsa büyüktür ve bu neden, paydası küçük bir kesirdir.

## Olağan büyüklük kareköktür

$\alpha$ üzerinden ortalama, böyle bir toplamın çoğu $\alpha$ için ne kadar büyük olduğunu gösterir.

::: proposition prop:anex-mean-square (Kareler ortalaması)
$m_1, \dots, m_N$ birbirinden farklı tam sayılar ve $a_1, \dots, a_N$ karmaşık sayılar olsun. O zaman
$$ \int_0^1 \Big|\sum_{n = 1}^N a_n \, e(m_n \alpha) \Big|^2 d\alpha = \sum_{n = 1}^N |a_n|^2 . $$ {#eq:anex-mean-square}
:::

::: proof
Kare, $\sum_{n, k} a_n \overline{a_k} \, e((m_n - m_k) \alpha)$'dır. $e(m\alpha)$'nın $[0, 1]$ üzerindeki integrali $m = 0$ için 1, öbür her $m$ tam sayısı için 0'dır. Yalnız $n = k$ olan terimler kalır.
:::

$m_n = n^2$ ve $a_n = 1$ alınırsa $|S|^2$'nin ortalaması $N$'dir. $\log p$ ağırlıklı asallar için bu ortalama $\sum_{p \le N} \log^2 p$'dir ve bu, yaklaşık $N \log N$'dir. Demek ki bütün $\alpha$'lar için geçerli olan ve $\sqrt N$'nin altında kalan bir sınır umamayız. $\sqrt N$'ye yakın bir sınır ise çoğu zaman yalnızca bir sanıdır.

## Küçük bir kazanç yeter

$|S| \le N^{0.99}$ gibi bir sınır, $\sqrt N$'nin yanında zayıf görünür. Bu sınır bile teoremler ispatlar, çünkü birçok problemde toplam bir hatadır ve ana terimin büyüklüğü $N$'dir.

- Her $h \neq 0$ tam sayısı için $\frac1N \sum_{n \le N} e(h x_n) \to 0$ ise $x_1, x_2, \dots$ sayıları 1 modülünde eşit biçimde dağılır (@sec:anex-primes). Herhangi bir $o(N)$ sınırı yeter.
- Bölüm 1'de $\tau(n)$'nin $n \le x$ üzerinden toplamındaki hata $O(\sqrt x)$'tir. Bu hata, yaklaşık $\sqrt x$ tane $\{\frac xn\} - \frac12$ teriminin bir toplamıdır. $\frac13$ üssüne ulaşırız.
- $\sigma = \frac12$ doğrusu üzerinde $\zeta(s)$'yi $n \le t$ için $n^{-1/2} e({-\frac{t}{2\pi}} \log n)$ terimlerinin bir toplamı olarak yazarız. Aşikâr sınır $O(t^{1/2})$ verir; biz $t^{1/6} \log t$'ye ulaşırız.

::: check chk:anex-opening
1. $N = 100$ ve $N = 102$ için $\sum_{n \le N} e(\frac n4)$ toplamını bulun.
2. $|S|^2$'nin $\alpha$ üzerinden ortalaması $N$'dir. $[0, 1]$'deki bütün $\alpha$'lar için $|S(\alpha)| \le 1$ olması $N \ge 2$ iken mümkün müdür?
:::
