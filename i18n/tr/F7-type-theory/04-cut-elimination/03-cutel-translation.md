---
title: Doğal çıkarım ve sekuentler
source: content/F7-type-theory/04-cut-elimination/03-cutel-translation.md
source_hash: "ab01d585"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Bölüm 3'ün ispat terimlerini, yani doğal çıkarımın türetimlerini, LJ + Cut türetimlerine çevirir ve geri döndürür. İki hesap aynı sekuentleri türetir. Çeviri ayrıca kesmelerin nereden geldiğini de gösterir: ana öncülü bir varsayım olmayan bir eleme kesme olur ve bir dolambaç, bir önceki adımda bir sağ kuralın getirdiği formül üzerinde bir kesme olur.

Her yerde $\Gamma = A_1, \ldots, A_n$ ve $g$, birbirinden farklı değişkenlerden oluşan $x_1 : A_1, \ldots, x_n : A_n$ bağlamıdır. Böylece $g \vdash M : C$ olan $M$ ispat terimleri, $C$'nin $\Gamma$ varsayımlarından türetimleridir (@thm:cuho-curry-howard).

## Terimlerden sekuentlere

Bir giriş, kendi bağlacının sağ kuralı olur. $A$ tipindeki $N$ ana kısmına sahip bir $E[N]$ elemesi (@sec:cuho-normalization içindeki gösterimle), $A$ için sol kural olur. $N$ bir $y$ değişkeni ise $A$ zaten sol taraftadır ve sol kural onun üzerinde işler. Aksi hâlde $N$'nin türetimi $\Gamma \Rightarrow A$ verir ve $A$ üzerinde bir kesme, $A$'yı sol tarafa koyar.

::: theorem thm:cutel-translation (Doğal çıkarım ve LJ)
1. $g \vdash M : C$ ise $\Gamma \Rightarrow C$'nin LJ + Cut içinde bir türetimi vardır. Bu türetimde, $M$'nin ana kısmı değişken olmayan her elemesi için bir kesme bulunur.
2. $\Gamma \Rightarrow C$'nin LJ + Cut içinde bir türetimi varsa, bir $M$ ispat terimi için $g \vdash M : C$ olur. Türetimde kesme yoksa $M$ normaldir.

Yani ancak ve ancak $C$'nin $\Gamma$'dan sezgici bir türetimi varsa $\Gamma \Rightarrow C$, LJ + Cut içinde türetilebilirdir.
:::

::: proof
Madde 1'i $M$ üzerinde tümevarımla ispatlarız. $C$ tipinde bir değişken, $C$'nin $\Gamma$ içinde olduğu $\Gamma \Rightarrow C$'yi verir ve bunu @lem:cutel-identity türetir. $M = \lambda x{:}A.N$ ise tümevarım hipotezi $N$'den $\Gamma, A \Rightarrow B$ verir ve $\mathrm{R}{\to}$, $\Gamma \Rightarrow A \to B$ verir. İkililer ve içine gömmeler de $\mathrm{R}{\wedge}$, $\mathrm{R}{\vee}_1$ ve $\mathrm{R}{\vee}_2$ ile aynı biçimde gider.

$M = E[N]$, ana kısmı $y : A$ değişkeni olan bir eleme olsun; böylece $\Gamma = \Gamma', A$ olur. $A = B \to C$ iken $M = y P$ ise tümevarım hipotezi $P$'den $\Gamma \Rightarrow B$ verir, @lem:cutel-identity $\Gamma', C \Rightarrow C$ verir ve $\mathrm{L}{\to}$, $\Gamma \Rightarrow C$ verir. $A = C \wedge B$ iken $M = \operatorname{fst} y$ ise $\Gamma', C, B \Rightarrow C$ özdeşliği üzerinde $\mathrm{L}{\wedge}$, $\Gamma \Rightarrow C$ verir; $\operatorname{snd} y$ de aynıdır. $M = \operatorname{abort}_C y$ ise $A = \bot$ olur ve $\mathrm{L}{\bot}$, $\Gamma \Rightarrow C$ verir. $A = B_1 \vee B_2$ iken $M = \operatorname{case} y \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} z \Rightarrow N_2$ ise tümevarım hipotezi $\Gamma, B_1 \Rightarrow C$ ve $\Gamma, B_2 \Rightarrow C$ verir; sonra $\mathrm{L}{\vee}$, $A$'nın iki kopyasıyla $\Gamma, A \Rightarrow C$ verir ve daraltma (@thm:cutel-admissible) $\Gamma \Rightarrow C$ verir.

