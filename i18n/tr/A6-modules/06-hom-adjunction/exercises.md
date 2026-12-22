---
title: Alıştırmalar
source: content/A6-modules/06-hom-adjunction/exercises.md
source_hash: "b96bf963"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hadj-z6-z4 {level=1}
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Z}/4)$ grubunu bulun ve dönüşümlerini listeleyin.
2. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18)$ grubunun mertebesini ve onu üreten bir dönüşümü bulun.
3. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Q}/\mathbb{Z})$ grubunun bir üretecini verin.
:::

::: exercise exr:hadj-q-q {level=1}
1. Toplamsal her $f: \mathbb{Q} \to \mathbb{Q}$ dönüşümünün $q = f(1)$ olmak üzere $x \mapsto qx$ biçiminde olduğunu gösterin. Böylece halka olarak $\operatorname{End}_{\mathbb{Z}}(\mathbb{Q}) \cong \mathbb{Q}$ olur.
2. $n \geq 1$ için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Q}) = 0$ olduğunu, ama $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}) \neq 0$ olduğunu gösterin.
:::

::: exercise exr:hadj-dual-z3 {level=1}
$A = \mathbb{Z}^2 \oplus \mathbb{Z}/3$ olsun.

1. $A^*$ için bir taban verin ve $\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Q}/\mathbb{Z})$ grubunu bulun. İki gruptan hangisi $\mathbb{Z}/3$ toplam terimini görür?
2. $\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Z}/3)$ ve $\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Z}/2)$ gruplarının mertebesini bulun.
:::

::: exercise exr:hadj-end-zn {level=2}
1. Halka olarak $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/n \oplus \mathbb{Z}/n) \cong M_2(\mathbb{Z}/n)$ olduğunu gösterin.
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ ve $\mathbb{Z}/4 \oplus \mathbb{Z}/4$ gruplarının otomorfizma sayısını bulun.
:::

::: exercise exr:hadj-diag-112 {level=2}
$k$ cismi üzerinde $A = \operatorname{diag}(1, 1, 2)$ olsun.

1. @eq:hadj-commutant eşitliğini kullanarak $A$'nın değişmez çarpanlarını ve $A$ ile değişmeli olan matrislerin uzayının boyutunu bulun.
2. Bu matrisleri doğrudan betimleyin ve boyutu kontrol edin.
3. Bunlardan hangileri $A$'nın polinomudur?
:::

::: exercise exr:hadj-nilpotent {level=2}
$A$, blok boyutları $p_1 \geq \dots \geq p_s$ olan Jordan bloklarına sahip nilpotent bir matris olsun.

1. $A$ ile değişmeli olan matrislerin $\sum_{i, j} \min(p_i, p_j)$ boyutlu bir uzay oluşturduğunu ispatlayın.
2. $q_l$, $p_i \geq l$ olan $i$ sayısı olsun. Bu boyutun $\sum_l q_l^2$ olduğunu gösterin.
3. $(3, 2, 1)$ blokları için boyutu iki yoldan da bulun.
:::

::: exercise exr:hadj-compute {level=2 compute=true}
`examples/A6/hom` içindeki `EliminationDim` ve `GcdDim` fonksiyonlarını ya da @alg:hadj-commutant-dimension algoritmasını izleyen kendi programınızı kullanın.

1. Karakteristik polinomunun $6$ farklı kökü olan $6 \times 6$ bir matrisle değişmeli olan matrislerin uzayının boyutunun $6$ olduğunu gösterin. Bunu rastgele tam sayı matrislerinde kontrol edin.
2. $J = J_2(1) \oplus J_1(1) \oplus J_2(2) \oplus J_1(2)$ olsun ve seçeceğiniz determinantı $1$ olan bir tam sayı matrisi $P$ için $A = PJP^{-1}$ olsun. $A$ ile değişmeli olan matrislerin uzayının boyutunu iki yoldan da bulun.
3. 2\. maddedeki $A$ ve $B = \operatorname{diag}(1, 1, 1, 2, 2, 2)$ için $\dim \{X : XA = BX\}$ değerini iki yoldan da bulun.
:::

::: exercise exr:hadj-lean {level=2 lean=true}
Mathlib'de `TensorProduct.lift.equiv σ M N P`, bir halka homomorfizması `σ` için `M →ₗ[R] N →ₗ[R] P` çift doğrusal dönüşümleri ile `M ⊗[R] N →ₗ[R] P` doğrusal dönüşümleri arasındaki izomorfizmadır. Bu izomorfizmanın `m ⊗ₜ n` üzerindeki değerini `TensorProduct.lift.equiv_apply` verir. $M \otimes_R N$'den çıkan doğrusal dönüşümlerin çift doğrusal dönüşümler olduğunu ve $f$'nin verdiği dönüşümün $m \otimes n$'yi $f(m)(n)$'ye gönderdiğini ispatlayın.

```lean
open scoped TensorProduct

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] :
    (M →ₗ[R] N →ₗ[R] P) ≃ₗ[R] (M ⊗[R] N →ₗ[R] P) :=
  sorry

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] (f : M →ₗ[R] N →ₗ[R] P) (m : M) (n : N) :
    TensorProduct.lift.equiv (RingHom.id R) M N P f (m ⊗ₜ n) = f m n :=
  sorry
```
:::

