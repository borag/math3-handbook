---
title: Kesme elemesinin sonuçları
source: content/F7-type-theory/04-cut-elimination/05-cutel-consequences.md
source_hash: "72ad1746"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kesmesiz bir türetim, son sekuentini formüllerinin parçalarından kurar, başka hiçbir şeyden kurmaz. Bu kısım dört sonuç çıkarır: alt formül özelliği, disjonksiyon özelliğiyle birlikte tutarlılık, karar verilebilirlik ve Craig'in interpolasyon teoremi. Bölüm 3 ilk üç sonucu normal ispat terimlerinden ispatlamıştı. Burada bu sonuçlar kuralların biçiminden çıkar.

## Alt formül özelliği

::: proposition prop:cutel-subformula (Alt formül özelliği)
LJ'deki bir türetimin her formülü, son sekuentinin bir formülünün alt formülüdür.
:::

::: proof
LJ'nin her kuralı için, öncüllerin her formülü sonucun bir formülünün alt formülüdür. Sağ kurallar ile $\wedge$ ve $\vee$ için sol kurallar bir formülü kendi parçalarıyla değiştirir. $\mathrm{L}{\to}$ kuralının öncüllerinde sağda $A$, solda $B$ vardır ve ikisi de $A \to B$'nin parçasıdır. Yükseklik üzerinde tümevarım, iddiayı bütün türetim için verir.
:::

::: lean prop:cutel-subformula
:::

@thm:cutel-hauptsatz ile birlikte, LJ + Cut'ta türetilebilen bir sekuentin, her formülü son sekuentin bir alt formülü olan bir türetimi vardır.

## Tutarlılık ve disjonksiyon özelliği

$\Rightarrow \bot$ sekuenti LJ + Cut'ta türetilemez. Türetilebilseydi @thm:cutel-hauptsatz gereğince LJ'de de türetilebilir olurdu. Ama LJ'nin hiçbir kuralı $\Rightarrow \bot$ ile bitmez. Bir aksiyom ve $\mathrm{L}{\bot}$ solda bir formül ister, bir sol kural üzerinde işleyeceği bir formül ister, bir sağ kural da sağda bileşik bir formül üretir. Dolayısıyla LJ + Cut tutarlıdır ve @thm:cutel-translation gereğince sezgici doğal çıkarım da tutarlıdır.

::: proposition prop:cutel-disjunction (Disjonksiyon özelliği) {lean="none: this library has only the case of a derivation without cuts, not the step that removes the cuts"}
$\Rightarrow A \vee B$ sekuenti LJ + Cut'ta türetilebiliyorsa, $\Rightarrow A$ ya da $\Rightarrow B$ türetilebilir.
:::

::: proof
@thm:cutel-hauptsatz gereğince LJ'de bir türetim alalım. Son sekuentinin sol tarafı boştur, bu yüzden son kuralı bir aksiyom, $\mathrm{L}{\bot}$ ya da bir sol kural değildir. Son kural $\vee$ için bir sağ kuraldır ve öncülü $\Rightarrow A$ ya da $\Rightarrow B$'dir.
:::

İspat yalnızca son kurala bakar. Bütün normal terimlerin biçimini gerektiren @prop:cuho-disjunction ile karşılaştırın.

## Karar verilebilirlik

Alt formül özelliği formülleri sınırlar ama solda bir formülün kopya sayısını sınırlamaz. Ayrıca $\mathrm{L}{\to}$ kuralı esas formülünü sol öncülünde tutar. Bu yüzden @sec:cutel-sequents kısmındaki arama sonsuza kadar sürebilir ve @sec:cutel-g4ip kısmı aramanın sürdüğü bir sekuent gösterir. @sec:cutel-structural kısmındaki yapısal kurallar, aramamız gereken yüksekliğe bir sınır verir.

::: proposition prop:cutel-decidable (LJ karar verilebilirdir) {lean="none: the proof needs the equivalence of G4ip and LJ or the Hauptsatz, which are not yet in Lean"}
Öyle bir algoritma vardır ki her sekuent için, onun LJ'de türetilebilir olup olmadığına karar verir.
:::

::: proof
Bir $S$ sekuenti seçelim. $\mathrm{Sub}$, formüllerinin alt formüllerinin kümesi olsun ve $s$, $\mathrm{Sub}$'ın eleman sayısı olsun. @prop:cutel-subformula gereğince, $S$'nin bir türetimindeki her $\Gamma \Rightarrow C$ sekuentinin formülleri $\mathrm{Sub}$ içindedir. Türetilebilir bir sekuent için $h^*(\Gamma \Rightarrow C)$, türetimlerinin en küçük yüksekliği olsun.

