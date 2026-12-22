---
title: Çekirdeğin denetledikleri
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/07-tac-kernel.md
source_hash: "f2f54501"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean büyük bir programdır ve taktikleri ondan da büyüktür. `simp`, `linarith` ve `omega`, birçok kişinin yazdığı uzun programlardır ve bu boyutta bir programda hatalar olur. Öyleyse bir taktiğin bulduğu ispata neden güvenelim? Cevap şudur: Lean taktiğe de güvenmez. Bu kısım güvenin nereye gittiğini gösteriyor: her ispat terimini denetleyen çekirdeğe ve üç aksiyoma.

## Kaynaktan terime

Bir ispatın metni, teorem olmadan önce birkaç aşamadan geçer. @fig:tac-pipeline bu aşamaları gösteriyor.

::: figure fig:tac-pipeline {fig=f4-tac-pipeline width=1.0}
Kaynak metinden bir teoreme giden yol. Ayrıştırıcı metni söz dizimine çevirir, ayrıntılandırıcı da söz dizimini bir terime çevirir: örtük argümanları doldurur, tip sınıfı örneklerini bulur ve taktikleri çalıştırır. Çekirdek terimin tipini denetler ve teorem ancak bundan sonra ortama girer. Yalnızca çekirdeğe güvenilir.
:::

::: definition def:tac-elaboration (Ayrıntılandırma) {lean="none: a stage of the Lean system, not a declaration"}
Lean'in, bir bildirimin söz dizimini tip teorisinin bir terimine çeviren aşamasına **ayrıntılandırma** (elaboration) denir. Örtük argümanları birleştirmeyle doldurur, tip sınıflarının örneklerini bulur, zorlamaları ekler, gösterimi açar ve taktikleri çalıştırır. Bir teorem için çıktısı, hiç metadeğişken içermeyen bir ispat terimidir.
:::

İşin çoğunu ayrıntılandırıcı yapar ve Lean'in büyük bölümü ayrıntılandırıcıdır. Bu bölümdeki bütün taktikler onun içinde çalışır. Bir taktikte hata varsa çıktısı yanlış bir terim olur ya da tipi önerme olmayan bir terim olur. Ayrıntılandırıcının bunu fark etmesi gerekmez, çünkü çıktısı çekirdeğe gider.

::: definition def:tac-proof-kernel (Çekirdek) {lean="none: a part of the Lean system, not a declaration"}
Lean'de, her bildirimi ortama girmeden önce denetleyen programa **çekirdek** (kernel) denir. Bir teorem için, Bölüm 2'deki tip teorisinin kurallarına göre ispat teriminin tipini hesaplar ve bu tipin önermeyle tanımsal olarak eşit olduğunu denetler. Terim biçimlerinin kurallarını, özyineleyicileriyle tümevarımsal tipleri, bölüm tiplerini ve ortamdaki bildirimleri bilir. Taktikleri, gösterimi ya da tip sınıflarını bilmez.
:::

Çekirdek Lean'in küçük bir parçasıdır, C++ ile yazılmıştır ve sık değiştirilmez. Kuralları @alg:typ-type-check kurallarıdır; buna bağımlı tipler, evrenler, tümevarımsal tipler ve tanımsal açma eklenmiştir. `lean4checker` adlı bir araç, bir projenin bildirimlerini derlenmiş dosyalardan çekirdekten yeniden geçirir ve başkaları aynı terimler için bağımsız denetleyiciler yazmıştır. Bir taktiğin kurduğu yanlış terim denetimde başarısız olur ve Lean bildirimde bir hata bildirir.

::: remark rem:tac-de-bruijn (de Bruijn ölçütü)
Bir ispat asistanı, kabul ettiği her ispatın, sistemin geri kalanından bağımsız küçük bir programla denetlenebilmesi durumunda **de Bruijn ölçütü**nü (de Bruijn criterion) sağlar. Barendregt ve Wiedijk ölçütü, 1960'ların sonlarındaki Automath'ı zaten bu biçimde çalışan de Bruijn'in adıyla anmıştır [@barendregt2005; @debruijn1970]. Lean bunu, küçük program olarak çekirdekle sağlar. O zaman kullanıcı çekirdeğe ve aksiyomlara güvenmek zorundadır; ayrıntılandırıcıya, taktiklere ya da otomasyona değil. Lean'e ispatları tehlikeye atmadan yeni taktikler eklenebilir.
:::

## Güvenilmesi gerekmeyen küçük bir motor

