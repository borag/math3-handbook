---
title: "Girard teoremi"
source: content/F7-type-theory/06-girard-normalization/04-girsn-girard.md
source_hash: "d2accde5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda her tipli terimin kendi tipinin yorumunda yer aldığını ispatlıyoruz ve bundan güçlü normalleşmeyi çıkarıyoruz. İspat, @sec:stlc-tait kısmındaki 2. adımdan 4. adıma kadar olan adımları izler ve $\forall$ kurallarının her biri için bir durum içerir.

## Yeterlilik

${\to}\mathrm{I}$ durumu için, Bölüm 2'deki soyutlamalar lemmasının adaylar için olan hâli gerekir.

::: lemma lem:girsn-abstraction (Bir okta soyutlamalar)
$R$ ve $S$ aday olsun. Her $N \in R$ için $P[x := N] \in S$ ise $\lambda x.P \in R \to S$ olur.
:::

::: proof
@lem:stlc-abstraction ispatı yalnızca $\mathrm{Red}_A$ ve $\mathrm{Red}_B$ için CR1, CR2 ve CR3'ü ve @lem:stlc-subst-step sonucunu kullanır. $R$ ve $S$ yerlerine konunca aynı ispat bu lemmayı verir.
:::

::: lean lem:girsn-abstraction
:::

@thm:stlc-tait teoreminde olduğu gibi, önerme bütün serbest değişkenlerin yerine aynı anda terim koyar. Bunun için @sec:stlc-tait kısmındaki eşzamanlı yerine koyma $M[\vec{x} := \vec{N}]$ ve onun @eq:stlc-simultaneous özelliği kullanılır.

::: theorem thm:girsn-adequacy (Yeterlilik)
Curry biçimindeki F sisteminde $x_1 : A_1, \dots, x_n : A_n \vdash M : B$ olsun. $\rho$ bir değerleme olsun ve $i = 1, \dots, n$ için $N_i \in [\![A_i]\!]\rho$ olsun. O zaman $M[x_1 := N_1, \dots, x_n := N_n] \in [\![B]\!]\rho$ olur.
:::

::: proof
Türetim üzerinde tümevarımla, bütün $\rho$ değerlemeleri ve bütün $\vec{N}$ listeleri için aynı anda ispatlarız. $\Gamma = x_1 : A_1, \dots, x_n : A_n$ olsun.

Son kural var ise $M = x_i$ ve $B = A_i$ olur ve $M[\vec{x} := \vec{N}] = N_i \in [\![A_i]\!]\rho$ elde edilir.

Son kural ${\to}\mathrm{E}$ ise $M = P Q$ olur ve $\Gamma \vdash P : C \to B$ ile $\Gamma \vdash Q : C$ sağlanır. Tümevarım hipotezi $P[\vec{x} := \vec{N}] \in [\![C]\!]\rho \to [\![B]\!]\rho$ ve $Q[\vec{x} := \vec{N}] \in [\![C]\!]\rho$ sonuçlarını verir. Bu yüzden bunların uygulaması olan $M[\vec{x} := \vec{N}]$ terimi $[\![B]\!]\rho$ içindedir.

Son kural ${\to}\mathrm{I}$ ise $M = \lambda y.P$ ve $B = C \to D$ olur ve $\Gamma, y : C \vdash P : D$ sağlanır. Burada $y$, her $x_i$'den farklı olacak ve hiçbir $N_i$ içinde serbest olmayacak biçimde yeniden adlandırılır. Her $N \in [\![C]\!]\rho$ için @eq:stlc-simultaneous eşitliği ve $\vec{N}, N$ listesiyle tümevarım hipotezi $P[\vec{x} := \vec{N}][y := N] \in [\![D]\!]\rho$ sonucunu verir. $[\![C]\!]\rho$ ve $[\![D]\!]\rho$ kümeleri @thm:girsn-candidates gereğince adaydır. Bu yüzden @lem:girsn-abstraction lemması $M[\vec{x} := \vec{N}] = \lambda y.P[\vec{x} := \vec{N}] \in [\![C \to D]\!]\rho$ sonucunu verir.

