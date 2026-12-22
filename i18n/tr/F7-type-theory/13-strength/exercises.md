---
title: Alıştırmalar
source: content/F7-type-theory/13-strength/exercises.md
source_hash: "20a47ebc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tstr-two-sets {level=1}
$X = \{0, 1\}$ olsun. $[\![o \to o]\!]$ kümesinin elemanlarını ve $[\![o \times o]\!]$ kümesinin elemanlarını listeleyin. $[\![(o \to o) \times o]\!]$ ve $[\![o \to o + o]\!]$ kümelerinin elemanlarını sayın (@sec:tstr-set-model).
:::

::: exercise exr:tstr-stuck-double {level=1}
@alg:tstr-canonical algoritmasını `double (choice Nat (Nonempty.intro Nat 1))` üzerinde elle çalıştırın. Hangi tur durur, kaç tane `Nat.succ` sayılır ve onu hangi sabit engeller?
:::

::: exercise exr:tstr-stronger {level=1}
Her çift için hangi teorinin daha güçlü olduğunu ya da çiftin eş tutarlı olduğunu söyleyin. Kullandığınız sonucun adını yazın. Çiftler şunlardır: Peano aritmetiği ve $\mathsf{PA}_2$; ZFC ve $\mathsf{ZFC}_1$; ZFC ve Lean; $\mathsf{ZFC}_1$ ve $\mathrm{CIC}_3$.
:::

::: exercise exr:tstr-count-functionals {level=2}
$X = \{0, 1\}$ üzerinde $[\![(o \to o) \to o]\!]$ ve $[\![(o \to o) \to o \to o]\!]$ kümelerinin elemanlarını sayın. İkinci kümenin 256 elemanından kaç tanesi Bölüm 2'deki $N$ tipinden kapalı terimlerin değeridir? Sayıları `tstr -card` ile kontrol edin.
:::

::: exercise exr:tstr-canonicity-bool {level=2}
@thm:cic-sn hesabında, hiçbir aksiyom olmadan `Bool` için kanoniklik ispatlayın: her kapalı $t : \mathrm{Bool}$ terimi, $\mathrm{Bool.true}$ ve $\mathrm{Bool.false}$ terimlerinden tek bir tanesine tanımsal olarak eşittir.
:::

::: exercise exr:tstr-propext-model {level=2}
`propext` aksiyomunun tipi olan `∀ a b : Prop, (a ↔ b) → a = b` ifadesinin küme modelinde $\{\emptyset\}$ değerini aldığını gösterin. Sonra `∀ a : Prop, a = True ∨ a = False` ifadesinin de modelde bir elemanı olduğunu gösterin.
:::

::: exercise exr:tstr-uip-model {level=2}
`Type` içinde özdeşlik tipleri olan ve ispat ilgisizliği olmayan Martin-Löf tip teorisini, Bölüm 11'deki gibi alın. Bu teorinin küme modelinde $\mathrm{Id}_A(a, b)$ ifadesini, $a = b$ ise $\{\emptyset\}$, aksi hâlde $\emptyset$ olarak okuyun. UIP'nin bu modelde bir elemanı olduğunu gösterin ve UIP'nin değillemesinin ispatı olmadığı sonucuna varın. @thm:idty-hofmann-streicher ile birlikte bu, UIP hakkında ne söyler?
:::

::: exercise exr:tstr-separate-k3 {level=2}
@prop:tstr-finite-model gereğince, $X = \{0, 1, 2\}$ üzerinde $m < n \le 10$ olan hangi $\overline{m}, \overline{n}$ sayı terimi çiftleri aynı değeri alır? $\overline{2}$ ve $\overline{8}$ için kuralı, uzunluğu 3 olan döngü üzerinde ve $x \mapsto \min(x + 1, 2)$ fonksiyonu üzerinde kontrol edin.
:::

::: exercise exr:tstr-existence {level=2}
@thm:cic-sn hesabında `Exists` ve `Eq` ile, $p$, $\exists n : \mathrm{Nat},\ \mathrm{Nat.add}\,n\,n = \underline{6}$ ifadesinin kapalı bir ispatı olsun. Bir programın tanığı nasıl bulduğunu ve tanığın ne olduğunu açıklayın. Bu, `Classical.choice` kullanan bir ispat için neden başarısız olur?
:::

::: exercise exr:tstr-sound-compute {level=2 compute=true}
Sonlu küme modelini, Bölüm 2'nin `tstr.Terms` içindeki her tipli terimi üzerinde $k = 1, 2, 3$ ile çalıştırın ve her terimin ve normal biçiminin eşit değerler aldığını kontrol edin. Sonra normal biçimleri farklı olan ama $k = 2$ için aynı değeri alan iki terim bulun ve bunu @prop:tstr-finite-model önermesinin öngördüğünü kontrol edin.
:::

