---
title: Çözümler
source: content/F7-type-theory/12-lean-kernel/solutions.md
source_hash: "07efb79b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lkern-role
1. Çekirdek. Ayrıntılandırıcı terimi `addDecl`'e verir, çekirdek terimin tipini çıkarır ve belirtilen tiple karşılaştırır, karşılaştırma başarısız olur ve bildirim ortama girmez.
2. Her bildirim çekirdekten geçer, bu yüzden çekirdekteki bir hata yanlış bir ifadenin geçmesine yol açabilir. Ayrıntılandırıcıdaki bir hata ise bir ispatın yalnızca başarısız olmasına yol açar. Çekirdek ne kadar küçükse, bir okuyucunun denetleyip güvenmesi gereken kod o kadar azdır.
:::

::: answer chk:lkern-expressions
1. `lam a (sort zero) (lam b (sort zero) (bvar 1))`. `Prop`, `Sort 0`'dır ve `a`, `bvar 1`'dir, çünkü onunla kendi bağlayıcısı arasında bir bağlayıcı, yani `b`'nin bağlayıcısı vardır.
2. Reddeder. Çekirdek denetimden önce tipin ve değerin hiç `mvar` içermediğini sınar ve bildirim ortama girmez.
:::

::: answer chk:lkern-checking
1. Adım 3: `whnf_core` soldaki β-adımını atar, ardından hızlı test iki tarafta da aynı `OfNat.ofNat Nat 3 (instOfNatNat 3)` terimini bulur. İkincisi adım 9'dur, yani yapılar için η: sol taraf iki izdüşüme uygulanmış `Prod.mk` kurucusudur, sağ taraf ise `p` değişkenidir.
2. Adım 4'ün cevabı yalnızca tiplere bağlıdır: $h_1$ ve $h_2$'nin tipleri eşitse ve bu tipler önermeyse, ispatlar ne olursa olsun eşittir. Onları karşılaştırmak yalnızca zaman kaybettirir, çünkü bir ispat büyük bir terim olabilir.
:::

::: answer chk:lkern-quotients
1. `Quot.ind`, $P\,q$ önermesinin bir ispatını kurar. Bir önermenin herhangi iki ispatı, @def:lkern-defeq içindeki adım 4 gereğince zaten tanımsal olarak eşittir, bu yüzden bu kural denetimin hiçbir cevabını değiştirmez.
2. `Quot.sound` bir kez kullanılır: `congrArg e` uygulanan ispatı, yani $\mathrm{Quot.sound}\,h$ terimini kurmak için. Tiplerin karşılaştırmasında rol almaz. `Quot.lift` kuralı, ispattaki listenin adım 3'üdür.
:::

::: answer chk:lkern-axioms
1. $U\,x = V\,x$ için `propext`, $U = V$ için ise fonksiyon genişlemesi aracılığıyla `Quot.sound`. Bu adımda `Classical.choice` kullanılmaz.
2. $U$'nun $V$'ye yeniden yazılmasından sonra $\mathrm{choose}\,h_U$ terimi $\mathrm{choose}\,h'$ olur. Burada $h'$, $h_U$'nun eşitlik boyunca taşınmış hâlidir ve $h_V$'den farklı bir terimdir. İspat bu elemanın $v = \mathrm{choose}\,h_V$ olmasına ihtiyaç duyar. $h'$ ve $h_V$ ikisi de $\exists x,\ V\,x$ önermesini ispatlar, bu yüzden @def:lkern-defeq içindeki adım 4, yani ispat ilgisizliği, onları tanımsal olarak eşit yapar ve `rfl` hedefi kapatır.
:::

::: answer chk:lkern-print-axioms
1. Tipi `(N → N) → N → N`, `N`'yi adlandırır ve bir bildirimin tipi, onun kullanımlarından biridir. `N` bir aksiyomdur ve bir aksiyom, sıfır kullanımlık bir zincirle kendisine ulaşır.
2. $D(d)$ boştur, bu yüzden hiç aksiyomu olmayan bildirimler, çekirdeğin kabul ettiği ve $d$'yi içeren bir ortam oluşturur: teorem, Lean'in tip teorisinde hiçbir aksiyom olmadan geçerlidir.
:::

