---
title: "İndirgenebilirlik adayları"
source: content/F7-type-theory/06-girard-normalization/02-girsn-candidates.md
source_hash: "20e81ea7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aday, Tait'in ispatının kullandığı üç özelliğe sahip bir terimler kümesidir. Bu kısım adayları tanımlar, tiplerin ihtiyaç duyduğu iki kurma işlemi altında adayların kapalı olduğunu ispatlar ve en küçük adayı bulur.

## Nötr terimler ve adaylar

::: definition def:girsn-neutral (Nötr terim)
Bir soyutlama olmayan terime, yani bir değişkene ya da bir uygulamaya @def:stlc-reducible içindeki gibi **nötr terim** (neutral term) denir.
:::

::: lean def:girsn-neutral
:::

Nötr bir $M$ terimi bir argümanın önüne konduğunda yeni bir redeks oluşturmaz: $M N$ teriminin redeksleri $M$ ile $N$'nin redeksleridir. Aşağıdaki CR3 koşulunun nedeni budur; @prop:stlc-reducible-sn ispatında da böyledir.

::: definition def:girsn-candidate (İndirgenebilirlik adayı)
Üç özelliğe sahip bir $R$ terimler kümesine **indirgenebilirlik adayı** (reducibility candidate) denir.

1. (CR1) $R \subseteq \mathrm{SN}$.
2. (CR2) $M \in R$ ve $M \to_\beta M'$ ise $M' \in R$.
3. (CR3) $M$ nötr ise ve $M \to_\beta M'$ olan her $M'$ terimi $R$ içindeyse $M \in R$.

Bütün adayların kümesini $\mathcal{C}$ ile yazarız.
:::

::: lean def:girsn-candidate
:::

Normal biçimdeki nötr bir terimin indirgenmiş terimi yoktur, bu yüzden CR3 onu her adayın içine koyar. Özel olarak her aday her değişkeni içerir, dolayısıyla boş değildir.

CR3 bir adayı aşağıdan da doldurur. Nötr bir terim SN içinde olsun ve ulaştığı her terim nötr olsun. O zaman CR3 önce normal olanları, sonra indirgenmiş terimleri zaten içeride olan her terimi $\nu$ sırasıyla içeri koyar (@fig:girsn-conditions). Bir soyutlama bunu durdurur, çünkü CR3 soyutlama hakkında bir şey söylemez.

::: figure fig:girsn-conditions {fig=f7-girsn-conditions width=1.0}
İki indirgeme çizgesinde CR3. Solda, $(\lambda x.x\,y)\,((\lambda z.z)\,w)$ teriminin ulaştığı dört terimin hepsi nötrdür. Sayılar, CR3'ün bunları her adayın içine koyma sırasını verir: önce indirgenmiş terimi olmayan $w\,y$, sonra $\nu = 1$ olan iki terim (herhangi bir sırada), sonra $\nu = 2$ olan üst terim. Sağda, $(\lambda x.x)\,(\lambda y.y)$ teriminin tek indirgenmiş terimi $\lambda y.y$ soyutlamasıdır, bu yüzden CR3 bu iki terimden hiçbirini her adayın içine girmeye zorlamaz.
:::

::: proposition prop:girsn-sn-candidate (SN bir adaydır)
SN kümesi bir adaydır ve her adayı kapsar.
:::

::: proof
CR1 tanımdan gelir. CR2 için: $M'$ terimi için sonsuz bir indirgeme, başına $M \to_\beta M'$ adımı konarak $M$ için de sonsuz bir indirgeme verirdi. CR3 için: $M$ için sonsuz bir indirgeme bir $M'$ terimine giden bir adımla başlar ve $M'$ için sonsuz bir indirgeme olarak sürer. Böyle her $M'$ SN içindeyse sonsuz indirgeme yoktur. CR1 gereğince her aday SN'nin alt kümesidir.
:::

::: lean prop:girsn-sn-candidate
:::

## Ok ve kesişim

$R$ ve $S$ terim kümeleri için şu tanımı yapalım:
$$ R \to S = \{ M \mid M N \in S \text{, şu terimlerin her biri için: } N \in R \}. $$
$R$ ve $S$ adaylar olduğunda bu, Tait yönteminin bir ok tipine verdiği kümedir; $\mathrm{Red}_A$ ve $\mathrm{Red}_B$ yerine $R$ ve $S$ vardır.

::: proposition prop:girsn-arrow (Adayların oku)
$R$ ve $S$ aday ise $R \to S$ de adaydır.
:::

