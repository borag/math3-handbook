---
title: Örnek arama
source: content/F4-formal-mathematics/04-structures-and-classes/04-cls-search.md
source_hash: "1967d7bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köşeli parantez içindeki bir argüman eksik olduğunda Lean onu arar. Bu kısım Lean'in nasıl aradığını ve neyin ters gidebileceğini anlatır. `#synth` komutu aramayı çalıştırır ve bulduğu değeri yazdırır.

```lean
#synth Add ℕ
#synth Add ℝ
#synth Field ℚ
#synth Module ℝ (Fin 3 → ℝ)
#synth Ring (Matrix (Fin 2) (Fin 2) ℝ)
```

```text
instAddNat
Real.instAdd
Rat.instField
Pi.Function.module (Fin 3) ℝ ℝ
Matrix.instRing
```

İlk üçü tablodaki örneklerdir ve her biri tek bir tip için bildirilmiştir. Dördüncüsü öyle değildir: `Fin 3 → ℝ` için bildirilmiş bir örnek yoktur. Lean onu argümanlı bir örnekten, yani değerlerin bir modülünden fonksiyonların bir modülünü yapan `Pi.Function.module` örneğinden kurdu. `inferInstance` terimi aynı aramayı bir terimin içinde çalıştırır: `(inferInstance : Add ℕ)` gibi.

## Arama

Bir örneğin kendi örnek argümanları olabilir. `Pi.Function.module`, `Semiring R`, `AddCommMonoid M` ve `Module R M` örneklerini aldığında her `R`, `I` ve `M` için `Module R (I → M)` verir. Yani bir örnek bir kuraldır: tipi neyi verdiğini ve neye ihtiyaç duyduğunu söyler, **örnek arama** (instance search) ise bu tür kuralları zincirler.

::: definition def:cls-instance-search (Örnek arama) {lean="none: a procedure of the elaborator, not a declaration"}
Bir sınıf hedefi $G$ için örnek bulmak üzere Lean, sonucu $G$'ye eşitlenebilen örnekleri dener. Önce önceliklere bakar, sonra sonuncu bildirilenden ilk bildirilene doğru ilerler. Örnek argümanları olan bir örnek için her argümanı sırayla arar. Bunlardan birinin örneği yoksa Lean geri döner ve $G$ için sıradaki örneği dener. Lean, çözdüğü hedeflerin ve başladığı hedeflerin bir tablosunu tutar. Böylece her hedef bir kez çözülür.
:::

`trace.Meta.synthInstance` seçeneği aramayı gösterir. `Add ℕ` için iz kısadır:

```lean
set_option trace.Meta.synthInstance true in
#synth Add ℕ
```

```text
instAddNat
[Meta.synthInstance] ✅️ Add ℕ
  [Meta.synthInstance] ✅️ new goal Add ℕ
    [Meta.synthInstance.instances] #[@AddZero.toAdd, @Lean.Grind.AddCommMonoid.toAdd, @Lean.Grind.Semiring.toAdd, @AddSemigroup.toAdd, @AddCommMagma.toAdd, @Distrib.toAdd, instAddNat]
  [Meta.synthInstance.apply] ✅️ apply instAddNat to Add ℕ
    [Meta.synthInstance.tryResolve] ✅️ Add ℕ ≟ Add ℕ
    [Meta.synthInstance.answer] ✅️ Add ℕ
  [Meta.synthInstance] result instAddNat
```

Yedi örnek `Add ℕ` verebilir. Bunlardan altısı, `AddSemigroup.toAdd` gibi, daha büyük sınıflardan alınan izdüşümlerdir ve her biri daha büyük sınıfın bir örneği için yeni bir arama başlatır. Lean listeyi sondan dener, bu yüzden `instAddNat` ilk sıradadır ve hiçbir şeye ihtiyaç duymaz. Daha zor bir hedefte iz yüzlerce satıra uzar.

Hedef tablosu, Lean 4'ün bu aramaya getirdiği değişikliktir [@selsam2020]. Tablo olmazsa, çok sayıda yolun vardığı bir hedef her yolda yeniden çözülür. Birbirine örnek veren iki sınıf gibi bir örnek döngüsü de aramayı sonsuz döngüye sokar.

`examples/F4/instances` programı bu aramayı küçük bir kural tablosu üzerinde yapar. Bir terim, argümanları olan bir baştır ve `?` ile başlayan bir baş bir kuralın değişkenidir.

