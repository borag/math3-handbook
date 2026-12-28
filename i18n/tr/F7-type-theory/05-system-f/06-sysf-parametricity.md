---
title: "Parametriklik"
source: content/F7-type-theory/05-system-f/06-sysf-parametricity.md
source_hash: "764a8521"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\forall X.X \to X$ tipindeki bir terim bir $B$ tipini ve $B$'nin bir elemanını alır ve $B$'nin bir elemanı döndürmek zorundadır. $B$ hakkında hiçbir şey bilmez: F sisteminde “$X$, $\mathrm{Bool}$ ise” biçiminde bir test yoktur. Bu yüzden döndürebileceği tek şey argümanıdır. Reynolds bu fikri bir teoreme dönüştürdü. Çok biçimli bir tipin terimi, iki tipte kullanıldığında, iki tip arasındaki her bağıntı için ilişkili argümanları ilişkili sonuçlara götürür.

## Tipler arasındaki bağıntılar

Bu kısımda kapalı bir tipin serbest tip değişkeni yoktur ve bütün terimler kapalı ve tiplidir. $B$ ve $C$ kapalı tipleri için bir $R : B \leftrightarrow C$ bağıntısı, $\vdash b : B$ ve $\vdash c : C$ olan $(b, c)$ ikililerinin, çevrim altında kapalı bir kümesidir: $(b, c) \in R$, $b =_\beta b'$ ve $c =_\beta c'$ ise, ve $\vdash b' : B$, $\vdash c' : C$ ise, $(b', c') \in R$ olur.

::: definition def:sysf-relation (Bağıntısal yorum)
Bir $\rho$ ortamı, sonlu bir $\operatorname{dom}(\rho)$ kümesindeki her $X$ tip değişkenine iki kapalı tip, $\rho_1 X$ ve $\rho_2 X$, ve bir $\rho X : \rho_1 X \leftrightarrow \rho_2 X$ bağıntısı verir. $\operatorname{FTV}(A) \subseteq \operatorname{dom}(\rho)$ olan bir $A$ tipi için $\rho_1 A$ ve $\rho_2 A$, $A$'daki her serbest $X$'in sırasıyla $\rho_1 X$ ve $\rho_2 X$ ile değiştirilmiş hâli olsun. $[\![A]\!]\rho : \rho_1 A \leftrightarrow \rho_2 A$ bağıntısı $A$ üzerinde özyineleme ile tanımlanır:

1. $[\![X]\!]\rho = \rho X$;
2. $[\![A]\!]\rho$ içindeki her $(a, b)$ için $(f\,a, g\,b) \in [\![B]\!]\rho$ ise $(f, g) \in [\![A \to B]\!]\rho$;
3. bütün $B$, $C$ kapalı tipleri ve bütün $R : B \leftrightarrow C$ bağıntıları için $(f\,[B], g\,[C]) \in [\![A]\!]\rho[X \mapsto R]$ ise $(f, g) \in [\![\forall X.A]\!]\rho$.

Burada $\rho[X \mapsto R]$, $X$'in $B$, $C$ ve $R$'ye gönderildiği $\rho$'dur. Kapalı bir $A$ tipi için, herhangi bir $\rho$ ile $[\![A]\!]\rho$ yerine $[\![A]\!]$ yazarız.
:::

::: lean def:sysf-relation
:::

Tanımdaki 3. madde, ilişkili çok biçimli terimlerin, herhangi iki tipte, bu iki tip arasındaki her bağıntı için, ilişkili örnekler verdiğini söyler. @fig:sysf-relation, 2. maddeyi $X \to X$ tipi için çizer.

::: figure fig:sysf-relation {fig=f7-sysf-relation width=1.0}
$X \to X$ bağıntısı. Solda, $\overline{4}$'e kadar olan sayı terimleri için çizgilerle gösterilen bir $R : \mathrm{Nat} \leftrightarrow \mathrm{Bool}$ bağıntısı: $\overline{n}$, $n$ çift sayıysa $\mathrm{true}$ ile, $n$ tek sayıysa $\mathrm{false}$ ile ilişkilidir. Sağda, $(\mathrm{succ}, \mathrm{not})$ ikilisi $\rho X = R$ iken $[\![X \to X]\!]\rho$ içindedir. İki kesikli çizgi, $(\overline{1}, \mathrm{false})$ ve $(\overline{2}, \mathrm{true})$ ilişkili ikililerinin sonuçlarıdır.
:::