$h^*(\Gamma \Rightarrow C)$ değeri yalnızca $\Gamma$'nın formül kümesine ve $C$'ye bağlıdır, kopya sayısına bağlı değildir. Gerçekten, $\Gamma$ ve $\Gamma'$ aynı formülleri içeriyorsa, daraltma $\Gamma$'yı formüllerinin kümesine götürür, zayıflatma da bu kümeyi $\Gamma'$'ye götürür ve ikisi de yüksekliği korur (@lem:cutel-weaken, @thm:cutel-admissible).

Şimdi türetilebilir her $T$ sekuenti için, $h^*(T)$ üzerinde tümevarımla bir $e(T)$ türetimi kuralım. $T$'nin en küçük yükseklikli bir türetimini alın ve son kuralının her $T'$ öncülünün türetimini $e(T')$ ile değiştirin. $h^*(T') \leq h^*(T) - 1$ olduğundan tümevarım, $e(T)$'nin yüksekliğinin $h^*(T)$ olduğunu ve $e(T)$'nin her dalı boyunca $h^*$ değerinin her adımda kesin biçimde azaldığını gösterir. Bu yüzden bir daldaki iki sekuentin $h^*$ değerleri farklıdır, dolayısıyla soldaki formül kümesi ya da sağdaki formül bakımından farklıdırlar. En çok $2^s$ küme ve $s$ sağ taraf vardır, bu yüzden bir dalda en çok $s \cdot 2^s$ sekuent bulunur ve $h^*(S) \leq s \cdot 2^s$ olur.

Demek ki $S$ ancak ve ancak yüksekliği en çok $s \cdot 2^s$ olan bir türetimi varsa türetilebilirdir. Her sekuent, kuralların sonlu sayıda örneğinin sonucudur, bu yüzden böyle türetimler sonlu sayıdadır ve hepsini tarayan bir arama soruya karar verir.
:::

## İnterpolasyon

$A \to B$ klasik mantığın bir totolojisiyse ve $A$ ile $B$ bazı atomları paylaşıyorsa, paylaşılan atomlardan kurulu öyle bir $I$ formülü vardır ki $A \to I$ ve $I \to B$ totolojidir. $I$ olarak, “$A$'nın $B$'de bulunmayan atomlarına $A$'yı doğru yapan bir atama vardır” diyen formülü alın. Bu formül, sonlu sayıdaki seçim üzerinden $\vee$ ile yazılır. Craig teoremi yüklem mantığı için kesmesiz bir hesapla ispatladı [@craig1957]. Sezgici mantıkta doğruluk tabloları kullanılamaz, ama kesmesiz türetim formülü verir.

::: theorem thm:cutel-interpolation (Craig interpolasyonu) {lean="none: the proof needs the Hauptsatz, which is not yet in Lean"}
$\Gamma_1, \Gamma_2 \Rightarrow C$ LJ'de türetilebilir olsun. O zaman öyle bir $I$ formülü vardır ki $\Gamma_1 \Rightarrow I$ ve $\Gamma_2, I \Rightarrow C$ LJ'de türetilebilir ve $I$'nın her atomu hem $\Gamma_1$'de hem de $\Gamma_2, C$'de bulunur. Özel olarak, $A \Rightarrow B$ türetilebiliyorsa, $A \Rightarrow I$ ve $I \Rightarrow B$ türetilebilir olan ve atomları hem $A$'da hem $B$'de bulunan bir $I$ formülü vardır.
:::

$I$ formülüne bir **ara formül** (interpolant), teoreme de **Craig interpolasyonu** (Craig interpolation) denir. $I$'nın hiç atomu olmayabilir. O zaman $\bot$ ve $\bot \to \bot$ olarak tanımladığımız $\top$ formülünden kurulur. $\Gamma \Rightarrow \top$ sekuenti her $\Gamma$ için, $\mathrm{L}{\bot}$ üzerinde $\mathrm{R}{\to}$ ile türetilebilir. İspat Maehara'ya aittir ve sol tarafın iki parçası elde tutularak kesmesiz bir türetimde yukarı çıkar.

::: proof
Sol tarafın $\Gamma_1$ ve $\Gamma_2$ diye bütün bölünüşleri için aynı anda, $\Gamma_1, \Gamma_2 \Rightarrow C$ sekuentinin LJ'deki bir $d$ türetiminin yüksekliği üzerinde tümevarımla. Sol taraftaki bir formül için *1. parçada* ya da *2. parçada* deriz. Her durumda $I$'yı veririz ve atomlarının doğru yerde olduğunun kontrolünü okuyucuya bırakırız. Bu, öncüllerin ara formüllerinin aynı özelliğinden çıkar.

