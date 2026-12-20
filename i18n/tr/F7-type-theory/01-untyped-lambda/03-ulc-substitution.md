---
title: Yerine koyma
source: content/F7-type-theory/01-untyped-lambda/03-ulc-substitution.md
source_hash: "d71a4b92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

β kuralı, bir fonksiyonun argümanını bağlı değişkeninin yerine koyar. Bu kısım, bu işlemi, yani yerine koymayı bütün terimler için tanımlar. Güçlük, F2'de formüller için karşılaştığımız güçlükle aynıdır: argümanın bir serbest değişkeni bir $\lambda$'nın altına düşebilir ve onun tarafından bağlanabilir. Burada çare, önce $\lambda$'yı yeniden adlandırmaktır.

## Yakalama

Birinci argümanını ikinci argümanına uygulayan $\lambda x.\lambda y.x y$ fonksiyonunu alın ve onu $y$ değişkenine uygulayın. Sonuç, $y$'yi argümanına uygulayan fonksiyon olmalıdır. $\lambda y.x y$ gövdesinde $x$ yerine $y$'nin düz bir kopyasını koyarsak $\lambda y.y y$ elde ederiz. Bu, argümanını kendisine uygulayan bir fonksiyondur. Argümanda serbest olan $y$ artık $\lambda y$ tarafından bağlanmıştır: yakalanmıştır. Gövdenin bağlı $y$'si yerel bir addır ve onu önce yeniden adlandırabiliriz: $\lambda y.x y = \lambda y'.x y'$. Kopyayı bu terime yapınca $\lambda y'.y y'$ çıkar ve bu doğru cevaptır. @fig:ulc-capture üç ağacı gösteriyor. F2, aynı sorunla $\exists y\,(x < y)$ formülünde karşılaşmıştı (@fig:fol-capture) ve kuralları $\varphi[t/x]$ ifadesini yalnızca $t$, $\varphi$ içinde $x$ için [[substitutable-term|yerine konabilir]] olduğunda kullanır (@def:fol-substitutable). Bir fonksiyon hesabı bir β adımını reddedemez, bu yüzden bunun yerine yeniden adlandırır.

::: figure fig:ulc-capture {fig=f7-ulc-capture width=0.9}
$(\lambda x.\lambda y.x y)\,y \to {?}$ adımında yakalama. Sol: $x$ yerine $y$ konacak $\lambda y.x y$ gövdesi. Orta: düz bir kopya $\lambda y.y y$ verir ve yeni $y$, $\lambda y$ tarafından bağlanır. Sağ: önce $\lambda y$'yi $\lambda y'$ olarak yeniden adlandırmak $\lambda y'.y y'$ verir ve bunda $y$ serbest kalır.
:::

## Tanım

::: definition def:ulc-substitution (Yakalamasız yerine koyma)
$x$ bir değişken, $N$ bir terim olsun. Her $M$ terimi için $M[x := N]$ terimi, $M$'nin boyutu üzerinde özyineleme ile tanımlanır:

1. $x[x := N] = N$ ve $x$'ten farklı her $y$ değişkeni için $y[x := N] = y$;
2. $(P Q)[x := N] = P[x := N]\; Q[x := N]$;
3. $y = x$ ya da $x \notin \operatorname{FV}(P)$ ise $(\lambda y.P)[x := N] = \lambda y.P$;
4. $y \neq x$, $x \in \operatorname{FV}(P)$ ve $y \notin \operatorname{FV}(N)$ ise $(\lambda y.P)[x := N] = \lambda y.(P[x := N])$;
5. $y \neq x$, $x \in \operatorname{FV}(P)$ ve $y \in \operatorname{FV}(N)$ ise $(\lambda y.P)[x := N] = \lambda z.(P[y := z][x := N])$. Burada $z$, $y', y'', y''', \dots$ dizisinde $x$'ten farklı olan ve $\operatorname{FV}(P) \cup \operatorname{FV}(N)$ içinde bulunmayan ilk addır.

Bu işleme **yakalamasız yerine koyma** (capture-avoiding substitution) denir.
:::

