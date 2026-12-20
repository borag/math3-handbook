---
title: Klasik mantık ve kontrol
source: content/F7-type-theory/03-curry-howard/07-cuho-classical.md
source_hash: "855e38d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sezgici mantık klasik mantığın bir parçasıdır: daha az teoremi vardır. Bu kısım, sezgici mantığın bir çeviri aracılığıyla klasik mantığı içeren bir mantık olarak da okunabileceğini gösterir. Sonra RAA için bir ispat teriminin ne yapması gerektiğini ve Lean'in bunun yerine ne yaptığını söyler.

## Çift değilleme çevirisi

Klasik mantıkta $\neg\neg A$ ile $A$ denktir, ama sezgici mantıkta $\neg\neg A$ daha zayıftır: $A$'nın çürütülemeyeceğini söyler, $A$ için bir inşa olduğunu söylemez. Çeviri, klasik akıl yürütmenin çift değillemelere ihtiyaç duyduğu yerlere bunları bir formülün içine koyar.

::: definition def:cuho-negative (Negatif çeviri)
Bir $A$ formülünün **negatif çeviri**si (negative translation) $A^{\mathrm{N}}$, $A$ üzerinde tümevarımla tanımlanır:
$$ p^{\mathrm{N}} = \neg\neg p, \qquad \bot^{\mathrm{N}} = \bot, \qquad (A \wedge B)^{\mathrm{N}} = A^{\mathrm{N}} \wedge B^{\mathrm{N}}, \qquad (A \to B)^{\mathrm{N}} = A^{\mathrm{N}} \to B^{\mathrm{N}}, \qquad (A \vee B)^{\mathrm{N}} = \neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}}). $$
Formüllerden oluşan bir $\Gamma$ kümesi için $\Gamma^{\mathrm{N}}$, formüllerinin çevirilerinden oluşan kümedir.
:::

Çeviri $\wedge$ ve $\to$ simgelerini korur ve sonucunda hiç $\vee$ bulunmaz. Bir tikel evetleme, iki yanın birlikte çürütülemeyeceği önermesine dönüşür. Bu, hangi yanın doğru olduğu iddiası olmadan $\vee$'nın klasik anlamıdır. $\neg A$, $A \to \bot$ olduğundan $(\neg A)^{\mathrm{N}} = \neg A^{\mathrm{N}}$ olur. Gödel ve Gentzen çeviriyi 1933'te birbirinden bağımsız olarak buldu. Kolmogorov da 1925'te aynı türden bir çeviri vermişti [@sorensen2006]. Paket bunu hesaplar:

```go file=examples/F7/cuho/kripke.go region=cuho-negative
// Negative gives the double negation translation of Gödel and Gentzen: p becomes ¬¬p, ⊥ stays, ∧ and → are kept,
// and A ∨ B becomes ¬(¬A' ∧ ¬B'), where A' and B' are the translations of A and B.
func Negative(a *Prop) *Prop {
    switch a.Kind {
    case Atom:
        return Not(Not(a))
    case Bot:
        return a
    case Imp:
        return Im(Negative(a.A), Negative(a.B))
    case And:
        return Cj(Negative(a.A), Negative(a.B))
    }
    return Not(Cj(Not(Negative(a.A)), Not(Negative(a.B))))
}
```

Üçüncü hâlin olmazlığı $p \vee \neg p$ formülünün çevirisi $\neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$'dir ve @sec:cuho-inhabitation kısmındaki arama şu terimi bulur:
$$ \lambda x_1{:}\neg\neg\neg p \wedge \neg\neg\neg\neg p.\operatorname{fst} x_1 (\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(\operatorname{snd} x_1 (\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))). $$
$\neg\neg p \to p$'nin çevirisi $\neg\neg\neg\neg p \to \neg\neg p$'dir ve bu çevirinin terimi $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(x_1(\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))$ olur. `ExampleNegative` ise Peirce yasasının çevirisi $((\neg\neg p \to \neg\neg q) \to \neg\neg p) \to \neg\neg p$'nin de dolu olduğunu kontrol eder.

Çeviriyi işleten adım, çift değilleme hakkında bir lemmadır. $\vdash_{\mathrm{i}} \neg\neg B \to B$ ise bir $B$ formülüne *kararlı* denir.

::: lemma lem:cuho-stable (Kararlılık)
Her $A$ formülü için $A^{\mathrm{N}}$ çevirisi kararlıdır.
:::

::: proof
$A$ üzerinde tümevarımla. Kısa terimleri olan üç olguyu kullanırız: $\lambda k.\lambda c.k(\lambda j.j\,c)$ ile $\vdash_{\mathrm{i}} \neg\neg\neg C \to \neg C$; $\vdash_{\mathrm{i}} \neg\neg(C \wedge D) \to \neg\neg C$ ve aynısı $D$ için; ve $\vdash_{\mathrm{i}} \neg\neg(C \to D) \to C \to \neg\neg D$.