*Aksiyom* $\Gamma, p \Rightarrow p$. $p$ 1. parçadaysa $I = p$ alın: o zaman $\Gamma_1 \Rightarrow p$ ve $\Gamma_2, p \Rightarrow p$ aksiyomdur. $p$ 2. parçadaysa $I = \top$ alın: o zaman $\Gamma_1 \Rightarrow \top$ ve $\Gamma_2, \top \Rightarrow p$ bir aksiyomdur. $\mathrm{L}{\bot}$ kuralı da aynıdır: $\bot$ 1. parçadaysa $I = \bot$, değilse $I = \top$.

*Sağ kurallar.* $\mathrm{R}{\wedge}$ için öncüller aynı bölünmeyle $I_1$ ve $I_2$'yi verir ve $I = I_1 \wedge I_2$ olur: $\Gamma_1 \Rightarrow I_1 \wedge I_2$ sekuentini $\mathrm{R}{\wedge}$ ile, $\Gamma_2, I_1 \wedge I_2 \Rightarrow A \wedge B$ sekuentini $\mathrm{L}{\wedge}$, $\mathrm{R}{\wedge}$ ve zayıflatma ile elde ederiz. $\mathrm{R}{\vee}$ için öncülün ara formülünü alın. $\mathrm{R}{\to}$ için $A$'yı 2. parçaya koyun: $\Gamma_1 \mid \Gamma_2, A \Rightarrow B$ sekuentinin bir $I$ ara formülü, $\mathrm{R}{\to}$ ile $\Gamma_2, I \Rightarrow A \to B$ sekuentini verir ve $\Gamma_2, A, B$'deki atomları $\Gamma_2, A \to B$'de bulunur.

*$\wedge$ ve $\vee$ için sol kurallar.* Esas formülün parçaları, formülün kendi parçasına gider. $\mathrm{L}{\wedge}$ için öncül, sonuç için $I$'yı verir. 1. parçadaki $A \vee B$ üzerinde $\mathrm{L}{\vee}$ için öncüller $I_1$ ve $I_2$'yi verir ve $I = I_1 \vee I_2$ olur: $\Gamma_1 \Rightarrow I_1 \vee I_2$ sekuentini $\mathrm{L}{\vee}$ ve $\mathrm{R}{\vee}$ ile, $\Gamma_2, I_1 \vee I_2 \Rightarrow C$ sekuentini $\mathrm{L}{\vee}$ ile elde ederiz. 2. parçada $I = I_1 \wedge I_2$ olur.

*2. parçadaki $A \to B$ üzerinde $\mathrm{L}{\to}$.* Sol öncül $\Gamma, A \to B \Rightarrow A$, aynı bölünmeyle, $\Gamma_1 \Rightarrow J$ ve $\Gamma_2, J \Rightarrow A$ olan bir $J$ verir. Sağ öncül, $B$ 2. parçada olacak biçimde, $\Gamma_1 \Rightarrow K$ ve $\Gamma_2', B, K \Rightarrow C$ olan bir $K$ verir. Burada $\Gamma_2 = \Gamma_2', A \to B$ alınmıştır. $I = J \wedge K$ alın. O zaman $\Gamma_1 \Rightarrow J \wedge K$ olur ve $\Gamma_2, J \wedge K \Rightarrow C$, yukarıdaki iki sekuentin zayıflatılmış hâllerine $\mathrm{L}{\wedge}$ ve $A \to B$ üzerinde $\mathrm{L}{\to}$ uygulanarak çıkar.

*1. parçadaki $A \to B$ üzerinde $\mathrm{L}{\to}$.* Burada sol öncülün sağında $A$ vardır ve $A$ 1. parçadan geldiği için bölünmeyi öbür yoldan yaparız. $\Gamma_2$ ilk parça olarak alındığında sol öncül, $\Gamma_2 \Rightarrow J$ ve $\Gamma_1, J \Rightarrow A$ olan bir $J$ verir. Sağ öncül, $B$ 1. parçada olacak biçimde, $\Gamma_1', B \Rightarrow K$ ve $\Gamma_2, K \Rightarrow C$ olan bir $K$ verir. Burada $\Gamma_1 = \Gamma_1', A \to B$ alınmıştır. $I = J \to K$ alın. $\Gamma_1 \Rightarrow J \to K$ için $\mathrm{R}{\to}$ uygulayın, sonra $\Gamma_1, J \Rightarrow A$ ve $\Gamma_1', J, B \Rightarrow K$ sekuentlerine $A \to B$ üzerinde $\mathrm{L}{\to}$ uygulayın. $\Gamma_2, J \to K \Rightarrow C$ için $J \to K$ üzerinde $\mathrm{L}{\to}$ kuralını $\Gamma_2, J \to K \Rightarrow J$ (zayıflatmayla $\Gamma_2 \Rightarrow J$'den) ve $\Gamma_2, K \Rightarrow C$ sekuentlerine uygulayın. $J$'nin atomları $\Gamma_2$'de ve $\Gamma_1, A$'da bulunur, yani $\Gamma_1$'dedir. $K$'nin atomları ise $\Gamma_1$'de ve $\Gamma_2, C$'de bulunur.