::: answer chk:lkern-trust
1. `native_decide`, ispatın terimine yeni bir aksiyom koyar ve `#print axioms` terimin eriştiği her aksiyomu bulur. `debug.skipKernelTC` terimde hiçbir şeyi değiştirmez: bildirim değeriyle birlikte, denetlenmemiş olarak ortama girer ve `#print axioms` denetimin geçmişini değil, terimi okur.
2. Madde 4: denetim geçişken olmayan bir bağıntıya karar verir, bu yüzden tipi bir çevrim zincirine ihtiyaç duyan, iyi tipli bir terim reddedilebilir. Madde 3, karar verilebilir hiçbir denetimin bundan kaçınamayacağını söyler.
:::

## Çözümler

::: solution exr:lkern-expr-succ
`set_option pp.all true` ile Lean 4.36.0 terimi şöyle yazdırır:

```text
fun (x : Nat) =>
  @HAdd.hAdd.{0, 0, 0} Nat Nat Nat (@instHAdd.{0} Nat instAddNat) x
    (@OfNat.ofNat.{0} Nat (nat_lit 1) (instOfNatNat (nat_lit 1)))
```

Yani ağaç, başı `const HAdd.hAdd [0, 0, 0]` olan altı uygulamalık bir omurganın üzerinde `lam x (const Nat [])`'dir. Argümanları şunlardır: üç kez `const Nat []`, `app (app (const instHAdd [0]) (const Nat [])) (const instAddNat [])` örneği, `bvar 0` değişkeni ve `app (app (app (const OfNat.ofNat [0]) (const Nat [])) (lit (natVal 1))) (app (const instOfNatNat []) (lit (natVal 1)))` sayı terimi. `Nat`, `HAdd.hAdd`, `instHAdd`, `instAddNat`, `OfNat.ofNat` ve `instOfNatNat` düğümleri `const`'tur, tek `bvar` düğümü `x`'tir ve iki `lit` düğümü, `nat_lit 1` diye yazdırılan ham 1 literalidir.
:::

::: solution exr:lkern-beta-rfl
Birincisi β-adımıdır, yani @def:lkern-whnf içindeki adım 1. İkincisi ζ-adımıdır, yani adım 2. İkisi de `whnf_core`'a aittir, bu yüzden @def:lkern-defeq denetimi onları adım 3'te kullanır. Orada sol taraf `OfNat.ofNat Nat 3 (instOfNatNat 3)` terimine indirgenir, bu sağ taraftaki terimin aynısıdır ve hızlı test onu kabul eder.
:::

::: solution exr:lkern-print-small
`t1`, `Or.inl hp`'dir. Sabitleri `Or` ve `Or.inl`'dir: bir tümevarımsal tip ve onun kurucusu. Tipleri hiçbir aksiyom adlandırmaz, bu yüzden çıktı `'t1' does not depend on any axioms` olur. `t2`, `Classical.em`'i kullanır, bu yüzden onun üç aksiyomunu devralır, diğer sabitler `Or.elim`, `id` ve `absurd` ise hiçbir şey eklemez: `'t2' depends on axioms: [propext, Classical.choice, Quot.sound]`. Lean 4.36.0 bu iki satırı yazdırır.
:::

::: solution exr:lkern-heights
Lean 4.36.0'da `a`'nın yüksekliği 2'dir: değeri `OfNat.ofNat Nat 1 (instOfNatNat 1)`, yüksekliği 1 olan `instOfNatNat`'ı ve sayılmayan bir `abbrev` olan `OfNat.ofNat`'ı adlandırır. `b`'nin yüksekliği 3'tür, ikisi de yüksekliği 2 olan `a`'dan ve `instAddNat`'tan gelir. `c`'nin yüksekliği 4'tür. Yani en büyük yüksekliğe `c` sahiptir.

`c ≡ b` denetiminde 1'den 4'e kadar olan adımlar cevap vermez: sabitler farklıdır ve `Nat` bir önerme değildir. Adım 5'te iki baş da `regular` ipucu olan tanımlardır ve `c`'nin yüksekliği daha büyüktür, bu yüzden çekirdek `c`'yi `b`'ye açar. Hızlı test sonra `b` ile `b`'yi eşit bulur. Çekirdek `b`'yi hiç açmaz, dolayısıyla `a`'yı da hiç açmaz. Lean `example : c = b := rfl` ifadesini kabul eder.
:::

