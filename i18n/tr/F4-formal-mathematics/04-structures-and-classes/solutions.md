---
title: Çözümler
source: content/F4-formal-mathematics/04-structures-and-classes/solutions.md
source_hash: "eb9b5016"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kontrollerin cevapları

::: answer chk:cls-structures
1. `F4.Point.mk 2 3`, `⟨2, 3⟩` ve `{ x := 2, y := 3 }`. Üçünde de `F4.Point` tipi bağlamdan bilinir.
2. `⟨1, 2⟩` terimi `F4.Point.mk 1 2` demektir ve bir kurucunun `y` izdüşümü alana hesaplanır: `F4.Point.y (F4.Point.mk 1 2)` ifadesi `2`'ye indirgenir. İki taraf hesaplamayla eşittir, bu yüzden `rfl` bir ispattır.
3. Hayır. Kurucu `0 < 0` tipinde üçüncü bir argüman ister. Bu önerme yanlıştır, bu yüzden hiçbir taktik onu ispatlamaz ve hiçbir terimin tipi bu değildir.
:::

::: answer chk:cls-subtypes
1. `F4.seven : {n : ℕ // n.Prime}`; Lean bunu `{ n // Nat.Prime n }` diye yazdırır. `F4.seven.val : ℕ`.
2. Hayır. Alt tip bir tiptir, yani `Type` içinde bir terimdir. `{n : ℕ | n.Prime}` kümesi ise `Set ℕ` içinde bir terimdir ve `ℕ` üzerinde bir yüklemdir. Kümenin bir elemanı bir doğal sayıdır ve üyelik onun hakkında bir önermedir. Alt tipin bir elemanı ise bir doğal sayı ile bir ispattan oluşan ikilidir.
3. Sonucun tipi `{k : ℕ // Even k}` olur ve `m.val + n.val` ifadesinin tipi `ℕ`'dir. Lean'de `ℕ`'den alt tipe bir zorlama yoktur, çünkü bir zorlama sayının çift olduğunun ispatını üretemez. Fonksiyon ispatı kendisi vermelidir.
:::

::: answer chk:cls-classes
1. `a`'yı çağıran verir. Lean `α`'yı `a`'nın tipinden birleştirmeyle bulur ve `[Double α]` argümanını örnek aramayla bulur.
2. `failed to synthesize instance of type class Double Float` hatası. Lean `1.5 : Float` ifadesinden `α`'yı `Float` yapar, sonra tabloda `Double Float` arar. Yalnızca `ℕ` ve `String` için örnek vardır, bu yüzden arama başarısız olur.
3. `ℕ`. Hiçbir şey `x`'in tipini belirlemez, bu yüzden `3` ve `1` sayı terimleri varsayılan örneği, yani `ℕ`'yi alır ve çarpma `x`'i bir doğal sayı yapar. Lean `fun x => x * 3 + 1 : ℕ → ℕ` yazdırır.
:::

::: answer chk:cls-search
1. Hedef için `Pi.module`, sonra onun üç ihtiyacı için: `Semiring ℝ` için `Ring.toSemiring`, `CommRing.toRing`, `Field.toCommRing` ve `Real.instField`; `AddCommMonoid ℝ` için `AddCommGroup.toAddCommMonoid` ve `Ring.toAddCommGroup` (`Ring ℝ` tablodan gelir); `Module ℝ ℝ` için `Semiring.toModule` (`Semiring ℝ` tablodan gelir).
2. `AddCommMonoid ℕ` için ilk kural `AddCommGroup ℕ` ister, o `Ring ℕ` ister ve bu arama `Field ℕ` noktasında başarısız olur. Sonraki kural `Semiring ℕ` ister ve onun ilk kuralı yine `Ring ℕ` ister. Tablo yalnızca çözülen hedefleri tutar, bu yüzden `Ring ℕ`'nin başarısızlığı hatırlanmaz.
3. Bir örnekle ifade edilen bir lemma, öbür örnekle ifade edilen bir hedefe uygulanmaz. Lemmayı uygulamak için Lean iki örneği birleştirmelidir ve birleştirme bir ispat değil, tanımsal eşitlik kullanır. Hata, aynı yazdırılan ama birleşmeyen iki terim gösterir.
:::

