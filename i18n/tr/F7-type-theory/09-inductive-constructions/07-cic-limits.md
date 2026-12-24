---
title: "Kuralların karara bağlamadıkları"
source: content/F7-type-theory/09-inductive-constructions/07-cic-limits.md
source_hash: "85decb00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:cic-decidable, normalleşmeyi ve konfluentliği gerektirir. Bu kısım, bunların çok pahalıya mal olduğu ya da bozulduğu üç yeri gösterir: bir çevrim testinin süresi, Lean'de tanımsal eşitliğin geçişkenliği ve Lean'de normalleşme.

Önce süre. Bir çevrim testi hesap yapar, bu yüzden hesap kadar sürebilir. T sistemi, Peano aritmetiğinin tam olduğunu ispatladığı fonksiyonları tanımlar (@thm:indt-system-t-pa) ve Ackermann fonksiyonu bunların arasındadır. Böyle bir $f$ fonksiyonu için $f\,k = m$ eşitliğinin `rfl` ile ispatı $f\,k$ değerini hesaplamak zorundadır. Lean'in çekirdeği `Nat.add`, `Nat.mul` ve sayılar üzerindeki birkaç başka fonksiyonu ikili tabanda hesaplar. Bu, sayılar için maliyeti ortadan kaldırır ama genel olarak kaldırmaz.

İkinci olarak geçişkenlik. Lean, aynı önermenin iki ispatını tanım gereği eşit yapar ve @prop:indt-acc içindeki `Acc r x` önermesinin her sıraya elenmesine izin verir. Bu ikisi birlikte Lean'in tanımsal eşitliğinin geçişken olmamasına yol açar. Oysa @def:cic-judgement içindeki $\equiv$ bir kongrüanstır, dolayısıyla geçişkendir. $F : (x : \alpha) \to ((y : \alpha) \to r\,y\,x \to \mathrm{Acc}\,r\,y) \to ((y : \alpha) \to r\,y\,x \to \mathrm{Nat}) \to \mathrm{Nat}$ fonksiyonunu, bir $x$ noktasını ve $h : \mathrm{Acc}\,r\,x$ değişkenini alın. $f\,F\,x\,p$, $\lambda \_\,\_.\,\mathrm{Nat}$ motifiyle $\mathrm{Acc.rec}\,F\,p$ olsun. Şunları tanımlayalım:
$$ a = f\,F\,x\,h, \qquad b = f\,F\,x\,(\mathrm{Acc.intro}\,x\,h'), \qquad c = F\,x\,h'\,(\lambda y\,q.\,f\,F\,y\,(h'\,y\,q)), $$
burada $h' = \lambda y\,q.\,\mathrm{Acc.inv}\,h\,q$, $x$'in altındaki noktaların erişilebilirlik ispatlarını verir.

::: proposition prop:cic-transitivity (Lean'de tanımsal eşitlik geçişken değildir, Carneiro'ya göre) {lean="none: the statement is about the checks that Lean accepts, which a statement in Lean cannot express"}
Lean'in teorisinde ispat ilgisizliği gereği $a \equiv b$, bir δ-adımı ve bir ι-adımı gereği $b \equiv c$ olur, ama Lean $a \equiv c$ eşitliğini kabul etmez. İspat ilgisizliği @def:cic-judgement dışında kalan bir kuraldır; bu kuralla birlikte tanımsal eşitlik, Lean'in tanımladığı biçimiyle karar verilemezdir [@carneiro2019].
:::

Lean 4.36.0 önermenin ilk kısmını gösterir. Yukarıdaki gibi bir `f` ile `f F x h = f F x (Acc.intro x fun _ hy => Acc.inv h hy)` eşitliği `rfl` ile kabul edilir, `b` ile `c` eşitliği de öyle. `f F x h = c` için yanıt şudur:

```text
error: Not a definitional equality: the left-hand side
  f F x h
is not definitionally equal to the right-hand side
  F x ⋯ fun y hy => f F y ⋯
```

İki ispatın `Eq.trans` ile birleşimi eşitliği bir teorem olarak ispatlar, tanım gereği değil. Denetim $a$ ile $b$'yi argümanlarına göre karşılaştırır. İkisi de `f` uygulamasıdır ve $h$ ile $\mathrm{Acc.intro}\,x\,h'$ aynı önermenin ispatlarıdır. $a$ ile $c$'yi karşılaştırmak için $a$'yı indirgemesi gerekir, ama içindeki özyineleyici $h$ değişkeninde takılır. Bu adımı atmak için $h$'yi $\mathrm{Acc.intro}\,x\,h'$ biçimine çeviren bir çekirdek, aynısını $h'\,y\,q$ ve onun içindeki ispatlara da yapardı ve bu sonsuza dek sürerdi. @fig:cic-transitivity üç terimi çizer. Carneiro karar verilemezliği Lean 3 için ispatladı [@carneiro2019] ve Lean 4 örnekteki iki kuralı korur.

::: figure fig:cic-transitivity {fig=f7-cic-transitivity width=1.0}
Lean'in tanımsal eşitliğinin geçişken olmadığı üç terim. $h$ ile $\mathrm{Acc.intro}\,x\,h'$ aynı önermeyi ispatladığı için $a$ terimi ile $b$ terimi ispat ilgisizliği gereği eşittir. $b$ terimi ile $c$ terimi bir δ-adımı ve bir ι-adımı gereği eşittir. $a$ içindeki özyineleyici $h$ değişkeninde takıldığı için Lean $a \equiv c$ eşitliğini reddeder.
:::

Üçüncü olarak normalleşme. @thm:cic-sn içinde $*$ sırasının tanım gereği ispat ilgisizliği yoktur. Lean'de vardır ve Lean'de `Prop` içinde bir eşitlik vardır. Bu eşitliğin özyineleyicisi, $a \equiv b$ olur olmaz, her $h : a = b$ ispatı üzerinde hesap yapar.

::: proposition prop:cic-abel-coquand (Normalleşmenin başarısızlığı, Abel ve Coquand'a göre) {lean="none: the term with no normal form needs a calculus with an impredicative Prop and a proof-irrelevant equality, which is not defined in Lean"}
Önermelerin impredikatif `Prop` sırasının ve ispat açısından ilgisiz bir eşitliğin bulunduğu bir tip teorisinde, Lean'deki gibi, normal biçimi olmayan tipli bir terim vardır [@abel2020].
:::

Bu terim, Girard'ın, tiplerin eşitliğine karar veren bir fonksiyonla genişletilmiş F sistemi için kurduğu normal biçimi olmayan terimi uyarlar. Yani Lean'in çekirdeği tam değildir: geçerli olan ama çevrim testinin bitmediği yargılar vardır. Bu terimler tutarlılığa dokunmaz: Carneiro, Lean 3'ün erişilemez kardinallerle küme teorisine göre tutarlı olduğunu bir modelle ispatladı [@carneiro2019]. Ama hiçbir teorem, Lean'deki çevrim testinin her zaman durduğunu söylemez.
