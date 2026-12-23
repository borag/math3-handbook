---
title: "Tekil değerleri eşiklemek"
source: content/C5-data-analysis/12-matrix-completion/03-mcp-svt.md
source_hash: "7eeda694"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@def:prox-soft-thresholding tanımındaki $S_\lambda$ yumuşak eşiklemesi, 1-normun $\lambda$ katının proksimal operatörüdür. Nükleer norm tekil değerlerin 1-normudur ve proksimal operatörü onları yumuşak eşikler. $\mathbb{R}^{m \times n}$'yi $\mathbb{R}^{mn}$ ile özdeşleştiririz; böylece Frobenius normu Öklid normu olur ve @def:prox-operator tanımındaki proksimal operatör matrislere uygulanır.

## Operatör

::: definition def:mcp-svt (Tekil değer eşikleme)
$A = U \operatorname{diag}(\sigma_1, \dots, \sigma_\nu) V^{\mathsf T}$ bir tekil değer ayrışımı ve $\lambda \ge 0$ olsun. $A$'nın $\lambda$'daki **tekil değer eşikleme**si (singular value thresholding) ya da **SVT**'si şudur:
$$ \mathcal{D}_\lambda(A) = U \operatorname{diag}\big( S_\lambda(\sigma_1), \dots, S_\lambda(\sigma_\nu) \big) V^{\mathsf T} , \qquad S_\lambda(\sigma) = \max(\sigma - \lambda, 0) . $$
:::

::: lean def:mcp-svt
:::

$\sigma_i = \sigma_{i+1}$ ise tekil değer ayrışımı tek değildir, ama iki değer de aynı miktarda hareket eder, dolayısıyla $\mathcal{D}_\lambda(A)$ seçime bağlı değildir. Rankı, $\lambda$'nın üstündeki $\sigma_i$'lerin sayısıdır ve $\lambda \ge \lVert A \rVert_2$ olduğunda $\mathcal{D}_\lambda(A) = 0$'dır.