Bölüm 2'deki küçük dil için yazılmış bir taktik motoru, ölçütün iş başında olduğunu gösterir. `examples/F4/goals` programı, her biri hipotezleriyle, amacıyla ve numaralı bir boşlukla birlikte bir hedef listesi tutar. Taktikleri, Kısım 3.1'deki gibi boşlukları terim parçalarıyla doldurur ve @alg:typ-type-check tip denetleyicisi onun çekirdeğidir.

::: algorithm alg:tac-goal-engine (Bir taktik motoru)
1. tek bir hedefle başlayın: boş bağlam, amaç olarak $B$ önermesi ve $0$ boşluğu; terim $0$ boşluğudur
2. her taktik için, $n$ boşluklu ilk hedef $\Gamma \vdash A$ üzerinde işlem yapın:
3. | `intro x`: $A$, $A_1 \to A_2$ ise, $n$'yi yeni bir $m$ boşluğu için `fun (x : A₁) => ?m` ile doldurun ve hedefi $m$ boşluklu $\Gamma, x : A_1 \vdash A_2$ ile değiştirin
4. | `apply f`: $\Gamma$ içinde $f : A_1 \to \dots \to A_k \to A$ ise, $n$'yi $f\,?m_1 \dots ?m_k$ ile doldurun ve hedefi $k$ tane $\Gamma \vdash A_i$ hedefiyle değiştirin
5. | `exact t`: $t$, $\Gamma$ içinde $A$ tipine sahipse, $n$'yi $t$ ile doldurun ve hedefi kaldırın
6. hiç hedef kalmayınca, parçaları $0$ boşluğundan başlayarak boşluklarına koyun ve terimi döndürün
7. terimi tip denetleyicisiyle denetleyin ve tipini $B$ ile karşılaştırın
:::

Hedefin biçimini değiştiren iki taktik birkaç satırdır. `Intro` bir okun sol tarafını bağlama taşır. `Apply`, `f`'nin tipindeki okları geriye kalan kısım amaç olana kadar soyar ve her argüman için bir hedef yapar.

```go file=examples/F4/goals/goals.go region=intro-apply
// Intro turns a goal A -> B into the goal B with x : A in the context.
// The hole gets fun (x : A) => ?new.
func (s *State) Intro(x string) error {
    g, err := s.first()
    if err != nil {
        return err
    }
    if g.Target.Kind != "->" {
        return fmt.Errorf("intro: the target %s is not an implication", g.Target)
    }
    hyps := append(append([]Hyp{}, g.Hyps...), Hyp{x, g.Target.Left})
    ng, h := s.newGoal(hyps, g.Target.Right)
    s.fill[g.Hole] = stlc.Fun(x, g.Target.Left, h)
    s.Goals = append([]Goal{ng}, s.Goals[1:]...)
    return nil
}

// Apply uses a hypothesis f : A1 -> ... -> An -> B on a goal B. The hole
// gets f ?1 ... ?n, and the goals A1, ..., An take the place of the goal.
func (s *State) Apply(f string) error {
    g, err := s.first()
    if err != nil {
        return err
    }
    t, ok := g.lookup(f)
    if !ok {
        return fmt.Errorf("apply: unknown hypothesis %s", f)
    }
    term := stlc.Var(f)
    var goals []Goal
    for !stlc.Equal(t, g.Target) {
        if t.Kind != "->" {
            return fmt.Errorf("apply: %s does not end in %s", f, g.Target)
        }
        ng, h := s.newGoal(g.Hyps, t.Left)
        goals = append(goals, ng)
        term = stlc.App(term, h)
        t = t.Right
    }
    s.fill[g.Hole] = term
    s.Goals = append(goals, s.Goals[1:]...)
    return nil
}
```

İşte @fig:tac-opening ispatı, motorda çalıştırılmış hâliyle. Üç `intro` adımından sonraki durumu, sonra terimi, sonra da denetimin sonucunu yazdırır.

```go file=examples/F4/goals/goals_test.go region=run
target := stlc.Arrow(stlc.Arrow(p, q), stlc.Arrow(stlc.Arrow(q, r), stlc.Arrow(p, r)))
s := Start(target)
s.Intro("hpq")
s.Intro("hqr")
s.Intro("hp")
fmt.Println(s)
s.Apply("hqr")
s.Apply("hpq")
s.Exact(stlc.Var("hp"))
term, _ := s.Term()
fmt.Println(Show(term))
a, err := stlc.Check(stlc.Context{}, term)
fmt.Println(a, err, stlc.Equal(a, target))
```

