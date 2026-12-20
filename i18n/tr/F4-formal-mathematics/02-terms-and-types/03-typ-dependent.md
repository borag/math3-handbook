---
title: Bağımlı fonksiyon tipleri
source: content/F4-formal-mathematics/02-terms-and-types/03-typ-dependent.md
source_hash: "a8b60497"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\alpha \to \beta$ fonksiyon tipinde her değerin tipi aynıdır: $\beta$. Bazı fonksiyonlar bu kalıba uymaz. $n$ sayısını $\mathbb{R}^n$ uzayının sıfır vektörüne götüren fonksiyonun değeri, her $n$ için farklı bir uzaydadır. $n$ sayısını $n + 0 = n$ önermesinin ispatına götüren ispatın değeri, her $n$ için farklı bir önermenin ispatıdır. Lean'de ikisi için de tek bir tip oluşturucu vardır.

## Sonucun tipi argümana bağlıdır

Lean'de her doğal sayı `n` için `Fin n` tipi vardır. Terimleri, `n`'den küçük doğal sayılardır ve her biri `n`'den küçük olduğunun ispatını taşır. Yani `Fin 3` tipinin `0`, `1` ve `2` olmak üzere üç terimi vardır, `Fin 0` tipinin ise hiç terimi yoktur. Mathlib'de `n` uzunluğundaki bir vektör, her indeks için bir gerçek sayı veren `Fin n → ℝ` fonksiyonudur.

```lean
#check Fin 3
#check (2 : Fin 3)
#check fun (n : ℕ) => (0 : Fin (n + 1))
#check fun (n : ℕ) => fun (_ : Fin n) => (0 : ℝ)
```

```text
Fin 3 : Type
2 : Fin 3
fun n => 0 : (n : ℕ) → Fin (n + 1)
fun n x => 0 : (n : ℕ) → Fin n → ℝ
```

Üçüncü satır, `n` noktasındaki değeri `Fin (n + 1)` tipinde olan bir fonksiyondur. Tipi olan `(n : ℕ) → Fin (n + 1)`, argümanı `n` diye adlandırır. Böylece sonucun tipi onu kullanabilir. Dördüncü satır, her uzunluk için sıfır vektörüdür: `n` noktasında `Fin n → ℝ` tipinden bir terim verir.

::: definition def:typ-dependent-function-type (Bağımlı fonksiyon tipi) {lean="none: the dependent arrow is a primitive of the type theory"}
$\alpha$ bir tip olsun ve her $x : \alpha$ için $\beta\,x$ bir tip olsun. Her $x : \alpha$ terimini bir $f\,x : \beta\,x$ terimine götüren $f$ fonksiyonlarının tipine **bağımlı fonksiyon tipi** (dependent function type) denir ve bu tip $(x : \alpha) \to \beta\,x$ diye yazılır. $\beta\,x$ tipi $x$'e bağlı değilse, bu tip $\alpha \to \beta$ fonksiyon tipidir.
:::

`Fin n` tipinin `n`'ye bağlı olması gibi, tiplerin terimlere bağlı olabildiği bir tip teorisine **bağımlı tip teorisi** (dependent type theory) denir. Lean'in mantığı böyledir, Automath'ın mantığı da böyleydi. Küme teorisinde aynı nesne, bir $(B_x)_{x \in A}$ küme ailesi ve $\prod_{x \in A} B_x$ çarpımının bir elemanıdır. Bu yüzden birçok metin bağımlı fonksiyon tipini $\prod_{x : \alpha} \beta\,x$ diye yazar. @fig:typ-dependent bunu $\alpha$ üzerinde bir tip ailesi olarak çizer ve her tipte bir değer gösterir.

::: figure fig:typ-dependent {fig=f4-typ-dependent width=1.0}
`ℕ` üzerinde bir bağımlı fonksiyon. Her `n` değerinin üstünde `Fin (n + 1)` tipi durur. Bu tip, kendi `n + 1` teriminden oluşan bir sütun olarak çizilmiştir. `fun n => (n : Fin (n + 1))` fonksiyonu her sütunda bir terim seçer, en üsttekini. Düz bir `ℕ → β` fonksiyonunda her `n` üzerinde aynı sütun olurdu.
:::

