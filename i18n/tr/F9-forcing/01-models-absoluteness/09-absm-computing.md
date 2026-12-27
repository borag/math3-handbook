---
title: Hesaplama
source: content/F9-forcing/01-models-absoluteness/09-absm-computing.md
source_hash: "5ebaf4a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program, 16 kümenin ne bildiğini bulabilir. Kümelere sayılar verir, onların içinde formülleri değerlendirir ve her aksiyomu test ederiz.

## Sayı olarak kümeler

F3'teki Ackermann kodu, her kalıtsal sonlu $x$ kümesine bir $c(x)$ doğal sayısı verir (@thm:zfc-ackermann). $x$'in kodu, $2^{c(y)}$ sayılarının $y \in x$ üzerinden toplamıdır. Buna göre $y \in x$ ancak ve ancak $c(y)$ numaralı bit, $c(x)$ sayısında 1 ise geçerlidir. İlk kodlar şunlardır:
$$ c(0) = 0, \quad c(1) = 2^0 = 1, \quad c(\{1\}) = 2^1 = 2, \quad c(2) = 2^0 + 2^1 = 3 , $$
ve 0 ile 15 arasındaki kodlar, $V_4$'ün 16 elemanıdır. Dolayısıyla $V_4$'ün kodu $2^{16} - 1 = 65\,535$ olur. @fig:absm-codes, bu kodlar üzerindeki $\in$ bağıntısını gösterir. Örneğin $13 = 8 + 4 + 1$ olduğundan, kodu 13 olan kümenin elemanları, kodları 0, 2 ve 3 olan kümelerdir. Bu küme $\{0, \{1\}, 2\}$ kümesidir.

::: figure fig:absm-codes {fig=f9-absm-codes width=0.95}
$V_4$'ün 16 elemanı, kodlarıyla ve ranka göre satırlar hâlinde. Kodu $m$ olan küme, kodu $n$ olan kümenin bir elemanı ise $m$'den $n$'ye bir ok gider. 32 ok vardır ve her biri daha yüksek bir satıra gider. 13'e giren üç ok renklidir.
:::

Kodlardan oluşan bir $M$ kümesi, her noktayla birlikte o noktaya ok gönderen bütün noktaları da içeriyorsa geçişkendir. $M$'nin kendisi de bir sayıyla verilir ve bu sayının bitleri $M$'nin elemanlarıdır. Program, $2^{16}$'dan küçük bütün sayıları dolaşır.

```go file=examples/F9/models/models.go region=transitive
var ts []uint64
size := uint64(1) << len(hfset.StageCodes(n)) // V_n has the codes 0, 1, 2, ... as members
for m := uint64(0); m < size; m++ {           // each subset of V_n
    if hfset.IsTransitive(m) {
        ts = append(ts, m)
    }
}
return ts
```

::: example ex:absm-transitive-subsets (Geçişken kümeleri saymak)
$V_1$, $V_2$, $V_3$ ve $V_4$'ün geçişken alt kümelerinin sayısı, boş küme de sayılmak üzere, sırasıyla 2, 3, 6 ve 4131'dir. $V_3 = \{0, 1, \{1\}, 2\}$ için $0 \to 1$, $1 \to \{1\}$, $0 \to 2$ ve $1 \to 2$ oklarını kullanırız. Geçişken alt kümeler şunlardır:
$$ \emptyset, \quad \{0\}, \quad \{0, 1\}, \quad \{0, 1, \{1\}\}, \quad \{0, 1, 2\}, \quad V_3 . $$
Kodları 0, 1, 3, 7, 11 ve 15'tir. $65\,536$ tane alt kümesi olan $V_4$ için, bu alt kümelerin yaklaşık on altıda biri geçişkendir.
:::

## Formüller için bir değerlendirici

::: algorithm alg:absm-evaluate (Sonlu bir kümede bir formülün doğruluğu)
Girdi: sonlu bir geçişken $M$ kümesi, bir $\varphi$ formülü ve $\varphi$'nin her serbest değişkeni için $M$'de bir değer veren bir $a$ tablosu. $\varphi$'nin hiçbir değişkeni iki kez bağlanmaz ve hiçbir değişkeni hem serbest hem bağlı değildir. Çıktı: $\varphi^M$ formülünün $a$'daki doğruluk değeri.

