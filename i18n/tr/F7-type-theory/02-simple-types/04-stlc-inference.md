---
title: Tip çıkarımı
source: content/F7-type-theory/02-simple-types/04-stlc-inference.md
source_hash: "6a05e682"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda Curry biçimindeki saf bir λ-terimi için hangi tiplere sahip olduğunu soruyoruz. Soruyu tipler arasındaki denklemlerden oluşan bir kümeye çeviririz, bu denklemleri Robinson birleştirmesiyle çözeriz ve tiplenebilir bir terimin, bütün tiplerinin örneği olduğu bir tipi bulunduğunu ispatlarız. Algoritma her denklemi ve çözümün her adımını yazdırır.

## Yerine koymalar ve örnekler

Tiplerin yerine koyması, sonlu sayıda tip değişkeninden tiplere giden bir $s$ dönüşümüdür. Bu dönüşüm bir $A$ tipi üzerinde, $A$'nın, $s$'nin tanım kümesindeki her $\alpha$ değişkeni yerine $s(\alpha)$ koyarak etki eder. Temel tipleri ve diğer değişkenleri olduğu gibi bırakır. Sonuç $s(A)$'dır. Bir $s$ yerine koyması için $A = s(B)$ ise $A$ tipi $B$ tipinin bir örneğidir. Böylece $o \to (o \to o) \to o$ tipi, $s(\alpha) = o$ ve $s(\beta) = o \to o$ ile $\alpha \to \beta \to \alpha$ tipinin bir örneğidir. $\alpha \to \alpha$ tipi de $\alpha \to \beta$ tipinin bir örneğidir ama ters yönde bu doğru değildir. İki tipten her biri ötekinin örneğiyse, bu tipler yalnızca değişkenlerinin adlarında farklıdır.

Yerine koyma türetimleri korur: $\Gamma \vdash M : A$ ise $s(\Gamma) \vdash M : s(A)$ olur. Burada $s(\Gamma)$, $\Gamma$ içindeki her tipe $s$'yi uygular. $s$'yi türetimdeki her tipe uygulamak yeni türetimi verir, çünkü her kural yine bir kural olarak kalır. Demek ki kapalı bir terimin tipleri örnek almaya göre kapalıdır. “$M$'nin hangi tipleri vardır?” sorusunun en iyi cevabı tek bir tiptir: öteki bütün tipler onun örnekleridir.

::: definition def:stlc-unifier (Birleştirici ve esas tip)
1. Bir tip denklemi, $A = B$ olarak yazılan bir tip çiftidir. Sonlu bir $E$ tip denklemi kümesinin **birleştirici**si (unifier), $E$ içindeki her $A = B$ denklemi için $s(A) = s(B)$ olan bir $s$ yerine koymasıdır.
2. $E$'nin bir $\sigma$ birleştiricisi, $E$'nin her $s$ birleştiricisi ondan geçerek çarpanlanıyorsa en genel birleştiricidir: her $A$ tipi için $s(A) = s(\sigma(A))$.
3. Kapalı bir saf $M$ teriminin **esas tip**i (principal type), şu koşulu sağlayan bir $A$ tipidir: $\vdash M : A$ olur ve $\vdash M : B$ olan her $B$ tipi $A$'nın bir örneğidir.
:::

::: lean def:stlc-unifier
:::

$\lambda x.x$ birim fonksiyonunun esas tipi $\alpha \to \alpha$'dır: tiplerinin her biri bir $B$ için $B \to B$ biçimindedir ve bu, $\alpha := B$ örneğidir. Bir terimin herhangi iki esas tipi birbirinin örneğidir, dolayısıyla yalnızca değişkenlerinin adlarında farklıdır ve biz esas tipten söz ederiz.

2\. maddedeki koşul $s = s \circ \sigma$ demektir, yani $s$ önce $\sigma$'nın yaptığını yapar, sonra daha fazlasını. Böylece her $A$ için $s(A)$, $\sigma(A)$'nın bir örneğidir: en genel birleştirici en az seçim yapandır.

## Tip denklemleri