::: answer chk:cls-hierarchy
1. `DivInvMonoid G` örneği. Bu örnek çarpmayı, birimi, tersi, bölmeyi, kuvvetleri ve aksiyomlarını, ayrıca her $a$ için $a^{-1} a = 1$ olduğunu söyleyen `inv_mul_cancel` ispatını tutar.
2. `Module R M` yalnızca bir `R` yarı halkası ister, bu yüzden tek bir sınıf halkalar üzerindeki modülleri, `ℤ` üzerinde modül olarak toplamsal grupları ve `R`'nin bir cisim olduğu vektör uzaylarını kapsar. Modüller hakkındaki her lemma bir kez ispatlanır ve her durumda geçerlidir. Bir vektör uzayı, `Field K` ile birlikte `Module K V`'dir.
3. Üst sınıflara giden izdüşümler üzerinden örnek aramayla. `AddCommGroup V`'den `AddCommMonoid V`'ye, sonra `AddCommSemigroup V`'ye, sonra `AddCommMagma V`'ye gider. Her adım `AddCommGroup.toAddCommMonoid` gibi bir örnektir.
:::

::: answer chk:cls-coercions
1. İki zorlama: `ℕ`'den `ℤ`'ye `Nat.cast`, sonra `ℤ`'den `ℚ`'ya `Int.cast`. Lean `↑↑n` yazdırır.
2. Mathlib'de doğrusal dönüşümler için `FunLike` sınıfı üzerinden bir `CoeFun` örneği vardır. Bir fonksiyon gereken yerde Lean `DFunLike.coe f` ifadesini ekler; bu, yapının `toFun` alanıdır.
3. Tam olarak $a \le b$ olduğunda. $a \le b$ ise iki taraf da $b - a$'dır. $a > b$ ise sol taraf $0$'ın zorlamasıdır, yani $0$'dır, sağ taraf ise $b - a < 0$'dır.
:::

::: answer chk:cls-decidable
1. Bir Boolean `decide` ve Boolean'ın `p` doğruyken `true`, `p` yanlışken `false` olduğunu söyleyen `reflects_decide` ispatı.
2. Sınırlı niceleyicinin, $n < 20$ olan yirmi sayıyı tek tek test eden bir örneği vardır. Tüm `ℕ` üzerinde bir niceleyici sonsuz çok test gerektirir ve Lean'de bunun için örnek yoktur.
3. `x = 0` testi `Decidable (x = 0)` örneği ister ve tek örnek, seçim aksiyomundan gelen ve kodu olmayan `Real.decidableEq`'dir. Lean `F4.f`'yi derleyemez, bu yüzden hata verir. `noncomputable` ile Lean kod üretmez: tanım mantıkta yine bir fonksiyondur ve onun hakkında olgular ispatlayabilirsiniz, ama onu `#eval` ile çalıştıramazsınız.
:::

## Alıştırmaların çözümleri

::: solution exr:cls-point-frac
```lean
namespace F4
structure Interval where
  lo : ℝ
  hi : ℝ
  lo_le : lo ≤ hi
def I01 : Interval := ⟨0, 1, by norm_num⟩
def Interval.length (I : Interval) : ℝ := I.hi - I.lo
theorem Interval.length_nonneg (I : Interval) : 0 ≤ I.length := by
  unfold Interval.length
  linarith [I.lo_le]
structure PFrac where
  num : ℕ
  den : ℕ
  num_pos : 0 < num
  den_pos : 0 < den
def a₁ : PFrac := PFrac.mk 3 4 (by norm_num) (by norm_num)
def a₂ : PFrac := ⟨3, 4, by norm_num, by norm_num⟩
def a₃ : PFrac := { num := 3, den := 4, num_pos := by norm_num, den_pos := by norm_num }
end F4
```

`length_nonneg` ispatı, `I.lo_le` alanını aralıktan alır ve `linarith`'e verir. Her aralık bu ispatı taşır, bu yüzden lemma bir hipotez istemez.
:::