::: solution exr:lkern-eta-pair
Kaynaktaki `p.1`, `Prod.fst p` demektir; bu, değeri `proj Prod 0 p` izdüşümü olan bir tanımdır. `p ≡ (p.1, p.2)` için 1'den 8'e kadar olan adımlar cevap vermez: `p` bir değişkendir, sağ tarafın başında `Prod.mk` kurucusu vardır ve iki başta da uygulanabilecek bir δ-adımı yoktur. Adım 9, yani yapılar için η, `Prod.fst p` ile `proj Prod 0 p`'yi ve `Prod.snd p` ile `proj Prod 1 p`'yi karşılaştırır ve her karşılaştırma bir δ-adımından sonra başarılı olur.

İki fonksiyon için adım 1'in hızlı testi iki λ-terimini parça parça karşılaştırır. Bağlı değişkenlerin tiplerinin ikisi de `Nat × Nat`'tır ve gövdeler yeni bir `q` değişkeni için `q` ile `(q.1, q.2)`'dir, bu da yine ilk denetimdir. Yani iki denetim de yapılar için η'yı kullanır, hiçbiri fonksiyonlar için η'yı kullanmaz, çünkü ikincinin iki tarafı da λ-terimidir. Fonksiyonlar için η kuralına, bir taraf λ-terimi değilse ihtiyaç vardır; örneğin `f` bir değişkenken `f ≡ fun x => f x` denetiminde.
:::

::: solution exr:lkern-axioms-std
`Nat.add_comm`, ikinci argüman üzerinde özyineleme ile ve yine özyinelemeyle ispatlanan `Nat.zero_add` ve `Nat.succ_add` lemmalarıyla ispatlanır. Özyineleme `Nat`'ın özyineleyicisine derlenir ve yeniden yazmalar `Eq.mpr` ile `congrArg` olur. Bu sabitlerin hiçbiri bir aksiyoma ulaşmaz, bu yüzden liste boştur.

`Classical.em` içinde `Classical.choice`, $u$'yu, $v$'yi ve özelliklerini tanımlayan `choose` ve `choose_spec` aracılığıyla girer. `propext`, iki gerektirmeden $U\,x = V\,x$ eşitliğini kuran `hpred` içinde girer. `Quot.sound`, bu eşitlikleri $U = V$ eşitliğine çeviren `funext` aracılığıyla girer (@thm:lkern-funext).
:::

::: solution exr:lkern-funext-steps
Tanımsal olarak eşit değildirler. Denetim, `n` değişkeni için `0 + n` ve `n` gövdelerini karşılaştırır ve `Nat.add 0 n` takılı kalır, çünkü `Nat.add` ikinci argümanı üzerinde özyineleme yapar. Lean, `f = g` için `rfl`'i reddeder.

İspat, @thm:lkern-funext teoreminin terimidir; burada $E\,k\,k' := \forall x,\ k\,x = k'\,x$, $e := \lambda q\,x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\lambda k\,k'\,p.\,p\,x)\,q$ ve $h := \mathrm{Nat.zero\_add}$'dir. $h$'nin tipi $\forall n,\ 0 + n = n$ olup β-adımlarından sonra $E\,f\,g$'dir. $\mathrm{congrArg}\,e\,(\mathrm{Quot.sound}\,h)$ teriminin tipi $e\,(\mathrm{Quot.mk}\,E\,f) = e\,(\mathrm{Quot.mk}\,E\,g)$'dir ve çekirdek bunu $f = g$ ile karşılaştırır. İkisinin de başı `Eq`'dur, bu yüzden adım 7 argümanları karşılaştırır. Solda bir β-adımı, $e\,(\mathrm{Quot.mk}\,E\,f)$'yi $\lambda x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\ldots)\,(\mathrm{Quot.mk}\,E\,f)$ λ-terimine çevirir. Burada $f$ de bir λ-terimidir, bu yüzden hızlı test fonksiyonlar için η olmadan gövdeleri karşılaştırır. `Quot.lift`'in ι-adımı $(\lambda k.\,k\,x)\,f$ verir ve iki β-adımı, $f$'nin gövdesi olan $0 + x$'i verir. Sağ taraf, $g$ ve $x$ ile aynıdır. Lean'de, kütüphanedeki `let`'ler açık yazılmış olarak:

```lean
theorem funext' {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}
    (h : ∀ x, f x = g x) : f = g :=
  let eqv (f g : (x : α) → β x) : Prop := ∀ x, f x = g x
  let extfunApp (q : Quot eqv) (x : α) : β x :=
    Quot.lift (fun (f : (x : α) → β x) => f x) (fun _ _ h => h x) q
  congrArg extfunApp (Quot.sound h)

theorem zfun : (fun n : Nat => 0 + n) = (fun n => n) := funext Nat.zero_add
```

`#print axioms` ikisi için de `[Quot.sound]` verir.
:::

::: solution exr:lkern-quot-iota
$F\,(\mathrm{Quot.mk}\,r\,7)$, $\mathrm{Quot.lift}\,(\lambda n.\,n \% 2)\,h\,(\mathrm{Quot.mk}\,r\,7)$'dir. @eq:lkern-quot-iota eşitliğinin ι-adımı $(\lambda n.\,n \% 2)\,7$ verir ve bir β-adımı $7 \% 2$ verir. Bu `HMod.hMod 7 2`'dir, δ-adımları onu `Nat.mod 7 2`'ye açar ve @prop:lkern-nat-literals önermesinin aritmetiği 1 literalini verir. Sağ taraftaki `1` aynı literale açılır, bu yüzden `rfl` başarılı olur.

`q` değişkeni için $\mathrm{Quot.lift}\,(\lambda n.\,n \% 2)\,h\,q$ terimi zayıf baş normal biçimindedir: ι-adımı son argümanda `Quot.mk` ister ve `q` bir değişkendir. @def:lkern-defeq tanımının hiçbir adımı onu 1 literaliyle ilişkilendirmez, bu yüzden Lean `rfl`'i reddeder. `F q = 1` eşitliği, `Quot.ind` ile ya da başka yolla, her `q` için ispatlanamaz da, çünkü $F\,(\mathrm{Quot.mk}\,r\,8) = 0$'dır.
:::

::: solution exr:lkern-read-export
19'dan 21'e kadar olan ifadeler `s z`, `s (s z)` ve `P (s (s z))`'dir, 23 ise `P two`'dur. Satır 24, bağlayıcısının adı `h` (16 numaralı ad), tipi 21 ve gövdesi 23 olan Π-tipidir. Gövde `bvar 0`'ı kullanmaz, bu yüzden bu `P (s (s z)) → P two` okudur. Satır 25, gövdesi `bvar 0` olan `fun h : P (s (s z)) => h`'dır. Son satır, adı 15 numaralı ad olan, tipi 24 ve değeri 25 olan teoremdir: `two_eq`'dur. Tablolar ayrıdır, bu yüzden 16 numaralı ad ile 16 numaralı ifade farklı nesnelerdir. Denetlemek için çekirdek, değerin `P (s (s z)) → P (s (s z))` tipini çıkarır ve 24 ile karşılaştırır. Bu, `P (s (s z)) ≡ P two` gerektirir: δ `two`, δ `twice`, β ve β, yani @sec:lkern-print-axioms kısmındaki iz.
:::

::: solution exr:lkern-native-decide
`theorem nd : (12345 : Nat) * 6789 = 83810205 := by native_decide` için Lean 4.36.0 `'nd' depends on axioms: [nd._native.native_decide.ax_1_1]` yazdırır. Aksiyomun tipi `decide (12345 * 6789 = 83810205) = true`'dur ve `nd`'nin değeri, `instDecidableEqNat` örneğine ve aksiyoma uygulanmış `of_decide_eq_true`'dur. `checkaxioms`, bu aksiyom üç standart aksiyomdan biri olmadığı için `nd`'yi reddeder (@prop:m3l-axioms-check). İfade doğrudur ama ispatı, çekirdeğin denetlemediği bir derleyici çalıştırmasına dayanır. Yanlış bir ifade: `def liar (n : Nat) : Bool := true` ve `@[implemented_by liar] def g (n : Nat) : Bool := false` ile `native_decide`, `g 0 = true`'yu ispatlar, `rfl` ise `g 0 = false`'u ispatlar ve ikisi `False`'u verir. Bunu `implemented_by` özniteliği mümkün kılar.
:::

::: solution exr:lkern-compute-axioms
Şu dosyayı alın:

