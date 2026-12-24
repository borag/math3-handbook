---
title: "Üç aksiyom"
source: content/F7-type-theory/12-lean-kernel/05-lkern-axioms.md
source_hash: "588176be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean, `Init` kütüphanesinde dört güvenli aksiyom bildirir. Ayrıca yalnızca derleyici için olan, `lcProof` gibi sekiz `unsafe` aksiyom bildirir. Çekirdek bunları güvenli bir bildirimde kabul etmez. Dört aksiyomdan `sorryAx` eksik bir ispatın yerini tutar (@sec:lkern-trust). Diğer üçü, F4'ün [[standard-axioms|standart aksiyomlarıdır]] (@def:tac-standard-axioms). Bu kısım, F4'ün vaat ettiği Diaconescu teoremini ispatlar (@prop:tac-em-from-choice): seçim, diğer iki aksiyomla birlikte, üçüncü hâlin olmazlığını verir.

## Aksiyomlar

Bu üç bildirim, Lean 4.36.0'ın `Init/Core.lean` ve `Init/Prelude.lean` dosyalarındaki hâlleriyle şöyledir:

```lean
axiom propext {a b : Prop} : (a ↔ b) → a = b
axiom Quot.sound : ∀ {α : Sort u} {r : α → α → Prop} {a b : α},
    r a b → Eq (Quot.mk r a) (Quot.mk r b)
axiom Classical.choice {α : Sort u} : Nonempty α → α
```

Çekirdek için her biri bir `axiomDecl`'dir (@def:lkern-environment). Bir tipi vardır, değeri yoktur ve hiçbir şey onu açmaz.

`propext` aksiyomu (@def:sfq-propext) iki denk önermenin eşit olduğunu söyler. `Classical.choice` aksiyomu, $A$'nın bir elemanı olduğunun ispatını, yani `Nonempty A` önermesinin bir ispatını alır ve $A$'dan bir eleman verir. `Nonempty A`'nın bütün ispatları eşit olduğundan (@prop:lkern-proof-irrelevance), `Classical.choice` boş olmayan her tipten bir eleman seçer ve her seferinde aynı elemanı seçer.

Kütüphane `Classical.choose`'u bundan tanımlar. $A$ üzerinde bir $P$ yüklemi ve $\exists x,\ P\,x$ önermesinin bir $h$ ispatı için `Classical.choose h` terimi $A$'dan bir elemandır ve `Classical.choose_spec h` bu elemanın $P$ özelliğine sahip olduğunu ispatlar.

## Diaconescu teoremi

::: theorem thm:lkern-diaconescu (Diaconescu)
Lean'in tip teorisinde, `Classical.choice` ve `propext` aksiyomlarıyla ve fonksiyon genişlemesiyle, her $p$ önermesi için $p \vee \neg p$ sağlanır.
:::

::: proof
`Prop` üzerinde iki yüklem tanımlayalım:

$$
U\,x := (x = \mathrm{True}) \vee p, \qquad V\,x := (x = \mathrm{False}) \vee p .
$$ {#eq:lkern-diaconescu-uv}

İkisinin de bir elemanı vardır: $U\,\mathrm{True}$ sol tarafı sayesinde, $V\,\mathrm{False}$ da sol tarafı sayesinde sağlanır. Bu iki varlık ispatı $h_U$ ve $h_V$ olsun. $u := \mathrm{choose}\,h_U$ ve $v := \mathrm{choose}\,h_V$ olsun. O zaman `choose_spec` gereğince $U\,u$ ve $V\,v$ sağlanır.

Önce $p$'nin $u = v$'yi gerektirdiğini gösterelim. $p$'yi varsayalım. O zaman her $x$ için $U\,x$ ve $V\,x$'in ikisi de sağ tarafları sayesinde sağlanır. Bu yüzden $U\,x \leftrightarrow V\,x$ olur ve `propext` $U\,x = V\,x$ verir. Fonksiyon genişlemesi $U = V$ verir. Şimdi $\mathrm{choose}\,h_U$ teriminde $U$ yerine $V$ yazalım: terim $\mathrm{choose}\,h'$ olur ve $h'$, $\exists x,\ V\,x$ önermesinin bir ispatıdır. İspat ilgisizliği gereğince $h' \equiv h_V$ olur. Böylece $u = \mathrm{choose}\,h' = \mathrm{choose}\,h_V = v$ bulunur.

Sonra $U\,u$ ve $V\,v$ olgularına bakalım. İkisinden birinin sağ tarafı sağlanıyorsa $p$ sağlanır ve $p \vee \neg p$ çıkar. Aksi hâlde $u = \mathrm{True}$ ve $v = \mathrm{False}$ olur. O zaman $u \neq v$ olur, çünkü $\mathrm{True} = \mathrm{False}$ olsaydı `True`'nun ispatı `False`'un ispatına dönüşürdü. İlk parça gereğince $p$ sağlansaydı $u = v$ olurdu. Demek ki $\neg p$ sağlanır ve $p \vee \neg p$ yine çıkar.
:::

::: lean thm:lkern-diaconescu
:::

İspat üç aksiyomun her birini kullanır: $u$ ve $v$ içinde `Classical.choice`, $U\,x = V\,x$ adımında `propext`, fonksiyon genişlemesinde de @thm:lkern-funext aracılığıyla `Quot.sound`. Ayrıca bir aksiyom olmayan, çekirdeğin bir kuralı olan ispat ilgisizliğini de kullanır. @fig:lkern-diaconescu iki durumu çizer. Seçim fonksiyonu hangi durumda olduğunu ayırt edemez ama iki cevabı bize bunu söyler. Bu teoreme **Diaconescu teoremi** (Diaconescu's theorem) denir. Diaconescu onu toposlar için ispatlamıştır [@diaconescu1975]. Orada seçim, toposun mantığını Boole mantığı yapar.

::: figure fig:lkern-diaconescu {fig=f7-lkern-diaconescu width=1.0}
Diaconescu ispatının iki yüklemi. Her biri, sağlandığı önermelerin bölgesi olarak çizilmiştir ve `True` ile `False` işaretlenmiştir. Solda $p$ yanlıştır: $U$ yalnızca `True` için, $V$ yalnızca `False` için sağlanır ve seçim, birbirinden farklı $u = \mathrm{True}$ ve $v = \mathrm{False}$ değerlerini seçer. Sağda $p$ doğrudur: $U$ ve $V$ her önerme için sağlanır ve eşittir, dolayısıyla seçimler eşittir.
:::

Demek ki Lean'in mantığı klasiktir. `Classical.propDecidable` örneği, arkasında hiçbir algoritma olmadan, her önermeyi `Classical.choice` ile karar verilebilir yapar. Bu yüzden onu kullanan kod `noncomputable` olarak işaretlenmelidir.

## Classical.em, satır satır

Kütüphane teoremi `Classical.em` adıyla, `Init/Classical.lean` dosyasında, aynı argümanla ispatlar:

```lean
theorem em (p : Prop) : p ∨ ¬p :=
  let U (x : Prop) : Prop := x = True ∨ p
  let V (x : Prop) : Prop := x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  let u : Prop := choose exU
  let v : Prop := choose exV
  have u_def : U u := choose_spec exU
  have v_def : V v := choose_spec exV
  have not_uv_or_p : u ≠ v ∨ p :=
    match u_def, v_def with
    | Or.inr h, _ => Or.inr h
    | _, Or.inr h => Or.inr h
    | Or.inl hut, Or.inl hvf =>
      have hne : u ≠ v := by simp [hvf, hut]
      Or.inl hne
  have p_implies_uv : p → u = v :=
    fun hp =>
    have hpred : U = V :=
      funext fun x =>
        have hl : (x = True ∨ p) → (x = False ∨ p) :=
          fun _ => Or.inr hp
        have hr : (x = False ∨ p) → (x = True ∨ p) :=
          fun _ => Or.inr hp
        show (x = True ∨ p) = (x = False ∨ p) from
          propext (Iff.intro hl hr)
    have h₀ : ∀ exU exV, @choose _ U exU = @choose _ V exV := by
      rw [hpred]; intros; rfl
    show u = v from h₀ _ _
  match not_uv_or_p with
  | Or.inl hne => Or.inr (mt p_implies_uv hne)
  | Or.inr h   => Or.inl h
```

::: proposition prop:lkern-em-classical (Classical.em) {lean="none: the statement is about a proof term and the output of print axioms, which a statement in Lean cannot express"}
Lean 4.36.0'ın `Classical.em` terimi, @thm:lkern-diaconescu teoreminin ispatıdır ve `#print axioms Classical.em` komutu `[propext, Classical.choice, Quot.sound]` yazdırır.
:::

::: proof
Terimi satır satır okuyun. İki `let`, @eq:lkern-diaconescu-uv içindeki $U$ ve $V$'yi tanımlar. Çekirdek için bunlar `letE` düğümleridir ve ζ-adımlarıyla kaldırılır. İki `have`, $h_U$ ve $h_V$ varlık ispatlarıdır. `u`, `v`, `u_def` ve `v_def` ise seçimler ve onların özellikleridir. `not_uv_or_p` terimi, ispatın ikinci parçasındaki durum incelemesidir: `match`, `Or`'un özyineleyicisinin bir uygulamasına dönüşür ve `simp` taktiği, $u = \mathrm{True}$ ve $v = \mathrm{False}$'tan $u \neq v$'yi ispatlar. `p_implies_uv` terimi birinci parçadır: `hpred`, `funext` ve `propext` ile $U = V$'dir ve `h₀`, `rw` ile $U$'yu $V$'ye çevirir. Yeniden yazmadan sonra iki taraf da $\exists x,\ V\,x$ önermesinin bir ispatının `choose`'udur ve `rfl` hedefi ispat ilgisizliğiyle kapatır. Son `match` iki parçayı birleştirir ve karşıt ters için `mt` kullanır. `choose` ve `choose_spec` sabitleri `Classical.choice`'a, `funext` ise `Quot.sound`'a dayanır (@thm:lkern-funext). `propext` ise doğrudan adıyla kullanılır. Terimin öbür sabitleri, `simp` ispatındakiler de dâhil, başka bir aksiyom eklemez. `#print axioms` bunu her birinde gösterir. Böylece liste bu üç aksiyomdan oluşur.
:::

::: check chk:lkern-axioms
1. @thm:lkern-diaconescu teoreminin ispatı, $U = V$ adımında üç aksiyomdan hangilerini kullanır?
2. İspat, $h'$ ve $h_V$ gibi iki ispat için neden $\mathrm{choose}\,h' = \mathrm{choose}\,h_V$ eşitliğine ihtiyaç duyar ve bunu çekirdeğin hangi kuralı verir?
:::
