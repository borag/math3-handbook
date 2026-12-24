---
title: "Küme modelleri"
source: content/F7-type-theory/13-strength/03-tstr-set-model.md
source_hash: "b0232217"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:tstr-ways içindeki ikinci yöntem, tipleri küme olarak yorumlar. Bu kısım böyle bir modelin sağlam olduğunu ispatlar, Lean'in aksiyomlarını bu modelde kontrol eder ve modeli sonlu bir küme üzerinde hesaplar.

## Küme olarak tipler

::: definition def:tstr-set-model (Küme modeli)
Bir tip teorisinin **küme modeli** (set model), her $\Gamma$ bağlamına ortamların bir $[\![\Gamma]\!]$ kümesini, $\Gamma$ içindeki her $A$ tipine her $\gamma \in [\![\Gamma]\!]$ için bir $[\![A]\!]\gamma$ kümesini ve her $\Gamma \vdash t : A$ terimine bir $[\![t]\!]\gamma \in [\![A]\!]\gamma$ elemanını verir. Tanımsal olarak eşit terimlerin değerleri eşit olmalıdır. Π-tipleri, λ ve uygulama şöyle okunur:
$$ [\![\Pi x{:}A.B]\!]\gamma = \prod_{a \in [\![A]\!]\gamma} [\![B]\!](\gamma, a) , \qquad [\![\lambda x{:}A.\,t]\!]\gamma = \bigl( a \mapsto [\![t]\!](\gamma, a) \bigr) , \qquad [\![f\,u]\!]\gamma = [\![f]\!]\gamma\,\bigl([\![u]\!]\gamma\bigr) , $$ {#eq:tstr-pi}
burada çarpım, $[\![A]\!]\gamma$ üzerindeki ve her $a$ için $g(a) \in [\![B]\!](\gamma, a)$ koşulunu sağlayan bütün $g$ fonksiyonlarının kümesidir.
:::

::: lean def:tstr-set-model
:::

Lean'in küme modelinde `Nat`, $\mathbb{N}$ kümesidir ve $\bot$, $\emptyset$ kümesidir. Bir önerme, en çok bir elemanı olan bir kümedir. Bu yüzden `Prop`, iki doğruluk değerinin $\{\emptyset, \{\emptyset\}\}$ kümesidir ve her ispatın değeri $\emptyset$'tir. Bir önermenin bütün ispatları aynı değere sahiptir ve bu, ispat ilgisizliğini (@prop:univ-irrelevance) doğrular. Değer kümesi bir önerme olan bir Π-tipi de bir önermedir, ama @eq:tstr-pi içindeki çarpım bir doğruluk değeri değil, bir fonksiyonlar kümesidir. Bu yüzden Carneiro onu, $[\![B]\!](\gamma, a)$ kümelerinin hiçbiri boş değilse $\{\emptyset\}$, aksi hâlde $\emptyset$ olarak okur. Bir önermeye giden her λ'ya ve bir ispatın her uygulamasına $\emptyset$ değerini verir [@carneiro2019]. `Type u`, @sec:univ-sizes içindeki gibi, erişilemez bir kardinalde kümülatif hiyerarşinin $V_{\kappa_u}$ aşamasıdır. @fig:tstr-set-model bir Π-tipinin okunuşunu gösteriyor.

::: figure fig:tstr-set-model {fig=f7-tstr-set-model width=1.0}
Küme modelinde bağımlı bir tip. $A$ tipi üç elemanlı bir kümedir ve her $a$ elemanının üzerinde $B(a)$ kümesi durur. $\Pi x{:}A.B$ tipinin bir elemanı, her $B(a)$ kümesinde bir $g(a)$ noktası seçen bir fonksiyondur ve sütunlardan geçen bir yol olarak çizilir. Burada $|\Pi x{:}A.B| = 2 \cdot 3 \cdot 2 = 12$.
:::

## Basit tipler için sağlamlık

Basit tipli hesap için modelin, $o$ temel tipine karşılık gelen yalnız bir $X$ kümesine ihtiyacı vardır. O zaman $[\![o]\!] = X$ olur ve $[\![A \to B]\!]$, $[\![A]\!]$ kümesinden $[\![B]\!]$ kümesine giden bütün fonksiyonların kümesidir. $\Gamma$ için bir $\rho$ ortamı, $\Gamma$ içindeki her $x : A$ değişkenine bir $\rho(x) \in [\![A]\!]$ elemanı verir. Bir terimin değeri şudur:
$$ [\![x]\!]\rho = \rho(x) , \qquad [\![\lambda x{:}A.\,M]\!]\rho = \bigl( a \mapsto [\![M]\!]\rho[x \mapsto a] \bigr) , \qquad [\![M\,N]\!]\rho = [\![M]\!]\rho\,\bigl([\![N]\!]\rho\bigr) . $$ {#eq:tstr-stlc-value}

::: theorem thm:tstr-set-model (Küme modelinin sağlamlığı)
$X$ bir küme olsun ve $\rho$, $\Gamma$ için bir ortam olsun. Basit tipli hesabın → parçasında:

1. $\Gamma \vdash M : A$ ise $[\![M]\!]\rho \in [\![A]\!]$ olur;
2. $\Gamma \vdash M : A$ ve $M =_{\beta\eta} N$ ise $[\![M]\!]\rho = [\![N]\!]\rho$ olur.
:::

::: proof
Madde 1, türetim üzerinde tümevarımla ispatlanır. Bir değişkenin değeri $\rho(x) \in [\![A]\!]$'dır. $A \to B$ tipindeki $\lambda x{:}A.M$ için tümevarım hipotezi her $a \in [\![A]\!]$ için $[\![M]\!]\rho[x \mapsto a] \in [\![B]\!]$ verir. Bu yüzden değer, $[\![A]\!]$ kümesinden $[\![B]\!]$ kümesine giden bir fonksiyondur. $M\,N$ için, $[\![A \to B]\!]$ içindeki bir fonksiyonun $[\![A]\!]$ içindeki bir elemana uygulanması $[\![B]\!]$ içinde bir eleman verir.

Madde 2 için önce $[\![M[x := N]]\!]\rho = [\![M]\!]\rho[x \mapsto [\![N]\!]\rho]$ yerine koyma lemmasını $M$ üzerinde tümevarımla ispatlarız. $x$ değişkeni için iki taraf da $[\![N]\!]\rho$'dur, başka bir $y$ değişkeni için iki taraf da $\rho(y)$'dir. Bir uygulama için tümevarım hipotezi gereğince iki taraf da parçaların değerlerinin uygulamasıdır. $y$ yeni olmak üzere $\lambda y{:}B.M_1$ için iki taraf da $b$'yi $[\![M_1]\!]\rho[x \mapsto [\![N]\!]\rho][y \mapsto b]$'ye gönderen fonksiyondur. İki fonksiyon her $b$ noktasında aynı değeri alır, bu yüzden eşit kümelerdir.

Kökteki bir β-adımı o zaman $[\![(\lambda x{:}A.M)\,N]\!]\rho = [\![M]\!]\rho[x \mapsto [\![N]\!]\rho] = [\![M[x := N]]\!]\rho$ olur. Kökteki bir η-adımı, $x$ serbest olarak $M$ içinde bulunmadığından $[\![\lambda x{:}A.\,M\,x]\!]\rho = (a \mapsto [\![M]\!]\rho\,(a)) = [\![M]\!]\rho$ olur. Bir terimin içindeki bir adım tek bir parçayı değiştirir ve bu parça, adımın konumu üzerinde tümevarımla değerini korur. Başlangıç durumu kök durumlarıdır. Bütün terimin değeri parçalarının değerlerinden hesaplanır ve bir λ altındaki adım, fonksiyonu her argümanda aynı eşitlikle değiştirir. Böylece her adım değeri korur. İki yöndeki adımlardan oluşan bir zincir olan $=_{\beta\eta}$ da değeri korur.
:::

::: lean thm:tstr-set-model
:::

Böylece $X = \emptyset$ için, $o$ temel tipli → parçasında $o$ tipinde kapalı terim yoktur, çünkü böyle bir terimin değeri $\emptyset$ içinde bir eleman olurdu. $X$ boş değilse, değerleri farklı olan terimler βη-eşit değildir. @exr:tstr-set-model-sums çarpımları ve toplamları ekler.

## Küme modelinde aksiyomlar

::: proposition prop:tstr-axioms-sound (Lean'in aksiyomları küme modelinde geçerlidir) {lean="none: the set model of Lean is not defined in Lean"}
Lean'in küme modelinde `propext`, `Classical.choice` ve `Quot.sound` tiplerinin elemanları vardır. Bu yüzden küme modeli varsa, üç aksiyomlu Lean tutarlıdır.
:::

::: proof
`a = b` tipinin, ancak ve ancak $[\![a]\!] = [\![b]\!]$ ise bir elemanı vardır. `propext : (a ↔ b) → a = b` tipi, bir önermeye giden bir Π-tipidir. Yukarıdaki okuma gereğince $[\![a \leftrightarrow b]\!]$, ancak ve ancak $[\![a]\!]$ ile $[\![b]\!]$ ikisi de boş ya da ikisi de boş değil ise boş değildir. Bunların her biri $\emptyset$ ya da $\{\emptyset\}$ olduğundan o zaman eşittirler ve $[\![a = b]\!] = \{\emptyset\}$ olur. Böylece `propext` tipinin değeri $\{\emptyset\}$'dir ve elemanı $\emptyset$'dir.

`Classical.choice : Nonempty α → α` için $[\![\mathrm{Nonempty}\,\alpha]\!]$ kümesi, ancak ve ancak $[\![\alpha]\!]$ boş değil ise $\{\emptyset\}$'dir. $V_{\kappa_u}$ evreni bir kümedir. Bu yüzden ZFC'nin seçim aksiyomu gereğince, boş olmayan her $A \in V_{\kappa_u}$ kümesinden bir $F(A) \in A$ elemanı seçen bir $F$ fonksiyonu vardır. `Classical.choice`'ı, $A$ ile $\emptyset$ ispatını $F(A)$'ya gönderen fonksiyon olarak okuyun. `Quot.sound` için `Quot r`'yi, @thm:lkern-quot-sound içindeki gibi, $r$'yi içeren en küçük denklik bağıntısının sınıfları kümesi olarak okuyun. $r\,a\,b$ geçerliyse $a$ ile $b$ aynı sınıftadır ve `Quot.sound` da bunu söyler.

Üç aksiyomu kullanan $\bot$ tipinde kapalı bir terimin değeri $[\![\bot]\!] = \emptyset$ içinde olurdu.
:::

## Sonlu bir model

$X$ sonlu bir küme ise basit tipli hesabın modeli sonludur ve bir program onu hesaplayabilir. $|X| = k$ ise $|[\![o]\!]| = k$ ve $|[\![A \to B]\!]| = |[\![B]\!]|^{|[\![A]\!]|}$ olur. İki elemanlı küme üzerinde $o \to o$ tipinin $2^2 = 4$ elemanı, $(o \to o) \to o \to o$ tipinin $4^4 = 256$ elemanı vardır. @fig:tstr-finite dört fonksiyonu gösteriyor.

::: figure fig:tstr-finite {fig=f7-tstr-finite width=1.0}
$X = \{0, 1\}$ üzerindeki model. Solda $o \to o$ tipinin dört elemanı: iki sabit fonksiyon, birim fonksiyon ve yer değiştirme. Her biri $X$'ten $X$'e oklarla çizilmiştir. Sağda $0$'dan $5$'e kadar olan sayı terimlerinin dört fonksiyonun her birindeki değerleri. $1$, $3$ ve $5$ satırları eşittir ve tek bir tonla çizilmiştir. $2$ ve $4$ satırları eşittir ve başka bir tonla çizilmiştir.
:::

::: algorithm alg:tstr-finite-model (Sonlu küme modeli) {lean="none: the algorithm needs a normalizer for the terms of the arrow fragment and a test of equal values, which are not yet in Lean"}
Girdi: bir $k \ge 1$ sayısı, bir $\Gamma$ bağlamı ve → parçasında bir $\Gamma \vdash M : A$ terimi. Çıktı: $M$'nin normal biçimi ve $M$ ile normal biçiminin aynı değere sahip olduğunun kontrolü.

1. Her tipin elemanlarını listeleyin: $o$ için $X = \{0, \ldots, k - 1\}$, $A \to B$ için $A$ listesinden $B$ listesine giden her değer tablosu.
2. $M$'nin değerini @eq:tstr-stlc-value ile hesaplayın. Her λ için bir Go fonksiyonu kullanın.
3. $M$'yi Bölüm 2'deki yöntemle normalleştirin (@thm:stlc-weak-normalization).
4. $\Gamma$ için her $\rho$ ortamında $M$ ile normal biçiminin değerlerini karşılaştırın. İki fonksiyon, tanım kümelerinin listesindeki her elemanda aynı değeri alıyorsa eşittir.
:::

```go file=examples/F7/tstr/model.go region=tstr-eval
// Eval gives the value of a term of the → fragment. The list env holds the
// values of the bound variables, the innermost last, and rho holds the
// values of the free variables.
func (s Model) Eval(m *stlc.Tm, env []Value, rho map[string]Value) Value {
    switch m.Kind {
    case ulc.Var:
        return env[len(env)-1-m.Index]
    case ulc.Free:
        return rho[m.Name]
    case ulc.Lam:
        return Fun(func(x Value) Value {
            return s.Eval(m.Body, append(env[:len(env):len(env)], x), rho)
        })
    }
    return s.Eval(m.Fun, env, rho).(Fun)(s.Eval(m.Arg, env, rho))
}
```

Bölüm 2'nin terimlerinde `tstr -k 2 -sound` komutu tipi, normalleştirmenin adım sayısını ve normal biçimi yazdırır. Her terim, 4. adımdaki kontrolden geçti.

```text
I         o → o               0 steps  λx.x
K         o → o → o           0 steps  λx.λy.x
S K I     o → o               5 steps  λz.z
twice f   o → o               1 step   λx.f(fx)
2         (o → o) → o → o     0 steps  λf.λx.f(fx)
add 2 1   (o → o) → o → o     6 steps  λf.λx.f(f(fx))
mult 2 2  (o → o) → o → o     6 steps  λf.λx.f(f(f(fx)))
2 2       (o → o) → o → o     5 steps  λx.λx'.x(x(x(xx')))
2 2 2     (o → o) → o → o    24 steps  λx.λx'.x(x(x(x(x(x(x(x(x(x(x(x(x(x(x(xx')))))))))))))))
```

Model sağlamdır, ama sonlu bir model normal biçimlerin hepsini birbirinden ayırmaz. Bölüm 2'deki $\overline{n}$ sayı teriminin değeri $f \mapsto f^n$'dir. `tstr -k 2 -table 5` komutu, $o \to o$ tipindeki her $f$ için $f^n$'yi, $f(0)\,f(1)$ listesi olarak yazdırır:

```text
     00 10 01 11
  0  01 01 01 01
  1  00 10 01 11
  2  00 01 01 11
  3  00 10 01 11
  4  00 01 01 11
  5  00 10 01 11
```

$1$, $3$ ve $5$ satırları eşittir, $2$ ve $4$ satırları da eşittir. Bu yüzden $\overline{2}$ ile $2\,2\,2$ aynı değere sahiptir, oysa normal biçimleri $\overline{2}$ ve $\overline{16}$ farklıdır.

::: proposition prop:tstr-finite-model (Sonlu bir modelde sayı terimleri)
$|X| = k$ ve $m < n$ olsun. $\overline{m}$ ile $\overline{n}$ sayı terimleri, ancak ve ancak $m \ge k - 1$ ise ve $1, \ldots, k$ sayılarının her biri $n - m$ sayısını bölüyorsa $X$ üzerindeki modelde aynı değere sahiptir.
:::

::: proof
$f : X \to X$ ve $x \in X$ olsun. $x, f(x), f^2(x), \ldots$ dizisi, en çok $k - d \le k - 1$ adım sonra uzunluğu $d \le k$ olan bir döngüye girer. $m \ge k - 1$ ve $d$, $n - m$ sayısını bölüyorsa $f^m(x)$ döngü üzerindedir ve $f^n(x) = f^{n-m}(f^m(x)) = f^m(x)$ olur. Böylece her $f$ için $f^m = f^n$ olur.

Tersine, $X = \{0, \ldots, k - 1\}$ olsun. $m < k - 1$ ise $f(x) = \min(x + 1, k - 1)$ alın. O zaman $f^m(0) = m$ ve $f^n(0) = \min(n, k - 1) \ne m$ olur. $d \le k$ olan bir $d$ sayısı $n - m$ sayısını bölmüyorsa, $0, 1, \ldots, d - 1$ noktalarını bir döngüde döndüren ve diğer noktaları sabit bırakan bir $f$ alın. O zaman $f^m(0) \ne f^n(0)$ olur.
:::

::: lean prop:tstr-finite-model
:::

$k = 3$ için kural, $0 \mapsto 1 \mapsto 2 \mapsto 0$ döngüsüyle $\overline{2}$ ile $\overline{4}$ terimlerini ayırır. Sonsuz bir küme üzerinde model bütün sayı terimlerini ayırır (@exr:tstr-infinite-faithful).

::: check chk:tstr-set-model
1. $[\![\mathrm{Prop}]\!] = \{\emptyset, \{\emptyset\}\}$ olması, bir önermenin bütün ispatlarını modelde neden eşit yapar?
2. @prop:tstr-finite-model gereğince, bir elemanlı bir küme üzerinde $\overline{0}$ ile $\overline{n}$ terimlerinin aynı değere sahip olduğu en küçük $n > 0$ kaçtır?
:::
