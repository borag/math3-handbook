---
title: "Hiyerarşiler"
source: content/F7-type-theory/10-universes/02-univ-hierarchy.md
source_hash: "00b3835d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir evren kulesi iki yolla kurulabilir ve her yolda bir tip kuleyi kendi kendine tırmanabilir de tırmanamayabilir de. Bu kısım Coq, Agda ve Lean'in seçimlerini ortaya koyar ve Lean'in kümülatiflik olmadan bir tipi nasıl bir düzey yukarı taşıdığını gösterir.

## Tip olarak evrenler ve kod olarak evrenler

*À la Russell* bir evrende, evrenin terimleri tiplerdir. $A : \mathrm{Type}$ iken hemen $x : A$ yazabiliriz ve Π-tipleri için kural şöyledir: $A : \mathrm{Type}$ ise ve $x : A$ altında $B : \mathrm{Type}$ ise $\Pi x{:}A.\,B : \mathrm{Type}$. Saf bir tip sisteminin sıraları bu türden evrenlerdir, Lean'in evrenleri de öyledir.

*À la Tarski* bir evrende, $V$ evreninin terimleri kodlardır ve $\mathrm{El} : V \to \mathrm{Type}$ ailesi her kodu adını verdiği tipe çevirir. Evrenin $\mathrm{El}\,\hat{\mathbb{N}} = \mathbb{N}$ olan bir $\hat{\mathbb{N}}$ kodu vardır. Ayrıca her $a : V$ ve $b : \mathrm{El}\,a \to V$ için bir $\hat{\Pi}\,a\,b$ kodu vardır ve
$$ \mathrm{El}\,(\hat{\Pi}\,a\,b) = \Pi x{:}\mathrm{El}\,a.\,\mathrm{El}\,(b\,x). $$
Martin-Löf sonraki evrenlerini bu biçimde ifade etti. À la Tarski bir evren, özyinelemeli bir $\mathrm{El}$ ailesi olan, kodlardan oluşan bir tümevarımsal tiptir. Bu yüzden yeni bir sıra gerektirmeden bir tip teorisinin içinde kurulabilir. @sec:univ-girard-paradox, Girard paradoksunu Lean'in içinde ifade etmek için bu biçimi kullanır: `Type` içindeki her tip için bir koda sahip bir $V$ tipi `False` verir.

## Kümülatif evrenler

::: definition def:univ-cumulative (Kümülatif evren)
$U_0 : U_1 : U_2 : \cdots$ evren kulesinde bir evrenin her tipi, üstündeki her evrenin de tipiyse bu kuleye **kümülatif evren** (cumulative universe) hiyerarşisi denir: $\Gamma \vdash A : U_i$ ve $i \le j$ iken $\Gamma \vdash A : U_j$ sonucuna varabiliriz.
:::

::: lean def:univ-cumulative
:::

Kümülatiflik varsa bir terimin birçok tipi olabilir: belli bir düzeyden itibaren her evrende bir tane. Coq'un kümülatif evrenleri vardır: `Type@{i}` içindeki bir tip, $i \le j$ için `Type@{j}` içindeki bir tiptir ve çevrim kuralı bir alt tipleme kuralına dönüşür. Lean kümülatif değildir, Agda da varsayılan olarak değildir. Lean'de her terimin tanımsal eşitlik farkıyla tek bir tipi vardır, yani `ℕ : Type` doğrudur, `ℕ : Type 1` doğru değildir.

Kümülatifliği olmayan bir kule, bir tipi yukarı taşımanın bir yolunu ister. Agda'nın standart kütüphanesinde `Lift` adlı bir kayıt tipi vardır. Lean'de tipler için `ULift`, önermeler için `PLift` vardır. @fig:univ-cumulative iki kuleyi yan yana koyuyor.

::: figure fig:univ-cumulative {fig=f7-univ-cumulative width=1.0}
İki evren kulesi. Solda kümülatif bir kule: her evren altındakini içerir, bu yüzden en küçük evrende bir kez çizilen `ℕ`, `Type 1` ve `Type 2` içinde de bulunur. Sağda Lean'in kulesi: her tipin tek bir evreni vardır ve `ULift.{1} ℕ`, `Type 1` içinde yeni bir tiptir; `ℕ`'ye `ULift.up` ve `ULift.down` ile bağlanır.
:::

## Lean'de yükseltme

`ULift`, tek alanlı bir yapıdır. Çekirdek kütüphanedeki bildirimi şöyledir; burada `MyULift` adıyla yazılmıştır:

```lean
structure MyULift.{r, s} (α : Type s) : Type (max s r) where
  up ::
  down : α
```

Böylece `ULift.{r} α`, `α` tipinden bir terim tutar ve evreni, `α`'nın evreni ile `r` düzeyinden büyük olandır. `PLift` aynı işi her sıra için yapar; `PLift : Sort u → Type u` olduğundan bir önermeyi `Type` içindeki bir tipe çevirir.

::: proposition prop:univ-ulift (Bir tipi yükseltmek)
`α : Type u` olsun ve `v` bir düzey olsun. O zaman `ULift.{v} α : Type (max u v)` olur ve `ULift.up` ile `ULift.down` fonksiyonları tanımsal eşitlik farkıyla birbirinin tersidir: her `a : α` için `(ULift.up a).down ≡ a` ve her `x : ULift.{v} α` için `ULift.up x.down ≡ x`. Aynısı `α : Sort u` ve sonucu `Type u` içinde olan `PLift` için de geçerlidir.
:::

::: proof
Bir yapı, her alanın evrenini üstten sınırlayan her evrende bildirilebilir. `down : α` alanı `Type u` içindedir ve $u \le \max\,u\,v$ olduğundan bildirilen `Type (max u v)` evreni geçerlidir. `down` izdüşümü, `fun _ => α` motifinde ve `fun a => a` durumuyla alınan özyineleyicidir. Onun ι-kuralı (@def:indt-recursor) `(ULift.up a).down ≡ a` eşitliğini verir. İkinci eşitlik için Lean'de yapılar için η-kuralı vardır: bir yapı tipinden `x` terimi, kurucunun kendi izdüşümlerine uygulanmasına, yani `ULift.up x.down` terimine tanımsal olarak eşittir. `PLift` için ispat, `PLift.up` ve `PLift.down` ile aynıdır.
:::

::: lean prop:univ-ulift
:::

Mathlib bu önermeyi `Equiv.ulift` ve `Equiv.plift` denklikleri olarak ifade eder. Lean, kümülatif bir sistemin hiçbir şey eklemeyeceği yerlere kullanıcıdan `ULift.up` ve `ULift.down` eklemesini ister. Karşılığında her terimin tipi tektir ve çevrim denetimi alt tipleme gerektirmez.

::: check chk:univ-hierarchy
1. `ULift.{3} Bool` tipinin evreni nedir?
2. `PLift (1 = 1)` bir önerme midir, yoksa `Type` içinde bir tip midir?
:::