Son kural ${\forall}\mathrm{I}$ ise $B = \forall X.A$ olur ve $\Gamma \vdash M : A$ ile $X \notin \operatorname{FTV}(\Gamma)$ sağlanır. $R$ bir aday olsun. $\rho$ ve $\rho[X \mapsto R]$ değerlemeleri her $A_i$'nin serbest değişkenleri üzerinde aynıdır. Bu yüzden @prop:girsn-substitution gereğince $N_i \in [\![A_i]\!]\rho[X \mapsto R]$ olur. Tümevarım hipotezi, $\rho[X \mapsto R]$ değerlemesiyle, $M[\vec{x} := \vec{N}] \in [\![A]\!]\rho[X \mapsto R]$ sonucunu verir. Bu her $R$ için geçerlidir. Dolayısıyla $M[\vec{x} := \vec{N}]$ terimi $[\![\forall X.A]\!]\rho$ kesişimindedir.

Son kural ${\forall}\mathrm{E}$ ise $B = A[X := C]$ olur ve $\Gamma \vdash M : \forall X.A$ sağlanır. Tümevarım hipotezi $M[\vec{x} := \vec{N}] \in [\![\forall X.A]\!]\rho$ sonucunu verir. $[\![C]\!]\rho$ kümesi @thm:girsn-candidates gereğince bir adaydır. Yani kesişimdeki $R$'lerden biridir ve @prop:girsn-substitution gereğince $M[\vec{x} := \vec{N}] \in [\![A]\!]\rho[X \mapsto [\![C]\!]\rho] = [\![A[X := C]]\!]\rho$ olur.
:::

::: lean thm:girsn-adequacy
:::

İmpredikatiflik ${\forall}\mathrm{E}$ durumunda devreye girer. $[\![C]\!]\rho$ adayı, $\forall X.A$'dan daha büyük bir tipin, hatta $\forall X.A$'nın kendisinin yorumu olabilir. Kesişim bütün adaylar üzerinden alındığı için bunu da kapsar. Tait'in @eq:girsn-tait-forall koşulu tam bu noktada başarısız oldu.

@fig:girsn-adequacy, son kuralı $C = \mathrm{Nat}$ alan $\vdash \lambda x.x : \mathrm{Nat} \to \mathrm{Nat}$ türetimi üzerindeki tümevarımı izler.

::: figure fig:girsn-adequacy {fig=f7-girsn-adequacy width=1.0}
$\vdash \lambda x.x : \mathrm{Nat} \to \mathrm{Nat}$ türetimi üzerinde yeterlilik. Her yargı için bir satır vardır ve her satırda yargının kuralı ile @thm:girsn-adequacy teoreminin onun için ispatladığı olgu yer alır. İlk iki satır, bir $R$ adayı için $\rho[X \mapsto R]$ altındadır. İşaretli son satır, tüm $R$ adayları üzerindeki kesişimi $R = [\![\mathrm{Nat}]\!]\rho$ adayında kullanır. Bu aday da kendisi bütün adaylar üzerinden bir kesişimdir.
:::

## Güçlü normalleşme

::: theorem thm:girsn-girard (Girard normalleşme teoremi)
Church ya da Curry biçiminde F sisteminde tiplenebilen her terim güçlü normalleşendir.
:::

::: proof
Curry biçiminde $x_1 : A_1, \dots, x_n : A_n \vdash M : B$ olsun. $\rho$, her tip değişkenini SN'ye göndersin. SN, @prop:girsn-sn-candidate gereğince bir adaydır. Her $[\![A_i]\!]\rho$ kümesi @thm:girsn-candidates gereğince bir adaydır, bu yüzden $x_i$ değişkenini içerir. @thm:girsn-adequacy teoremi $N_i = x_i$ ile $M \in [\![B]\!]\rho$ sonucunu verir ve CR1 gereğince $[\![B]\!]\rho \subseteq \mathrm{SN}$ olur. Church biçimindeki bir türetim silindiğinde, silinmiş terimin Curry biçimindeki bir türetimi elde edilir. Böylece Church biçimindeki bir $M$ terimi için $|M| \in \mathrm{SN}$ olur ve @lem:girsn-erasure gereğince $M$ güçlü normalleşendir.
:::

::: lean thm:girsn-girard
:::