```lean
theorem c1 : 2 + 2 = 4 := rfl
theorem c2 (f : Nat → Nat) : (fun x => f x + 0) = f := funext fun _ => rfl
theorem c3 (p : Prop) : p ∨ ¬p := Classical.em p
```

Bunu `lean Cmp.lean -o Cmp.olean` ile derleyin ve `LEAN_PATH=. leanexport Cmp -- c1 c2 c3 > cmp.ndjson` ile dışa aktarın. Bu, 160 bildirimli 3672 satır yazar. Sonra `lkern -axioms -only c1,c2,c3 cmp.ndjson` şunu yazdırır:

```text
read 3672 lines, 160 declarations
'c1' does not depend on any axioms
'c2' depends on axioms: [Quot.sound]
'c3' depends on axioms: [propext, Classical.choice, Quot.sound]
```

ve Lean 4.36.0'daki `#print axioms` aynı üç satırı yazdırır. `c1` literaller üzerindeki aritmetikle denetlenir, `c2` `funext`'i ve dolayısıyla `Quot.sound`'u kullanır, `c3` ise `Classical.em`'i kullanır. `lkern -check cmp.ndjson` hemen `stopped: Eq has universe parameters` ile durur. Dışa aktarım bağımlılıkları önce listeler ve `Eq`, @alg:lkern-check algoritmasının parçası dışında kalan ilk bildirimdir; bu parçada evren parametresi ve tümevarımsal tip yoktur.
:::

::: solution exr:lkern-diaconescu-lean
Bu ispat, `Classical.em` yerine `Classical.choose` ve `Classical.choose_spec` kullanır:

```lean
theorem diaconescu (p : Prop) : p ∨ ¬p := by
  let U : Prop → Prop := fun x => x = True ∨ p
  let V : Prop → Prop := fun x => x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  have hu : U (Classical.choose exU) := Classical.choose_spec exU
  have hv : V (Classical.choose exV) := Classical.choose_spec exV
  -- if p holds, U = V, so the two choices are equal
  have same : p → Classical.choose exU = Classical.choose exV := by
    intro hp
    have hUV : U = V := funext fun x =>
      propext ⟨fun _ => Or.inr hp, fun _ => Or.inr hp⟩
    have hch : ∀ (eU : ∃ x, U x) (eV : ∃ x, V x),
        Classical.choose eU = Classical.choose eV := by
      rw [hUV]; intro _ _; rfl
    exact hch exU exV
  rcases hu with hu | hp
  · rcases hv with hv | hp
    · right
      intro hp
      have e := same hp
      rw [hu, hv] at e
      exact e ▸ trivial
    · exact Or.inl hp
  · exact Or.inl hp
```

Lean 4.36.0 bunu kabul eder ve `#print axioms diaconescu` `[propext, Classical.choice, Quot.sound]` yazdırır. `rw [hUV]`'den sonraki `rfl` ispat ilgisizliğidir: iki taraf da $\exists x,\ V\,x$ önermesinin bir ispatının `choose`'udur. Son satır, $\mathrm{True} = \mathrm{False}$ eşitliğini `False`'un bir ispatına çevirir.
:::

::: solution exr:lkern-diaconescu-bool
$U\,b := (b = \mathrm{true}) \vee p$ ve $V\,b := (b = \mathrm{false}) \vee p$ olsun. Bunlar `true` ve `false` için sol tarafları sayesinde geçerlidir ve seçim, $U\,u$ ve $V\,v$ olan $u$ ve $v$'yi verir. $p$ geçerliyse her $b$ için $U\,b \leftrightarrow V\,b$ olur, `propext` $U\,b = V\,b$ verir, fonksiyon genişlemesi $U = V$ verir ve @thm:lkern-diaconescu ispatındaki gibi, ispat ilgisizliği $u = v$ verir. $U\,u$ ya da $V\,v$'nin sağ tarafı geçerliyse $p$ geçerlidir. Aksi hâlde $u = \mathrm{true}$ ve $v = \mathrm{false}$ olur ve $u \neq v$ olduğundan $\neg p$ elde edilir.

