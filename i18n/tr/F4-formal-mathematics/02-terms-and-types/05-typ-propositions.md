---
title: Tip olarak önermeler
source: content/F4-formal-mathematics/02-terms-and-types/05-typ-propositions.md
source_hash: "d8b58ae7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir önerme `Prop` içindeki bir tiptir ve bir ispat, o tipin bir terimidir. Bu kısım mantığın her bağlacını bu gözle okur. Böylece mantığın kuralları terim kurma kurallarına, bir ispatın kontrolü de bir tipin kontrolüne dönüşür.

## Koşullu önerme bir fonksiyon tipidir

$p \to q$ önermesinin bir ispatı, $p$'nin bir ispatını $q$'nun bir ispatına çevirir. Lean'de bu bir fonksiyondur ve `p → q` önermesi, `p`'den `q`'ya giden fonksiyon tipidir. İspatı kullanmak için onu uygulayın, bir ispat kurmak için bir `fun` yazın.

```lean
example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp
example (p q r : Prop) : (p → q) → (q → r) → p → r :=
  fun hpq hqr hp => hqr (hpq hp)
```

İlk satır modus ponens'tir: `hpq hp` uygulaması `q` tipindedir. İkinci satır koşullu önermenin zincir kuralıdır ve ispatı iki fonksiyonun bileşkesidir. Burada ok hem “gerektirir” hem “fonksiyon” anlamına gelir ve Lean bu ikisini birbirinden ayırmaz.

::: definition def:typ-propositions-as-types (Tip olarak önermeler) {lean="none: a way to read the logic of Lean, not a declaration"}
Her $p$ önermesinin bir tip, $p$'nin bir ispatının da $p$ tipinde bir terim olduğu okumaya **tip olarak önermeler** (propositions as types) denir. Bir önerme, tipinin bir terimi varsa doğrudur. $p \to$ `False` tipinde bir terimi varsa yanlıştır. $p$'nin bir ispatını kontrol etmek, bir terimin $p$ tipinde olduğunu kontrol etmektir.
:::

Bu okumaya Curry-Howard karşılığı da denir. Curry bunu 1930'larda koşullu önermenin aksiyomları için gördü. Howard ise 1969 tarihli bir el yazmasında bunu bütün sezgici mantık için ortaya koydu [@howard1980]. Lean'de bu, iki sistem arasında bir karşılık değildir: tek bir sistem vardır ve mantık onun bir parçasıdır.

## Bağlaçlar

Her bağlaç bir tiptir. Onun bir terimini kurmak için kurallar (*giriş*) ve bir terimini kullanmak için kurallar (*eleme*) vardır. @fig:typ-connectives-table bunları listeler.

::: figure fig:typ-connectives-table {fig=f4-typ-connectives-table width=1.0}
Tip olarak bağlaçlar. Tablo her bağlaç için Lean biçimini, onu ispatlayan bir terimi (giriş) ve onun bir ispatını kullanmanın bir yolunu (eleme) verir. Koşullu önerme ve `∀` fonksiyon tipleridir, `∧` ise ikililerin tipidir. `∨` tipinin iki kurucusu vardır ve `False` tipinin hiç terimi yoktur. `¬p` tipi `p → False`'tur, `∃` ise bir tanık ile bir ispattan oluşan ikililerin tipidir.
:::

$p \wedge q$'nun bir ispatı, $p$'nin bir ispatı ile $q$'nun bir ispatından oluşan bir ikilidir. Onu `And.intro hp hq` ile ya da `⟨hp, hq⟩` parantezleriyle kurarsınız, `h.1` ve `h.2` ile de parçalarına ayırırsınız.

```lean
#check @And.intro
example (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

```text
@And.intro : ∀ {a b : Prop}, a → b → a ∧ b
```

$p \vee q$'nun bir ispatı, “sol” etiketli bir $p$ ispatıdır ya da “sağ” etiketli bir $q$ ispatıdır: `Or.inl hp` ya da `Or.inr hq`. Onu kullanmak için her durumda hedefin bir ispatını verirsiniz. Bu, F1'deki durumlara ayırarak ispat olan `Or.elim` kuralıdır.

```lean
#check @Or.elim
example (p q : Prop) (h : p ∨ q) : q ∨ p :=
  h.elim (fun hp => Or.inr hp) (fun hq => Or.inl hq)
