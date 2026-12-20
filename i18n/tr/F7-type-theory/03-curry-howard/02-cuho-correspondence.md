---
title: Tip olarak formüller
source: content/F7-type-theory/03-curry-howard/02-cuho-correspondence.md
source_hash: "ecb7fbc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda doğal çıkarımın türetimleri, Bölüm 2'deki tipli terimlerle eşleştirilir. Önce eşleşmenin zaten tam olduğu koşullu önerme için yapılır, sonra iki sistemin aynı formülleri türettiği ispatlanır. @sec:cuho-connectives öbür bağlaçları ekler.

## İki sistem yan yana

F2'deki koşullu önerme kuralları ile Bölüm 2'deki $\lambda$ ve uygulama için tipleme kuralları şunlardır:
$$ \dfrac{\begin{matrix} [A]^{n} \\ \vdots \\ B \end{matrix}}{A \to B}\ {\to}\mathrm{I}^{n} \qquad \dfrac{A \to B \quad A}{B}\ {\to}\mathrm{E} \qquad\qquad \dfrac{\Gamma, x : A \vdash M : B}{\Gamma \vdash \lambda x{:}A.M : A \to B}\ {\to}\mathrm{I} \qquad \dfrac{\Gamma \vdash M : A \to B \quad \Gamma \vdash N : A}{\Gamma \vdash M N : B}\ {\to}\mathrm{E} $$
Tipleme kurallarından terimleri ve bağlamları silersek mantığın kurallarını elde ederiz. Terimler, türetimin ne yaptığını kaydeder. Bağlamdaki bir $x$ değişkeni bir varsayımdır. $x : A$ ifadesi $\Gamma$ içinde olduğunda $\Gamma \vdash x : A$ türeten var kuralı, bir türetimin $A$ yaprağıdır. ${\to}\mathrm{I}$ kuralı $x$'i bağlamdan çıkarır ve $\lambda$ onu bağlar: bu, $n$ etiketli varsayımların kapatılmasıdır. ${\to}\mathrm{E}$ kuralı modus ponens'tir. $M N$ uygulaması ise hangi $A \to B$ türetiminin ve hangi $A$ türetiminin birleştirildiğini kaydeder.

Bir değişkenin adı etiket görevi görür. Aynı formülün farklı etiketli iki varsayımı farklı kurallarla kapatılabilir ve değişkenler bunları birbirinden ayırır. $p \to p \to p$ formülünün yalnızca etiketleri farklı olan iki türetimi vardır: birinde en alttaki ${\to}\mathrm{I}^{1}$ kuralı $p$ yaprağını kapatır, ötekinde üstteki ${\to}\mathrm{I}^{2}$ kuralı kapatır. Bunlar $\lambda x{:}p.\lambda y{:}p.x$ ve $\lambda x{:}p.\lambda y{:}p.y$ terimleridir ve farklı fonksiyonlardır.

## İspat terimleri

::: definition def:cuho-proof-term (İspat terimi)
[[proof-term|İspat terimi]], tipleri formül olan ve şu gramerle kurulan, Bölüm 2'deki Church biçiminde bir terimdir:
$$ M ::= x \mid \lambda x{:}A.M \mid M N \mid \langle M, N \rangle \mid \operatorname{fst} M \mid \operatorname{snd} M \mid \operatorname{inl}_B M \mid \operatorname{inr}_A M \mid \operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \mid \operatorname{abort}_A M. $$
Tipleme kuralları, @def:stlc-typing içindeki var, ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ kuralları, @sec:stlc-rules içindeki çarpım ve toplam kuralları ($A \times B$ yerine $A \wedge B$, $A + B$ yerine $A \vee B$ yazılarak) ve $\bot$ için şu kuraldır:
$$ \dfrac{\Gamma \vdash M : \bot}{\Gamma \vdash \operatorname{abort}_A M : A}\ {\bot}\mathrm{E} $$
$\Gamma$ bağlamında $A$'nın bir ispat terimi, $\Gamma \vdash M : A$ olan bir $M$ terimidir.
:::

$\Gamma$ bağlamı, @def:stlc-context içindeki gibi, formüllü ve birbirinden farklı değişkenlerin listesidir. Yalnızca $\lambda$ ve uygulamanın geçtiği bir terim, koşullu önerme parçasının terimidir. Bu kısmın geri kalanı bu terimler hakkındadır, öbürlerini @sec:cuho-connectives ele alır. Her terim kurucusunun tek bir tipleme kuralı olduğundan, verilen bir bağlamda her terimin en çok bir tipi vardır ve @prop:stlc-unique-type önermesinde olduğu gibi $\Gamma \vdash M : A$ türetimini $M$ belirler.

## Türetimlerden terimlere ve geri

