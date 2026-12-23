---
title: "Karakterler"
source: content/T3-analytic-number-theory/10-large-sieve/05-anls-characters.md
source_hash: "ef49b3e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac aq$ noktaları $q$ modülündeki sınıflara aittir, karakterler de öyle. Bir Gauss toplamı eşitsizliği bir taraftan öbürüne taşır.

## Kesirlerden karakterlere

::: theorem thm:anls-multiplicative (Karakterler için büyük elek)
Her $Q \ge 1$ tam sayısı ve bütün $a_n$ karmaşık sayıları için
$$ \sum_{q \le Q} \frac q{\varphi(q)} {\sum_{\chi \bmod q}}^{\!\!*} \, \Big| \sum_{n = M + 1}^{M + N} a_n \chi(n) \Big|^2 \le (N + Q^2) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$ {#eq:anls-multiplicative}
:::

Bu, **karakterler için büyük elek**tir (large sieve for characters). $q = 1$ için biricik karakter $\chi = 1$'dir. İlkeldir ve terimi $|\sum a_n|^2$'dir. $q = 2$ için ilkel karakter yoktur.

::: proof
$\chi$, $q$ modülünde ilkel bir karakter ve $g(\overline\chi)$ Gauss toplamı olsun. @eq:anch-chi-expansion gereğince
$$ \chi(n) = \frac1{g(\overline\chi)} \sum_{a \bmod q} \overline\chi(a) \, e\Big(\frac{an}q\Big) \quad\text{bütün tam sayılar için: } n . $$
Bu, iki tarafın da 0 olduğu $\gcd(n, q) > 1$ durumunda da geçerlidir. Burada $\chi$'nin ilkel olmasına ihtiyacımız vardır. $a_n$ ile çarpın ve toplayın:
$$ \sum_n a_n \chi(n) = \frac1{g(\overline\chi)} \sum_{a \bmod q} \overline\chi(a) \, S\Big(\frac aq\Big) . $$
$|g(\overline\chi)|^2 = q$ olduğundan (@thm:anch-gauss-sum) şu elde edilir:
$$ q \, {\sum_{\chi \bmod q}}^{\!\!*} \, \Big| \sum_n a_n \chi(n) \Big|^2 \le \sum_{\chi \bmod q} \Big| \sum_{a \bmod q} \overline\chi(a) \, S\Big(\frac aq\Big) \Big|^2 = \varphi(q) {\sum_{a \bmod q}}^{\!\!*} \, \Big| S\Big(\frac aq\Big) \Big|^2 . $$
Ortada, negatif olmayan öbür karakterlerin terimlerini ekledik. Son adım kareyi açar ve $q$ modülündeki bütün karakterlerin ortogonalliğini kullanır (@thm:anch-orthogonality). $\varphi(q)$'ya bölün, $q \le Q$ üzerinden toplayın ve @cor:anls-farey sonucunu kullanın.
:::

::: example
$Q = 3$, $N = 3$ ve $a_n = 1$ alın. İlkel karakterler 1 ve $\chi_3$'tür; $\sum \chi_3(n) = 1 - 1 + 0 = 0$'dır. Sol taraf $3^2 = 9$'dur. $a_1 = 1$, $a_2 = -1$, $a_3 = 0$ için sol taraf $\frac32 \cdot 2^2 = 6$'dır. Sağ taraflar 36 ve 24'tür.
:::

## Eşitsizlik ne söyler?

Modülü en çok $Q$ olan ilkel karakterlerin sayısı yaklaşık olarak $Q^2$'nin sabit bir katıdır. $N \le Q^2$ ise teorem, $\big|\sum a_n \chi(n)\big|^2$'nin ortalamasının en çok $\sum |a_n|^2$'nin sabit bir katı olduğunu söyler. Bu, işaretleri rastgele olan bir toplamın büyüklüğüdür. $a_n = \Lambda(n)$ ve tek başına bir karakter için böyle bir sınırı, logaritmalar bir yana, yalnız genelleştirilmiş Riemann hipotezi altında biliriz. $\sqrt N$'den çok daha küçük $Q$ için teorem asallar bakımından fazla zayıftır ve Bölüm 11, Kısım 10.8'in çift doğrusal biçimine gerek duyar.

Eşitsizlik, bütün karakterler birlikte alınırsa yanlıştır. $(\sqrt N, N]$ içindeki $K$ asal için $a_n = 1$, aksi hâlde $a_n = 0$ ve $Q = \sqrt N$ alın. $q \le Q$ modülündeki her esas karakter $K^2$ terimini verir, dolayısıyla hepsi birlikte en az $QK^2$ verir. @eq:anls-multiplicative eşitsizliğinin sağ tarafı $2NK$'dir. $K$ yaklaşık $\frac N{\log N}$ olduğundan bu, büyük $N$ için daha küçüktür. Tek bir $q$ modülü ve onun bütün karakterleri için başka bir eşitsizlik vardır (@exr:anls-one-modulus).

::: check chk:anls-characters
1. $Q = 4$ için @eq:anls-multiplicative eşitsizliğinin sol tarafını yazın.
2. $q > 1$ modülündeki bir esas karakter için ispat nerede bozulur?
:::
