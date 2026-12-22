---
title: "Küçük bir proje"
source: content/F6-category-theory/13-mathlib/07-ctml-project.md
source_hash: "ae730505"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Lean'de kategori teorisinin küçük bir parçasını baştan kurar. İki sonlu kısmi sıralı küme alır, bir monoton fonksiyonu bir funktöre, bir Galois bağlantısını bir eşlenikliğe dönüştürür ve üçgen özdeşliklerini kontrol eder.

## İki sonlu kısmi sıralı küme

`Fin n` tipinin elemanları, büyüklüğe göre sıralanmış $0, 1, \dots, n - 1$ sayılarıdır. @prop:ctml-preorder-thin gereğince `Fin 4` ve `Fin 8`, her $i \le j$ çifti için bir `i ⟶ j` morfizması olan kategorilerdir, bu yüzden $10$ ve $36$ morfizmaları vardır. Proje, iki katını alan fonksiyonu ve yarıya bölen fonksiyonu kullanır:
```lean
def dbl (i : Fin 4) : Fin 8 := ⟨2 * i.val, by omega⟩
def half (j : Fin 8) : Fin 4 := ⟨j.val / 2, by omega⟩
```
`Fin n`'nin bir elemanı, $n$'den küçük olduğunun ispatıyla birlikte bir sayıdır ve `omega` taktiği $2i < 8$ ve $\lfloor j/2 \rfloor < 4$ sınırlarını ispatlar. Doğal sayıların `j.val / 2` bölmesi aşağı yuvarlar.

## Monoton fonksiyonlar funktörlerdir

Ön sıralamalar arasındaki bir funktör her `i ⟶ j` morfizmasını bir `f i ⟶ f j` morfizmasına gönderir, bu yüzden `i ≤ j` olduğunda `f i ≤ f j` olması gerekir. Bir funktörün iki aksiyomu bir ön sıralamanın morfizmaları arasındaki eşitliklerdir ve bunlar @prop:ctml-preorder-thin gereğince sağlanır.

::: proposition prop:ctml-functor-monotone (Monoton fonksiyonlar funktörlerdir)
`α` ve `β` ön sıralama olsun ve `f : α → β` monoton olsun. `h`, `f`'nin monoton olduğunun bir ispatı olsun. O zaman `Monotone.functor h : α ⥤ β`, `obj = f` olan ve `i ⟶ j` morfizmasını `f i ⟶ f j` morfizmasına gönderen bir funktördür.
:::

::: proof
`i ⟶ j` morfizması `leOfHom` ile `i ≤ j` verir, bu yüzden `h` `f i ≤ f j` verir ve `homOfLE` `f i ⟶ f j` morfizmasını verir. `map_id` ve `map_comp` aksiyomları iki `f i ⟶ f k` morfizmasını karşılaştırır ve bunların herhangi ikisi eşittir.
:::

::: lean prop:ctml-functor-monotone
:::

$\mathbb{N}$ üzerindeki ardıl fonksiyonu bir örnektir. `Nat.succ_le_succ` lemması $m \le n$'yi $m + 1 \le n + 1$'e götürür, bu yüzden monotonluğu ispatlar.
```lean
def succF : ℕ ⥤ ℕ := Monotone.functor (f := Nat.succ) (fun _ _ h => Nat.succ_le_succ h)
example : succF.obj 3 = 4 := rfl
```
`dbl` ve `half` fonksiyonları da monotondur, bu yüzden `Fin 4 ⥤ Fin 8` ve `Fin 8 ⥤ Fin 4` funktörlerini verirler. Üçüncü bir örnek, monoton olan $\mathbb{Q} \to \mathbb{Z}$ taban fonksiyonudur.

## Galois bağlantıları eşlenikliklerdir

Mathlib'de `GaloisConnection l u`, bütün `a` ve `b` için `l a ≤ b ↔ a ≤ u b` olduğunu söyler; bu, alt eşlenik `l` ve üst eşlenik `u` için @eq:adj-galois koşuludur. `gc.monotone_l` ve `gc.monotone_u` ispatları `l` ve `u`'nun monoton olduğunu gösterir, bu yüzden @prop:ctml-functor-monotone gereğince ikisi de funktördür.

::: theorem thm:ctml-galois-adjunction (Galois bağlantıları eşlenikliklerdir)
`α` ve `β` ön sıralama olsun ve `gc : GaloisConnection l u` olsun. O zaman `gc.adjunction : gc.monotone_l.functor ⊣ gc.monotone_u.functor` bir eşlenikliktir.
:::

::: proof
@prop:ctml-preorder-thin gereğince `l a ⟶ b` tipinin, `l a ≤ b` olduğunda tek bir elemanı vardır, öbür durumda hiç elemanı yoktur. `a ⟶ u b` tipinin, `a ≤ u b` olduğunda tek bir elemanı vardır, öbür durumda hiç elemanı yoktur. Galois bağlantısı gereğince iki koşul denktir, bu yüzden iki tip arasında birebir örten bir fonksiyon vardır. `Adjunction.mkOfHomEquiv`'in doğallık eşitlikleri, bir ön sıralamanın kaynağı ve hedefi aynı olan iki morfizmasını karşılaştırır, bu yüzden sağlanırlar. Mathlib `gc.adjunction`'ı bu yolla kurar.
:::

