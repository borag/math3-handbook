---
title: On altı sayı ve bir tablo
source: content/N24-integral-equations/12-numerical-methods/01-nyst-opening.md
source_hash: "9747ae52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu denklemi alın:
$$ u(x) - \frac12 \int_0^1 e^{xy} \, u(y) \, dy = g(x) , \qquad g(x) = e^x - \frac{e^{x+1} - 1}{2 (x + 1)} , \qquad 0 \le x \le 1 . $$ {#eq:nyst-opening}
Sağ taraf, $u(x) = e^x$ çözüm olacak biçimde kurulmuştur, çünkü $\int_0^1 e^{xy} e^y \, dy = \frac{e^{x+1} - 1}{x + 1}$'dir. Böylece bir programın hatasını ölçebiliriz. Program yalnızca çekirdeği ve $g$'yi bilir.

## Dört bilinmeyen

Dört düğümlü Gauss kuralının $[0, 1]$ üzerindeki düğümleri ve ağırlıkları şunlardır:

| $j$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $x_j$ | .0694318 | .3300095 | .6699905 | .9305682 |
| $w_j$ | .1739274 | .3260726 | .3260726 | .1739274 |

Bu kural bir integralin yerine bir toplam koyar: $\int_0^1 f \, dy \approx \sum_j w_j f(x_j)$. Bunu @eq:nyst-opening içine koyar ve denkleme yalnızca $x = x_1, \dots, x_4$ için bakarız. Bu, $z_j \approx u(x_j)$ dört sayısı için dört doğrusal denklem verir:
$$ z_i - \frac12 \sum_{j=1}^4 w_j e^{x_i x_j} z_j = g(x_i) , \qquad i = 1, \dots, 4 . $$ {#eq:nyst-opening-system}
Matrisin on altı elemanı vardır:
$$ \begin{pmatrix} .912616 & -.166815 & -.170800 & -.092768 \\ -.088979 & .818205 & -.203380 & -.118225 \\ -.091105 & -.203380 & .744593 & -.162222 \\ -.092768 & -.221643 & -.304127 & .793263 \end{pmatrix} . $$

::: example ex:nyst-opening (Dört denklemin çözümü)
Yok etme, ikinci satırdaki $z_j$ sayılarını verir.

| $x_j$ | .0694318 | .3300095 | .6699905 | .9305682 |
| --- | --- | --- | --- | --- |
| $z_j$ | 1.0718989 | 1.3909812 | 1.9542187 | 2.5359493 |
| $e^{x_j}$ | 1.0718990 | 1.3909813 | 1.9542188 | 2.5359496 |

En büyük fark $2.7 \cdot 10^{-7}$'dir. Çekirdeğin on altı sayısını ve $g$'nin dört sayısını kullandık.
:::

Düğüm olmayan bir noktada çözüm nedir? Dört noktadan geçen bir eğriye ihtiyacımız yoktur. Denklemin kendisi bir formül verir: dört sayıyı toplama koyar ve $u(x)$'i çözeriz,
$$ u_4(x) = g(x) + \frac12 \sum_{j=1}^4 w_j e^{x x_j} z_j , \qquad 0 \le x \le 1 . $$ {#eq:nyst-opening-between}
Düğümlerde bu, @eq:nyst-opening-system gereğince $z_i$'dir. Düğümlerin arasında da düğümlerdeki kadar doğrudur. $[0, 1]$'in eşit aralıklı 201 noktasındaki en büyük hata $3.4 \cdot 10^{-7}$'dir.

## Tablo

Aynı program her kural için çalışır. Sonraki tabloda 201 noktadaki en büyük hata vardır.

| adım | yamuk kuralı | Simpson kuralı | düğüm | Gauss kuralı |
| --- | --- | --- | --- | --- |
| 2 | $3.6 \cdot 10^{-1}$ | $1.6 \cdot 10^{-2}$ | 1 | $4.7 \cdot 10^{-1}$ |
| 4 | $8.1 \cdot 10^{-2}$ | $1.1 \cdot 10^{-3}$ | 2 | $1.1 \cdot 10^{-2}$ |
| 8 | $2.0 \cdot 10^{-2}$ | $6.9 \cdot 10^{-5}$ | 3 | $8.1 \cdot 10^{-5}$ |
| 16 | $5.0 \cdot 10^{-3}$ | $4.4 \cdot 10^{-6}$ | 4 | $3.4 \cdot 10^{-7}$ |
| 32 | $1.2 \cdot 10^{-3}$ | $2.7 \cdot 10^{-7}$ | 5 | $8.8 \cdot 10^{-10}$ |
| 64 | $3.1 \cdot 10^{-4}$ | $1.7 \cdot 10^{-8}$ | 6 | $1.6 \cdot 10^{-12}$ |

Adım sayısını iki katına çıkarmak yamuk kuralının hatasını dört kat, Simpson kuralınınkini on altı kat küçültür. Bunlar, kuralların tek bir integral için sahip olduğu çarpanlardır. Demek ki çözümün hatası, kuralın hatasını izliyor gibi görünür. Gauss kurallarında bir düğüm daha, iki ya da üç basamak daha verir. @fig:nyst-errors bütün tabloyu gösterir.

Tablo dört soru doğurur.

1. Sonsuz boyutlu bir uzay üzerindeki bir operatörün yerine bir matris koyduk. Buna neden izin vardır? (@sec:nyst-method ve @sec:nyst-convergence)
2. Verilen bir çekirdek ve verilen bir kural için hata ne kadar büyüktür? (@sec:nyst-rates ve @sec:nyst-periodic)
3. Çekirdek ya da çözüm pürüzsüz değilse ne yaparız? (@sec:nyst-logarithm ve @sec:nyst-close)
4. $n$ düğüm için matrisin $n^2$ elemanı vardır ve yok etme yaklaşık $\frac13 n^3$ çarpma gerektirir. $n$, $10^5$ ise ne yaparız? (@sec:nyst-multipole ve @sec:nyst-projection)

::: check chk:nyst-opening
1. Tek düğümlü, $x_1 = \frac12$ ve $w_1 = 1$ olan Gauss kuralı için sistemi yazın ve çözün. $e^{1/2}$ ile karşılaştırın.
2. Çekirdek simetrik olduğu hâlde matris neden simetrik değildir? Hangi köşegen matris onu simetrik yapar?
3. 64 adımlı yamuk kuralının hatası $3.1 \cdot 10^{-4}$'tür. Yaklaşık kaç adım $3.4 \cdot 10^{-7}$ verirdi?
:::
