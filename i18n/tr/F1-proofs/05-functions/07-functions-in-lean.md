---
title: Lean'de fonksiyonlar
source: content/F1-proofs/05-functions/07-functions-in-lean.md
source_hash: "da68ac8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, ispat asistanı Lean'in kütüphanesi Mathlib ile bu bölümün fikirlerini nasıl yazdığını gösteriyor. Okumak için Lean çalıştırmanız gerekmez. Her kod parçası kısadır ve metin her satırı açıklar. Bölüm 12 Lean'e döner ve daha uzun ispatlar yazar.

## Fonksiyonların tipleri

Lean'de her nesnenin bir tipi vardır, tıpkı @sec:russell-paradox kısmındaki gibi. Doğal sayılar `ℕ` tipini, gerçek sayılar `ℝ` tipini oluşturur. İki tip `α` ve `β` için, `α`'dan `β`'ya fonksiyonlar `α → β` diye yazılan yeni bir tip oluşturur. Yani bir fonksiyonun da, bir sayı gibi, bir tipi vardır. Lean bir kuralı `fun` sözcüğüyle yazar ve bir fonksiyonu, argümanı parantezsiz olarak fonksiyonun arkasına yazarak uygular:

```lean
def double : ℕ → ℕ := fun n => 2 * n

#eval double 7          -- 14
#eval (fun n : ℕ => n ^ 2) 7   -- 49
```

İlk satır, `ℕ`'den `ℕ`'ye giden `double` fonksiyonunu, yani $n \mapsto 2n$ kuralını tanımlar. `#eval double 7` satırı Lean'den $\operatorname{double}(7)$ değerini hesaplamasını ister. `--` işaretinden sonraki metin okuyucu için bir yorumdur.

Lean'deki her fonksiyonun `α → β` biçiminde bir tipi olduğu için, @def:function tanımının istediği gibi her fonksiyonun bir tanım kümesi ve bir değer kümesi vardır. Lean'de bir fonksiyon her yerde tanımlıdır (total): tanım kümesinin her elemanında bir değeri vardır. Örneğin Lean, `ℕ` üzerindeki çıkarmayı `ℕ`'nin dışına hiç çıkmayacak biçimde tanımlar ve `2 - 5` ifadesi `0` verir. Bu, tam sayılardaki çıkarma değildir ve nedenini @ex:fun-not-functions örneğinde gördük: $\mathbb{N}$ üzerinde okuldaki $x \mapsto x - 5$ kuralının $x = 2$ noktasında $\mathbb{N}$ içinde bir değeri yoktur.

Bileşke `∘` simgesidir ve sıra @def:composition tanımındakiyle aynıdır: `(g ∘ f) x`, `g (f x)` demektir. Birim fonksiyon `id`'dir.

## Mathlib'de bire bir ve örten

Mathlib, @sec:injective-surjective kısmındaki özellikleri neredeyse sözcüğü sözcüğüne tanımlar. Sadeleştirilmiş biçimde tanımlar şöyledir:

```lean
def Function.Injective (f : α → β) : Prop :=
  ∀ a₁ a₂, f a₁ = f a₂ → a₁ = a₂

def Function.Surjective (f : α → β) : Prop :=
  ∀ b, ∃ a, f a = b

def Function.Bijective (f : α → β) : Prop :=
  Function.Injective f ∧ Function.Surjective f
```

`Prop` tipi, önermelerin tipidir. Bu yüzden `Function.Injective f`, `f` hakkında bir önermedir ve bunun ispatı “her `a₁` ve `a₂` için `f a₁ = f a₂` ise `a₁ = a₂`” önermesinin ispatıdır. `∀`, `∃`, `→` ve `∧` simgeleri, Bölüm 1 ve 2'deki “her”, “vardır”, “gerektirir” ve “ve” ifadeleridir.

İşte `double` fonksiyonunun bire bir olduğunun ispatı:

```lean
example : Function.Injective double := by
  intro a b h
  have h2 : 2 * a = 2 * b := h
  omega
```

