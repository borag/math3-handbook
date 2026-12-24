---
title: "Çekirdekte bölüm tipleri"
source: content/F7-type-theory/12-lean-kernel/04-lkern-quotients.md
source_hash: "57faaaa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4'teki bölüm tipleri (@def:sfq-quotient-type) Lean'de tümevarımsal bir tip değildir. Bunlar, çekirdeğin tek bir bildirimle (`quotDecl`) eklediği dört sabit ile çekirdeğin adıyla tanıdığı bir hesaplama kuralıdır. `Quot.sound` aksiyomu bunlarla birlikte gelir ve F4'teki fonksiyon genişlemesi ispatı da (@prop:sfq-funext-from-quot) onunla birlikte gelir.

## Dört sabit

::: definition def:lkern-quot (Lean'in bölüm sabitleri)
$A : \mathrm{Sort}\,u$ tipi ve $r : A \to A \to \mathrm{Prop}$ bağıntısı için `quotDecl` bildirimi dört sabit ekler:

$$ \begin{aligned} \mathrm{Quot}\,r &: \mathrm{Sort}\,u,\\ \mathrm{Quot.mk}\,r &: A \to \mathrm{Quot}\,r,\\ \mathrm{Quot.lift} &: (f : A \to B) \to (\forall a\,b,\ r\,a\,b \to f\,a = f\,b) \to \mathrm{Quot}\,r \to B,\\ \mathrm{Quot.ind} &: (\forall a,\ P\,(\mathrm{Quot.mk}\,r\,a)) \to \forall q : \mathrm{Quot}\,r,\ P\,q, \end{aligned} $$

Burada $A$, $r$, $B : \mathrm{Sort}\,v$ ve $P : \mathrm{Quot}\,r \to \mathrm{Prop}$ örtük argümanlardır. Bunların hesaplama kuralları şu ι-adımlarıdır:

$$
\mathrm{Quot.lift}\,f\,h\,(\mathrm{Quot.mk}\,r\,a) \to f\,a, \qquad \mathrm{Quot.ind}\,h\,(\mathrm{Quot.mk}\,r\,a) \to h\,a .
$$ {#eq:lkern-quot-iota}

`Quot.sound` aksiyomunun tipi $r\,a\,b \to \mathrm{Quot.mk}\,r\,a = \mathrm{Quot.mk}\,r\,b$ olarak verilir.
:::

::: lean def:lkern-quot
:::

Çekirdek dört sabiti eklemeden önce, ortamda `Eq` tipinin ve onun tek kurucusu `Eq.refl`'in bulunduğunu kontrol eder, çünkü `Quot.lift` tipi `Eq`'ten söz eder. @eq:lkern-quot-iota kuralı `whnf_core` içindedir (@def:lkern-whnf, adım 3 ve @fig:lkern-quot). `Quot.lift` için altıncı argüman ya da `Quot.ind` için beşinci argüman `Quot.mk r a` zayıf baş normal biçimine sahipse, çekirdek fonksiyonu `a`'ya uygular.

::: figure fig:lkern-quot {fig=f7-lkern-quot width=1.0}
Lean'de bölüm tiplerinin dört sabiti. `Quot` ve `Quot.mk` tipi ve elemanlarını kurar. `Quot.lift` ve `Quot.ind`, $A$ üzerindeki bir fonksiyonu ya da ispatı `Quot r` üzerindekine taşır. `Quot.lift` için ι-adımı alttaki oktur. Boyalı `Quot.sound` aksiyomu, resimdeki tek aksiyomdur.
:::

`Quot.ind` kuralı bir ispat kurar ve ispatlar zaten @prop:lkern-proof-irrelevance gereğince eşittir. Bu yüzden çekirdeğin neyi ispatlayabileceğini yalnızca `Quot.lift` kuralı değiştirir. `Quot.sound` aksiyomunun kuralı yoktur, bu yüzden onun ispatlarından biri boyunca yapılan bir tip dönüştürmesi (cast) takılır. `Nat` üzerinde $r\,a\,b := \mathrm{True}$ alın ve `Quot.sound trivial` ile `e01 : Quot.mk r 0 = Quot.mk r 1` olsun. `Nat` sabit motifiyle kurulan kapalı `Eq.rec 5 e01` terimi bir literale indirgenmez ve Lean, bu terimin 5 ile eşitliği için `rfl`'i reddeder.

## Aksiyom neden sağlamdır

Yalnızca ifade ettiğimiz aşağıdaki teorem, `Quot.sound` aksiyomunun güvenli olmasının nedenidir.

::: theorem thm:lkern-quot-sound (Quot.sound'un sağlamlığı) {lean="none: the set model of Lean is not defined in Lean"}
Her tipi, Carneiro'nun tezindeki Lean 3 modelinde olduğu gibi [@carneiro2019] bir küme olarak yorumlayın. $\mathrm{Quot}\,r$, $r$'yi içeren en küçük denklik bağıntısının sınıflarından oluşan küme olsun, $\mathrm{Quot.mk}\,r\,a$, $a$'nın sınıfı olsun ve $\mathrm{Quot.lift}\,f\,h$, $a$'nın sınıfını $f\,a$'ya göndersin. O zaman @def:lkern-quot içindeki dört sabit kendi tiplerine sahiptir, @eq:lkern-quot-iota kuralları eşitlik olarak geçerlidir ve `Quot.sound` doğrudur. Dolayısıyla `Quot.sound` ile Lean, onsuz Lean bu modelde tutarlıysa tutarlıdır.
:::

Her parça kümeler hakkında bir olgudur. `Quot.lift f h` iyi tanımlıdır, çünkü $h$, $f$'nin ilişkili elemanlarda eşit değerler aldığını ve dolayısıyla $r$'yi içeren en küçük denklik bağıntısının sınıflarında da öyle olduğunu söyler. `Quot.ind` geçerlidir, çünkü her sınıf bir $a$'nın sınıfıdır. `Quot.sound` geçerlidir, çünkü ilişkili elemanlar aynı sınıfa sahiptir. Carneiro tam ispatı bütün modelde verir [@carneiro2019, Bölüm 6].

## Fonksiyon genişlemesinin izi

Lean'de fonksiyon genişlemesi (@def:sfq-funext), `Init/Prelude.lean` dosyasında şu terimle ispatlanan `funext` teoremidir:

```lean
theorem funext {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}
    (h : ∀ x, Eq (f x) (g x)) : Eq f g :=
  let eqv (f g : (x : α) → β x) := ∀ x, Eq (f x) (g x)
  let extfunApp (f : Quot eqv) (x : α) : β x :=
    Quot.liftOn f
      (fun (f : ∀ (x : α), β x) => f x)
      (fun _ _ h => h x)
  congrArg extfunApp (Quot.sound h)
```

::: theorem thm:lkern-funext (Bölüm tiplerinden fonksiyon genişlemesi)
$f, g : \Pi x{:}A.\,B\,x$ fonksiyonları için, $\forall x,\ f\,x = g\,x$ ispatı, `Quot.sound` aksiyomunu kullanan ve başka hiçbir aksiyomu kullanmayan bir $f = g$ ispatı verir. Yukarıdaki terim böyle bir ispattır ve Lean'in çekirdeği onu kabul eder.
:::

::: proof
$\Pi x{:}A.\,B\,x$ tipi üzerinde bir bağıntı olan $E\,f\,g := \forall x,\ f\,x = g\,x$ olsun ve $e := \lambda q\,x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\lambda k\,k'\,p.\,p\,x)\,q$ olsun. Bunun tipi $\mathrm{Quot}\,E \to \Pi x{:}A.\,B\,x$'tir. `Quot.lift` için ikinci argüman doğru tiptedir: $p : E\,k\,k'$ için $p\,x$ terimi $k\,x = k'\,x$'i ispatlar. $h : E\,f\,g$ olduğundan aksiyom $\mathrm{Quot.sound}\,h : \mathrm{Quot.mk}\,E\,f = \mathrm{Quot.mk}\,E\,g$ verir ve ona uygulanan `congrArg e` şu tiptedir:

$$
e\,(\mathrm{Quot.mk}\,E\,f) = e\,(\mathrm{Quot.mk}\,E\,g).
$$ {#eq:lkern-funext-type}

Çekirdek bu tipin $f = g$ ile tanımsal olarak eşit olduğunu göstermelidir. Çekirdek gövdenin tipini çıkarırken iki `let` ζ-adımlarıyla kaldırılır (@def:lkern-whnf) ve `Quot.liftOn q f h` bir δ-adımıyla `Quot.lift f h q`'ya açılan bir tanımdır. Karşılaştırılan iki tipin, yani @eq:lkern-funext-type ile $f = g$'nin, başı `Eq` olduğundan, çekirdek argümanları karşılaştırır (@def:lkern-defeq, adım 7). Sol tarafta çekirdek, $e\,(\mathrm{Quot.mk}\,E\,f)$ ile $f$ serbest değişkenini karşılaştırır:

1. Bir β-adımı $\lambda x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\ldots)\,(\mathrm{Quot.mk}\,E\,f)$ verir. Bu bir λ-terimidir, oysa $f$ bir değişkendir.
2. Fonksiyonlar için η (adım 8), yeni bir $x$ değişkeni için gövdeyi $f\,x$ ile karşılaştırır.
3. `Quot.lift` için @eq:lkern-quot-iota ι-adımı $(\lambda k.\,k\,x)\,f$ verir.
4. Bir β-adımı sağ taraf olan $f\,x$'i verir.

Aynı dört adım $e\,(\mathrm{Quot.mk}\,E\,g) \equiv g$'yi gösterir. Terimin sabitleri `Quot`, `Quot.mk`, `Quot.lift`, `Quot.liftOn`, `congrArg`, `Eq` ve `Quot.sound`'dur ve yalnızca sonuncusu bir aksiyomdur, bu yüzden `#print axioms funext` çıktısı `[Quot.sound]` olur.
:::

::: lean thm:lkern-funext
:::

Adım 3'teki ι-adımı, F4'ün @thm:sfq-lift kuralıyla yaptığı işi yapar (@exr:lkern-funext-proof).

::: check chk:lkern-quotients
1. İki ispatın eşitliğine karar vermek için çekirdeğin `Quot.ind` kuralına neden ihtiyacı yoktur?
2. @thm:lkern-funext ispatı `Quot.sound` aksiyomunu hangi adımda, `Quot.lift` kuralını hangi adımda kullanır?
:::