Yalnızca $u \neq v$ adımı değişir: `true` ve `false`, `Bool`'un farklı kurucularıdır ve `Bool.noConfusion`, `False` ispatına dolambaç yapmadan `true = false` eşitliğini çürütür. Bu ispat hâlâ `propext`'i kullanır: $U\,b$ ve $V\,b$ tanımsal olarak eşit olmayan farklı önermelerdir ve $U = V$ onların eşit olmasını gerektirir. Her ispatın buna ihtiyaç duyduğunu göstermiyoruz. Lean 4.36.0'da bu sürüm `[propext, Classical.choice, Quot.sound]`'a bağlıdır.
:::

::: solution exr:lkern-funext-proof
@thm:lkern-funext ispatında çekirdek, $e\,(\mathrm{Quot.mk}\,E\,f)$'yi β-, ι- ve β-adımlarıyla $\lambda x.\,f\,x$'e çevirir ve aynı adımlar $e\,(\mathrm{Quot.mk}\,E\,g)$'yi $\lambda x.\,g\,x$'e çevirir. İki λ-terimi gövdeleriyle karşılaştırılır, bu yüzden fonksiyonlar için η olmadan terimin tipi $(\lambda x.\,f\,x) = (\lambda x.\,g\,x)$'e tanımsal olarak eşittir ve terim bu eşitliği ispatlar.

Her $f$ için $f = \lambda x.\,f\,x$ eşitliğinin ispatlanabilir olduğunu varsayın. O zaman yukarıdaki terim ile simetri ve geçişkenlik gereğince $f = \lambda x.\,f\,x = \lambda x.\,g\,x = g$ olur, yani `funext` geçerlidir. Tersine, `funext`'i varsayın. $(\lambda y.\,f\,y)\,x$ bir β-adımıyla $f\,x$'e indirgendiği için $\lambda x.\,\mathrm{rfl}$, $\forall x,\ f\,x = (\lambda y.\,f\,y)\,x$ önermesini ispatlar ve `funext` $f = \lambda x.\,f\,x$ verir.
:::

::: solution exr:lkern-axiom-closure-go
$G$, ayrıtları @def:lkern-axiom-dependency tanımındaki kullanımlar olan çizge olsun; bunları `Deps` listeler. O zaman $D(d)$, $G$ içinde $d$'den erişilebilen aksiyomların kümesidir. Tarjan'ın yöntemi güçlü bağlantılı bileşenleri, her bileşen, ayrıtının gittiği her bileşenden sonra gelecek biçimde çıkarır. Bir $C$ bileşeni için program, $S(C)$'yi, $C$ içindeki aksiyomlar ve $C$'den kendisine bir ayrıt gelen her $C'$ bileşeninin $S(C')$ kümesiyle birlikte kurar.

Her $C$ içindeki $d$ için $S(C) = D(d)$ olduğunu, çıktı sırası üzerinde tümevarımla gösteririz. $C$'den kendisine bir ayrıt gelen her $C'$, $C$'den önce gelir, bu yüzden üyeleri $d'$ için $S(C') = D(d')$'dir. $d$'den çıkan bir yol ya $C$ içinde kalır ya da bir $C'$'ye giden bir ayrıtla ondan ayrılır. Yani $d$'den erişilebilen bir aksiyom ya $C$ içindedir ya da bir $D(d')$ içindedir ve $S(C)$ içindedir. Tersine, $C$'nin üyeleri birbirine erişir ve bu ayrıt aracılığıyla her $C'$'ye erişir, bu yüzden $S(C)$'nin her elemanına $d$'den erişilebilir. Bir aksiyom kendi bileşenindedir ve kendisine erişir. Program her kümeyi `Cmp` ile sıralar, bu `Name.lt`'dir (@prop:lkern-print-axioms) ve aynı biçimde yazdırır.
:::

::: solution exr:lkern-eta-structure-proof
$s = S.\mathrm{mk}\,\vec{p}\,(\mathrm{proj}\,S\,0\,t) \dots (\mathrm{proj}\,S\,(n-1)\,t)$ olsun. Önce $t$'nin başı bir tanım olsun. Adım 5'te $s$'nin başı bir kurucudur ve $t$'nin başı bir tanımdır, bu yüzden çekirdek $t$'yi açar. $t_0 = t$ olsun ve $t_{j+1}$, $t_j$'nin bir δ-adımından ve `whnf_core`'dan sonraki hâli olsun; başı tanım olmayan $t_k$'ya kadar. Denetimin $t_j \equiv s$ eşitliğini ispatladığını $k - j$ üzerinde tümevarımla gösteririz. $j = k$ için denetim adım 9'a $t_k$ ile ulaşır ve $\mathrm{proj}\,S\,i\,t$ ile $\mathrm{proj}\,S\,i\,t_k$'yı karşılaştırır. Bunlar aynı alanın iki izdüşümüdür ve adım 6, $t$ ile $t_k$'yı karşılaştırır, aynı $k$ δ-adımı bunları birleştirir. $j < k$ için $t_j \equiv s$ denetimi, bir δ-adımıyla $t_{j+1} \equiv s$ denetimine gider ve bu, tümevarımla başarılı olur.

