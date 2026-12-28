---
title: Çözümler
source: content/F7-type-theory/03-curry-howard/solutions.md
source_hash: "9efaf044"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cuho-correspondence
1. $\lambda x_1{:}p.\lambda x_2{:}q.x_1$, tipi $p \to q \to p$.
2. Türetim yoktur. $f(f x)$ içinde ${\to}\mathrm{E}$ kuralı $f x$ terimine $q$ tipini verir, ama dıştaki $f$ için $p$ tipinde bir argüman gerekir. Program şunu yazar: `(→E) f needs p, but f x has type q`.
3. Üç terim vardır: $\lambda x{:}p.\lambda y{:}p.\lambda z{:}p.x$ ve gövdesi $y$ ya da $z$ olan aynı terimler. Bu tipte, redeksi olmayan kapalı bir terim, $p$ tipinde bir değişkenin çevresinde üç $\lambda$'dan oluşur, çünkü $p$ tipinde hiçbir değişken bir argümana uygulanamaz. Üç türetim de vardır: tek bir $p$ varsayımının üstünde üç ${\to}\mathrm{I}$ kuralı bulunur ve bu üç kuraldan biri varsayımı kapatır.
:::

::: answer chk:cuho-connectives
1. $\lambda x_1{:}p \wedge q.\operatorname{fst} x_1$.
2. $\lambda h{:}p \vee q \to r.\langle \lambda x{:}p.h(\operatorname{inl}_q x), \lambda y{:}q.h(\operatorname{inr}_p y) \rangle$.
3. Soldaki ${\vee}\mathrm{I}$ için `Or.inl`, ${\bot}\mathrm{E}$ için `False.elim`. `h.1` terimi soldaki ${\wedge}\mathrm{E}$'dir.
:::

::: answer chk:cuho-normalization
1. Bu, $\bot$ türünden bir dolambaçtır: $\operatorname{snd}$ eleme kuralının ana kısmı bir aborttur. İndirgenmiş terimi $\operatorname{abort}_q f$ olur.
2. Üç adım. $\to$ türündeki adım $\lambda a{:}p.\lambda b{:}q.\langle \operatorname{snd} \langle a, b \rangle, \operatorname{fst} \langle a, b \rangle \rangle$ terimini verir, $\wedge$ türündeki iki adım da $\lambda a{:}p.\lambda b{:}q.\langle b, a \rangle$ normal biçimini verir.
3. İki terim de normaldir. Her ikisinde de tek eleme kuralı case'dir ve ana kısmı $x$ değişkenidir; bir giriş kuralı, bir abort ya da bir case değildir.
:::

::: answer chk:cuho-inhabitation
1. $(p \to q \to r) \to q \to p \to r$ hedefi üç $\lambda$ verir: $x_1 : p \to q \to r$, $x_2 : q$ ve $x_3 : p$. $r$ hedefi için yalnızca $x_1$'in $r$'de biten bir yolu vardır ve bu yol $p$ ile $q$ tipinde argümanlar ister; bunlar $x_3$ ve $x_2$'dir. Terim $\lambda x_1{:}p \to q \to r.\lambda x_2{:}q.\lambda x_3{:}p.x_1 x_3 x_2$'dir.
2. Dört yol vardır. Boş yol $p \wedge (q \to r)$ tipinde biter, $\operatorname{fst}$ yolu $p$'de biter, $\operatorname{snd}$ yolu $q \to r$'de biter, $\operatorname{snd}$ yolunu bir uygulamanın izlediği yol $r$'de biter. Yalnızca sonuncusu, $q$ tipinde bir argüman ister.
3. Hedef $q$ değişkenidir. $(p \to q) \to p$ tipinin yolları $(p \to q) \to p$ ve $p$'de biter, $p$ tipinin yolu da $p$'de biter. Hiçbir yol $q$'da ya da $\bot$'de bitmez, bu yüzden @alg:cuho-inhabit algoritmasının 5. adımı hiçbir şey bulamaz.
:::

::: answer chk:cuho-kripke
1. Hiçbir dünya $\neg p$'yi zorlamaz, çünkü $w_1$, $p$'yi zorlar ve iki dünyanın da üstündedir. Bu yüzden iki dünya da $\neg\neg p$'yi zorlar ve ikisi de $p \to \neg\neg p$'yi zorlar.
2. $V(w_0) = \{p\}$ ve $V(w_1) = \{p, q\}$ olacak biçimde $w_0 \leq w_1$ alın. Hiçbir dünya $\neg q$'yu zorlamaz, çünkü $w_1$, $q$'yu zorlar. Bu yüzden iki dünya da $\neg q \to \neg p$'yi zorlar. Ama $w_0$, $p$'yi zorlar, $q$'yu zorlamaz; yani $w_0 \nVdash p \to q$. Böylece $w_0$ formülü zorlamaz.
3. Tek dünyalı bir modelde zorlama, dünyanın değerlemesi altında doğruluktur ve klasik bir totoloji her değerleme altında doğrudur.
:::