::: algorithm alg:cls-instance-search (Örnek arama)
1. $G$ hedefi çözülmüş hedefler tablosundaysa onu döndürün
2. sırayla her $r$ kuralı için:
3. | $r$'nin başını $G$ ile eşleştirin; eşleşme yoksa sonraki kurala geçin
4. | $r$'nin ihtiyaç duyduğu her hedef için, eşleşmenin değişkenlerini yerine koyarak, o hedefi bu yordamla arayın
5. | her arama başarılı olursa $G$'yi tabloya koyun ve $r$'yi, hedeflerinin türetimleriyle birlikte döndürün
6. $G$'nin örneği olmadığını bildirin
:::

Testin kuralları, Mathlib tarzı adlarla hazırlanmış bir oyuncak tablodur:

```go file=examples/F4/instances/instances_test.go region=table
var table = []Rule{
    {"Real.instField", C("Field", real), nil},
    {"Rat.instField", C("Field", rat), nil},
    {"Int.instCommRing", C("CommRing", ints), nil},
    {"Field.toCommRing", C("CommRing", r), []*Term{C("Field", r)}},
    {"CommRing.toRing", C("Ring", r), []*Term{C("CommRing", r)}},
    {"Nat.instCommSemiring", C("CommSemiring", nat), nil},
    {"Ring.toSemiring", C("Semiring", r), []*Term{C("Ring", r)}},
    {"CommSemiring.toSemiring", C("Semiring", r), []*Term{C("CommSemiring", r)}},
    {"Ring.toAddCommGroup", C("AddCommGroup", r), []*Term{C("Ring", r)}},
    {"AddCommGroup.toAddCommMonoid", C("AddCommMonoid", m), []*Term{C("AddCommGroup", m)}},
    {"Semiring.toAddCommMonoid", C("AddCommMonoid", r), []*Term{C("Semiring", r)}},
    {"Semiring.toModule", C("Module", r, r), []*Term{C("Semiring", r)}},
    {"Pi.module", C("Module", r, Arrow(V("I"), m)),
        []*Term{C("Semiring", r), C("AddCommMonoid", m), C("Module", r, m)}},
}
```

Aramanın kendisi kurallar üzerinde bir döngüdür. Bir kuralın ihtiyaç duyduğu her hedef için özyinelemeli bir çağrı yapılır:

```go file=examples/F4/instances/instances.go region=search
// Search finds a derivation of goal, or returns false when none exists.
func (s *Searcher) Search(goal *Term) (*Node, bool) {
    if s.solved == nil {
        s.solved = map[string]bool{}
    }
    return s.search(goal, 0)
}

func (s *Searcher) search(goal *Term, depth int) (*Node, bool) {
    if s.solved[goal.String()] {
        return &Node{Goal: goal, Again: true}, true
    }
    if depth > MaxDepth {
        return nil, false
    }
    for _, r := range s.Rules {
        sub := map[string]*Term{}
        if !match(r.Head, goal, sub) {
            continue
        }
        s.Tried++
        node := &Node{Goal: goal, Rule: r.Name}
        ok := true
        for _, need := range r.Needs {
            kid, found := s.search(subst(need, sub), depth+1)
            if !found {
                ok = false
                break
            }
            node.Kids = append(node.Kids, kid)
        }
        if ok {
            s.solved[goal.String()] = true
            return node, true
        }
    }
    return nil, false
}
```

Fonksiyonlar modülü hedefi için program @fig:cls-instance-chain içindeki ağacı yazdırır:

```go file=examples/F4/instances/instances_test.go region=run
s := &Searcher{Rules: table}
node, ok := s.Search(C("Module", real, Arrow(fin3, real)))
if ok {
    node.Print(os.Stdout)
}
```

```text
Module ℝ (Fin 3 → ℝ)  by Pi.module
  Semiring ℝ  by Ring.toSemiring
    Ring ℝ  by CommRing.toRing
      CommRing ℝ  by Field.toCommRing
        Field ℝ  by Real.instField
  AddCommMonoid ℝ  by AddCommGroup.toAddCommMonoid
    AddCommGroup ℝ  by Ring.toAddCommGroup
      Ring ℝ  (found before)
  Module ℝ ℝ  by Semiring.toModule
    Semiring ℝ  (found before)
```