Kapalı bir $M$ terimini tiplemek için, $M$'nin her bağlı değişkenine yeni bir tip değişkeni verin, her $\lambda$ için bir tane. $M$ içindeki her uygulamaya da değeri için yeni bir tip değişkeni verin. O zaman @def:stlc-typing kuralları her alt terimin tipinin ne olması gerektiğini söyler. Bir $P$ alt teriminin $\tau(P)$ tipi şöyledir: $P$ bir $x$ değişkeniyse $x$'in tip değişkenidir. $P = \lambda x.Q$ ise ve $t_x$, $x$'in tip değişkeniyse $t_x \to \tau(Q)$'dur. $P$ bir $Q R$ uygulamasıysa yeni $t_P$ değişkenidir. Her $Q R$ uygulaması şu denklemi verir:
$$ \tau(Q) = \tau(R) \to t_{Q R}, $$
Bu denklem, $Q$'nun $R$'nin tipini $Q R$'nin tipine götüren bir fonksiyon olduğunu söyler. Bu denklemlerin $E(M)$ kümesinde $M$ içindeki her uygulama için bir denklem vardır.

Paketin `Equations` fonksiyonu $\tau(M)$ ve $E(M)$'yi terim üzerinde tek bir gezintiyle hesaplar.

$S = \lambda x.\lambda y.\lambda z.x z(y z)$ için $x$, $y$ ve $z$'nin değişkenleri $t_1$, $t_2$ ve $t_3$'tür. $x z$, $y z$ ve $x z(y z)$ uygulamaları $t_4$, $t_5$ ve $t_6$'yı alır. Üç denklem şunlardır:
$$ t_1 = t_3 \to t_4, \qquad t_2 = t_3 \to t_5, \qquad t_4 = t_5 \to t_6, $$
ve $\tau(S) = t_1 \to t_2 \to t_3 \to t_6$.

::: proposition prop:stlc-equations (Tipler denklemlerin çözümleridir) {lean="none: the type equations are defined on named terms with distinct bound variables, and the proof of both parts is long"}
$M$, bütün bağlı değişkenleri farklı olan kapalı bir saf terim olsun ve $\tau(M)$ ile $E(M)$ yukarıdaki gibi olsun.

1. $s$, $E(M)$'nin bir birleştiricisiyse $\vdash M : s(\tau(M))$ olur.
2. $\vdash M : B$ ise $s(\tau(M)) = B$ olan, $E(M)$'nin bir $s$ birleştiricisi vardır.
:::

::: proof
$M$'nin bir $P$ alt terimi için $\Gamma_P$, $P$'nin üstündeki bir $\lambda$ ile bağlanan her değişkene kendi tip değişkenini veren bağlam olsun. 1. madde, her $P$ alt terimi için $s(\Gamma_P) \vdash P : s(\tau(P))$ ifadesinden çıkar. Bu ifade $P$ üzerinde tümevarımla ispatlanır. Bir değişken için bu, var kuralıdır. $P = \lambda x.Q$ için bu, bağlamı $\Gamma_P, x : t_x$ olan, $Q$ için ifadeden ${\to}\mathrm{I}$ ile çıkar. $P = Q R$ için $Q$ ve $R$ için ifadeler $s(\tau(Q))$ ve $s(\tau(R))$ tiplerini verir ve $s$ bir birleştirici olduğundan $s(\tau(Q)) = s(\tau(R)) \to s(t_P)$ olur. Böylece ${\to}\mathrm{E}$ uygulanır. $P = M$ için bağlam boştur.

2\. madde için $\vdash M : B$ türetimini alın. $M$'nin her $P$ alt terimi, türetimin tek bir yargısının terimidir, çünkü kurallar terimin ağacını izler. $M$'deki her $\lambda x$, $x$'e bir tip veren tek bir ${\to}\mathrm{I}$ kuralıyla ayrıştırılır. $s(t_x)$, $x$'in bu tipi olsun, $s(t_P)$ de $P$ uygulamasının yargısının tipi olsun. $P$ üzerinde tümevarımla $P$'nin yargısındaki tip $s(\tau(P))$'dir. Kökte bu, $s(\tau(M)) = B$ verir. Bir $Q R$ uygulaması için ${\to}\mathrm{E}$ kuralı $Q$'ya $s(\tau(R)) \to s(t_{Q R})$ tipini verir. Bu aynı zamanda $s(\tau(Q))$'dur, dolayısıyla $s$, $Q R$ denklemini sağlar.
:::