## “Her” bir bağımlı fonksiyondur

F1, @sec:quantifiers-in-lean kısmında `∀ n : ℕ, P n` ispatının bir fonksiyon olduğu gösterildi: `n` alır ve `P n` ispatını döndürür. Bu ispatın tipi `P n`'dir ve `n`'ye bağlıdır. Yani `∀ n : ℕ, P n` önermesi, `(n : ℕ) → P n` bağımlı fonksiyon tipidir. Lean ikisi için tek bir kural kullanır: `∀`, değerleri ispat olan bir bağımlı fonksiyon tipini yazmanın yoludur.

```lean
#check ∀ n : ℕ, n + 0 = n
#check (n : ℕ) → n + 0 = n
theorem F4.add_zero_fun : ∀ n : ℕ, n + 0 = n := fun _ => rfl
#check @F4.add_zero_fun
```

```text
∀ (n : ℕ), n + 0 = n : Prop
∀ (n : ℕ), n + 0 = n : Prop
F4.add_zero_fun : ∀ (n : ℕ), n + 0 = n
```

İlk iki satır, ok biçiminin ve `∀` biçiminin aynı terim olduğunu gösterir: Lean ikisini de `∀` ile yazdırır. Lean, değerleri ispat olan bir bağımlı fonksiyon tipini `∀` ile, diğerlerini okla yazdırır. `fun _ => rfl` ispatı, bir `n` sayısı alıp `n + 0 = n` ispatını veren bir fonksiyondur. `_` işareti, gövdenin adlandırmadığı bir değişkenin yerine geçer. `h : ∀ n, P n` ispatını kullanmak için onu uygulayın: `h 5 : P 5`.

## Örtük argümanlar

Bir fonksiyon, diğer argümanların zaten belirlediği bir argüman alabilir. `List.length` fonksiyonu her `α` tipindeki listeler için çalışır, bu yüzden `α`'yı argüman olarak alır. Ama `α`'nın ne olduğunu listenin kendisi gösterir. Böyle bir argüman süslü parantezle yazılır: `{α : Type}`. Bu argüman *örtüktür*: Lean onu, diğer argümanların tiplerinden birleştirme yoluyla doldurur.

```lean
def twice {α : Type} (f : α → α) (a : α) : α := f (f a)
#check twice
#check @twice
#eval twice (fun n => n + 3) 10
#eval @twice ℕ (fun n => n + 3) 10
#check @List.length
```

```text
twice {α : Type} (f : α → α) (a : α) : α
@twice : {α : Type} → (α → α) → α → α
16
16
@List.length : {α : Type u_1} → List α → ℕ
```

`@` işareti örtük argümanları kapatır, böylece onları elle verirsiniz. `@twice` tipi bir bağımlı fonksiyon tipidir: ilk argümanı bir tiptir ve diğer argümanların tipleri ona bağlıdır.

Mathlib örtük argümanları her yerde kullanır. `add_comm` lemması her değişmeli toplamsal yapıda geçerlidir ve yapıyı hiçbir zaman adlandırmazsınız: `add_comm a b` yazarsınız ve Lean tipi `a`'dan bulur. Köşeli parantezle yazılan üçüncü tür argümanı, örneğin `[Add α]`, ne siz doldurursunuz ne de birleştirme: onu bir *tip sınıfı örneği* araması doldurur. Bölüm 4 bunu açıklar.

::: check chk:typ-dependent
1. `Fin.last n` terimi, `Fin (n + 1)` tipinin en büyük terimidir. `fun (n : ℕ) => Fin.last n` fonksiyonunun tipi nedir? Bu bir bağımlı fonksiyon tipi midir?
2. `∀ x : ℝ, 0 ≤ x ^ 2` ifadesini okla yazılmış bir bağımlı fonksiyon tipi olarak yazın.
3. `@twice ℕ (fun n => n + 3) 10` ifadesinde ilk argüman nedir ve `twice (fun n => n + 3) 10` ifadesi neden ona ihtiyaç duymaz?
:::