::: solution exr:cls-add-zero
```lean
namespace F4
structure IVec where
  x : ℤ
  y : ℤ
deriving Repr
instance : Add IVec := ⟨fun v w => ⟨v.x + w.x, v.y + w.y⟩⟩
instance : Zero IVec := ⟨⟨0, 0⟩⟩
#eval (⟨1, 2⟩ + ⟨3, 4⟩ : IVec)
theorem IVec.add_zero' (v : IVec) : v + 0 = v := by
  show (⟨v.x + 0, v.y + 0⟩ : IVec) = v
  simp
theorem IVec.add_comm' (v w : IVec) : v + w = w + v := by
  show (⟨v.x + w.x, v.y + w.y⟩ : IVec) = ⟨w.x + v.x, w.y + v.y⟩
  rw [Int.add_comm v.x, Int.add_comm v.y]
end F4
```

```text
{ x := 4, y := 6 }
```

Her `show`, örnekleri, tanım gereği eşit oldukları anonim kurucuya açar. Bundan sonra ispatlar tam sayılar hakkındadır. İlkinde `simp` `+ 0` ifadesini siler ve eta kuralı `⟨v.x, v.y⟩ = v` eşitliğini kapatır.
:::

::: solution exr:cls-synth-five
```lean
#synth Mul ℤ
#synth LinearOrder ℝ
#synth CommRing ℤ
#synth Fintype Bool
#synth DecidableEq String
```

```text
Int.instMul
Real.linearOrder
Int.instCommRing
Bool.fintype
instDecidableEqString
```

`Int.instMul` tam sayıların çarpmasını verir; tam sayılar arasındaki her `*` onu kullanır. `Real.linearOrder` gerçek sayıların sıralamasını aksiyomlarıyla ve herhangi iki sayının karşılaştırılabilir olduğunu söyleyen lemmayla verir; `linarith` buna ihtiyaç duyar. `Int.instCommRing` `ℤ`'nin halka aksiyomlarını verir; `ring` buna ihtiyaç duyar. `Bool.fintype` `Bool` değerlerinin sonlu listesini verir; `decide` bunu `∀ b : Bool, ...` biçimindeki bir önerme için kullanır. `instDecidableEqString` dizgiler için bir eşitlik testi verir; `if s = "a" then ... else ...` buna ihtiyaç duyar.
:::

::: solution exr:cls-read-print
(a) Veriler `One.one`, `Mul.mul` ve `NPow.npow`'dur. Diğer beş alan ispattır: tipleri önermelerdir. (b) `NPow.npow` alanının varsayılanı `npowRecAuto`'dur, yani tekrarlı çarpmayla kuvvettir; `npow_zero` ve `npow_succ` ispatlarının varsayılanı `by intros; rfl`'dir. (c) `mul_assoc`, `one_mul` ve `mul_one` ispatları. `NPow M` örneği aramayla bulunur ve `Monoid` onu varsayılanından alır; son iki ispat kendi taktikleriyle doldurulur. (d) Bir tipin, tekrarlı çarpmadan daha hızlı bir kuvveti olabilir; temel kütüphanedeki doğal sayı kuvveti gibi. Bir alan varsa o tip için örnek kendi fonksiyonunu alana koyar ve iki aksiyom bunun tanımla uyuşmasını güvenceye alır. Bu, @exr:cls-forgetful alıştırmasının örüntüsüdür.
:::

::: solution exr:cls-subtype
```lean
def F4.double (n : ℕ) : {k : ℕ // Even k} := ⟨2 * n, even_two_mul n⟩
#eval (F4.double 21).val
```

```text
42
```

`F4.bad` tanımı `Even 3` için bir ispat ister ve `decide`, `Decidable (Even 3)` örneğini `false`'a hesaplar. Bu yüzden önermenin yanlış olduğunu bildirir:

```text
error: Tactic `decide` proved that the proposition
  Even 3
is false
```
:::

