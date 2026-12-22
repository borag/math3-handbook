---
title: Alıştırmalar
source: content/F7-type-theory/10-universes/exercises.md
source_hash: "b0eb4fcc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:univ-nat-prop {level=1}
`ℕ → Prop` ve `ℕ → ℕ → Prop` tiplerinin evrenlerini @def:univ-imax kuralıyla bulun. Lean, `#check ℕ → Prop` için hangisini yazdırır?
:::

::: exercise exr:univ-poly-id {level=1}
`∀ α : Type, α → α` tipinin evrenini bulun. Sonra `∀ α : Sort u, α → α` tipinin evrenini bir düzey ifadesi olarak bulun ve @prop:univ-imax-prop ile sadeleştirin.
:::

::: exercise exr:univ-imax-1-0 {level=1}
$\mathrm{imax}\,1\,0$ ve $\mathrm{imax}\,0\,1$ değerlerini hesaplayın. Her biri için evreni, o düzeyin `Sort` evreni olan bir Lean Π-tipi verin.
:::

::: exercise exr:univ-constraint-fails {level=2}
Her kısıta @alg:univ-levels ile karar verin. Sağlanmayan her kısıt için, kısıtın sağlanmadığı bir değerleme verin.

1. $2 \le \max\,1\,(u + 1)$.
2. $\max\,u\,(v + 1) \le \mathrm{imax}\,u\,(v + 1)$.
3. $\mathrm{imax}\,u\,(\mathrm{imax}\,v\,w) \le \mathrm{imax}\,(\mathrm{imax}\,u\,v)\,w$.
:::

::: exercise exr:univ-ulift {level=2}
`ULift.{2} Bool`, `ULift.{0} (Type 1)` ve `PLift (2 + 2 = 4)` tiplerinin evrenlerini verin. `Bool` ile `ULift.{2} Bool` arasında her iki yönde fonksiyonlar yazın ve her gidiş-dönüşün hangi kural sayesinde `rfl` ile geçerli olduğunu söyleyin.
:::

::: exercise exr:univ-or-large {level=2}
`Ev : ℕ → Prop` tipinin kurucuları Bölüm 8'deki gibi `zero : Ev 0` ve `add_two : (n : ℕ) → Ev n → Ev (n + 2)` olsun. @thm:univ-no-large-or ispatının neden `Ev 4` için geçerli olmadığını açıklayın. Lean, `Ev.rec` için `Sort u` içine giden bir motif verir mi?
:::

::: exercise exr:univ-subsingleton-test {level=2}
@def:univ-subsingleton-elim tanımını her bildirime uygulayın ve gerekçesini verin.

1. `inductive Box : Prop | mk : (p : Prop) → Box`
2. `inductive Wrap (a : Prop) : Prop | mk : (h : a) → Wrap a`
3. `inductive Pt (α : Type) : α → Prop | mk : (x : α) → Pt α x`
4. `inductive Sq (α : Type) : α → Prop | mk : (x : α) → (y : α) → Sq α x`
:::

::: exercise exr:univ-pand {level=2}
@prop:univ-prop-impredicative içindeki `PAnd` tarzında `POr (a b : Prop) : Prop` tipini tanımlayın ve `POr a b ↔ a ∨ b` olduğunu ispatlayın. `POr a b` ispatı, hangi tarafın geçerli olduğunu söyleyen bir `Bool` hesaplamak için kullanılabilir mi?
:::

::: exercise exr:univ-compute-levels {level=2 compute=true}
`def Arr.{w, z} (α : Type w) (β : Type z) : Type (max w z) := α → β`, `def Fam.{w} : Type (w + 1) := Type w → Type w` ve `def Pred.{w} (α : Sort w) : Type := α → Prop` bildirimlerinin her biri, gövdenin evreninin bildirilen evren olmasını ister. Her isteği bir düzey eşitliği olarak yazın ve üzerinde `univ -leq l -than m` komutunu her iki yönde çalıştırın. Lean hangi bildirimi, hangi düzeyle reddeder?
:::

