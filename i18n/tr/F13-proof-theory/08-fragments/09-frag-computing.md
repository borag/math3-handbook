---
title: Hesaplama
source: content/F13-proof-theory/08-fragments/09-frag-computing.md
source_hash: "21f4af07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün iki yordamı kısa programlardır. Birincisi bir tümevarım formülünü sınıflandırır. İkincisi bir ispattan tanıklar okur.

## Bir formülün sınıfı

Bir tümevarımın ne kadar güçlü olduğunu görmek için, formülünün prenex biçimdeki niceleyicileri sayılır. Program sayıyı prenex biçim olmadan bulur. Her $A$ formülü için iki sayı hesaplar: $A$ $\Sigma_s$ olacak biçimde bir $s$ düzeyi ve $A$ $\Pi_p$ olacak biçimde bir $p$ düzeyi.

::: algorithm alg:frag-classify (Bir formülün sınıfı) {lean="none: the program in examples/F13/fragments checks it by tests"}
Girdi: aritmetiğin bir $A$ formülü. Çıktı: $\mathsf{B}\Sigma_c$'yi içeren her teoride, $c = 0$ ise $\mathsf{I}\Sigma_0$'da, $A$ $\Sigma_s$ ve $\Pi_p$ olacak biçimde $s$, $p$ ve $c$ sayıları.

1. Atomik bir formül için $s = p = c = 0$'dır.
2. $\neg A$ için $s$ ile $p$'nin yerlerini değiştirin. $A \wedge B$ ve $A \vee B$ için her türden sayının büyük olanını alın. $A \rightarrow B$'yi $\neg A \vee B$ olarak okuyun.
3. $\exists x \, A$ için $s' = \max(1, s)$ ve $p' = s' + 1$ alın. $\forall x \, A$ için $p' = \max(1, p)$ ve $s' = p' + 1$ alın.
4. Sınırlı bir niceleyici $s$ ve $p$'yi değiştirmez. $0 < p \le s$ iken $\exists x < t$ için $c' = \max(c, p)$ alın. $0 < s \le p$ iken $\forall x < t$ için $c' = \max(c, s)$ alın. Öbür bütün durumlarda $c$ aynı kalır.
:::

Her adım @sec:frag-principles kısmının olgularından biridir ve 4. adım @lem:frag-bounded lemmasıdır. Program formülün biçimini, her sembol için bir durumla izler. 4. adım şöyledir. Bir `Class`'ın, üç sayı için `S`, `P` ve `C` alanları vardır.

```go file=examples/F13/fragments/classify.go region=classify
// bounded is step 4: a quantifier with a bound before a formula of class a.
func bounded(op Op, a Class) Class {
    if op == ExTo && 0 < a.P && a.P <= a.S { // a bounded E moves behind the A of a Pi formula
        a.C = max(a.C, a.P)
    }
    if op == AllTo && 0 < a.S && a.S <= a.P { // a bounded A moves behind the E of a Sigma formula
        a.C = max(a.C, a.S)
    }
    return a
}
```

@eq:frag-ackermann-exists için program $\Pi_2$ cevabını verir. $\exists y \, P \wedge \forall z \, Q$ için $s = p = 2$ cevabını verir: formül $\Sigma_2$'dir ve aynı zamanda $\Pi_2$'dir. Test, programı elle sınıflandırdığımız 20 formülün bir tablosuyla karşılaştırır.

Cevap bir üst sınırdır. $\exists y \, \forall z \; y = y$ formülü, doğru ve dolayısıyla $0 = 0$'a denk olduğu hâlde, $\Sigma_2$ sınıfını alır. $c$ sayısı da her zaman en küçüğü değildir: $\forall x \, \forall u < t \, \exists y \, B$ koleksiyon olmadan $\Pi_2$'dir ve program $c = 1$ verir. Hiçbir program en iyi sınıfı bulmaz. $\mathsf{PA}$ sınırlı her cümleye karar verir. Demek ki ancak ve ancak $\mathsf{PA}$ bir cümleyi ispatlıyor ya da çürütüyorsa cümle $\mathsf{PA}$'da sınırlı bir cümleye denktir. Bir programın bunu “$e$ programı $e$ girdisinde durmaz” $\Pi_1$ cümleleri için test edebildiğini varsayalım. Cevap hayırsa $e$ durmaz, çünkü $\mathsf{PA}$ sona eren bir çalışmayı görürdü. Cevap evetse ispatı arayın. Bu, durma problemine karar verirdi.

## Bir ispattan tanıklar

İkinci program, formülleri @eq:frag-simple-class içindeki $\Phi$ kümesinde olan ve her matrisi bir literal olan türetimlerle çalışır. Beş kuralı vardır: niceleyicisiz bir yaprak, $\exists$ ve $\forall$ kuralları, kesme ve tümevarım. @ex:frag-witness-power içindeki türetimin onun için yazılmış biçimi şöyledir.