::: exercise exr:hadj-finite-rank {level=3}
$V$ ve $W$, $k$ cismi üzerinde herhangi boyutlu vektör uzayları olsun.

1. @thm:hadj-dual-tensor teoremindeki $\theta: V^* \otimes W \to \operatorname{Hom}(V, W)$ dönüşümünün birebir olduğunu ve görüntüsünün sonlu rankı olan dönüşümlerin kümesi olduğunu gösterin.
2. $\theta$'nın ancak ve ancak $V$ ya da $W$ sonlu boyutlu ise örten olduğunu gösterin.
:::

::: exercise exr:hadj-right-adjunction {level=3}
$M$ bir sağ $R$-modül, $N$ bir $(R, S)$-çift modül ve $P$ bir sağ $S$-modül olsun (@def:lmod-right-module).

1. $\operatorname{Hom}_S(N, P)$ kümesinin, $(gr)(n) = g(rn)$ ile bir sağ $R$-modül olduğunu gösterin.
2. $f \mapsto \bigl(m \mapsto (n \mapsto f(m \otimes n))\bigr)$ dönüşümünün $\operatorname{Hom}_S(M \otimes_R N, P) \cong \operatorname{Hom}_R(M, \operatorname{Hom}_S(N, P))$ izomorfizması olduğunu gösterin.
3. $- \otimes_R N$ funktörünün sağ $R$-modüllerinin $M' \to M \to M'' \to 0$ tam dizilerini tam dizilere çevirdiğini ve direkt toplamları koruduğunu çıkarın.
:::

::: exercise exr:hadj-pontryagin {level=3}
Sonlu bir değişmeli $A$ grubu için $\widehat{A} = \operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Q}/\mathbb{Z})$ olsun.

1. $\widehat{A} \cong A$ olduğunu gösterin.
2. $A$ içindeki her $a \neq 0$ için $\chi(a) \neq 0$ olan bir $\chi \in \widehat{A}$ bulunduğunu gösterin.
3. $\mathrm{ev}: A \to \widehat{\widehat{A}}$, $\mathrm{ev}(a)(\chi) = \chi(a)$ dönüşümünün bir izomorfizma olduğunu gösterin. Bir $f: A \to B$ homomorfizması için $\widehat{f}: \widehat{B} \to \widehat{A}$ dönüşümü $\chi \mapsto \chi f$ olsun. @prop:hadj-double-dual önermesinin 1. maddesindeki gibi $\mathrm{ev}_B(f(a)) = \mathrm{ev}_A(a)\, \widehat{f}$ olduğunu gösterin.
:::

::: exercise exr:hadj-frobenius1910 {level=4 source=frobenius1910}
Frobenius, verilen bir matrisle değişmeli olan matrisleri saydı [@frobenius1910]. $A$, $k$ cismi üzerinde değişmez çarpanları $d_1 \mid \dots \mid d_s$ olan $n \times n$ bir matris olsun.

1. $A$ ile değişmeli olan matrislerin uzayının boyutunun ancak ve ancak $s = 1$ ise $n$ olduğunu gösterin.
2. $k$ cebirsel kapalı olsun ve her $\lambda$ özdeğeri için $A$'nın blok boyutları $p_1(\lambda), p_2(\lambda), \dots$ olan Jordan blokları bulunsun. Bu uzayın boyutunun $\sum_{\lambda} \sum_{i, j} \min\bigl(p_i(\lambda), p_j(\lambda)\bigr)$ olduğunu gösterin.
3. $Y$, $A$ ile değişmeli olan her matrisle değişmeli olsun. $Y$'nin $A$'nın bir polinomu olduğunu gösterin.
:::

::: exercise exr:hadj-kan1958 {level=4 source=kan1958}
Kan, bir sol eşleniğin izomorfizma farkıyla tek olduğunu gösterdi [@kan1958]. Bu alıştırma bunu @thm:hadj-adjunction teoremindeki eşleniklik için ispatlar.

1. $X$ ve $Y$ sol $S$-modüller olsun. Her sol $S$-modül $P$ için bir $\beta_P: \operatorname{Hom}_S(X, P) \to \operatorname{Hom}_S(Y, P)$ birebir ve örten dönüşümü verilsin ve her $v: P \to P'$ için $\beta_{P'}(vf) = v\,\beta_P(f)$ olsun. $u = \beta_X(1_X)$ için $\beta_P = u^*$ olduğunu ve $u: Y \to X$ dönüşümünün bir izomorfizma olduğunu gösterin.
2. $M$ bir $(S, R)$-çift modül ve $N$ bir sol $R$-modül olsun. $T$ bir sol $S$-modül olsun ve $\alpha_{P'}(vf) = v_*\, \alpha_P(f)$ koşulunu sağlayan $\alpha_P: \operatorname{Hom}_S(T, P) \to \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$ birebir ve örten dönüşümleri bulunsun. $T \cong M \otimes_R N$ olduğunu gösterin.
:::