::: figure fig:cls-instance-chain {fig=f4-cls-instance-chain width=1.0}
Oyuncak tabloda `Module ℝ (Fin 3 → ℝ)` türetimi. Her kutu bir hedeftir ve hedefi çözen kural yanında yazılıdır. Açık renkli kutulardaki iki hedef daha önce çözülmüştü ve çözülmüş hedefler tablosu onları hemen verir. Lean'in kendi araması `Pi.Function.module (Fin 3) ℝ ℝ` örneğini aynı biçimde, arada daha çok sınıfla bulur.
:::

`AddCommMonoid ℕ` için ilk kural bir grup ister ve doğal sayılar bir grup değildir. Arama bu yolu `Field ℕ` noktasına kadar izler, başarısız olur ve geri döner:

```go file=examples/F4/instances/instances_test.go region=backtrack
s := &Searcher{Rules: table}
node, _ := s.Search(C("AddCommMonoid", nat))
node.Print(os.Stdout)
fmt.Println("rules tried:", s.Tried)
```

```text
AddCommMonoid ℕ  by Semiring.toAddCommMonoid
  Semiring ℕ  by CommSemiring.toSemiring
    CommSemiring ℕ  by Nat.instCommSemiring
rules tried: 10
```

Üç adımlık bir türetim için on kural denendi. Arama yolda `Ring ℕ` hedefini iki kez denedi: bir kez grubun altında, bir kez de yarı halkanın altında. Başarısız hedefler tablosu ikinci denemeyi önlerdi. @exr:cls-search-fails böyle bir tablo ekler.

## Elmaslar

@fig:cls-instance-chain içinde `AddCommMonoid ℝ` hedefinin iki türetimi vardır: aramanın izlediği, gruptan geçen yol ve yarı halkadan geçen yol. Bu iki yol bir elmas oluşturur. Mathlib elmaslarla doludur ve @fig:cls-diamond tam sayılar üzerinde bir tanesini gösterir.

::: figure fig:cls-diamond {fig=f4-cls-diamond width=0.85}
Bir elmas. `ℤ` halka yapısından, `AddCommMonoid ℤ` örneğine iki izdüşüm yolu çıkar: toplamsal grup üzerinden ve yarı halka üzerinden. İki değer `rfl` ile eşittir, bu yüzden her lemma ikisinden birini kullanabilir.
:::

İki yol aynı değeri vermelidir, hatta daha fazlasını: tanımsal eşitlik anlamında aynı değeri. Değişmeli monoidler hakkında bir lemmanın gruptan gelen örnekle yazıldığını, hedefin ise yarı halkadan gelen örneği taşıdığını düşünün. Lemmayı uygulamak için Lean iki örneği birleştirmelidir. İkisi yalnızca ispatlanabilir biçimde eşitse birleştirme başarısız olur. Hata, tiplerin uyuşmadığını söyler ve aynı yazılan iki terim gösterir. Mathlib'de iki yol `rfl` ile uyuşur:

```lean
example : @AddCommGroup.toAddCommMonoid ℤ _ = @NonUnitalNonAssocSemiring.toAddCommMonoid ℤ _ := rfl
example : (AddCommGroup.toIntModule ℤ) = Semiring.toModule := by rfl
```

İkinci satır modüllerin bir elmasıdır. Her toplamsal grup, $n \cdot x = x + \dots + x$ ile `ℤ` üzerinde bir modüldür ve her halka kendi üzerinde bir modüldür. `ℤ` halkası için ikisi de geçerlidir ve iki skaler çarpma `rfl` ile uyuşur. Bu bir rastlantı değildir. `AddMonoid` sınıfının $n \cdot x$ katı için `nsmul` adlı bir alanı vardır. Böylece `ℤ` örneği `ℤ`'nin çarpmasını bu alana koyabilir. O zaman gruptan gelen modül ile halkadan gelen modül aynı fonksiyonu kullanır. Bu tasarıma unutkan kalıtım denir [@affeldt2020] ve @exr:cls-forgetful bunun neden gerektiğini sorar.

::: check chk:cls-search
1. Oyuncak tabloda `#synth Module ℝ (Fin 3 → ℝ)` hangi örnekleri kullanır? Kuralları aramanın kullandığı sırayla yazın.
2. `AddCommMonoid ℕ` araması neden `Ring ℕ` hedefini iki kez dener?
3. `Add T` için iki örnek bir ispatla eşittir ama `rfl` ile eşit değildir. Ne ters gider?
:::