::: answer chk:cuho-classical
1. $\neg(\neg(\neg\neg p \to \neg\neg q) \wedge \neg\neg\neg r)$.
2. $\lambda k{:}\neg\neg\bot.k(\lambda x{:}\bot.x)$ ve $\lambda k{:}\neg\neg\neg p.\lambda c{:}p.k(\lambda j{:}\neg p.j c)$.
3. Hayır. `#print axioms t`, `t`'nin hiçbir aksiyona bağlı olmadığını yazar. Terim, @sec:cuho-bhk kısmındaki terimdir, yalnızca Lean'in adlarıyla yazılmıştır.
:::

## Alıştırmalar

::: solution exr:cuho-term-of-derivation
1. $\lambda x_1{:}p \to q.\lambda x_2{:}p \wedge r.\langle x_1(\operatorname{fst} x_2), \operatorname{snd} x_2 \rangle$, tipi $(p \to q) \to p \wedge r \to q \wedge r$.
2. $\lambda x_1{:}p \vee q.\operatorname{case} x_1 \operatorname{of} \operatorname{inl} x_2 \Rightarrow \operatorname{inr}_q x_2 \mid \operatorname{inr} x_3 \Rightarrow \operatorname{inl}_p x_3$, tipi $p \vee q \to q \vee p$.
3. $\lambda x_1{:}\neg(p \vee \neg p).x_1(\operatorname{inr}_p(\lambda x_2{:}p.x_1(\operatorname{inl}_{\neg p} x_2)))$, tipi $\neg\neg(p \vee \neg p)$.
:::

::: solution exr:cuho-derivation-of-term
`cuho -derive` türetimleri yazar: her kuralın adından sonra sonucu, öncülleri ise bir adım içeride gelir:

```text
→I 1  (p → q → r) → q → p → r
  →I 2  q → p → r
    →I 3  p → r
      →E  r
        →E  q → r
          [1]  p → q → r
          [3]  p
        [2]  q
```

```text
→I 1  (p → q) → p → q
  →I 2  p → q
    →E  q
      →E  p → q
        →I 3  (p → q) → p → q
          →I 4  p → q
            →E  q
              [3]  p → q
              [4]  p
        [1]  p → q
      →E  p
        →I 5  p → p
          [5]  p
        [2]  p
```

İkinci türetimde, her redeks için bir tane olmak üzere iki dolambaç vardır. ${\to}\mathrm{I}^{3}$ kuralı, sonucu $p \to q$ olan üstteki ${\to}\mathrm{E}$ kuralının ana öncülüdür; ${\to}\mathrm{I}^{5}$ kuralı da sonucu $p$ olan ${\to}\mathrm{E}$ kuralının ana öncülüdür. `cuho -normalize` birincisini kaldırır, bu da $(\lambda b{:}p.f b)((\lambda c{:}p.c) a)$ yeni dolambacını oluşturur. Toplamda $\to$ türünden üç adım gerekir. Normal biçim $\lambda f{:}p \to q.\lambda a{:}p.f a$'dır.
:::

::: solution exr:cuho-three-p
1. $\lambda x{:}p.\lambda y{:}p.x$ ve $\lambda x{:}p.\lambda y{:}p.y$. @chk:cuho-correspondence içindeki gibi, bu tipte kapalı bir normal terim, bir değişkenin çevresinde iki $\lambda$'dan oluşur. Yani iki normal türetim vardır: $p$ varsayımını alttaki ${\to}\mathrm{I}$ kuralı ya da üsttekisi kapatır.
2. $f$'nin $n$ kez uygulandığı $\lambda f{:}p \to p.\lambda x{:}p.f^n x$ terimleri ve $\lambda f{:}p \to p.f$ kapalı ve normaldir, hepsi de birbirinden farklıdır. @lem:stlc-closed-normal gereğince ($o$ yerine $p$ temel tipi alınarak), tipin bütün kapalı normal terimleri bunlardır. Yani $(p \to p) \to p \to p$ tipinin sonsuz sayıda normal ispatı vardır, her Church sayısı için bir tane.
:::

::: solution exr:cuho-de-morgan
1. Üç terim şunlardır:
$$ \lambda k{:}\neg(p \vee q).\langle \lambda x{:}p.k(\operatorname{inl}_q x), \lambda y{:}q.k(\operatorname{inr}_p y) \rangle, $$
$$ \lambda h{:}\neg p \wedge \neg q.\lambda d{:}p \vee q.\operatorname{case} d \operatorname{of} \operatorname{inl} x \Rightarrow \operatorname{fst} h\,x \mid \operatorname{inr} y \Rightarrow \operatorname{snd} h\,y, $$
$$ \lambda d{:}\neg p \vee \neg q.\lambda c{:}p \wedge q.\operatorname{case} d \operatorname{of} \operatorname{inl} x \Rightarrow x(\operatorname{fst} c) \mid \operatorname{inr} y \Rightarrow y(\operatorname{snd} c). $$
2. $V(w_0) = \emptyset$ olan bir $w_0$ köküyle, onun üstünde $V(w_1) = \{p\}$ ve $V(w_2) = \{q\}$ olan iki dünya $w_1$ ve $w_2$ alın. Hiçbir dünya $p \wedge q$'yu zorlamaz, bu yüzden her dünya $\neg(p \wedge q)$'yu zorlar. $w_0$ dünyası, $w_1$ yüzünden $\neg p$'yi zorlamaz; $w_2$ yüzünden $\neg q$'yu zorlamaz. Yani $w_0 \nVdash \neg p \vee \neg q$ ve $w_0$ koşullu önermeyi zorlamaz. `cuho -kripke` bu modeli yazar.
:::

