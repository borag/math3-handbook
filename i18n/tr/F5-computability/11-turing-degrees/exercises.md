---
title: Alıştırmalar
source: content/F5-computability/11-turing-degrees/exercises.md
source_hash: "26e22e55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tdeg-antisymmetric {level=1}
$\le_m$ kümeler üzerinde ters simetrik midir: $A \le_m B$ ve $B \le_m A$ ise $A = B$ olur mu?
:::

::: exercise exr:tdeg-k-join {level=1}
$K \oplus K \equiv_m K$ olduğunu ve $K \oplus \overline{K}$ kümesinin ne h.s. ne de ko-h.s. olduğunu gösterin.
:::

::: exercise exr:tdeg-finite-simple {level=1}
Sonlu bir küme basit midir? Tümleyeni sonsuz olan karar verilebilir bir küme basit midir?
:::

::: exercise exr:tdeg-zero-degree {level=1}
$\emptyset$, $\mathbb{N}$ ve çift sayılar kümesinin m-dereceleri farklı olduğu hâlde üçünün de $\mathbf{0}$ içinde yer aldığını gösterin.
:::

::: exercise exr:tdeg-m-not-one {level=2}
$\{ 0 \} \equiv_m \{ 0, 1 \}$ olduğunu ama $\{ 0, 1 \} \le_1 \{ 0 \}$ olmadığını gösterin. Demek ki $1$-dereceleri bazı m-derecelerini böler.
:::

::: exercise exr:tdeg-diagonal-creative {level=2}
$\{ e : \varphi_e(e) = 0 \}$ kümesinin yaratıcı olduğunu gösterin.
:::

::: exercise exr:tdeg-productive {level=2}
@prop:tdeg-k-creative önermesini kullanarak $\overline{K}$, $E = \{ e : W_e = \emptyset \}$ ve $\mathrm{Tot}$ kümelerinin üretken olduğunu gösterin.
:::

::: exercise exr:tdeg-join-lub {level=2}
$\deg(A \oplus B)$ derecesinin, Turing derecelerinde $\deg(A)$ ile $\deg(B)$'nin en küçük üst sınırı olduğunu gösterin.
:::

::: exercise exr:tdeg-simple-intersection {level=2}
$S_1$ ve $S_2$ basit olsun. $S_1 \cap S_2$ kümesinin basit olduğunu gösterin.
:::

::: exercise exr:tdeg-above-uncountable {level=2}
Her $\mathbf{a}$ derecesinin üstünde sayılamaz çoklukta derece bulunduğunu gösterin.
:::

::: exercise exr:tdeg-injury-bound {level=3}
@alg:tdeg-friedberg-muchnik algoritmasında $R_i$ gereksiniminin en çok $2^i$ kez harekete geçtiğini gösterin.
:::

::: exercise exr:tdeg-independent {level=3}
Her $i \ne j$ için $A_i \not\le_T A_j$ olacak biçimde $A_0, A_1, A_2, \dots \le_T \emptyset'$ kümelerini inşa edin. Her küme için bir dizgi kullanan sonlu genişletmelerden yararlanın.
:::

::: exercise exr:tdeg-relative {level=3}
Her $C$ kümesi için $C \le_T A$, $C \le_T B$, $A, B \le_T C'$, $A \not\le_T B$ ve $B \not\le_T A$ olacak biçimde $A, B$ kümeleri bulunduğunu gösterin.
:::

::: exercise exr:tdeg-effective-inseparable {level=3}
$A = \{ e : \varphi_e(e) = 0 \}$ ve $B = \{ e : \varphi_e(e) = 1 \}$ olsun. $A \subseteq W_a$, $B \subseteq W_b$ ve $W_a \cap W_b = \emptyset$ olduğunda her zaman $q(a, b) \notin W_a \cup W_b$ olacak biçimde tam hesaplanabilir bir $q$ bulun. Buradan @thm:cenum-inseparable teoremini yeniden çıkarın.
:::

::: exercise exr:tdeg-post1944 {level=4 source=post1944}
Post'un konuşmasını okuyun. Tümleyeni sonsuz olan h.s. bir $S$ kümesine, hepsi $\overline{S}$ ile kesişen ikişer ikişer ayrık sonlu $D_0, D_1, \dots$ kümelerinin hesaplanabilir bir dizisi yoksa *hiperbasit* denir. Burada bir program, $n$ girdisi için $D_n$ listesini çıktı olarak verir. Hiperbasit bir kümenin basit olduğunu gösterin. Post, $K$'nın hiperbasit bir kümeye hangi indirgemelerinin olamayacağını gösterdi?
:::

::: exercise exr:tdeg-friedberg1957 {level=4 source=friedberg1957}
Friedberg'in notunu okuyun. Onun inşasını @alg:tdeg-friedberg-muchnik ile karşılaştırın: tanıkları nasıl seçiyor ve bir hesaplamayı nasıl koruyor?
:::

::: exercise exr:tdeg-compute {level=2 compute=true}
`examples/F5/priority` Go paketini kullanın.

1. `FriedbergMuchnik(First(50), 300)` çağrısını çalıştırın. Eylemleri sayın, sonuncusunu bulun ve hiçbir gereksinimin zarar görmediğini kontrol edin. Nedenini açıklayın.
2. Aynı çağrıyı `First(49)` öncesine `Wait` koyarak yeniden çalıştırın. Hangi gereksinimler, kaç kez zarar görüyor?
:::

::: exercise exr:tdeg-lean {level=2 lean=true}
Mathlib'li Lean'de, `partrec_iff_forall_turingReducible` kullanarak $f, g \colon \mathbb{N} \rightharpoonup \mathbb{N}$ biçimindeki iki kısmi özyinelemeli fonksiyonun Turing denk olduğunu, yani `f ≡ᵀ g` olduğunu ispatlayın. Bu, kısmi özyinelemeli bir fonksiyonun `TuringDegree` değeri hakkında ne söylüyor?
:::

::: lean exr:tdeg-lean
:::