::: proof
@prop:stlc-reducible-sn ispatının $A \to B$ tipi için olan kısmı, $\mathrm{Red}_A$ ve $\mathrm{Red}_B$ için yalnızca CR1, CR2 ve CR3'ü kullanır. Onu $R$ ve $S$ ile yineleriz. CR1 için $M \in R \to S$ olsun. Bir $x$ değişkeni $R$ içindedir, dolayısıyla $M x \in S \subseteq \mathrm{SN}$ olur ve $M$ için sonsuz bir indirgeme $M x$ için de bir tane verirdi. CR2 için $M \in R \to S$ ve $M \to_\beta M'$ ise, $N \in R$ için $M N \in S$ ve $M N \to_\beta M' N$ olur; $S$ için CR2 gereğince $M' N \in S$ bulunur. CR3 için $M$ nötr olsun, tek adımlık bütün indirgenmiş terimleri $R \to S$ içinde olsun ve $N \in R$ olsun. $M N \in S$ olduğunu $\nu(N)$ üzerinde tümevarımla ispatlarız; $\nu(N)$, $R$ için CR1 gereğince vardır. $M N$ terimi nötrdür, bu yüzden $S$ için CR3 gereğince $M N$ teriminin tek adımlık her indirgenmiş teriminin $S$ içinde olması yeter. $M$ bir soyutlama olmadığından $M N$ bir redeks değildir, bu yüzden $M N$ teriminin bir adımı $M$'nin ya da $N$'nin bir adımıdır. $M' N$ terimine giden bir adımda $M' \in R \to S$ olur, dolayısıyla $M' N \in S$ bulunur. $M N'$ terimine giden bir adımda $R$ için CR2 gereğince $N' \in R$ ve $\nu(N') < \nu(N)$ olur, bu yüzden tümevarım hipotezi gereğince $M N' \in S$ bulunur.
:::

::: lean prop:girsn-arrow
:::

::: proposition prop:girsn-forall (Adayların kesişimleri)
1. Boş olmayan bir aday ailesinin kesişimi bir adaydır.
2. $\mathrm{N}_0$, hiçbir indirgemesi bir soyutlamayla bitmeyen $M \in \mathrm{SN}$ terimlerinin kümesi olsun. O zaman $\mathrm{N}_0$ bir adaydır ve her adayın alt kümesidir. Yani $\mathrm{N}_0$, bütün adayların kesişimidir.
:::

::: proof
1. $R = \bigcap_i R_i$ olsun ve en az bir $i_0$ indisi bulunsun. O zaman $R \subseteq R_{i_0} \subseteq \mathrm{SN}$ olur. $M \in R$ ve $M \to_\beta M'$ ise her $i$ için, $R_i$ için CR2 gereğince $M' \in R_i$ olur. $M$ nötr ise ve indirgenmiş terimleri $R$ içindeyse, bunlar her $R_i$ içindedir; bu yüzden her $i$ için, $R_i$ için CR3 gereğince $M \in R_i$ olur.
2. CR1 tanımdan gelir. CR2 için, $M$'nin bir $M'$ indirgenmiş teriminin indirgemeleri, $M$'nin indirgemelerinin parçalarıdır. CR3 için $M$ nötr olsun ve tek adımlık bütün indirgenmiş terimleri $\mathrm{N}_0$ içinde olsun. O zaman @prop:girsn-sn-candidate içindeki gibi $M \in \mathrm{SN}$ olur. $M$'nin bir indirgemesi ya boştur ve nötr $M$ ile biter, ya da bir indirgenmiş terime giden bir adımla başlar ve o zaman bir soyutlamayla bitmez. Dolayısıyla $M \in \mathrm{N}_0$ olur. Şimdi $R$ bir aday olsun. Her $M \in \mathrm{N}_0$ teriminin $R$ içinde olduğunu $\nu(M)$ üzerinde tümevarımla gösteririz. Boş indirgeme $M$ ile bittiği için $M$ nötrdür. Tek adımlık indirgenmiş terimleri CR2 gereğince $\mathrm{N}_0$ içindedir ve daha küçük bir $\nu$ değerine sahiptir, bu yüzden tümevarım hipotezi gereğince $R$ içindedir; $R$ için CR3 gereğince $M \in R$ olur.
:::

::: lean prop:girsn-forall
:::

Böylece adaylar, içerme ile sıralandığında, en küçük aday $\mathrm{N}_0$ ile en büyük aday SN arasında yer alır (@fig:girsn-lattice). Her aday ailesinin bir en büyük alt sınırı vardır: kesişimi, boş aile için ise SN. Her ailenin ayrıca bir en küçük üst sınırı vardır: bütün üyelerini kapsayan adayların kesişimi. Dolayısıyla $\mathcal{C}$ tam bir kafestir. @exr:girsn-reach iki uç arasında birçok aday verir.

