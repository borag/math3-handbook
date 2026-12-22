---
title: Fonksiyonlar
source: content/F4-formal-mathematics/02-terms-and-types/02-typ-functions.md
source_hash: "e7f7823c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de $A$ kümesinden $B$ kümesine bir fonksiyon, bir ikililer kümesiydi: $A \times B$'nin, $A$'nın her elemanı için tek bir ikili içeren bir alt kümesi (@def:function). Lean'de fonksiyon kendine özgü türden bir terimdir ve kendine özgü türden bir tipi vardır. Bu kısım fonksiyonları nasıl yazacağınızı, nasıl uygulayacağınızı ve tiplerini nasıl okuyacağınızı gösteriyor.

## Fonksiyon tipleri

::: definition def:typ-function-type (Fonksiyon tipi) {lean="none: the arrow is a primitive of the type theory"}
$\alpha$ ve $\beta$ tipleri için $\alpha \to \beta$ **fonksiyon tipi** (function type), $\alpha$'dan $\beta$'ya giden fonksiyonların tipidir. $f : \alpha \to \beta$ ve $a : \alpha$ ise $f\,a$ uygulaması $\beta$ tipindedir.
:::

Lean, `f`'nin `a`'ya uygulanmasını `f a` diye yazar: arada bir boşluk vardır, parantez yoktur. Parantez yalnızca gruplar: `f (a + 1)`, `f`'yi `a + 1`'e uygular, `f a + 1` ise `f a`'ya $1$ ekler.

Fonksiyon `fun` ile yazılır. `fun x => x ^ 2 + 1` terimi, `x`'i $x^2 + 1$'e gönderen fonksiyondur. Bu bir **lambda soyutlaması**dır (lambda abstraction): `x` değişkenini içeren `x ^ 2 + 1` terimiyle bir fonksiyon oluşturur. (Ad, Church'ün $\lambda x.\, x^2 + 1$ gösteriminden gelir [@church1940].) Lean `fun x => ...` yazdırır ve editör `=>` yerine `↦` kabul eder.

```lean
#check fun (x : ℕ) => x ^ 2 + 1
#eval (fun (x : ℕ) => x ^ 2 + 1) 3
def sq1 (x : ℕ) : ℕ := x ^ 2 + 1
#check sq1
#print sq1
```

```text
fun x => x ^ 2 + 1 : ℕ → ℕ
10
sq1 (x : ℕ) : ℕ
def sq1 : ℕ → ℕ :=
fun x => x ^ 2 + 1
```

`def sq1 (x : ℕ) : ℕ := ...` komutu, `def sq1 : ℕ → ℕ := fun x => ...` yazmanın kısa yoludur ve `#print` uzun yolu gösterir. `x` değişkeni bağlıdır: $\sum_i a_i$ ile $\sum_j a_j$ aynı toplam olduğu gibi, `fun x => x ^ 2 + 1` ile `fun y => y ^ 2 + 1` de aynı fonksiyondur.

## İki argümanlı fonksiyonlar

İki argümanlı bir fonksiyon birinci argümanı alır ve ikinci argümanı alan bir fonksiyon döndürür. Bu yüzden `ℕ` üzerindeki toplamanın tipi `ℕ → ℕ → ℕ`'dir. Lean bunu `ℕ → (ℕ → ℕ)` diye okur: ok sağa doğru gruplanır. Çok argümanlı fonksiyonları böyle yazmaya, Haskell Curry'nin adıyla *körleme* denir. @fig:typ-function-arrow bunu çiziyor.

::: figure fig:typ-function-arrow {fig=f4-typ-function-arrow width=1.0}
İç içe kutular olarak `ℕ → ℕ → ℕ` tipi. `Nat.add` fonksiyonu `3`'ü alır ve `ℕ → ℕ` tipindeki `Nat.add 3` fonksiyonunu döndürür. Bu fonksiyon `4`'ü alır ve `7` döndürür. Yani `Nat.add 3 4`, `(Nat.add 3) 4`'tür.
:::

Uygulama, okun tersine, sola doğru gruplanır: `Nat.add 3 4`, `(Nat.add 3) 4`'tür. İki kuraldan her biri ötekini okumayı kolaylaştırır. İki argümanlı bir fonksiyon bir argüman alıp ikincisini bekleyebilir.

```lean
#check Nat.add
#check Nat.add 3
#eval Nat.add 3 4
#eval List.map (Nat.add 10) [1, 2, 3]
```

```text
Nat.add : ℕ → ℕ → ℕ
Nat.add 3 : ℕ → ℕ
7
[11, 12, 13]
```

Son satır `Nat.add 10` fonksiyonunu `List.map`'e verir. `List.map` onu listenin her elemanına uygular. Fonksiyon, her terim gibi bir terimdir, bu yüzden hem argüman hem sonuç olabilir.

## Bileşke ve hesaplama

F1'deki $g \circ f$ bileşkesi, Lean'de `g ∘ f` biçimindedir (`\circ` yazın). O da bir fonksiyondur ve `fun x => g (f x)` ile tanımlanır.

```lean
#eval ((fun (x : ℕ) => x + 1) ∘ (fun x => 2 * x)) 5
#reduce fun (f g : ℕ → ℕ) => g ∘ f
```

```text
11
fun f g x => g (f x)
```

`#eval` komutu bir terimi program olarak çalıştırır ve değeri yazdırır. `#reduce` komutu terimle mantığın kurallarına göre hesap yapar ve sonucu terim olarak yazdırır. Ana kural *beta indirgemesidir*: `(fun x => t) a` uygulaması, `x`'in yerine `a` konmuş `t`'ye indirgenir. Burada `#reduce`, `∘` işaretini açar ve uygulamayı indirger. `f` ile `g`'yi bilmediği için `fun f g x => g (f x)` terimine gelince durur. İki komut sayılarda aynı sonucu verir. Sonuca nasıl vardıkları farklıdır ve mantığın içindeki hesaplamaya @sec:typ-defeq geri döner.

::: example ex:typ-two-ways (İki argümanlı bir fonksiyon, iki kez yazılmış)
$a$ ve $b$'yi $a^2 + b$'ye götüren fonksiyon, iki değişkenle ya da iç içe `fun` ile yazılabilir.

```lean
def f2 (a b : ℕ) : ℕ := a ^ 2 + b
def f2' : ℕ → ℕ → ℕ := fun a => fun b => a ^ 2 + b
example : f2 = f2' := rfl
example : f2 3 = fun b => 9 + b := rfl
```

Üçüncü satır, iki tanımın aynı fonksiyonu verdiğini söyler ve `rfl` ikisini de açarak bunu ispatlar. Dördüncü satır `f2`'yi bir argümana uygular ve `b`'nin bir fonksiyonunu elde eder.
:::

Lean'deki çoğu fonksiyon değerlerini hesaplar ve `#eval` onları program olarak çalıştırır. Mathlib'de hiçbir programın hesaplamadığı fonksiyonlar da vardır: bir tabanın seçimi ya da bir dizinin limiti gibi. Bunlar bir aksiyomla kurulur ve Lean, onu kullanan tanımları `noncomputable` sözcüğüyle işaretler. Aksiyomlara Bölüm 3 geri döner.

::: check chk:typ-functions
1. `fun (x : ℕ) (b : Bool) => if b then x else 0` teriminin tipi nedir?
2. Lean `f a b + c` ifadesini nasıl okur, `α → β → γ` ifadesini nasıl okur?
3. `#reduce (fun (f : ℕ → ℕ) => f (f 1)) (fun x => x + 3)` ne yazdırır?
:::