Şimdi $t$'nin zayıf baş normal biçimi $S.\mathrm{mk}\,\vec{p}\,\vec{a}$ olsun. δ-adımlarından sonra iki tarafın da başı $S.\mathrm{mk}$ olur ve adım 7 argümanları karşılaştırır. Parametreler eşittir. $s$'nin $i$ numaralı alanı $\mathrm{proj}\,S\,i\,t$'dir ve aynı δ-adımları ile @def:lkern-whnf tanımının izdüşüm adımı bunu $a_i$'ye indirger. Yani argümanlar eşittir ve denetim başarılı olur.
:::

::: solution exr:lkern-diaconescu1975
İki küme de $\{0, 1\}$'in alt kümesidir ve $p$ formülüyle ayırma aksiyomundan elde edilir. $0 \in A$ ve $1 \in B$ olduğundan ikisi de boş değildir ve seçim aksiyomu, $\{A, B\}$ üzerinde $f(A) \in A$ ve $f(B) \in B$ olan bir $f$ verir. $f(A) = 1$ ise $1 = 0 \vee p$ olur, yani $p$. $f(B) = 0$ ise aynı yolla $p$ olur. Aksi hâlde $f(A) = 0$ ve $f(B) = 1$'dir. $p$ geçerli olsaydı, genişleme aksiyomu gereğince $A = \{0, 1\} = B$ olurdu ve $f(A) = f(B)$ bir çelişki verirdi, yani $\neg p$. Her durumda $p \vee \neg p$ elde edilir ve ispat üçüncü hâlin olmazlığını kullanmaz: her durum ayrımı, $\{0, 1\}$'in iki elemanının eşitliği üzerindedir ve bu karar verilebilirdir.

Kümelerin genişleme aksiyomu hem `propext`'in hem `funext`'in yerini alır: aynı elemanlara sahip olduklarında $A$ ile $B$'yi eşit yapar, tıpkı `propext` ve `funext`'in $U$ ile $V$'yi eşit yapması gibi. $f$ kümeler üzerinde bir fonksiyon olduğundan $f(A)$ yalnızca $A$'ya bağlıdır. Lean'de bu adım ispat ilgisizliğine ihtiyaç duydu. Goodman ve Myhill bu ispatı yapıcı küme teorisi için verdi [@goodman1978].
:::

::: solution exr:lkern-carneiro2019
$\mathrm{id}_\alpha\,(\mathrm{id}_\beta\,e)$ terimini alın; burada $\mathrm{id}_\tau : \tau \to \tau$'dur. $e : \gamma$ ve $\gamma \Leftrightarrow \beta$ olduğundan denetim $\mathrm{id}_\beta\,e$'yi $\beta$ tipinde kabul eder. $\beta \Leftrightarrow \alpha$ olduğundan sonra $\mathrm{id}_\alpha\,(\mathrm{id}_\beta\,e)$'yi $\alpha$ tipinde kabul eder. Terim bir δ-adımı ve bir β-adımıyla $\mathrm{id}_\alpha\,e$'ye indirgenir. Bu terim için denetim $\gamma \Leftrightarrow \alpha$ gerektirir ve bu başarısız olur, bu yüzden terimi $\alpha$ tipinde, hatta her tipte reddeder. Yani indirgeme, çekirdeğin karar verdiği bağıntı için tipleri korumaz; geçişken olan tanımsal eşitlik için korur. Bu, Carneiro'nun Kısım 3.1.2'sindeki örnektir [@carneiro2019] ve @sec:cic-limits kısmı bu türden $\alpha$, $\beta$ ve $\gamma$ tipleri verir.
:::
