---
title: "Oktavlardaki frekanslar"
source: content/N13-harmonic-analysis/05-littlewood-paley/01-hlp-opening.md
source_hash: "37c48eb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N$ terimli iki trigonometrik toplamın katsayıları aynı, frekansları farklıdır:
$$ f_N = \sum_{j=1}^N e_{2^j} , \qquad g_N = \sum_{j=1}^N e_j . $$ {#eq:hlp-two-sums}
İkisinin de $L^2(\mathbb{T})$'deki normu $\sqrt N$'dir. $L^4(\mathbb{T})$'de ne kadar büyüktürler?

$k_j$'ler farklı tam sayılar olmak üzere $f = \sum_j e_{k_j}$ olsun. $f^2$ fonksiyonunun $e_m$'deki katsayısı $r(m)$'dir; burada $r(m)$, $k_i + k_j = m$ olan $(i, j)$ çiftlerinin sayısıdır. Demek ki $f^2$ için Parseval formülü şunu verir:
$$ \lVert f \rVert_4^4 = \lVert f^2 \rVert_2^2 = \sum_m r(m)^2 , $$ {#eq:hlp-count}
bu, $k_i + k_j = k_{i'} + k_{j'}$'nün çözümlerinin sayısıdır.

::: example ex:hlp-opening (Sayarak dördüncü kuvvetler)
$f_N$ için $2^i + 2^j$ toplamı $\{i, j\}$ kümesini belirler, çünkü bir sayının yalnızca bir ikili açılımı vardır ve $2^i + 2^i = 2^{i+1}$ tek bir kuvvettir. Demek ki $i \ne j$ olan $\frac12 N(N - 1)$ toplam için $r(m) = 2$, $i = j$ olan $N$ toplam için $r(m) = 1$'dir. Buna göre
$$ \frac{\lVert f_N \rVert_4^4}{\lVert f_N \rVert_2^4} = \frac{4 \cdot \frac12 N(N - 1) + N}{N^2} = 2 - \frac1N . $$ {#eq:hlp-ratio}
$g_N$ için $m = 2, \dots, 2N$ olmak üzere $r(m)$ sayıları $1, 2, \dots, N, \dots, 2, 1$'dir. Karelerinin toplamı $\frac{2N^3 + N}{3}$'tür ve oran $\frac13 \big( 2N + \frac1N \big)$'dir. $N = 16$ için iki oran $1.9375$ ve $10.6875$'tir.
:::

İki toplamın da $x = 0$'daki değeri $N$'dir. $g_N$'nin terimleri yalnızca $0$'ın yakınında aynı yönü gösterir, ama $|f_N|$'nin ortalama büyüklüğü her kısa aralıkta $\sqrt N$'ye yakındır (@fig:hlp-opening).

@eq:hlp-ratio içindeki $2$ sınırı $N$'ye bağlı değildir. Rastgele işaretlerin bir toplamı için benzer bir sayı buluruz. Hilesiz bir parayı $N$ kez atın ve $\varepsilon_j = 1$ ya da $-1$ olsun. $\big( \sum \varepsilon_j \big)^4$'ün ortalaması, $\varepsilon_i \varepsilon_j \varepsilon_k \varepsilon_l$'lerin ortalamalarının toplamıdır. İndisler çiftler hâlinde eşleşmedikçe bu ortalama $0$'dır, dolayısıyla en çok $3N^2$ terim kalır. Üstel fonksiyonlar için neden aynıdır: frekanslar birbirini götürmedikçe bir çarpımın integrali $0$'dır ve $2$'nin kuvvetleri birbirini yalnızca çiftler hâlinde götürür.

Demek ki frekansları farklı oktavlarda olan üstel fonksiyonlar, hemen hemen bağımsızmış gibi davranır.

::: check chk:hlp-opening
1. $f = e_1 + e_2 + e_4$ için $r(m)$'yi bulun ve $\lVert f \rVert_4^4$'ü ondan hesaplayın.
2. Sayma $1, 2, 3$ frekansları için neden bozulur?
3. $\lVert f_N \rVert_\infty = N$ olduğunu gösterin. $\lVert f_N \rVert_\infty$'un $\lVert f_N \rVert_2$ ile bir sınırı var mıdır?
:::
