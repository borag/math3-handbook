---
title: Alıştırmalar
source: content/A6-modules/14-morita-equivalence/exercises.md
source_hash: "2fb8eb3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mrt-simple-modules {level=1}
@thm:mrt-matrix teoremini kullanarak $M_3(\mathbb{Q})$ halkasının izomorfizma farkıyla tek bir basit sol modülü olduğunu gösterin. Sonra $M_3(\mathbb{Q})$ halkasının sol modül olarak basit olan bütün sol ideallerini bulun.
:::

::: exercise exr:mrt-center-matrix {level=1}
$M_n(\mathbb{Z})$ halkasının merkezini matris birimleriyle doğrudan hesaplayarak bulun ve cevabı @thm:mrt-center ile karşılaştırın.
:::

::: exercise exr:mrt-z2-columns {level=1}
$M_2(\mathbb{Z})$ üzerindeki $\mathbb{Z}^2$ sütun modülünün, endomorfizma halkası $\mathbb{Z}$ olan bir proüreteç olduğunu ve serbest olmadığını gösterin.
:::

::: exercise exr:mrt-count-f3 {level=1}
$N$, $\mathbb{F}_3$ üzerindeki $2 \times 3$ matrislerin kümesi olsun. $N$, $X \mapsto AX$ ile $M_2(\mathbb{F}_3)$ üzerinde bir sol modüldür. $N$'nin kaç alt modülü vardır?
:::

::: exercise exr:mrt-two-units {level=2}
$R$ bir halka olsun ve $S = M_3(R)$ içinde $e = E_{11} + E_{22}$ alın. $e$'nin tam olduğunu ve $eSe \cong M_2(R)$ olduğunu, dolayısıyla $M_3(R) \sim M_2(R)$ olduğunu gösterin. $R^3$ sütun modülü hangi $M_2(R)$-modülünü verir?
:::

::: exercise exr:mrt-basic-product {level=2}
Bir $k$ cismi için $M_2(k) \times M_3(k)$ halkasının temel halkasını, @thm:mrt-basic içindeki gibi bir $e$ idempotentiyle birlikte bulun.
:::

::: exercise exr:mrt-k-kk {level=2}
Merkezi kullanmadan, bir $k$ cismi ile $k \times k$ halkasının Morita denk olmadığını gösterin. İzomorfizma farkıyla basit modülleri sayın.
:::

::: exercise exr:mrt-z6 {level=2}
$R = \mathbb{Z}/6$ olsun. $\mathbb{Z}/2$ modülünün sonlu üreteçli bir projektif $R$-modülü olduğunu ve üreteç olmadığını gösterin. $R$'nin izomorfizma farkıyla bütün proüreteçlerini ve $P = \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ için $\operatorname{End}_R(P)^{\mathrm{op}}$ halkasını bulun.
:::

::: exercise exr:mrt-t3 {level=2}
$\Lambda = T_3(k)$, bir $k$ cismi üzerindeki üst üçgen $3 \times 3$ matrislerin halkası olsun. $e = E_{11}$, $E_{22}$, $E_{33}$ ve $E_{11} + E_{33}$ için $\Lambda e\Lambda$ ideallerini hesaplayın. $E_{ii}$ elemanlarının hangi toplamları tamdır? $\Lambda$ temel midir?
:::

::: exercise exr:mrt-converse {level=3}
$F \colon R\text{-Mod} \to S\text{-Mod}$, tersi $G$ olan bir denklik olsun ve $P = G(S)$ alın. $P$'nin bir proüreteç olduğunu, $\operatorname{End}_R(P)^{\mathrm{op}} \cong S$ olduğunu ve $F \cong \operatorname{Hom}_R(P, -)$ olduğunu gösterin.
:::

::: exercise exr:mrt-artinian {level=3}
“Sol Artin” ve “sol Noether” olmanın halkaların Morita değişmez özellikleri olduğunu gösterin.
:::

::: exercise exr:mrt-local {level=3}
$R$ bir yerel halka olsun. $R$'ye Morita denk olan halkaların, izomorfizma farkıyla, $n \geq 1$ için $M_n(R)$ halkaları olduğunu gösterin.
:::