::: exercise exr:tstr-lean-zfset {level=2 lean=true}
Mathlib'li Lean'de `#check ZFSet` ve `#check @Cardinal.IsInaccessible.univ` komutlarını çalıştırın. Çıktıdaki evren düzeylerini okuyun: `ZFSet.{u}` hangi evrende bulunur ve teorem hangi kardinalin erişilemez olduğunu söyler? Mathlib ile `Cardinal.univ.{0, 1}` kardinalinin erişilemez olduğunu ve `Cardinal.{0}` tipinin kardinali olduğunu ispatlayın, ardından bunu @fig:tstr-universes içindeki $\kappa_0$ ile ilişkilendirin.
:::

::: lean exr:tstr-lean-zfset
:::

::: exercise exr:tstr-system-t {level=3}
@exr:stlc-tait1967 içindeki Gödel'in T sistemi için, $\mathbb{N}$ tipinden her kapalı normal terimin $S(\cdots(S\,0))$ biçiminde bir sayı terimi olduğunu ispatlayın. T sisteminin normalleşmesiyle T sistemi için kanoniklik sonucunu çıkarın. Sonra Peano aritmetiğinin, $\mathbb{N}$ tipinden her kapalı terim için o terimin bir sayı terimine indirgendiğini ispatladığını ama bunu tüm kapalı terimler için aynı anda ispatlamadığını açıklayın (@thm:indt-system-t-pa).
:::

::: exercise exr:tstr-set-model-sums {level=3}
@thm:tstr-set-model teoremini çarpımlara ve toplamlara genişletin. $\langle M, N \rangle$, $\mathrm{fst}\,M$, $\mathrm{snd}\,M$, $\mathrm{inl}\,M$, $\mathrm{inr}\,M$ ve $\mathrm{case}$ terimlerinin değerlerini tanımlayın ve her β-kuralının değeri koruduğunu ispatlayın.
:::

::: exercise exr:tstr-em-model {level=3}
`∀ p : Prop, p ∨ ¬p` ifadesinin küme modelinde bir elemanı olduğunu, @prop:tstr-axioms-sound kullanmadan doğrudan gösterin. Bunun Diaconescu teoremiyle (@thm:lkern-diaconescu) ve modelin aksiyomlarıyla neden uyuştuğunu açıklayın.
:::

::: exercise exr:tstr-quot-stuck {level=3}
`r : Bool → Bool → Prop` bütün çiftler için geçerli olan bağıntı olsun ve `h := Quot.sound (r := r) trivial : Quot.mk r true = Quot.mk r false` olsun. @prop:tstr-choice-breaks-canonicity önermesindeki gibi, `@Eq.rec _ (Quot.mk r true) (fun _ _ => Nat) 5 _ h` teriminin `Nat` tipinden kapalı bir terim olduğunu ve hiçbir sayı terimine tanımsal olarak eşit olmadığını gösterin.
:::

::: exercise exr:tstr-infinite-faithful {level=3}
Sonsuz bir $X$ kümesi üzerindeki modelde, farklı $\overline{m} \ne \overline{n}$ sayı terimlerinin farklı değerler aldığını gösterin. Sonra @prop:tstr-finite-model ile, $N$ tipinden iki kapalı terimin, ancak ve ancak βη-eşit iseler her sonlu $X$ üzerinde aynı değeri aldığını gösterin.
:::

::: exercise exr:tstr-werner1997 {level=4 source=werner1997}
Werner, bir kümeyi tek kurucusu `sup : Π(A : Type). (A → Set) → Set` olan `Set` tümevarımsal tipinin bir terimi olarak kodlar. `Set` üzerinde eşitliği ve üyeliği @sec:tstr-weak içindeki gibi tanımlayın, eşitliğin bir denklik bağıntısı olduğunu ispatlayın ve bu kodlama için genişleme aksiyomunu, boş küme aksiyomunu ve çift aksiyomunu ispatlayın.
:::

::: exercise exr:tstr-aczel1978 {level=4 source=aczel1978}
Aczel'in yorumunda $\mathrm{en}\,0 = \emptyset$ ve $\mathrm{en}\,(n + 1) = \mathrm{en}\,n \cup \{\mathrm{en}\,n\}$ olsun ve $\omega = \mathrm{sup}\,\mathrm{Nat}\,\mathrm{en}$ olsun. $\omega$ kümesinin sonsuzluk aksiyomunu sağladığını ispatlayın: $\emptyset \in \omega$ ve her $x \in \omega$ için $x \cup \{x\} \in \omega$. İspat, `Nat` tipinin $U$ evreninde olduğunu nerede kullanır?
:::