::: solution exr:cls-complex
```lean
@[ext] structure F4.Complex' where
  re : ℝ
  im : ℝ
namespace F4.Complex'
instance : Zero Complex' := ⟨⟨0, 0⟩⟩
instance : One Complex' := ⟨⟨1, 0⟩⟩
instance : Add Complex' := ⟨fun z w => ⟨z.re + w.re, z.im + w.im⟩⟩
instance : Neg Complex' := ⟨fun z => ⟨-z.re, -z.im⟩⟩
instance : Mul Complex' := ⟨fun z w => ⟨z.re * w.re - z.im * w.im, z.re * w.im + z.im * w.re⟩⟩
def i : Complex' := ⟨0, 1⟩
example : i * i = -1 := by
  ext
  · show (0 : ℝ) * 0 - 1 * 1 = -1
    norm_num
  · show (0 : ℝ) * 1 + 1 * 0 = -0
    norm_num
end F4.Complex'
```

`ext`, özniteliğin ürettiği lemma ile eşitliği iki parçaya böler. Her `show`, örnekler açıldıktan sonra parçayı yazar ve `norm_num` onu hesaplar.
:::

::: solution exr:cls-zmod5
```lean
structure F4.Z5 where
  val : Fin 5
deriving DecidableEq, Fintype
namespace F4.Z5
instance : Mul Z5 := ⟨fun a b => ⟨a.val + b.val⟩⟩
instance : One Z5 := ⟨⟨0⟩⟩
instance : Inv Z5 := ⟨fun a => ⟨-a.val⟩⟩
instance : Group Z5 := Group.ofLeftAxioms (by decide) (by decide) (by decide)
end F4.Z5
#eval ((⟨3⟩ : F4.Z5) * ⟨4⟩).val
```

```text
2
```

Her aksiyom, eşitlik testi olan sonlu bir tip hakkında `∀ a b c : Z5, ...` biçiminde bir önermedir. `Fintype Z5` örneği beş değerin listesini, `DecidableEq Z5` testi verir; böylece önerme karar verilebilirdir ve `decide` birleşme özelliğinin $125$ durumunu ve her diğer aksiyomun $5$ durumunu kontrol eder. `⟨3⟩` ile `⟨4⟩` çarpımı `Fin 5` içinde $3 + 4 = 7 = 2$'dir.
:::

::: solution exr:cls-push-cast
```lean
example (n : ℕ) : (n : ℝ) * 2 = ((2 * n : ℕ) : ℝ) := by push_cast; ring
example (n : ℕ) : (((n + 1) ^ 2 : ℕ) : ℝ) = (n : ℝ) ^ 2 + 2 * n + 1 := by push_cast; ring
```

`push_cast`, çarpımların, toplamların ve kuvvetlerin zorlamalarını zorlamaların çarpımına, toplamına ve kuvvetine çevirir; `ring` geriye kalanı kapatır. `((n - 1 : ℕ) : ℝ) = n - 1` için böyle bir lemma yoktur, çünkü önerme $n = 0$ için yanlıştır: sol taraf $0$, sağ taraf $-1$'dir. `h : 1 ≤ n` hipoteziyle `push_cast [h]` çalışır.
:::

::: solution exr:cls-decidable-pred
`List.filter`, `Bool`'a giden bir fonksiyon alır. Lean bir yüklemi `decide` ile böyle bir fonksiyona çevirir, ama bunu yalnızca bir `Decidable` örneği bulursa yapar. Örnek yoksa tiplerin uyuşmadığını bildirir:

```text
def F4.IsSmall (n : ℕ) : Prop := n < 10
#eval (List.range 15).filter F4.IsSmall
```

```text
error: Application type mismatch: The argument
  F4.IsSmall
has type
  ℕ → Prop
but is expected to have type
  ℕ → Bool
in the application
  List.filter F4.IsSmall
```

Örnek arama `F4.IsSmall` tanımını açmaz, bu yüzden `n < 10` ifadesini görmez. Örnek ona bunu söyler:

```lean
def F4.IsSmall (n : ℕ) : Prop := n < 10
instance : DecidablePred F4.IsSmall := fun n => inferInstanceAs (Decidable (n < 10))
#eval F4.IsSmall 7
example : F4.IsSmall 7 := by decide
#eval (List.range 15).filter F4.IsSmall
```

```text
true
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

`inferInstanceAs`, `Decidable (n < 10)` için bir örnek arar ve ona `Decidable (F4.IsSmall n)` tipini verir; açıldıktan sonra bu aynı tiptir.
:::

::: solution exr:cls-coefun
```lean
structure F4.Affine where
  a : ℝ
  b : ℝ