1. $\varphi$, $x \in y$ ya da $x = y$ ise: $a(x)$ ve $a(y)$ değerlerine bakın ve karşılaştırın.
2. $\varphi$, $\neg \psi$ ya da $\psi \wedge \chi$ ise: parçaları değerlendirin ve sonuçları birleştirin.
3. $\varphi$, $\exists x \in y\ \psi$ ise: $S = a(y)$ olsun. $\varphi$, $\exists x\, \psi$ ise: $S = M$ olsun.
4. Her $s \in S$ için:
   1. $a(x) = s$ alın ve $\psi$'yi değerlendirin;
   2. sonuç doğruysa, “doğru” cevabıyla durun.
5. “Yanlış” cevabıyla durun.
:::

Diğer bağlaçlar ve $\forall$ birer kısaltmadır. Programda `m`, $M$'nin kodudur.

```go file=examples/F9/models/models.go region=evaluate
switch g := f.(type) {
case Member:
    *steps++
    return hfset.In(a[g.Left], a[g.Right])
case Equal:
    *steps++
    return a[g.Left] == a[g.Right]
case Not:
    return !Eval(m, g.F, a, steps)
case And:
    return Eval(m, g.F, a, steps) && Eval(m, g.G, a, steps)
case ExistsIn: // the values are the members of a[g.Bound] that are in m
    return search(m, a[g.Bound]&m, g.Var, g.F, a, steps)
case Exists: // the values are all members of m
    return search(m, m, g.Var, g.F, a, steps)
}
```

`ExistsIn` satırı, @thm:absm-delta-zero sonucunu iş başında gösterir. `m` geçişken ise `a[g.Bound]&m`, `a[g.Bound]` değerine eşittir. Dolayısıyla `m` modeli, bir $\Delta_0$ formülünün değerlendirilmesinde yer almaz.

::: example ex:absm-evaluate (16 kümeden hangileri sıralı ikilidir?)
“$z$ bir sıralı ikilidir” formülünü $V_4$'ün 16 elemanının her biri için değerlendiririz. Cevap 2, 4, 10 ve 12 kodları için doğrudur. Bunlar şunlardır:
$$ (0, 0) = \{1\}, \quad (1, 1) = \{\{1\}\}, \quad (0, 1) = \{1, 2\}, \quad (1, 0) = \{\{1\}, 2\} . $$
Program değerlendirmeyi iki kez, $V_4$'te ve $z$'yi içeren en küçük geçişken kümede yapar ve aynı cevapları bulur. Program şu sınırlı formülü kullanır:
$$ \exists u \in z\ \exists x \in u\ \exists v \in z\ \exists y \in v\ \exists p \in z\ \bigl( p = \{x\} \wedge \exists q \in z\ (q = \{x, y\} \wedge z = \{p, q\}) \bigr) . $$
16 durumun tamamında toplam 1251 atomik formüle bakar. İlk dört niceleyicinin yerine, $x$ ve $y$ bütün $V_4$ üzerinde değişmek üzere $\exists x\, \exists y$ koyarsak 8850 atomik formüle bakar.
:::

## Sonlu kümelerde aksiyomlar

Program, tek bir cümleden oluşan aksiyomları değerlendirir. Ayırma ve yerine koyma aksiyomlarının sonsuz çoklukta durumu vardır. Sonlu bir geçişken küme için bunlara yine de karar verebiliriz.

::: proposition prop:absm-finite-models (Sonlu bir geçişken kümede aksiyomlar)
$M$ boş olmayan sonlu bir geçişken küme olsun.

1. Her $x \in M$ için parametresiz öyle bir $\delta_x(v)$ formülü vardır ki $M$'nin $\delta_x^M(v)$ koşulunu sağlayan biricik $v$ elemanı $x$'tir.
2. Ayırma aksiyomu $M$'de ancak ve ancak $M$'nin her elemanının her alt kümesi $M$'de ise doğrudur.
3. Çiftleme, kuvvet kümesi ve sonsuzluk aksiyomları $M$'de yanlıştır. Yerine koyma aksiyomu $M$'de yalnızca $M = \{0\}$ için doğrudur.
:::

