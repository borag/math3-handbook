---
title: İspatların normalleşmesi
source: content/F7-type-theory/03-curry-howard/04-cuho-normalization.md
source_hash: "58566363"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir türetim bir formülü dolambaçlı bir yoldan ispatlayabilir: bir bağlaç ekler ve hemen ardından onu yeniden ayırır. Bu kısımda böyle bir adıma dolambaç denir. Bir dolambacı kaldırmanın ispat teriminin bir indirgeme adımı olduğu gösterilir ve Bölüm 2'deki normalleşme teoremleri, her türetimin dolambaçsız hâle getirilebileceğini ispatlamak için kullanılır. Dolambaçsız bir türetim yalnızca ispatladığı formülün alt formüllerini kullanır ve bundan üç sonuç çıkar: sezgici mantık tutarlıdır, disjonksiyon özelliğine sahiptir ve @sec:cuho-inhabitation içindeki arama yalnızca normal terimlere bakabilir.

## Dolambaçlar

${\to}\mathrm{E}$ ile biten bir türetime bakın. Bu türetimin ana öncülü $A \to B$, ${\to}\mathrm{I}$ ile türetilmiş olsun. Solda, $n$ etiketli $A$ varsayımından $B$'nin bir $D$ türetimi vardır ve bu türetim $A \to B$ türetimine dönüştürülmüştür. Sağda $A$'nın bir $E$ türetimi vardır. ${\to}\mathrm{E}$ kuralı o zaman $B$'yi verir. Ama aynı $B$ bu iki kural olmadan da türetilebilir: $D$'yi alın ve $n$ etiketli her $A$ yaprağının yerine $E$'nin bir kopyasını koyun. Sonuç, $A \to B$'nin bu bulunuşunun kaybolduğu bir $B$ türetimidir. Terimler üzerinde birinci türetim $(\lambda x_n{:}A.M) N$, ikincisi $M[x_n := N]$ olur. Yani değişiklik bir $\beta$-adımıdır.

Aynısı öteki bağlaçlarda da olur. Hemen ayrılan bir ikili, $\operatorname{fst} \langle M, N \rangle$, $A \wedge B$'yi yalnızca $B$'yi unutmak için türeten bir $A$ türetimidir. $A$'nın $M$ türetimi aynı şeyi dolambaçsız yapar. Bir içine gömme üzerinde durum analizi, $\operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$, $A \vee B$'yi $A$'dan türetir ve sonra durumlara ayırarak akıl yürütür. $x$ yerine $A$'nın $M$ türetimi konularak alınan birinci dal aynı şeyi yapar.

$\bot$ ve $\vee$ kaynaklı iki tür daha vardır. Terim gösteriminde bir *eleme*, $M N$, $\operatorname{fst} M$, $\operatorname{snd} M$, $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$ ve $\operatorname{abort}_A M$ biçimlerinden birindeki bir terimdir ve $M$ onun *ana kısmı*dır. Ana kısım, kuralın ana öncülünün terimidir. Bir *giriş*, $\lambda x{:}A.M$, $\langle M, N \rangle$, $\operatorname{inl}_B M$ ve $\operatorname{inr}_A M$ biçimlerinden birindeki bir terimdir. Ana kısmı $M$ olan bir $E[M]$ elemesi, elemenin $M$'ye ne yaptığını söyler: örneğin $E[M] = M N$ ya da $E[M] = \operatorname{fst} M$.

::: definition def:cuho-detour (Dolambaç)
Bir ispat terimindeki **dolambaç** (detour), üç türden birindeki bir alt terimdir ve her türün bir indirgenmiş terimi vardır.

1. Ana kısmı aynı bağlacın bir girişi olan bir eleme. İndirgenmiş terimler şunlardır:
$$ (\lambda x{:}A.M) N \to M[x := N], \qquad \operatorname{fst} \langle M, N \rangle \to M, \qquad \operatorname{snd} \langle M, N \rangle \to N, $$
$$ \operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \to N_1[x := M], $$
ve $\operatorname{inr}_A M$ için aynısı, $N_2[y := M]$ ile. Bunlara $\to$, $\wedge$ ve $\vee$ türünden dolambaçlar deriz.
2. Ana kısmı bir abort olan bir $E[\operatorname{abort}_B M]$ elemesi, $\bot$ türünden. $E[\operatorname{abort}_B M]$'nin tipi $C$ ise indirgenmiş terimi $\operatorname{abort}_C M$'dir.
3. Ana kısmı bir case olan bir $E[\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2]$ elemesi, $\vee\mathrm{c}$ türünden. İndirgenmiş terimi $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow E[N_1] \mid \operatorname{inr} y \Rightarrow E[N_2]$'dir. $E$'de $x$ ve $y$ serbestse önce bunlar yeniden adlandırılır.

