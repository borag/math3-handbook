---
title: "Bağlantı: momentler ve yakınsaklık türleri"
source: content/N6-measure/08-lp-spaces/09-lsp-link-p1.md
source_hash: "8a3b6fe5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir olasılık uzayı, toplam kütlesi $1$ olan bir ölçü uzayıdır. Bu yüzden bu bölümün her sonucu aynı zamanda rastgele değişkenler hakkında bir sonuçtur. Bu kısım onları P1'in diliyle okur.

## $L^p$ içindeki rastgele değişkenler {#sec:lsp-probability link=P1}

$\mathbb{E}[|X|^p] < \infty$ olduğunda $X$ rastgele değişkeni $L^p(\mathbb{P})$ içindedir ve bu durumda $\lVert X \rVert_p = (\mathbb{E}[|X|^p])^{1/p}$ olur. $\mathbb{P}(\Omega) = 1$ olduğundan, @prop:lsp-inclusions içindeki 1. madde $1 \le p \le r$ için $\lVert X \rVert_p \le \lVert X \rVert_r$ verir. Yani $r$ mertebesinden sonlu bir moment, $1 \le p \le r$ olan bütün $p$ mertebelerinden sonlu momentler verir. Bu, @prop:exp-lower-moments ile verilen önermeyi genişletir. $\mu = \mathbb{P}$ için @prop:lsp-jensen, P1'in Jensen eşitsizliğidir (@thm:jensen).

[[variance|Varyans]], $L^2$ içinde bir uzaklığın karesidir: $\operatorname{Var}(X) = \lVert X - \mathbb{E}[X] \rVert_2^2$. Sabitler $L^2(\mathbb{P})$ içinde kapalı bir alt uzay oluşturur ve $\langle X - c, 1 \rangle = \mathbb{E}[X] - c$ olur. Bu yüzden @thm:lsp-projection gereğince $X$'e en yakın sabit $\mathbb{E}[X]$'tir. P1, en iyi kestirici $\mathbb{E}[Y \mid X]$'i buldu (@thm:best-predictor) ve onu bir izdüşüm olarak çizdi (@rem:ce-link-a1). $L^2(\mathbb{P})$ içinde, $X$'in fonksiyonlarının kapalı bir alt uzay oluşturduğunu bildiğimizde bu resim her $X$ için bir ispata dönüşür.

P1'in yakınsaklık türleri, @sec:lsp-modes kısmındaki türlerdir. Hemen hemen kesin yakınsama (@def:almost-sure-convergence), $\mathbb{P}$ için hemen her yerde yakınsamadır. Olasılıkta yakınsama (@def:convergence-in-probability), $\mathbb{P}$ için ölçüde yakınsamadır. @prop:lsp-modes içindeki 2. madde, @prop:as-implies-probability ile aynıdır ve @fig:lsp-typewriter içindeki dizi, @ex:lln-typewriter içindeki daktilo dizisidir. @prop:lsp-riesz-subsequence gereğince, olasılıkta yakınsayan bir dizinin hemen hemen kesin yakınsayan bir alt dizisi vardır.

Büyük sayılar zayıf yasası $L^2$ içinde bir önermedir. $X_1, X_2, \dots$ ortalaması $a$ ve varyansı $\sigma^2$ olan bağımsız ve aynı dağılımlı değişkenler olsun ve $\overline{X}_n$ onların ortalaması olsun. @thm:variance-of-sum gereğince $\lVert \overline{X}_n - a \rVert_2 = \sigma / \sqrt{n} \to 0$ olur. Yani $L^2$ içinde $\overline{X}_n \to a$ olur ve @prop:lsp-modes içindeki 1. madde olasılıkta yakınsamayı verir. Bu, @thm:weak-law ile verilen teoremdir. $n = k^2$ alt dizisi için Chebyshev eşitsizliği (@thm:chebyshev-inequality) $\sum_k \mathbb{P}(|\overline{X}_{k^2} - a| > \varepsilon) \le \sum_k \frac{\sigma^2}{k^2 \varepsilon^2} < \infty$ verir. $\varepsilon = \frac1j$ için @prop:mct-borel-cantelli, dışında yeterince büyük bütün $k$ değerleri için $|\overline{X}_{k^2} - a| \le \frac1j$ olan sıfır ölçülü bir $N_j$ kümesi verir. Sıfır ölçülü $N_1 \cup N_2 \cup \cdots$ kümesinin dışında bu her $j$ için geçerlidir, dolayısıyla hemen hemen kesin olarak $\overline{X}_{k^2} \to a$ olur.

::: check chk:lsp-link-p1
1. $X$, $[0, 1]$ üzerinde düzgün dağılmış olsun. $\lVert X \rVert_1$, $\lVert X \rVert_2$ ve $\lVert X \rVert_\infty$ değerlerini bulun ve artan olduklarını kontrol edin.
2. $\mathbb{P}(A_n) = \frac1n$ olmak üzere $X_n = \mathbf{1}_{A_n}$ olsun. $A_n$ olaylarının her seçimi için $X_n \to 0$ yakınsaması hangi yakınsaklık türlerinde geçerlidir?
3. $0$ ve $1$ değerlerini alan hilesiz bir madenî paranın atışları için $\lVert \overline{X}_n - \frac12 \rVert_2$ değerini bulun.
:::