Son iddia için $\Gamma_1 = A$ alın ve $\Gamma_2$'yi boş bırakın.
:::

`Interpolate` fonksiyonu bu ispattır. Ayrıca $\top \wedge A = A$ gibi $\top$ ve $\bot$ yasalarıyla sadeleştirir, böylece ara formüller küçük kalır. Sadeleştirilmiş formül ispattaki formüle denktir ve yeni atom içermez. Aşağıda son kurala göre durum analizi var. `in1`, esas formülün $\Gamma_1$'de olduğunu söyler. `sub` ve `two`, verilen $\Gamma_1$ için öncüllerin ara formüllerini alır:

```go file=examples/F7/seq/interp.go region=cutel-interpolate
switch d.Rule {
case Ax:
    if index(g1, c) >= 0 {
        return c, nil
    }
    return Top(), nil
case LBot:
    if index(g1, cuho.Falsum()) >= 0 {
        return cuho.Falsum(), nil
    }
    return Top(), nil
case RAnd:
    return two(g1, g1, cuho.Cj)
case ROr1, ROr2, RImp:
    return sub(0, g1)
case LAnd:
    if in1 {
        return sub(0, with(without(g1, m), m.A, m.B))
    }
    return sub(0, g1)
case LOr:
    if in1 {
        rest := without(g1, m)
        return two(with(rest, m.A), with(rest, m.B), cuho.Dj)
    }
    return two(g1, g1, cuho.Cj)
case LImp:
    if in1 { // J with Γ2 ⇒ J and Γ1, J ⇒ A; K from the right premise; I = J → K
        return two(g2, with(without(g1, m), m.B), cuho.Im)
    }
    return two(g1, g1, cuho.Cj)
}
```

`seq -interpolate` komutu, $\Gamma_1$ ile $\Gamma_2$ arasında bir çubuk bulunan bir sekuent alır. @sec:cutel-g4ip kısmındaki ispatlayıcıyla bir türetim bulur, onu LJ'ye çevirir, kesmeleri kaldırır, ara formülü okur ve `interpolant:` ifadesinden sonra yazdırır. Altı örnek:

| girdi | ara formül |
|---|---|
| `p ∧ q \| q → r ⇒ r ∨ s` | `q` |
| `p → q, p \| q → r ⇒ r` | `q` |
| `p ∨ q, ¬p \| q → r ⇒ r` | `q` |
| `p \| p → q ∧ r ⇒ q` | `p` |
| `s ∧ (p ∨ q) \| (p → r) ∧ (q → r) ⇒ r ∨ t` | `p ∨ q` |
| `p → q \| (p → q) → r ⇒ r` | `p → q` |

Üçüncü satırda $p \vee q$ ve $\neg p$ birlikte $q$'yu verir ve sağ parçanın ihtiyacı olan tek şey $q$'dur. Beşinci satırda $s$ atomu yalnızca 1. parçadadır, $t$ yalnızca sağdadır ve ikisi de ara formülde yoktur. Son satır, $\mathrm{L}{\to}$'nun iki durumunu da kullanır. 2. parçadaki $(p \to q) \to r$ üzerindeki kural $I = J \wedge K$ verir ve sağ öncülünde $r$ 2. parçada olduğundan $K = \top$ olur. Sol öncülünde $\mathrm{R}{\to}$, $p$'yi 2. parçaya koyar ve 1. parçadaki $p \to q$ üzerindeki kural $J = p \to q$ koşullu önermesini verir. Program $(p \to q) \wedge \top$ ifadesini $p \to q$ olarak yazar.

::: check chk:cutel-consequences
1. Kesmesiz bir $\Rightarrow p \vee q$ türetimi neden olamaz? @prop:cutel-disjunction ispatını kullanın.
2. $p \wedge q \mid \;\Rightarrow q \vee r$ için bir ara formül verin.
3. @prop:cutel-decidable ispatında, $\Rightarrow p \to p$ sekuenti için $s$ kaçtır ve yükseklik sınırı nedir?
:::
