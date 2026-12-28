---
title: "Tümevarımsal bildirimler"
source: content/F7-type-theory/09-inductive-constructions/03-cic-inductives.md
source_hash: "83f4bd10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8 bir bildirimi kurallar olarak okudu. Çekirdek bu kuralları ortama eklemeden önce, bu kuralların hesabı tutarlı tuttuğunu denetler. Sonra karşılıklı ve iç içe bildirimleri sade bildirimlere indirger.

::: definition def:cic-inductive (Bir bildirimin koşulları)
$\mathcal{E}$ iyi biçimli bir ortam olsun. Parametreleri $(\vec{p} : \vec{P})$, tip oluşturucusu
$$ T : (\vec{p} : \vec{P}) \to (\vec{\imath} : \vec{I}) \to \mathrm{Sort}\,\ell, $$
kurucuları $c_j : (\vec{p} : \vec{P}) \to (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}\,\vec{e}$ olan bir $T$ bildirimi, şu koşullar sağlandığında $\mathcal{E}$ içinde kabul edilebilirdir:

1. $T$'nin tipi $\mathcal{E}$ içinde bir tiptir;
2. her $c_j$'nin tipi, $T$ bir aksiyom olarak eklenmiş $\mathcal{E}$ içinde bir tiptir;
3. her kurucunun ve onun içindeki $T$'nin her geçişinin ilk argümanları sırayla $\vec{p}$'dir, böylece parametreler düzgündür;
4. $T$, her $A_i$ içinde kesin pozitiftir (@def:indt-positive);
5. $\ell > 0$ ise her $A_i$'nin $u_i \le \ell$ olacak şekilde bir $\mathrm{Sort}\,u_i$ tipi vardır.

Bu durumda @def:indt-recursor içindeki $T.\mathrm{rec}$ özyineleyicisi bütün argümanları açıkça, şu sırayla alır: parametreler, motif, küçük öncüller, indisler, ana öncül. Motifi, $\ell > 0$ ise her $u$ düzeyi için $\mathrm{Sort}\,u$ ile, $\ell = 0$ ise `Prop` ile biter.
:::

::: lean def:cic-inductive
:::

Koşul 5 evren kısıtıdır ve parametreler için geçerli değildir: `List (α : Type) : Type` kabul edilebilirdir. `Big : Type` tipinin `Big.mk : Type → Big` kurucusu kısıtı bozar, çünkü `Type`'ın sırası `Type 1`'dir. Lean 4.36.0 `Big` bildirimini reddeder: `Big.mk`'nin parametresi, evren düzeyi 2'de `Type` tipindedir ve bu düzey, `Big`'in düzeyi olan 1'den küçük ya da ona eşit değildir. `Big` ile `Type` tipi `Type` içine sığardı ve Bölüm 10'daki paradoks ortaya çıkardı. `Prop` içinde kısıt gerekmez, çünkü impredikatif bir sıra her şeyi tutabilir. Bunun yerine motif kısıtlanır: bölümün çekirdeğinde `Prop` içindeki bir tip yalnızca `Prop` içine eleme yapar. Lean, `Eq` ve `Acc` gibi bazı önermelerin her sıraya eleme yapmasına izin verir ve Bölüm 10 bunların hangileri olduğunu söyler.

Bölümün çekirdeği beş koşulu bu sırayla denetler. `chapter.go` içindeki `Rejected` içindeki dört bildirimi reddeder:

```text
rejected: positivity: D.lam, argument 1 of type D → D: D occurs to the left of an arrow, in D
rejected: positivity: Rose.node, argument 1 of type List Rose: Rose occurs inside an argument of List, in List Rose
rejected: Big.mk: the argument A : Type lives in Type 1, above Type
rejected: positivity: V.mk returns V Nat: the parameter α is replaced by Nat
```

İkinci satır, Lean'in kabul ettiği bir bildirimi reddeder. Bu kısmın geri kalanı, Lean'in onu @def:cic-inductive koşullarını sağlayan bildirimlere nasıl indirgediğini gösterir.

**Karşılıklı tümevarımsal tipler** birlikte bildirilir ve her biri ötekilerin kurucularında geçebilir. Çift sayı olma ve tek sayı olma yüklemleri böyle bir ikilidir:

```lean
mutual
  inductive Even : Nat → Prop
    | zero : Even 0
    | succ : (n : Nat) → Odd n → Even (n + 1)
  inductive Odd : Nat → Prop
    | succ : (n : Nat) → Even n → Odd (n + 1)
end
```

Lean 4.36.0, `Even.rec` için iki motif verir: `Even` için `motive_1`, `Odd` için `motive_2`; üç kurucunun her biri için de bir küçük öncül verir. Lean'in çekirdeği karşılıklı bildirimleri olduğu gibi denetler. Bir sonraki sonuç gereğince bunlar yeni bir şey eklemez.