::: solution exr:cuho-remove-detour
1. $M$ terimi $q \vee (p \to p)$ tipindedir. `cuho -derive` türetimi yazar:

```text
→E  q ∨ (p → p)
  →I 1  ((p → p) ∨ q → q ∨ (p → p)) → q ∨ (p → p)
    →E  q ∨ (p → p)
      [1]  (p → p) ∨ q → q ∨ (p → p)
      ∨I1  (p → p) ∨ q
        →I 2  p → p
          [2]  p
  →I 3  (p → p) ∨ q → q ∨ (p → p)
    ∨E 4,5  q ∨ (p → p)
      [3]  (p → p) ∨ q
      ∨I2  q ∨ (p → p)
        [4]  p → p
      ∨I1  q ∨ (p → p)
        [5]  q
```

2. İz üç adımdır:

```text
0  → detour   (λf:(p → p) ∨ q → q ∨ (p → p).f (inl[q] (λy:p.y))) (λs:(p → p) ∨ q.case s of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v)
1  → detour   (λs:(p → p) ∨ q.case s of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v) (inl[q] (λy:p.y))
2  ∨ detour   case inl[q] (λy:p.y) of inl u ⇒ inr[q] u | inr v ⇒ inl[p → p] v
3  normal     inr[q] (λy:p.y)
```

İlk adım, fonksiyonun türetimini, yani alttaki ${\to}\mathrm{I}^{3}$ kuralını $[1]$ varsayımının yerine koyar. İkinci adım, $(p \to p) \vee q$ için ${\vee}\mathrm{I1}$ türetimini $[3]$ varsayımının yerine koyar ve ${\vee}\mathrm{E}$ kuralının ana öncülü artık bir giriş kuralı olur. Üçüncü adım sol dalı alır; $p \to p$ türetimi $[4]$'ün yerine geçer. Normal türetim şudur: $[2]$ varsayımı $p$, altında sonucu $p \to p$ olan ${\to}\mathrm{I}^{2}$, onun altında da sonucu $q \vee (p \to p)$ olan ${\vee}\mathrm{I2}$.

3. $\operatorname{inr}_q(\lambda y{:}p.y)$ normal biçimi sağ tarafı, yani $p \to p$'yi ispatlar.
:::

::: solution exr:cuho-search-by-hand
`cuho -inhabit` ağaçları şunlardır:

```text
⊢ ((p → q) → r) → q → r   λx1
  (p → q) → r ⊢ q → r   λx2
    (p → q) → r, q ⊢ r   try x1: x1 (λx3:p.x2)
      (p → q) → r, q ⊢ p → q   λx3
        (p → q) → r, p, q ⊢ q   try x2: x2
term: λx1:(p → q) → r.λx2:q.x1 (λx3:p.x2)
```

```text
⊢ ¬¬(¬¬p → p)   λx1
  ¬(¬¬p → p) ⊢ ⊥   try x1: x1 (λx2:¬¬p.abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3))))
    ¬(¬¬p → p) ⊢ ¬¬p → p   λx2
      ¬(¬¬p → p), ¬¬p ⊢ p   try x2: abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3)))
        ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx3
          p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   try x2, then x1: x1 (λx4:¬¬p.x3)
            p, ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx4: fail
              p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   repeats a goal above: fail
            p, ¬(¬¬p → p), ¬¬p ⊢ ¬¬p → p   λx4
              p, ¬(¬¬p → p), ¬¬p ⊢ p   try x4, then x3: x3
                p, ¬(¬¬p → p), ¬¬p ⊢ ¬p   λx5: fail
                  p, ¬(¬¬p → p), ¬¬p ⊢ ⊥   repeats a goal above: fail
term: λx1:¬(¬¬p → p).x1 (λx2:¬¬p.abort[p] (x2 (λx3:p.x1 (λx4:¬¬p.x3))))
```

İkinci ağaçta $p, \neg(\neg\neg p \to p), \neg\neg p \vdash \bot$ hedefini $x_1$ karşılar. Arama önce $x_2 : \neg\neg p$ değişkenini dener; bu değişken $\neg p$ ister. Bu hedef $p$ için bir $\lambda$ verir ve $p$ zaten kümede olduğundan yeni hedef üstündeki hedefle aynıdır, bu yüzden 2. adımda başarısız olur. Aşağıda da aynısı olur: arama $p$ hedefi için $x_4 : \neg\neg p$ değişkenini dener ve o da $\neg p$ ister. Başarısızlıklar yalnızca bunlardır. Terim şöyle okunur. $x_1$, $\neg\neg p \to p$ önermesini çürütsün. $p$'nin bir $x_3$ ispatı, $\neg\neg p \to p$ için $\lambda x_4.x_3$ ispatını verir; bu da $x_1$ ile çelişir, yani $\neg p$ doğrudur. O zaman $x_2 : \neg\neg p$ ile $\bot$ elde ederiz, abort ile de $p$'yi. Bu, $\neg\neg p \to p$ önermesini ispatlar ve $x_1$ ile yine çelişir.
:::