Tanımdaki 3. madde bütün bağıntılar üzerinden niceleme yapar ve bunların arasında $[\![\forall X.A]\!]\rho$ da vardır. Bu impredikatiftir ama döngüsel değildir: tanım tip üzerinde özyinelemeyle yapılır ve $R$ bağıntıları yalnızca daha küçük olan $A$ tipinde kullanılır.

::: lemma lem:sysf-relation (Yorumun özellikleri)
1. Her $[\![A]\!]\rho$ bir $\rho_1 A \leftrightarrow \rho_2 A$ bağıntısıdır: çevrim altında kapalıdır.
2. $X$, $A$'da serbest değilse $[\![A]\!]\rho[X \mapsto R] = [\![A]\!]\rho$ olur.
3. $[\![A[X := B]]\!]\rho = [\![A]\!]\rho[X \mapsto [\![B]\!]\rho]$ olur; burada $X$, $\rho_1 B$, $\rho_2 B$ ve $[\![B]\!]\rho$'ya gönderilir.
:::

::: proof
Her madde $A$ üzerinde tümevarımla yapılır.

1. $X$ için bu, $\rho X$ bir bağıntı olduğundan doğrudur. $(f, g) \in [\![A \to B]\!]\rho$ ve $f =_\beta f'$, $g =_\beta g'$ ise $f'\,a =_\beta f\,a$ ve $g'\,b =_\beta g\,b$ olur; böylece $B$ için tümevarım hipotezi $(f'\,a, g'\,b) \in [\![B]\!]\rho$ verir. $\forall$ durumu da aynıdır; burada $f'\,[B] =_\beta f\,[B]$ kullanılır.
2. Bir tipin bağıntısı yalnızca $\rho$'nun o tipin serbest değişkenlerindeki değerlerine bağlıdır.
3. $A = X$ için iki taraf da $[\![B]\!]\rho$'dur; başka bir değişken için ikisi de o değişkenin değeridir. $\to$ durumu tümevarım hipotezinden çıkar. $A = \forall Y.D$ için $Y$'yi, $Y \ne X$, $Y \notin \operatorname{dom}(\rho)$ ve $Y \notin \operatorname{FTV}(B)$ olacak biçimde yeniden adlandırın. O zaman $A[X := B] = \forall Y.D[X := B]$ olur ve her $R$ için tümevarım hipotezi $[\![D[X := B]]\!]\rho[Y \mapsto R] = [\![D]\!]\rho[Y \mapsto R][X \mapsto [\![B]\!]\rho[Y \mapsto R]]$ verir. 2. madde gereğince $[\![B]\!]\rho[Y \mapsto R] = [\![B]\!]\rho$ olur ve $X \ne Y$ olduğundan iki güncelleme değişmelidir.
:::

::: lean lem:sysf-relation
:::

## Soyutlama teoremi

$\operatorname{FTV}(M) \subseteq \operatorname{dom}(\rho)$ olan bir $M$ terimi için $\rho_1 M$ ve $\rho_2 M$, $M$'nin tiplerindeki her serbest $X$ yerine sırasıyla $\rho_1 X$ ve $\rho_2 X$ konmuş hâli olsun.

::: theorem thm:sysf-abstraction (Soyutlama teoremi) {lean="none: the proof by induction on the typing, with closed substitutions of types and terms, is long"}
$x_1 : C_1, \dots, x_k : C_k \vdash M : A$ olsun, $\rho$ da tanım kümesi $M$, $A$ ve $C_i$'lerin serbest tip değişkenlerini içeren bir ortam olsun ve her $i$ için $(a_i, b_i) \in [\![C_i]\!]\rho$ olsun. $\vec{x} := \vec{a}$, her $x_i$ yerine $a_i$ konan yerine koymayı göstersin ve $M_1 = (\rho_1 M)[\vec{x} := \vec{a}]$, $M_2 = (\rho_2 M)[\vec{x} := \vec{b}]$ olsun. O zaman $(M_1, M_2) \in [\![A]\!]\rho$ olur. Özel olarak, kapalı bir $A$ tipinin her kapalı $M$ terimi için $(M, M) \in [\![A]\!]$ olur.
:::

