---
title: Kategoriler ve değişmeli diyagramlar
source: content/F6-category-theory/01-categories/02-cat-definition.md
source_hash: "d40ba044"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cat-opening, dört kitabın oklarının ortak olarak taşıdığı üç olguyu buldu: okların bileşkesi alınabilir, bileşke birleşmelidir ve her nesnenin bir birimi vardır. Bu kısım üç olguyu bir tanıma dönüştürür ve tanımı önceki kitapların kategorileri üzerinde kontrol eder.

## Tanım

::: definition def:cat-category (Kategori)
Bir $\mathcal{C}$ **kategori**si (category) aşağıdaki verilerden oluşur.

1. Elemanları $\mathcal{C}$'nin *nesneleri* olan bir $\operatorname{ob} \mathcal{C}$ sınıfı.
2. Her $X$ ve $Y$ nesne çifti için, elemanları $X$'ten $Y$'ye giden **morfizma**lar (morphism) olan bir $\mathcal{C}(X, Y)$ kümesi. $f \in \mathcal{C}(X, Y)$ için $f \colon X \to Y$ yazarız ve $X$'e $f$'nin *kaynağı*, $Y$'ye $f$'nin *hedefi* deriz.
3. Her $X$, $Y$ ve $Z$ nesne üçlüsü için, $f \colon X \to Y$ ve $g \colon Y \to Z$ ikilisini bir $g \circ f \colon X \to Z$ morfizmasına götüren bir *bileşke*.
4. Her $X$ nesnesi için bir $1_X \colon X \to X$ morfizması, yani $X$'in **birim morfizma**sı (identity morphism).

Bu veriler iki aksiyomu sağlar.

1. Birleşme: her $f \colon W \to X$, $g \colon X \to Y$ ve $h \colon Y \to Z$ için $h \circ (g \circ f) = (h \circ g) \circ f$.
2. Birim: her $f \colon X \to Y$ için $1_Y \circ f = f$ ve $f \circ 1_X = f$.

Ayrıca her morfizmanın bir kaynağı ve bir hedefi olsun diye, farklı $(X, Y)$ ikilileri için $\mathcal{C}(X, Y)$ kümelerinin ayrık olmasını isteriz.
:::

::: lean def:cat-category
:::

$\mathcal{C}(X, Y)$ kümesi, $X$'ten $Y$'ye **hom-kümesi**dir (hom-set). Birçok kitap onu $\operatorname{Hom}(X, Y)$ diye yazar ve kategori açık değilse onun adını alt indis olarak ekler. Morfizmalara *ok* da denir. Bu bölümdeki kategorilerin çoğunda morfizmalar bir tür dönüşümdür. Nesnelerin sınıfı, bütün kümelerin sınıfı gibi, bir küme olamayacak kadar büyük olabilir. @sec:cat-size bu noktaya geri döner.

$g \circ f$ bileşkesi yalnızca $f$'nin hedefi $g$'nin kaynağı olduğunda tanımlıdır. Fonksiyonlardaki gibi “$f$'ten sonra $g$” diye okunur: önce $f$, sonra $g$. $g \circ f$ için $gf$ de yazarız. Mathlib ters sırayı yazar: onun `f ≫ g` ifadesi bizim $g \circ f$ ifademizdir.

## Değişmeli diyagramlar

Aksiyomlar morfizmalar arasındaki denklemlerdir ve bu tür denklemleri en iyi resimler gösterir. Diyagram, nesnelerin nokta, morfizmaların da aralarındaki ok olarak çizildiği bir resimdir.

::: definition def:cat-commutative-diagram (Değişmeli diyagram) {lean="none: this library has only the commutative square, not a commutative diagram of any shape"}
Bir kategorideki diyagram, nesnelerden ve aralarındaki morfizmalardan oluşan, nokta ve ok olarak çizilen bir kümedir. **Değişmeli diyagram** (commutative diagram), aynı başlangıç ve aynı bitişe sahip herhangi iki ok yolunun bileşkesinin aynı olduğu bir diyagramdır.
:::

Bir diyagram değişmeli diyagramsa diyagramın *değişmeli olduğunu* söyleriz. $f \colon X \to Y$, $g \colon Y \to Z$ ve $h \colon X \to Z$ içeren bir üçgen, $h = g \circ f$ olduğunda değişmelidir. $f \colon A \to B$, $g \colon B \to D$, $u \colon A \to C$ ve $v \colon C \to D$ içeren bir kare, $g \circ f = v \circ u$ olduğunda değişmelidir. Bir nesnedeki sıfır uzunluklu yol onun birimidir. Bu yüzden değişmeli bir diyagramdaki bir $e \colon X \to X$ ilmeği, ilmeğin dışarıda tutulduğu söylenmedikçe $1_X$ olmalıdır.

@fig:cat-axioms iki aksiyomu değişmeli diyagramlar olarak çiziyor. Sol panelde $W$'den $Z$'ye iki bileşke üzerinden giden yollar, birleşme kuralının iki tarafıdır. Aksiyom, bütün diyagramın değişmeli olduğunu söyler. Sağ panelde her üçgenin bir kenarında bir birim vardır.