::: exercise exr:univ-compute-hurkens {level=2 compute=true}
`univ -hurkens 20000 -every 1000` komutunu çalıştırın. Terimin başlangıçtaki boyutunu ve her bininci adımdaki boyutunu bildirin. Boyut her bildirimde artıyor mu? Çıktı, λC içindeki terim hakkında ne söylüyor ve nedeni nedir?
:::

::: exercise exr:univ-lean-prop {level=2 lean=true}
Lean'de `example : (∀ p : Prop, p → p) = (∀ p : Prop, p → p) := rfl` ve `#check (∀ α : Type, α → α)` ifadelerini kontrol edin. İlk ifadenin neden `Prop` terimleri arasında bir eşitlik olduğunu ve ikincideki tipin neden `Type` içinde olmadığını açıklayın.
:::

::: lean exr:univ-lean-prop
:::

::: exercise exr:univ-lean-lift {level=2 lean=true}
Lean'de `example (α : Type) : Type 1 := α` hata verir. Bunu `ULift` ile onarın ve `∀ (p : Prop) (h₁ h₂ : p), h₁ = h₂` ifadesini bir kez `proof_irrel` ile, bir kez `rfl` ile ispatlayın.
:::

::: lean exr:univ-lean-lift
:::

::: exercise exr:univ-imax-prop-proof {level=3}
@prop:univ-imax-prop önermesini ispatlayın. Sonra $\mathrm{imax}$ işleminin birleşmeli olmadığını gösterin: $\mathrm{imax}\,a\,(\mathrm{imax}\,b\,c) \ne \mathrm{imax}\,(\mathrm{imax}\,a\,b)\,c$ olacak şekilde $a$, $b$ ve $c$ doğal sayılarını bulun. Ayrıca her $a$, $b$ ve $c$ için $\mathrm{imax}\,a\,(\max\,b\,c) = \max\,(\mathrm{imax}\,a\,b)\,(\mathrm{imax}\,a\,c)$ olduğunu gösterin.
:::

::: exercise exr:univ-level-decidable-proof {level=3}
@thm:univ-level-decidable teoremini tam olarak ispatlayın. $l$ üzerinde tümevarımla, bir $Z$ durumunda @alg:univ-levels algoritmasının 2. adımındaki biçimin, durumun her değerlemesinde $l$'nin değerine sahip olduğunu gösterin. Sonra 3. adım başarısız olduğunda $l \le m$ ifadesini çürüten değerlemeyi verin.
:::

::: exercise exr:univ-subsingleton-proof {level=3}
@thm:univ-subsingleton teoremini ispatlayın. Sonra `h : a = a` ve `x : C a` için `h ▸ x` taşımasının tanımsal olarak `x`'e eşit olduğunu gösterin ve ispatın kullandığı iki kuralı adlandırın.
:::

::: exercise exr:univ-hurkens-steps {level=3}
@thm:univ-hurkens teoremini adım adım izleyin. @eq:univ-sigma-tau eşitliğinin arkasındaki dört β-adımını kontrol edin ve $\ell_1$ teriminin her alt teriminin tipini verin. λU⁻ sisteminin hangi kuralı $U$'yu tipler ve hangisi $\mathcal{P}\mathcal{P}U \to U$ tipini tipler?
:::

::: exercise exr:univ-girard1972 {level=4 source=girard1972}
Girard'ın 1972 tarihli tezi, Burali-Forti paradoksunu, λU⁻ sisteminin sıralarına, aksiyomlarına ve kurallarına bir kural daha, $(\triangle, *)$ kuralını ekleyen U sisteminde biçimselleştirir. Tezin paradoksla ilgili kısmını okuyun ve hangi sıralamanın kendisinden küçük olduğunu gösterdiğini söyleyin. Hurkens'in terimi neden $(\triangle, *)$ kuralına ihtiyaç duymaz?
:::

::: exercise exr:univ-hurkens1995 {level=4 source=hurkens1995}
Hurkens'in 1995 tarihli makalesi, tek bir denklemi sağlayan $\sigma$ ve $\tau$ dönüşümleriyle bir $U$ evreni kurar ve sonra $U$'nun bir noktasının iyi temelli olduğunu hem ispatlar hem çürütür. Denklemi küme gösterimiyle yazın ve @eq:univ-hurkens-defs içindeki terimlerin onu β farkıyla sağladığını gösterin.
:::
