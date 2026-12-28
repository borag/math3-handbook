---
title: "Impredikatiflik"
source: content/F7-type-theory/05-system-f/05-sysf-impredicative.md
source_hash: "0a9ddc8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tanım, tanımladığı nesneyi içeren bir topluluk üzerinde niceleme yapıyorsa impredikatiftir. Russell ve Poincaré bu tür tanımları paradoksların kaynağı olarak gördü ve Russell'ın dallanmış tip teorisi bunları yasaklar. $\forall X.X \to X$ tipi impredikatiftir: $X$ bütün tipler üzerinde değişir ve $\forall X.X \to X$ da bu tiplerden biridir. Bu yüzden F sistemi $\mathrm{id}\,[\forall X.X \to X]$ örneğine izin verir ve $\mathrm{id}\,[\forall X.X \to X]\,\mathrm{id}$, $\mathrm{id}$'nin tipinde bir terimdir.

@sec:sysf-encodings kısmındaki kodlamalar buna dayanır. Öncel, $\mathrm{Nat} = \forall X.(X \to X) \to X \to X$ tipinin elemanı olan $\overline{n}$ sayısını, $\mathrm{Nat}$ tipini içeren $\mathrm{Nat} \times \mathrm{Nat}$ tipinde kullanır. $\forall X$'in yalnızca tanımladığı tipten daha küçük tipler üzerinde değiştiği predikatif bir sistem bu örneği yasaklar. Aynı özellik normalleşmeyi de zorlaştırır. Bölüm 2'deki Tait yöntemi, bir tipin indirgenebilir terimlerini parçalarının indirgenebilir terimlerinden tanımlar. Ama $\forall X.A$ tipinin parçaları, bütün $A[X := B]$ örnekleridir ve bunların bir kısmı $\forall X.A$'dan daha büyüktür. Girard'ın bunu nasıl aştığını Bölüm 6 gösterir.

## Kümelerde model yoktur

Basit tipli λ-hesabında bir tip bir küme olarak okunabilir: bir atom herhangi bir küme, $A \to B$ ise $A$'nın kümesinden $B$'nin kümesine giden bütün fonksiyonların kümesi olur. O zaman bir terim bir fonksiyondur ve β-eşit terimler aynı fonksiyondur. F sistemi için bu okuma başarısız olur.

::: theorem thm:sysf-reynolds (Reynolds) {lean="none: the statement is about models of System F in classical set theory, which are not defined in Lean"}
Klasik küme teorisinde bir F sistemi modeli, serbest değişkenler kümelere ve elemanlara gönderildiğinde her tipe bir küme ve her terime bu kümenin bir elemanını versin. Modelin şu özellikleri olsun:

1. bir tip değişkeni, gönderildiği kümeyi verir ve $A \to B$, $A$'nın kümesinden $B$'nin kümesine giden bütün fonksiyonların kümesini verir;
2. $\forall X.A$'nın kümesinin bir elemanı, $X$'in gönderildiği her küme için $A$'nın kümesinin bir elemanını verir ve bunlarla belirlenir;
3. $A[X := B]$, $X$ değişkeni $B$'nin kümesine gönderilmiş hâlde $A$'nın kümesini verir;
4. $M\,N$, $M$'nin fonksiyonunun $N$'nin elemanına uygulanmasını verir, $M\,[B]$, $M$'nin elemanının $B$'nin kümesindeki değerini verir ve β-eşit terimler aynı elemanı verir.

O zaman $\mathrm{true}$ ve $\mathrm{false}$ aynı elemanı verir.
:::

Teoremi ispatsız veriyoruz [@reynolds1984]. İspat, $F(X) = (X \to \mathrm{Bool}) \to \mathrm{Bool}$ olmak üzere $T = \forall X.(F(X) \to X) \to X$ tipini alır. Böyle bir modelde $T$'nin kümesi, kendi alt kümelerinin bütün kümelerinin kümesinin bir kopyasını içerirdi ve Cantor teoremi buna izin vermez.

## Lean'de impredikatiflik

Lean'de impredikatiflik tek bir yerde vardır: önermelerin tipi `Prop`. Bir önerme bütün önermeler üzerinde niceleme yapabilir. `Type` içindeki bütün tipler üzerinde niceleme yapan bir tip ise F4'te evrenler için açıklandığı gibi (@def:typ-universe) bir üst evrende yaşar:

```lean
#check (∀ p : Prop, p)        -- ∀ (p : Prop), p : Prop
#check (∀ α : Type, α → α)    -- (α : Type) → α → α : Type 1

theorem pid : ∀ p : Prop, p → p := fun _ h => h
example : ∀ p : Prop, p → p := pid (∀ p : Prop, p → p) pid

def tid : ∀ α : Type, α → α := fun _ a => a
```

Lean, $\forall p.\,p \to p$ önermesinin `pid` ispatını, F sisteminin $\mathrm{id}$ ile yaptığı gibi, kendi ifadesine ve kendisine uygular. `tid` ile aynı uygulama başarısız olur. `tid (∀ α : Type, α → α) tid` için Lean bir uygulama tipi uyuşmazlığı bildirir: `(α : Type) → α → α` argümanı `Type 1` tipindedir ama `tid`, `Type` içinden bir tip bekler. İmpredikatif `Prop` güvenlidir, çünkü F4'teki ispat ilgisizliği gereğince (@prop:typ-proof-irrelevance) bir önermenin ispatı veri taşımaz ve Lean'de, varlığı tutarsızlık doğuracak olan bütün tiplerin tipi yoktur (@prop:typ-no-type-in-type). Bölüm 10 bu paradoksa geri döner.