Bu, **Girard normalleşme teoremi** (Girard's normalization theorem) olarak bilinir. @thm:sysf-church-rosser ile birlikte her tipli terimin tek bir normal biçimi vardır ve her indirgeme ona ulaşır. Böylece @sec:sysf-encodings kısmında duyurulduğu gibi $\mathrm{Bool}$ tipindeki kapalı terimler $\mathrm{true}$ ya da $\mathrm{false}$ terimine indirgenir. İki tipli terim ancak ve ancak normal biçimleri eşit ise β-eşittir ve bunu bir program karara bağlayabilir.

## En uzun indirgemeler

Teorem, her tipli terim için $\nu(M)$ değerinin tanımlı olduğunu söyler ama ona bir sınır vermez. @sec:sysf-encodings kısmındaki $\mathrm{Nat}$ tipi $\nu$'nün ne kadar büyük olduğunu gösterir. Silinmiş $\overline{m}$ sayı teriminin $\overline{n}$'ye uygulanması, $n$ ile çarpmanın $m$ kez yinelenmesiyle, $m \ge 1$ için $n^m$ sayısının sayı terimidir. `Longest`, $\nu$ değerini indirgenmiş terimler üzerinde özyinelemeyle ve bir önbellek tablosuyla hesaplar. Böylece çok sayıda indirgemenin ulaştığı bir terim yalnızca bir kez aranır:

```go file=examples/F7/girsn/nu.go region=girsn-longest
// Longest computes ν(M) = 0 for a normal M, and ν(M) = 1 + max ν(M') over the
// one-step reducts M' of M. The memo table keeps ν of each term met, so a term
// that many reductions reach is searched once. Terms keeps the size of the table.
type Longest struct {
    memo   map[string]int
    active map[string]bool
    Limit  int // the largest number of terms to search
}

func NewLongest(limit int) *Longest {
    return &Longest{memo: map[string]int{}, active: map[string]bool{}, Limit: limit}
}

// Nu gives ν(m), or an error if a reduction of m comes back to a term on
// the current path, so that m is not strongly normalizing, or if the search
// meets more than Limit terms.
func (l *Longest) Nu(m *ulc.Term) (int, error) {
    k := ulc.Key(m)
    if v, ok := l.memo[k]; ok {
        return v, nil
    }
    if l.active[k] {
        return 0, fmt.Errorf("a cycle at %s", ulc.Show(m))
    }
    if len(l.memo)+len(l.active) >= l.Limit {
        return 0, fmt.Errorf("more than %d terms", l.Limit)
    }
    l.active[k] = true
    v := 0
    for _, n := range ulc.Reducts(m, false) {
        w, err := l.Nu(n)
        if err != nil {
            return 0, err
        }
        v = max(v, w+1)
    }
    delete(l.active, k)
    l.memo[k] = v
    return v, nil
}
```

`ExampleLongest`, silinmiş $\overline{m}\,\overline{n}$ için $\nu$ değerini, normal sıranın adımlarını ve önbellek tablosundaki terim sayısını verir:

| $m$ | $n$ | değer $n^m$ | $\nu$ | normal sıra | terim |
|---|---|---|---|---|---|
| 1 | 0-3 | $n$ | 2 | 2 | 3 |
| 2 | 0 | 0 | 3 | 2 | 4 |
| 2 | 1 | 1 | 4 | 4 | 6 |
| 2 | 2 | 4 | 6 | 6 | 12 |
| 2 | 3 | 9 | 8 | 8 | 30 |
| 3 | 0 | 0 | 4 | 2 | 5 |
| 3 | 1 | 1 | 6 | 6 | 13 |
| 3 | 2 | 8 | 14 | 14 | 412 |

Tabloda $n \ge 1$ için normal sıra en uzun indirgemelerden birini bulur. $n = 0$ ve $m \ge 2$ için bulamaz: $\overline{0}$ ilk argümanını atar ve normal sıra, içindeki redeksleri indirgemeden önce atar. Terim sayısı $\nu$'den daha hızlı büyür (@fig:girsn-longest). `girsn -nu` komutu $\overline{3}\,\overline{3}$ terimi ve $300\,000$ sınırıyla $175\,646$ terimi arayıp $\nu = 26$ sonucunu verir. Bu birkaç dakika sürer.

::: figure fig:girsn-longest {fig=f7-girsn-longest width=1.0}
$\overline{3}\,\overline{3}$ satırı eklenmiş tablonun grafiği. Solda, $m = 1, 2, 3$ için $n$'ye göre $\nu(\overline{m}\,\overline{n})$. Sağda, indirgeme çizgesindeki terim sayısı, logaritmik ölçekte. $m = 3$ için $n = 2$'den $n = 3$'e geçerken sayı $412$'den $175\,646$'ya çıkar, $\nu$ ise $14$'ten $26$'ya çıkar.
:::