::: theorem thm:mcp-svt (Nükleer normun proksimal operatörü) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no singular value thresholding and no nuclear norm"}
$A \in \mathbb{R}^{m \times n}$ ve $\lambda > 0$ olsun. O zaman $\mathcal{D}_\lambda(A)$,
$$ \tfrac12 \lVert A - Z \rVert_F^2 + \lambda \lVert Z \rVert_* $$ {#eq:mcp-prox}
ifadesinin $Z \in \mathbb{R}^{m \times n}$ üzerindeki tek minimum noktasıdır. Demek ki $\mathcal{D}_\lambda = \operatorname{prox}_{\lambda \lVert \cdot \rVert_*}$'dır.
:::

::: proof
Nükleer norm bir normdur, dolayısıyla dışbükey ve süreklidir; @prop:prox-well-defined tek bir minimum noktası verir. @prop:prox-characterization gereğince $Z$, ancak ve ancak $(A - Z) / \lambda \in \partial \lVert Z \rVert_*$ ise minimum noktasıdır. $A$'nın tekil değer ayrışımını, $\sigma_i > \lambda$ olan ve $U_0 \Sigma_0 V_0^{\mathsf T}$ içinde toplanan terimlere ve öteki $U_1 \Sigma_1 V_1^{\mathsf T}$ terimlerine ayırın. O zaman $Z = \mathcal{D}_\lambda(A) = U_0 (\Sigma_0 - \lambda I) V_0^{\mathsf T}$, $Z$'nin bir indirgenmiş tekil değer ayrışımıdır ve şu geçerlidir:
$$ A - Z = \lambda U_0 V_0^{\mathsf T} + U_1 \Sigma_1 V_1^{\mathsf T} = \lambda \big( U_0 V_0^{\mathsf T} + W \big) , \qquad W = \lambda^{-1} U_1 \Sigma_1 V_1^{\mathsf T} . $$
$U_0$'ın sütunları $U_1$'inkilere, $V_0$'ınkiler $V_1$'inkilere ortogonaldir, dolayısıyla $U_0^{\mathsf T} W = 0$ ve $W V_0 = 0$'dır. $W$'nin tekil değerleri ikinci grubun $\sigma_i / \lambda \le 1$ sayılarıdır, dolayısıyla $\lVert W \rVert_2 \le 1$ olur. @thm:mcp-subdifferential gereğince $(A - Z) / \lambda \in \partial \lVert Z \rVert_*$'dır.
:::

::: algorithm alg:mcp-svt (Tekil değer eşikleme)
Girdi: $n \le m$ olan bir $A \in \mathbb{R}^{m \times n}$ matrisi ve $\lambda \ge 0$.
1. $A^{\mathsf T} A$'nın $\sigma_i^2$ özdeğerlerini ve ortonormal $v_i$ özvektörlerini hesaplayın
2. $w_i \leftarrow \max(\sigma_i - \lambda, 0) / \sigma_i$; $\sigma_i = 0$ olduğunda $w_i \leftarrow 0$
3. $Z = A \big( \sum_i w_i v_i v_i^{\mathsf T} \big)$'yi, onun $\#\{ i : \sigma_i > \lambda \}$ rankını ve $\lVert Z \rVert_* = \sum_i \max(\sigma_i - \lambda, 0)$'ı döndürün
:::

$A v_i = \sigma_i u_i$ olduğundan 3. adım $\sum_i (\sigma_i - \lambda)_+ u_i v_i^{\mathsf T}$'yi verir. `complete` paketinin `SVT` fonksiyonu algoritmayı Bölüm 10'un simetrik özdeğer çözücüsüyle izler. Rakamlar için $n = 64$'tür, dolayısıyla $m = 1797$ olsa bile özdeğer problemi küçüktür. Tekil değerlerin kareleri, küçük $\sigma_i$'leri yuvarlamada kaybeder, ama onlar zaten sıfır yapılır.

## Sert eşikleme

$H_\tau(A)$ sert eşiklemesi, tekil değer ayrışımının $\sigma_i > \tau$ olan terimlerini tutar, ötekileri atar. Nükleer normun yerinde rankın bulunduğu bir problemi çözer:
$$ H_\tau(A) \in \operatorname*{arg\,min}_Z \ \tfrac12 \lVert A - Z \rVert_F^2 + \tfrac{\tau^2}{2} \operatorname{rank} Z . $$
Rankı $k$ olan $Z$'ler üzerinde en iyisi, @thm:eym-mirsky-approximation gereğince, değeri $\frac12 \sum_{j > k} \sigma_j^2 + \frac12 \tau^2 k$ olan $A_k$'dir. $k$'den $k + 1$'e geçmek değeri $\frac12 (\tau^2 - \sigma_{k+1}^2)$ kadar değiştirir; bu, ancak ve ancak $\sigma_{k+1} > \tau$ ise negatiftir. Demek ki en iyi $k$, $\tau$'nun üstündeki $\sigma_i$'lerin sayısıdır. Sert eşikleme büyük tekil değerleri olduğu gibi tutar, ama bir $\sigma_i$ $\tau$'yu geçtiğinde sıçrar. Yumuşak eşikleme $A$ ile sürekli olarak değişir ve tutulan her değeri $\lambda$ kadar küçültür.

@fig:mcp-svt içindeki resim ikisini de @sec:mcp-opening kısmındaki rakamlar üzerinde $f = \frac12$'de gösterir. Matris, gizli elemanlarında sıfır bulunan merkezlenmiş rakamlardır ve $\lambda = 105.90$, @sec:mcp-soft-impute kısmındaki yolun üçüncü cezasıdır. $\sigma_1 = 308.75$'ten aşağı doğru sıralanan 64 tekil değerin 33'ü $\lambda$'yı aşar.

::: figure fig:mcp-svt {fig=c5-mcp-svt width=0.9}
Merkezlenmiş rakamların $f = \frac12$'de gizli elemanları sıfır yapılmış hâlinin tekil değerleri (içi boş), sert eşiklenmiş değerleri ve $\lambda = 105.90$'da (kesikli çizgi) yumuşak eşiklenmiş değerleri.
:::

::: check chk:mcp-svt
1. $A = \operatorname{diag}(3, \frac12)$ için $\mathcal{D}_1(A)$ ve $H_1(A)$'yı bulun.
2. Hangi $\lambda$'lar için $\mathcal{D}_\lambda(A) = 0$'dır?
3. @thm:mcp-svt neden @thm:mcp-subdifferential teoreminin yalnızca birinci kümesini değil, ikinci kümesini de gerektirir?
:::