Türetimlerden terimlere giden eşleme, türetimi sonuçtan yukarı doğru okur. $n$ etiketli her varsayım $x_n$ değişkeni olur. Hiçbir kuralın kapatmadığı bir varsayım, değişkenini bağlamda tutar.

::: algorithm alg:cuho-extract (Türetimlerin ispat terimleri)
Girdi: @alg:pnd-check biçiminde sezgici bir $D$ türetimi. Çıktı: bir $M$ ispat terimi ve açık varsayımların $\Delta$ bağlamı. Burada $\Delta \vdash M : A$ olur ve $A$, $D$'nin sonucudur.

1. $D$, $n$ etiketli bir $B$ varsayımı ise $M = x_n$ olsun. Aşağıdaki hiçbir kural $n$ etiketini kapatmıyorsa, $x_n : B$'yi $\Delta$'ya ekleyin, zaten oradaysa eklemeyin. $n = 0$ ise ya da $x_n$ $\Delta$ içinde başka bir formülle yer alıyorsa, $x_n$ yerine $B$ için yeni bir $u_k$ değişkeni kullanın, her formül için bir tane.
2. $D$, sonucu $B \to C$ olan ve öncül türetimi $D_1$ olan ${\to}\mathrm{I}^{n}$ ile bitiyorsa, $M = \lambda x_n{:}B.M_1$ olsun. Burada $M_1$, $D_1$'in terimidir.
3. $D$, $B \to C$ öncül türetimi $D_1$ ve $B$ öncül türetimi $D_2$ olan ${\to}\mathrm{E}$ ile bitiyorsa, $M = M_1 M_2$ olsun.
4. Öteki kurallar için @sec:cuho-connectives içindeki tablonun verdiği terim kurucusunu aynı biçimde kullanın.
5. $D$ RAA kullanıyorsa başarısızlık bildirin: türetim sezgici değildir.

Geri eşleme, yani $\Delta \vdash M : A$ olan bir $M$ ispat teriminden bir türetime geçiş, $\Delta$'nın değişkenlerine sırayla $1, 2, \dots$ etiketlerini ve her $\lambda$'ya, dıştan içe doğru, sıradaki boş etiketi verir ve 1'den 4'e kadar olan adımları tersine çevirir.
:::

Paketin `Extract` fonksiyonu ilk eşlemedir. Sonunda `TypeOf` fonksiyonunu çağırır. Bu fonksiyon terimi tipleme kurallarıyla kontrol eder, böylece adımların kaçırdığı bir türetim hatası tip hatası olarak görünür.

```go file=examples/F7/cuho/check.go region=cuho-extract
// Extract turns an intuitionistic derivation of examples/F2/nd into a proof term. The assumption with the label n
// becomes the variable xn, and each rule becomes its term former. An open assumption with the label 0, or with a
// label that an open assumption of another formula has, becomes a variable un instead, one for each formula.
// Extract also gives the context of the open assumptions.
func Extract(d *nd.Derivation) (*Term, Context, error) {
    var open Context
    var ext func(d *nd.Derivation, bound map[int]bool) (*Term, error)
    ext = func(d *nd.Derivation, bound map[int]bool) (*Term, error) {
        a := FromF2(d.Concl)
        x := func(i int) string { return fmt.Sprintf("x%d", d.Labels[i]) }
        with := func(ls ...int) map[int]bool {
            b := map[int]bool{}
            for k := range bound {
                b[k] = true
            }
            for _, l := range ls {
                b[l] = true
            }
            return b
        }
        var ms []*Term
        for k, s := range d.Sub {
            b := bound
            if d.Rule == "impI" {
                b = with(d.Labels[0])
            } else if d.Rule == "orE" && k > 0 {
                b = with(d.Labels[k-1])
            }
            m, err := ext(s, b)
            if err != nil {
                return nil, err
            }
            ms = append(ms, m)
        }
        switch d.Rule {
        case "hyp":
            if bound[d.Labels[0]] {
                return Va(x(0)), nil
            }
            for _, b := range open {
                if b.Type.String() == a.String() && (b.Name == x(0) || d.Labels[0] == 0 && b.Name[0] == 'u') {
                    return Va(b.Name), nil
                }
            }
            name := x(0)
            if _, used := open.lookup(name); used || d.Labels[0] == 0 {
                name = fmt.Sprintf("u%d", len(open)+1)
            }
            open = append(open, Binding{name, a})
            return Va(name), nil
        case "impI":
            return La(x(0), a.A, ms[0]), nil
        case "impE":
            return Ap(ms[0], ms[1]), nil
        case "andI":
            return &Term{Kind: Pair, M: ms[0], N: ms[1]}, nil
        case "andE1":
            return &Term{Kind: Fst, M: ms[0]}, nil
        case "andE2":
            return &Term{Kind: Snd, M: ms[0]}, nil
        case "orI1":
            return &Term{Kind: Inl, T: a.B, M: ms[0]}, nil
        case "orI2":
            return &Term{Kind: Inr, T: a.A, M: ms[0]}, nil
        case "orE":
            return &Term{Kind: Case, M: ms[0], X: x(0), N: ms[1], Y: x(1), P: ms[2]}, nil
        case "botE":
            return &Term{Kind: Abort, T: a, M: ms[0]}, nil
        }
        return nil, fmt.Errorf("the rule %s has no proof term: the derivation is not intuitionistic", d.Rule)
    }
    m, err := ext(d, map[int]bool{})
    if err != nil {
        return nil, nil, err
    }
    if _, err := TypeOf(open, m); err != nil {
        return nil, nil, err
    }
    return m, open, nil
}
```

