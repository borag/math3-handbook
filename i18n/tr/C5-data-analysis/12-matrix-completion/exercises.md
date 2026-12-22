---
title: "Alıştırmalar"
source: content/C5-data-analysis/12-matrix-completion/exercises.md
source_hash: "d0a6cd54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mcp-two-by-two {level=1}
Her $A \in \mathbb{R}^{2 \times 2}$ için $\lVert A \rVert_*^2 = \lVert A \rVert_F^2 + 2 |\det A|$ olduğunu gösterin. Satırları $(1, 2)$ ve $(3, 4)$ olan matrisin nükleer normunu bulun.
:::

::: exercise exr:mcp-threshold {level=1}
$A = \operatorname{diag}(5, 2, 0.5)$ olsun. $\mathcal{D}_1(A)$ ve $H_1(A)$'yı, ranklarıyla ve nükleer normlarıyla birlikte bulun. @eq:mcp-prox ifadesinin $\lambda = 1$ ile ikisindeki değerini hesaplayın ve $\mathcal{D}_1(A)$'nın daha küçük değeri verdiğini kontrol edin.
:::

::: exercise exr:mcp-degrees {level=1}
$n \times p$ boyutlu ve $r$ ranklı her matrisin, $A$ $n \times r$ boyutlu, $B$ $p \times r$ boyutlu ve ikisinin de rankı $r$ olmak üzere $A B^{\mathsf T}$ olduğunu gösterin. Böyle iki çift için $A B^{\mathsf T} = A' B'^{\mathsf T}$ eşitliğinin, ancak ve ancak $r \times r$ boyutlu tersinir bir $R$ matrisi için $A' = A R$ ve $B' = B R^{-\mathsf T}$ ise geçerli olduğunu gösterin. Buradan bu matrislerin $r (n + p - r)$ serbest sayısı olduğu sonucuna varın ve $n = p = 200$ ve $r = 5$ için sayıyı bulun.
:::

::: exercise exr:mcp-unrecoverable {level=2}
@prop:mcp-unrecoverable önermesini ispatlayın.
:::

::: exercise exr:mcp-als-ridge {level=2}
@prop:mcp-als-ridge önermesini ispatlayın.
:::

::: exercise exr:mcp-trace-subgradient {level=2}
$X = U \Sigma V^{\mathsf T}$ bir indirgenmiş tekil değer ayrışımı olsun. @eq:cond-trace-inequality iz eşitsizliğiyle, @thm:mcp-subdifferential teoremini kullanmadan, $U V^{\mathsf T}$'nin nükleer normun $X$'teki bir alt gradyanı olduğunu gösterin.
:::

::: exercise exr:mcp-psd-trace {level=2}
Pozitif yarı tanımlı bir matrisin nükleer normunun izi olduğunu ve özdeğerleri $\lambda_i$ olan simetrik bir matrisin nükleer normunun $\sum_i |\lambda_i|$ olduğunu gösterin. Her kare $A$ için $|\operatorname{tr} A| \le \lVert A \rVert_*$ olduğunu gösterin. Simetrik bir $A$ için eşitlik ne zaman geçerlidir?
:::

::: exercise exr:mcp-norm-chain {level=2}
$A$'nın rankı $r \ge 1$ olsun. $\lVert A \rVert_2 \le \lVert A \rVert_F \le \lVert A \rVert_* \le \sqrt r \, \lVert A \rVert_F \le r \lVert A \rVert_2$ olduğunu gösterin. Üçüncü eşitsizlikte eşitliği hangi matrisler verir?
:::

::: exercise exr:mcp-diagonal-subdifferential {level=3}
@thm:mcp-subdifferential teoreminin ikinci bir ispatını verin. (a) $\lVert \cdot \rVert$, $\mathbb{R}^d$ üzerinde, dual normu @def:cond-dual-norm tanımındaki $\lVert \cdot \rVert_D$ olan bir norm olsun. $\partial \lVert x \rVert = \{ g : \lVert g \rVert_D \le 1 , \ \langle g, x \rangle = \lVert x \rVert \}$ olduğunu gösterin ve 1-normun alt diferansiyelini bulun. (b) $\Sigma \in \mathbb{R}^{m \times n}$, $i \le r$ için $\Sigma_{ii} = \sigma_i > 0$ ve öteki bütün elemanları 0 olan köşegen bir matris olsun. $\lVert \cdot \rVert_*$'ın $\Sigma$'daki alt gradyanlarının, köşegeninde $I_r$ ve $W$ blokları, başka yerlerinde sıfır blokları bulunan ve $\lVert W \rVert_2 \le 1$ olan matrisler olduğunu gösterin. (c) Teoremi, tam bir $A = \tilde U \Sigma \tilde V^{\mathsf T}$ tekil değer ayrışımından çıkarın.
:::

::: exercise exr:mcp-balanced {level=3}
$Z \in \mathbb{R}^{m \times n}$ ve $k \ge \operatorname{rank} Z$ olsun. $\lVert Z \rVert_*$'ın, $k$ sütunlu $Z = U V^{\mathsf T}$ çarpanlara ayırmaları üzerinde $\lVert U \rVert_F \lVert V \rVert_F$'nin en küçük değeri olduğunu ispatlayın. Ardından @eq:mcp-variational içindeki her minimum noktasının dengeli olduğunu, yani $U^{\mathsf T} U = V^{\mathsf T} V$ olduğunu ispatlayın. Küçük $t$ için $U (I + t E)$ ve $V (I + t E)^{-\mathsf T}$ çarpanlarını göz önüne alın.
:::

