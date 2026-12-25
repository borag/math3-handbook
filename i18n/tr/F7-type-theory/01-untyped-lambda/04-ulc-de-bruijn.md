---
title: De Bruijn indisleri
source: content/F7-type-theory/01-untyped-lambda/04-ulc-de-bruijn.md
source_hash: "0f19c458"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son iki kısımdaki bütün işin sebebi bağlı değişkenlerin adlarıdır: α-denklik, yeniden adlandırma ve ikisini de gizleyen anlaşma. De Bruijn adları kaldırdı. Bağlı bir değişken, onu hangi $\lambda$'nın bağladığını söyleyen bir sayı olarak yazılır. O zaman α-denk terimler aynı terim olur ve yerine koymak yeniden adlandırma gerektirmez.

## İndisler

Bir terimin ağacında, bağlı bir bulunuştan kendi $\lambda$'sına çıkan yol başka bazı $\lambda$ düğümlerinden geçer. Bunların sayısı bağlayıcıyı belirler: bulunuşun hemen üstündeki en yakın $\lambda$ için $0$, bir sonraki için $1$ ve böyle devam eder.

::: definition def:ulc-de-bruijn (De Bruijn indisi)
İndisli terimler şu kurallarla tanımlanır: her $i$ doğal sayısı bir terimdir, her $x$ değişkeni bir terimdir ve $M$ ile $N$ terim ise $\lambda.M$ ve $M N$ de terimdir. Adlı bir $M$ teriminin, son eleman $x_0$ olmak üzere $\Gamma = x_{n-1}, \dots, x_1, x_0$ ad listesi altındaki $\ulcorner M \urcorner_\Gamma$ çevirisi, $M$ üzerinde özyineleme ile tanımlanır:

1. $x = x_i$ ve her $k < i$ için $x \neq x_k$ ise $\ulcorner x \urcorner_\Gamma = i$; $x$, $\Gamma$ içinde değilse $\ulcorner x \urcorner_\Gamma = x$;
2. $\ulcorner M N \urcorner_\Gamma = \ulcorner M \urcorner_\Gamma\, \ulcorner N \urcorner_\Gamma$;
3. $\ulcorner \lambda x.M \urcorner_\Gamma = \lambda.\ulcorner M \urcorner_{\Gamma, x}$.

$M$'nin çevirisi, boş listeyle, $\ulcorner M \urcorner = \ulcorner M \urcorner_{\varnothing}$'dir. Bağlı bir bulunuşun yerine geçen sayıya **de Bruijn indisi** (de Bruijn index) denir: bulunuş ile bağlayıcısı arasında kalan $\lambda$ düğümlerinin sayısıdır.
:::

::: lean def:ulc-de-bruijn
:::

$\Gamma$ listesi, bulunulan yerin üstündeki $\lambda$ düğümlerinin adlarını tutar, en yakın olan sonda. Serbest bir değişken adını korur. İndisler, Lean'in indisleri gibi $0$'dan başlar. De Bruijn'in kendisi $1$'den başlamıştı [@debruijn1972]. Örneğin,
$$ \ulcorner \lambda x.x(\lambda y.y x)z \urcorner = \lambda.0\,(\lambda.0\,1)\,z. $$
İlk $x$ tek bir $\lambda$'nın, yani kendi $\lambda$'sının altındadır, bu yüzden $0$ alır. İkinci $x$ önce $\lambda y$'nin, sonra $\lambda x$'in altındadır, bu yüzden $1$ alır. @fig:ulc-de-bruijn bu terimi ve çevirisi aynı olan α-denk bir terimi gösteriyor. Paketin yazdırdığı başka örnekler:

```text
S = λx.λy.λz.xz(yz)   λ.λ.λ.2 0 (1 0)
K = λx.λy.x           λ.λ.1
Ω = (λx.xx)(λx.xx)    (λ.0 0) (λ.0 0)
λf.λx.f(fx)           λ.λ.1 (1 0)
λx.x(λy.xy)y          λ.0 (λ.1 0) y
```

