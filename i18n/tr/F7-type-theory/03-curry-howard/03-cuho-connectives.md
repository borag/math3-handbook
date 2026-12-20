---
title: Tümel evetleme, tikel evetleme ve yanlışlık
source: content/F7-type-theory/03-curry-howard/03-cuho-connectives.md
source_hash: "c580ae50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, öbür bağlaçları eşlemeye ekler. F2'deki $\wedge$, $\vee$ ve $\bot$ kuralları, Bölüm 2'deki birer terim kurucusu olur. $\bot$, kurucusu olmayan bir tiptir. @thm:cuho-curry-howard ispatı bunların her biri için bir durumla sürer. Lean aynı terimleri F4'ün kullandığı adlarla yazar.

## Kurallar terim kurucuları olarak

F2'nin kuralları (@def:pnd-rule) @fig:pnd-rule-chart içindeki kurallardır. Çarpımların ve toplamların tipleme kuralları ise @sec:stlc-rules içindeki kurallardır. $A \times B$ yerine $A \wedge B$, $A + B$ yerine $A \vee B$ yazarsak mantığın her kuralı, terimleri silinmiş bir tipleme kuralı olur:

| F2 kuralı | Sonucun terimi | Öncüllerin verdiği |
| --- | --- | --- |
| $n$ etiketli $A$ varsayımı | $x_n$ | |
| ${\to}\mathrm{I}^{n}$ | $\lambda x_n{:}A.M$ | $M : B$ |
| ${\to}\mathrm{E}$ | $M N$ | $M : A \to B$, $N : A$ |
| ${\wedge}\mathrm{I}$ | $\langle M, N \rangle$ | $M : A$, $N : B$ |
| ${\wedge}\mathrm{E}$, sol | $\operatorname{fst} M$ | $M : A \wedge B$ |
| ${\wedge}\mathrm{E}$, sağ | $\operatorname{snd} M$ | $M : A \wedge B$ |
| ${\vee}\mathrm{I}$, sol | $\operatorname{inl}_B M$ | $M : A$ |
| ${\vee}\mathrm{I}$, sağ | $\operatorname{inr}_A M$ | $M : B$ |
| ${\vee}\mathrm{E}^{m,n}$ | $\operatorname{case} M \operatorname{of} \operatorname{inl} x_m \Rightarrow N_1 \mid \operatorname{inr} x_n \Rightarrow N_2$ | $M : A \vee B$, $N_1 : C$, $N_2 : C$ |
| ${\bot}\mathrm{E}$ | $\operatorname{abort}_A M$ | $M : \bot$ |
| RAA | yok | |

${\vee}\mathrm{E}$ kuralı iki varsayım kümesini kapatır: birincisi, ilk $C$'nin türetiminde $m$ etiketli $A$ varsayımları, ikincisi, ikinci $C$'nin türetiminde $n$ etiketli $B$ varsayımlarıdır. Case terimi de iki değişkeni aynı biçimde bağlar: $x_m$'i $N_1$ içinde, $x_n$'i $N_2$ içinde. Burada $A \vee B$ ispatının BHK okuması iş başındadır: case terimi, $M$ ispatının hangi tarafı verdiğine bakar ve o tarafın koluyla devam eder.

$\bot$ tipinin kendine ait bir terim kurucusu yoktur ve onu üreten bir indirgeme de yoktur. Bu boş tiptir. $\operatorname{abort}_A M$ terimi, $\bot$'nin bir $M$ ispatından herhangi bir $A$ formülünün ispatının yapılabileceğini söyler. @sec:cuho-normalization kısmında ispatlandığı gibi $\bot$'nin kapalı terimi olmadığından bu, boş bir bağlamda hiçbir zaman olmaz. $\neg A$ değillemesi, boş tipe giden fonksiyonların $A \to \bot$ tipidir: $\neg A$'nın bir ispatı, $A$'nın her ispatını $\bot$'nin bir ispatına çevirir ve böylece $A$'nın ispatı olmadığını gösterir.

RAA'nın terim kurucusu yoktur. Basit tipli hesabın hiçbir teriminin tipi $\neg\neg p \to p$ değildir. @sec:cuho-inhabitation ve @sec:cuho-kripke bunu iki yolla ispatlar. @sec:cuho-classical, RAA için bir terimin ne yapması gerektiğini söyler.