```

```text
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
```

`False` önermesi hiç terimi olmayan bir tiptir, bu yüzden ispatı yoktur. `False`'un bir ispatından her şey çıkar: `False.elim h`, istediğiniz her tipte bir terimdir. Değilleme yeni bir bağlaç değildir. `¬p` önermesi `p → False` olarak tanımlanır, yani $p$'nin bir ispatını `False`'un bir ispatına çeviren bir fonksiyondur.

```lean
#print Not
example (p : Prop) (hp : p) : ¬¬p := fun hnp => hnp hp
example (p q : Prop) (hp : p) (hnp : ¬p) : q := (hnp hp).elim
example (p q : Prop) : p ∧ q ↔ q ∧ p :=
  ⟨fun h => ⟨h.2, h.1⟩, fun h => ⟨h.2, h.1⟩⟩
```

```text
@[implicit_reducible] def Not : Prop → Prop :=
fun a => a → False
```

`@[implicit_reducible]` etiketi Lean'in tanımı ne kadar kolay açacağını belirler ve anlamını değiştirmez. $p$'den $\neg\neg p$'nin ispatı, $\neg p$'nin bir `hnp` ispatını alır ve onu `hp`'ye uygular. Karşıtı olan $\neg\neg p \to p$'nin bu kısmın kurallarıyla bir ispatı yoktur, çünkü `False`'a giden bir fonksiyon, dışarı alınacak bir $p$ ispatı içermez. Lean bunu, seçim aksiyomundan çıkan `Classical.em` ile, yani üçüncü hâlin olmazlığı ile ispatlar (Bölüm 3). `p ↔ q` denkliği, iki koşullu önermeden oluşan bir ikilidir.

$\exists x, P\,x$'in bir ispatı, bir $a$ tanığı ile $P\,a$'nın bir ispatından oluşan bir ikilidir. Birini kullanmak için tanığı ve ispatı ikiliden `match` ile ya da bir taktik ispatında `obtain` ile çıkarırsınız.

```lean
example : ∃ n : ℕ, n + n = 6 := ⟨3, rfl⟩
example (P : ℕ → Prop) (h : ∃ n, P n ∧ P (n + 1)) : ∃ n, P n :=
  match h with
  | ⟨n, hn, _⟩ => ⟨n, hn⟩
```

Son bağlaç `∀`'dır. `∀ x, P x` önermesinin bir ispatı bir bağımlı fonksiyondur (@sec:typ-dependent) ve onu uygulayarak kullanırsınız.

## Taktikler terim kurar

F1'deki taktik ispatları da terim kurar. Her taktik bir terimin bir parçasını ekler ve sonunda Lean bütün terimi önermeye karşı kontrol eder. `#print` komutu terimi gösterir.

```lean
theorem F4.and_swap (p q : Prop) (h : p ∧ q) : q ∧ p := by
  constructor
  · exact h.2
  · exact h.1

#print F4.and_swap
```

```text
theorem F4.and_swap : ∀ (p q : Prop), p ∧ q → q ∧ p :=
fun p q h => ⟨h.right, h.left⟩
```

`constructor` taktiği `And.intro`'yu seçti ve her `exact` bir argümanı doldurdu. Bölüm 3 taktikleri bu açıdan inceler.

## İspat ilgisizliği

`Type` içindeki bir tipin birçok farklı terimi olabilir ve farklar önemlidir: `2 : ℕ` ile `3 : ℕ` aynı sayı değildir. Bir önermenin de birçok ispatı olabilir, ama Lean'de hepsi eşittir. Buna **ispat ilgisizliği** (proof irrelevance) denir: `p : Prop` için herhangi iki `h₁ h₂ : p` terimi eşittir.

::: proposition prop:typ-proof-irrelevance (İspat ilgisizliği)
Her `p : Prop` ve her `h₁ h₂ : p` için `h₁ = h₂`.
:::

::: proof
İspat `rfl`'dir. Çekirdek, aynı önermenin herhangi iki ispatını aynı terim sayar, bu yüzden eşitlik tanım gereği sağlanır.

