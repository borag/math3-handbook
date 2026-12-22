---
title: "Programlarda monadlar"
source: content/F6-category-theory/08-monads/07-mnd-programs.md
source_hash: "216b809b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Moggi, bir monadın Kleisli kategorisinin yan etkili programların bir modeli olduğunu gördü [@moggi1991]. $X$'ten bir girdi alan ve başarısız olabilen, seçim yapabilen ya da bir durumu değiştirebilen bir program, bir $X \to T(Y)$ morfizmasıdır. Bir programı ötekinden sonra çalıştırmak Kleisli bileşkesidir. Wadler bu düşünceyi bir fonksiyonel programlama tarzına dönüştürdü [@wadler1995].

## Kleisli morfizması olarak programlar

Bir $k \colon X \to T(Y)$ Kleisli morfizmasını bir program olarak, bir $m \in T(X)$ elemanını da $X$'te değerler üreten bir hesaplama olarak yazalım. Programlama dilleri, $m \gg\!= k$ diye yazılan bind işlemini kullanır:
$$ m \gg\!= k = \mu_Y(T(k)(m)) , \qquad \mathrm{return} = \eta . $$
Demek ki $g \circ_T f$, $x$'i $f(x) \gg\!= g$'ye gönderir. Kleisli kategorisinin yasaları bind için üç kurala dönüşür:
$$ \mathrm{return}(a) \gg\!= k = k(a) , \qquad m \gg\!= \mathrm{return} = m , \qquad (m \gg\!= k) \gg\!= h = m \gg\!= (x \mapsto k(x) \gg\!= h) . $$
Bu tarzda yazılmış bir program $\mu$'den hiç söz etmez. Tersine, bind ve return monadı belirler: $T(f)(m) = m \gg\!= (\eta \circ f)$ ve $\mu_X(M) = M \gg\!= 1_{T(X)}$. Üç örnek verelim.

1. *Belki.* $0$'a bölmede başarısız olan bir bölme, bir $\mathbb{N} \times \mathbb{N} \to \mathbb{N} + 1$ fonksiyonudur. Bind ilk başarısızlıkta durur. Bu, programlar dilinde @prop:mnd-maybe-partial önermesidir.
2. *Listeler.* Bütün cevapları döndüren bir program, bir $X \to Y^\ast$ fonksiyonudur. Bind sonraki programı her cevap üzerinde çalıştırır ve sonuçları art arda yazar.
3. *Durum.* Durumlardan oluşan bir $S$ kümesi sabitleyelim. Bir durumu okuyan ve yazan bir program, bir $X \to (Y \times S)^S$ fonksiyonudur. Sonraki alt başlık bu monadı betimler.

## Durum monadı

@prop:adj-exponential gereğince $\mathsf{Set}$ üzerinde $- \times S$, $(-)^S$'nin sol eşleniğidir. @thm:mnd-from-adjunction gereğince $T(X) = (X \times S)^S$ bir monaddır. Birim $x$'i, durumu koruyan $s \mapsto (x, s)$ fonksiyonuna gönderir. Kobirim bir fonksiyonun bir durumdaki değerini hesaplar, bu yüzden $\mu_X$, $p \colon S \to T(X) \times S$'yi $s \mapsto p_1(s)(p_2(s))$ fonksiyonuna gönderir: $p$'yi çalıştırın, sonra döndürdüğü programı yeni durum üzerinde çalıştırın. `monad` paketi bu monadı Go fonksiyonlarıyla yazar.

```go file=examples/F6/monad/monad.go region=state
// State is a program that reads a state of type S and returns a value of
// type A and a new state.
type State[S, A any] func(S) (A, S)

// Return is the unit: it returns a and keeps the state.
func Return[S, A any](a A) State[S, A] {
    return func(s S) (A, S) { return a, s }
}

// Bind runs p, then runs k on its value: the Kleisli composite.
func Bind[S, A, B any](p State[S, A], k func(A) State[S, B]) State[S, B] {
    return func(s S) (B, S) {
        a, s1 := p(s)
        return k(a)(s1)
    }
}

// Tick returns the counter and adds one to it.
func Tick() State[int, int] {
    return func(n int) (int, int) { return n, n + 1 }
}
```