::: solution exr:cuho-kripke-refute
İlk üçünde, $V(w_0) = \emptyset$ olan $w_0$ kökünü ve üstünde iki dünyayı alın: $V(w_1) = \{p\}$ olan $w_1$ ve $V(w_2) = \{q\}$ olan $w_2$. Her durumda $w_0$ formülü zorlamaz.

1. $w_0 \nVdash p \to q$, çünkü $w_1$, $p$'yi zorlar, $q$'yu zorlamaz; $w_0 \nVdash q \to p$ de $w_2$ yüzündendir.
2. Hiçbir dünya $p \wedge q$'yu zorlamaz, bu yüzden her dünya $(p \wedge q) \to r$'yi zorlar. 1. maddedeki gibi, $w_0 \nVdash p \to r$ ($w_1$ yüzünden) ve $w_0 \nVdash q \to r$ ($w_2$ yüzünden).
3. Her dünyanın üstünde $w_1$ ya da $w_2$ vardır, bu yüzden hiçbir dünya $\neg(p \vee q)$'yu zorlamaz ve $w_0 \Vdash \neg\neg(p \vee q)$. Ama $w_2 \Vdash \neg p$, yani $w_0 \nVdash \neg\neg p$; ve $w_1 \Vdash \neg q$, yani $w_0 \nVdash \neg\neg q$.
4. $w_0$ kökünü ve üstünde iki dünyayı alın: $V(w_1) = \{p\}$ olan $w_1$ ve $V(w_2) = \emptyset$ olan $w_2$. $w_2$ dünyası $\neg p$'yi zorlar, bu yüzden $w_0$ ve $w_2$ dünyaları $\neg\neg p$'yi zorlamaz; $\neg\neg p$'yi zorlayan tek dünya $w_1$'dir ve o da $p$'yi zorlar. Yani $w_0 \Vdash \neg\neg p \to p$. Ama $w_0 \nVdash p$ ve $w_0 \nVdash \neg p$ ($w_1$ yüzünden).

`cuho -kripke` bu modelleri yazar.
:::

::: solution exr:cuho-disjunction-use
1. $\vdash_{\mathrm{i}} (p \to q) \vee (q \to p)$ olsaydı, @prop:cuho-disjunction gereğince $\vdash_{\mathrm{i}} p \to q$ ya da $\vdash_{\mathrm{i}} q \to p$ olurdu. Sezgici bir türetim aynı zamanda klasik bir türetimdir, yani ikisinden biri bir totoloji olurdu. Ama $p \to q$, $p$ doğru ve $q$ yanlış olduğunda yanlıştır; $q \to p$ ise öbür durumda yanlıştır. Aynı biçimde, $p$ doğru olduğunda $\neg p$ yanlıştır ve $p$ yanlış olduğunda $\neg\neg p$ yanlıştır; yani $\nvdash_{\mathrm{i}} \neg p \vee \neg\neg p$.
2. Hayır. Formül bir tikel evetleme değildir, bu yüzden disjonksiyon özelliği onun hakkında hiçbir şey söylemez. Peirce yasası ve $\neg\neg p \to p$ için @sec:cuho-inhabitation kısmındaki aramaya ya da @sec:cuho-kripke kısmındaki iki dünyalı model gibi bir Kripke modeline ihtiyaç vardır.
:::

::: solution exr:cuho-twenty
1. $(\neg q \to \neg p) \to p \to q$ için model, @chk:cuho-kripke içindeki 2. maddenin modelidir. $((p \to q) \to q) \to (q \to p) \to p$ için modelde $w_0 \leq w_1$ vardır, $V(w_0) = \emptyset$ ve $V(w_1) = \{p\}$. Hiçbir dünya $q$'yu zorlamaz, bu yüzden iki dünya da $q \to p$'yi zorlar. Hiçbir dünya $p \to q$'yu zorlamaz, çünkü $w_1$, $p$'yi zorlar, $q$'yu zorlamaz; bu yüzden iki dünya da $(p \to q) \to q$'yu zorlar. Ama $w_0 \nVdash p$.
2. $\lambda x_1{:}\neg\neg\neg p.\lambda x_2{:}p.x_1(\lambda x_3{:}\neg p.x_3 x_2)$ teriminde $x_3 x_2$ uygulamasının tipi $\bot$'dir, yani $\lambda x_3{:}\neg p.x_3 x_2 : \neg\neg p$ ve onun $x_1$ ile uygulaması $\bot$ tipindedir. İki $\lambda$, $\neg\neg\neg p \to \neg p$ tipini verir. Şu terimde
$$ \lambda x_1{:}\neg\neg p \to \neg\neg q.\lambda x_2{:}\neg(p \to q).x_2(\lambda x_3{:}p.\operatorname{abort}_q(x_1(\lambda x_4{:}\neg p.x_4 x_3)(\lambda x_4{:}q.x_2(\lambda x_5{:}p.x_4)))), $$
$\lambda x_4{:}\neg p.x_4 x_3$ terimi $\neg\neg p$ tipindedir, bu yüzden onun $x_1$ ile uygulaması $\neg\neg q$ tipindedir. $\lambda x_5{:}p.x_4$ terimi $p \to q$ tipindedir, bu yüzden $\lambda x_4{:}q.x_2(\lambda x_5{:}p.x_4)$ terimi $\neg q$ tipindedir. İkisinin uygulaması $\bot$ tipindedir, abort $q$ verir, $\lambda x_3$ ise $p \to q$ verir ve $x_2$ buna uygulanır.
3. `cuho -inhabit` şunu bulur:
$$ \lambda x_1{:}\neg((\neg p \to p) \to p).x_1(\lambda x_2{:}\neg p \to p.x_2(\lambda x_3{:}p.x_1(\lambda x_4{:}\neg p \to p.x_3))). $$
$(\neg p \to p) \to p$ önermesinin çürütüldüğü $x_1$ varsayımı altında, $p$'nin bir $x_3$ ispatı formül için $\lambda x_4.x_3$ ispatını ve dolayısıyla bir çelişki verir; yani $\neg p$ doğrudur ve $x_2$ onu $p$'ye çevirir.
:::