::: figure fig:cat-axioms {fig=f6-cat-axioms width=0.95}
Bir kategorinin aksiyomları değişmeli diyagramlar olarak. Solda: birleşme, $h \circ (g \circ f) = (h \circ g) \circ f$; kıvrık oklar $g \circ f$ ve $h \circ g$'dir, uzun ok ortak değerdir. Sağda: $1_Y \circ f = f$ ve $f \circ 1_X = f$ birim kuralları. Program iki ve üç elemanlı kümeler arasındaki bütün fonksiyonlar için iki kuralı da kontrol eder.
:::

Birleşmenin yararlı bir sonucu vardır: $n$ morfizmanın bileşkesi için parantez gerekmez. İspat, bir grubun $n$ elemanının çarpımı için yapılan tümevarımın aynısıdır (A3), çünkü yalnızca birleşme kuralını kullanır. Bu yüzden $h \circ g \circ f$ ve $f_n \circ \dots \circ f_1$ yazarız.

## Önceki kitapların kategorileri

Aşağıdakilerin her biri bir kategoridir. Hepsinde bileşke fonksiyonların bileşkesi, birim ise birim fonksiyondur. İki aksiyom bu durumda fonksiyonlar için geçerli oldukları için geçerlidir (F1). İspat gerektiren tek şey, iki morfizmanın bileşkesinin yine bir morfizma olması ve birim fonksiyonun bir morfizma olmasıdır.

::: example ex:cat-concrete (Yapılı kümelerin kategorileri)
1. $\mathsf{Set}$: nesneler bütün kümelerdir, $X$'ten $Y$'ye morfizmalar $X \to Y$ fonksiyonlarıdır.
2. $\mathsf{Grp}$: gruplar ve grup homomorfizmaları. Homomorfizmaların bileşkesi bir homomorfizmadır, çünkü $g(f(ab)) = g(f(a) f(b)) = g(f(a)) g(f(b))$.
3. $\mathsf{Ab}$: değişmeli gruplar ve grup homomorfizmaları.
4. $\mathsf{Ring}$: $1$'li halkalar ve $1$'i $1$'e götüren halka homomorfizmaları (A4). $\mathsf{CRing}$: değişmeli halkalar ve halka homomorfizmaları.
5. $\mathsf{Vect}_K$: bir $K$ cismi üzerindeki vektör uzayları ve $K$-doğrusal dönüşümler (A1). Daha genel olarak $\mathsf{Mod}_R$: bir $R$ halkası üzerindeki modüller ve modül homomorfizmaları (A4).
6. $\mathsf{Top}$: topolojik uzaylar ve sürekli dönüşümler. Sürekli dönüşümlerin bileşkesi süreklidir, çünkü $(g \circ f)^{-1}(U) = f^{-1}(g^{-1}(U))$ (G1).
7. $\mathsf{Pos}$: kısmi sıralı kümeler ve monoton dönüşümler, yani $x \le y$ olduğunda her zaman $f(x) \le f(y)$ olan $f$ dönüşümleri.
8. $\mathsf{Mon}$: monoidler ve çarpımı koruyup $1$'i $1$'e götüren monoid homomorfizmaları.
:::

@def:cat-category tanımındaki ayrıklık koşulu küçük bir noktayı gizler. $\mathsf{Set}$ içinde $\mathbb{Z}$'den $\mathbb{Z}$'ye giden $x \mapsto x^2$ fonksiyonu ile $\mathbb{Z}$'den $\mathbb{N}$'ye giden $x \mapsto x^2$ fonksiyonunun değerleri aynıdır. Hedefleri farklı olduğu için bunlar farklı morfizmalardır. Yani $\mathsf{Set}$'in bir morfizması, hedefiyle birlikte bir fonksiyondur. F1 hedefi zaten fonksiyonun bir parçası yapmıştı, bu yüzden uygulamada bir şey değişmez.

::: pitfall pit:cat-same-underlying (Aynı dönüşüm iki morfizma olabilir)
Bir morfizma kaynağını ve hedefini taşır, yapılı kümelerin bir kategorisinde ise yapıyı da taşır. $\mathbb{R}$'nin birim fonksiyonu, $\mathsf{Top}$ içinde olağan topolojili $\mathbb{R}$'den aşikâr topolojili $\mathbb{R}$'ye giden bir morfizmadır. Bu, $1_{\mathbb{R}}$ birim morfizmasından farklı bir morfizmadır ve $\mathsf{Top}$ içinde tersi yoktur, çünkü geri dönen birim fonksiyon sürekli değildir.
:::

Bir nesnenin birimini aksiyomlar belirler, bu yüzden madde 4'teki veriler gerçek bir seçim değildir.

::: proposition prop:cat-identity-unique (Birimler tektir)
$X$ bir kategorinin nesnesi olsun. $e \colon X \to X$ ve $e' \colon X \to X$ ikisi de birim kurallarını sağlıyorsa $e = e'$ olur.
:::