Demek ki $M$'nin tipleri, $E(M)$'nin birleştiricilerinin $s(\tau(M))$ değerleridir ve onları bulmak ağaçlar arasındaki denklemleri çözmektir.

## Birleştirme

::: algorithm alg:stlc-infer (Birleştirmeyle tip çıkarımı)
Girdi: kapalı bir saf $M$ terimi. Çıktı: $M$'nin esas tipi ya da $M$'nin tipinin olmadığı cevabı.

1. $M$'nin bağlı değişkenlerini hepsi farklı olacak biçimde yeniden adlandırın. $\tau(M)$'yi ve $E = E(M)$ listesini hesaplayın, $\sigma$ boş yerine koyma olsun.
2. $E$ boşsa durun: çıktı $\sigma(\tau(M))$'dir ve değişkenleri ilk göründükleri sırayla $\alpha, \beta, \gamma, \dots$ olarak yeniden adlandırılır.
3. İlk $A = B$ denklemini $E$'den çıkarın.
4. $A$ ve $B$ aynı tipse denklemi atın.
5. Değilse, bir taraf bir $\alpha$ değişkeniyse ve öbür taraf bir $C$ tipiyse: $\alpha$, $C$ içinde geçiyorsa başarısız olun. Geçmiyorsa $E$'nin her denkleminde ve her $\sigma(\beta)$ tipinde $\alpha$ yerine $C$ koyun ve $\sigma$'ya $\alpha \mapsto C$ ekleyin.
6. Değilse, $A = A_1 \to A_2$ ve $B = B_1 \to B_2$ ise $A_1 = B_1$ ve $A_2 = B_2$ denklemlerini $E$'nin başına koyun.
7. Değilse başarısız olun: denklem bir temel tipi başka bir temel tipe ya da bir oka eşitliyor.
8. 2\. adıma gidin.
:::

::: lean alg:stlc-infer
:::

5\. adım bir değişkeni çözen adımdır ve içindeki test, bulunma kontrolüdür (occurs check). $\lambda x.x x$ teriminin $t_1 = t_1 \to t_2$ denklemi burada başarısız olur: hiçbir ağaç, kendisini öz parça olarak içeren bir ağaca eşit olamaz. 4'ten 7'ye kadar olan adımlar, her adımda günlüğüne bir satır yazan `Unify` fonksiyonudur: 4. adım için “drop”, 5. adım için “put”, 6. adım için “split” ve başarısızlıkta “fail”.

```go file=examples/F7/stlc/infer.go region=stlc-unify
// Unify solves the equations by Robinson's method and logs each step. It
// takes the first equation: if both sides are equal it drops it; if one side
// is a variable that does not occur in the other side, it puts the other
// side for the variable everywhere; if both sides are arrows it replaces the
// equation by the equations of the two halves; otherwise there is no
// solution.
func Unify(eqs []Equation, log *[]string) (Subst, error) {
    s := Subst{}
    todo := append([]Equation(nil), eqs...)
    for len(todo) > 0 {
        e := todo[0]
        todo = todo[1:]
        l, r := e.L, e.R
        switch {
        case TEqual(l, r):
            *log = append(*log, "drop "+e.String())
        case l.Kind == TVar || r.Kind == TVar:
            if l.Kind != TVar {
                l, r = r, l
            }
            if occurs(l.Name, r) {
                *log = append(*log, fmt.Sprintf("fail %s: %s occurs in %s", e, l, r))
                return nil, fmt.Errorf("no solution: %s occurs in %s", l, r)
            }
            *log = append(*log, fmt.Sprintf("put %s for %s", r, l))
            one := Subst{l.Name: r}
            for x, b := range s {
                s[x] = one.Apply(b)
            }
            s[l.Name] = r
            for k := range todo {
                todo[k] = Equation{one.Apply(todo[k].L), one.Apply(todo[k].R)}
            }
        case l.Kind == r.Kind && l.Kind != Base:
            *log = append(*log, "split "+e.String())
            todo = append([]Equation{{l.L, r.L}, {l.R, r.R}}, todo...)
        default:
            *log = append(*log, "fail "+e.String())
            return nil, fmt.Errorf("no solution: %s", e)
        }
    }
    return s, nil
}

```