Tanım Curry ve Feys'i [@curry1958] izler. 3. madde $x$'i bağlayan bir $\lambda$'da durur. Böylece @def:fol-term-substitution tanımının 3. maddesindeki gibi yalnızca $x$'in serbest bulunuşları değiştirilir. 5. madde yeniden adlandırmadır. 5. maddede $P[y := z]$ terimi $P$ ile aynı boyuttadır, çünkü bir değişken bir değişkenin yerine geçer. Bu yüzden özyineleme daha küçük terimler üzerindedir ve biter. Yeni $z$ adı $N$'de serbest değildir, bu yüzden $N$'nin hiçbir serbest değişkeni yakalanmaz. $P$'de de serbest değildir, bu yüzden $P$'nin hiçbir serbest değişkeni de yakalanmaz. $z$ için başka bir seçim α-denk bir sonuç verir. @sec:ulc-terms kısmındaki anlaşmayla $M$'nin bağlı değişkenleri $\operatorname{FV}(N) \cup \{ x \}$ dışından seçilebilir. Böylece yalnızca 1'den 4'e kadar olan maddeler gerekir.

Paketin `SubstNamed` fonksiyonu bu tanımın madde madde karşılığıdır ve 5. maddedeki her yeniden adlandırmayı kaydeder.

```go file=examples/F7/ulc/subst.go region=named
// SubstNamed is the substitution M[x := N] on named terms, after Curry. When
// M is λy.P and the λy would capture a free y of N, it first renames y to z,
// the first name of y with one, two, three, ... primes that is not x and is
// free in neither P nor N. The renamings are written to the log, when the log
// is not nil.
func SubstNamed(m *Named, x string, n *Named, log *[]string) *Named {
    switch m.Kind {
    case Var:
        if m.Name == x {
            return n
        }
        return m
    case App:
        return NApp(SubstNamed(m.Fun, x, n, log), SubstNamed(m.Arg, x, n, log))
    }
    y := m.Name
    if y == x || !contains(FreeNames(m), x) {
        return m // x is not free in m, so nothing changes
    }
    if !contains(FreeNames(n), y) {
        return NLam(y, SubstNamed(m.Body, x, n, log))
    }
    z := y + "'"
    for contains(FreeNames(m.Body), z) || contains(FreeNames(n), z) || z == x {
        z += "'"
    }
    if log != nil {
        *log = append(*log, fmt.Sprintf("rename λ%s to λ%s", y, z))
    }
    body := SubstNamed(m.Body, y, NVar(z), log)
    return NLam(z, SubstNamed(body, x, n, log))
}

```

`ExampleSubstNamed` beş yerine koymayı, her birinin yeniden adlandırma listesiyle birlikte yazdırır. 5. madde kullanılmadığında liste boştur. @fig:ulc-capture içindeki adımda bir kez yeniden adlandırır. İkisi de yakalayan iki bağlayıcılı bir terimde ise iki kez yeniden adlandırır:

```text
(λy.xy)[x := y] = λy'.yy' [rename λy to λy']
(λy.λy'.xyy')[x := yy'] = λy''.λy'''.yy'y''y''' [rename λy to λy'' rename λy' to λy''']
(λy.yx)[x := z] = λy.yz []
(λx.yx)[x := z] = λx.yx []
(λz.xz)[x := y] = λz.yz []
```