Bir değişken için $p^{\mathrm{N}} = \neg\neg p$ bir değillemedir ve her $\neg C$ değillemesi birinci olgu gereğince kararlıdır. $\neg\neg\neg\neg p \to \neg\neg p$ de $C = \neg p$ durumudur. Bir tikel evetlemenin çevirisi de bir değillemedir, bu yüzden kararlıdır. $\bot$ için $\lambda k{:}\neg\neg\bot.k(\lambda x{:}\bot.x)$ terimi $\neg\neg\bot \to \bot$ tipindedir. $A \wedge B$ için, $\neg\neg(A^{\mathrm{N}} \wedge B^{\mathrm{N}})$'den ikinci olgu $\neg\neg A^{\mathrm{N}}$ ve $\neg\neg B^{\mathrm{N}}$'yi verir, tümevarım hipotezi de $A^{\mathrm{N}}$ ve $B^{\mathrm{N}}$'yi verir. $A \to B$ için, $\neg\neg(A^{\mathrm{N}} \to B^{\mathrm{N}})$ ve $A^{\mathrm{N}}$'den üçüncü olgu $\neg\neg B^{\mathrm{N}}$'yi verir, tümevarım hipotezi de $B^{\mathrm{N}}$'yi verir. Sonra ${\to}\mathrm{I}$ koşullu önermeyi verir.
:::

::: proposition prop:cuho-double-negation (Çift değilleme çevirisi)
Ancak ve ancak $\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$ ise klasik mantıkta $\Gamma \vdash A$ olur.
:::

::: proof
$\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$ ise klasik mantıkta $\Gamma^{\mathrm{N}} \vdash A^{\mathrm{N}}$ olur. Klasik mantıkta her formül, formül üzerinde tümevarımla, kendi çevirisine denktir. Çünkü $\neg\neg p$, $p$'ye ve $\neg(\neg B \wedge \neg C)$, $B \vee C$'ye denktir. Bu yüzden her $B \in \Gamma$ için $\Gamma \vdash B^{\mathrm{N}}$ ile ve $A^{\mathrm{N}} \vdash A$ ile yapılan kesme $\Gamma \vdash A$'yı verir.

Tersine, $A$'nın $\Gamma$'dan klasik bir türetimi üzerinde tümevarımla $\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$ olduğunu gösteririz. $\wedge$ ve $\to$ için her kural aynı kurala çevrilir, çünkü çeviri bu bağlaçları korur. Bir varsayım bir varsayıma çevrilir. ${\bot}\mathrm{E}$ için, ${\bot}\mathrm{E}$ kuralı $\bot^{\mathrm{N}} = \bot$'den $A^{\mathrm{N}}$'yi verir. Diğer üç kural biraz çaba ister.

${\vee}\mathrm{I}$: $A^{\mathrm{N}}$'den, $a$ verilen $A^{\mathrm{N}}$ ispatı olmak üzere $\lambda k.\operatorname{fst} k\,a$ terimi $\neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}})$'yi ispatlar. Sağ kural $\operatorname{snd}$ kullanır.

${\vee}\mathrm{E}$: elimizde $\neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}})$ vardır ve $\Gamma^{\mathrm{N}}$ ile $A^{\mathrm{N}}$'den ve $\Gamma^{\mathrm{N}}$ ile $B^{\mathrm{N}}$'den $C^{\mathrm{N}}$ vardır. @lem:cuho-stable gereğince $\neg\neg C^{\mathrm{N}}$'yi türetmek yeter. $\neg C^{\mathrm{N}}$'yi varsayın. O zaman $\neg A^{\mathrm{N}}$ olur, çünkü $A^{\mathrm{N}}$'den $C^{\mathrm{N}}$ ve böylece $\bot$ elde ederiz. Aynı biçimde $\neg B^{\mathrm{N}}$ olur ve ikisinin ikilisi birinci öncülle çelişir. Böylece ${\to}\mathrm{I}$ kuralı $\neg\neg C^{\mathrm{N}}$'yi verir.

RAA: $\Gamma$ ile $\neg A$'dan $\bot$ vardır. O hâlde tümevarım hipotezi gereğince $\Gamma^{\mathrm{N}}$ ile $(\neg A)^{\mathrm{N}} = \neg A^{\mathrm{N}}$'den $\bot$ vardır. Sonra ${\to}\mathrm{I}$ kuralı $\neg\neg A^{\mathrm{N}}$'yi, @lem:cuho-stable ise $A^{\mathrm{N}}$'yi verir.
:::

Önerme, klasik mantığı sezgici mantığın içine gömer: klasik bir $A$ teoremi sezgici $A^{\mathrm{N}}$ teoremi olur ve hiçbir şey kaybolmaz. Bu anlamda sezgici mantık klasik mantıktan daha fazla ayrım yapar: klasik mantığın birbirinden ayıramadığı $A$ ile $A^{\mathrm{N}}$'nin ikisini de ifade edebilir. Bir sonuç: klasik mantık $\bot$'yi ispatlasaydı sezgici mantık $\bot^{\mathrm{N}} = \bot$'yi ispatlardı, ama @prop:cuho-consistency bunu dışlar. Yani normalleşme teoremi klasik mantığın da tutarlı olduğunu ispatlar.