Ana kısım $N$ değişken değilse tümevarım hipotezi $N$'den $\Gamma \Rightarrow A$ verir. Önceki paragraftaki kurulum, $y$ yerine $A$'nın yeni bir kopyasıyla, $\Gamma, A \Rightarrow C$ verir. Bu kurulumun $M$'nin diğer parçalarından aldığı türetimler fazladan $A$'yı zayıflatma (@lem:cutel-weaken) ile alır. $A$ üzerinde bir kesme $\Gamma \Rightarrow C$ verir. Kesmenin yapıldığı tek yer burasıdır. İspat daraltma ve zayıflatmayı kullanır; bunları LJ için @thm:cutel-admissible ve @lem:cutel-weaken verir. Kesme kuralının öncüllerinde ve sonucunda bağlam aynı olduğu için aynı ispatlar kesme kuralıyla birlikte LJ'de de işler.

Madde 2'yi türetim üzerinde tümevarımla, her kural için bir terim vererek ispatlarız. $\mathrm{Ax}$, $g$'nin $p$ tipindeki bir değişkenini verir ve $\mathrm{L}{\bot}$, $y : \bot$ değişkeni için $\operatorname{abort}_C y$ verir. Sağ kurallar girişleri verir. Sol kurallar için, esas formülün $g$ içindeki değişkeni $y : A$ olsun ve $g'$, $g$'nin onsuz bağlamı olsun. $A = B \wedge D$ iken $\mathrm{L}{\wedge}$'nin öncülünün $g', x_1 : B, x_2 : D$ içindeki terimi $N$ ise $N[x_1 := \operatorname{fst} y][x_2 := \operatorname{snd} y]$ alın. $\mathrm{L}{\vee}$'nin öncüllerinin terimleri $N_1$ ve $N_2$ ise $\operatorname{case} y \operatorname{of} \operatorname{inl} x_1 \Rightarrow N_1 \mid \operatorname{inr} x_2 \Rightarrow N_2$ alın. $A = B \to D$ iken $\mathrm{L}{\to}$'nun öncüllerinin terimleri $g$ içinde $S$ ve $g', x : D$ içinde $N$ ise $N[x := y S]$ alın. $D$ üzerindeki bir kesmenin öncül terimleri $g$ içinde $N$ ve $g, x : D$ içinde $P$ ise $(\lambda x{:}D.P) N$ verir. Her terim, Bölüm 3'ün tipleme kuralları ve yerine koyma lemması (@prop:stlc-substitution) gereğince $C$ tipindedir.

Türetimde kesme yoksa bu yapının yaptığı her eleme, ana kısmı bir $y$ değişkeni olan $\operatorname{fst} y$, $\operatorname{snd} y$, $y S$, $y$ üzerinde bir case ya da $y$'nin bir abortudur. Yerine koymalar da değişkenlerin yerine yalnızca $\operatorname{fst} y$, $\operatorname{snd} y$ ve $y S$ terimlerini koyar. Böylece $M$'nin her elemesinin ana kısmı bir değişken ya da ilk üç türden bir elemedir; hiçbir zaman bir giriş, bir case ya da bir abort değildir ve $M$'de dolambaç yoktur (@def:cuho-detour).

Teoremin son cümlesi, 1. ve 2. maddelerden ve @thm:cuho-curry-howard teoreminden çıkar.
:::

Madde 1, `FromTerm` fonksiyonudur; terimin tipini kontrol eder ve `fromTerm`'ü çağırır. `fromTerm`'ün çağırdığı `left` fonksiyonu, ispattaki gibi bir eleme için sol kuralı kurar. Ana kısım değişken değilse önce onun tipi üzerinde bir kesme gelir ve `left`, diğer kısımların türetimlerini onunla zayıflatır:

```go file=examples/F7/seq/translate.go region=cutel-from-nd
// fromTerm is FromTerm for a term that has a type in g, and so has each of its parts.
func fromTerm(g cuho.Context, m *cuho.Term) *Deriv {
    gamma := make([]*P, len(g))
    for i, b := range g {
        gamma[i] = b.Type
    }
    c, _ := cuho.TypeOf(g, m)
    ext := func(x string, a *P) cuho.Context {
        return append(append(cuho.Context{}, g...), cuho.Binding{Name: x, Type: a})
    }
    switch m.Kind {
    case cuho.Var:
        return Id(without(gamma, c), c)
    case cuho.Lam:
        return mk(gamma, c, RImp, nil, fromTerm(ext(m.X, m.T), m.M))
    case cuho.Pair:
        return mk(gamma, c, RAnd, nil, fromTerm(g, m.M), fromTerm(g, m.N))
    case cuho.Inl:
        return mk(gamma, c, ROr1, nil, fromTerm(g, m.M))
    case cuho.Inr:
        return mk(gamma, c, ROr2, nil, fromTerm(g, m.M))
    }
    // an elimination: the left rule for its major premise, of type a. If the major premise is a variable, a is in Γ
    // and the left rule acts on it. Otherwise a cut on a comes first, whose right premise Γ, a ⇒ C ends with the
    // left rule.
    a, _ := cuho.TypeOf(g, m.M)
    if m.M.Kind == cuho.Var {
        return left(g, gamma, m, a, c, false)
    }
    return mk(gamma, c, Cut, a, fromTerm(g, m.M), left(g, with(gamma, a), m, a, c, true))
}
```

