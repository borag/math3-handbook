---
title: "Bağlantı: Vandermonde toplamının bir q-biçimi"
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/10-hygf-link-q-vandermonde.md
source_hash: "de817e2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Vandermonde toplamının bir q-biçimi {#sec:hygf-link-subspaces link=D2}

$m, n, k \ge 0$ tam sayılarıyla Vandermonde toplamı, iyi bilinen şu özdeşliktir:
$$ \binom{m + n}{k} = \sum_{j=0}^{k} \binom mj \binom{n}{k - j} . $$ {#eq:hygf-binomial-vandermonde}
@cor:hygf-vandermonde sonucundan gelen yol şöyledir. Komşu iki terimin oranı $\frac{(j - m)(j - k)}{(j + 1)(j + n - k + 1)}$'dir. Demek ki $n \ge k$ için toplam $\binom nk F(-m, -k; n - k + 1; 1)$'dir. @eq:hygf-vandermonde gereğince bu, $\binom nk \frac{(n + m - k + 1)_k}{(n - k + 1)_k}$'dir ve o da $\binom{m + n}{k}$'dir. Sayarak yapılan bir ispat daha kısadır. $m + n$ elemanlı bir kümeyi $m$ ve $n$ elemanlı iki parçaya ayırın. $k$ elemanlı bir alt kümenin $j$ elemanı birinci parçada, $k - j$ elemanı ikinci parçadadır.

D2, bir kümenin alt kümeleri yerine, $q$ elemanlı bir cisim üzerindeki bir vektör uzayının alt uzaylarını koyar. Boyutu $n$ olan bir uzayda boyutu $k$ olan alt uzayların sayısı $\binom nk_q$ Gauss binom katsayısıdır. İkililerin sayımında ek bir çarpan vardır, çünkü bir alt uzay iki toplanandaki parçalarının toplamı değildir. Sonuç @thm:qan-q-vandermonde teoremidir:
$$ \binom{m + n}{k}_q = \sum_{j=0}^{k} q^{j (n - k + j)} \binom mj_q \binom{n}{k - j}_q . $$
$m = n = 1$ ve $k = 1$ için, bir düzlemin 0'dan geçen $1 + q$ doğrusu olduğunu söyler. $q \to 1$ iken @eq:hygf-binomial-vandermonde özdeşliğine dönüşür.

Bu türden tam bir teori vardır. Pochhammer sembolü yerine $(1 - x)(1 - xq) \cdots (1 - xq^{n-1})$ çarpımını kullanır. O zaman bir serinin iki teriminin oranı $n$'nin değil, $q^n$'nin rasyonel bir fonksiyonudur. Bu bölümün toplamlarının, Euler integralinin ve Pfaff-Saalschütz teoreminin hepsinin bir $q$-biçimi vardır. Sonraki hiçbir şey bu kısma bağlı değildir.

::: check chk:hygf-link-q-vandermonde
1. $q$-özdeşliğini $m = 2$, $n = 1$, $k = 1$ için kontrol edin.
2. 2 elemanlı cisim üzerindeki boyutu 3 olan bir uzayın 0'dan geçen kaç doğrusu vardır?
:::
