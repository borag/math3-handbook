---
title: Bağımlı tiplerle tip denetimi
source: content/F7-type-theory/07-dependent-types/06-dept-checking.md
source_hash: "25c5b0b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağımlı tiplerle bir tip, hesaplanan bir terim içerebilir. Bu yüzden bir denetleyici tipleri sözdizimine bakarak karşılaştıramaz. Lean'in tanımsal eşitlik dediği şeye karar vermelidir (@def:typ-definitional-equality).

::: definition def:dept-conversion (Çevrim)
Sabitlerden ve $c := d$ biçimindeki tanımlardan oluşan bir imza seçin. $A \equiv B$ çevrimi, terimler üzerinde β-kuralını, $\mathrm{fst}\,(a, b) \to a$ ve $\mathrm{snd}\,(a, b) \to b$ kurallarını, bir tip notunun $(t : A) \to t$ ile silinmesini (aşağıda tanımlanır) ve her tanım için δ-kuralı $c \to d$'yi içeren en küçük kongrüanstır. Bu adımların yansıyan ve geçişken kapanışı için $\twoheadrightarrow$ yazın. Şu kurala **çevrim kuralı** (conversion rule) denir:
$$ \dfrac{\Gamma \vdash t : A \quad \Gamma \vdash B : s \quad A \equiv B}{\Gamma \vdash t : B}\ \mathrm{conversion} $$
:::

::: lean def:dept-conversion
:::

Σ-tipleri ve tanımlar yoksa $\equiv$ β-eşitliğidir ve bu, @def:dept-pts içindeki çevrim kuralıdır. @fig:dept-conversion bu kuralı gerektiren bir yargıyı gösteriyor.

::: figure fig:dept-conversion {fig=f7-dept-conversion width=1.0}
Çevrim kuralını gerektiren bir yargı. Beklenen tip bir β-adımıyla normalleştirilir, terimin tipi çıkarılır ve iki normal biçim, bağlı değişkenlerin adları farkıyla eşittir.
:::