Madde 2 ise `translate.go` dosyasındaki `ToTerm` fonksiyonudur. Kuralları tek tek izler ve yeni değişkenleri karşılaştığı sırayla $x_1$, $x_2$, ... diye adlandırır.

## Kesme bir dolambaçtır

@fig:cuho-detour içindeki $\lambda x{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x, \operatorname{fst} x \rangle$ terimini alın. $\operatorname{fst}$ elemesinin ana kısmı ikilidir, bu yüzden çeviri, ikilinin $q \wedge p$ tipi üzerinde bir kesme yapar. `seq -cut` komutu kapalı bir terimi çevirir ve türetimi yazdırır:

```text
R→   ⇒ p ∧ q → q
  Cut  p ∧ q ⇒ q   cut formula q ∧ p
    R∧   p ∧ q ⇒ q ∧ p
      L∧   p ∧ q ⇒ q
        Ax   p, q ⇒ q
      L∧   p ∧ q ⇒ p
        Ax   p, q ⇒ p
    L∧   p ∧ q, q ∧ p ⇒ q
      Ax   p ∧ q, q, p ⇒ q
rules 9, cuts 1
```

Kesmenin sol öncülü, $q \wedge p$'nin girişi olan $\mathrm{R}{\wedge}$ ile biter. Sağ öncülü ise $q \wedge p$ üzerinde işleyen $\mathrm{L}{\wedge}$ ile, yani elemeyle biter. Genel olarak birinci türden bir dolambaç (@def:cuho-detour), ana kısmı aynı bağlacın bir girişi olan bir elemedir. Bu yüzden onun kesmesinin sol öncülü, kesme formülünün sağ kuralıyla, sağ öncülü de onun sol kuralıyla biter. @sec:cutel-hauptsatz böyle bir kesmeye *esas* kesme der ve onu, bir indirgeme adımının dolambacı kaldırması gibi, kesme formülünün parçaları üzerindeki kesmelerle kaldırır.

Her kesme bir dolambaç değildir. $\lambda x{:}(p \to q) \wedge (p \to r).\lambda y{:}p.\langle \operatorname{fst} x\, y, \operatorname{snd} x\, y \rangle$ terimi normaldir. Ama iki uygulamasının ana kısımları $\operatorname{fst} x$ ve $\operatorname{snd} x$ değişken değildir ve `seq -cut`, $p \to q$ ve $p \to r$ üzerinde iki kesmesi olan, $21$ kurallık bir türetim yapar. Bunların sol öncülleri bir sağ kuralla değil, $\mathrm{L}{\wedge}$ ile biter. Onları kaldırmak, terimi aynı normal terim olan $11$ kurallık bir türetim verir. Sekuent hesabının sol kuralları yalnızca sol taraftaki formüller üzerinde işleyebilir; doğal çıkarımın bir elemesi ise başka bir elemenin sonucu üzerinde işleyebilir. Çevirinin kesmeleri bu farkı kapatır.

Öbür yönde teoremin 2. maddesi, $D$ üzerindeki bir kesmeyi $(\lambda x{:}D.P) N$ redeksi, yani $\to$ türünden bir dolambaç olarak okur. Böylece LJ'nin kesmesiz türetimleri normal terimleri verir ve kesmeler dolambaçları verir; yukarıdaki nedenle çevirinin yaptığı kesmeler farkıyla.

::: check chk:cutel-translation
1. $\lambda x{:}p \to q.\lambda y{:}q \to r.\lambda z{:}p.y (x z)$ terimi için çeviri kaç kesme yapar? Neden?
2. @sec:cutel-sequents içindeki $p \wedge q \Rightarrow q \wedge p$ türetimi için, $x_1 : p \wedge q$ ile, @thm:cutel-translation teoreminin 2. maddesi hangi terimi verir?
3. Bir türetim, öncülleri $\Rightarrow p \to p$ ve $p \to p \Rightarrow p \to p$ türeten, $p \to p$ üzerinde bir kesmeyle biter. Madde 2 bunun için hangi redeksi verir?
:::