::: figure fig:girsn-lattice {fig=f7-girsn-lattice width=1.0}
$\mathrm{N}_0$ ile SN arasındaki adaylar. İçteki $\mathrm{N}_0$ kümesi değişkenleri, $x\,(\lambda y.y)$ ve $(\lambda y.y)\,x$ terimlerini içerir; bunlar SN içindedir ve hiçbir zaman bir soyutlamaya ulaşmaz. @prop:girsn-arrow içindeki $\mathrm{N}_0 \to \mathrm{N}_0$ adayı, $\mathrm{N}_0$'ın her terimini $\mathrm{N}_0$'ın bir terimine götüren $\lambda y.y$ ve $\lambda x.x\,x$ terimlerini ekler. SN adayı güçlü normalleşen bütün terimleri içerir; bunların arasında $x$'i $\lambda y.y$'ye götüren $\lambda x.\lambda y.y$ de vardır. $\Omega$ terimi hiçbir adayın içinde değildir.
:::

## Koşulları test etmek

Bir aday sonsuz bir kümedir, bu yüzden bir program onu test edemez. Ancak bir program, tek adımlık indirgemeye göre kapalı olan ve SN içindeki terimlerden oluşan sonlu bir $U$ kümesi üzerinde koşulları test edebilir. $R$ bir aday ise $R \cap U$ kümesi, $U$ içinde CR2 ve CR3 testlerinden geçer, çünkü $U$'nun bir teriminin indirgenmiş terimleri $U$ içindedir. `Close` fonksiyonu, bir terim listesinden böyle bir $U$ kurar ve her terimin $\nu$ değerini de verir. `Check` bir alt kümeyi test eder, `Least` ise $\mathrm{N}_0 \cap U$ kümesini $\nu$ sırasıyla CR3 ile hesaplar:

```go file=examples/F7/girsn/cand.go region=girsn-neutral
// Neutral tells whether m is neutral: a variable or an application, and not
// an abstraction. Put in front of an argument, a neutral term makes no redex.
func Neutral(m *ulc.Term) bool { return m.Kind != ulc.Lam }

// Universe is a finite set of strongly normalizing terms that is closed under
// one-step reduction: Next[i] lists the reducts of Terms[i], and Nu[i] is ν.
type Universe struct {
    Terms []*ulc.Term
    Next  [][]int
    Nu    []int
}

// Check tests CR2 and CR3 for the subset r of u, where r[i] says whether
// Terms[i] is in it. CR1 holds since every term of u is strongly normalizing.
// It gives "" when r passes, or the first failure.
func (u *Universe) Check(r []bool) string {
    for i, m := range u.Terms {
        all := true
        for _, j := range u.Next[i] {
            if r[i] && !r[j] {
                return fmt.Sprintf("CR2 fails: %s is in, its reduct %s is not", ulc.Show(m), ulc.Show(u.Terms[j]))
            }
            all = all && r[j]
        }
        if !r[i] && Neutral(m) && all {
            return fmt.Sprintf("CR3 fails: %s is neutral, its reducts are in, it is not", ulc.Show(m))
        }
    }
    return ""
}

// Least gives the least subset of u that satisfies CR3: a term is in it when
// it is neutral and all its reducts are in it. The reducts of a term have a
// smaller ν, so the terms are decided in the order of ν.
func (u *Universe) Least() []bool {
    r := make([]bool, len(u.Terms))
    for v := 0; ; v++ {
        more := false
        for i, m := range u.Terms {
            if u.Nu[i] != v {
                more = more || u.Nu[i] > v
                continue
            }
            r[i] = Neutral(m)
            for _, j := range u.Next[i] {
                r[i] = r[i] && r[j]
            }
        }
        if !more {
            return r
        }
    }
}
```

`ExampleUniverse`, $U$ olarak beş terimin ulaştığı terimleri alır. Hepsinin kümesi testten geçer. Normal terimlerin kümesi, CR3'ün içeri zorladığı ilk terimde başarısız olur ve en küçük küme, hiçbir soyutlamaya ulaşmayan nötr terimleri içerir:

```text
U: (λx.x)y, (λx.x)(λy.y), (λx.xx)(λy.y), x(λy.y), λx.(λy.y)x, y, λy.y
all of U: passes
normal terms: CR3 fails: (λx.x)y is neutral, its reducts are in, it is not
least: (λx.x)y, x(λy.y), y
least set: passes
```

::: check chk:girsn-candidates
1. $(\lambda x.x)\,y$ ve $(\lambda x.x)\,(\lambda y.y)$ terimlerinden hangileri $\mathrm{N}_0$ içindedir?
2. Her aday neden $x\,y$ terimini içerir?
3. SN içindeki nötr terimlerin kümesi neden bir aday değildir?
:::