instance : CoeFun F4.Affine (fun _ => ℝ → ℝ) := ⟨fun f x => f.a * x + f.b⟩
example : (⟨2, 1⟩ : F4.Affine) 3 = 7 := by
  show (2 : ℝ) * 3 + 1 = 7
  norm_num
set_option pp.coercions false in
#check fun (f : F4.Affine) => f 3
```

```text
fun f => (fun x => f.a * x + f.b) (OfNat.ofNat 3) : F4.Affine → ℝ
```

`CoeFun`'ın ikinci argümanı her değer için fonksiyonun tipini verir; burada hepsi için `ℝ → ℝ`'dir. Lean örneğin fonksiyonunu `3`'ün önüne ekler ve çıktıda açar, çünkü örnek `DFunLike.coe` gibi bir izdüşüm değil, düz bir fonksiyondur.
:::

::: solution exr:cls-search-fails
İkinci bir tablo başarısız olan hedefleri tutar. Arama kuralları denemeden önce bu tabloya bakar ve hiçbir kural işlemediğinde hedefi ona ekler:

```go file=examples/F4/instances/fails.go region=fails
// Search finds a derivation of goal. It remembers the goals that fail.
func (s *FailSearcher) Search(goal *Term) (*Node, bool) {
    if s.solved == nil {
        s.solved = map[string]bool{}
        s.failed = map[string]bool{}
    }
    return s.search(goal, 0)
}

func (s *FailSearcher) search(goal *Term, depth int) (*Node, bool) {
    key := goal.String()
    if s.solved[key] {
        return &Node{Goal: goal, Again: true}, true
    }
    if s.failed[key] {
        return nil, false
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
            s.solved[key] = true
            return node, true
        }
    }
    s.failed[key] = true
    return nil, false
}
```

```go file=examples/F4/instances/fails_test.go region=fails-run
s := &FailSearcher{Searcher: Searcher{Rules: table}}
node, _ := s.Search(C("AddCommMonoid", nat))
node.Print(os.Stdout)
fmt.Println("rules tried:", s.Tried)
```

```text
AddCommMonoid ℕ  by Semiring.toAddCommMonoid
  Semiring ℕ  by CommSemiring.toSemiring
    CommSemiring ℕ  by Nat.instCommSemiring
rules tried: 8
```

Arama artık $10$ yerine $8$ kural dener: `Ring ℕ`'ye ikinci ziyaret hiçbir şeye mal olmaz, bu yüzden `CommRing.toRing` ve `Field.toCommRing` kuralları yeniden denenmez. `TestFailSame` testi, cevapların altı hedefte değişmediğini kontrol eder.

Evet, verebilir. Bir döngü varsa arama onun etrafında derinlik sınırına kadar dönebilir ve orada bir $G$ hedefiyle ilk kez karşılaşabilir. $G$'nin ihtiyaç duyduğu bir hedef sınırdan daha derindeyse o dal kesilir ve $G$, bir türetimi olmasına rağmen başarısız diye işaretlenir. $G$ için sonraki her arama, her derinlikte, başarısız olur. Düz arama bu hatayı yapmaz, çünkü $G$'yi yeniden arar. Lean 4 döngüler için derinlik sınırına ihtiyaç duymaz. Başlattığı hedeflerin bir tablosunu tutar. Bir dal başlatılmış bir hedefe geri geldiğinde, döngüyü yeniden dolaşmak yerine o hedefin cevaplarını bekler [@selsam2020].
:::

::: solution exr:cls-monoid-class
```lean
class F4.MonoidC (α : Type) where
  op : α → α → α
  e : α
  op_assoc : ∀ a b c, op (op a b) c = op a (op b c)
  e_op : ∀ a, op e a = a
  op_e : ∀ a, op a e = a
instance (β : Type) : F4.MonoidC (List β) where
  op := List.append
  e := []
  op_assoc := List.append_assoc
  e_op := List.nil_append
  op_e := List.append_nil
theorem F4.MonoidC.e_unique {α : Type} [F4.MonoidC α] (f : α) (h : ∀ a, F4.MonoidC.op f a = a) :
    f = F4.MonoidC.e := by
  calc f = F4.MonoidC.op f F4.MonoidC.e := (F4.MonoidC.op_e f).symm
    _ = F4.MonoidC.e := h _