```lean
example (p : Prop) (h₁ h₂ : p) : h₁ = h₂ := rfl
#check @proof_irrel
```

```text
@proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂
```
:::

::: lean prop:typ-proof-irrelevance
:::

Bu kuralın bir işe yaradığı yer var. `Fin 3` tipinin terimleri, bir sayı ile onun 3'ten küçük olduğunun bir ispatından oluşan ikililerdir. İspat ilgisizliği sayesinde, ispatlar ne olursa olsun, sayıları eşit olan iki ikili eşittir. Bu kural olmasaydı `Fin 3` tipinin üçten fazla terimi olabilirdi.

## Bir tip denetleyicisi

Bir ispatı kontrol etmek, bir terimin tipini hesaplamak ve onu önermeyle karşılaştırmaktır. Değişkenlerden, `fun`'dan ve uygulamadan kurulan terimler için hesap, her biçim için bir tane olmak üzere üç kuralı izler. Bir *bağlam* $\Gamma$, kapsamdaki değişkenleri tipleriyle birlikte listeler.

::: algorithm alg:typ-type-check (Basit terimlerin tip kontrolü)
1. girdi: bir $\Gamma$ bağlamı ve bir $t$ terimi
2. $t$ bir $x$ değişkeniyse $x$'in $\Gamma$ içindeki tipini döndürün; $x$, $\Gamma$ içinde yoksa başarısız olun
3. $t$ `fun (x : A) => b` ise
4. | $b$'yi, $x : A$ eklenmiş $\Gamma$ içinde kontrol edin ve tipini $B$ olarak alın
5. | $A \to B$ döndürün
6. $t$ bir $f\,u$ uygulamasıysa
7. | $f$'yi kontrol edin ve tipini $F$ olarak alın; $u$'yu kontrol edin ve tipini $A$ olarak alın
8. | $F$, bu $A$ için $A \to B$ ise $B$ döndürün; değilse başarısız olun
:::

`examples/F4/stlc` programı bunu Go ile yapar. Tipler basittir: $p, q, r, \dots$ temel tipleri, ok, $\times$ çarpımı ve $+$ toplamı. İkililer, izdüşümler, `inl`, `inr` ve `case` için de aynı biçimde kurallar vardır. Yukarıdaki üç kural şu satırlardır.

```go file=examples/F4/stlc/stlc.go region=fun-app
case "var": // a variable has the type that the context gives it
    if a, ok := g[t.Name]; ok {
        return a, nil
    }
    return nil, fmt.Errorf("unknown variable %s", t.Name)
case "fun": // fun (x : A) => body has type A -> B if body : B when x : A
    b, err := Check(g.with(t.Name, t.Ann), t.A)
    if err != nil {
        return nil, err
    }
    return Arrow(t.Ann, b), nil
case "app": // f u has type B if f : A -> B and u : A
    f, err := Check(g, t.A)
    if err != nil {
        return nil, err
    }
    u, err := Check(g, t.B)
    if err != nil {
        return nil, err
    }
    if f.Kind != "->" {
        return nil, fmt.Errorf("%s is not a function type", f)
    }
    if !Equal(f.Left, u) {
        return nil, fmt.Errorf("argument has type %s but %s is expected", u, f.Left)
    }
    return f.Right, nil
```

Temel tipleri önerme olarak okuyun, o zaman denetleyici $\to$, $\wedge$ ve $\vee$ mantığındaki ispatları kontrol eder. `fun (x : p) => fun (y : q) => x` terimi $p \to q \to p$ tipini alır, bu yüzden o totolojinin bir ispatıdır. Programın testleri bu türden beş ispatı ve her biri bir iletiyle reddedilen beş yanlış terimi kontrol eder. Lean'in çekirdeği aynı işi, daha çok terim biçimi, evrenler ve tümevarımsal tiplerle yapar. Çekirdeğin neyi kontrol ettiğini Bölüm 3 anlatır.

::: check chk:typ-propositions
1. `(p → q) → ¬q → ¬p` tipinde bir terim verin.
2. `fun (h : p ∧ q) => h.1` teriminin tipi nedir?
3. `Prop` içindeki hiçbir terim, bir önermenin iki ispatını neden birbirinden ayıramaz?
:::