::: proposition prop:stlc-unification (Robinson birleştirmesi) {lean="none: the proof of termination and of the most general unifier needs a long measure argument on the equations"}
@alg:stlc-infer algoritmasının 3'ten 8'e kadar olan adımları, tip denklemlerinin her sonlu $E$ listesinde durur. Başarısız olurlarsa $E$'nin birleştiricisi yoktur. $E$ boşken dururlarsa $\sigma$ yerine koyması, başladıkları listenin en genel bir birleştiricisidir.
:::

::: proof
Durduğunu göstermek için, bir turun başında $E$ içindeki farklı tip değişkenlerinin sayısına $v$ diyelim, seçilen denklem de buna dahildir. O andaki $E$ içindeki sembollerin sayısına da $n$ diyelim, her atom ve her ok bir semboldür. 4. adım $v$'yi artırmaz ve $n$'yi azaltır. 5. adım $v$'yi azaltır. Bu adımdan sonra $\alpha$ artık $E$ içinde geçmez, çünkü geçtiği her yere $C$ konmuştur ve $C$ içinde $\alpha$ yoktur. $C$'nin değişkenleri de önceden $E$ içindeydi. 6. adım $v$'yi değiştirmez ve $n$'yi $2$ azaltır, bu iki, $A$ ve $B$'nin iki okudur. Dolayısıyla durmayan her adımda $(v, n)$ çifti sözlük sırasında küçülür. Bu sırada doğal sayı çiftlerinin kesin azalan bir dizisi sonludur.