## İspatın durumları

@sec:cuho-correspondence içindeki @prop:cuho-proof-to-term ispatı, koşullu önerme durumlarını verdi. Yeni durumlar tabloyu izler ve bunlardan ikisini veriyoruz.

$D$, ${\vee}\mathrm{E}^{m,n}$ ile bitiyorsa, öncül türetimleri olan $A \vee B$'nin $D_0$'ı, $C$'nin $D_1$'i ve $C$'nin $D_2$'si, tümevarım hipoteziyle $M$, $N_1$ ve $N_2$ terimlerini verir. $D_1$'in $m$ etiketli açık varsayımları $A$ formülüne sahiptir, bu yüzden $N_1$, $\Delta, x_m : A$ bağlamında tiplenir. $N_2$ de aynı biçimde $\Delta, x_n : B$ bağlamında tiplenir. Zayıflatma ve case için tipleme kuralı $\Delta \vdash \operatorname{case} M \operatorname{of} \operatorname{inl} x_m \Rightarrow N_1 \mid \operatorname{inr} x_n \Rightarrow N_2 : C$ sonucunu verir. Ters yönde, bir case terimi, bağlı iki değişkeninin etiketleriyle ${\vee}\mathrm{E}$ kuralı olur.

$D$, sonucu $A$ olan ${\bot}\mathrm{E}$ ile bitiyorsa, $\bot$'nin öncül türetimi $\Delta \vdash M : \bot$ sonucunu verir. Terimler için ${\bot}\mathrm{E}$ kuralı da $\Delta \vdash \operatorname{abort}_A M : A$ sonucunu verir. ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$ ve ${\vee}\mathrm{I}$ durumlarında kapatma yoktur ve bu durumlar ${\to}\mathrm{E}$ durumu gibi ilerler. Böylece @prop:cuho-proof-to-term ve @thm:cuho-curry-howard bütün bağlaçlar için geçerlidir: $A$, $\Gamma$'nın formüllerinden oluşan bir bağlamda bir ispat terimine ancak ve ancak $\Gamma \vdash_{\mathrm{i}} A$ ise sahiptir.

## Üç terim çıkarma

F2 paketi kuralları `andI`, `andE1`, `andE2`, `orI1`, `orI2`, `orE` ve `botE` olarak yazar ve `Extract`'ın bunların her biri için bir durumu vardır. İşte bu biçimde üç türetim ve `Extract`'ın verdiği terimler:

```text
(impI 1 {(p ∨ q) → (q ∨ p)} (orE 2 3 {q ∨ p} (hyp 1 {p ∨ q})
  (orI2 {q ∨ p} (hyp 2 {p})) (orI1 {q ∨ p} (hyp 3 {q}))))
λx1:p ∨ q.case x1 of inl x2 ⇒ inr[q] x2 | inr x3 ⇒ inl[p] x3 : p ∨ q → q ∨ p

(impI 1 {((p → q) ∧ (q → r)) → (p → r)} (impI 2 {p → r} (impE {r}
  (andE2 {q → r} (hyp 1 {(p → q) ∧ (q → r)}))
  (impE {q} (andE1 {p → q} (hyp 1 {(p → q) ∧ (q → r)})) (hyp 2 {p})))))
λx1:(p → q) ∧ (q → r).λx2:p.snd x1 (fst x1 x2) : (p → q) ∧ (q → r) → p → r

(impI 1 {p → (¬p → q)} (impI 2 {¬p → q} (botE {q} (impE {⊥} (hyp 2 {¬p}) (hyp 1 {p})))))
λx1:p.λx2:¬p.abort[q] (x2 x1) : p → ¬p → q
```

Birincisi, Bölüm 2'deki yer değiştirmenin bir toplam üzerindeki hâlidir. ${\vee}\mathrm{E}$'nin $2$ ve $3$ etiketleri, bağlı değişkenlerin adları olur. İkincisi şöyle okunur: $p \to q$'nun bir ispatı ile $q \to r$'nin bir ispatından oluşan bir $x_1$ ikilisi ve $p$'nin bir $x_2$ ispatı verildiğinde, ilk yarıyı $x_2$'ye, ikinci yarıyı da sonuca uygulayın. Üçüncüsü, F2'nin ex falso quodlibet kuralının bir terim olarak hâlidir: $x_2$'nin $x_1$'e uygulanması $\bot$'nin bir ispatıdır ve abort onu $q$'nun bir ispatı yapar.