`Derive` fonksiyonu geri eşlemedir. `Show` ise bir türetimi, her öncül sonucundan bir adım içeride olacak biçimde ve önce kural ile etiketi yazarak basar. `ExampleExtract`, F2 biçiminde, $(p \to q) \to (\neg q \to \neg p)$ karşıt tersinin bir türetimi üzerinde iki eşlemeyi de çalıştırır. Bu türetimin üst kısmı, @sec:pnd-or-negation içinde $p \to q$ ve $\neg q$ varsayımlarından $\neg p$'nin türetimidir. Üstten $1$, $2$, $3$ etiketli üç ${\to}\mathrm{I}$ kuralı varsayımlarını kapatır:

```text
(impI 3 {(p → q) → (¬q → ¬p)} (impI 2 {¬q → ¬p} (impI 1 {¬p}
  (impE {⊥} (hyp 2 {¬q}) (impE {q} (hyp 3 {p → q}) (hyp 1 {p}))))))
```

Program terimi tipiyle birlikte, sonra da `Derive` fonksiyonunun terimden kurduğu türetimi basar:

```text
λx3:p → q.λx2:¬q.λx1:p.x2 (x3 x1) : (p → q) → ¬q → ¬p
→I 1  (p → q) → ¬q → ¬p
  →I 2  ¬q → ¬p
    →I 3  ¬p
      →E  ⊥
        [2]  ¬q
        →E  q
          [1]  p → q
          [3]  p
```

Terim ispatı tek satırda söyler: $x_3 : p \to q$, $x_2 : \neg q$ ve $x_1 : p$ verildiğinde, $q$ elde etmek için $x_3$'ü $x_1$'e uygulayın, $\bot$ elde etmek için de $x_2$'yi bunun üzerine uygulayın. `Derive` fonksiyonunun kurduğu türetim, etiketleri alttan numaralanmış girdidir ve F2'nin denetleyicisi onu açık varsayım olmadan kabul eder. `TestExtractDerive` testi 300 rastgele formül alır. @sec:cuho-inhabitation içindeki aramanın bulduğu her kapalı terim için, `Derive` sonrasında `Extract` çağrılınca aynı türetimi veren bir terim elde edildiğini kontrol eder.

## Eşleme

::: proposition prop:cuho-proof-to-term (Türetimler ve terimler)
1. $D$, $A$'nın sezgici bir türetimi ise @alg:cuho-extract, $\Delta \vdash M : A$ olan bir $M$ terimi ve bir $\Delta$ bağlamı verir. $\Delta$'nın formülleri, $D$'nin açık varsayımlarının formülleridir.
2. $\Delta \vdash M : A$ ise geri eşleme, açık varsayımlarının formülleri $\Delta$ içinde olan, $A$'nın sezgici bir türetimini verir.
3. İki eşleme, bağlı değişkenlerin adları ve etiketlerin numaraları farkıyla birbirinin tersidir.
:::

::: proof
Madde 1, $D$ üzerinde tümevarımla ispatlanır ve koşullu önerme için durumları veriyoruz. $D$, $B$'nin bir varsayımı ise $M$, $\Delta$'nın $B$ tipini verdiği bir değişkendir ve var kuralı $\Delta \vdash M : B$ türetir. $D$, sonucu $B \to C$ olan ${\to}\mathrm{I}^{n}$ ile bitiyorsa, $C$'nin $D_1$ öncül türetiminin, tümevarım hipotezi gereğince, $\Delta_1 \vdash M_1 : C$ olan bir $M_1$ terimi vardır. Burada $\Delta_1$, $D_1$'in açık varsayımlarını listeler. $n$ etiketli açık varsayımlarının formülü, ${\to}\mathrm{I}$'nın yan koşulu gereğince $B$'dir. Dolayısıyla $\Delta_1$, $\Delta$'ya $x_n : B$ eklenmiş hâlidir. ($D_1$'de böyle bir varsayım yoksa $\Delta_1$ doğrudan $\Delta$'dır ve bu durumda zayıflatma, @prop:stlc-weakening, onu ekler.) ${\to}\mathrm{I}$ kuralı $\Delta \vdash \lambda x_n{:}B.M_1 : B \to C$ verir. $D$, ${\to}\mathrm{E}$ ile bitiyorsa iki öncül türetim $\Delta_1 \vdash M_1 : B \to C$ ve $\Delta_2 \vdash M_2 : B$ verir. İki bağlam da $\Delta$'nın parçalarıdır ve zayıflatma ile ${\to}\mathrm{E}$, $\Delta \vdash M_1 M_2 : C$ verir. Farklı formüllü iki açık varsayıma farklı değişkenler veren adım, $\Delta$'nın bir bağlam olarak kalmasını sağlar.