#check F4.MonoidC.e_unique (α := List ℕ)
```

```text
F4.MonoidC.e_unique : ∀ (f : List ℕ), (∀ (a : List ℕ), F4.MonoidC.op f a = a) → f = F4.MonoidC.e
```

İspat kâğıttaki ispattır: $f = f e = e$. Yalnızca sınıfın alanlarını kullanır, bu yüzden her örnek için geçerlidir ve listeler için Lean örneği kendisi bulur.
:::

::: solution exr:cls-module-q2
```lean
@[instance_reducible]
def F4.myModule : Module ℚ (Fin 2 → ℚ) where
  smul c v := fun i => c * v i
  one_smul v := by funext i; exact one_mul (v i)
  mul_smul c d v := by funext i; exact mul_assoc c d (v i)
  smul_zero c := by funext i; exact mul_zero c
  smul_add c v w := by funext i; exact mul_add c (v i) (w i)
  add_smul c d v := by funext i; exact add_mul c d (v i)
  zero_smul v := by funext i; exact zero_mul (v i)
example : F4.myModule = Pi.Function.module (Fin 2) ℚ ℚ := rfl
```

Her aksiyom fonksiyonlar arasında bir eşitliktir, bu yüzden `funext` onu her `i` için rasyonel sayılar arasında bir eşitliğe indirger; bu da `ℚ` cisminin bir aksiyomudur. İki değer `rfl` ile eşittir. Mathlib'in skaler çarpması aynı `fun i => c * v i` fonksiyonudur ve ispatlar eşittir, çünkü bir önermenin herhangi iki ispatı tanım gereği eşittir. Yani örnek aramanın `Pi.Function.module` ile kurduğu Mathlib örneği, işlemleri bileşen bileşen yapılan A1 modülüdür.
:::

::: solution exr:cls-diamond
```lean
example : (AddCommGroup.toIntModule ℤ) = Semiring.toModule := by rfl
#check (inferInstance : Subsingleton (Module ℤ ℤ))
```

```text
inferInstance : Subsingleton (Module ℤ ℤ)
```

`rfl` geçerlidir, çünkü iki skaler çarpma da `ℤ`'nin çarpmasına indirgenir. Hesaplama olmadan: `ℤ` üzerinde bir modül toplamasıyla belirlenir, çünkü $1 \cdot x = x$ ve $n > 0$ için $n \cdot x$ dağılma özelliğiyle $x + \dots + x$'tir, $(-n) \cdot x = -(n \cdot x)$'tir. Bu yüzden bir toplamsal grup üzerindeki herhangi iki `ℤ`-modül yapısı eşittir ve Mathlib bunu `Subsingleton (Module ℤ M)` örneği olarak taşır. Bu bir eşitlik ispatı verir, tanımsal eşitlik vermez; oysa Lean birleştirmek için tanımsal eşitliğe ihtiyaç duyar. Örneklerin `rfl` çalışacak biçimde kurulmasının nedeni budur.
:::

::: solution exr:cls-bundled
```lean
example (f g : ℝ → ℝ) (hf : IsLinearMap ℝ f) (hg : IsLinearMap ℝ g) :
    IsLinearMap ℝ (fun x => f x + g x) := by
  constructor
  · intro x y
    rw [hf.map_add, hg.map_add]
    ring
  · intro c x
    rw [hf.map_smul, hg.map_smul, smul_add]
