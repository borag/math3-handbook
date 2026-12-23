---
title: Alıştırmalar
source: content/F5-computability/10-arithmetical-hierarchy/exercises.md
source_hash: "43334e73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ahier-place {level=1}
Her kümeyi hiyerarşide yerleştirebileceğiniz en alt düzeye yerleştirin.

1. Asal sayılar kümesi.
2. $W_e$ sonsuz olacak şekildeki $e$ değerlerinin kümesi.
3. $\varphi_e(0) = 7$ olacak şekildeki $e$ değerlerinin kümesi.
:::

::: exercise exr:ahier-one-quantifier {level=1}
$R$ karar verilebilir olsun. $\forall x \, \forall y \, R(x, y, z)$ ifadesini tek bir niceleyiciyle yazın. $\exists x \, \forall y \, \forall z \, \exists w \, R(x, y, z, w)$ ifadesini yapabildiğiniz kadar az niceleyiciyle yazın ve düzeyini söyleyin.
:::

::: exercise exr:ahier-sigma-two {level=1}
Her $\Sigma_1$ kümesi $\Sigma_2$ midir? Her $\Sigma_2$ kümesi $\Sigma_1$ midir?
:::

::: exercise exr:ahier-both {level=1}
$x \in A$ ve $x + 1 \in A$ olduğunda $1$, aksi durumda $0$ çıktı veren bir kâhinli program yazın.
:::

::: exercise exr:ahier-rec {level=2}
@thm:cenum-complement kullanarak $\{ e : W_e \text{ karar verilebilir} \}$ kümesinin $\Sigma_3$ olduğunu gösterin.
:::

::: exercise exr:ahier-eq {level=2}
Bölüm 7'deki gibi $\mathrm{Eq} = \{ \pi(a, b) : \varphi_a = \varphi_b \}$ olsun. $\mathrm{Tot} \le_m \mathrm{Eq}$ indirgemesini kullanarak $\mathrm{Eq}$ kümesinin $\Pi_2$-tam olduğunu gösterin.
:::

::: exercise exr:ahier-empty {level=2}
$E = \{ e : W_e = \emptyset \}$ kümesinin $\Pi_1$-tam olduğunu gösterin.
:::

::: exercise exr:ahier-delta-two {level=2}
$A = \{ 2x : x \in K \} \cup \{ 2x + 1 : x \notin K \}$ olsun. $A$ kümesinin $\Delta_2$ olduğunu ve $A$'nın ne h.s. ne de ko-h.s. olduğunu gösterin.
:::

::: exercise exr:ahier-once {level=2}
Ancak ve ancak $g(x, 0) = 0$ ve $\chi_A(x) = \lim_s g(x, s)$ olan ve her $x$ için $g(x, s)$ değeri $s$ boyunca en çok bir kez değişen tam hesaplanabilir bir $g$ varsa $A$ kümesinin h.s. olduğunu gösterin.
:::

::: exercise exr:ahier-pairs-jump {level=2}
$A'_0 = \{ \pi(e, x) : \varphi^A_e(x) \downarrow \}$ olsun. @prop:rice-k-k0 içindeki gibi $A' \le_1 A'_0$ ve $A'_0 \le_1 A'$ olduğunu gösterin.
:::

::: exercise exr:ahier-tot-jump {level=2}
$\mathrm{Tot} \equiv_T \emptyset''$ olduğunu gösterin.
:::

::: exercise exr:ahier-two-changes {level=3}
$A$ için @exr:ahier-once içindeki gibi ama her $x$ için en çok iki değişimi olan bir $g$ tahmininin ancak ve ancak bazı h.s. $C$ ve $D$ kümeleri için $A = C \setminus D$ ise var olduğunu gösterin. Böyle bir $A$ kümesinin $\Delta_2$ olduğunu gösterin.
:::

::: exercise exr:ahier-low {level=3}
$A' \le_T \emptyset'$ ise $A$ kümesine düşük denir. Her karar verilebilir kümenin düşük olduğunu, her düşük kümenin $\Delta_2$ olduğunu ve $\emptyset'$ kümesinin düşük olmadığını gösterin.
:::

::: exercise exr:ahier-limit-direct {level=3}
@thm:ahier-limit teoreminin ($3 \Rightarrow 2$) yönünü Post teoremini kullanmadan ispatlayın: $A$ için bir $g$ tahmininden başlayarak $\chi_A$ fonksiyonunu $K$ kâhiniyle hesaplayın. $s = 0, 1, 2, \dots$ için sırayla $K$'ya bir $\Sigma_1$ sorusu sorun.
:::

::: exercise exr:ahier-kleene1943 {level=4 source=kleene1943}
Kleene'nin yolu kâhinlerden kaçınır. Her $n \ge 1$ için şu özelliğe sahip bir $\Sigma_n$ bağıntısı $U_n(e, x)$ bulun: her $\Sigma_n$ kümesi, bir $e$ için $\{ x : U_n(e, x) \}$ biçimindedir. $\{ x : \neg U_n(x, x) \}$ kümesini kullanarak $\Sigma_n \neq \Pi_n$ olduğunu gösterin.
:::

::: exercise exr:ahier-shoenfield1959 {level=4 source=shoenfield1959}
Shoenfield limit lemması: ancak ve ancak $B$ kümesine göre hesaplanabilen tam bir $g$ için $\chi_A(x) = \lim_s g(x, s)$ ise $A \le_T B'$ olduğunu gösterin. Buradan, ancak ve ancak tam hesaplanabilir bir $h$ için $\chi_A(x) = \lim_s \lim_t h(x, s, t)$ ise $A \le_T \emptyset''$ olduğunu çıkarın.
:::

::: exercise exr:ahier-compute {level=2 compute=true}
`examples/F5/hier` Go paketini kullanın.

1. `KStats(500, 100000)` çağrısını çalıştırın. $K$ için kaç tahmin $1$'e ulaşıyor, kaçı değişiyor ve son değişim ne zaman oluyor?
2. Son değişimi hangi program yapıyor? Durma zamanını açıklayın.
3. `GuessTot` fonksiyonunu $s \le 60$ için $P_{1298}$ üzerinde, $s \le 20$ için `Three` üzerinde çalıştırın. Tahmini $1$ olan aşamaları ve `Changes` ile değişimleri sayın.
:::

::: exercise exr:ahier-lean {level=2 lean=true}
Lean ve Mathlib'de, `(c.eval 0).Dom` koşulunu sağlayan `c : Nat.Partrec.Code` kodlarının, hesaplanabilir olmayan bir h.s. küme oluşturduğunu `ComputablePred.halting_problem_re` ve `ComputablePred.halting_problem` kullanarak ispatlayın. Bu küme hiyerarşide nerededir?
:::

::: lean exr:ahier-lean
:::