::: proof
İkisinin bileşkesini alın: $e'$ bir birim olduğu için $e' \circ e = e$, $e$ bir birim olduğu için $e' \circ e = e'$. Demek ki $e = e'$.
:::

::: lean prop:cat-identity-unique
:::

Bu, bir grubun tek bir birimi olduğunun ispatıdır ve yalnızca okları kullanır. Bu kitapta her kategoride aynı anda geçerli olan ilk ispattır.

## Aksiyomları makineyle kontrol etmek

Sonlu bir kategori bir tabloyla verilebilir. Nesneleri $0, \dots, n - 1$, morfizmaları $0, \dots, m - 1$ diye numaralandırın. Kaynağı, hedefi ve birimleri listeler olarak, bileşkeyi de uçların uyuşmadığı yerde boş eleman bulunan $m \times m$ bir tablo olarak saklayın. `fincat` paketi bir kategoriyi bu biçimde saklar ve aksiyomları her durumu deneyerek kontrol eder.

::: algorithm alg:cat-check (Sonlu bir kategorinin aksiyomlarını kontrol edin)
1. her kaynağın ve hedefin bir nesne olduğunu ve $x$'in biriminin $x$'ten $x$'e gittiğini kontrol edin
2. her $(g, f)$ morfizma ikilisi için
3. | $g \circ f$'nin ancak ve ancak $f$'nin hedefi $g$'nin kaynağı ise tanımlı olduğunu kontrol edin
4. | tanımlıysa $g \circ f$'nin $f$'nin kaynağından $g$'nin hedefine gittiğini kontrol edin
5. her $f \colon x \to y$ morfizması için $1_y \circ f = f$ ve $f \circ 1_x = f$ eşitliklerini kontrol edin
6. bileşke yapılabilen her $(h, g, f)$ üçlüsü için $h \circ (g \circ f) = (h \circ g) \circ f$ eşitliğini kontrol edin
:::

::: lean alg:cat-check
:::

```go file=examples/F6/fincat/fincat.go region=check
for _, f := range append(append([]int{}, c.Src...), c.Tgt...) {
    if f < 0 || f >= c.Objects {
        return errors.New("fincat: a morphism has no object as its source or target")
    }
}
for x, i := range c.Id { // the identity of x goes from x to x
    if c.Src[i] != x || c.Tgt[i] != x {
        return fmt.Errorf("fincat: the identity of %d does not go from %d to %d", x, x, x)
    }
}
for g := 0; g < m; g++ { // composites exist exactly for matching ends
    for f := 0; f < m; f++ {
        h := c.Comp[g][f]
        if c.Tgt[f] != c.Src[g] {
            if h != None {
                return fmt.Errorf("fincat: %s ∘ %s is defined, but the ends do not match", c.Name(g), c.Name(f))
            }
            continue
        }
        if h < 0 || h >= m || c.Src[h] != c.Src[f] || c.Tgt[h] != c.Tgt[g] {
            return fmt.Errorf("fincat: %s ∘ %s has the wrong source or target", c.Name(g), c.Name(f))
        }
    }
}
for f := 0; f < m; f++ { // identity laws
    if c.Comp[c.Id[c.Tgt[f]]][f] != f || c.Comp[f][c.Id[c.Src[f]]] != f {
        return fmt.Errorf("fincat: an identity law fails at %s", c.Name(f))
    }
}
for h := 0; h < m; h++ { // associativity: h ∘ (g ∘ f) = (h ∘ g) ∘ f
    for g := 0; g < m; g++ {
        if c.Tgt[g] != c.Src[h] {
            continue
        }
        for f := 0; f < m; f++ {
            if c.Tgt[f] != c.Src[g] {
                continue
            }
            if c.Comp[h][c.Comp[g][f]] != c.Comp[c.Comp[h][g]][f] {
                return fmt.Errorf("fincat: associativity fails at %s, %s, %s", c.Name(h), c.Name(g), c.Name(f))
            }
        }
    }
}
```

$m$ morfizma olduğunda son adım en çok $m^3$ test yapar. Bu sayı, sonraki kısmın küçük kategorileri için hızlıdır. Program ilk hatayı bildirir. `TestNotACategory` testi ona iki bozuk tablo verir. Birincisinde $0 \le 1 \le 2$ bağıntısında $0 \le 2$ eksiktir, bu yüzden bir bileşke yoktur. İkincisinde $1_1 \circ u$ değeri $v$ yapılmıştır ve kontrol, $u$'da bir birim kuralının bozulduğunu bildirir.

::: check chk:cat-definition
1. $\mathsf{Grp}$ içinde $\mathbb{Z}/3$'ün birim morfizması nedir ve neden bir homomorfizmadır?
2. Bir üçgenin $f \colon X \to Y$, $g \colon Y \to X$ ve üçüncü kenarında $1_X$ var. Üçgen ne zaman değişmeli olur?
3. $\mathbb{R}$'den $\{0\}$'a giden sabit dönüşüm ile $\mathbb{R}$'den $\{0, 1\}$'e giden ve değeri $0$ olan sabit dönüşüm, $\mathsf{Set}$'in aynı morfizması mıdır?
:::
