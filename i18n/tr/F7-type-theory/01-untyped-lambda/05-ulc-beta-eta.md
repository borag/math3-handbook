---
title: β ve η
source: content/F7-type-theory/01-untyped-lambda/05-ulc-beta-eta.md
source_hash: "d05c78f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım hesaplamanın adımlarını tanımlar. β adımı bir fonksiyonu argümanına uygular. η adımı hiçbir şey eklemeyen bir $\lambda$'yı kaldırır. Hiçbir adımın uygulanamadığı terim normal biçimdedir. Kısım, normal biçimi olmayan terimlerle biter.

## İndirgeme

$(\lambda x.M) N$ biçimindeki bir terime β-redeksi denir ve bu redeksin indirgenmiş hâli $M[x := N]$'dir. Bir adım, bir terimin herhangi bir yerindeki bir redeksi indirger.

::: definition def:ulc-beta-eta (β-indirgeme ve η-indirgeme)
1. $\to_\beta$ bağıntısı, her $x$, $M$ ve $N$ için $(\lambda x.M) N \to_\beta M[x := N]$ olan ve şu üç kuralla kapalı olan, terimler üzerindeki en küçük bağıntıdır: $M \to_\beta M'$ ise $M N \to_\beta M' N$, $N M \to_\beta N M'$ ve $\lambda x.M \to_\beta \lambda x.M'$. $M \to_\beta M'$ adımına β-adımı denir.
2. $M \twoheadrightarrow_\beta N$, $n \ge 0$ olmak üzere $M = M_0 \to_\beta M_1 \to_\beta \dots \to_\beta M_n = N$ dizisi varsa yazılır. Bu, sıfır ya da daha fazla adımda β-indirgemedir. $=_\beta$ bağıntısı, $\to_\beta$'yı içeren en küçük [[equivalence-relation|denklik bağıntısı]]dır.
3. **η-indirgeme**, $x \notin \operatorname{FV}(M)$ olduğunda $\lambda x.M x \to_\eta M$ adımlarından aynı biçimde tanımlanan $\to_\eta$ bağıntısıdır. İki türden birinin adımı için $\to_{\beta\eta}$, sıfır ya da daha fazla adım için $\twoheadrightarrow_\eta$ ve $\twoheadrightarrow_{\beta\eta}$ yazarız.
4. **βη-çevrim** (βη-conversion), $\to_{\beta\eta}$'yı içeren en küçük denklik bağıntısı $=_{\beta\eta}$'dir.

β-redeksi olmayan bir terim β-normal biçimdedir, kısaca normal biçimdedir. Bu, F4'teki [[normal-form|normal biçim]]in β kuralı için olan hâlidir. $M \twoheadrightarrow_\beta N$ olacak biçimde normal biçimde olan bir $N$ terimi, $M$'nin bir normal biçimidir.
:::

::: lean def:ulc-beta-eta
:::

$M \to_\beta N$ ise $N$, $M$'nin bir adımlık indirgenmiş terimidir. $M \twoheadrightarrow_\beta N$ ise $N$, $M$'nin bir indirgenmiş terimidir.

η kuralı, bir fonksiyonun değerleriyle belirlendiğini söyler: $\lambda x.M x$ her $N$'yi, $M$'nin yaptığı gibi $M N$'ye gönderir. $x \notin \operatorname{FV}(M)$ koşulu önemlidir: $\lambda x.x x$ bir η-redeksi değildir, çünkü o zaman $M$, $x$ olurdu ve $\lambda x$'i kaldırmak bağlı $x$'i serbest bırakırdı. İndislerde η-redeksi, $0$ indisi $M$'de serbest olmayan $\lambda.M\,0$'dır ve bu redeksin indirgenmiş hâli $\mathrm{shift}^{-1}_0(M)$'dir. Lean'in [[definitional-equality|tanımsal eşitlik]]i (@def:typ-definitional-equality) bir `fun`'ı argümanına uygular, bu da β'dır. Lean'in çekirdeği terimleri η farkıyla da kontrol eder. Bu yüzden `rfl` aşağıdaki iki denklemin ikisini de ispatlar.

```lean
example (f : Nat → Nat) : (fun x => f x) = f := rfl
example : (fun (x : Nat) => (fun (y : Nat) => y) x) = (fun (y : Nat) => y) := rfl
```

Lean iki satırı da hiçbir mesaj vermeden kabul eder.

Paket, bir alt terimin yerini kökten başlayan yoluyla adlandırır: bir uygulamanın fonksiyonu için `f`, argümanı için `a` ve bir $\lambda$'nın gövdesi için `b`. `Redexes`, redekslerin yollarını ilk sembollerinin yerine göre soldan sağa listeler. `Contract`, bir yoldaki redeksi indirger.

