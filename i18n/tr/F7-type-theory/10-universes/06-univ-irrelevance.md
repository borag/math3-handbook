---
title: "İspat ilgisizliği ve alt tekil eleme"
source: content/F7-type-theory/10-universes/06-univ-irrelevance.md
source_hash: "dff75969"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean, ispat ilgisizliğini korur ve onu çevrimin içine yerleştirir. Bu kısım kuralı ifade eder, hâlâ her sıraya elenebilen önermeleri bulur ve `∃` ifadesinin tanığını gizlediğini gösterir.

## Çevrimde ilgisizlik

Lean'in çevrim denetiminde tiplere bakan bir kural vardır: `p : Prop` ve `h₁ h₂ : p` ise `h₁ ≡ h₂` olur. Bu kurala **tanımsal ispat ilgisizliği** (definitional proof irrelevance) denir. F4 ispat ilgisizliğini bir teorem olarak ifade etmişti (@prop:typ-proof-irrelevance). Lean'de ise bu `rfl` ile geçerlidir.

::: proposition prop:univ-irrelevance (Lean'de ispat ilgisizliği)
1. `p : Prop` ve `h₁ h₂ : p` ise `rfl : h₁ = h₂` olur. `proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂` teoremi bunu ifade eder.
2. `Subsingleton α` sınıfından olan her `α` tipi için `Subsingleton.elim : ∀ (a b : α), a = b` geçerlidir ve her önerme bu sınıftadır.
:::

::: proof
Madde 1 için `rfl : h₁ = h₁` olur ve `h₁ = h₁` tipi, kural gereğince `h₁ = h₂` tipine tanımsal olarak eşittir. Bu yüzden çevrim kuralı `rfl : h₁ = h₂` verir. Madde 2 için `Subsingleton α` sınıfı tek bir alan taşır: `α` tipinin herhangi iki teriminin eşit olduğunun ispatı. `Subsingleton.elim` bu alanı döndürür. Bir `p` önermesi için bu alanı 1. madde verir.
:::

::: lean prop:univ-irrelevance
:::

`Eq` için kural, `a = a` eşitliğinin her ispatını `rfl`'ye eşit yapar ve bu ispat boyunca taşıma hiçbir şey yapmaz (@exr:univ-subsingleton-proof). Bölüm 11 bu kurala geri döner. Tip teorisi bu kurala K der.

## Hangi önermeler Type içine elenir

::: definition def:univ-subsingleton-elim (Alt tekil eleme)
Karşılıklı bir bloğun parçası olmayan, `Prop` içindeki bir tümevarımsal bildirim (@def:indt-declaration), hiç kurucusu yoksa ya da bütün argümanları ispat veya indis olan tek bir kurucusu varsa **alt tekil eleme** (subsingleton elimination) yapabilir. Burada ispat, tipi bir önerme olan argümandır. İndis ise kurucunun sonuç tipinin indislerinden biridir. Lean böyle bir önermeye, her `u` düzeyi için `Sort u` içine giden bir motifi olan bir özyineleyici verir. Diğer her tümevarımsal önerme yalnızca `Prop` içine giden motifli bir özyineleyici alır.
:::

::: lean def:univ-subsingleton-elim
:::

Yani `False` (kurucusu yok), `True`, `And` (iki ispat), `Eq` (argümanı yok) ve `Acc` büyük elemeye izin verir. `Acc.intro (x : α) (h : ∀ y, r y x → Acc r y) : Acc r x` için `x` argümanı sonucun indisidir ve `h` bir ispattır. @prop:indt-acc, iyi temelli özyinelemeyle fonksiyon tanımlamak için bu büyük elemeyi kullandı. `Or`'un iki kurucusu vardır. `Exists.intro (w : α) (h : p w)` içinde `w` tanığı veridir ve indis değildir, çünkü `Exists p` tipinin indisi yoktur. @fig:univ-elimination tabloyu veriyor.

::: figure fig:univ-elimination {fig=f7-univ-elimination width=1.0}
Hangi tümevarımsal önermeler `Type` içine elenir. Her satır bir önermeyi, kurucu sayısını, kurucunun indis olmayan veri argümanlarını ve hükmü verir. Mavi renkli ilk beş satır her sıraya elenir. Turuncu renkli son dört satır yalnızca `Prop` içine elenir.
:::

::: theorem thm:univ-subsingleton (Alt tekil eleme güvenlidir) {lean="none: the terms and the definitional equality of inductive propositions are not defined in Lean"}
Bir $T$ tümevarımsal önermesi alt tekil eleme yapsın ve tek kurucusu $c$ olsun. $c\,\vec{a}$ ile $c\,\vec{b}$ aynı $T\,\vec{p}\,\vec{\imath}$ tipine sahipse her $k$ için $a_k \equiv b_k$ olur. Böylece $T.\mathrm{rec}\,\vec{f}\,(c\,\vec{a})$ ile $T.\mathrm{rec}\,\vec{f}\,(c\,\vec{b})$ ifadelerinin ι-indirgenmiş hâlleri tanımsal olarak eşittir.
:::

::: proof
$a_k \equiv b_k$ eşitliğini $k$ üzerinde tümevarımla gösteririz. $a_k$ bir ispatsa, tipi $k$. argümanın tipinde $a_1, \dots, a_{k-1}$ yerine konarak elde edilir. $b_k$'nin tipi de aynıdır ama $b_1, \dots, b_{k-1}$ yerine konur. Bu tipler tümevarım hipoteziyle eşittir, dolayısıyla ilgisizlik gereğince $a_k \equiv b_k$ olur. Aksi hâlde $a_k$ sonucun $j$. indisidir. O zaman $c\,\vec{a}$ tipinin $j$. indisi $a_k$, $c\,\vec{b}$ tipinin $j$. indisi $b_k$ olur. İki tip de $T\,\vec{p}\,\vec{\imath}$ olduğundan $a_k \equiv \imath_j \equiv b_k$ elde edilir. Burada, $T$ sabitinin argümanlarının, uygulamalar eşitse eşit olduğunu kullanırız. Bu, normal biçimler için Church-Rosser teoremi gereğince geçerlidir. ι-indirgenmiş hâl, $f\,\vec{a}$ ifadesinin ardından her özyinelemeli argüman için bir özyinelemeli çağrıdan oluşur (@def:indt-recursor). $\vec{a}$ için her parça, $\vec{b}$ için olan parçaya eşittir, dolayısıyla indirgenmiş hâller eşittir.
:::

İlgisizlik $c\,\vec{a} \equiv c\,\vec{b}$ eşitliğini sağlar ve teorem özyineleyicinin bununla uyumlu olduğunu söyler. `Or` için @thm:univ-no-large-or içindeki iki indirgenmiş hâl `true` ve `false` olur ve bu uyum bozulur. Koşul sözdizimsel bir testtir, bu yüzden bazı güvenli bildirimleri reddeder. `Ev n` her `n` için en çok bir ispata sahiptir ama iki kurucusu vardır ve Lean ona büyük eleme vermez. `Acc` için büyük elemenin bir bedeli de vardır: tanımsal ispat ilgisizliğiyle birlikte Lean'in çevrimini karar verilemez yapar [@carneiro2019].

Test, `examples/F7/univ` içindeki `LargeElim` fonksiyonudur ve `examples/F7/indt` içindeki bildirimler üzerinde çalışır:

::: algorithm alg:univ-subsingleton (Alt tekil eleme testi)
Girdi: bir tümevarımsal bildirim. Çıktı: bildirimin her sıraya elenip elenemeyeceği ve bir gerekçe.

1. Bildirim `Prop` içinde değilse evet cevabını verin.
2. Hiç kurucusu yoksa evet cevabını verin. İki ya da daha fazla kurucusu varsa hayır cevabını verin.
3. Tek kurucunun her argümanı için: tipi bir önermeyse devam edin. Sonucun indislerinden biriyse devam edin. Değilse hayır cevabını verin ve argümanın adını söyleyin.
4. Evet cevabını verin.
:::

::: lean alg:univ-subsingleton
:::

Adım 3, `LargeElim` fonksiyonunun döngüsüdür. Bir argümanın tipinin başı `props` içindeyse argüman ispat sayılır: tipi `Prop` ile biten bir parametre, bildirilmekte olan tip, `True`, `False` veya `Eq`.

```go file=examples/F7/univ/subsingleton.go region=univ-subsingleton
args, res := d.Args(d.Ctors[0])
idx := res.Args[len(d.Params):]
for _, a := range args {
    if _, r := indt.Spine(a.Ty); props[r.Head] {
        continue // a proof: its type is a proposition
    }
    if !occursIn(a.Name, idx) {
        return false, fmt.Sprintf("the argument %s : %s is data, not an index", a.Name, a.Ty)
    }
}
return true, "one constructor, every argument a proof or an index"
```

`univ -sub` şunu yazdırır:

```text
True      every sort  one constructor, every argument a proof or an index
False     every sort  no constructor
Eq        every sort  one constructor, every argument a proof or an index
And       every sort  one constructor, every argument a proof or an index
Acc       every sort  one constructor, every argument a proof or an index
Or        Prop only   2 constructors
Exists    Prop only   the argument w : α is data, not an index
Nonempty  Prop only   the argument val : α is data, not an index
Ev        Prop only   2 constructors
```

Lean her satırda aynı fikirdedir: `True.rec`, `False.rec`, `Eq.rec`, `And.rec` ve `Acc.rec` motifleri `Sort u_1` içine, diğer dördününki `Prop` içine iner.

## Exists budanmıştır

::: proposition prop:univ-exists-truncated (Exists tanığını gizler)
`α : Sort u`, `p : α → Prop` ve `β : Sort v` olsun. Her `f : (∃ x, p x) → β` fonksiyonu, tüm `h₁ h₂ : ∃ x, p x` için `f h₁ ≡ f h₂` koşulunu sağlar. Dolayısıyla `a ≠ b` iken `p a` ve `p b` geçerliyse, `w ⟨x, h⟩ = x` eşitliğini her `x` ve `h : p x` için sağlayan bir `w : (∃ x, p x) → α` fonksiyonu yoktur.
:::

::: proof
`∃ x, p x` tipi bir önermedir, bu yüzden ilgisizlik gereğince `h₁ ≡ h₂` olur ve kongrüans gereğince `f h₁ ≡ f h₂` olur. `w` olsaydı, `a = w ⟨a, h_a⟩`, `w ⟨a, h_a⟩ ≡ w ⟨b, h_b⟩` ve `w ⟨b, h_b⟩ = b` olurdu, dolayısıyla `a = b` çıkardı.
:::

::: lean prop:univ-exists-truncated
:::

Yani `∃ x, p x` bir tanığın var olduğunu kaydeder ve Lean'in hiçbir terimi tanığı geri okuyamaz. Bu, `{x // p x}` alt tipinin bir önermeye budanmış hâlidir ve `Nonempty α`, `α` tipinin budanmış hâlidir. Bölüm 12'deki `Classical.choice : Nonempty α → α` aksiyomu, geri dönmenin tek yoludur.

::: check chk:univ-irrelevance
1. `Nonempty α` alt tekil eleme yapar mı? Bu, `Nonempty α` tipinden `α` tipine giden bir fonksiyon hakkında ne söyler?
2. `f : (∃ n : ℕ, n > 3) → ℕ` olsun ve `h₄ : 4 > 3` ile `h₅ : 5 > 3` verilsin. @prop:univ-exists-truncated, `f ⟨4, h₄⟩` ve `f ⟨5, h₅⟩` hakkında ne söyler?
:::