::: proof
*Madde 1.* $\in$-özyinelemesi kullanırız. $\delta_x(v)$ şu formül olsun:
$$ \forall u\ \Bigl( u \in v \leftrightarrow \bigvee_{y \in x} \delta_y(u) \Bigr) . $$
$x$ sonlu olduğundan tikel evetleme de sonludur. $M$'de bu formül, $v$'nin elemanlarının $x$'in elemanları olduğunu söyler, dolayısıyla genişleme aksiyomu gereğince $v = x$ olur.

*Madde 2.* Bir yön @prop:absm-axiom-tests içindedir. Diğer yön için $s \subseteq A \in M$ olsun. $\bigvee_{y \in s} \delta_y(v)$ formülü $s$'yi $A$'dan ayırır. Dolayısıyla ayırma aksiyomu gereğince $s \in M$ olur.

*Madde 3.* $a \in M$ en büyük ranka sahip olsun. $M$'nin hiçbir elemanı $a$'yı içermez, çünkü içerseydi rankı daha büyük olurdu. Bu, $a, a$ için çiftleme aksiyomunu çürütür. $a$ için kuvvet kümesi aksiyomunu da çürütür, çünkü bu aksiyomdaki $p$ kümesi $a$'nın kendisini içermelidir. $M$'deki bir tümevarımsal küme sonsuz olurdu. $M \ne \{0\}$ ise, $M$'nin boş olmayan elemanları arasında rankı en küçük olan bir elemanın yalnızca $0$ elemanı vardır, dolayısıyla $1 \in M$ olur. Yerine koyma aksiyomunun $1 = \{0\}$ kümesi ve $\delta_a(y)$ formülü için olan durumu, $a \in B$ olan bir $B \in M$ ister ve bu durum yanlıştır. $M = \{0\}$ kümesinde yerine başka bir şey konacak bir $x \in A$ yoktur ve yerine koyma aksiyomu doğrudur.
:::

Tablo, diğer aksiyomları $V_3$'ün boş olmayan geçişken alt kümeleri için ve $V_4$ için gösterir. $\bullet$ işareti doğru, kısa çizgi yanlış demektir.

| $M$ | kod | ayırma | birleşim | yerine koyma | seçim |
|---|---|---|---|---|---|
| $\{0\}$ | 1 | $\bullet$ | $\bullet$ | $\bullet$ | $\bullet$ |
| $\{0, 1\}$ | 3 | $\bullet$ | $\bullet$ | - | $\bullet$ |
| $\{0, 1, \{1\}\}$ | 7 | $\bullet$ | $\bullet$ | - | - |
| $\{0, 1, 2\}$ | 11 | - | $\bullet$ | - | $\bullet$ |
| $V_3$ | 15 | $\bullet$ | $\bullet$ | - | - |
| $V_4$ | 65 535 | $\bullet$ | $\bullet$ | - | - |

$\{0, 1, 2\}$ kümesinde ayırma aksiyomu yanlıştır, çünkü $\{1\}$ alt kümesi ($2$'nin bir alt kümesi) eksiktir. Seçim aksiyomu orada doğrudur: bu $M$'de boş olmayan kümelerden oluşan biricik küme $0$'dır ve onun boş seçim fonksiyonu vardır. $\{0, 1, \{1\}\}$ kümesinde seçim aksiyomu yanlıştır: $\{1\}$ ailesi $\{(1, 0)\}$ seçim fonksiyonunu gerektirir. $V_4$'ün boş olmayan 4130 geçişken alt kümesinden 91'inde ayırma aksiyomu, 4126'sında birleşim aksiyomu doğrudur.

Hiçbir sonlu küme çiftleme aksiyomunun bir modeli değildir, bu yüzden program zorlamanın ihtiyaç duyduğu bir modeli asla bulamaz.

::: check chk:absm-computing
1. Hangi kümenin kodu 9'dur? Bu küme geçişken midir?
2. “Boş olmayan her kümenin boş olan bir elemanı vardır” cümlesini $V_3$'te elle değerlendirin. Doğru mudur? $\{0, 1\}$ kümesinde doğru mudur?
3. Birden fazla elemanı olan her sonlu geçişken $M$ için neden $1 \in M$ olur?
:::