::: proof
Türetim üzerinde, bütün $\rho$, $\vec{a}$ ve $\vec{b}$ için aynı anda tümevarımla yapılır. Bir $P$ alt terimi için $P_1$ ve $P_2$, $M_1$ ve $M_2$ gibi tanımlanır.

$M$, $x_i$ ise $(M_1, M_2) = (a_i, b_i)$ olur ve bu, varsayım gereğince $[\![C_i]\!]\rho$ içindedir. $M = P\,N$ ise, $P : B \to A$ ve $N : B$ iken, tümevarım hipotezi $(P_1, P_2) \in [\![B \to A]\!]\rho$ ve $(N_1, N_2) \in [\![B]\!]\rho$ verir; 2. madde de $(P_1 N_1, P_2 N_2) \in [\![A]\!]\rho$ verir.

$M = \lambda y{:}B.P$ ve $A = B \to D$ ise, $(a, b) \in [\![B]\!]\rho$ olsun. O zaman $M_1\,a \to_\beta (\rho_1 P)[\vec{x} := \vec{a}, y := a]$ olur ve $M_2\,b$ için de aynısı $\vec{b}$ ve $b$ ile geçerlidir. $P$ için tümevarım hipotezi, $y$ için $(a, b)$ ikilisiyle, bu iki terimi $[\![D]\!]\rho$ içine koyar; @lem:sysf-relation lemmasının 1. maddesi de $(M_1\,a, M_2\,b)$ ikilisini oraya koyar.

