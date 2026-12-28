---
title: Alıştırmalar
source: content/F14-monoidal-categories/06-rigid-categories/exercises.md
source_hash: "3d0551a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rgpv-matrices {level=1}
$V = K^2$, @ex:rgpv-matrices içindeki tabanlarla verilsin. İkinci $(\operatorname{ev} \otimes 1_{V^*}) \circ (1_{V^*} \otimes \operatorname{coev})$ zikzağını bir $2 \times 8$ ve bir $8 \times 2$ matrisin çarpımı olarak yazın ve hesaplayın.
:::

::: exercise exr:rgpv-super-dimension {level=1}
$V$, $\dim V_0 = 2$ ve $\dim V_1 = 3$ olan süper vektör uzayı olsun. $\dim V$ ve $\dim(V \otimes V)$'yi bulun; ikincisini, paritesi çift olan ve paritesi tek olan taban tensörlerini sayarak da bulun. $V_0$ üzerinde $1$, $V_1$ üzerinde $-1$ olan dönüşümün izi nedir?
:::

::: exercise exr:rgpv-circle {level=1}
$\mathrm{TL}_4(\delta)$ içinde $(e_1 e_3) e_2 (e_1 e_3)$ ve $(e_1 e_3)^2$'yi bir kez resimlerle, bir kez de @eq:rgpv-tl-relations bağıntılarıyla hesaplayın.
:::

::: exercise exr:rgpv-one-zigzag {level=2}
1. $X = K$ ve $D = K^2$ olsun. @eq:rgpv-zigzag içindeki birinci denklemi sağlayan ve ikinciyi sağlamayan $\operatorname{coev} \colon K \to X \otimes D$ ve $\operatorname{ev} \colon D \otimes X \to K$ doğrusal dönüşümlerini bulun.
2. $\operatorname{ev} \colon D \otimes X \to I$ ve $\operatorname{coev} \colon I \to X \otimes D$, bir monoidal kategorinin birinci denklemi sağlayan morfizmaları olsun. $e = (\operatorname{ev} \otimes 1_D) \circ (1_D \otimes \operatorname{coev})$'in bir idempotent olduğunu, yani $e e = e$ olduğunu gösterin.
:::

::: exercise exr:rgpv-invertible {level=2}
$c \colon I \to X \otimes Y$ ve $p \colon Y \otimes X \to I$ izomorfizmalar ve $\varphi = (1_X \otimes p) \circ (c \otimes 1_X)$ olsun. $\operatorname{coev} = c$ ve $\operatorname{ev} = p \circ (1_Y \otimes \varphi^{-1})$ ile $Y$'nin $X$'in bir sol duali olduğunu gösterin. Sonra $Y$'nin $X$'in bir sağ duali de olduğunu gösterin. @exr:rgpv-one-zigzag içindeki madde 2 yardımcı olur.
:::

::: exercise exr:rgpv-relation {level=2}
1. $S$, $\{1, 2, 3\}$ üzerindeki “$<$” bağıntısı olsun. @ex:rgpv-converse içindeki gibi iki bükmeyle $S^*$'ı bulun.
2. $\mathsf{Rel}$ kategorisinin iki skaleri vardır: boş bağıntı ve $\{\ast\}$'ın özdeşlik bağıntısı. Hangi $R \subseteq X \times X$ bağıntıları için $\operatorname{tr} R$ boş değildir? $\dim X$ nedir?
:::

::: exercise exr:rgpv-retract {level=2}
$\mathcal{C}$, her $p$ idempotentinin parçalandığı, yani $r i = 1$ olmak üzere $p = i r$ olduğu bir monoidal kategori olsun. $X$'in bir sol duali olsun ve $r \colon X \to Y$ ile $i \colon Y \to X$, $r i = 1_Y$'yi sağlasın. $Y$'nin bir sol duali olduğunu gösterin. $(i r)^*$'ın bir parçalanışıyla başlayın.
:::

::: exercise exr:rgpv-representation {level=2}
$V$, bir $G$ grubunun bir $K$ cismi üzerinde, etkisi $\rho$ olan sonlu boyutlu bir temsili olsun. @def:rgal-dual içindeki $V^*$ dual temsilinin $\operatorname{Rep}_K(G)$ içinde $V$'nin bir sol duali olduğunu gösterin. $\rho^*(g)$ hangi dönüşümün eşidir?
:::

::: exercise exr:rgpv-rank {level=2}
$K_1$ ve $K_2$ cisimler ve $R = K_1 \times K_2$ olsun. Sonlu üreteçli projektif $R$-modüllerini betimleyin ve bu modüllerin kompakt kapalı kategorisinde $\dim M \in R$'yi hesaplayın. $\dim M$ ne zaman $M$'yi izomorfizma farkıyla belirler?
:::

::: exercise exr:rgpv-swap-trace {level=2}
$X$, bir kompakt kapalı kategorinin bir nesnesi olsun. $h \colon X \otimes X \to X \otimes X$ için şöyle tanımlayalım:
$$ P(h) = (1_X \otimes \widetilde{\operatorname{ev}}_X) \circ (h \otimes 1_{X^*}) \circ (1_X \otimes \operatorname{coev}_X) \colon X \to X . $$
$\operatorname{tr}(h) = \operatorname{tr}(P(h))$ ve $P(\sigma_{X, X}) = 1_X$ olduğunu gösterin. Buradan $\operatorname{tr}(\sigma_{X, X}) = \dim X$ sonucunu çıkarın ve bunu bir süper vektör uzayı için kontrol edin.
:::