Geri kalanı için $E_0$ başlangıç listesi olsun. $\bar{\sigma}$, $\sigma$'nın tanım kümesindeki $\alpha$ için $\alpha = \sigma(\alpha)$ denklemlerinin kümesi olsun. Değişmez şudur: bir $s$ yerine koyması ancak ve ancak $E \cup \bar{\sigma}$'nın birleştiricisi ise $E_0$'ın birleştiricisidir. Ayrıca $\sigma$'nın tanım kümesindeki hiçbir değişken $E$ içinde ya da herhangi bir $\sigma(\beta)$ tipinde geçmez. Bu değişmez, $E = E_0$ ve $\sigma$ boşken başlangıçta geçerlidir. 4. adım, her yerine koymanın sağladığı bir denklemi kaldırır. 6. adım $A_1 \to A_2 = B_1 \to B_2$ denklemini $A_1 = B_1$ ve $A_2 = B_2$ ile değiştirir ve iki ok tipi ancak ve ancak iki yarıları eşitse eşittir. 5. adımda $s(\alpha) = s(C)$ olan bir $s$ yerine koyması, her $D$ tipi ve $D$'de $\alpha$ yerine $C$ konarak elde edilen $D'$ tipi için $s(D) = s(D')$ verir. Böylece $s$ ancak ve ancak $\alpha = C$ denklemini ve yenileri sağlıyorsa eski denklemleri sağlar. 5. adımdan sonra $\alpha$, $E$ içinde ve $\sigma$'nın tiplerinde geçmez. $C$, eski $\sigma$'nın tanım kümesinden hiçbir değişken içermez, çünkü $C$, $E$ içindeydi. Böylece değişmezin ikinci yarısı yeniden geçerlidir.

5\. adım başarısız olursa $\alpha$, $C$ içinde geçer ve $C \ne \alpha$'dır. Dolayısıyla her $s$ için $s(C)$ ağacı $s(\alpha)$'yı öz parça olarak içerir ve $s(\alpha) \ne s(C)$ olur. 7. adım başarısız olursa denklem iki farklı temel tip için $o = o'$ ya da $o = B_1 \to B_2$ ya da $B_1 \to B_2 = o$ biçimindedir ve hiçbir yerine koyma bir temel tipi değiştirmez. Her iki durumda da $E$'nin bir denkleminin birleştiricisi yoktur ve değişmez gereğince $E_0$'ın da yoktur.

Adımlar $E$ boşken dururlarsa, değişmez $E_0$'ın birleştiricilerinin $\bar{\sigma}$'nın birleştiricileri olduğunu söyler. $\sigma$ bunlardan biridir: $\sigma(\alpha)$, $\sigma$'nın tanım kümesinden hiçbir değişken içermediği için $\sigma(\sigma(\alpha)) = \sigma(\alpha)$ olur. Her $s$ birleştiricisi, $\sigma$'nın tanım kümesindeki $\alpha$ için $s(\alpha) = s(\sigma(\alpha))$ sağlar ve başka her değişken için $\sigma(\alpha) = \alpha$'dır. Böylece her $A$ tipi için $s(\sigma(A)) = s(A)$ olur ve $\sigma$ en geneldir.
:::

::: theorem thm:stlc-principal (Esas tipler) {lean="none: the proof needs the correctness of unification and of the type equations, which are not yet in Lean"}
Kapalı bir saf $M$ terimi ancak ve ancak @alg:stlc-infer algoritması onda başarılı olursa tiplenebilirdir ve bu durumda çıktı $M$'nin bir esas tipidir.
:::

::: proof
Algoritma başarısız olursa @prop:stlc-unification gereğince $E(M)$'nin birleştiricisi yoktur ve @prop:stlc-equations önermesinin 2. maddesi gereğince $M$'nin tipi yoktur. Başarılı olursa $E(M)$'nin en genel bir $\sigma$ birleştiricisiyle biter. @prop:stlc-equations önermesinin 1. maddesi gereğince $\vdash M : \sigma(\tau(M))$ olur ve 2. adımdaki değişken yeniden adlandırması bunu korur, çünkü bir yeniden adlandırma bir yerine koymadır. $\vdash M : B$ ise 2. madde, $s(\tau(M)) = B$ olan bir $s$ birleştiricisi verir. $\sigma$ en genel olduğundan $B = s(\tau(M)) = s(\sigma(\tau(M)))$ olur ve bu, $\sigma(\tau(M))$'nın bir örneğidir.
:::

## Çalıştırmalar

Paketin raporu denklemleri, birleştirme günlüğünü ve tipi yazdırır. @fig:stlc-unification, $S$ üzerindeki çalıştırmayı gösteriyor.

::: figure fig:stlc-unification {fig=f7-stlc-unification width=1.0}
$S = \lambda x.\lambda y.\lambda z.x z(y z)$ için tip çıkarımı. Solda, her bağlı değişkenin ve her uygulamanın tip değişkeniyle $S$'nin ağacı. Ortada, her uygulama için bir tane olmak üzere üç denklem. Sağda, birleştirmenin, her biri bir değişken yerine bir tip koyan üç adımı ve değişkenler yeniden adlandırıldıktan sonra ortaya çıkan esas tip.
:::

`ExampleReport` çıkarımı yedi terim üzerinde çalıştırır. Çıktısı şöyle başlar:

```text
λx.x
  type α → α
λx.λy.x
  type α → β → α
λx.λy.λz.xz(yz)
  equation t1 = t3 → t4
  equation t2 = t3 → t5
  equation t4 = t5 → t6
  put t3 → t4 for t1
  put t3 → t5 for t2
  put t5 → t6 for t4
  type (α → β → γ) → (α → β) → α → γ
```

$I$ ve $K$ içinde uygulama yoktur, bu yüzden denklemleri de yoktur ve tipleri $\tau$'nun kendisidir. $S$ için üç adım sırayla $t_1$, $t_2$ ve $t_4$'ü çözer. $\sigma(\tau(S))$ ise $(t_3 \to t_5 \to t_6) \to (t_3 \to t_5) \to t_3 \to t_6$ olur ve yeniden adlandırma bunu $\alpha$, $\beta$, $\gamma$ ile yazdırır. Bu, F2'nin Hilbert sisteminin H2 aksiyomunun, $(\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))$ biçimidir. $K$'nin $\alpha \to \beta \to \alpha$ tipi de Curry'nin 1934'te gördüğü gibi H1 aksiyomunun, $\varphi \to (\psi \to \varphi)$ biçimindedir [@curry1934]. $\lambda f.\lambda x.f(f x)$ teriminde iki denklem $t_1 = t_2 \to t_3$ ve $t_1 = t_3 \to t_4$'tür. $t_1$ çözüldükten sonra ikincisi $t_2 \to t_3 = t_3 \to t_4$ olur ve bölme $t_2 = t_3 = t_4$ olmasını zorunlu kılar: kendi değerine uygulanan bir fonksiyonun argümanının ve değerinin tipi aynı olmalıdır. $\lambda x.x x$ teriminde tek denklem olan $t_1 = t_1 \to t_2$ bulunma kontrolünde başarısız olur. $S K K$ üzerindeki çalıştırmada $5$ denklem ve $15$ adım vardır ve $\alpha \to \alpha$ ile, yani $S K K$'nin hesapladığı fonksiyon olan birim fonksiyonun tipiyle biter (@exr:stlc-skk).

Church biçimindeki bir terimin silmesinin esas tipi, Church biçiminde hangi tiplerin mümkün olduğunu söyler: Church biçiminde $\vdash M : A$ ise $A$, $|M|$'nin esas tipinin bir örneğidir. `TestChurchCurry` testi bunu dört terim üzerinde kontrol eder. Bunun için bir tipi ötekiyle eşleştiren `Instance` fonksiyonunu kullanır.

## Let ve Lean

$(\lambda i.i\,i)(\lambda x.x)$ teriminin tipi yoktur, çünkü $i\,i$'nin tipi yoktur. Oysa indirgenmiş terimi $\lambda x.x$'in bir tipi vardır. Bir program çoğu zaman bir fonksiyona ad vermek ve onu burada $i$'nin kullanıldığı gibi iki tipte kullanmak ister. Milner'ın ML dili, $\operatorname{let} x = N \operatorname{in} M$ biçimini ekler. Bu biçim, $M$ içindeki her $x$ sanki $N$'nin bir kopyasıymış gibi tiplenir. Önce $N$'nin esas tipi hesaplanır, tip değişkenleri genel yapılır ve $M$ içindeki $x$'in her bulunuşu kendi örneğini alır [@milner1978]. O zaman $\operatorname{let} i = \lambda x.x \operatorname{in} i\,i$ terimi $\alpha \to \alpha$ tipindedir. Milner, tiplenmiş bir ML programının çalışırken hataya düşmediğini ispatladı ve @alg:stlc-infer algoritmasını $\operatorname{let}$'e genişleten W algoritmasını verdi. Damas ve Milner 1982'de W'nin hâlâ esas tipleri bulduğunu ispatladı [@damasmilner1982]. Bu, ML, OCaml ve Haskell'in tip çıkarımıdır. @exr:stlc-milner bunu baştan sona işler.

Lean esas tipleri çıkarmaz. Church biçimindedir. Bir bağlayıcının tipi yoksa ayrıntılandırıcı, eksik tipi terimin geri kalanından 5. adımdaki gibi birleştirmeyle çözer. Ayrıntılandırıcı, F4'ün [[elaboration|ayrıntılandırma]] başlığı altında anlattığı Lean parçasıdır. Kalan değişkenleri genel yapmaz. Bu yüzden `#check fun f x => f (f x)` bir hatadır ve `f` yerinde bir fonksiyon beklendiği mesajını verir: hiçbir şey `f`'nin tipini belirlemez ve Lean onu bir tip değişkeni yapmaz. Çok biçimli bir fonksiyon, Bölüm 5'in açıkladığı gibi tipini bir argüman olarak almalıdır.

```lean
example : (Nat → Nat) → Nat → Nat := fun f x => f (f x)
def twice {α : Type} (f : α → α) (x : α) : α := f (f x)
#check @twice
```

İlk satır geçer: ayrıntılandırıcı `f` ve `x` tiplerini beklenen tipten alır. İkincisi tip değişkenini örtük bir argüman olarak verir ve `#check @twice` şunu yazdırır: `@twice : {α : Type} → (α → α) → α → α`. Bu, $\alpha$ bir parametre olarak $\lambda f.\lambda x.f(f x)$ teriminin esas tipidir.

::: check chk:stlc-inference
1. $\lambda x.\lambda y.y x$ teriminin denklemlerini yazın, çözün ve esas tipini verin.
2. $o \to o \to o$, $\alpha \to \beta \to \alpha$'nın bir örneği midir? $(o \to o) \to o \to o$ öyle midir? $\alpha \to \alpha$, $\alpha \to \beta \to \alpha$'nın bir örneği midir?
3. @alg:stlc-infer algoritmasının hangi adımı $\lambda x.\lambda y.x y(y x)$ teriminde başarısız olur?
:::
