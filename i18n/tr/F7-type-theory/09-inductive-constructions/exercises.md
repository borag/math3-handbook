---
title: Alıştırmalar
source: content/F7-type-theory/09-inductive-constructions/exercises.md
source_hash: "204cf49a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cic-which-rule {level=1}
Bölümün ortamında, her yargının türetimini @def:cic-judgement ile yazın ve her düğümdeki kuralı adlandırın.

1. $\mathcal{E}; \cdot \vdash \mathrm{Nat.succ}\,\mathrm{Nat.zero} : \mathrm{Nat}$
2. $\mathcal{E}; \cdot \vdash \lambda x{:}\mathrm{Nat}.\,x : \mathrm{Nat} \to \mathrm{Nat}$
3. $\mathcal{E}; \cdot \vdash \Pi A{:}\mathrm{Prop}.\,A : \mathrm{Prop}$
:::

::: exercise exr:cic-delta-step {level=1}
`double` tanımı $\lambda (n : \mathrm{Nat}).\,\mathrm{Nat.add}\,n\,n$ ifadesidir. Onun δ-adımını ve $\mathrm{double}\,1$ ifadesini zayıf baş normal biçimine götüren adımları yazın. Sonra adımları $2$ sayı terimine kadar tamamlayın ve adımların adlarını `cic -conv 'double 1' -with 2` çıktısıyla karşılaştırın.
:::

::: exercise exr:cic-is-nested {level=1}
Her bildirim için, @def:cic-nested anlamında iç içe olup olmadığını söyleyin. İç içe ise kabul edilebilir olup olmadığını da söyleyin.

1. `inductive Tm | var : Nat → Tm | app : Tm → List Tm → Tm`
2. `inductive T | mk : (Nat → T) → T`
3. `inductive T | mk : List Nat → T → T`
4. `inductive T | mk : Option T → T`
5. `inductive T | mk : (List T → Nat) → T`
:::

::: exercise exr:cic-universe-check {level=1}
Bu bildirimlerden hangileri @def:cic-inductive içindeki 5. koşulu sağlar?

1. `inductive Box : Type 1 | mk : Type → Box`
2. `inductive P : Prop | mk : Type → P`
3. `inductive S : Type | mk : (α : Type) → α → S`
4. `inductive Wrap (α : Type 1) : Type 1 | mk : α → Wrap α`
:::

::: exercise exr:cic-even-odd {level=2}
@sec:cic-inductives kısmındaki `Even` ve `Odd` tanımlarını, @prop:cic-mutual içindeki gibi `n` indisi korunarak, üç kurucusu olan tek bir `EO : Bool → Nat → Prop` ailesi olarak yazın. `Even n` ifadesini `EO true n`, `Odd n` ifadesini `EO false n` olarak tanımlayın, kurucularla `Even 2` önermesini ispatlayın ve `EO.rec` tipini yazın. Bu tipin hangi kısmı Lean'in `Even.rec` özyineleyicisindeki iki motifi verir?
:::

::: exercise exr:cic-rose-rec {level=2}
@sec:cic-inductives kısmının yazdırdığı `Rose.rec` özyineleyicisiyle, her iki motif de `fun _ => Nat` olacak şekilde, düğüm sayısını veren `size : Rose → Nat` fonksiyonunu tanımlayın. `size (Rose.node [Rose.node [], Rose.node []])` değerini ι-adımlarıyla hesaplayın ve sonucu Lean'de `rfl` ile kontrol edin.
:::

::: exercise exr:cic-four-reductions {level=2}
Şunu elle gösterin:
$$ \mathcal{E}; \cdot \vdash \mathrm{Eq.refl}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ} : \mathrm{Eq}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ}\,(\lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.add}\,x\,1), $$
ve çevrimin her adımını adlandırın. Bu, @def:cic-judgement içindeki dört çevrim türünden hangilerini kullanır ve @alg:cic-defeq bunları hangi sırayla kullanır?
:::