example (f g : ℝ →ₗ[ℝ] ℝ) : ℝ →ₗ[ℝ] ℝ := f + g
example (f g : ℝ →ₗ[ℝ] ℝ) (x : ℝ) : (f + g) x = f x + g x := rfl
```

Paketsiz biçim, toplam için iki kuralın da ispatını ister. Paketli biçimde `f + g` zaten bir doğrusal dönüşümdür: Mathlib'de `Add (ℝ →ₗ[ℝ] ℝ)` örneği vardır ve iki kuralın ispatı bu örneğin içindedir, tüm modüller için bir kez yazılmıştır. Toplamın `x`'teki değeri `rfl` ile geçerlidir, çünkü örnek `f + g` fonksiyonunu `fun x => f x + g x` olarak tanımlar.
:::

::: solution exr:cls-forgetful
Her toplamsal değişmeli monoid `M`, $n \cdot x = x + \dots + x$ ile `ℕ` üzerinde bir modüldür. `M = ℤ` için `ℕ` üzerinde ikinci bir modül vardır: `ℤ` halkası kendi üzerinde bir modüldür ve `ℕ` zorlama aracılığıyla etki eder, $n \cdot x = \uparrow n \cdot x$. İki örnek de Mathlib'dedir ve `ℕ` üzerindeki modüller hakkındaki her lemma bunlardan herhangi biriyle karşılaşabilir. Bu yüzden tanım gereği eşit olmalıdırlar.

Kat toplamadan, $n$ üzerinde özyinelemeyle tanımlansaydı, ilk örnek $x + \dots + x$ hesaplardı ve ikincisi bir çarpım hesaplardı. İkisi tanım gereği değil, tümevarımla yapılan bir ispatla eşittir. `nsmul` alanı bunu çözer. `AddMonoid ℤ` örneği tam sayıların çarpmasını alana koyar ve `ℕ` üzerindeki modül alanı kullanır. O zaman iki yol da aynı fonksiyonu verir:

```lean
#check @NSMul.nsmul
example (n : ℕ) (x : ℤ) : n • x = n * x := nsmul_eq_mul n x
example : (AddCommMonoid.toNatModule : Module ℕ ℤ) = Semiring.toModule.compHom ℤ (Nat.castRingHom ℤ) := by
  exact Subsingleton.elim _ _
```

```text
@NSMul.nsmul : {M : Type u_1} → [self : NSMul M] → ℕ → M → M
```

Son örnek iki örneğin `Subsingleton.elim` ile eşit olduğunu gösterir, çünkü `ℕ` üzerinde bir modülün tek bir değeri vardır. Sınıfın `nsmul_zero` ve `nsmul_succ` aksiyomları alanın her değerini tekrarlı toplamayla uyuşturur. Bu, unutkan kalıtımdır [@affeldt2020]: bir halkadan toplamsal bir monoide izdüşüm yapıyı unutur, veriyi tutar ve yeni bir şey kurmaz. Mathlib aynı örüntüyü `zsmul`, `npow` ve `natCast` ile `intCast` zorlamaları için kullanır [@mathlib2020].
:::

::: solution exr:cls-outparam
```lean
class F4.Container (C : Type) (E : outParam Type) where
  elems : C → List E
instance : F4.Container String Char := ⟨String.toList⟩
#eval F4.Container.elems "abc"
```

```text
['a', 'b', 'c']
```

`outParam` olmadan aynı `#eval` başarısız olur:

```text
class F4.Container2 (C : Type) (E : Type) where
  elems : C → List E
instance : F4.Container2 String Char := ⟨String.toList⟩
#eval F4.Container2.elems "abc"
```

```text
error: typeclass instance problem is stuck
  F4.Container2 String ?m.3

Note: Lean will not try to resolve this typeclass instance problem because the second type argument to `F4.Container2` is a metavariable. This argument must be fully determined before Lean will try to resolve the typeclass.

Hint: Adding type annotations and supplying implicit arguments to functions can give Lean more information for typeclass resolution. For example, if you have a variable `x` that you intend to be a `Nat`, but Lean reports it as having an unresolved type like `?m`, replacing `x` with `(x : Nat)` can get typeclass resolution un-stuck.
```

Lean, bir argüman çıktı değilse, aramadan önce bir sınıfın her argümanının bilinmesini bekler. `outParam` ile arama `E` bilinmeden başlar ve örnek onu `Char` olarak belirler. Onsuz, sonucun tipi başka bir yerden gelmelidir; `(F4.Container2.elems "abc" : List Char)` gibi, ki bu çalışır. `HAdd α β γ` içinde toplamın tipi olan `γ`, aynı nedenle bir çıktıdır. `a + b` ifadesinde `a` ve `b`'nin tipleri bilinir ve örnek toplamın tipinin ne olduğunu söyler.
:::