::: exercise exr:mcp-svt-trace {level=3}
@thm:mcp-svt teoreminin, @thm:mcp-subdifferential teoremini kullanmayan ikinci bir ispatını verin. @eq:cond-trace-inequality ile, @eq:mcp-prox ifadesinin en az $\sum_i \big( \frac12 (\sigma_i(A) - \sigma_i(Z))^2 + \lambda \sigma_i(Z) \big)$ olduğunu gösterin, bunu $\sigma_i(Z) \ge 0$ sayıları üzerinde minimize edin ve $\mathcal{D}_\lambda(A)$'nın sınıra ulaştığını kontrol edin. Minimum noktası neden tektir?
:::

::: exercise exr:mcp-soft-impute-rate {level=3}
$Z^*$, @eq:mcp-objective amaç fonksiyonunu minimize etsin. @thm:mcp-soft-impute teoremini genişletin: soft-impute'un yinelemelerinin $K \ge 1$ için $f(Z_K) - f^* \le \lVert Z_0 - Z^* \rVert_F^2 / (2K)$ eşitsizliğini sağladığını gösterin. Teoremin ispatındaki $Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$ eşitsizliğini $Z = Z^*$'da kullanın.
:::

::: exercise exr:mcp-certificate {level=4 source=candes2009}
$M$'nin rankı $r$ ve indirgenmiş tekil değer ayrışımı $U \Sigma V^{\mathsf T}$ olsun. $T$, $U A^{\mathsf T} + B V^{\mathsf T}$ matrislerinin kümesi, $P_{T^\perp}(H) = (I - U U^{\mathsf T}) H (I - V V^{\mathsf T})$ ve $P_T = I - P_{T^\perp}$ olsun. (a) $P_\Omega(H) = 0$ olan tek $H \in T$'nin $H = 0$ olduğunu ve (b) $P_\Omega(\Lambda) = \Lambda$ olan bir $\Lambda$ için $P_T(\Lambda) = U V^{\mathsf T}$ ve $\lVert P_{T^\perp}(\Lambda) \rVert_2 < 1$ olduğunu varsayalım. $M$'nin @eq:mcp-nuclear-min probleminin tek çözümü olduğunu ispatlayın.
:::

::: exercise exr:mcp-tangent-bound {level=4 source=recht2011}
$M \in \mathbb{R}^{n_1 \times n_2}$ ve $T$, @exr:mcp-certificate alıştırmasındaki gibi olsun; $\mathcal{U}$ sütun uzayının ve $\mathcal{V}$ satır uzayının eşevreliliği en çok $\mu_0$ olsun. $\alpha = \lVert P_{\mathcal U} e_a \rVert^2$ ve $\beta = \lVert P_{\mathcal V} e_b \rVert^2$ ile $\lVert P_T(e_a e_b^{\mathsf T}) \rVert_F^2 = \alpha + \beta - \alpha \beta$ olduğunu gösterin ve bunun en çok $\mu_0 r (n_1 + n_2) / (n_1 n_2)$ olduğu sonucuna varın. $q$ olasılıklı Bernoulli modelindeki $\Omega$ için $\mathbb{E} \, P_T P_\Omega P_T = q P_T$ olduğunu gösterin. $q^{-1} P_T P_\Omega P_T$'nin $P_T$'ye yakın olduğunun bir ispatı için birinci sınırın neden önemli olduğunu açıklayın.
:::

::: exercise exr:mcp-fractions {level=2 compute=true}
Rakamları, @sec:mcp-opening kısmının 12 tohumlu maskeleriyle, elemanlarının $\%30$, $\%50$ ve $\%70$'inden tamamlayın. @alg:mcp-soft-impute algoritmasının yolu boyunca soft-impute'u ve 1 tohumlu başlangıçtan $k = 16$ ve $\lambda = \lambda_3$ ile ALS'yi kullanın. İki yöntem ve sütun ortalamaları için gizli elemanlardaki @eq:mcp-test-error bağıl hatasını yazdırın.
:::

::: exercise exr:mcp-phase {level=2 compute=true}
@fig:mcp-phase içindeki deneyi `complete` paketiyle, 1'den 6'ya kadar ranklar ve 0.1'den 0.9'a kadar oranlar için, @sec:mcp-problem kısmındaki tohumlarla yineleyin. Bütün matrisin bağıl hatası $10^{-3}$'ün altında olduğunda bir denemeyi geri kazanma sayın. Sonra $60 \times 60$ matrislerle yineleyin ve sınırları karşılaştırın.
:::

::: exercise exr:mcp-rpca-border {level=2 compute=true}
`RPCA` fonksiyonunu @fig:mcp-rpca içindeki matrisler üzerinde, 1'den 5'e kadar ranklar ve 0.05'ten 0.3'e kadar yanlış eleman olasılıkları için çalıştırın. Tur sayısını, $L$'nin bağıl hatasını ve $S$'nin desteğinin $S_0$'ınki olup olmadığını kaydedin.
:::

::: exercise exr:mcp-lean-rank {level=2 lean=true}
Mathlib ile Lean'de, gerçek bir $X$ matrisi için $\operatorname{rank}(X^{\mathsf T} X) = \operatorname{rank} X$ olduğunu ispatlayın. @alg:mcp-svt içindeki $A^{\mathsf T} A$'nın özdeğerlerinin, sıfır olmayan tekil değerleri saymasının nedeni budur. Mathlib'de bu olgu `Matrix.rank_transpose_mul_self` adıyla vardır.

```lean
import Mathlib

open Matrix

theorem mcp_rank_gram {m n : Type*} [Fintype m] [Fintype n] (X : Matrix m n ℝ) :
    (Xᵀ * X).rank = X.rank := by
  sorry
```
:::

::: lean exr:mcp-lean-rank
:::