::: exercise exr:cic-guard-fail {level=2}
Bu sabit noktalardan hangileri @def:cic-guard içindeki koruma koşulunu sağlar? Sağlamayan her biri için başarısız olan çağrıyı adlandırın.

1. `fix half (n : nat) : nat := match n with O => O | S O => O | S (S k) => S (half k) end`
2. `fix f (n : nat) : nat := match n with O => O | S k => f (pred (S k)) end`
3. `fix g (n m : nat) {struct n} : nat := match n with O => m | S k => g k (S m) end`
4. `fix loop (n : nat) : nat := loop n`

Madde 2'deki sabit nokta her girdi için sonlanır mı?
:::

::: exercise exr:cic-imax {level=2}
Her tipin sırasını @def:cic-judgement içindeki Π kuralıyla bulun.

1. $\Pi A{:}\mathrm{Type}.\,A \to A$
2. $\Pi P{:}\mathrm{Prop}.\,P \to P$
3. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Eq}\,\mathrm{Nat}\,n\,n$
4. $\mathrm{Nat} \to \mathrm{Prop}$
5. $\Pi \alpha{:}\mathrm{Type}\,1.\,\alpha \to \mathrm{Prop}$

$\mathrm{imax}$ yerine $\max$ konursa hangi cevaplar değişir?
:::

::: exercise exr:cic-lazy-delta {level=2}
$\mathrm{quad} := \lambda (n : \mathrm{Nat}).\,\mathrm{double}\,(\mathrm{double}\,n)$ tanımını bölümün ortamına ekleyin. `Nat.add`, `double` ve `quad` için yükseklikleri verin. @alg:cic-defeq algoritmasını $\mathrm{quad}\,1 \equiv \mathrm{double}\,(\mathrm{double}\,1)$ üzerinde ve $\mathrm{double}\,(\mathrm{double}\,1) \equiv \mathrm{Nat.add}\,(\mathrm{double}\,1)\,(\mathrm{double}\,1)$ üzerinde izleyin ve adımları yazın. $\mathrm{quad}\,1 \equiv 4$ için çekirdek 32 adım atar. Tembel δ-indirgeme orada neden hiçbir adım kazandıramaz?
:::

::: exercise exr:cic-compute {level=2 compute=true}
Bölümün ortamını ve reddettiği bildirimleri yazdıran `cic -env` komutunu çalıştırın. Her özyineleyiciyi, aynı bildirim için Lean 4.36.0'daki `#print T.rec` çıktısıyla karşılaştırın ve her farkı açıklayın.
:::

::: exercise exr:cic-lean {level=2 lean=true}
Lean'de `#print Nat.rec` ve `#check @Nat.add` komutlarını çalıştırın, motifi, küçük öncülleri ve iki kuralı okuyun. `Nat.add n 0 = n` önermesini `rfl` ile ispatlayın. Sonra `Nat.add 0 n = n` önermesini `Nat.rec` ile ispatlayın ve orada `rfl`'nin neden işe yaramadığını söyleyin.
:::

::: lean exr:cic-lean
:::

::: exercise exr:cic-vec-iota {level=3}
@thm:cic-subject-reduction ispatının ι durumunu, `cic -env` komutunun yazdırdığı `Vec.rec.{1}` özyineleyicisi için, `Vec.cons α a n v` ana öncülünde elle kontrol edin. Her parçanın tipini, sol tarafın tipini, ι-adımının sağ tarafını ve onun tipini, ayrıca iki tipi eşit yapan çevrimi yazın.
:::

::: exercise exr:cic-defeq-ends {level=3}
$\mathcal{E}$ yalnızca aksiyomlar ve tanımlar içersin ve η dışarıda bırakılsın. @alg:cic-defeq algoritmasının, güçlü normalleşen iki $a$ ve $b$ teriminde sonlandığını ispatlayın. $s \to s'$ olduğunda ya da $s'$, $s$'nin öz parçası olduğunda $s \succ s'$ bağıntısını kullanın. Bu bağıntının, güçlü normalleşen bir terimden başlayan sonsuz azalan zinciri yoktur.
:::