::: figure fig:ulc-de-bruijn {fig=f7-ulc-de-bruijn width=1.0}
Solda ve sağda, bağlarıyla birlikte $\lambda x.x(\lambda y.y x)z$ ve $\lambda u.u(\lambda v.v u)z$ terimlerinin ağaçları. Ortada, her ikisinin de de Bruijn indisli ağacı: her bağlı bulunuş, kendisiyle bağlayıcısı arasındaki $\lambda$ düğümlerinin sayısını taşır ve serbest $z$ adını korur. İki terim de $\lambda.0\,(\lambda.0\,1)\,z$ terimine çevrilir.
:::

## İndislerde kaydırma ve yerine koyma

Bir indis $\lambda$ düğümlerini sayar, bu yüzden bir terim bir $\lambda$'nın altına taşınınca değişir. $N$ bir $\lambda$ daha altına konursa, $N$'nin kendisinin dışına işaret eden her indisi $1$ artmalı, $N$'nin içindeki bir $\lambda$'ya işaret eden indisler ise aynı kalmalıdır. Kaydırma bunu yapar.

::: definition def:ulc-shift (İndislerde kaydırma ve yerine koyma)
$d$ ve $c \ge 0$ tam sayıları için $\mathrm{shift}^d_c(M)$ kaydırması, $M$'nin $c$ eşiğine eşit ya da ondan büyük her indisine $d$ ekler:
$$ \mathrm{shift}^d_c(i) = \begin{cases} i + d & \text{eğer } i \ge c, \\ i & \text{eğer } i < c, \end{cases} \qquad \mathrm{shift}^d_c(x) = x, $$
$$ \mathrm{shift}^d_c(\lambda.M) = \lambda.\mathrm{shift}^d_{c+1}(M), \qquad \mathrm{shift}^d_c(M N) = \mathrm{shift}^d_c(M)\, \mathrm{shift}^d_c(N). $$
$N$'nin $j$ indisinin yerine konması olan $M[j := N]$ şöyledir:
$$ i[j := N] = \begin{cases} N & \text{eğer } i = j, \\ i & \text{eğer } i \neq j, \end{cases} \qquad x[j := N] = x, $$
$$ (\lambda.M)[j := N] = \lambda.(M[j + 1 := \mathrm{shift}^1_0(N)]), \qquad (M P)[j := N] = M[j := N]\; P[j := N]. $$
β'nın indisler üzerindeki adımı şudur:
$$ (\lambda.M)\, N \;\to\; \mathrm{shift}^{-1}_0\big(M[0 := \mathrm{shift}^1_0(N)]\big). $$ {#eq:ulc-beta-indices}
:::

::: lean def:ulc-shift
:::

$\lambda$ altında eşik $1$ artar, çünkü eşiğin altındaki indisler artık terimin içindeki bağlayıcılara işaret eder. Yerine koymada, yerine konan değişkenin indisi her $\lambda$ altında $1$ artar ve $N$'nin serbest indisleri dışarıya işaret etmeye devam etsin diye $N$ terimi $1$ kaydırılır. @eq:ulc-beta-indices içinde $\lambda$ kaybolur, bu yüzden gövdenin onun ötesine işaret eden indisleri $1$ azalır. Argüman önce yukarı kaydırılır ki bu azaltma onu eski hâlinde bıraksın. Aşağıdaki algoritma bu üç tanımdan ibarettir. Çeviriyi @alg:ulc-parse verir.

::: algorithm alg:ulc-subst (İndislerde kaydırma ve yerine koyma)
1. girdi: indisli bir $M$ terimi ve kaydırma için $d, c$, ya da yerine koyma için $j, N$
2. kaydırma: $M$'nin ağacında dolaşın. $i \ge c$ olan bir indiste $i + d$ yazın. Bir $\lambda$'nın altında $c + 1$ ile devam edin
3. yerine koyma: $M$'nin ağacında dolaşın. $j$ indisinde $N$ yazın. Bir $\lambda$'nın altında $j + 1$ ve $\mathrm{shift}^1_0(N)$ ile devam edin
4. β: $(\lambda.M) N$ için $\mathrm{shift}^{-1}_0(M[0 := \mathrm{shift}^1_0(N)])$ sonucunu döndürün
:::

::: lean alg:ulc-subst
:::

```go file=examples/F7/ulc/subst.go region=shift
// Shift adds d to each index of m that is at least the cutoff c. Indices
// below c are bound inside m and stay as they are.
func Shift(d, c int, m *Term) *Term {
    switch m.Kind {
    case Var:
        if m.Index >= c {
            return &Term{Kind: Var, Index: m.Index + d, Name: m.Name}
        }
        return m
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Shift(d, c+1, m.Body)}
    case App:
        return A(Shift(d, c, m.Fun), Shift(d, c, m.Arg))
    }
    return m
}

```

```go file=examples/F7/ulc/subst.go region=subst
// Subst replaces the index j in m by n. Under a λ the index of the same
// variable is j+1, and the free indices of n go up by 1.
func Subst(j int, n, m *Term) *Term {
    switch m.Kind {
    case Var:
        if m.Index == j {
            return n
        }
        return m
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Subst(j+1, Shift(1, 0, n), m.Body)}
    case App:
        return A(Subst(j, n, m.Fun), Subst(j, n, m.Arg))
    }
    return m
}

// Beta gives the result of applying λ.m to n: it puts n for the index 0 in
// the body m, and lowers the other free indices of the body by 1, since the λ
// is gone.
func Beta(m, n *Term) *Term {
    return Shift(-1, 0, Subst(0, Shift(1, 0, n), m))
}

```

Paketin testleri üç durumu yazdırır. $(\lambda.\lambda.1\,0)\,y \to \lambda.y\,0$ adımı, @fig:ulc-capture içindeki $(\lambda x.\lambda y.x y)\,y \to \lambda y'.y y'$ adımıdır ve yeniden adlandırma yoktur: serbest $y$ yakalanamaz, çünkü bağlı bir değişkenin çakışacağı bir ad yoktur. Dışına işaret eden $0$ indisi olan $M = 0\,(\lambda.0\,1)\,z$ için de
$$ \mathrm{shift}^1_0(M) = 1\,(\lambda.0\,2)\,z, \qquad M[0 := w] = w\,(\lambda.0\,w)\,z. $$

::: proposition prop:ulc-shift (Kaydırmaların bileşkesi)
İndisli her $M$ terimi ve her $c \ge 0$ için:

1. $\mathrm{shift}^0_c(M) = M$;
2. $d, e \ge 0$ için $\mathrm{shift}^d_c(\mathrm{shift}^e_c(M)) = \mathrm{shift}^{d+e}_c(M)$;
3. $\mathrm{shift}^{-1}_c(\mathrm{shift}^1_c(M)) = M$.
:::

::: proof
$M$ üzerinde tümevarımla, bütün $c$ değerleri için aynı anda ispatlarız, çünkü eşik $\lambda$ altında değişir. Bir $i$ indisi için: 1. maddede $i + 0 = i$. 2. maddede $i \ge c$ ise $i + e \ge c$ olur, bu yüzden iki taraf da $i + e + d$'dir. $i < c$ ise iki taraf da $i$'dir. 3. maddede $i \ge c$ ise $i + 1 \ge c$ olur ve sonuç $i + 1 - 1 = i$'dir. $i < c$ ise hiçbir kaydırma $i$'yi değiştirmez. Bir değişken her kaydırmada aynı kalır. $\lambda.M$ ve $M N$ için, $\lambda$ altında $c + 1$ eşiğiyle tümevarım hipotezi sonucu verir.
:::

::: lean prop:ulc-shift
:::

## Adlara geri dönüş

İndisli bir terimi yazdırmak için her $\lambda$'nın yeniden bir ada ihtiyacı vardır. Paket her $\lambda$'nın taşıdığı adı ipucu olarak saklar. İki yöndeki çeviri tek bir algoritmadır.

::: algorithm alg:ulc-parse (Ayrıştır, çevir ve yazdır) {lean="none: the algorithm reads and prints strings, and no parser or printer for terms is written in Lean yet"}
1. girdi: bir dizgi olarak adlı bir $M$ terimi
2. $M$'yi, @sec:ulc-terms kısmındaki parantez anlaşmalarıyla ağacına ayrıştırın
3. ağacı @def:ulc-de-bruijn ile indislere çevirin ve bulunulan yerin üstündeki $\lambda$ düğümlerinin adlarının $\Gamma$ listesini tutun
4. indisli bir terimi yazdırmak için ağacında, üstteki $\lambda$ düğümlerine verilen adların listesiyle dolaşın
5. bir $\lambda$'da ipucunu alın ve ipucu, gövdede geçen ve bu $\lambda$'nın dışında bağlı ya da serbest olan bir değişkenin adı olduğu sürece bir kesme işareti ekleyin
6. bir $i$ indisinde, listenin sonundan başlayarak $i$ numaralı adı yazdırın
:::

```go file=examples/F7/ulc/term.go region=toindex
// ToIndex translates a named term to indices. A variable bound by the k-th
// enclosing λ, counted from 0 at the nearest, gets the index k; a free
// variable keeps its name.
func ToIndex(m *Named) *Term { return toIndex(m, nil) }

func toIndex(m *Named, env []string) *Term {
    switch m.Kind {
    case Var:
        for k := len(env) - 1; k >= 0; k-- {
            if env[k] == m.Name {
                return &Term{Kind: Var, Index: len(env) - 1 - k, Name: m.Name}
            }
        }
        return F(m.Name)
    case Lam:
        return LN(m.Name, toIndex(m.Body, append(env[:len(env):len(env)], m.Name)))
    }
    return A(toIndex(m.Fun, env), toIndex(m.Arg, env))
}

```

```go file=examples/F7/ulc/term.go region=tonamed
// ToNamed translates a term with indices back to names. Each λ takes its hint
// (or x when it has none), with primes added until the name differs from
// every name that the body uses for another variable, free or bound
// outside. So no variable is captured, and ToIndex(ToNamed(m)) equals m.
func ToNamed(m *Term) *Named { return toNamed(m, nil) }

func toNamed(m *Term, env []string) *Named {
    switch m.Kind {
    case Var:
        if m.Index >= len(env) {
            panic(fmt.Sprintf("loose index %d", m.Index))
        }
        return NVar(env[len(env)-1-m.Index])
    case Free:
        return NVar(m.Name)
    case Lam:
        x := m.Name
        if x == "" {
            x = "x"
        }
        used := outside(m.Body, 0, env)
        for used[x] {
            x += "'"
        }
        return NLam(x, toNamed(m.Body, append(env[:len(env):len(env)], x)))
    }
    return NApp(toNamed(m.Fun, env), toNamed(m.Arg, env))
}

// outside gives the names that the body of a λ at depth d prints for the
// variables it does not bind itself.
func outside(m *Term, d int, env []string) map[string]bool {
    out := map[string]bool{}
    var walk func(m *Term, d int)
    walk = func(m *Term, d int) {
        switch m.Kind {
        case Var:
            if k := m.Index - d - 1; k >= 0 && k < len(env) {
                out[env[len(env)-1-k]] = true
            }
        case Free:
            out[m.Name] = true
        case Lam:
            walk(m.Body, d+1)
        case App:
            walk(m.Fun, d)
            walk(m.Arg, d)
        }
    }
    walk(m, d)
    return out
}

```

`TestRoundTrip` testi, @sec:ulc-strategies içindeki yirmi terim üzerinde, yazdırılan bir terimin kendisi olarak geri okunduğunu ve adlara ve geri indislere yapılan çevirinin aynı indisli terimi verdiğini kontrol eder.

::: theorem thm:ulc-de-bruijn (Adlar ve indisler) {lean="none: only part 1 is in reach; part 2, that substitution commutes with the de Bruijn translation, needs a long proof over the two syntaxes"}
1. Adlı $M$ ve $N$ terimleri için $M =_\alpha N$ eşitliği ancak ve ancak $\ulcorner M \urcorner = \ulcorner N \urcorner$ ise sağlanır.
2. Yerine koyma, çeviriyle değişmelidir: adlı $M$, $N$ terimleri ve bir $x$ değişkeni için
$$ \ulcorner M[x := N] \urcorner = \mathrm{shift}^{-1}_0\big(\ulcorner M \urcorner_{x}[0 := \mathrm{shift}^1_0(\ulcorner N \urcorner)]\big). $$
:::

2\. madde, adlar üzerindeki $(\lambda x.M) N \to M[x := N]$ adımının ve indisler üzerindeki @eq:ulc-beta-indices adımının aynı terimi verdiğini söyler. Bu yüzden sonraki kısımların teorisi iki biçimden herhangi birinde yapılabilir.

::: proof
1\. maddeyi ispatlarız, 2. maddeyi @exr:ulc-de-bruijn-proof için bırakırız. $M$'nin boyutu üzerinde tümevarımla, bütün $\Gamma$ listeleri için aynı anda, $M =_\alpha N$ eşitliğinin ancak ve ancak $\ulcorner M \urcorner_\Gamma = \ulcorner N \urcorner_\Gamma$ ise sağlandığını ispatlarız. Değişkenler ve uygulamalar @def:ulc-alpha ile @def:ulc-de-bruijn içindeki 1. ve 2. maddelerden çıkar. $\lambda x.P$ ve $\lambda y.Q$ için, $z$, iki terimin hiçbirinde ve $\Gamma$ içinde geçmeyen bir değişken olsun. Bağlı bir değişkeni ve bulunuşlarını hiçbir yerde geçmeyen bir değişkene yeniden adlandırmak indisleri değiştirmez, bu yüzden
$$ \ulcorner \lambda x.P \urcorner_\Gamma = \lambda.\ulcorner P \urcorner_{\Gamma, x} = \lambda.\ulcorner P\{z/x\} \urcorner_{\Gamma, z}, $$
ve $\lambda y.Q$ için de aynısı geçerlidir. Demek ki çeviriler ancak ve ancak $\ulcorner P\{z/x\} \urcorner_{\Gamma, z} = \ulcorner Q\{z/y\} \urcorner_{\Gamma, z}$ ise eşittir. Tümevarım hipotezine göre bu ancak ve ancak $P\{z/x\} =_\alpha Q\{z/y\}$ ise doğrudur, yani @def:ulc-alpha içindeki 3. maddeye göre ancak ve ancak $\lambda x.P =_\alpha \lambda y.Q$ ise doğrudur.
:::

`TestSubstNamedAgrees` testi, @thm:ulc-de-bruijn teoreminin 2. maddesini, serbest değişkenleri $x$ ve $y$ arasından olan, boyutu $5$'e kadar bütün $M$ terimleri için ve $N$'nin dört seçimi için kontrol eder. De Bruijn, indisleri ilk ispat denetçilerinden biri olan Automath için yazdı [@debruijn1972]. Bu, F4'teki [[de-bruijn-criterion|de Bruijn ölçütü]]nün de Bruijn'idir. Lean'in çekirdeği (@def:tac-proof-kernel) bağlı bir değişkeni, bu kısımdaki $i$ indisiyle `bvar i` olarak, serbest bir değişkeni ise benzersiz bir adla `fvar` olarak saklar. Bağlı değişkenler için indis, serbest değişkenler için ad kullanan bu karışıma yerel olarak adsız denir.

```lean
import Lean
open Lean Elab Term Meta in
#eval show TermElabM Unit from do
  let e ← instantiateMVars (← elabTerm (← `(fun (f : Nat → Nat) (x : Nat) => f x)) none)
  IO.println (repr e.bindingBody!.bindingBody!)
```

```text
Lean.Expr.app (Lean.Expr.bvar 1) (Lean.Expr.bvar 0)
```

`f` ve `x` adları, pakette olduğu gibi yalnızca yazdırma için ipucu olarak tutulur. `f x` gövdesi `app (bvar 1) (bvar 0)` olur.

::: check chk:ulc-de-bruijn
1. $\lambda x.\lambda y.y x$ ve $\lambda f.\lambda x.f(f x)$ terimlerini indislere çevirin.
2. $\lambda.\lambda.0\,(1\,0)$ terimini adlara geri çevirin.
3. $\mathrm{shift}^2_1(\lambda.0\,1\,2)$ değerini hesaplayın.
:::