$M = \Lambda X.P$ ve $A = \forall X.D$ ise ve $X$ hiçbir $C_i$'de serbest değilse, $X$'i $X \notin \operatorname{dom}(\rho)$ olacak biçimde yeniden adlandırın. $B$, $C$ kapalı tipler, $R : B \leftrightarrow C$ ve $\rho' = \rho[X \mapsto R]$ olsun. $a_i$'ler kapalı olduğundan $M_1\,[B] \to_\beta (\rho'_1 P)[\vec{x} := \vec{a}]$ olur ve $M_2\,[C]$ için de aynısı geçerlidir. @lem:sysf-relation lemmasının 2. maddesi gereğince, $X$ $C_i$'de serbest olmadığından, $(a_i, b_i) \in [\![C_i]\!]\rho'$ olur. Böylece $\rho'$ ile tümevarım hipotezi ve lemmanın 1. maddesi $(M_1\,[B], M_2\,[C]) \in [\![D]\!]\rho'$ verir. Bu, bütün $B$, $C$ ve $R$ için geçerlidir, dolayısıyla $(M_1, M_2) \in [\![\forall X.D]\!]\rho$ olur.

$M = P\,[B]$ ve $P : \forall X.D$, $A = D[X := B]$ ise, tümevarım hipotezi $(P_1, P_2) \in [\![\forall X.D]\!]\rho$ verir. $\rho_1 B$, $\rho_2 B$ tipleri ve $[\![B]\!]\rho$ bağıntısıyla 3. madde $(P_1\,[\rho_1 B], P_2\,[\rho_2 B]) \in [\![D]\!]\rho[X \mapsto [\![B]\!]\rho]$ verir ve bu, @lem:sysf-relation lemmasının 3. maddesi gereğince $[\![D[X := B]]\!]\rho$'dur. İki terim $M_1$ ve $M_2$'dir.
:::

Teorem, F sisteminin her teriminin kendisiyle ilişkili olduğunu söyler: buna **parametriklik** (parametricity) denir. İspat normalleşmeye ihtiyaç duymaz.

## Bedava teoremler

Soyutlama teoremi, kapalı bir terim hakkında, terime bakmadan, tipinden olgular verir. Wadler bunlara **bedava teorem** (free theorem) adını verdi [@wadler1989b].

::: theorem thm:sysf-identity (Birim fonksiyon) {lean="none: the proof needs the abstraction theorem, which is not yet in Lean"}
$\vdash M : \forall X.X \to X$ ise, her $B$ kapalı tipi ve $B$ tipinin her kapalı $b$ terimi için $M\,[B]\,b =_\beta b$ olur.
:::

::: proof
@thm:sysf-abstraction gereğince $(M, M) \in [\![\forall X.X \to X]\!]$ olur. $R : B \leftrightarrow B$, $u =_\beta b$ ve $v =_\beta b$ olan $(u, v)$ ikililerinin kümesi, yani bir bağıntı olsun. $B$, $B$ ve $R$ ile 3. madde, $\rho X = R$ iken $(M\,[B], M\,[B]) \in [\![X \to X]\!]\rho$ verir. $(b, b) \in R$ olduğundan 2. madde $(M\,[B]\,b, M\,[B]\,b) \in R$ verir, yani $M\,[B]\,b =_\beta b$ olur.
:::

Bölüm 6'daki normalleşme ile, @prop:sysf-booleans önermesindeki gibi, normal biçimlerden ikinci bir ispat da vardır.

$\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ tipindeki bir $r$ terimi, listeleri elemanlarına bakmadan yeniden düzenler: elemanları atabilir, kopyalayabilir ya da sırasını değiştirebilir, ama bunu her tipte aynı biçimde yapar. Bu yüzden $\mathrm{map}$ ile değişmelidir. $B$ tipinin kapalı $b_1, \dots, b_n$ terimleri için standart liste $[b_1, \dots, b_n]_B$, $\mathrm{cons}\,[B]\,b_1\,(\cdots (\mathrm{cons}\,[B]\,b_n\,(\mathrm{nil}\,[B])) \cdots)$ terimidir.

::: proposition prop:sysf-map (Listelerin bedava teoremi) {lean="none: the proof needs the abstraction theorem, which is not yet in Lean"}
$\vdash r : \forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ olsun, $f$, $B \to C$ tipinin kapalı bir terimi olsun ve $l = [b_1, \dots, b_n]_B$, $l' = [f\,b_1, \dots, f\,b_n]_C$ olsun. O zaman
$$ \mathrm{map}\,[B]\,[C]\,f\,(r\,[B]\,l) =_\beta r\,[C]\,l'\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C]). $$
:::

::: proof
$R : B \leftrightarrow C$, $f\,u =_\beta v$ olan $(u, v)$ ikililerinin kümesi, yani bir bağıntı olsun ve $\rho X = R$ olsun.

Önce $(l, l') \in [\![\mathrm{List}\,X]\!]\rho$ olur. $D$, $E$ kapalı tipler, $S : D \leftrightarrow E$, $(c_1, c_2) \in [\![X \to Y \to Y]\!]\rho[Y \mapsto S]$ ve $(n_1, n_2) \in S$ olsun. $\mathrm{cons}\,[B]\,b\,t\,[D]\,c\,n$ terimi $c\,b\,(t\,[D]\,c\,n)$'ye indirgendiğinden, $l\,[D]\,c_1\,n_1$ terimi $c_1\,b_1\,(\cdots (c_1\,b_n\,n_1) \cdots)$ terimine, $l'\,[E]\,c_2\,n_2$ terimi de $c_2\,(f\,b_1)\,(\cdots (c_2\,(f\,b_n)\,n_2) \cdots)$ terimine β-eşittir. Her $(b_i, f\,b_i)$ ikilisi $R$ içindedir; bu yüzden 2. madde ile, içeriden dışarıya doğru ve @lem:sysf-relation lemmasının 1. maddesini kullanarak, bu iki terim $S$ ile ilişkilidir.

@thm:sysf-abstraction ile 3. ve 2. maddelerden $(r\,[B]\,l, r\,[C]\,l') \in [\![\mathrm{List}\,X]\!]\rho$ olur. $D = E = \mathrm{List}\,C$ ve β-eşitliğin $S$ bağıntısıyla 3. maddeyi, sonra şu terimlerle 2. maddeyi kullanın:
$$ c_1 = \lambda a{:}B.\lambda t{:}\mathrm{List}\,C.\mathrm{cons}\,[C]\,(f\,a)\,t, \qquad c_2 = \mathrm{cons}\,[C], \qquad n_1 = n_2 = \mathrm{nil}\,[C]. $$
$(c_1, c_2)$ ikilisi $[\![X \to Y \to Y]\!]\rho[Y \mapsto S]$ içindedir: $f\,a =_\beta a'$ ve $t =_\beta t'$ ise $c_1\,a\,t =_\beta \mathrm{cons}\,[C]\,a'\,t'$ olur. Böylece $r\,[B]\,l\,[\mathrm{List}\,C]\,c_1\,n_1 =_\beta r\,[C]\,l'\,[\mathrm{List}\,C]\,c_2\,n_2$ olur. Sol taraf, $\mathrm{map}$ tanımı gereğince $\mathrm{map}\,[B]\,[C]\,f\,(r\,[B]\,l)$ terimine β-eşittir.
:::

Sağ taraf, $r\,[C]\,l'$ listesini $\mathrm{cons}$ ve $\mathrm{nil}$ ile yeniden kurar. $r\,[C]\,l'$ standart bir listeye β-eşitse, yeniden kurma aynı listeyi verir ve teorem standart listelerde $\mathrm{map}\,f \circ r_B = r_C \circ \mathrm{map}\,f$ olarak okunur (@fig:sysf-free-theorem). `FreeTheorem` fonksiyonu eşitliği silinmiş terimler üzerinde test eder:

```go file=examples/F7/sysf/reduce.go region=sysf-free
// FreeTheorem gives the erased normal forms of map f (r l) and
// r l' [List] cons nil, for l = [u, v, w] and l' = [f u, f v, f w],
// and whether they are equal.
func FreeTheorem(r *Term) (lhs, rhs *ulc.Term, equal bool) {
    f, u, v, w := ulc.NVar("f"), ulc.NVar("u"), ulc.NVar("v"), ulc.NVar("w")
    l := list(u, v, w)
    l2 := list(app(f, u), app(f, v), app(f, w))
    left := app(Erase(defs["map"]), f, app(Erase(r), l))
    right := app(Erase(r), l2, Erase(defs["cons"]), Erase(defs["nil"]))
    lhs, rhs = nf(left), nf(right)
    return lhs, rhs, ulc.Equal(lhs, rhs)
}
```

`sysf -free` komutu üç terimi test eder. $r = \mathrm{rev}$ için aynı olan iki normal biçimi yazdırır:

```text
r = rev : ∀A.List A → List A
  map f (r l)    λc.λn.c(fw)(c(fv)(c(fu)n))
  r l′ cons nil  λc.λn.c(fw)(c(fv)(c(fu)n))
  equal true
```

::: figure fig:sysf-free-theorem {fig=f7-sysf-free-theorem width=1.0}
$r = \mathrm{rev}$ için listelerin bedava teoremi. Üst satır $[u, v, w]$ listesi üzerinde $\mathrm{rev}\,[B]$, alt satır $[f\,u, f\,v, f\,w]$ üzerinde $\mathrm{rev}\,[C]$'dir ve dikey oklar $\mathrm{map}\,f$'dir. Sol üst köşeden çıkan iki yol da `sysf -free` komutunun yazdırdığı normal biçimler olan $[f\,w, f\,v, f\,u]$ listesini verir.
:::

::: check chk:sysf-parametricity
1. $(f, g) \in [\![\forall X.X \to X \to X]\!]$ ifadesini 3. ve 2. maddelerle açık yazın.
2. @thm:sysf-identity ispatında $R$ neden çevrim altında kapalıdır?
3. @prop:sysf-map önermesi, $r = \Lambda X.\lambda l{:}\mathrm{List}\,X.\mathrm{nil}\,[X]$ için ne söyler?
:::