`by` sözcüğü taktiklerle bir ispat başlatır. Her taktik bir adımdır ve Lean her adımdan önce ve sonra hedefi gösterir. `intro a b h` taktiği, @sec:injective-surjective kısmındaki bire birlik ispatlarının her birinin ilk satırıdır: “$\operatorname{double}(a) = \operatorname{double}(b)$ olacak biçimde $a$ ve $b$ doğal sayıları olsun”. `h` hipotezi `double a = double b` der. `have` satırı onu, `double`'ın anlamı olan `2 * a = 2 * b` biçiminde yeniden yazar. Sonra `omega` taktiği ispatı bitirir. Bu taktik, tam sayılarda ve doğal sayılarda doğrusal denklemler ve eşitsizlikler için bir karar yöntemidir ve $2a = 2b$ eşitliğinin $a = b$ sonucunu zorunlu kıldığını bulur.

## Bire bir fonksiyonların bileşkesi

Şimdi @prop:comp-injective önermesini Lean'de ispatlayalım. Önerme, herhangi üç tip `α`, `β`, `γ` ve herhangi `f : α → β` ile `g : β → γ` fonksiyonları içindir:

```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (g ∘ f) := by
  intro a b h      -- h : (g ∘ f) a = (g ∘ f) b
  apply hf         -- goal: f a = f b
  apply hg         -- goal: g (f a) = g (f b)
  exact h
```

Bunu @prop:comp-injective ispatıyla satır satır karşılaştırın.

- `intro a b h` şunu söyler: $(g \circ f)(a) = (g \circ f)(b)$ olacak biçimde $a, b \in A$ olsun.
- Hedef artık `a = b`'dir. `hf` hipotezi, `f a = f b` eşitliğinin `a = b` eşitliğini gerektirdiğini söyler. `apply hf` taktiği bunu geriye doğru kullanır: `a = b` eşitliğini ispatlamak için `f a = f b` eşitliğini ispatlamak yeter.
- Aynı biçimde `apply hg`, `f a = f b` hedefini `g (f a) = g (f b)` hedefine indirger.
- Bu hedef `h` hipotezidir, çünkü `∘` tanımına göre `(g ∘ f) a`, `g (f a)`'dır. `exact h` taktiği ispatı kapatır.

Kitaptaki ispat ileriye doğru ilerledi: $g(f(a)) = g(f(b))$ eşitliğinden $f(a) = f(b)$ eşitliğine, oradan $a = b$ eşitliğine. Lean ispatı geriye doğru ilerler: $a = b$ hedefinden hipoteze. İki yön de doğrudur ve Lean kullanıcıları çoğu zaman `apply` ile geriye doğru çalışır. Mathlib bu sonucu `Function.Injective.comp` adıyla içerir, bu yüzden uygulamada ispat tek satırdır: `hg.comp hf`. Mathlib ayrıca @prop:comp-surjective için `Function.Surjective.comp` sonucunu da içerir ve @exr:fun-lean-surjective-comp alıştırmasında onun ispatını yazıyorsunuz.

## Görüntüler, ters görüntüler ve tersler

Bir `S : Set α` kümesi için Mathlib görüntüyü `f '' S` diye, `T : Set β` kümesinin ters görüntüsünü `f ⁻¹' T` diye yazar. Tırnak işaretleri bu simgeleri, bir fonksiyonun bir elemana uygulanması olan `f x` ifadesinden ayırır. “$a \in f^{-1}(T)$ ifadesi $f(a) \in T$ demektir” kuralı tanım gereği geçerlidir ve Mathlib ona `Set.mem_preimage` der.

Sol ters, `∀ x, g (f x) = x` diyen `Function.LeftInverse g f` önermesidir. @prop:left-inverse-injective önermesinin ilk kısmı `Function.LeftInverse.injective` lemmasıdır. @thm:bijective-iff-inverse teoremi `Function.bijective_iff_has_inverse` sonucudur. Mathlib, @sec:inverse-functions kısmındaki gibi, bire bir bir fonksiyonun bir sol tersini de kurar. Bu yapı `Function.invFun`'dır ve elemanları seçmek için seçim aksiyomunu kullanır.

::: check chk:fun-lean
1. `fun n : ℕ => n + 1` fonksiyonunun tipi nedir? `#eval (fun n : ℕ => n + 1) 4` ne yazdırır?
2. “$\mathbb{N}$'den $\mathbb{N}$'ye $n \mapsto n + 1$ fonksiyonu bire birdir” önermesini `Function.Injective` ile Lean'de yazın.
3. `a = b` hedefinden başlarsanız, bire bir fonksiyonların bileşkesinin ispatında `apply hf` sonrasındaki hedef nedir?
:::
