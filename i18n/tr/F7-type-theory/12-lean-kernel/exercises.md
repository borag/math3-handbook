---
title: Alıştırmalar
source: content/F7-type-theory/12-lean-kernel/exercises.md
source_hash: "5d6f7dcc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lkern-expr-succ {level=1}
`fun x : Nat => x + 1` ifadesinin çekirdek ifadesini, ayrıntılandırıcının açık hâle getirdiği argümanlarla birlikte, @def:lkern-expression içindeki kurucuların bir ağacı olarak yazın (@sec:lkern-expressions). Hangi düğümler `const`, hangisi `bvar`, hangileri `lit`? Ağacınızı `set_option pp.all true` ve `#check` ile kontrol edin.
:::

::: exercise exr:lkern-beta-rfl {level=1}
@def:lkern-whnf içindeki hangi adım `(fun x => x) 3 ≡ 3` eşitliğini sağlar, hangisi `(let y := 3; y) ≡ 3` eşitliğini sağlar? Çekirdek bunu @def:lkern-defeq içindeki hangi adımda kullanır?
:::

::: exercise exr:lkern-print-small {level=1}
Lean kullanmadan, `theorem t1 (p q : Prop) (hp : p) : p ∨ q := Or.inl hp` ve `theorem t2 (p : Prop) (h : ¬¬p) : p := (Classical.em p).elim id (fun hn => absurd hn h)` için `#print axioms` komutunun ne yazdıracağını tahmin edin. Sonra Lean'de kontrol edin.
:::

::: exercise exr:lkern-heights {level=1}
`def a : Nat := 1`, `def b : Nat := a + a` ve `def c : Nat := b` tanımlarını alın. Üçünden hangisinin yüksekliği en büyüktür? `c ≡ b` denetiminde çekirdek önce hangi tanımı açar ve `a`'yı hiç açar mı?
:::

::: exercise exr:lkern-eta-pair {level=2}
`p : Nat × Nat` için `p ≡ (p.1, p.2)` eşitliğini ispatlayan @def:lkern-defeq adımlarını ve `(fun q : Nat × Nat => q) ≡ (fun q => (q.1, q.2))` eşitliğini ispatlayan adımları listeleyin. Hangi adım fonksiyonlar için η, hangisi yapılar için η ister?
:::

::: exercise exr:lkern-axioms-std {level=2}
`#print axioms Nat.add_comm` komutu bu teoremin hiçbir aksiyoma bağlı olmadığını yazdırır, `#print axioms Classical.em` ise üç aksiyomu yazdırır. İki cevabı da ispatlardan açıklayın: `Nat.add_comm` nasıl ispatlanır ve her aksiyom `Classical.em` ispatına nerede girer?
:::

::: exercise exr:lkern-funext-steps {level=2}
`f := fun n : Nat => 0 + n` ve `g := fun n : Nat => n` olsun, `h : ∀ n, f n = g n` de `Nat.zero_add` ispatı olsun. `f` ve `g` tanımsal olarak eşit midir? `funext h` terimini @thm:lkern-funext içindeki gibi yazın ve çekirdeğin, bu terimin tipinin `f = g` olduğunu denetlerken izlediği adımları listeleyin.
:::

::: exercise exr:lkern-quot-iota {level=2}
`Nat` üzerinde `r x y := x % 2 = y % 2` ve `F := Quot.lift (fun n => n % 2) (fun x y h => h)` olsun. `F (Quot.mk r 7)` ifadesini adım adım indirgeyin. Lean `F (Quot.mk r 7) = 1` eşitliğini `rfl` ile neden kabul eder ama `q : Quot r` değişkeni için `F q = 1` eşitliğini `rfl` ile neden reddeder?
:::

::: exercise exr:lkern-read-export {level=2}
Aşağıdaki satırlar `Tiny.lean` dosyasının dışa aktarımının bir parçasıdır (@sec:lkern-print-axioms). 4, 5, 10, 16 ve 22 numaralı ifadeler sırasıyla `P`, `z`, `bvar 0`, `s` ve `two` ifadeleridir. Teoremin tipini ve değerini ağaç olarak yeniden kurun ve teoremin adını söyleyin.

```text
{"app":{"arg":5,"fn":16},"ie":19}
{"app":{"arg":19,"fn":16},"ie":20}
{"app":{"arg":20,"fn":4},"ie":21}
{"app":{"arg":22,"fn":4},"ie":23}
{"forallE":{"binderInfo":"default","body":23,"name":16,"type":21},"ie":24}
{"ie":25,"lam":{"binderInfo":"default","body":10,"name":16,"type":21}}
{"thm":{"all":[15],"levelParams":[],"name":15,"type":24,"value":25}}
```
:::