$s : s'$ ve $s : s''$ aksiyomlarından $s' = s''$, $(s_1, s_2, s_3)$ ve $(s_1, s_2, s_3')$ kurallarından da $s_3 = s_3'$ çıkıyorsa bir saf tip sistemine fonksiyonel denir. Çevrim kuralının sonucu, öncülüyle aynı terimi taşır. Bu yüzden bir denetleyici kuralı nerede kullanacağını bilmeli ve $A \equiv B$ olup olmadığına karar vermelidir. Aşağıdaki teorem ikinci sorunu, iki yönlü denetim ise birinci sorunu çözer.

::: theorem thm:dept-decidable (Çevrime karar vermek) {lean="none: the proof needs the confluence of beta reduction on all terms and the normalization of typed terms, which are long"}
1. @def:dept-conversion içindeki adımlar konfluenttir ve $A \equiv B$ ancak ve ancak $A$ ile $B$ ortak bir terime indirgenirse geçerlidir.
2. $A$ ve $B$ güçlü normalleşen ise $A \equiv B$ ancak ve ancak normal biçimleri bağlı değişkenlerin adları farkıyla eşitse geçerlidir. Dolayısıyla çevrim, güçlü normalleşen terimler üzerinde karar verilebilirdir.
3. Tipli terimleri güçlü normalleşen fonksiyonel bir saf tip sisteminde, örneğin λ-küpünün her köşesinde, $\Gamma \vdash t : A$ yargısı karar verilebilirdir.
:::

::: proof
Madde 1 için: adımların hiçbir iki sol tarafı örtüşmez ve hiçbir sol taraf bir değişkeni iki kez kullanmaz. Bu yüzden Bölüm 1'deki paralel indirgeme yöntemi buraya taşınır (@lem:ulc-parallel, @thm:ulc-church-rosser): paralel indirgeme, β-redekslerin, ikililerin izdüşümlerinin ve sabitlerin herhangi bir kümesini aynı anda daraltır ve onun tam açılımının üçgen özelliği vardır. Böylece $\twoheadrightarrow$ konfluenttir. $A \equiv B$ ileri ya da geri adımlardan oluşan bir zincirle sağlanıyorsa zincirin uzunluğu üzerinde tümevarım ve konfluentlik ortak bir indirgenmiş terim verir. Karşıt yön açıktır.

Madde 2 için: $A'$ ve $B'$ normal biçimleri vardır ve konfluentlik gereğince tektir (@prop:ulc-unique-normal-form). $A \equiv B$ ise madde 1 ortak bir $C$ indirgenmiş terimi verir. $C$'nin normal biçimi hem $A$'nın hem $B$'nin normal biçimidir, dolayısıyla bağlı değişken adları farkıyla $A' = B'$ olur. Karşıt yön $A \equiv A' = B' \equiv B$ olduğu için geçerlidir. Her strateji normal biçimlere ulaşır, bu yüzden test sonlanır.

Madde 3 için: @alg:dept-pts algoritmasını β-eşitliği yerine $\equiv$ ile çalıştırın. Her adım üretimin bir durumudur (@lem:dept-pts-basic), bu yüzden $t$'nin bir tipi varsa algoritma onu döndürür. Algoritma yalnızca tipli terimlerin tiplerini normalleştirir ve bunlar tiplidir, dolayısıyla madde 2 gereğince sonlanır. Fonksiyonel bir sistemde her terimin $\equiv$ farkıyla tek bir tipi vardır [@barendregt1992]. Bu yüzden $\Gamma \vdash t : A$ ancak ve ancak $A$ bir sıra ya da tipli bir terim ise ve bulunan tip $A$ ile çevrilebilirse geçerlidir. λ-küpünün köşeleri fonksiyoneldir ve @thm:dept-coc-sn gereğince güçlü normalleşendir.
:::

Bu bölümün denetleyicisi, sıraları $\mathrm{Type} : \mathrm{Kind}$ olan ve $\mathrm{Type}$ üzerinde Σ-tipleri bulunan $\lambda C$'dir. @thm:dept-decidable teoreminin 3. maddesinin ispatı ona ancak tipli terimleri güçlü normalleşense taşınır ve bunu burada ispatlamıyoruz.

::: remark rem:dept-sn-hypothesis (Güçlü normalleşme hipotezi)
Bu kısımda, $\mathrm{Type}$ üzerinde Σ-tipleri olan $\lambda C$'nin her tipli teriminin güçlü normalleşen olduğunu hipotez olarak alırız. Σ-tipleri olmadan bu @thm:dept-coc-sn teoremidir [@coquand1988]. Luo, genişletilmiş yapılar hesabı için güçlü normalleşmeyi ispatlar. Bu hesap, impredikatif sıranın üzerinde predikatif evrenlerden oluşan bir kule üzerinde $\lambda C$'ye Σ-tipleri ekler [@luo1994]. Bizim Σ-tiplerimiz impredikatif $\mathrm{Type}$ sırasının kendisi üzerindedir ve onun teoremi bu durumu kapsamaz. Bu yüzden tip denetiminin karar verilebilirliği ve aşağıdaki denetleyicinin sonlanması bu hipoteze dayanır.
:::

## Denetim ve çıkarım

@thm:dept-decidable teoreminin 3. maddesi her λ'nın tanım kümesini gerektirir. İki yargı kullanan şu yönteme **iki yönlü tip denetimi** (bidirectional type checking) denir: çıkarımda ($\Gamma \vdash t \Rightarrow A$) tip terimden çıkar, denetimde ($\Gamma \vdash t \Leftarrow A$) tip verilmiştir. Bir λ ile bir ikili denetlenir, bu yüzden tanım kümeleri gerekmez. Denetlenebilir $c$ terimleri ve çıkarılabilir $e$ terimleri şunlardır:
$$ c ::= \lambda x.\,c \mid (c, c) \mid e, \qquad e ::= x \mid e\,c \mid \mathrm{fst}\,e \mid \mathrm{snd}\,e \mid (c : e) \mid \mathrm{Type} \mid \Pi x{:}e.\,e \mid \Sigma x{:}e.\,e. $$
$(c : A)$ terimi bir tip notudur. Çıkarım için kurallar şunlardır:
$$ \begin{gathered} \dfrac{x : A \in \Gamma}{\Gamma \vdash x \Rightarrow A} \qquad \dfrac{\Gamma \vdash A \Rightarrow s \quad \Gamma \vdash c \Leftarrow A}{\Gamma \vdash (c : A) \Rightarrow A} \\[8pt] \dfrac{\Gamma \vdash e \Rightarrow \Pi x{:}A.B \quad \Gamma \vdash c \Leftarrow A}{\Gamma \vdash e\,c \Rightarrow B[x := c]} \qquad \dfrac{\Gamma \vdash e \Rightarrow \Sigma x{:}A.B}{\Gamma \vdash \mathrm{snd}\,e \Rightarrow B[x := \mathrm{fst}\,e]} \end{gathered} $$ {#eq:dept-infer}
$\mathrm{fst}$ kuralı sonuncuya benzer; $\mathrm{Type}$ ve Π kuralları @def:dept-pts içindeki gibi, Σ kuralları @def:dept-sigma içindeki gibidir. Denetim için kurallar şunlardır:
$$ \dfrac{\Gamma, x : A \vdash c \Leftarrow B}{\Gamma \vdash \lambda x.\,c \Leftarrow \Pi x{:}A.B} \qquad \dfrac{\Gamma \vdash c_1 \Leftarrow A \quad \Gamma \vdash c_2 \Leftarrow B[x := c_1]}{\Gamma \vdash (c_1, c_2) \Leftarrow \Sigma x{:}A.B} \qquad \dfrac{\Gamma \vdash e \Rightarrow A' \quad A' \equiv A}{\Gamma \vdash e \Leftarrow A} $$ {#eq:dept-check}
Tipler normal biçimde tutulur. Bu yüzden $e \Rightarrow \Pi x{:}A.B$ öncülü, $e$ için bulunan tipin bir Π-tipine normalleştiği anlamına gelir. @fig:dept-modes kuralları çiziyor.

::: figure fig:dept-modes {fig=f7-dept-modes width=1.0}
İki yönlü kurallar. Son kural kipi değiştirir: bir tip çıkarır, onu verilen tiple karşılaştırır ve çevrim kuralının tek kullanımıdır.
:::

$A$'ya karşı denetlenen bir $c$ için $c^A$ yazın. Bu, her λ'nın karşısında denetlendiği Π-tipinin tanım kümesini aldığı ve her $(c : A)$ tip notunun $c$ olduğu terimdir.

::: theorem thm:dept-bidirectional (İki yönlü denetim sağlam ve tamdır) {lean="none: this library has only soundness, not completeness"}
1. Sağlamlık: $\Gamma \vdash e \Rightarrow A$ ise $\Gamma \vdash e^* : A$ olur. $A$ bir tip olmak üzere $\Gamma \vdash c \Leftarrow A$ ise $\Gamma \vdash c^A : A$ olur. Burada $e^*$, tanım kümeleri türetimle doldurulmuş $e$'dir ve bir tipte denetlenebilir bir $c$ terimi $c^A$ yerine geçer.
2. Tamlık: $t$ normal biçimde bir terim olsun ve $\Gamma \vdash t : A$ olsun. $t^\circ$, λ'larının tanım kümeleri çıkarılmış $t$ olsun. O zaman $A' \equiv A$ olan her $A'$ için $\Gamma \vdash t^\circ \Leftarrow A'$ olur.
:::

::: proof
Madde 1 türetim üzerinde tümevarımla ispatlanır. Bir değişken start ve weakening kurallarını kullanır. λ için tümevarım hipotezi $\Gamma, x : A \vdash c^B : B$ verir ve abstraction kuralı $\Gamma \vdash \lambda x{:}A.\,c^B : \Pi x{:}A.B$ verir. Bir uygulama için çevrim, $e^*$'ın tipini $\Pi x{:}A.B$ yapar ve application kuralı $\Gamma \vdash e^*\,c^A : B[x := c^A]$ verir. Tip notu durumu açıktır. Kip değişimi çevrim kuralıdır. Bir ikili için tümevarım hipotezleri ve $\Sigma\mathrm{I}$, $\Sigma x{:}A.B$ tipini verir. Bir izdüşüm bir uygulamaya benzer.

Madde 2 için: normal bir terim bir λ, bir ikili, bir sıra, bir Π-tipi, bir Σ-tipi ya da nötr bir terimdir. Nötr terim $h\,u_1 \cdots u_n$ biçimindedir. Burada $h$ bir değişkendir ve her $u_i$ bir argüman ya da bir izdüşümdür. $t$ üzerinde tümevarımla ayrıca şunu ispatlarız: $\Gamma \vdash t : A$ olan nötr bir $t$, $A'' \equiv A$ olan bir tip çıkarır. Bir değişken için üretim $B \equiv A$ olan $x : B \in \Gamma$ verir ve değişkenler kuralı $B$'yi çıkarır. Nötr bir $f\,u$ için tümevarım hipotezi $f$ için bir $C$ tipi çıkarır ve üretim, $\Gamma \vdash u : D$ ve $A \equiv E[x := u]$ olmak üzere $C \equiv \Pi x{:}D.E$ verir. $C$ ile $\Pi x{:}D.E$'nin ortak bir indirgenmiş terimi (@thm:dept-decidable) bir Π-tipidir. Bu yüzden $C$ bir $\Pi x{:}D'.E'$ tipine normalleşir ve birebirlik $D' \equiv D$ ile $E' \equiv E$ verir. Tümevarım hipotezi $u^\circ \Leftarrow D'$ denetler, böylece uygulama kuralı $A$ ile çevrilebilir olan $E'[x := u]$'yu çıkarır. $t = \lambda x{:}B.b$ için üretim, $\Gamma, x : B \vdash b : E$ olmak üzere $A' \equiv A \equiv \Pi x{:}B.E$ verir. Bu yüzden önceki gibi $A'$'nın normal biçimi, $B' \equiv B$ ve $E' \equiv E$ olmak üzere $\Pi x{:}B'.E'$ olur. Bağlamdaki çevrim $\Gamma, x : B' \vdash b : E$ verir, tümevarım hipotezi orada $b^\circ \Leftarrow E'$ verir ve λ kuralı uygulanır. Nötr bir terim, $A'' \equiv A \equiv A'$ olan bir $A''$ tipi çıkarır ve kip değişimi uygulanır. Üretim ve birebirlik Σ-tipleri için aynı ispatlarla geçerlidir, bu yüzden bir ikili bir λ'ya, bir izdüşüm bir uygulamaya benzer. Sıralar, Π-tipleri ve Σ-tipleri nötr terimlere benzer.
:::

Normal olmayan bir terim tip notları gerektirir: $(\lambda x.\,x)\,\mathrm{zero}$ içinde baştaki λ yalnızca denetlenebilir, ama $(\lambda x.\,x : \mathrm{Nat} \to \mathrm{Nat})\,\mathrm{zero}$ terimi $\mathrm{Nat}$ çıkarır.

::: algorithm alg:dept-check (Π ve Σ için iki yönlü denetim) {lean="none: the terms in Lean have no Sigma types, no pairs and no signature"}
Girdi: bir imza, bir bağlam ve bir $A$ tipiyle birlikte bir $c$ ya da bir $e$. Çıktı: kiplerin günlüğüyle birlikte başarı ya da $e$'nin tipi, ya da başarısız olan ilk kural.

1. $c \Leftarrow A$ denetlemek için: $c$ bir λ ve $A$ bir Π-tipi ise ya da $c$ bir ikili ve $A$ bir Σ-tipi ise @eq:dept-check içindeki kuralı kullanın. Aksi hâlde $c \Rightarrow A'$ çıkarın ve $A' \equiv A$ olup olmadığını test edin.
2. $e \Rightarrow {?}$ çıkarmak için: $e$'nin dış biçimi için @eq:dept-infer içindeki kuralı kullanın. $e$ bir λ ya da bir ikili ise başarısız olun.
3. $A' \equiv A$ test etmek için: iki normal biçimi @alg:dept-nbe ile hesaplayın ve bağlı değişkenlerin adları farkıyla karşılaştırın.
:::

`check.go` dosyasının denetim kipi tipleri @alg:dept-nbe değerleri olarak tutar. `conv` iki değeri geri okur ve onları `Alpha` ile karşılaştırır.

```go file=examples/F7/dept/check.go region=dept-check
// Check is the mode ⇐: it tests t against the type a. A λ goes under a Π
// and a pair goes into a Σ; any other term changes mode, and its inferred
// type must be convertible with a.
func (k *Checker) Check(t Term, a Value) error {
    k.Log = append(k.Log, fmt.Sprintf("%scheck %s ⇐ %s", strings.Repeat("  ", k.depth), Show(t), k.show(a)))
    k.depth++
    defer func() { k.depth-- }()
    switch t := t.(type) {
    case *Lam:
        pi, ok := a.(*VPi)
        if ok && t.A == nil {
            x, done := k.bind(t.X, pi.A)
            defer done()
            return k.Check(t.Body, pi.B(x))
        }
    case *Pair:
        if sg, ok := a.(*VSigma); ok {
            if err := k.Check(t.L, sg.A); err != nil {
                return err
            }
            return k.Check(t.R, sg.B(k.eval(t.L)))
        }
    }
    b, err := k.Infer(t)
    if err != nil {
        return err
    }
    return k.conv(b, a)
}

```

İkinci parçasının uzunluğu yanlış olan bir ikili, kip değişiminde başarısız olur:

```text
check (zero, nil) ⇐ Σ(n : Nat). Vec (succ n)
  check zero ⇐ Nat
    infer zero ⇒ Nat
    conv Nat ≡ Nat
  check nil ⇐ Vec (succ zero)
    infer nil ⇒ Vec zero
    conv Vec zero ≢ Vec (succ zero)
dept: Vec zero and Vec (succ zero) are not convertible
```

## Değerlendirmeyle normalleştirme

Bir terime ana dilde bir anlam verip onu normal bir terim olarak geri okumaya **değerlendirmeyle normalleştirme** (normalization by evaluation) denir. Bir λ bir Go kapanışı olur, böylece her β-adımını ana dil yapar. Bir değer bir kapanış, bir ikili, bir sıra, bir Π-tipi ya da Σ-tipi ya da başında bir değişken olan nötr bir değerdir.

::: algorithm alg:dept-nbe (Değerlendirmeyle normalleştirme) {lean="none: the evaluation into closures needs a domain of values, which is not yet defined in Lean"}
Girdi: bir $t$ terimi ve her serbest değişken için bir değer. Çıktı: $t$'nin normal biçimi.

1. Değerlendirin. Bir değişken kendi değerini, tanımlı bir sabit tanımının değerini alır. Bir λ, gövdeyi argümanı eklenmiş hâlde değerlendiren bir kapanış olur. $f\,a$ için $f$'nin kapanışını $a$'nın değeri üzerinde çağırın ya da $f$ kapanış vermiyorsa nötr bir uygulama kurun. İzdüşümler benzerdir ve bir $(c : A)$ tip notu $c$ gibi değerlendirilir.
2. Geri okuyun. Bir kapanış için onu yeni bir nötr $y$ değişkeni üzerinde çağırın, $N$ sonucunu geri okuyun ve $\lambda y.\,N$ döndürün. Π-tipleri ve Σ-tipleri benzerdir. Diğer değerler parça parça geri okunur.
:::

Değerlendirmenin ana durumları şunlardır:

```go file=examples/F7/dept/nbe.go region=dept-eval
case *Lam:
    var a Value
    if t.A != nil {
        a = Eval(env, t.A)
    }
    return &VLam{t.X, a, func(v Value) Value { return Eval(env.Extend(t.X, v), t.Body) }}
case *App:
    return Apply(Eval(env, t.F), Eval(env, t.Arg))
```

Burada `Apply`, bir `VLam` değerinin kapanışını çağırır ve başka her değerde bir `NApp` kurar. Geri okuma `Quote`, kullanımdaki adların `used` kümesini tutar. Kapanışlar ve uygulamalar için durumlar şunlardır:

```go file=examples/F7/dept/nbe.go region=dept-quote
under := func(x string, f func(Value) Value) (string, Term) {
    y := Fresh(used, x)
    used[y] = true
    defer delete(used, y)
    return y, Quote(used, f(&NVar{y}))
}
switch v := v.(type) {
case *VLam:
    var a Term
    if v.A != nil {
        a = Quote(used, v.A)
    }
    y, b := under(v.X, v.F)
    return &Lam{y, a, b}
case *NApp:
    return &App{Quote(used, v.F), Quote(used, v.Arg)}
```

`Normalize` önce değerlendirir, sonra geri okur. @fig:dept-nbe bu dört terimin ilkini izliyor. Üçüncüsü, yakalamayı önleyen bir yeniden adlandırmayı gösterir:

```text
(λf x. f (f x)) (λy. succ y)  ⇝  λx. succ (succ x)
λp. (snd p, fst p)  ⇝  λp. (snd p, fst p)
(λx y. x) y  ⇝  λy'. y
fst ((λz. z), w) a  ⇝  a
```

::: figure fig:dept-nbe {fig=f7-dept-nbe width=1.0}
$(\lambda f\,x.\,f\,(f\,x))\,(\lambda y.\,\mathrm{succ}\,y)$ teriminin değerlendirmeyle normalleştirilmesi. Değerlendirme bir kapanış verir. Geri okuma onu yeni bir $x$ değişkeni üzerinde çağırır, bu da $\mathrm{succ}\,(\mathrm{succ}\,x)$ nötr değerini verir ve bunu $\lambda x$ altında geri okur.
:::

::: proposition prop:dept-nbe (Değerlendirmeyle normalleştirme doğrudur) {lean="none: the proof needs a model of normalization by evaluation, which is long"}
$t$ güçlü normalleşen bir terim olsun. O zaman her serbest değişkenin nötr bir değer olarak kendine gönderildiği @alg:dept-nbe, $t$ üzerinde sonlanır ve $t$'nin normal biçimini bağlı değişkenlerin adları farkıyla döndürür.
:::

::: proof
Her $v$ değerini bir $\lceil v \rceil$ terimi olarak okuyun. $x$ ile genişletilmiş $\rho$ ortamında $b$'yi değerlendiren bir kapanış $(\lambda x.\,b)[\rho]$'dur. Burada $[\rho]$, her serbest $y$ için $\rho(y)$'nin terimini koyar ve diğer değerler parça parça okunur. Önce, $u$'nun $\rho$ içindeki değerlendirmesi $v$ veriyorsa $u[\rho] \twoheadrightarrow \lceil v \rceil$ olur. İspat değerlendirme üzerinde tümevarımladır. Ana durum $u = f\,a$'dır: $f$, $\sigma$ içinde $\lambda x.\,b$'nin bir kapanışını verir, $a$ bir $w$ verir ve çağrı $v$ verir. O zaman $u[\rho] \twoheadrightarrow ((\lambda x.\,b)[\sigma])\,\lceil w \rceil$ olur, bir β-adımı $b[\sigma, x := \lceil w \rceil]$ verir ve tümevarım hipotezi $\twoheadrightarrow \lceil v \rceil$ verir. $u = (c : A)$ için bir silme adımı $c[\rho]$ verir. İkinci olarak, $v$'nin geri okuması $N$ için $\lceil v \rceil \twoheadrightarrow N$ olur. Bir kapanış için bu, $\lambda y$ altında birinci iddiadır, çünkü bağlı değişken adları farkıyla $(\lambda x.\,b)[\rho] = \lambda y.\,b[\rho, x := y]$ olur. Ve $N$ normaldir, çünkü nötr bir değerin başında bir değişken vardır. Böylece $t \twoheadrightarrow N$ ve $N$ normaldir, konfluentlik gereğince $N$, $t$'nin normal biçimidir. Sonlanma için, bir çalıştırmadaki kapanış çağrıları, ikililerin izdüşümleri, silinen tip notları ve açılan sabitler $t$'den başlayan bir indirgeme dizisi oluşturur ve bu dizi sonludur. Bu adımlardan ikisi arasında çalıştırma sınırlı sayıda başka adım yapar.
:::

Güçlü normalleşme gereklidir: değerlendirme önce her argümanı hesaplar, bu yüzden $(\lambda x.\,y)\,\Omega$ üzerinde durmaz (@prop:ulc-omega). Denetleyici yalnızca tipli terimleri normalleştirir ve bunlar @rem:dept-sn-hypothesis gereğince güçlü normalleşendir. Bu yüzden `conv`, @thm:dept-decidable teoreminin 2. maddesi gereğince çevrime karar verir.

::: check chk:dept-checking
1. Çevrim kuralı neden sözdizimi yönlendirmeli değildir?
2. $\lambda x.\,x$, $x\,y$ ve $(\lambda x.\,x : A \to A)$ terimlerinden hangileri çıkarılabilir?
3. $x$ adı kullanımdaysa $\lambda x.\,x$ değerinin geri okuması ne döndürür?
:::
