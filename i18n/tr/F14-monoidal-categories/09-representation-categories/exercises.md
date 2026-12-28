---
title: Alıştırmalar
source: content/F14-monoidal-categories/09-representation-categories/exercises.md
source_hash: "da7ea0bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rphf-fourth-power {level=1}
$V^4$'ü, @eq:rphf-s3 ile, $R(S_3)$ içinde bir toplam olarak yazın. Boyutları karşılaştırın.
:::

::: exercise exr:rphf-function-integrals {level=1}
$G$ sonlu bir grup ve $h \in K^G$ için $\lambda(h) = \sum_{g \in G} h(g)$ olsun. $h = \delta_a$ için @eq:rphf-haar eşitliğini $\Delta(\delta_a) = \sum_b \delta_b \otimes \delta_{b^{-1} a}$ koçarpımıyla kontrol edin. Hangi cisimler için $\lambda(1) = 0$'dır?
:::

::: exercise exr:rphf-laurent {level=1}
$\Delta(x) = x \otimes x$ ile $C = K[x, x^{-1}]$ olsun. $C$ üzerinde bir komodül nedir? Boyutu 2 olan komodülleri izomorfizma farkıyla listeleyin ve bunlardan biri için $V \otimes V$ ile $V^*$'ı bulun.
:::

::: exercise exr:rphf-cyclic-ring {level=1}
$R(\mathbb{Z}/3)$ halkasını bulun. Aşikâr olmayan bir indirgenemez temsil için $N_i$ matrisini yazın ve özvektörlerini @prop:rphf-character-ring ile bulun.
:::

::: exercise exr:rphf-sweedler-dual {level=2}
$P$, @ex:rphf-sweedler-modules örneğindeki modül, $K_-$ de @chk:rphf-modules içindeki doğru olsun. Sweedler cebirinde $S(g) = g$ ve $S(x) = gx$'tir.

1. $g$ ve $x$'in, $P^*$'ın $e^0, e^1$ dual tabanı üzerindeki etkisini hesaplayın.
2. $P^* \not\cong P$ ve $P^* \cong P \otimes K_-$ olduğunu gösterin.
3. Bir $P \to P^{**}$ izomorfizması bulun. Alışılmış $v \mapsto \hat{v}$ dönüşümü böyle bir izomorfizma mıdır?
:::

::: exercise exr:rphf-fusion-d4 {level=2}
$V$, $D_4$'ün boyutu 2 olan indirgenemez temsili olsun. Her $n \ge 1$ için $V^n$ içindeki katlılıkları bulun.
:::

::: exercise exr:rphf-subcomodule {level=2}
$V$, $C$ üzerinde bir sağ komodül ve $f \colon V \to K$ doğrusal olsun.

1. $\varphi_f(v) = \sum f(v_0) v_1$'in, $V$'den $C$ düzenli komodülüne bir komodül dönüşümü olduğunu ve $\varepsilon \circ \varphi_f = f$ olduğunu gösterin.
2. $\dim V = n$ olsun. $V$'nin, $C^n$'nin bir alt komodülüne izomorf olduğunu gösterin. $V \neq 0$'ın 0 ve $V$ dışında alt komodülü yoksa, $V$'nin $C$'nin bir alt komodülüne izomorf olduğunu gösterin.
:::

::: exercise exr:rphf-tensor-coefficients {level=2}
$A$ bir bicebir olsun ve $C(V) \subseteq A$, sonlu boyutlu bir $V$ komodülünün katsayılarının gerdiği uzay olsun. $C(V)$'nin tabana bağlı olmadığını, $C(V \oplus W) = C(V) + C(W)$ olduğunu ve $C(V \otimes W)$'nin, $a \in C(V)$ ve $b \in C(W)$ olmak üzere bütün $ab$ çarpımlarının gerdiği uzay olduğunu gösterin.
:::

::: exercise exr:rphf-modular {level=2}
$K$'nin karakteristiği $p > 0$ olsun, $g$, $\mathbb{Z}/p$'yi üretsin ve $t = \sum_{k = 0}^{p - 1} g^k \in K[\mathbb{Z}/p]$ olsun.

1. $\varepsilon(t) = 0$, $t^2 = 0$ ve $t = (g - 1)^{p - 1}$ olduğunu gösterin.
2. Düzenli modülün sıfırdan farklı her alt modülünün $t$'yi içerdiğini gösterin. Demek ki $t$'nin doğrusunun tümleyeni yoktur.
:::