`TestNegative`, önermeyi $\vee$ içeren 300 rastgele formül üzerinde kontrol eder: çevirinin @sec:cuho-inhabitation kısmındaki aramayla ancak ve ancak formül bir totolojiyse bir terimi vardır. F2'nin tamlık teoremi (@thm:psc-completeness) gereğince bir totoloji, klasik bir türetimi olan formüldür.

## Kontrol olarak klasik ispatlar

$\neg\neg A \to A$'nın bir ispat terimi, $\neg A \to \bot$ tipindeki bir $k$ fonksiyonunu $A$'nın bir ispatına dönüştürürdü. λ-hesabında böyle bir terim yoktur. Ama programlama dillerinde bu türden bir işlem vardır. Scheme'de `call/cc f`, $f$'yi mevcut devamla, yani hesaplamanın geri kalanıyla, bir $k$ argümanı olarak çağırır. $f$, $k$'yi bir $a$ değeriyle çağırırsa hesaplama geri atlar ve sanki `call/cc f` $a$'yı döndürmüş gibi devam eder. Griffin, bu işlemi olan tipli bir dilde kontrol operatörlerinin tiplerinin klasik yasalar olduğunu gözlemledi: `call/cc`, Peirce yasasının $((A \to B) \to A) \to A$ tipindedir ve Felleisen'in $\mathcal{C}$ operatörü $\neg\neg A \to A$ tipindedir [@griffin1990].

BHK üzerinden okunduğunda `call/cc`, $A \vee \neg A$'nın klasik bir ispatının nasıl hesaplandığını açıklar. İspat önce “$\neg A$” yanıtını verir. Bu yanıtı, $A$'nın bir $a$ ispatı verildiğinde zamanda geri atlayıp yanıtı “$A$, $a$ ile” olarak değiştiren bir fonksiyonla verir. Yanıtı kullanan bir program yanıtın değiştirildiğini anlayamaz, çünkü atlama ilk yanıtla yaptığı her şeyi geri alır. Bu okumada klasik ispatların hesaplama içeriği vardır, ama BHK'nın içeriği değildir: ilk yanıt son yanıt olmadığından disjonksiyon özelliği geçersizdir. Bunu geliştirmiyoruz. Daha fazla okunacak yeri notlar verir.

## Lean ne yapar

Lean'in mantığı klasiktir, ama tip teorisi klasik ispatlara bir hesaplama vermek için değiştirilmemiştir. Üçüncü hâlin olmazlığı `Classical.em : ∀ (p : Prop), p ∨ ¬p`'dir. Lean bunu `Classical.choice` aksiyomundan, `propext` ve `Quot.sound` ile birlikte, Diaconescu'nun argümanıyla ispatlar (@prop:tac-em-from-choice). İspatı Bölüm 12 verir. RAA kuralı `Classical.byContradiction : (¬p → False) → p`'dir ve Lean bunu aynı aksiyomlardan ispatlar. Bu terimler hesaplanmaz. Bir aksiyom, tipi olan ama tanımı olmayan bir sabittir. Onu kullanan bir terim Lean tarafından indirgenirken takılıp kalır: `Classical.choice` için hiçbir adım yoktur, bir değişkene uygulanan $\operatorname{abort}$ için de yoktur.

Lean bunun kaydını tutar. Peirce yasasının `Classical.em` üzerinden durumlara ayırarak ispatı için

```lean
theorem peirce (A B : Prop) : ((A → B) → A) → A :=
  fun h => (Classical.em A).elim id (fun na => h (fun a => absurd a na))
#print axioms peirce
```

çıktısı `peirce`'ün `[propext, Classical.choice, Quot.sound]` aksiyomlarına bağlı olduğunu yazar. @sec:cuho-connectives kısmındaki sezgici `syl` ise hiçbirine bağlı değildir. Bir programın karar verebildiği bir önerme için Lean'in kurucu bir üçüncü hâlin olmazlığı vardır: `Decidable.em : ∀ (p : Prop) [Decidable p], p ∨ ¬p` karar yöntemini ispat olarak kullanır ve bir doğal sayı `n` için `Decidable.em (n = 0)` hiçbir aksiyoma bağlı değildir. Yani `Classical.em`'i yalnızca karar verilebilir önermeler için kullanan bir Lean ispatı onu kullanmaktan kaçınabilir. @prop:cuho-double-negation da aksiyomdan ne zaman kaçınılabileceğini başka bir biçimde söyler: $A$'nın klasik bir ispatı, $A^{\mathrm{N}}$'nin sezgici bir ispatını verir.

::: check chk:cuho-classical
1. $((p \to q) \vee r)^{\mathrm{N}}$ ifadesini hesaplayın.
2. $\neg\neg\bot \to \bot$ için kapalı bir terim ve $\neg\neg\neg p \to \neg p$ için kapalı bir terim verin.
3. `theorem t (p : Prop) : ¬¬(p ∨ ¬p) := fun k => k (Or.inr (fun a => k (Or.inl a)))` herhangi bir aksiyoma bağlı mıdır?
:::