Bir $M \to M'$ adımı, $M$ içindeki bir dolambacı indirgenmiş terimiyle değiştirir. Dolambacı olmayan bir ispat terimine *normal* denir. Bir türetimin ispat terimi dolambaç içeriyorsa türetimde dolambaç vardır, normalse türetim normaldir.
:::

Üçüncü türden adımlara *sıra değiştirme dönüşümleri* denir. ${\vee}\mathrm{E}$ içeren bir türetim $C$'yi iki kez türetir, her dalda bir kez. Sonra kuralın altında $C$'yi eler. Dönüşüm elemeyi iki dala yukarı taşır. Orada eleme $C$'nin girişiyle karşılaşıp birinci türden bir dolambaç oluşturabilir. Bu adımlar olmasaydı normal bir terim bir case'in dalında bir bağlaç ekleyip case'in altında eleyebilirdi ve aşağıdaki alt formül özelliği bozulurdu. İkinci tür ${\bot}\mathrm{E}$ için aynısını yapar: $B$'yi $\bot$'den türetip sonra $B$'yi eleyen bir türetim, sonucu doğrudan $\bot$'den türetebilir.

Her adım tipi korur. Birinci tür için ispat, yerine koyma lemması @prop:stlc-substitution ile @thm:stlc-subject-reduction ispatıdır. Öteki iki tür için indirgenmiş terim, terimle aynı kurallarla, başka bir sırada tiplenir. Yani bir adım, $A$'nın bir ispat terimini $A$'nın bir ispat terimine çevirir. @thm:cuho-curry-howard gereğince de $A$'nın bir türetimini, aynı ya da daha az açık varsayımdan $A$'nın başka bir türetimine çevirir.

@fig:cuho-detour, $\wedge$ türünden bir dolambacı gösteriyor. Türetim, $q \wedge p$ ikilisini $\langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$ olarak oluşturur ve onun birinci yarısını, yani $\operatorname{snd} x_1$'i alır. Normal türetim $x_1$'in ikinci yarısını doğrudan alır.