::: solution exr:cuho-lean-terms
```lean
theorem syl' (p q r : Prop) : (p → q) ∧ (q → r) → p → r := fun h a => h.2 (h.1 a)
theorem orSwap (p q : Prop) : p ∨ q → q ∨ p := fun h => h.elim Or.inr Or.inl
theorem deMorgan1 (p q : Prop) : ¬(p ∨ q) → ¬p ∧ ¬q :=
  fun k => ⟨fun a => k (Or.inl a), fun b => k (Or.inr b)⟩
theorem deMorgan2 (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) :=
  fun d c => d.elim (fun n => n c.1) (fun n => n c.2)
theorem efq (p q : Prop) : p → ¬p → q := fun a n => absurd a n
theorem dne (p : Prop) : ¬¬p → p := fun h => Classical.byContradiction h
#print axioms syl'
#print axioms orSwap
#print axioms deMorgan1
#print axioms deMorgan2
#print axioms efq
#print axioms dne
```

`#print axioms`, ilk beşinin hiçbir aksiyona bağlı olmadığını yazar. `dne` için `[propext, Classical.choice, Quot.sound]` yazar. `Classical.byContradiction` ispatı, Lean'in `Classical.choice` aksiyomundan ispatladığı üçüncü hâlin olmazlığını kullanır; @sec:cuho-classical kısmında da söylendiği gibi. Bir aksiyom gereklidir: $\neg\neg p \to p$ tipinin bu bölümdeki λ-hesabında kapalı bir terimi yoktur; arama ve iki dünyalı model bunu gösterir.
:::

::: solution exr:cuho-negative-compute
1. $(p \wedge \neg q)^{\mathrm{N}} = \neg\neg p \wedge \neg\neg\neg q$, $(\neg\neg p \to p)^{\mathrm{N}} = \neg\neg\neg\neg p \to \neg\neg p$ ve $(p \vee \neg p)^{\mathrm{N}} = \neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$.
2. $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_1(\lambda x_3{:}\neg\neg p.x_3 x_2)$. Burada $x_3 x_2 : \bot$, yani $x_1$'in argümanı $\neg\neg\neg p$ tipindedir.
3. İki $\lambda$'dan sonra hedef $\bot$'dir; $x_1 : \neg\neg\neg\neg p$ ve $x_2 : \neg p$. Arama önce en son değişkeni dener; $x_2$'nin $\bot$'ye giden ve $p$ isteyen bir yolu vardır. $p$ hedefi için $x_2$ ve $x_1$ yolları $\bot$'de biter, bu yüzden arama abortları dener, önce $x_2$'yi. $x_2$ yolu yine $p$ ister; bu, kendini tekrarlayan bir hedeftir ve başarısız olur. $x_1$ yolu $\neg\neg\neg p$ ister ve arama orada başarılı olur: $\lambda x_3$ kurar, $\neg p$ isteyen $x_3$'ü uygular ve $\lambda x_4$ kurar. $x_4 : p$ ile $\bot$ hedefinde önce $x_3 : \neg\neg p$ dener, bu tekrarlanan bir hedefte başarısız olur; sonra $x_2$'yi $x_4$ argümanıyla dener. Terim şudur: $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(x_1(\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))$. Arama bulduğu ilk terimi döndürür, bu yüzden $\bot$ hedefi için $x_1$'i hiç denemez.
:::

::: solution exr:cuho-stable-facts
1. $\lambda k{:}\neg\neg(C \wedge D).\lambda n{:}\neg C.k(\lambda x{:}C \wedge D.n(\operatorname{fst} x))$.
2. $\lambda k{:}\neg\neg(C \to D).\lambda c{:}C.\lambda n{:}\neg D.k(\lambda f{:}C \to D.n(f c))$.
3. $\lambda h{:}\neg\neg C \wedge \neg\neg D.\lambda n{:}\neg(C \wedge D).\operatorname{fst} h(\lambda c{:}C.\operatorname{snd} h(\lambda d{:}D.n \langle c, d \rangle))$.

Her terimde en içteki uygulama $\bot$ tipindedir. $C = p$ ve $D = q$ için `TypeOf` üç terimi de kontrol eder.
:::