## Aynı terimler Lean'de

F4, önermeleri tip olarak okudu (@def:typ-propositions-as-types) ve her ispatı bir terim olarak sakladı (@def:tac-proof-term). Terimler, tablodakilerdir ve yalnızca adları farklıdır. Lean'de `A ∧ B`, `And.intro` kurucusu ile `h.1` ve `h.2` diye yazılan `And.left` ve `And.right` izdüşümlerine sahip `And A B` yapısıdır. `A ∨ B`, `Or.inl` ve `Or.inr` kurucuları ile `Or.elim` eleyicisine sahip `Or A B`'dir. `False`'un kurucusu yoktur ve `False.elim` eleyicisi vardır. `¬A` ise `A → False` olarak tanımlanır. Şu komutlar

```lean
#check @And.intro
#check @Or.elim
#check @False.elim
#check @absurd
```

bu terim kurucularının tiplerini yazdırır:

```text
@And.intro : ∀ {a b : Prop}, a → b → a ∧ b
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
@False.elim : {C : Sort u_1} → False → C
@absurd : {a : Prop} → {b : Sort u_1} → a → ¬a → b
```

`Or.elim h f g`, iki kolu fonksiyon olarak verilen case terimidir. `absurd a na` ise üçüncü çıkarmanın $\operatorname{abort}_B(na\,a)$ terimidir. Yukarıdaki üç terim ve @sec:cuho-bhk içindeki $\neg\neg(A \vee \neg A)$ terimi, şu adlarla Lean terimleridir:

```lean
variable (A B C : Prop)
example : A ∨ B → B ∨ A := fun h => h.elim (fun a => Or.inr a) (fun b => Or.inl b)
example : (A → B) ∧ (B → C) → A → C := fun h a => h.2 (h.1 a)
example : A → ¬A → B := fun a na => absurd a na
example : ¬¬(A ∨ ¬A) := fun k => k (Or.inr (fun a => k (Or.inl a)))
```

Lean bunların her birini kontrol eder. Lean bağlayıcılardaki tiplere ihtiyaç duymaz, çünkü onları iki nokta üst üsteden sonraki tipten alır. `Or.inl` ve `Or.inr` üzerindeki tiplere de ihtiyaç duymaz, çünkü toplamın eksik yarısını beklenen tipten alır. `(fun h a => h.2 (h.1 a) : ∀ {A B C : Prop}, (A → B) ∧ (B → C) → A → C)` olarak kontrol edilen ikinci terim `fun {A B C} h a => h.right (h.left a)` olarak yazdırılır: Lean üç önermeyi argüman olarak ekler ve izdüşümleri adlarıyla yazar.

`And`, `Or` ve `False` tipleri Lean'e yerleşik değildir. Bunlar, kütüphanede Bölüm 8'in yöntemleriyle tanımlanmış tümevarımsal tiplerdir ve eleyicileri o bölümün özyineleyicileridir. Yani Lean'de tablo iki sistem arasındaki bir eşleme değildir: F4'ün söylediği gibi mantık, tip teorisinin bir parçasıdır. Bir teorem terimini saklar ve `#print` onu gösterir. `theorem syl : (A → B) → (B → C) → A → C := fun f g a => g (f a)` için `#print syl` çıktısı `fun A B C f g a => g (f a)` olur ve `#print axioms syl`, teoremin hiçbir aksiyona bağlı olmadığını söyler.

::: check chk:cuho-connectives
1. `(impI 1 {(p ∧ q) → p} (andE1 {p} (hyp 1 {p ∧ q})))` türetiminin ispat terimini verin.
2. $(p \vee q \to r) \to (p \to r) \wedge (q \to r)$ tipinde kapalı bir terim verin.
3. Lean'de sol ${\vee}\mathrm{I}$ için `h.1`, `Or.inl`, `False.elim` ifadelerinden hangisini, ${\bot}\mathrm{E}$ için hangisini kullanırdınız?
:::