Madde 2, $\Delta \vdash M : A$ türetimi üzerinde tümevarımla ispatlanır ve her tipleme kuralı, aynı adlı mantık kuralına dönüşür: var, değişkenin etiketini taşıyan bir yaprağa; $\lambda x{:}B.M_1$ için ${\to}\mathrm{I}$, $x$'in etiketini taşıyan ${\to}\mathrm{I}$ kuralına, ki bu kural $x$'in yapraklarını kapatır ve başkalarını kapatmaz, çünkü farklı değişkenlerin etiketleri farklıdır; ${\to}\mathrm{E}$ ise ${\to}\mathrm{E}$ kuralına dönüşür. Madde 3, bir eşlemenin her adımı ötekinin bir adımını geri aldığı için geçerlidir.
:::

::: theorem thm:cuho-curry-howard (Curry-Howard eşlemesi)
$\Gamma = B_1, \dots, B_k$ formüller olsun. O zaman $\Gamma \vdash_{\mathrm{i}} A$ ancak ve ancak $x_1 : B_1, \dots, x_k : B_k \vdash M : A$ olan bir $M$ ispat terimi varsa geçerlidir. Özellikle $\vdash_{\mathrm{i}} A$ ancak ve ancak tip olarak okunan $A$'nın bir kapalı terimi varsa geçerlidir.
:::

::: proof
$\Gamma \vdash_{\mathrm{i}} A$ ise açık varsayımları $\Gamma$ içinde olan, $A$'nın sezgici bir $D$ türetimini alın. @prop:cuho-proof-to-term önermesinin 1. maddesi, $\Delta$'nın formülleri $\Gamma$ içinde olacak biçimde $\Delta \vdash M : A$ verir. $\Delta$'nın $B_i$ formüllü her değişkenini $x_i$ ile değiştirin. Aynı formüllü iki değişken tek değişken olur ve bu, $M$'nin tipini korur. Zayıflatma, geçmeyen $x_i$'leri ekler. Tersine, 2. madde bir terimi, açık varsayımlarının formülleri $B_1, \dots, B_k$ arasında olan, $A$'nın sezgici bir türetimine çevirir.
:::

Eşleme her bağlaç için geçerlidir: @sec:cuho-connectives, $\wedge$, $\vee$ ve $\bot$ için ispatın durumlarını verir. Buna **Curry-Howard eşlemesi** (Curry-Howard correspondence) denir: formüller tiplerdir, sezgici türetimler ispat terimleridir ve türetilebilir formüller, kapalı terimi olan tiplerdir. Curry 1934'te $K$ ve $S$ kombinatörlerinin tiplerinin, Hilbert'in koşullu önerme mantığının aksiyomları olduğunu gördü [@curry1934]. Howard ise 1969 tarihli bir notta eşlemeyi bütün bağlaçlarla doğal çıkarıma genişletti [@howard1980].

Eşleme, ispatlar hakkındaki soruları terimler hakkındaki sorulara çevirir. @thm:stlc-strong-normalization, @sec:cuho-normalization içinde türetimler hakkında bir teorem olur. “$A$ türetilebilir mi?” sorusu “$A$ tipinin kapalı bir terimi var mı?” sorusuna, yani @sec:cuho-inhabitation içindeki doluluk problemine dönüşür. Bir önermenin ispatının, tip olarak önermenin bir terimi olduğu (@def:typ-propositions-as-types) Lean ise bu okumanın tanım olduğu bir sistemdir.

::: check chk:cuho-correspondence
1. F2 biçimindeki `(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))` türetiminin ispat terimini yazın.
2. $\lambda f{:}p \to q.\lambda x{:}p.f(f x)$ teriminin türetimini yazın ya da başarısız olan kuralı söyleyin.
3. $p \to p \to p \to p$ tipinin redeksi olmayan kaç kapalı terimi vardır? Formülün yalnızca ${\to}\mathrm{I}$ ve varsayımlar kullanan kaç türetimi vardır?
:::