```go file=examples/F7/ulc/reduce.go region=contract
// Contract contracts the redex at the path p of m, and gives the new term.
func Contract(m *Term, p Path) *Term {
    if p == "" {
        if IsBetaRedex(m) {
            return Beta(m.Fun.Body, m.Arg)
        }
        if IsEtaRedex(m) {
            return Shift(-1, 0, m.Body.Fun)
        }
        panic("no redex at the path")
    }
    switch p[0] {
    case 'f':
        return A(Contract(m.Fun, p[1:]), m.Arg)
    case 'a':
        return A(m.Fun, Contract(m.Arg, p[1:]))
    }
    return &Term{Kind: Lam, Name: m.Name, Body: Contract(m.Body, p[1:])}
}

```

$M = (\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ teriminin üç β-redeksi vardır: kökte $M$'nin kendisi, `fba` yolunda $(\lambda y.y)x$ ve `a` yolunda $(\lambda z.z)w$. `ExampleContract` bunları sırayla indirger: önce `fba` yolundakini, sonra `a` yolundakini, sonra kökteki redeksi (boş yol). Her yeni terimi yolu ile birlikte yazdırır:

```text
fba (λx.xx)((λz.z)w)
a (λx.xx)w
 ww
```

Bir terimin indirgeme çizgesi, terimin ulaştığı terimlerin kümesidir ve aralarındaki adımlar da çizgeye dahildir. $M$'nin çizgesinde $10$ terim vardır. @fig:ulc-opening, $(\lambda x.x x)((\lambda y.y)z)$ teriminin $6$ terimli çizgesidir. η ile `Reducts` daha fazla adım bulur. `ExampleReducts_eta`, her terimin tek bir β-adımı ya da η-adımıyla ulaştığı terimleri yazdırır:

```text
λx.(λy.fy)x -> λy.fy
λx.(λy.y)x -> λy.y
λx.λy.fxy -> λx.fx
λx.xx ->
```

İlk terimin üç adımı vardır: kökte η, içeride β ve içteki $\lambda y.f y$ üzerinde η. Üçü de α-denklik farkıyla aynı terimi verir ve paket bu terimi bir kez yazdırır. Aynısı ikinci terim için de geçerlidir, orada iki adım da $\lambda y.y$ verir. Üçüncü terimin dıştaki $\lambda$'nın içinde bir η-adımı vardır. Son terimin hiç adımı yoktur, çünkü $\lambda x.x x$ bir η-redeksi değildir.

## Normal biçimler ve normalleşme

::: definition def:ulc-normalizing (Normalleşen terimler)
Normal biçimi olan bir $M$ terimi **zayıf normalleşen** (weakly normalizing) bir terimdir. $M = M_0 \to_\beta M_1 \to_\beta M_2 \to_\beta \cdots$ biçiminde sonsuz bir dizi yoksa $M$ **güçlü normalleşen** (strongly normalizing) bir terimdir. WN ve SN, sırasıyla zayıf ve güçlü normalleşen terimlerin kümeleridir. $M \in \mathrm{SN}$ için $\nu(M)$, $M$'nin en uzun indirgemesinin uzunluğudur.
:::

::: lean def:ulc-normalizing
:::

Güçlü normalleşen bir terim zayıf normalleşendir: sonsuza kadar sürmeyen bir indirgeme, bir normal biçimde durur. $M \in \mathrm{SN}$ için $\nu(M)$ sayısı vardır, çünkü bir terimin sonlu sayıda redeksi vardır. Bu yüzden $M$'nin indirgemeleri sonsuz yolu olmayan, sonlu dallanan bir ağaç oluşturur ve böyle bir ağaç sonludur (@exr:ulc-nu). Güçlü normalleşen bir terimin yine de büyük bir çizgesi ve uzun indirgemeleri olabilir. Bu bölümün sonundaki Bağlantı kısmının hatırlattığı, sayıları terimlerle kodlama yönteminde $2^2$'yi hesaplayan $(\lambda f.\lambda x.f(f x))(\lambda f.\lambda x.f(f x))$ teriminin indirgeme çizgesinde $12$ terim vardır ve $\nu = 6$'dır. Paketin `Longest` fonksiyonu $\nu$'yü çizgede arama yaparak hesaplar. Tabloda $S = \lambda x.\lambda y.\lambda z.x z(y z)$ ve $K = \lambda x.\lambda y.x$ vardır. Bunlar, Curry'nin temel fonksiyonlar olarak aldığı kapalı terimler olan kombinatörlerinden ikisidir [@curry1958].

```text
(λx.xx)((λy.y)z)               6 terms   ν = 3
(λx.x((λy.y)x))((λz.z)w)      10 terms   ν = 4
S K K                          9 terms   ν = 5
(λx.xx)(λy.(λz.z)y)            8 terms   ν = 4
```

Normal biçimi olmayan terimler de vardır. $\omega = \lambda x.x x$ terimi argümanını kendisine uygular, $\Omega = \omega\,\omega$ ise $\omega$'yı kendisine uygular.

::: proposition prop:ulc-omega (Normal biçimi olmayan terimler)
1. $\Omega = (\lambda x.x x)(\lambda x.x x)$ teriminin tek bir β-adımı vardır, $\Omega \to_\beta \Omega$. Bu yüzden zayıf normalleşen değildir.
2. $(\lambda x.y)\,\Omega$ zayıf normalleşendir ama güçlü normalleşen değildir.
3. $(\lambda x.x x x)(\lambda x.x x x)$ teriminin tek bir indirgemesi vardır. Bu indirgeme durmaz ve terimlerinin boyutları $13, 20, 27, \dots$ olur, bu yüzden hiçbir terim tekrarlanmaz.
:::

::: proof
1. $\Omega$'nın tek redeksi $\Omega$'nın kendisidir, çünkü $\lambda x.x x$ biçimindeki iki $\lambda$-terimi normal biçimdedir. Bu redeksin indirgenmiş hâli $(x x)[x := \lambda x.x x] = \Omega$'dır. Yani $\Omega$'nın her indirgemesi $\Omega \to_\beta \Omega \to_\beta \cdots$ biçimindedir ve hiçbir zaman bir normal biçime ulaşmaz.
2. Kökü indirgemek $y[x := \Omega] = y$ verir, bu bir normal biçimdir. İçerideki $\Omega$'yı indirgemek terimi aynen geri verir, bu yüzden $(\lambda x.y)\,\Omega \to_\beta (\lambda x.y)\,\Omega \to_\beta \cdots$ sonsuz bir indirgemedir.
3. $D = \lambda x.x x x$ olsun, boyutu $6$'dır. $T_k = D D D \cdots D$ olsun; burada $D$'nin $k + 2$ kopyası vardır, parantezler soldan gruplanır, öyle ki $T_0 = D D$ ve $T_{k+1} = T_k D$ olur. $D$ normal biçimdedir, bu yüzden $T_k$'nin tek redeksi ilk $D D$'dir. Onu indirgemek $D D$ yerine $(x x x)[x := D] = D D D$ verir, yani $T_k \to_\beta T_{k+1}$ olur ve bu $T_k$'nin tek adımıdır. Demek ki $T_0$'ın tek indirgemesi $T_0 \to_\beta T_1 \to_\beta T_2 \to_\beta \cdots$'dir. $T_k$'nin boyutu $13 + 7k$'dır ve hiçbir $T_k$ normal biçimde değildir.
:::

::: lean prop:ulc-omega
:::

@fig:ulc-omega, $\Omega$ ile $(\lambda x.y)\,\Omega$'nın çizgelerini ve $I = \lambda x.x$ olmak üzere $K I \Omega$'nın çizgesini çizer: bu terim $\lambda x.x$'e iki adımda ulaşır ve ilk iki teriminin her birinin kendisine giden bir adımı vardır.

::: figure fig:ulc-omega {fig=f7-ulc-omega width=1.0}
Döngülü üç indirgeme çizgesi. Solda $\Omega$ yalnızca kendisine indirgenir, bu yüzden normal biçimi yoktur. Ortada $(\lambda x.y)\,\Omega$ bir adımda $y$ normal biçimine ulaşır ama döngüsü etrafında sonsuz bir indirgemesi de vardır. Sağda $(\lambda x.\lambda y.x)(\lambda x.x)\,\Omega$, $\lambda x.x$'e iki adımda ulaşır ve ilk iki teriminin döngüleri vardır. Normal biçimlerin kutularının kendi rengi vardır, döngülerin ise başka bir rengi vardır.
:::

$\Omega$'yı indirgeyen bir program aynı terimi yeniden görür ve durabilir. $(\lambda x.x x x)(\lambda x.x x x)$'in indirgemesi hiçbir terimi tekrarlamaz, bu yüzden bu test orada işe yaramaz. Hiçbir test bütün terimler için çalışmaz: Church, bir terimin normal biçimi olup olmadığına karar veren bir algoritmanın bulunmadığını ispatladı [@church1936a] ve F5 bu soruyu hesaplanabilirliğin bir parçası olarak ele alır.

::: check chk:ulc-beta-eta
1. $(\lambda x.\lambda y.y x)\,a\,(\lambda z.z)$ terimini normal biçime indirgeyin.
2. $\lambda x.(\lambda y.y)x$ bir η-redeksi midir? $\lambda x.f x x$ bir η-redeksi midir?
3. $K I \Omega$ zayıf normalleşen midir? Güçlü normalleşen midir?
:::