::: exercise exr:lkern-native-decide {level=2}
`nd` teoremi `native_decide` ile ispatlanmıştır. Lean 4.36.0'da `#print axioms nd` ne yazdırır ve aksiyomun tipi nedir? Önerme doğru olduğu hâlde math3-lean'in `checkaxioms` aracı `nd` teoremini neden reddeder (@prop:m3l-axioms-check)? `native_decide` ile ispatlanabilen yanlış bir önerme verin ve bunu hangi özniteliğin mümkün kıldığını söyleyin.
:::

::: exercise exr:lkern-compute-axioms {level=2 compute=true}
Üç teoremli bir Lean dosyası yazın: biri `rfl` ile, biri `funext` ile, biri `Classical.em` ile ispatlanmış olsun. Dosyayı `leanexport` ve üç teoremin adlarıyla dışa aktarın, dışa aktarım üzerinde `lkern -axioms` çalıştırın ve her satırı Lean'deki `#print axioms` çıktısıyla karşılaştırın. Sonra `lkern -check` çalıştırın ve nerede durduğunu, nedenini söyleyin.
:::

::: exercise exr:lkern-diaconescu-lean {level=2 lean=true}
@thm:lkern-diaconescu ispatını Lean'de `Classical.em` ile değil, `Classical.choose` ve `Classical.choose_spec` ile yazın. `#print axioms` ile ispatın `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarına bağlı olduğunu kontrol edin.
:::

::: lean exr:lkern-diaconescu-lean
:::

::: exercise exr:lkern-diaconescu-bool {level=3}
@thm:lkern-diaconescu teoremini, `Prop` yerine `Bool` üzerindeki $U\,b := (b = \mathrm{true}) \vee p$ ve $V\,b := (b = \mathrm{false}) \vee p$ yüklemleriyle ispatlayın. Hangi adımlar değişir? `propext` hâlâ gerekli midir?
:::

::: exercise exr:lkern-funext-proof {level=3}
@thm:lkern-funext teoremini fonksiyonlar için η kuralı olmayan bir çekirdekte (@def:lkern-defeq içindeki adım 8 olmadan) ispatlayın: aynı terimin bu durumda $(\lambda x.\,f\,x) = (\lambda x.\,g\,x)$ eşitliğini ispatladığını gösterin. Böyle bir çekirdekte, `funext` önermesinin ancak ve ancak tüm $f$ için $f = \lambda x.\,f\,x$ eşitliği ispatlanabilir ise tüm $f$ ve $g$ için çıktığını gösterin.
:::

::: exercise exr:lkern-axiom-closure-go {level=3}
@alg:lkern-axioms algoritmasının bir dışa aktarımın her $d$ bildirimine @def:lkern-axiom-dependency içindeki $D(d)$ kümesini verdiğini ispatlayın. Tarjan yönteminin her güçlü bağlantılı bileşeni, ayrıtlarının gittiği bileşenlerden sonra bitirdiği olgusunu kullanın.
:::

::: exercise exr:lkern-eta-structure-proof {level=3}
@prop:lkern-eta-structure ispatı, denetimin adım 9'a $t$ hiç değişmeden ulaştığını varsayar. Önermeyi, başı bir tanım olan bir $t$ terimi için, denetimin $t$ üzerinde attığı δ-adımlarının sayısı üzerinden tümevarımla ispatlayın. Zayıf baş normal biçimi bir kurucu uygulaması $S.\mathrm{mk}\,\vec{p}\,\vec{a}$ olan bir $t$ için de ispatlayın.
:::

::: exercise exr:lkern-diaconescu1975 {level=4 source=diaconescu1975}
Diaconescu, seçim aksiyomunun geçerli olduğu bir toposun Boole olduğunu ispatladı. Onun argümanını küme teorisinde yazın: bir $p$ önermesi için $A = \{x \in \{0, 1\} \mid x = 0 \vee p\}$ ve $B = \{x \in \{0, 1\} \mid x = 1 \vee p\}$ olsun ve $\{A, B\}$ üzerinde bir seçim fonksiyonu alın. $p \vee \neg p$ önermesini ispatlayın ve küme teorisinin hangi aksiyomunun `propext` ile `funext` yerine geçtiğini söyleyin.
:::

::: exercise exr:lkern-carneiro2019 {level=4 source=carneiro2019}
Carneiro, çevrim kuralında tanımsal eşitlik yerine çekirdeğin denetiminin kullanılmasının özne indirgemesini kaybettirdiğini gösterir. $\alpha$, $\beta$ ve $\gamma$ tipleri, @sec:cic-limits içindeki gibi, denetimde $\alpha \Leftrightarrow \beta$ ve $\beta \Leftrightarrow \gamma$ sağlayan ama $\alpha \Leftrightarrow \gamma$ sağlamayan tipler olsun ve $e : \gamma$ olsun. $\mathrm{id}_\alpha$ ve $\mathrm{id}_\beta$ kullanarak, denetimin $\alpha$ tipinde kabul ettiği bir terim kurun; bu terim, denetimin $\alpha$ tipinde reddettiği bir terime indirgensin.
:::