::: exercise exr:mrt-trace {level=3}
Bir sol $R$-modülü $P$'nin iz ideali $\tau(P)$, bütün $P \to R$ dönüşümlerinin görüntülerinin toplamıdır.

1. $\tau(P)$'nin iki yanlı bir ideal olduğunu ve $P$'nin ancak ve ancak $\tau(P) = R$ ise bir üreteç olduğunu gösterin.
2. $P$ projektif olduğunda $\tau(P)P = P$ olduğunu gösterin.
3. $\mathbb{Z}/6$ üzerinde $\tau(\mathbb{Z}/2)$ idealini bulun.
:::

::: exercise exr:mrt-basic-unique {level=3}
$R$ sol Artin olsun. @thm:mrt-basic içindeki $eRe$ halkasının, $e_i$ ve $i_j$ seçimlerine izomorfizma farkıyla bağlı olmadığını gösterin. Sonra Morita denk sol Artin halkalarının temel halkalarının izomorf olduğunu gösterin.
:::

::: exercise exr:mrt-morita1958 {level=4 source=morita1958}
Morita'nın 1958 tarihli makalesi, bir denkliğin çift modülünün iki yanda da proüreteç olduğunu gösterir. $P$, $R\text{-Mod}$ kategorisinin bir proüreteci olsun ve $S = \operatorname{End}_R(P)^{\mathrm{op}}$ alın.

1. $P$'nin sağ $S$-modülü olarak bir proüreteç olduğunu gösterin.
2. $r \mapsto (p \mapsto rp)$ dönüşümünün bir $R \to \operatorname{End}_S(P_S)$ halka izomorfizması olduğunu gösterin.
:::

::: exercise exr:mrt-bass1968 {level=4 source=bass1968}
Bass'in 1968 tarihli kitabı bir denkliği iki çift modülden oluşan bir ikiliyle anlatır. $P$, $R\text{-Mod}$ kategorisinin bir proüreteci olsun, $S = \operatorname{End}_R(P)^{\mathrm{op}}$ ve $Q = \operatorname{Hom}_R(P, R)$ alın. $Q$, $(sf)(p) = f(p \cdot s)$ ve $(fr)(p) = f(p)r$ ile bir $(S, R)$-çift modülüdür.

1. $p \otimes f \mapsto f(p)$ dönüşümünün, $(R, R)$-çift modülleri arasında bir $P \otimes_S Q \to R$ izomorfizması olduğunu gösterin.
2. $f \otimes p \mapsto (x \mapsto f(x)p)$ dönüşümünün, $(S, S)$-çift modülleri arasında bir $Q \otimes_R P \to S$ izomorfizması olduğunu gösterin.
3. $Q \otimes_R -$ funktörünün $P \otimes_S -$ funktörünün tersi olan bir denklik olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:mrt-compute-basic {level=2 compute=true}
Bir $p$ asalı ve $n_1, \dots, n_r$ boyutları için $R = M_{n_1}(\mathbb{F}_p) \times \dots \times M_{n_r}(\mathbb{F}_p)$ olsun; bunu blok köşegen matrisler olarak düşünün. $e$ her blokta bir tane $1$ içersin. $p = 2$ ve $(2, 2, 3)$ boyutları, $p = 3$ ve $(1, 2, 2)$ boyutları, $p = 5$ ve $(3, 1, 1, 2)$ boyutları için $\dim R$, $\dim ReR$ ve $\dim eRe$ değerlerini, `examples/A6/morita` içindeki `BasicAlgebra` gibi bir programla bulun. $\dim eRe = r$ olmasının nedenini ve en az bir $n_i > 1$ iken programın neden $e = 1$ seçimini reddetmesi gerektiğini açıklayın.
:::

::: exercise exr:mrt-lean {level=1 lean=true}
Mathlib'de `Matrix.single i j c`, $(i, j)$ yerinde $c$ elemanı olan ve başka her yerde $0$ olan matristir. `IsIdempotentElem a` ise $a \cdot a = a$ demektir. $E_{11}$'in $M_2(\mathbb{Q})$ halkasının bir idempotenti olduğunu gösterin.

```lean
example : IsIdempotentElem (Matrix.single (0 : Fin 2) (0 : Fin 2) (1 : ℚ)) := by
  sorry
```
:::
