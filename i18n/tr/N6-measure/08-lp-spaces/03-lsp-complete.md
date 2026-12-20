---
title: Tamlık
source: content/N6-measure/08-lp-spaces/03-lsp-complete.md
source_hash: "904bbe8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, $[0, 1]$ üzerindeki sürekli fonksiyonların $\int |f - g|$ uzaklığı için tam olmadığını gösterdi (@prop:cmpl-l1-incomplete). Bu fonksiyonların Cauchy dizilerinin sürekli olmayan limitlere ihtiyacı vardır ve Lebesgue integrali bu limitleri sağlar. İspatın fikri, hızlı yakınsayan bir alt diziye geçmek ve onun bütün terimlerini tek bir fonksiyonla sınırlamaktır.

## Hızlı bir Cauchy dizisi

$h_1, h_2, \dots$, $L^1$ içinde $\lVert h_{k+1} - h_k \rVert_1 \le 2^{-k}$ koşulunu sağlayan fonksiyonlar olsun. O zaman $h_k = h_1 + \sum_{j < k} (h_{j+1} - h_j)$ olur ve her $|h_k|$ şu zarfın altında kalır:
$$ G = |h_1| + \sum_{j=1}^{\infty} |h_{j+1} - h_j| . $$ {#eq:lsp-envelope}
@prop:mct-series gereğince $\int G \le \int |h_1| + \sum_j 2^{-j} < \infty$ olur. Bu yüzden $G$ hemen her yerde sonludur ve sonlu olduğu yerde seri mutlak yakınsar. @fig:lsp-fast-cauchy içindeki resim böyle bir diziyi gösterir.

::: figure fig:lsp-fast-cauchy {fig=n6-lsp-fast-cauchy width=0.95}
Solda: $h_1, \dots, h_4$ basamak fonksiyonları. Burada $h_{k+1} - h_k = \pm \mathbf{1}_{I_k}$ ve $|I_k| = 2^{-k-1}$ olup işaretler dönüşümlüdür. Her adım, $h_k$ fonksiyonunu daha kısa bir aralıkta $1$ kadar değiştirir. Sağda: $G_4 = |h_1| + \sum_{j < 4} |h_{j+1} - h_j|$ zarfı (kesikli çizgi), $|h_4|$ fonksiyonunun üstünde kalır.
:::

## Riesz-Fischer teoremi

::: theorem thm:lsp-riesz-fischer (Riesz-Fischer teoremi)
$1 \le p \le \infty$ olsun. O zaman $L^p(\mu)$ tamdır, yani bir Banach uzayıdır (@def:nsp-banach-space). $\lVert f_n - f \rVert_p \to 0$ ise $(f_n)$ dizisinin bir alt dizisi hemen her yerde $f$ fonksiyonuna yakınsar.
:::

::: proof
$p < \infty$ olsun ve $(f_n)$, $L^p$ içinde bir Cauchy dizisi olsun. $m, n \ge n_k$ için $\lVert f_m - f_n \rVert_p \le 2^{-k}$ olacak biçimde $n_1 < n_2 < \cdots$ seçin ve $h_k = f_{n_k}$ alın. $G$, @eq:lsp-envelope içindeki gibi olsun ve $G_K = |h_1| + \sum_{j < K} |h_{j+1} - h_j|$, @fig:lsp-fast-cauchy içindeki gibi onun kısmi toplamları olsun. Minkowski eşitsizliğiyle $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + 1$ olur. $G_K^p \uparrow G^p$ olduğundan monoton yakınsaklık teoremi $\lVert G \rVert_p \le \lVert h_1 \rVert_p + 1 < \infty$ sonucunu verir. Bu yüzden hemen her yerde $G < \infty$ olur.

$G$'nin sonlu olduğu yerde $h_1 + \sum_j (h_{j+1} - h_j)$ serisi mutlak yakınsar, bu yüzden $h_k(x)$ dizisinin bir $f(x)$ limiti vardır. $G = \infty$ olan sıfır ölçülü kümede $f = 0$ alın. O zaman $f$ ölçülebilirdir (@thm:mfn-limits) ve her $|h_k| \le G$ olduğundan $|f| \le G$ olur. Böylece $f \in L^p$ ve $|h_k - f|^p \le (2G)^p$ olur, bu da integrallenebilirdir. Baskın yakınsaklık teoremiyle $\lVert h_k - f \rVert_p \to 0$ bulunur. Son olarak, $n \ge n_k$ için şu eşitsizlik geçerlidir:
$$ \lVert f_n - f \rVert_p \le \lVert f_n - h_k \rVert_p + \lVert h_k - f \rVert_p \le 2^{-k} + \lVert h_k - f \rVert_p , $$
bu yüzden $L^p$ içinde $f_n \to f$ olur. Başta $L^p$ içinde $f_n \to f$ biliniyorsa $(f_n)$ bir Cauchy dizisidir ve yukarıdaki $(h_k)$ alt dizisi hemen her yerde bir limite yakınsar. Bu limit $L^p$ içinde, yani hemen her yerde, $f$'ye eşittir.

$p = \infty$ olsun. $\{|f_n| > \lVert f_n \rVert_\infty\}$ ve $\{|f_m - f_n| > \lVert f_m - f_n \rVert_\infty\}$ kümeleri sıfır ölçülüdür, bunların birleşimi olan $N$ kümesi de öyledir. $N$ dışında dizi düzgün bir Cauchy dizisidir, bu yüzden sınırlı bir $f$ fonksiyonuna düzgün yakınsar. $N$ üzerinde $f = 0$ alın. O zaman $f$ ölçülebilirdir (@thm:mfn-limits) ve $\lVert f_n - f \rVert_\infty \le \sup_{x \notin N} |f_n(x) - f(x)| \to 0$ olur. Başta $L^\infty$ içinde $f_n \to f$ biliniyorsa her $n$ için hemen her yerde $|f_n - f| \le \lVert f_n - f \rVert_\infty$ olur, bu yüzden bütün dizi hemen her yerde $f$'ye yakınsar.
:::

Alt dizi gereklidir. @sec:lsp-modes kısmı, $\lVert f_n \rVert_p \to 0$ olan ama hiçbir noktada yakınsamayan bir dizi verir. $\mathbb{N}$ üzerindeki sayma ölçüsü için teorem, her $\ell^p$ uzayının tam olduğunu söyler. N3 bunu $\ell^2$ için ispatlamıştı (@prop:cmpl-l2-complete).

@sec:lsp-dense kısmında, basamak fonksiyonlarının yoğunluğuyla birlikte bu teoremi kullanarak N3'ün @thm:leb-l1-complete sonucunu ispatlarız.

::: check chk:lsp-complete
1. $[0, 1]$ üzerinde $h_k = \sum_{j < k} 2^{-j} \mathbf{1}_{[0, 2^{-j}]}$ olsun ve $h_1 = 0$ alın. $\lVert h_{k+1} - h_k \rVert_1$ değerini ve $G$ zarfını bulun.
2. İspatta $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + 1$ eşitsizliği neden geçerlidir?
3. Sınırlı fonksiyonların düzgün bir Cauchy dizisi, $L^\infty$ içinde bir Cauchy dizisi midir?
:::
