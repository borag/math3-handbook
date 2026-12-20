---
title: Lean'de niceleyiciler
source: content/F2-logic/06-first-order-deduction/08-fnd-lean.md
source_hash: "f4a4f40b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Niceleyici kuralları taktik olarak {#sec:fnd-lean-link link=F4}

Bu kısım bölümü F4'e bağlar ve kitabın geri kalanı ona dayanmaz. Lean'de bir `α` tipi hakkındaki bir $\forall x \, P(x)$ önermesi, `∀ x : α, P x` [[dependent-function-type|bağımlı fonksiyon tipidir]] (@def:typ-dependent-function-type): bir ispat, bir `x` elemanı alıp `P x` için bir ispat döndüren fonksiyondur. `∃ x, P x` için bir ispat, bir eleman ile o eleman için bir ispattan oluşan çifttir. Bu bölümdeki kurallar, Bölüm 3'ün Lean kısmında olduğu gibi, böyle terimleri kurmanın yolları olur. Tablo her kural için terimi (@def:tac-term-proof) ve taktiği (@def:tac-tactic-proof) verir.

| Kural | Lean terimi | Lean taktiği |
| --- | --- | --- |
| ${\forall}\mathrm{I}$ | `fun x => ...` | `intro x` |
| ${\forall}\mathrm{E}$ | `h : ∀ x, P x` için `h t` | `exact h t`, `specialize h t` |
| ${\exists}\mathrm{I}$ | `hp : P t` için `⟨t, hp⟩` | `exact ⟨t, hp⟩`, `use t` (Mathlib) |
| ${\exists}\mathrm{E}$ | `Exists.elim h fun x hx => ...` | `obtain ⟨x, hx⟩ := h` |
| ${=}\mathrm{I}$ | `rfl` | `rfl` |
| ${=}\mathrm{E}$ | `h : t = u` için `h ▸ hp` | `rw [h]` |

@fig:fnd-opening içindeki resimdeki türetim ile @prop:fnd-exchange önermesinin türetimi aşağıdadır; birincisi terim olarak, ikincisi taktik ispatı olarak:

```lean
theorem forall_and_left' (α : Type) (P Q : α → Prop) : (∀ x, P x ∧ Q x) → ∀ x, P x :=
  fun h1 x => (h1 x).left

theorem exchange (α : Type) (R : α → α → Prop) : (∃ x, ∀ y, R x y) → ∀ y, ∃ x, R x y := by
  intro h y
  obtain ⟨x, hx⟩ := h
  exact ⟨x, hx y⟩
```

İlk terimde `fun h1`, 1 etiketiyle ${\to}\mathrm{I}$ kuralıdır, `fun x` ${\forall}\mathrm{I}$ kuralıdır, `h1 x` $x$ terimiyle ${\forall}\mathrm{E}$ kuralıdır ve `.left` ${\wedge}\mathrm{E}$ kuralıdır. İkinci ispatta `intro h y` ${\to}\mathrm{I}$ ve ${\forall}\mathrm{I}$ kurallarını verir, `obtain` ${\exists}\mathrm{E}$ kuralıdır, `hx y` ${\forall}\mathrm{E}$ kuralıdır ve çift ${\exists}\mathrm{I}$ kuralıdır. `#print axioms` komutu, iki ispatın da hiçbir aksiyoma dayanmadığını bildirir.

## Lean'de neden özdeğişken testi yok

Lean bu ispatları, özdeğişken koşulu için ayrı bir test yapmadan denetler, çünkü koşul terimlerin kurulma biçiminden dolayı zaten sağlanır. Her terim bir bağlamda, yani kapsamdaki değişkenlerin ve hipotezlerin bir listesinde kurulur. `fun x => b` terimi, `b` bağlamına yeni bir `x` değişkeni ekler. Bağlamda daha önce bulunan hipotezler `x` var olmadan önce kurulmuştur, bu yüzden ondan söz edemezler: açık bir varsayımda $x$ serbest olamaz. Bağlamda `x` adlı bir değişken zaten varsa yeni olan, aynı adı taşıyan farklı bir değişkendir ve Lean eskisini `x✝` olarak gösterir.

${\exists}\mathrm{E}$ için `Exists.elim` fonksiyonunun tipi `(∃ x, p x) → (∀ a, p a → b) → b` biçimindedir. `b` hedefi, `a` tanığı var olmadan önce belirlenir, bu yüzden `b` ondan söz edemez. Bu, $x$'in $\psi$ içinde serbest olmaması koşuludur. Tanığı dışarı kaçırmaya çalışan bir taktik ispatı hata verir, çünkü `obtain` tanığı yalnızca o anki hedefin geri kalanı için getirir.

## Lean'de içici formülü

@prop:fnd-drinker önermesindeki içici formülü, hesabımızda yerleşik olan iki şeye ihtiyaç duyar. Bir Lean tipi boş olabilir ve boş tip için formül yanlıştır, bu yüzden önerme `[Nonempty α]` varsayar. İspat klasiktir ve `Classical.not_forall`, Lean'in kendi mantığı için @prop:fnd-quantifier-negation önermesinin 1. maddesidir:

```lean
theorem drinker (α : Type) [Nonempty α] (D : α → Prop) : ∃ x, D x → ∀ y, D y := by
  by_cases h : ∀ y, D y
  · obtain ⟨a⟩ := ‹Nonempty α›
    exact ⟨a, fun _ => h⟩
  · obtain ⟨y, hy⟩ := Classical.not_forall.mp h
    exact ⟨y, fun hd => absurd hd hy⟩
```

`by_cases` komutunun iki durumu @fig:fnd-drinker içindeki iki ağaçtır ve `#print axioms drinker` komutu `Classical.choice` aksiyomunu listeler. Bunlar, Bölüm 3'ün Lean kısmında olduğu gibi, bu bölümün formülleri hakkında değil Lean'in önermeleri hakkında teoremlerdir. Bir formülün bizim hesabımızda türetilebilir olduğunu Lean'de ispatlamak için hesabın formüller üzerinde tümevarımsal bir tanım olarak verilmesi gerekir ve F4 bunu vermez.