::: exercise exr:rphf-z2-matrices {level=2}
$K$'nin karakteristiği 2'den farklı olsun. $K[\mathbb{Z}/2]$ içinde $p_0 = \frac{1}{2} (1 + g)$ ve $p_1 = \frac{1}{2} (1 - g)$ olsun. $R = \sum_{i, j} r_{ij} \, p_i \otimes p_j$ yazın ve tam olarak iki evrensel R-matrisi olduğunu gösterin.
:::

::: exercise exr:rphf-sweedler-r {level=3}
$H$, karakteristiği 2'den farklı bir cisim üzerinde Sweedler cebiri olsun. $R_0 \in H \otimes H$, @eq:rphf-super elemanı ve $u = x \otimes gx$ olsun. $b \in K$ için $R_b = R_0 (1 \otimes 1 + b u)$ olsun.

1. $(1 \otimes x) R_0 = R_0 (g \otimes x)$ ve $(x \otimes 1) R_0 = R_0 (x \otimes g)$ olduğunu gösterin.
2. $R_b$ ile $a = g$ ve $a = x$ için @eq:rphf-r-intertwiner eşitliğini kontrol edin. Bu neden yeterlidir?
3. @eq:rphf-r-hexagons eşitliklerini kontrol edin ve $(R_b)_{21} R_b = 1$ olduğunu gösterin.
:::

::: exercise exr:rphf-taft {level=3}
$H = H_{n, q}$, $n \geq 2$ olan Taft cebiri (@def:hpfm-taft) olsun.

1. Bir sol integral bulun ve $H$'nin yarı basit olmadığı sonucunu çıkarın.
2. Bunu integraller olmadan yeniden ispatlayın: $x$'in her basit modül üzerinde 0 ile etki ettiğini gösterin.
:::

::: exercise exr:rphf-faithful {level=3}
$V$, sonlu bir $G$ grubunun sonlu boyutlu bir karmaşık uzay üzerinde, yalnızca $1 \in G$'nin birim dönüşüm olarak etki ettiği bir temsili olsun. $\chi$ karakteri $m$ farklı değer alsın. $G$'nin her indirgenemez temsilinin, $0 \leq n < m$ olan bir $n$ için $V^{\otimes n}$ içinde geçtiğini gösterin.
:::

::: exercise exr:rphf-sub-hopf {level=4}
$G$ sonlu bir grup, $K$ bir cisim ve $A \subseteq K^G$, $1 \in A$ ve $\Delta(A) \subseteq A \otimes A$ olan bir alt cebir olsun. $A$'nın, $G$'nin bir bölüm grubu üzerindeki fonksiyonların uzayı olduğunu gösterin. Demek ki $\dim A$, $|G|$'yi böler.
:::

::: exercise exr:rphf-lean {level=2 lean=true}
Bir $A$ bicebirinin $V \otimes W$ üzerindeki @eq:rphf-tensor-action etkisini Lean'de bir cebir homomorfizması olarak tanımlayın. Mathlib'de $\Delta$, `Bialgebra.comulAlgHom` adıyla, bir modül üzerindeki etki `Algebra.lsmul` adıyla ve $f \otimes g$, `Module.endTensorEndAlgHom` adıyla vardır. Sonra grup benzeri bir elemanın nasıl etki ettiğini gösterin.

```lean
import Mathlib.RingTheory.Bialgebra.Basic
import Mathlib.RingTheory.Coalgebra.GroupLike
import Mathlib.RingTheory.TensorProduct.Maps
import Mathlib.Algebra.Algebra.Bilinear
open scoped TensorProduct

variable (K A V W : Type*) [Field K] [Ring A] [Bialgebra K A]
  [AddCommGroup V] [Module K V] [Module A V] [IsScalarTower K A V]
  [AddCommGroup W] [Module K W] [Module A W] [IsScalarTower K A W]

noncomputable def tensorAction : A →ₐ[K] Module.End K (V ⊗[K] W) :=
  sorry

example (g : A) (hg : IsGroupLikeElem K g) (v : V) (w : W) :
    tensorAction K A V W g (v ⊗ₜ w) = (g • v) ⊗ₜ (g • w) := by
  sorry
```
:::

## Konuşalım

- Öğretin: @fig:rphf-d4-q8 içindeki karelerle, bir tablonun neden iki gruba ait olabildiğini ve takasın ne eklediğini açıklayın.
- Bir grup cebiri ile bir fonksiyon cebiri birbirinin dualidir. Bir Hopf cebirinin her parçası için, modüllere ne yaptığını ve komodüllere ne yaptığını söyleyin.
- Proje: `fusion` paketini $S_4$'ün tablosuyla genişletin. Bir küpün dönmeleriyle verilen, boyutu 3 olan $V$ temsili için $V^{\otimes 2}$ ve $V^{\otimes 3}$ içinde hangi indirgenemez temsiller geçer?