::: exercise exr:rgpv-cyclic-trace {level=2}
1. $X$, @exr:rgpv-swap-trace içindeki gibi olsun; $c_1 = 1_X$ ve $n \geq 2$ için $c_n = (c_{n-1} \otimes 1_X) \circ (1_{X^{\otimes (n-2)}} \otimes \sigma_{X, X})$ olsun. Bu, $n$ çarpanın döngüsel bir permütasyonudur. $\operatorname{tr}(c_n) = \dim X$ olduğunu gösterin.
2. $X$ sonlu boyutlu bir uzay olsun ve $k$ döngüsü olan bir permütasyon, $X^{\otimes n}$ üzerinde çarpanların yerlerini değiştirerek etki etsin. İzini bulun.
:::

::: exercise exr:rgpv-ev-epi {level=3}
$\mathcal{C}$, $\otimes$ her değişkende toplamsal olmak üzere, bir rijit Abel kategorisi ve $I$ basit olsun. Her $X \neq 0$ için $\operatorname{ev}_X$'in bir epimorfizma ve $\operatorname{coev}_X$'in bir monomorfizma olduğunu gösterin. Buradan şunu çıkarın: $X \otimes Y = 0$ ise $X = 0$ ya da $Y = 0$ olur.
:::

::: exercise exr:rgpv-normal-form {level=3}
$d \neq 1$, $n$'den $n$'ye bir düzlemsel eşleme olsun. $t$, üst $t$ noktasının alt $t$ noktasıyla birleşmediği en büyük sayı olsun. $j$, üst $j$ ve $j + 1$ noktalarının birleştiği en büyük sayı olsun.

1. Son harfi $e_q$ olan bir normal sözcüğün üst $q$ ve $q + 1$ noktalarını birleştirdiğini ve $k > q$ olan hiçbir üst $k$ ve $k + 1$ noktasını birleştirmediğini gösterin.
2. $d$'nin normal sözcüğünün son bloğunun $e_{t-1} e_{t-2} \cdots e_j$ olduğunu gösterin. Öbür blokları resimden nasıl elde edersiniz?
3. Üst $1, 4$ ve $2, 3$ noktalarını, alt $2, 3$ ve $4, 5$ noktalarını ve üst $5$ noktasını alt $1$ noktasıyla birleştiren, $5$'ten $5$'e eşlemenin normal sözcüğünü okuyun.
:::

::: exercise exr:rgpv-form {level=3}
$b(e_i, e_j) = B_{ij}$, $V = K^2$ üzerinde, matrisi $B$ tersinir olan bir çift doğrusal form olsun; $C = B^{-1}$ ve $\delta = \sum_{i, j} B_{ij} C_{ij}$ olsun. $\mathsf{TL}(\delta)$'dan sonlu boyutlu uzaylara, $F(1) = V$ olan ve $\operatorname{ev}$'i $b$'ye, $\operatorname{coev}$'i $1 \mapsto \sum_{i, j} C_{ij} \, e_i \otimes e_j$'ye gönderen katı monoidal doğrusal bir $F$ funktörü olduğunu gösterin. $q \in K^\times$ için $\delta = -q - q^{-1}$ olan bir form bulun.
:::

::: exercise exr:rgpv-idempotent {level=4 source=ridoutsaintaubin2014}
$p \neq 0$, $\mathrm{TL}_n(\delta)$'nın, bütün $i$'ler için $e_i p = 0$ olan bir idempotenti olsun. $p$ içinde $1$'in katsayısının $1$ olduğunu gösterin. $n = 2$ ve $n = 3$ için $p$'yi ve onun var olduğu bütün $\delta$'ları bulun. $n = 3$ için izi nedir?
:::

::: exercise exr:rgpv-braid-check {level=2 compute=true}
On rasyonel $A$ sayısı için, $\delta = -A^2 - A^{-2}$ ve $\delta = 2$ alarak, $\mathrm{TL}_3(\delta)$ içinde $s_1 s_2 s_1 - s_2 s_1 s_2$'yi hesaplayın. $\delta = 2$ iken örgü bağıntısı hangi karmaşık $A$'lar için geçerlidir?
:::

::: exercise exr:rgpv-lean {level=2 lean=true}
$A = F(X)$, $B = G(X)$, $f = \theta_X$ ve $f' = \theta_{X^*}$ ile aşağıdaki iki varsayım @eq:rgpv-theta-duals eşitlikleridir. @thm:rgpv-transformation-iso teoreminin özünü Lean'de ispatlayın. Mathlib'de `η_`, bir tam eşleştirmenin (exact pairing) kodeğerlendirmesi, `ε_` ise değerlendirmesidir.

```lean
import Mathlib.CategoryTheory.Monoidal.Rigid.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] {A A' B B' : C}
    [ExactPairing A A'] [ExactPairing B B'] (f : A ⟶ B) (f' : A' ⟶ B')
    (hη : η_ A A' ≫ (f ⊗ₘ f') = η_ B B') (hε : (f' ⊗ₘ f) ≫ ε_ B B' = ε_ A A') :
    IsIso f := by
  sorry
```
:::

## Konuşalım

- *Öğretin.* Masanın üzerinde bir ipi düzleştirin ve $\sum_i e_i \otimes e^i$'nin neden tabana bağlı olmadığını onunla açıklayın.
- Işınlama bir durum gönderir ve hiçbir parçacık göndermez. Neden ışıktan hızlı bir mesaj göndermez? İki bit gelmeden önce Bob ne bilir?
- Proje: Go paketini, $\bar{a}$ baş aşağı çevrilmiş $a$ olmak üzere, bütün $a$ ve $b$ eşlemeleri için $\operatorname{tr}(\bar{a} b)$ izlerinin matrisini hesaplayacak şekilde genişletin. $n = 2$ ve $n = 3$ için determinant hangi $\delta$'lar için $0$'dır?