`Label` fonksiyonu, bir listenin üyelerini `Tick` ile numaralandırır. $5$ durumundan başlayarak $[a, b, c]$ listesini $[5{:}a, 6{:}b, 7{:}c]$ olarak etiketler ve geriye $8$ durumunu bırakır. Test bunu kontrol eder, ayrıca $0$'dan başlayan iki Tick'in $1$ döndürdüğünü ve durumun $2$ olduğunu kontrol eder.

Programlamanın üç monadı daha şunlardır. Bir $M$ monoidi için $M \times -$ yazıcı monadı, @def:mnd-monad ardındaki üçüncü örnektir ve bir günlük tutar. $X \mapsto X^R$ okuyucu monadı, her programa sabit bir $r \in R$ ortamı aktarır. $X \mapsto R^{(R^X)}$ devam monadı, $R^{(-)} \colon \mathsf{Set} \to \mathsf{Set}^{\mathrm{op}}$ ile karşıtı arasındaki eşleniklikten gelir.

## Lean'de monadlar {#sec:mnd-link-f4 link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona dayanmaz. Lean'de `Monad`, `m : Type → Type` fonksiyonları için bir [[type-class|tip sınıfıdır]] (F4, @def:cls-type-class). Bu sınıfta $\eta$ olan `pure` ve `>>=` diye yazılan `bind` vardır. `do` gösterimi, bir bind zincirini yazmanın bir yoludur: her `let x ← e` satırı `e`'yi bloğun geri kalanına bağlar. `Option` belki monadıdır. `List` liste monadıdır ve `Monad` örneği Mathlib'de, `Mathlib.Data.List.Monad` içindedir.

```lean
def safeDiv (a b : Nat) : Option Nat :=
  if b = 0 then none else some (a / b)

def twoSteps (a b c : Nat) : Option Nat := do
  let x ← safeDiv a b
  let y ← safeDiv x c
  pure (x + y)

example : twoSteps 100 5 2 = some 30 := rfl
example : twoSteps 100 0 2 = none := rfl
example : ([1, 2] >>= fun x => [x, 10 * x]) = [1, 10, 2, 20] := rfl
```

Durum monadı `StateM S`'dir; durumu okumak ve yazmak için `get` ve `set` vardır. Go paketinin etiketleme programı şu biçimi alır.

```lean
def tick : StateM Nat Nat := do
  let n ← get
  set (n + 1)
  pure n

def label : List String → StateM Nat (List (Nat × String))
  | [] => pure []
  | x :: xs => do
    let n ← tick
    let rest ← label xs
    pure ((n, x) :: rest)

example : (label ["a", "b", "c"]).run' 5 = [(5, "a"), (6, "b"), (7, "c")] := rfl
```

`Monad` sınıfı yasaları içermez. `LawfulMonad` sınıfı onları ekler ve bind için üç kural `pure_bind`, `bind_pure` ve `bind_assoc` teoremleridir. `Option` ve `List` için olan [[instance|örnekler]] örnek arama ile bulunur, ikincisi `import Mathlib.Data.List.Monad` satırından sonra bulunur. Kleisli bileşkesi `>=>` işlecidir.

```lean
example {m : Type → Type} [Monad m] [LawfulMonad m] {α β γ : Type}
    (x : m α) (f : α → m β) (g : β → m γ) :
    (x >>= f >>= g) = (x >>= fun a => f a >>= g) :=
  bind_assoc x f g

example : (safeDiv 100 >=> fun x => safeDiv x 2) 5 = some 10 := rfl
```

Lean'deki bir `Monad`, tipler kategorisi üzerinde, bind biçimiyle verilmiş bir monaddır. Mathlib onu `CategoryTheory.ofTypeMonad` ile @def:mnd-monad anlamında bir monada çevirir ve `kleisliCatEquivKleisli` iki Kleisli kategorisini özdeşleştirir.

::: check chk:mnd-programs
1. Liste monadı için $T(f)$'yi bind ve return ile yazın ve $f(x) = x + 1$ için $[1, 2]$ üzerinde hesaplayın.
2. $S = \mathbb{N}$ olan durum monadı için $\mathrm{Tick} \gg\!= (n \mapsto \mathrm{Tick})$, $3$ durumundan başlayınca ne döndürür ve yeni durum nedir?
3. Lean'in `Option` monadında `twoSteps 7 2 0`'ı hesaplayın.
:::
