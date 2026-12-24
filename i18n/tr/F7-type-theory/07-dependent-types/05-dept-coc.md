---
title: "Yapılar hesabı"
source: content/F7-type-theory/07-dependent-types/05-dept-coc.md
source_hash: "bd0b0993"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küpün üst köşesi bağımlılığın üç biçimini de taşır. Coquand ve Huet onu programlar, önermeler ve ispatlar için tek bir sistem olarak sundu [@coquand1988] ve Lean'in mantığı ondan türemiştir.

::: definition def:dept-coc (Yapılar hesabı)
**Yapılar hesabı** (calculus of constructions) $\lambda C$, sıraları $*$ ve $\square$, aksiyomu $* : \square$, kuralları da $(*, *)$, $(\square, *)$, $(*, \square)$ ve $(\square, \square)$ olan saf tip sistemidir.
:::

::: lean def:dept-coc
:::

$\lambda C$ içinde $*$ sırası `Prop`'un rolünü oynar ve $\mathrm{Nat}$ gibi veri tipleri de $*$ içinde yaşar. $(\square, *)$ kuralı $*$'ı impredikatif yapar (@sec:sysf-impredicative): $\Pi P{:}*.\,P \to P$, kendisi de dahil olmak üzere bütün önermeler üzerinden niceleme yapar ve yine bir önermedir. Lean'in `Prop`'u, @fig:dept-pts içindeki $(s, \mathrm{Prop}, \mathrm{Prop})$ kuralıyla impredikatiftir ve `Type u` evrenleri predikatiftir. `examples/F7/dept` içindeki `LeanSorts` sıraları farkı gösterir:

```text
Π(P : Prop). P → P : Prop
Π(A : Type0). A → A : Type1
Π(A : Type0). Prop : Type1
```

F sistemi $\lambda C$ içinde yer alır (@prop:dept-system-f), yüksek mertebeden mantık da öyle. $A$ üzerinde bir yüklem, $(*, \square)$ kuralıyla bir $P : A \to *$ terimidir. Yüklemler üzerinde bir yüklemin türü $(\square, \square)$ kuralıyla $(A \to *) \to *$ olur. Yüklemler üzerinde bir niceleyici ise $(\square, *)$ kuralını kullanır. Bağlaçlar F sistemindeki gibi kodlanır (@sec:sysf-logic):
$$ \begin{gathered} \bot := \Pi C{:}*.\,C, \qquad A \wedge B := \Pi C{:}*.\,(A \to B \to C) \to C, \\ \exists x{:}A.\,P\,x := \Pi C{:}*.\,(\Pi x{:}A.\,P\,x \to C) \to C. \end{gathered} $$ {#eq:dept-hol}

Leibniz, birinin her özelliği ötekinin de özelliği olduğunda iki şeye eşit derdi. $\lambda C$ içinde bu bir tanımdır:
$$ \mathrm{Eq} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda y{:}A.\,\Pi P{:}A \to *.\,P\,x \to P\,y, \qquad \mathrm{refl} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda P{:}A \to *.\,\lambda h{:}P\,x.\,h. $$ {#eq:dept-leibniz}
Denetleyici ikisini de köşeleriyle birlikte tipler:

```text
λ(A : *). λ(x : A). λ(y : A). Π(P : A → *). P x → P y
  : Π(A : *). A → A → *
  in λC
λ(A : *). λ(x : A). λ(P : A → *). λ(h : P x). h
  : Π(A : *). Π(x : A). Π(P : A → *). P x → P x
  in λP2, λC
```

Eşitlik dört kuralın hepsini gerektirir: $A \to *$ için $(*, \square)$, $P$ üzerindeki niceleyici için $(\square, *)$, $\Pi A{:}*.\,A \to A \to *$ türü için $(\square, \square)$ kullanılır. Yansıma bir ispattır, bu yüzden $(\square, \square)$ gerekmez. Lean'de, $*$ yerine `Prop` ile:

```lean
namespace Dept
def Leibniz {A : Type} (x y : A) : Prop := ∀ P : A → Prop, P x → P y
theorem Leibniz.refl {A : Type} (x : A) : Leibniz x x := fun _ h => h
theorem Leibniz.trans {A : Type} {x y z : A} (h : Leibniz x y) (k : Leibniz y z) :
    Leibniz x z :=
  fun P px => k P (h P px)
end Dept
```

Simetri, amaca uygun seçilmiş bir özellik gerektirir (@exr:dept-leibniz).

::: theorem thm:dept-coc-sn (Yapılar hesabının güçlü normalleşmesi) {lean="none: the proof of strong normalization for the calculus of constructions is long"}
$\lambda C$ içinde bir tipi olan her terim güçlü normalleşendir.
:::

Teoremi ispatsız veriyoruz. Coquand ve Huet'nin ispatı, Bölüm 6'daki indirgenebilirlik adaylarını genişletir (@thm:girsn-girard) [@coquand1988]. @thm:dept-cube teoreminin 1. maddesi gereğince bu teorem sekiz köşenin hepsini kapsar. Teorem $\lambda C$'yi tutarlı kılar, çünkü $\bot$ tipinde hiçbir kapalı normal terim yoktur (@exr:dept-coquand1988) ve çevrimi karar verilebilir kılar (@sec:dept-checking).

::: check chk:dept-coc
1. $\lambda C$ içinde $\Pi P{:}*.\,P$ teriminin sırası $*$ mıdır, yoksa $\square$ mı?
2. $A \vee B$ ifadesini @eq:dept-hol biçiminde yazın.
3. $\mathrm{Eq}\,A$'nın türü için $\lambda C$'nin hangi kuralı kullanılır?
:::