::: lean thm:ctml-galois-adjunction
:::

`dbl` ve `half` için Galois bağlantısı, ancak ve ancak $i \le \lfloor j/2 \rfloor$ ise $2i \le j$ olduğunu söyler. Tanımlar açıldıktan sonra `omega` taktiği bunu ispatlar.
```lean
theorem gc : GaloisConnection dbl half := by
  intro i j
  simp only [dbl, half, Fin.le_iff_val_le_val]
  omega

def adjDH : gc.monotone_l.functor ⊣ gc.monotone_u.functor := gc.adjunction
```
`Fin.le_iff_val_le_val` lemması `Fin n` içindeki `i ≤ j`'yi doğal sayıların aynı eşitsizliğine dönüştürür. Mathlib'in iki Galois bağlantısı daha aynı biçimde eşleniklikler verir. Birincisi `Int.gc_coe_floor`'dur: bir $x$ rasyonel sayısı ve bir $n$ tam sayısı için ancak ve ancak $n \le \lfloor x \rfloor$ ise $n \le x$ olur. İkincisi `Set.image_preimage`'dir: bir $f$ fonksiyonu için, ancak ve ancak $A$, $f^{-1}(B)$'nin içinde ise $f(A)$ görüntüsü $B$'nin içindedir.

## Üçgen özdeşlikleri

`adjDH`'nin $i$'deki birimi $i \to \lfloor 2i/2 \rfloor = i$ morfizması, $j$'deki kobirimi ise $2 \lfloor j/2 \rfloor \to j$ morfizmasıdır. Birim bir birim morfizmadır; kobirim ise ancak ve ancak $j$ çift ise bir birim morfizmadır. @fig:ctml-project içindeki resim iki funktörü çizer.

::: figure fig:ctml-project {fig=f6-ctml-project width=0.95}
Kısmın projesi. Solda: iki zincir olarak `Fin 4` ve `Fin 8` kısmi sıralı kümeleri; `dbl`, $i$'yi $2i$'ye, `half` ise $j$'yi $\lfloor j/2 \rfloor$'ye gönderir. Sağda: $4$ çift $j$ için bir birim morfizma, $4$ tek $j$ için kesin bir eşitsizlik olan $2 \lfloor j/2 \rfloor \le j$ kobirimi. Program, $32$ çiftin hepsi için, ancak ve ancak $i \le \lfloor j/2 \rfloor$ ise $2i \le j$ olduğunu kontrol eder.
:::

Bir üçgen özdeşliği, bir ön sıralamanın kaynağı ve hedefi aynı olan iki morfizması arasındaki bir eşitliktir, bu yüzden @prop:ctml-preorder-thin gereğince sağlanır. Lean'de onu `Subsingleton.elim` ispatlar.
```lean
example (j : Fin 8) : adjDH.unit.app (half j) ≫ (gc.monotone_u.functor).map (adjDH.counit.app j)
    = 𝟙 (half j) := Subsingleton.elim _ _

example (i : Fin 4) : half (dbl i) = i := by
  ext
  simp only [dbl, half]
  omega
```
İkinci örnek, birimin ardındaki olgudur: iki katını aldıktan sonra yarıya bölmek $i$'yi geri verir. Bu yüzden birim bir izomorfizmadır ve `dbl`, `Fin 4`'ü `Fin 8`'in içine çift sayılar olarak gömer. $j$'deki kobirim, en çok $j$ olan en büyük çift sayıyı seçer.

## Yapılar ve sınıflar {#sec:ctml-link-f4 link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona dayanmaz. F4, Lean'de yapıları, sınıfları ve örnekleri öğretir ve bir kavrama, tek bir yapı veriyi ve ispatları tuttuğunda [[bundled-structure|paketli]] der (@def:cls-bundled). @sec:ctml-bundled kısmındaki kategoriler bu fikri iki kez uygular. `GrpCat`'in bir morfizması, F4'ün paketli dediği bir `A →* B` homomorfizmasını tutar; `GrpCat`'in bir nesnesi ise bir tipi `Group` sınıfının o tip üzerindeki örneğiyle birlikte tutar. F4'ün zorlamaları, @sec:ctml-bundled kısmındaki, bir nesneden taşıyıcısına ve bir morfizmadan fonksiyonuna dönüştürmelerdir. `Category` sınıfı F4'teki anlamda bir sınıftır ve Lean örneklerini F4'teki aramayla bulur.

::: check chk:ctml-project
1. `adjDH`'nin $j = 5$ ve $j = 6$'daki kobirim morfizmaları nedir?
2. `half`, aynı zamanda bir `Fin 4 → Fin 8` fonksiyonunun alt eşleniği midir?
3. `Subsingleton.elim` neden `adjDH`'nin her üçgen özdeşliğini ispatlar?
:::