::: solution exr:cuho-glue
1. $A$ üzerinde tümevarımla. Değişken, $\bot$, $\wedge$ ve $\vee$ durumları yalnızca $v$ dünyasına bakar ya da tümevarım hipotezinden çıkar. $A \to B$ için, $K$ modelinin $u \geq v$ dünyalarının hepsi $K_w$ içindedir, çünkü $u \geq v \geq w$; ve bunlar $K_w$ modelinin $u \geq v$ dünyalarıdır. Yani $\to$ koşulu iki modelde de aynı soruyu sorar ve tümevarım hipotezi $A$ ile $B$ için aynı yanıtları verir.
2. @thm:cuho-kripke-complete gereğince $w_1 \nVdash A$ olan bir dünyası bulunan sonlu bir model vardır; 1. madde gereğince $K_{w_1}$ modeli sonludur, kökü $w_1$'dir ve onda $w_1 \nVdash A$. Bu $K_1$'dir; $K_2$ de aynı biçimde elde edilir. $K$ modelinin dünyaları $K_1$'in, $K_2$'nin dünyaları ve $r$ olsun; sıralamalar $K_1$ ile $K_2$'nin sıralamalarıdır ve her $u$ dünyası için $r \leq u$ olsun. Bu bir kısmi sıralamadır ve $V$ monotondur, çünkü $V(r)$ boştur. $K$ içinde $r_1$'in üstündeki dünyalar $K_1$'in dünyalarıdır, bu yüzden 1. madde gereğince $K$ içinde $r_1 \nVdash A$. $r \Vdash A$ olsaydı, @lem:cuho-persistence gereğince $r_1 \Vdash A$ olurdu, bu yanlıştır. Yani $r \nVdash A$, aynı biçimde $r \nVdash B$ ve dolayısıyla $r \nVdash A \vee B$.
3. @prop:cuho-kripke-sound gereğince her modelin her dünyası türetilebilir bir formülü zorlar. Yani $\nvdash_{\mathrm{i}} A \vee B$. Bu, @prop:cuho-disjunction önermesini şu biçimde ispatlar: $\vdash_{\mathrm{i}} A \vee B$ ise $\vdash_{\mathrm{i}} A$ ya da $\vdash_{\mathrm{i}} B$.
:::

::: solution exr:cuho-unravel
1. $T$ içindeki bir dizi, birbirinden farklı dünyaların bir $w_0 < \dots < w_k$ zinciridir, bu yüzden $k < |W|$ ve $T$ sonludur. “Başlangıç parçasıdır” bağıntısı bir kısmi sıralamadır. Bir dizinin altındaki diziler onun başlangıç parçalarıdır ve bunlar bir zincir oluşturur; $(w)$ her dizinin başlangıç parçasıdır, bu yüzden sıralama $(w)$ köklü bir ağaçtır. $s$, $s'$ dizisinin başlangıç parçasıysa, $s$'nin son dünyası $s'$'nin son dünyasından küçük ya da ona eşittir; bu yüzden $T$'nin $V$ fonksiyonu monotondur.
2. $A$ üzerinde tümevarımla. $s$ dizisinin son dünyası $u$ olsun. $\to$ dışındaki durumlar doğrudandır. $K$ içinde $u \Vdash A \to B$ olsun ve $T$ içinde $s' \geq s$, $A$'yı zorlasın. $s'$'nin son dünyası $u'$ için $u' \geq u$ olur ve $u'$, tümevarım hipotezi gereğince $A$'yı zorlar; bu yüzden $B$'yi zorlar ve $s' \Vdash B$. Tersine, $T$ içinde $s \Vdash A \to B$ olsun ve bir $v \geq u$, $K$ içinde $A$'yı zorlasın. $v = u$ ise $s' = s$ alın; değilse $u < v$ ve $s'$, $s$'nin ardından $v$ gelen dizidir. İki durumda da $s' \geq s$ ve tümevarım hipotezi gereğince $s'$, $A$'yı zorlar; yani $s' \Vdash B$ ve $v \Vdash B$.
3. $K$ içinde $w \nVdash A$ ise 2. madde gereğince $T$ içinde $(w) \nVdash A$ ve $T$ sonlu bir ağaçtır.
:::

::: solution exr:cuho-glivenko
1. $A$ üzerinde tümevarımla. $v \geq w$ olan tek dünya $w$'dir, bu yüzden ancak ve ancak “$w \Vdash B$ ise $w \Vdash C$” geçerliyse $w \Vdash B \to C$ olur; bu, $\to$ doğruluk tablosudur. Öbür durumlar $\wedge$ ile $\vee$ doğruluk tablolarıdır ve $\bot$ yanlıştır.
2. $w$'den başlayın ve şimdiki dünyanın kesin olarak üstünde bir dünya olduğu sürece böyle bir dünyaya gidin. Yoldaki dünyalar birbirinden farklıdır, bu yüzden yürüyüş $|W|$'den az adım sonra, $w$'nin üstündeki bir maksimal dünyada durur.
3. $\nvdash_{\mathrm{i}} \neg\neg A$ olsun. @thm:cuho-kripke-complete gereğince sonlu bir modelin $w \nVdash \neg\neg A$ olan bir dünyası vardır; yani bir $v \geq w$, $\neg A$'yı zorlar. $u$, $v$'nin üstündeki bir maksimal dünya olsun. O zaman kalıcılık gereğince $u \Vdash \neg A$, yani $u \nVdash A$ ve 1. madde gereğince $A$ formülü $V(u)$ değerlemesi altında yanlıştır. Yani $A$ bir totoloji değildir.
4. $A = \neg\neg p \to p$ için Glivenko $\neg\neg(\neg\neg p \to p)$ verir; çeviri ise $\neg\neg\neg\neg p \to \neg\neg p$'dir. $A = p \vee \neg p$ için Glivenko $\neg\neg(p \vee \neg p)$ verir; çeviri ise $\neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$'dir. Glivenko, tüm formülün önüne tek bir çift değilleme koyar; çeviri ise çift değillemeleri değişkenlere ve tikel evetlemelere koyar. Birinci mertebeden mantıkta yalnızca çeviri işe yarar: klasik teorem $\forall x.(P x \vee \neg P x)$ için $\neg\neg \forall x.(P x \vee \neg P x)$ formülü sezgici olarak türetilemez; Gödel ve Gentzen çevirisi ise $(\forall x.A)^{\mathrm{N}} = \forall x.A^{\mathrm{N}}$ ile genişler.
:::