::: proposition prop:cic-mutual (Tek bir aile olarak karşılıklı tipler) {lean="none: this library has only the example of trees and forests, not the general case"}
$T_1, \dots, T_n$, her biri $\mathrm{Sort}\,\ell$ içinde olan, $\vec{p} : \vec{P}$ parametreli ve indissiz karşılıklı tümevarımsal tipler olsun. $K$, `Type` içinde, argümansız $n$ kurucusu $k_1, \dots, k_n$ olan bir tümevarımsal tip olsun. $U : (\vec{p} : \vec{P}) \to K \to \mathrm{Sort}\,\ell$ (aşağıda $\vec{p}$ örtük bırakılır), her $T_j$'nin her $c$ kurucusu için bir $c'$ kurucusu olan aile olsun. $c'$ kurucusunun argümanları, her $T_m$ yerine $U\,k_m$ konmuş olarak $c$'nin argümanlarıdır ve $c'$ kurucusu $U\,k_j$ ile biter. O zaman $c'$ kurucularıyla $T_j := U\,k_j$, karşılıklı bildirimin kurallarını sağlar. Kurucuların tipleri doğrudur ve karşılıklı özyineleyici ile onun ι-kuralları $U.\mathrm{rec}$'ten tanımlanabilir; her ι-kuralı çevrimle geçerli bir eşitliktir.
:::

::: proof
Kurucuların tipleri, $U$'nun tanımı gereği doğrudur. $j = 1, \dots, n$ için $M_j : T_j \to \mathrm{Sort}\,u$ motiflerini alın. $U$'nun $M$ motifini, her sıraya eleme yapan $K.\mathrm{rec}$ ile indis üzerinde durumlara ayırarak tanımlayın; böylece β farkıyla $M\,k_j\,t \to_\iota M_j\,t$ olur. $U.\mathrm{rec}$'in $M$ motifiyle $c'$ için küçük öncülü, bu durumda karşılıklı özyineleyicinin $M_1, \dots, M_n$ motifleriyle $c$ için küçük öncülüne çevrilebilirdir. $T_j.\mathrm{rec}$, $\lambda \vec{f}\,t.\,U.\mathrm{rec}\,M\,\vec{f}\,k_j\,t$ olsun. $U.\mathrm{rec}$'in $c'\,\vec{a}$ üzerindeki bir ι-adımı, $\vec{a}$'ya ve $a_l : U\,k_m$ özyinelemeli argümanları için $U.\mathrm{rec}\,M\,\vec{f}\,k_m\,a_l$ hipotezlerine uygulanan $c$ durumunu verir. β farkıyla bunlar $T_m.\mathrm{rec}\,\vec{f}\,a_l$'dir ve bu, karşılıklı özyineleyicinin ι-kuralını verir.
:::

İki tip için indis `Bool` olabilir. Bölümün çekirdeği ağaçları ve ormanları bu biçimde bildirir; ağaçlar için `TF Bool.true`, ağaç listeleri olan ormanlar için `TF Bool.false` kullanılır:

```text
inductive TF : Bool → Type | node : (cs : TF Bool.false) → TF Bool.true | nil : TF Bool.false | cons : (t : TF Bool.true) → (f : TF Bool.false) → TF Bool.false
```

ve özyineleyiciyi, Lean'in iki motifi yerine tek bir $\Pi(a : \mathrm{Bool}).\,\mathrm{TF}\,a \to \mathrm{Type}$ motifiyle yazdırır.

::: definition def:cic-nested (İç içe tümevarımsal tip)
$F$, $T$'den önce bildirilmiş bir tümevarımsal tip olsun. Bir $T$ bildirimi, $T$'nin bir kurucusunun bir argümanının tipi $F\,\vec{q}$ içeriyorsa ve $T$, $\vec{q}$ içindeki bir parametrede geçiyorsa **iç içe tümevarımsal tip** (nested inductive type) olur. $F\,\vec{q}$'yu aşağıdaki gibi yeni bir tiple değiştirmek kabul edilebilir karşılıklı bildirimler veriyorsa bildirim kabul edilebilirdir.
:::

::: lean def:cic-nested
:::

Gül ağaçları ilk örnektir: `inductive Rose | node : List Rose → Rose`; burada bir ağacın alt ağaçlardan oluşan bir listesi vardır. `List Rose` içindeki `Rose` geçişi, $T$'ye yalnızca başta izin veren @def:indt-positive anlamında kesin pozitif değildir. Bu geçiş zararsızdır, çünkü `List` parametresini yalnızca kesin pozitif yerlerde kullanır. Lean, `List Rose` yerine `List` kurucularına sahip yeni bir `RoseList` tipi koyar ve karşılıklı çifti denetler. `#check @Rose.rec` için Lean 4.36.0 şunu yazdırır:

```text
@Rose.rec : {motive_1 : Rose → Sort u_1} → {motive_2 : List Rose → Sort u_1} →
  ((a : List Rose) → motive_2 a → motive_1 (Rose.node a)) → motive_2 [] →
  ((head : Rose) → (tail : List Rose) → motive_1 head → motive_2 tail → motive_2 (head :: tail)) →
  (t : Rose) → motive_1 t
```

İkinci motif ve son iki küçük öncül karşılıklı çiftten gelir; `RoseList` geri `List Rose`'a çevrilmiştir. @fig:cic-nested çeviriyi çizer.

::: figure fig:cic-nested {fig=f7-cic-nested width=1.0}
İç içe bir tip ve onun karşılıklı çevirisi. Solda, argümanı `List Rose` olan tek kurucuya sahip `Rose`. Sağda, `Rose` ve `RoseList` karşılıklı çifti; `RoseList`, `List`'in her kurucusunun parametresi `Rose` yapılmış bir kopyasına sahiptir. `RoseList` ile `List Rose` arasındaki fonksiyonlar her kurucuyu aynı adlı kurucuya gönderir.
:::

::: theorem thm:cic-nested-reduction (İç içe tipler karşılıklı tiplerdir) {lean="none: this library has only the example of lists of trees, not the general case"}
$F$, tek bir $\alpha$ parametresi olan, indissiz, $\alpha$'nın yalnızca kesin pozitif geçtiği ve özyinelemeli argümanlarının tipi $F\,\alpha$ olan bir tümevarımsal tip olsun. $T$ iç içe olsun ve kurucularının argümanlarında $F\,T$ bulunsun. $T'$ ve $F'$, $T$'nin kurucularındaki her $F\,T$'nin $F'$ ile değiştirildiği karşılıklı çift olsun. $F$'nin her kurucusu için $F'$ tipinin, $\alpha$ yerine $T'$ ve $F\,\alpha$ yerine $F'$ konmuş bir kurucusu vardır. O zaman tüm $x$ ve $y$ için `Eq` içinde $\psi\,(\varphi\,x) = x$ ve $\varphi\,(\psi\,y) = y$ olacak şekilde $\varphi : F' \to F\,T'$ ve $\psi : F\,T' \to F'$ fonksiyonları vardır.
:::

::: proof
$\varphi$'yi, karşılıklı çiftin, motifi $T'$ üzerinde $T'$, $F'$ üzerinde $F\,T'$ olan özyineleyicisiyle tanımlayın. Her durum, $T'$'nin bir elemanını kendisine gönderir; $F'$'nin bir $d'$ kurucusunu da $F$'nin $d$ kurucusuna gönderir ve $F'$ tipindeki özyinelemeli argümanlar görüntüleriyle değiştirilir. $\psi$'yi, $F$'nin $T'$ parametresindeki özyineleyicisiyle öbür yönde tanımlayın: $d$, $d'$'ye gider ve her özyinelemeli argüman görüntüsüne gider. İkisi de iyi tiplidir, çünkü $F'$'nin bir kurucusunun her argümanı, $\alpha$ yerine $T'$ ve $F\,\alpha$ yerine $F'$ konmuş olarak $F$'nin karşılık gelen argümanının tipindedir.

$\psi\,(\varphi\,x) = x$ için, karşılıklı çiftin `Prop` içine özyineleyicisini kullanın; motif $F'$ üzerinde $\lambda x.\,\psi\,(\varphi\,x) = x$, $T'$ üzerinde ise her zaman doğru olan önermedir. $d'\,\vec{a}$ durumunda iki ι-adımı $\psi\,(\varphi\,(d'\,\vec{a})) \equiv d'\,\vec{b}$ verir; burada $a_i$ özyinelemeli bir argümansa $b_i = \psi\,(\varphi\,a_i)$, değilse $b_i = a_i$'dir. Tümevarım hipotezleri $b_i = a_i$ verir ve kongrüans da eşitliği verir. $\varphi\,(\psi\,y) = y$ ispatı aynıdır; $y$ üzerinde, $F$'nin `Prop` içine özyineleyicisiyle tümevarım yapılır.
:::

Lean'in çekirdeği `Rose`'u, $F'$ yerine `List Rose` olan karşılıklı çift olarak denetler ve özyineleyicinin tiplerini ve ι-kurallarını geri çevirir. $\varphi$ ve $\psi$ fonksiyonları, çevirinin hiçbir şey kaybetmediğini gösterir.

::: check chk:cic-inductives
1. `inductive W (α : Type) : Type 1 | mk : (α → Type) → W α` kabul edilebilir mi? Hangi koşul bunu belirler?
2. `RoseList`'in hangi kurucuları vardır ve tipleri nedir?
:::