İkinci satırda ilk yeni ad $y'$, $N = y y'$ içinde serbesttir, bu yüzden 5. madde $\lambda y$ için $y''$ adını alır. İçteki $\lambda y'$ için adaylar $y''$, $y'''$ ve böyle sürer. $y''$ artık gövdede serbesttir, bu yüzden 5. madde $y'''$ adını alır. Son üç satır yeniden adlandırma gerektirmez. Üçüncü ve beşinci satırlarda bağlı değişken $N$'de serbest değildir. Dördüncü satırda $x$ bağlıdır, bu yüzden 3. madde terimi olduğu gibi bırakır.

## Yerine koyma lemması

Arka arkaya yapılan iki yerine koyma, ikincisi birincinin içine itilirse yer değiştirebilir. Lemma yalnızca sözdizimi hakkındadır. F2'deki yerine koyma lemması ise formüllerin değerleri hakkındadır. Aşağıdaki konfluentlik ispatları ona dayanır.

::: theorem thm:ulc-substitution-lemma (Yerine koyma lemması)
$x \neq y$ değişkenler olsun ve $x \notin \operatorname{FV}(L)$ olsun. O zaman bütün $M$ ve $N$ terimleri için
$$ M[x := N][y := L] = M[y := L][x := N[y := L]]. $$ {#eq:ulc-substitution-lemma}
:::

::: proof
Önce iki olgu gelir, her biri $M$'nin boyutu üzerinde tümevarımla ispatlanır. $x \notin \operatorname{FV}(M)$ ise $M[x := N] = M$ olur. $M =_\alpha M'$ ise $M[x := N] =_\alpha M'[x := N]$ olur. Böylece yerine koyma, α farkıyla olan terimler üzerinde iyi tanımlıdır (@exr:ulc-substitution-alpha).

İkinci olguya göre, $M$ yerine α-denk bir terim alındığında iki taraf da yalnızca α farkıyla değişir. Bu yüzden @sec:ulc-terms kısmındaki anlaşmayla $M$'nin bağlı değişkenlerini $x$ ve $y$'den farklı ve $N$ ya da $L$ içinde serbest olmayan değişkenler olarak alabiliriz. Böyle bir bağlı $z$ değişkeni için, $x$ ya da $y$'ye eşit bir $u$ için ve $z$'nin serbest olmadığı her $Q$ terimi için şu eşitlik geçerlidir:
$$ (\lambda z.P)[u := Q] = \lambda z.(P[u := Q]), $$ {#eq:ulc-under-lambda}
$u \in \operatorname{FV}(P)$ ise bu, @def:ulc-substitution tanımının 4. maddesinden gelir. $u \notin \operatorname{FV}(P)$ ise 3. maddeden ve birinci olgudan gelir. Yani $M$'nin bir $\lambda$'sında 5. maddeye gerek yoktur.

Şimdi $M$'nin boyutu üzerinde tümevarım yapalım.

$M = x$ ise iki taraf da $N[y := L]$ olur. $M = y$ ise sol taraf $y[y := L] = L$ olur, çünkü $y \neq x$. Sağ taraf $L[x := N[y := L]] = L$ olur, birinci olgu gereğince, çünkü $x \notin \operatorname{FV}(L)$. $M$ başka bir $z$ değişkeniyse iki taraf da $z$ olur. $M = P Q$ ise iki taraf da 2. maddeyle ayrışır ve $P$ ile $Q$ için tümevarım hipotezi sonucu verir. $M = \lambda z.P$ ise $z$, $N$, $L$ ve $N[y := L]$ içinde serbest değildir. Bu yüzden @eq:ulc-under-lambda, her iki tarafta da iki yerine koymayı $\lambda$'nın içine alır:
$$ (\lambda z.P)[x := N][y := L] = \lambda z.P[x := N][y := L] = \lambda z.P[y := L][x := N[y := L]], $$
bu eşitlik $P$ için tümevarım hipotezinden ve @def:ulc-alpha tanımının 3. maddesinden gelir. Sağ taraf ise $(\lambda z.P)[y := L][x := N[y := L]]$ olur.
:::

$x \notin \operatorname{FV}(L)$ koşulu atılamaz (@exr:ulc-substitution-lemma-fails). Paketin `TestSubstitutionLemma` testi, serbest değişkenleri $x$, $y$ ve $z$ arasında olan, boyutu $5$'e kadar bütün $M$ terimleri için, $N$'nin üç seçimi ve $L$'nin iki seçimi ile @eq:ulc-substitution-lemma eşitliğini kontrol eder.

::: check chk:ulc-substitution
1. $(\lambda z.x z)[x := z w]$ ifadesini hesaplayın.
2. $(x(\lambda x.x))[x := y]$ ifadesini hesaplayın.
3. $(\lambda y.y)[x := y]$ ifadesine @def:ulc-substitution tanımının hangi maddesi uygulanır ve sonuç nedir?
:::