::: solution exr:cuho-linear
1. $w$ bir dünya olsun ve $w \nVdash p \to q$ ile $w \nVdash q \to p$ olsun. O zaman bir $v \geq w$, $p$'yi zorlar ve $q$'yu zorlamaz; bir $u \geq w$ da $q$'yu zorlar ve $p$'yi zorlamaz. Sıralama doğrusaldır, yani $v \leq u$ ya da $u \leq v$. $v \leq u$ ise kalıcılık gereğince $u \Vdash p$ olur, bu yanlıştır. $u \leq v$ ise $v \Vdash q$ olur, bu da yanlıştır. Yani $w$ iki koşullu önermeden birini zorlar.
2. $w \nVdash \neg p$ olsun. O zaman bir $v \geq w$, $p$'yi zorlar. Her $u \geq w$ için modelin, $u$ ile $v$'nin üstünde bir $t$ dünyası vardır ve kalıcılık gereğince $t \Vdash p$; yani $u \nVdash \neg p$. Böylece $w$'nin üstündeki hiçbir dünya $\neg p$'yi zorlamaz ve $w \Vdash \neg\neg p$.
3. Soldaki model doğrusaldır, dolayısıyla yönlendirilmiştir. Ortadaki ve sağdaki modeller doğrusal değildir ve yönlendirilmiş de değildir, çünkü iki üst dünyalarının üstünde ortak bir dünya yoktur. Ortadaki model $\neg p \vee \neg\neg p$'yi çürütür, bu yüzden 2. madde gereğince yönlendirilmiş olamaz.
:::

::: solution exr:cuho-howard1980
1. Her kuralda $x$ bir birey değişkeni ve $t$ dilin bir terimidir:
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \lambda x.M : \forall x.A}\ {\forall}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : \forall x.A}{\Gamma \vdash M t : A[x := t]}\ {\forall}\mathrm{E} $$
$$ \dfrac{\Gamma \vdash M : A[x := t]}{\Gamma \vdash \langle t, M \rangle : \exists x.A}\ {\exists}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : \exists x.A \quad \Gamma, y : A \vdash N : C}{\Gamma \vdash \operatorname{let} \langle x, y \rangle = M \operatorname{in} N : C}\ {\exists}\mathrm{E} $$
${\forall}\mathrm{I}$ kuralında $x$, $\Gamma$'nın formüllerinde serbest değildir. ${\exists}\mathrm{E}$ kuralında $x$, $C$ içinde ve $\Gamma$'nın formüllerinde serbest değildir. Bunlar özdeğişken koşullarıdır.
2. Dolambaçlar şunlardır: $\forall$ türünden $(\lambda x.M) t \to M[x := t]$ ve $\exists$ türünden $\operatorname{let} \langle x, y \rangle = \langle t, M \rangle \operatorname{in} N \to N[x := t][y := M]$. Bir $\operatorname{let}$'in elemesi, case'de olduğu gibi bir sıra değiştirme dönüşümü verir. İspatlar bir lemma kullanır: $\Gamma \vdash M : A$ ise $\Gamma[x := t] \vdash M[x := t] : A[x := t]$; burada $\Gamma[x := t]$, $\Gamma$'nın her formülünde $x$ yerine $t$ koyar. Bu, türetim üzerinde tümevarımla geçerlidir, çünkü $x$ yerine $t$ konunca her kural yine bir kural olarak kalır. $\forall$ için $x$, $\Gamma$ içinde serbest değildir, bu yüzden ${\forall}\mathrm{I}$ kuralının $\Gamma \vdash M : A$ öncülü ve lemma $\Gamma \vdash M[x := t] : A[x := t]$ verir. $\exists$ için lemma, $\Gamma, y : A \vdash N : C$ üzerine uygulanınca $\Gamma, y : A[x := t] \vdash N[x := t] : C$ verir, çünkü $x$, $\Gamma$ ve $C$ içinde serbest değildir; @prop:stlc-substitution ile $\Gamma \vdash M : A[x := t]$ birlikte $\Gamma \vdash N[x := t][y := M] : C$ verir.
3. $\forall x.A$'nın bir $M$ ispatı, bir $t$ terimini $A[x := t]$'nın bir ispatına götüren bir fonksiyondur ve sonucun tipi argümanla değişir. Bu, bağımlı fonksiyonların tipidir, yani Bölüm 7'deki $\Pi$ tipi. $\exists x.A$'nın bir $\langle t, M \rangle$ ispatı, ikinci parçasının $A[x := t]$ tipinin birinci parçaya bağlı olduğu bir ikilidir; bu, Bölüm 7'deki $\Sigma$ tipidir. Lean'de `∀ x, A x` bir $\Pi$ tipidir ve `∃ x, A x` için `Exists.intro` kurucusu böyle bir ikiliyi alır.
:::

