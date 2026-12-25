---
title: "4 modülünde iki sınıf"
source: content/T3-analytic-number-theory/04-characters-l-functions/01-anch-opening.md
source_hash: "81a03774"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

| $x$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|
| $x$'e kadar $4k + 1$ asalları | 11 | 80 | 609 | 4 783 | 39 175 |
| $x$'e kadar $4k + 3$ asalları | 13 | 87 | 619 | 4 808 | 39 322 |

Sınıfları karşılaştırmak için şu fonksiyonu tanımlayın:
$$ \chi(n) = \begin{cases} 1 & \text{eğer } n = 4k + 1 , \\ -1 & \text{eğer } n = 4k + 3 , \\ 0 & \text{eğer } n \text{ çift ise.} \end{cases} $$
O zaman $\sum_{p \le x} \chi(p)$, tablonun birinci sayısı eksi ikincisidir.

## Bu fonksiyon neden iyidir

Fonksiyonun periyodu $4$'tür ve fonksiyon tam çarpımsaldır: bütün $m$ ve $n$'ler için $\chi(mn) = \chi(m) \chi(n)$'dir. Örneğin $4k + 3$ biçimindeki iki sayının çarpımı $4k + 1$ biçimindedir. Demek ki @thm:ands-euler-product uygulanır ve $s > 1$ için
$$ L(s) = 1 - \frac{1}{3^s} + \frac{1}{5^s} - \frac{1}{7^s} + \cdots = \prod_{p = 4k + 1} \frac{1}{1 - p^{-s}} \prod_{p = 4k + 3} \frac{1}{1 + p^{-s}} . $$ {#eq:anch-l-four}
$|z| \le \frac12$ için $|\log(1 - z) + z| \le |z|^2$'dir, dolayısıyla
$$ \log L(s) = \sum_{p = 4k + 1} \frac{1}{p^s} - \sum_{p = 4k + 3} \frac{1}{p^s} + r(s) , \qquad |r(s)| \le \sum_p \frac{1}{p^2} < 1 . $$ {#eq:anch-log-l-four}

::: example ex:anch-two-classes (İki sınıf da sonsuzdur)
$s$ azalarak $1$'e yaklaşsın. @eq:anch-l-four içindeki serinin işaretleri alterne, terimleri azalandır, dolayısıyla bütün $s > 1$ için $\frac23 = 1 - \frac13 < L(s) < 1$ olur. Demek ki $\log L(s)$ sınırlıdır ve @eq:anch-log-l-four içindeki iki toplamın farkı da sınırlıdır. Ama iki toplamın toplamı $\sum_{p > 2} p^{-s}$'dir. $\sum_p \frac1p$ ıraksadığından bu, sonsuza ıraksar. Demek ki iki toplam da sonsuza ıraksar ve her sınıf sonsuz sayıda asal içerir.
:::

Bu, Dirichlet'nin $q = 4$ için ispatıdır. İspatın $L$ hakkında kullandığı yalnız bir olgu vardır: $s = 1$ yakınında fonksiyon $0$'a yakın değildir.

## Başka bir modül için aynısı

$q = 5$ olsun. $\chi(mn) = \chi(m) \chi(n)$'yi sağlayan, periyodu $5$ olan, $5$'te $0$ olan ve $1, 2, 3, 4$'te $0$ olmayan $\chi$ fonksiyonlarını arıyoruz. $\chi(2) = z$ seçin. O zaman $\chi(4) = z^2$ olur. $8 = 5 + 3$ olduğundan $\chi(3) = z^3$'tür ve $16 = 15 + 1$, $\chi(1) = z^4$ verir. Ama $\chi(1) = \chi(1)^2$'dir, dolayısıyla $\chi(1) = 1$ ve $z^4 = 1$'dir. Dört seçenek vardır, $z = 1, i, -1, -i$:

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|
| $z = 1$ | $1$ | $1$ | $1$ | $1$ | $0$ |
| $z = i$ | $1$ | $i$ | $-i$ | $-1$ | $0$ |
| $z = -1$ | $1$ | $-1$ | $-1$ | $1$ | $0$ |
| $z = -i$ | $1$ | $-i$ | $i$ | $-1$ | $0$ |

Dört satırın ortalamasını, $z$ sayılarının eşlenikleri olan $1, -i, -1, i$ ağırlıklarıyla alın. $n = 2$'de sonuç $\frac14(1 + 1 + 1 + 1) = 1$'dir. $n = 1$'de $\frac14(1 - i - 1 + i) = 0$'dır ve $3$, $4$ ve $5$'te de $0$'dır. Demek ki $2$'nin sınıfı, değerleri karmaşık olan çarpımsal fonksiyonların bir ortalamasıdır. $q$ modülünde böyle kaç fonksiyon vardır ve her sınıf bunların bir ortalaması mıdır?

::: check chk:anch-opening
1. $3$ modülünde bu türden bütün fonksiyonları bulun.
2. Hangi ağırlıklar $5$ modülünde $4$'ün sınıfını seçer?
:::