```go file=examples/F13/fragments/proofs.go region=power
// Power is the derivation of "there is a w with P(x, w)" in the text. The
// end of start is the sequent of line 6, and that of chain the one of line 4.
func Power(x *Term) *Proof {
    y, v := V("y"), V("v")
    some := func(x *Term) Line { return exists("w", atom("P", x, V("w"))) }
    step := Fact(atom("P", y, v).Not(), atom("P", Fn("S", y), Fn("+", v, v)))
    step = Exists(step, some(Fn("S", y)), Fn("+", v, v))
    step = Forall(step, some(y).Not(), "v")
    chain := Induct(step, some(y), "y", x)
    start := Exists(Fact(atom("P", N(0), N(1))), some(N(0)), N(1))
    return CutOn(start, chain, some(N(0)))
}
```

`find` fonksiyonu, her kural için bir durumla, @lem:frag-witnessing ispatıdır.

```go file=examples/F13/fragments/witness.go region=find
// find follows the cases in the proof of the witnessing lemma.
func (p *Proof) find(e Env, in Values, steps *int) Values {
    *steps--
    must(*steps >= 0, "too many steps")
    key, not := p.F.String(), p.F.Not().String()
    switch p.Rule {
    case ExR:
        out := p.P[0].find(e, in, steps)
        if n, twice := out[key]; !twice || !p.F.TrueAt(e, n) {
            out = set(out, key, p.T.val(e))
        }
        return out
    case AllR:
        return p.P[0].find(set(e, p.X, in[key]), in, steps)
    case Cut:
        out := p.P[0].find(e, in, steps)
        if found(p.End, e, out) {
            return out
        }
        return p.P[1].find(e, set(in, not, out[key]), steps)
    case Ind:
        v := in[p.F.Put(p.X, N(0)).Not().String()] // h(0, v) = v
        next := p.F.Put(p.X, Fn("S", V(p.X))).String()
        for y := range p.T.val(e) {
            out := p.P[0].find(set(e, p.X, y), set(in, not, v), steps)
            if found(p.End, e, out) {
                return out
            }
            v = out[next] // h(S(y), v) = g(y, h(y, v))
        }
        return Values{p.F.Put(p.X, p.T).String(): v}
    }
    return Values{} // a leaf has no quantifiers
}
```

`Cut` durumunda program önce birinci öncülün yan formüllerine bakar. Yalnızca hiçbirinin tanığı yoksa kesme formülünün sayısını ikinci öncüle verir. `Ind` durumunda döngü $h(0, v), h(1, v), \dots$ değerlerini hesaplar ve bir yan formül bir tanık alırsa erken durur. $2^x$ için değerler bütün $x \le 60$ için doğrudur. $x = 5$ için döngü @ex:frag-witness-power içindeki sayılardan geçer.

Program neyi kontrol eder, neye inanır? Bir türetim kuran fonksiyonlar her kuralın biçimini kontrol eder: öncüldeki örneği, bir kesmenin iki yanını, bir tümevarım formülünün sınıfını. $\forall$'nin ve bir tümevarımın değişkeninin öbür formüllerde serbest olmadığını ve bir terimin bir niceleyici tarafından yakalanmadığını kontrol ederler. Formüller metinleriyle karşılaştırılır, bu yüzden bir değişkenin adı bir sayı terimi ya da bir terim olarak okunamayacak bir ad olmalıdır. Bu koşulların her biri için bir testte yanlış bir türetim vardır ve program onu reddeder. Ama bir yaprak yalnızca, değişkenlerinin 7'ye kadar bütün değerleri için test edilir. $\mathsf{PRA}$'nın onu ispatladığını göstermek kullanıcıya kalır. Bir çalışma, verilen sayıda adımdan sonra ya da bir toplam, bir çarpım ya da bir ardıl $2^{60}$'ın üstündeyse bir hatayla durur.

Çalışma süresi ispatın nasıl yapıldığını anlatır. Bir döngü $x$ kez çalışır; bir döngünün içindeki bir döngü, başka bir tümevarımın üstündeki bir tümevarımdan gelir. @prop:ptot-primitive-recursive gereğince böyle her program bir $F_k$'nin altındadır. Bu biçimdeki hiçbir türetim Ackermann fonksiyonunu vermez ve bunu türetime bakmadan biliriz.

::: check chk:frag-computing

1. $B$ atomik olmak üzere $\forall x < t \; \exists y \, \forall z \, B$ için @alg:frag-classify hangi $s$, $p$, $c$ sayılarını verir?
2. $\neg P(y, v), P(S(y), v + v)$ yaprağı 7'ye kadar testi geçer. Bu neden henüz bir ispat değildir?
3. `Induct`, $y$ değişkeninin yan formüllerde serbest olmadığını kontrol etmeseydi ne yanlış giderdi?
:::