::: exercise exr:cic-nested-twice {level=3}
`T` tipinin tek kurucusu `node : List (List T) → T` olsun. `List T` yerine `L1`, `List (List T)` yerine `L2` koyan `T'`, `L1` ve `L2` için karşılıklı bildirimi yazın. $\varphi_1 : L1 \to \mathrm{List}\,T'$ ve $\varphi_2 : L2 \to \mathrm{List}\,(\mathrm{List}\,T')$ fonksiyonlarını ve terslerini tanımlayın. @thm:cic-nested-reduction içindeki dört eşitlikten birini bunlar için ispatlayın.
:::

::: exercise exr:cic-kernel-complete {level=3}
$\mathcal{E}$, kurucularıyla birlikte `Nat` tipini içersin ve hiç tanım içermesin. Ele alınan parça, değişkenlerden, `Nat.zero` ve `Nat.succ` terimlerinden, $\lambda x{:}A.t$ λ-terimlerinden ve uygulamalardan kurulan terimler olsun. Burada her $A$ tipi `Nat` ve $\to$ ile kurulur. $t$ parçada ve $A$ ile $\Gamma$ içindeki tipler `Nat` ve $\to$ ile kurulmuşken, geçerli olan her $\mathcal{E}; \Gamma \vdash t : A$ yargısını @alg:cic-kernel algoritmasının kabul ettiğini ispatlayın. $\mathrm{Nat.rec}.\{1\}$ eklendiğinde ispat neden daha fazlasına ihtiyaç duyar?
:::

::: exercise exr:cic-coquand1990 {level=4 source=coquand1990}
Coquand ve Paulin, yapılar hesabına tümevarımsal tipler ekledi. Sayılara sahip olmanın iki yolunu karşılaştırın. Yapılar hesabında $N = \Pi X{:}*.\,X \to (X \to X) \to X$ olsun; sıfır, ardıl ve yineleme verilsin. (1) $N$ üzerinde önceli ikililerle tanımlayın ve $n$ sayı terimi üzerinde kaç adım attığını sayın. Aynısını `Nat.rec` ile tanımlayın ve adımları sayın. (2) `Nat` tümevarımsal ve $\mathrm{Nat.rec}.\{1\}$ varken $\mathrm{Eq}\,\mathrm{Nat}\,0\,1 \to \mathrm{False}$ önermesini ispatlayın. (3) Yapılar hesabının, Leibniz eşitliğiyle, $\neg(\mathrm{Eq}\,N\,0\,1)$ önermesini ispatlamadığını, $*$ sırasındaki her tipin en çok bir elemanı olduğu bir modelle gösterin.
:::

::: exercise exr:cic-werner1994 {level=4 source=werner1994}
@thm:cic-sn, $\square$ içine giden özyineleyicilere yalnızca kurucuları $\square$ içindeki bir tipte argüman almayan tümevarımsal tipler için izin verir. `U : Prop` tipinin tek kurucusu `mk : Prop → U` olsun. (1) `U` tipinin `Type` içine bir özyineleyicisi olduğunu varsayın. $\mathrm{El}\,(\mathrm{mk}\,A) \equiv A$ olacak şekilde $\mathrm{El} : U \to \mathrm{Prop}$ fonksiyonunu tanımlayın. (2) Lean'deki gibi, bir önermenin iki ispatının tanım gereği eşit olduğu bir teoride, çevrim kuralıyla `False` tipinde bir terim türetin. (3) @thm:cic-sn içindeki hangi koşul `U` tipini dışarıda bırakır ve Lean `U.rec` için hangi motifi verir?
:::