```text
hpq : (p -> q)
hqr : (q -> r)
hp : p
⊢ r
fun hpq => fun hqr => fun hp => hqr (hpq hp)
((p -> q) -> ((q -> r) -> (p -> r))) <nil> true
```

Durum infoview'a benzer ve terim Lean'in terimidir. Motorda ayrıca `Trust` adlı bir taktik de vardır; bir hedefi bir hipotezle kapatır ve hiçbir şey denetlemez. Bilerek konmuş bir hatadır. `r` hedefinde `hq : q` hipoteziyle kullanıldığında, iyi tiplenmiş ama tipi önerme olmayan bir terim verir:

```go file=examples/F4/goals/goals_test.go region=trust
target := stlc.Arrow(p, stlc.Arrow(q, r))
s := Start(target)
s.Intro("hp")
s.Intro("hq")
s.Trust("hq") // closes the goal r with hq : q, a bug
term, _ := s.Term()
a, err := stlc.Check(stlc.Context{}, term)
accepted := err == nil && stlc.Equal(a, target)
```

Terim, $p \to q \to q$ tipinde `fun hp => fun hq => hq` terimidir. Denetim bu tipi bulur, $p \to q \to r$ ile karşılaştırır ve ispatı reddeder. Denetimin iki parçası da önemlidir. Yalnızca terimin tipinin olup olmadığını soran bir çekirdek bu terimi kabul ederdi, çünkü hata yanlış bir önermenin ispatını üretmiştir.

## Üç aksiyom

Çekirdek bir terimi kurallara ve ortama göre denetler. Ortam, çekirdeğin denetlediği tanımları ve denetlemeden kabul ettiği aksiyomları içerir. Mathlib üç aksiyom kullanır ve Lean bunları temel kütüphanesinde (core) bildirir:

```lean
#check @propext
#check @Quot.sound
#check @Classical.choice
```

```text
@propext : ∀ {a b : Prop}, (a ↔ b) → a = b
@Quot.sound : ∀ {α : Sort u_1} {r : α → α → Prop} {a b : α}, r a b → Quot.mk r a = Quot.mk r b
@Classical.choice : {α : Sort u_1} → Nonempty α → α
```

::: definition def:tac-standard-axioms (Standart aksiyomlar) {lean="none: three declarations of Lean core, checked by #check above"}
Lean'in **standart aksiyomlar**ı (standard axioms), Mathlib'in kullandığı üç aksiyomdur. `propext`, birbirine denk iki önermenin eşit olduğunu söyler. `Quot.sound`, $r$ ile ilişkili iki terimin, $r$'ye göre bölüm tipinde eşit sınıflara sahip olduğunu söyler. `Classical.choice`, bir tipin boş olmadığının ispatını alır ve tipin bir terimini verir.
:::

İlk ikisi, tiplerin küme olarak okunmasında doğrudur ve eşitliğin küme teorisindeki gibi davranmasını sağlar. @sec:tac-rewrite kısmında kullanılan fonksiyon genişlemesi, `Quot.sound` ile ispatlanan bir teoremdir. Üçüncüsü güçlü biçimiyle seçim aksiyomudur: başka hiçbir bilgi olmadan her boş olmayan tipten bir eleman seçer. Lean'deki bütün klasik mantığın kaynağı odur.

::: proposition prop:tac-em-from-choice (Diaconescu) {lean="none: Lean core proves it as Classical.em; the proof is in F7"}
`Classical.choice`, `propext` ve fonksiyon genişlemesinden üçüncü hâlin olmazlığı çıkar: her $p$ önermesi için $p \vee \neg p$.
:::

İspat, $p$'ye bağlı iki önerme kümesinin her birinden bir eleman seçmek için seçimi kullanır ve iki seçimi karşılaştırır. F7 bunu tam olarak verir ve @exr:tac-diaconescu onu Lean'de izler. Lean `Classical.em`'i bu yolla ispatlar; yani üçüncü hâlin olmazlığı Lean'in bir aksiyomu değildir, üç aksiyomun bir teoremidir.

## #print axioms çıktısını okumak

`#print axioms t` komutu, `t` teoreminin, ispatındaki bütün lemmalar boyunca kullandığı aksiyomları listeler. F1, @sec:what-lean-checks bunu `sorry`'yi bulmak için kullandı. İşte bu bölümün ve Mathlib'in bazı teoremleri üzerinde:

```lean
theorem F4.and_swap2 (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
#print axioms F4.and_swap2
theorem F4.funext_use : (fun x : ℕ => 0 + x) = (fun x => x) := by
  funext x
  simp
#print axioms F4.funext_use
#print axioms Nat.add_comm
#print axioms Nat.Prime.two_le
#print axioms Classical.em
#print axioms irrational_sqrt_two
```

```text
'F4.and_swap2' does not depend on any axioms
'F4.funext_use' depends on axioms: [propext, Quot.sound]
'Nat.add_comm' does not depend on any axioms
'Nat.Prime.two_le' depends on axioms: [propext]
'Classical.em' depends on axioms: [propext, Classical.choice, Quot.sound]
'irrational_sqrt_two' depends on axioms: [propext, Classical.choice, Quot.sound]
```

@fig:tac-axioms bu sonuçları bir tabloya koyuyor. `F4.funext_use` ispatı `Quot.sound`'u `funext` aracılığıyla, `propext`'i ise `simp`'in kullandığı bir lemma aracılığıyla kullanır. Hiç aksiyom kullanmayan bir ispat kesin anlamda yapıcıdır: bir hesaplamadır. Mathlib'in büyük bölümü üçünü de kullanır, çünkü Mathlib, F1'in yaptığı gibi, üçüncü hâlin olmazlığını serbestçe kullanır. Liste hangi ispatların yapıcı olduğunu söyler ve `sorry`'yi ve bir ispatın getirdiği her başka aksiyomu gösterir. Önermenin sizin kastettiğiniz önerme olup olmadığını söylemez.

::: figure fig:tac-axioms {fig=f4-tac-axioms width=1.0}
Sekiz teoremin kullandığı aksiyomlar, `#print axioms`'ın bildirdiği biçimde. Dolu bir nokta, teoremin aksiyomu kullandığı anlamına gelir. İki ispat hiçbirini kullanmaz, dört ispat üçünü de kullanır. Son satır, yani `native_decide` ile yapılan bir ispat, derlenmiş kodu temsil eden bir aksiyomu da kullanır.
:::

## decide ve native_decide

Bazı önermelere bir hesaplamayla karar verilebilir: küçük sayılar ya da sonlu bir küme hakkında bir önerme gibi. `decide` taktiği önermenin `Decidable` tip sınıfı örneğini bulur ve çekirdek onu `true` olarak değerlendirir. Çekirdek bunda yavaştır, çünkü terimlerle hesap yapar ve yalnızca küçük girdilerde çalışır. `native_decide` taktiği aynı hesaplamayı makine koduna derler ve çalıştırır.

```lean
theorem F4.prime_97 : Nat.Prime 97 := by decide
theorem F4.prime_big : Nat.Prime 1000003 := by native_decide
theorem F4.prime_norm : Nat.Prime 1000003 := by norm_num
#print axioms F4.prime_97
#print axioms F4.prime_big
#print axioms F4.prime_norm
```

```text
'F4.prime_97' depends on axioms: [propext, Classical.choice, Quot.sound]
'F4.prime_big' depends on axioms: [propext, Classical.choice, Quot.sound, F4.prime_big._native.native_decide.ax_1_1]
'F4.prime_norm' depends on axioms: [propext, Classical.choice, Quot.sound]
```

`native_decide` ile yapılan ispatın yeni bir aksiyomu vardır. Çekirdek makine kodunu çalıştıramaz, bu yüzden Lean, derlenmiş hesaplamanın `true` döndürdüğünü söyleyen bir aksiyom ekler ve ispat onu kullanır. Bu aksiyom, derleyiciyi ve çağırdığı kodu @fig:tac-pipeline içindeki güvenilen kısma taşır. `norm_num` ile yapılan ispatta böyle bir aksiyom yoktur: çekirdeğin denetlediği bir sertifika kurar, bu yüzden yalnızca üç standart aksiyoma ihtiyaç duyar. Mathlib ispatlarında `native_decide`'ı kabul etmez.

::: check chk:tac-kernel
1. Yeni bir taktikte bir hata var ve yanlış bir ispat terimi üretiyor. Onu kullandığınızda ne olur?
2. Motor neden yalnızca terimin bir tipi olup olmadığını denetlemekle kalmıyor da terimin tipini önermeyle karşılaştırıyor?
3. Bir teorem `Classical.choice` kullanıyor. Bundan ispatının yapıcı olmadığı sonucu çıkar mı?
:::