::: figure fig:cuho-detour {fig=f7-cuho-detour width=1.0}
Bir dolambaç ve kaldırılması. Solda, $\lambda x_1{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$ ispat terimiyle $p \wedge q \to q$ türetimi: ${\wedge}\mathrm{I}$ kuralı $q \wedge p$'yi oluşturur, altındaki ${\wedge}\mathrm{E}$ kuralı $q$'yu yeniden çıkarır. Dolambacın iki kuralı işaretlidir. Sağda, bir adımdan sonraki normal türetim, $\lambda x_1{:}p \wedge q.\operatorname{snd} x_1$ ispat terimiyle. $p$'yi türeten dal kalmamıştır.
:::

## Normalleyici

Normalleyici, Bölüm 1'deki indirgeyicinin $\beta$-redekslerle yaptığı gibi, dolambaç kalmayıncaya kadar en soldaki en dıştaki dolambacı indirger ve her dolambacın türünü yazdırır.

::: algorithm alg:cuho-normalize (Bir ispat terimini normalleştirin)
Girdi: $\Gamma \vdash M : A$ olan bir $M$ ispat terimi ve adım sayısı için bir sınır. Çıktı: $M$'den başlayan bir indirgemenin terimleri ve her adımın türü.

1. $M$ bir dolambaçsa onu @def:cuho-detour içindeki gibi indirgenmiş terimiyle değiştirin. $\bot$ türünün indirgenmiş terimi $M$'nin tipini kullanır, bu tipi $\Gamma$ bağlamı verir.
2. Aksi hâlde $M$'nin parçaları içinde en soldaki en dıştaki dolambacı bulun. Arama bir $\lambda$'nın altına ya da bir case'in dalına inerse $\Gamma$'yı bağlı değişkenle genişletin. Dolambacı değiştirin.
3. Dolambaç kalmayıncaya ya da sınıra ulaşılıncaya kadar tekrarlayın.
:::

```go file=examples/F7/cuho/normalize.go region=cuho-detour
// contract gives the reduct of m if m is a detour, with the kind of the detour: an introduction followed by the
// elimination of the same connective (→, ∧, ∨), an elimination of the conclusion of ⊥E (⊥), or an elimination of
// the conclusion of ∨E (∨c, a commuting conversion). The context g gives the types of the free variables.
func contract(g Context, m *Term) (*Term, string) {
    if !elim(m) {
        return nil, ""
    }
    p := m.M
    switch {
    case m.Kind == App && p.Kind == Lam:
        return Subst(p.M, p.X, m.N), "→"
    case m.Kind == Fst && p.Kind == Pair:
        return p.M, "∧"
    case m.Kind == Snd && p.Kind == Pair:
        return p.N, "∧"
    case m.Kind == Case && p.Kind == Inl:
        return Subst(m.N, m.X, p.M), "∨"
    case m.Kind == Case && p.Kind == Inr:
        return Subst(m.P, m.Y, p.M), "∨"
    case p.Kind == Abort:
        a, err := TypeOf(g, m)
        if err != nil {
            panic(err)
        }
        return &Term{Kind: Abort, T: a, M: p.M}, "⊥"
    case p.Kind == Case:
        // E[case M of inl x ⇒ N | inr y ⇒ P] becomes case M of inl x ⇒ E[N] | inr y ⇒ E[P]; x and y are renamed
        // first if E has them free.
        avoid := FreeVars(m)
        c := *p
        if avoid[c.X] {
            z := fresh(c.X, avoid)
            c.N, c.X = Subst(c.N, c.X, Va(z)), z
        }
        if avoid[c.Y] {
            z := fresh(c.Y, avoid)
            c.P, c.Y = Subst(c.P, c.Y, Va(z)), z
        }
        e1, e2 := *m, *m
        e1.M, e2.M = c.N, c.P
        c.N, c.P = &e1, &e2
        return &c, "∨c"
    }
    return nil, ""
}

// Step contracts the leftmost outermost detour of m. It gives the reduct, the kind of the detour and its path, a
// string of 1, 2 and 3 for the parts M, N and P; ok is false if m is normal.
func Step(g Context, m *Term) (r *Term, kind, path string, ok bool) {
    if r, kind := contract(g, m); r != nil {
        return r, kind, "", true
    }
    parts := []**Term{&m.M, &m.N, &m.P}
    for i, q := range parts {
        if *q == nil {
            continue
        }
        h := g
        switch {
        case m.Kind == Lam && i == 0:
            h = g.extend(m.X, m.T)
        case m.Kind == Case && i > 0:
            s, err := TypeOf(g, m.M)
            if err != nil {
                panic(err)
            }
            if i == 1 {
                h = g.extend(m.X, s.A)
            } else {
                h = g.extend(m.Y, s.B)
            }
        }
        if s, kind, path, ok := Step(h, *q); ok {
            c := *m
            *([]**Term{&c.M, &c.N, &c.P}[i]) = s
            return &c, kind, fmt.Sprint(i+1) + path, true
        }
    }
    return m, "", "", false
}

// Normalize contracts detours, leftmost outermost first, until none is left or limit steps are done. It gives the
// terms of the reduction and the kinds of the steps.
func Normalize(g Context, m *Term, limit int) ([]*Term, []string, bool) {
    terms, kinds := []*Term{m}, []string{}
    for len(kinds) < limit {
        r, kind, _, ok := Step(g, m)
        if !ok {
            return terms, kinds, true
        }
        m = r
        terms, kinds = append(terms, m), append(kinds, kind)
    }
    return terms, kinds, false
}
```

`ExampleTrace` iki indirgeme yazdırır. Birincisinde $\to$ türünden bir ve $\wedge$ türünden bir dolambaç vardır. İkincisi bir sıra değiştirme dönüşümüyle başlar. Bu dönüşüm, bir case uygulamasından $\to$ türünden iki dolambaç çıkarır:

```text
0  → detour   λz:p ∧ (p → q).(λx:p.snd z x) (fst ⟨fst z, snd z⟩)
1  ∧ detour   λz:p ∧ (p → q).snd z (fst ⟨fst z, snd z⟩)
2  normal     λz:p ∧ (p → q).snd z (fst z)
0  ∨c detour  λz:p ∨ p.λw:q.(case z of inl x ⇒ λv:q.⟨x, v⟩ | inr y ⇒ λv:q.⟨y, w⟩) w
1  → detour   λz:p ∨ p.λw:q.case z of inl x ⇒ (λv:q.⟨x, v⟩) w | inr y ⇒ (λv:q.⟨y, w⟩) w
2  → detour   λz:p ∨ p.λw:q.case z of inl x ⇒ ⟨x, w⟩ | inr y ⇒ (λv:q.⟨y, w⟩) w
3  normal     λz:p ∨ p.λw:q.case z of inl x ⇒ ⟨x, w⟩ | inr y ⇒ ⟨y, w⟩
```

Birincisinde normal terim şunu söyler: $z$'nin ikinci yarısını, yani $p \to q$'nun bir ispatını, birinci yarıya uygulayın. Dolambaç, $z$'nin iki yarısından bir ikili oluşturmuş ve onu yeniden ayırmıştı. `cuho -normalize` komutu her kapalı terim için aynı izi yazdırır. $\lambda f{:}\bot.\operatorname{fst} (\operatorname{abort}_{p \wedge q} f)$ terimiyle $\bot$ türünden tek bir adım yapar ve $\lambda f{:}\bot.\operatorname{abort}_p f$ terimine varır.

## Normalleşme

::: theorem thm:cuho-normalization (İspatların normalleşmesi)
1. $\vee$ içermeyen parçada her ispat terimi güçlü normalleşendir: ondan başlayan sonsuz bir adım dizisi yoktur.
2. Her ispat teriminin bir normal biçimi vardır: ondan başlayan en az bir adım dizisi normal bir terimde biter [@prawitz1965].
:::

Yani her sezgici türetim, aynı formülün, aynı ya da daha az açık varsayımdan normal bir türetimine çevrilebilir. Madde 1'i ispatlıyoruz, madde 2'yi Prawitz'den alıyoruz.

::: proof
Madde 1, @thm:stlc-strong-normalization teoreminin Tait ispatıdır. @exr:stlc-products alıştırmasındaki çarpımlar kullanılır ve $\bot$ için iki değişiklik yapılır. Bir atomda olduğu gibi $\mathrm{Red}_\bot = \mathrm{SN}$ olsun. Bir soyutlama, ikili ya da abort olmayan terime *nötr* diyelim. $A \to B$ ve $A \wedge B$ için CR1'den CR3'e kadarki ispatlar o zaman daha önceki gibi geçer. CR3 durumunda, nötr bir $M$'nin $M N$ uygulamasının ya da $\operatorname{fst} M$ izdüşümünün kökte adımı yoktur, çünkü kökte dolambacı yalnızca başta duran bir giriş ya da abort oluşturur. Değişkenler, daha önce olduğu gibi, nötrdür ve dolayısıyla indirgenebilirdir. @thm:stlc-tait teoremine ${\bot}\mathrm{E}$ durumunu eklemek kalır. $M = \operatorname{abort}_A P$ ve $\Gamma \vdash P : \bot$ ise tümevarım hipotezi gereğince $P[\vec{x} := \vec{N}] \in \mathrm{Red}_\bot = \mathrm{SN}$'dir ve @lem:cuho-abort lemması $M[\vec{x} := \vec{N}] \in \mathrm{Red}_A$ sonucunu verir. O zaman her terim indirgenebilirdir ve CR1 ile SN içindedir.

Madde 2, sıra değiştirme dönüşümlerini de içeren, sezgici doğal çıkarım için Prawitz'in normalleşme teoremidir. Prawitz her aşamada en büyük dereceli bir dolambacı kaldırır, @thm:stlc-weak-normalization içindeki Turing ispatındaki gibi. Yer değiştirme dönüşümlerini saymak için tek tek formüller yerine, ${\vee}\mathrm{E}$ sonuçlarının zincirlerini, yani dilimleri ölçer [@prawitz1965].
:::

::: lemma lem:cuho-abort (Normalleşen bir terimin abortu indirgenebilirdir)
$\vee$ içermeyen parçada, tipi $\bot$ olan bir $P \in \mathrm{SN}$ için her $A$ formülü için $\operatorname{abort}_A P \in \mathrm{Red}_A$ olur.
:::

::: proof
$A$ üzerinde tümevarımla. $\operatorname{abort}_A P$'nin tek adımlık bir indirgenmiş terimi, $P \to P'$ olmak üzere $\operatorname{abort}_A P'$ terimidir. Ya da $P = \operatorname{abort}_\bot Q$ ise kökte $\bot$ türünden bir dolambaç olan $\operatorname{abort}_A Q$'dur. İki durumda da yeni terim olan $P'$ ya da $Q$, önce $\nu$'ya sonra boyuta göre sıralamada daha küçük bir $(\nu, |\cdot|)$ ikilisine sahiptir, çünkü $\nu(Q) \le \nu(P)$ ve $Q$, $P$'den küçüktür.

$A$ bir atom ya da $\bot$ ise $\operatorname{abort}_A P \in \mathrm{SN}$ olduğunu göstermeliyiz. $P$'nin ikilisi üzerinde tümevarımla her tek adımlık indirgenmiş terim SN içindedir, dolayısıyla $\operatorname{abort}_A P$ de SN içindedir.

$A = B \to C$ ise $N \in \mathrm{Red}_B$ alalım. Bu uygulama nötr olduğundan $C$ için CR3 ile $(\operatorname{abort}_A P) N \in \mathrm{Red}_C$ olduğunu gösteririz. Burada CR1 gereğince $N \in \mathrm{SN}$'dir ve $\nu(N)$ ile $P$'nin ikilisi üzerinde tümevarım kullanırız. Tek adımlık indirgenmiş terimleri şunlardır: kökteki dolambacın indirgenmiş terimi $\operatorname{abort}_C P$, ki bu tip üzerindeki tümevarım hipotezi gereğince $\mathrm{Red}_C$ içindedir. Ve $(\operatorname{abort}_A P') N$, $(\operatorname{abort}_A Q) N$ ile $(\operatorname{abort}_A P) N'$ terimleri, ki bunlar $\nu(N)$ ve $P$'nin ikilisi üzerindeki tümevarımla, $N'$ için CR2 ile $\mathrm{Red}_C$ içindedir. $A = B \wedge C$ ise aynı argüman $\operatorname{fst} (\operatorname{abort}_A P)$ ve $\operatorname{snd} (\operatorname{abort}_A P)$ için geçerlidir.
:::

Yer değiştirme dönüşümleri, teoremin iki maddeye ayrılmasının nedenidir. Güçlü normalleşme onlarla da geçerlidir ama ispat, Bölüm 2'nin verdiği hâliyle Tait yönteminden fazlasını ister: $A \vee B$'nin indirgenebilir terimleri, onları ayıran case terimleri aracılığıyla tanımlanmalıdır. Girard ispatı bu biçimde verir [@girard1989]. Paketin testleri teoremi $\vee$ içermeyen örneklerde denetler: `TestNormalize`, $\vee$ içermeyen 400 rastgele formül alır, terimi olan her formülün teriminden bir dolambaç kurar, onu normal biçime indirger ve her adımın tipi koruduğunu denetler. Formüllerde $\vee$ yoktur, bu yüzden test 2. maddenin sıra değiştirme dönüşümlerine ulaşmaz.

## Normal bir terimin biçimi

Ardından case ve abort olmayan elemelerden oluşan bir liste gelen bir değişkene *omurga* diyelim ve $S$ ile yazalım:
$$ S ::= x \mid S N \mid \operatorname{fst} S \mid \operatorname{snd} S. $$
$S = x\,E_1 \cdots E_k$ içinde $x$ değişkeni omurganın *başıdır*.

::: lemma lem:cuho-normal-shape (Normal terimlerin biçimi)
Her normal ispat terimi şu biçimlerden birindedir:
$$ N ::= \lambda x{:}A.N \mid \langle N, N \rangle \mid \operatorname{inl}_B N \mid \operatorname{inr}_A N \mid S \mid \operatorname{abort}_A S \mid \operatorname{case} S \operatorname{of} \operatorname{inl} x \Rightarrow N \mid \operatorname{inr} y \Rightarrow N, $$
burada omurgalardaki $N$ argümanları da normaldir.
:::

::: proof
Normal $M$ terimi üzerinde tümevarımla. $M$ bir değişken ya da giriş ise biçimlerden birindedir ve parçaları normaldir. $M$ bir eleme ise ana kısmı olan $P$ normaldir. $P$ bir giriş değildir, çünkü o zaman $M$ birinci türden bir dolambaç olurdu (tipli bir terim başka bir bağlacın girişini eleyemez). $P$ bir abort ya da case değildir, çünkü o zaman $M$ ikinci ya da üçüncü türden bir dolambaç olurdu. Bu yüzden tümevarım hipotezi gereğince $P$ bir omurgadır ve $M$ daha uzun bir omurga, ya da $\operatorname{abort}_A P$, ya da $P$ üzerinde bir case'tir.
:::

Lemma, normal bir terimin iki katmanda kurulduğunu söyler. Aşağıda, dıştan içe doğru girişler ve case'ler gelir. Onların yukarısında, yapraklarda, bir değişkenden başlayıp yalnızca ayıran omurgalar gelir. Bir türetimde omurga, bir varsayımdan eleme kuralları boyunca aşağı inen bir yoldur ve girişler onun altında gelir. Prawitz böyle bir yola dal demişti. Lemma ise her dalda bütün elemelerin bütün girişlerden önce geldiğini söyler.

## Alt formül özelliği

::: theorem thm:cuho-subformula (Alt formül özelliği)
$N$ normal olmak üzere $\Gamma \vdash N : A$ olsun. O zaman $N$'nin her alt teriminin, bulunduğu bağlamdaki tipi, $A$'nın ya da $\Gamma$'nın bir formülünün alt formülüdür. Özellikle $A$'nın normal bir türetimindeki her formül, $A$'nın ya da bir açık varsayımın alt formülüdür.
:::

Yani normal terimler **alt formül özelliği**ne (subformula property) sahiptir: normal bir türetim, sonucunun ya da açık varsayımlarının parçası olmayan hiçbir formülü kullanmaz. [[subformula|Alt formüller]] F2'dekilerdir: $\operatorname{Sub}(A)$ kümesi $A$'yı içerir ve $A$, $B \wedge C$, $B \vee C$ ya da $B \to C$ ise $\operatorname{Sub}(B)$ ve $\operatorname{Sub}(C)$ kümelerini de içerir.

::: proof
Önce $\Gamma \vdash S : B$ olan bir $S$ omurgası için $B$'nin, $S$'nin başının tipinin bir alt formülü olduğunu ispatlarız. Bu, $S$ üzerinde tümevarımladır: $S N$'nin tipi, $S$'nin tipinin sağ tarafıdır ve $\operatorname{fst} S$ ya da $\operatorname{snd} S$'nin tipi, $S$'nin tipinin bir yarısıdır.

Şimdi teoremi, @lem:cuho-normal-shape biçimlerini kullanarak $N$ üzerinde tümevarımla ispatlarız. $N = \lambda x{:}B.N_1$ ve $A = B \to C$ ise $N_1$ içindeki tipler tümevarım hipotezi gereğince $C$'nin, $B$'nin ya da $\Gamma$'nın alt formülleridir ve $B$ ile $C$, $A$'nın alt formülleridir. İkililer ve içine gömmeler için de durum aynıdır. $N$, $x\,E_1 \cdots E_k$ omurgasıysa baş $\Gamma(x)$ tipindedir ve her $x\,E_1 \cdots E_i$ önekinin tipi $\Gamma(x)$'in bir alt formülüdür. $E_i$ içindeki bir $N_i$ argümanının tipi, kendinden önceki önekin $D \to D'$ tipinin sol tarafı olan $D$'dir. Bu yüzden tümevarım hipotezi gereğince $N_i$ içindeki tipler $D$'nin ya da $\Gamma$'nın alt formülleridir ve $D$, $\Gamma(x)$'in bir alt formülüdür. $N = \operatorname{abort}_A S$ ise $S$ içindeki tipler, omurga durumuna göre $\Gamma$'nın alt formülleridir ve $N$'nin tipi $A$'nın kendisidir. $N = \operatorname{case} S \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$ ise $S$'nin tipi, $\Gamma$'nın bir formülünün $\operatorname{Sub}$ kümesinde bulunan bir $B \vee C$ formülüdür. Tümevarım hipotezine göre $N_1$ içindeki tipler $A$'nın, $B$'nin ya da $\Gamma$'nın alt formülleridir. $B$, $B \vee C$'nin bir alt formülüdür. $N_2$ için de aynısı geçerlidir.
:::

İspat normal terimlerin biçimini tek bir yerde kullanır: omurga durumunda tip sonuçtan değil baştan gelir. Yer değiştirme dönüşümleri olmasaydı ispat bu yerde çökerdi, çünkü bir elemenin ana kısmı, tipi hiçbir şeyin alt formülü olmayan bir case olabilirdi. @fig:cuho-detour içindeki türetim, birinci türden bir dolambaç için bu başarısızlığı gösterir: $p$ ve $q$ alt formül olduğu hâlde $q \wedge p$, $p \wedge q \to q$'nun alt formülü değildir.

## Tutarlılık ve disjonksiyon özelliği

::: proposition prop:cuho-consistency (Tutarlılık)
$\bot$'nin kapalı bir ispat terimi yoktur. Yani $\nvdash_{\mathrm{i}} \bot$: sezgici mantık tutarlıdır.
:::

::: proof
$\vdash M : \bot$ olsun. @thm:cuho-normalization gereğince $M$'nin bir $N$ normal biçimi vardır ve $\vdash N : \bot$ olur. @lem:cuho-normal-shape gereğince $N$ bir giriş, bir omurga, bir omurganın abortu ya da bir omurga üzerinde bir case'tir. Giriş değildir, çünkü hiçbir girişin tipi $\bot$ değildir. Öteki üç biçimde $N$, $N$'nin bir $\lambda$'sının ya da dalının içinde olmayan bir $S$ omurgası için $S$, $\operatorname{abort}_\bot S$ ya da $S$ üzerinde bir case'tir. $S$'nin başı bir değişkendir ve $S$, $N$'nin hiçbir bağlayıcısının altında olmadığından baş $N$'de serbesttir. Yani $N$ kapalı değildir. Bu bir çelişkidir.
:::

::: proposition prop:cuho-disjunction (Disjonksiyon özelliği)
$\vdash_{\mathrm{i}} A \vee B$ ise $\vdash_{\mathrm{i}} A$ ya da $\vdash_{\mathrm{i}} B$ olur.
:::

::: proof
$A \vee B$'nin kapalı bir terimini ve onun $N$ normal biçimini alın. Son ispattaki gibi $N$ bir omurga, abort ya da case değildir, çünkü bunların serbest bir değişkeni vardır. Yani $N$, $A \vee B$ tipinde bir giriştir: $\vdash N_1 : A$ olan $\operatorname{inl}_B N_1$ ya da $\vdash N_2 : B$ olan $\operatorname{inr}_A N_2$. @thm:cuho-curry-howard gereğince birinci durumda $\vdash_{\mathrm{i}} A$, ikinci durumda $\vdash_{\mathrm{i}} B$ olur.
:::

**Disjonksiyon özelliği** (disjunction property), $\vee$'nın BHK okumasının gerçekleşmesidir: $A \vee B$'nin bir ispatı hangi tarafın geçerli olduğunu söyler ve ispatın normal biçimi hangisi olduğunu gösterir. Klasik mantık bu özelliğe sahip değildir: klasik olarak $\vdash p \vee \neg p$ geçerlidir ama ne $p$ ne de $\neg p$ türetilebilir, çünkü her biri bir değerlemede yanlıştır. Bu yüzden önerme, $\nvdash_{\mathrm{i}} p \vee \neg p$ için bir ispat daha verir.

İspat bir yöntem de verir. $A \vee B$'nin kapalı bir ispatının hangi tarafının geçerli olduğunu bulmak için onu normalleştirin ve en dıştaki kurucuya bakın. $(\lambda x{:}p \to p.\operatorname{inl}_q x)(\lambda y{:}p.y)$ terimi $(p \to p) \vee q$ tipindedir ve $\to$ türünden bir adım $\operatorname{inl}_q (\lambda y{:}p.y)$ verir. Yani sol taraf geçerlidir ve onu $\lambda y{:}p.y$ ispatlar.

::: check chk:cuho-normalization
1. $\operatorname{snd} (\operatorname{abort}_{p \wedge q} f)$ hangi türden bir dolambaçtır ve indirgenmiş terimi nedir?
2. $\lambda a{:}p.\lambda b{:}q.(\lambda x{:}p \wedge q.\langle \operatorname{snd} x, \operatorname{fst} x \rangle) \langle a, b \rangle$ terimini normalleştirin ve her adımın türünü verin.
3. $\lambda x{:}p \vee q.\operatorname{case} x \operatorname{of} \operatorname{inl} y \Rightarrow \operatorname{inr}_q y \mid \operatorname{inr} z \Rightarrow \operatorname{inl}_p z$ terimi normal midir? $x : p \vee p$ bağlamında $\operatorname{case} x \operatorname{of} \operatorname{inl} y \Rightarrow y \mid \operatorname{inr} z \Rightarrow z$ normal midir?
:::