::: solution exr:cuho-statman1979
$\varphi$ bulunuşunun üstünde bağlanan değişkenlerin bir $v$ değerlemesi için $\Delta_v$ kümesi, $v(p)$ doğruysa $t_p$'yi, yanlışsa $f_p$'yi içersin. Bu değişkenler $\varphi$'nin serbest değişkenlerini kapsar. $\varphi$'nin $v$ altında ancak ve ancak $\Gamma, \Delta_v \vdash_{\mathrm{i}} a_\varphi$ ise doğru olduğunu $\varphi$ üzerinde tümevarımla ispatlarız. $\varphi = \Phi$ için $\Delta_v$ boştur ve bu, iddianın kendisidir.

$\varphi$, $v$ altında doğruysa: bir $p$ değişkeni için $t_p \in \Delta_v$ olur ve $t_p \to a_\varphi$ formülü $a_\varphi$'yi verir; $\neg p$ için $f_p$ ile aynıdır. $\psi \wedge \chi$ ve $\psi \vee \chi$ için tümevarım hipotezini ve duruma ait formülleri kullanın. $\forall p.\psi$ için $\psi$, $v$ altında hem $p$ doğru alındığında hem de $p$ yanlış alındığında doğrudur; bu yüzden tümevarım hipotezi $\Gamma, \Delta_v, t_p \vdash a_\psi$ ve $\Gamma, \Delta_v, f_p \vdash a_\psi$ verir. O zaman ${\to}\mathrm{I}$, $t_p \to a_\psi$ ve $f_p \to a_\psi$ verir ve duruma ait formül $a_\varphi$'yi verir. $\exists p.\psi$ için ikisinden biri yeterlidir.

$\Gamma, \Delta_v \vdash a_\varphi$ ise: @thm:cuho-normalization gereğince $a_\varphi$'nin normal bir terimi vardır. Tip bir atomdur ve $\wedge$, $\vee$ ya da $\bot$ yoktur; bu yüzden @lem:cuho-normal-shape gereğince terim bir $x\,N_1 \cdots N_k$ omurgasıdır ve $x$'in tipindeki yol $a_\varphi$'de biter. Bir koşullu önermenin yolu, koşullu önermede ya da oklarından birinin sağ tarafında biter. $a_\varphi$ atomu, son atom olarak yalnızca $\Gamma$'nın $\varphi$ bulunuşuna ait formüllerindedir ve başka formüllerde yalnızca bir okun solunda geçer. Yani $x$, $\varphi$'ye ait formüllerden biridir ve $N_i$ onun argümanlarıdır. $\varphi = p$ ise $N_1$, $t_p$'nin bir terimidir. $\Gamma$'nın hiçbir formülü $t_p$'de bitmez, bu yüzden $N_1$'in başı $\Delta_v$ içindedir ve $t_p \in \Delta_v$ olur: $p$ doğrudur. $\neg p$ durumu aynıdır. $\wedge$ ve $\vee$ için argümanlar $a_\psi$'nin ya da $a_\chi$'nin ya da ikisinin terimlerini verir ve tümevarım hipotezi uygulanır. $\forall p.\psi$ için argümanlar $t_p \to a_\psi$ ve $f_p \to a_\psi$ tiplerindedir. Yeni bir değişkene uygulanınca $\Gamma, \Delta_v, t_p \vdash a_\psi$ ve $\Gamma, \Delta_v, f_p \vdash a_\psi$ verirler. $p$ bir kez bağlandığı için $\Delta_v$ ne $t_p$ ne de $f_p$ içerir; yani bunlar, $v$'yi genişleten iki değerlemenin $\Delta$ kümeleridir. Tümevarım hipotezi $\psi$'nin ikisi altında da doğru olduğunu söyler, dolayısıyla $\varphi$ doğrudur. $\exists p.\psi$ durumu, tek bir argümanla aynıdır.

$\Gamma$ kümesinde, bir alt formülün her bulunuşu için en çok iki formül vardır ve her biri en çok beş atom içerir. Bu yüzden, $C_i$ formülleri $\Gamma$'dan olmak üzere $C_1 \to \dots \to C_m \to a_\Phi$ formülünün boyutu $\Phi$'nin boyutunda doğrusaldır. Bu formül ancak ve ancak $\Phi$ doğruysa doludur. Her nicelenmiş Boole formülü, bağlı değişkenler yeniden adlandırılarak ve $\neg$ içeri taşınarak polinom zamanda alıştırmadaki biçime getirilebilir. Nicelenmiş Boole formüllerinin doğruluğu PSPACE-tamdır, bu yüzden $\to$ için doluluk problemi PSPACE-zordur.
:::
