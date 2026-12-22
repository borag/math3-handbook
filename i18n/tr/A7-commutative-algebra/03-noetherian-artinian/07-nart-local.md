---
title: "Yerel Artin halkaları"
source: content/A7-commutative-algebra/03-noetherian-artinian/07-nart-local.md
source_hash: "5e014760"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yapı teoremi, Artin halkalarının incelenmesini yerel duruma indirger. A6 yerel halkaları tanımladı (A6, @def:flen-local-ring); burada ele aldığımız duruma bir ad veriyoruz.

::: definition def:nart-artinian-local (Yerel Artin halkası)
Hem Artin halkası hem yerel olan bir halkaya **yerel Artin halkası** (Artinian local ring) denir. Maksimal ideali $\mathfrak{m}$ ve kalan sınıfı cismi $k = A/\mathfrak{m}$ olmak üzere onu $(A, \mathfrak{m}, k)$ ile yazarız.
:::

::: lean def:nart-artinian-local
:::

Bir yerel Artin halkasında @prop:nart-primes-maximal gereğince $\mathfrak{m}$ biricik asaldır. Demek ki $\mathfrak{m}$ nilradikaldir, $\mathfrak{m}$'nin her elemanı nilpotenttir ve $\mathfrak{m}$'nin dışındaki her eleman tersinirdir.

::: proposition prop:nart-local-length (Bir yerel Artin halkasının uzunluğu)
$(A, \mathfrak{m}, k)$ bir yerel Artin halkası olsun. O zaman bir $n$ için $\mathfrak{m}^n = 0$ olur, her $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ sonlu boyutlu bir $k$-vektör uzayıdır ve
$$ \ell(A) = \sum_{i = 0}^{n - 1} \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1} . $$ {#eq:nart-local-length}
:::

::: proof
@cor:nart-artinian-radical, $r = 1$ ile $\mathfrak{m}^n = 0$ verir. @lem:nart-chain-length ispatını $\mathfrak{m}_1 = \dots = \mathfrak{m}_n = \mathfrak{m}$'ye uygulayın. $A \supseteq \mathfrak{m} \supseteq \dots \supseteq \mathfrak{m}^n = 0$ zincirinin çarpanları $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ uzaylarıdır ve $A$ Artin halkası olduğundan bunlar sonlu boyutludur. Boyutu $d$ olan bir $k$-vektör uzayının $A$-modülü olarak uzunluğu $d$'dir, çünkü $A$-alt modülleri alt uzaylarıdır. Uzunluk zincir boyunca toplanır (A6, @thm:flen-length-additive).
:::

::: lean prop:nart-local-length
:::

::: example ex:nart-local-small (Küçük yerel Artin halkaları)
1. $k[x]/(x^n)$ için $\mathfrak{m} = (x)$'tir, $i < n$ için her $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$'in boyutu $1$'dir ve uzunluk $n$'dir. İdealleri bir zincir oluşturur (@exr:nart-chain).
2. $\mathbb{Z}/p^n$ için $\mathfrak{m} = (p)$'dir, kalan sınıfı cismi $\mathbb{F}_p$'dir ve uzunluk $n$'dir.
3. $k[x, y]/(x, y)^2$ için $\mathfrak{m} = (x, y)$ ve $\mathfrak{m}^2 = 0$'dır, uzunluk $1 + 2 = 3$'tür. $\mathfrak{m}^2 = 0$ olduğundan $\mathfrak{m}$'nin her alt uzayı bir idealdir. Demek ki $k$ sonsuz olduğunda $(ax + by)$ doğruları sonsuz sayıda ideal verir (@exr:nart-square-zero).
4. $k[x, y]/(x^2, y) \cong k[x]/(x^2)$'nin uzunluğu $2$'dir.
:::

3 ve 4 numaralı halkalar düzlemde kalın noktalardır: yalnız bir noktaları, yani orijin, ve onun çevresinde biraz fazladan yerleri vardır. $\mathfrak{m}/\mathfrak{m}^2$'nin duali, noktanın kalın olduğu yönlerin uzayıdır. 3 numaralı halka her yönde, 4 numaralı halka ise yalnızca $x$-ekseni boyunca kalındır (@fig:nart-fat-points).

::: figure fig:nart-fat-points {fig=a7-nart-fat-points width=0.95}
Orijinde iki kalın nokta. $k[x, y]/(x, y)^2$ için $\mathfrak{m}/\mathfrak{m}^2$ uzayının tabanı $x, y$'dir ve nokta her yönde kalındır. $k[x, y]/(x^2, y)$ için tabanı $x$'tir ve nokta yalnızca $x$-ekseni boyunca kalındır.
:::

::: example ex:nart-length-four (Uzunluğu $4$ olan bir halka)
$A = k[x, y]/(x^2, xy, y^3)$, @fig:nart-staircase ile gösterilen halka olsun. $x$ ve $y$ nilpotent olduğundan biricik asalı $\mathfrak{m} = (x, y)$'dir. Burada $\mathfrak{m}/\mathfrak{m}^2$'nin tabanı $x, y$'dir. $x^2 = xy = 0$ olduğundan $\mathfrak{m}^2/\mathfrak{m}^3$ uzayının tabanı $y^2$'dir ve $\mathfrak{m}^3 = 0$ olur. Demek ki $\ell(A) = 1 + 2 + 1 = 4$ olur. Bu aynı zamanda idealin dışındaki tek terimlilerin sayısıdır; bu tek terimliler $A$'nın bir tabanını oluşturur (A4, @prop:noeth-standard-basis).
:::

::: algorithm alg:nart-length (Tek terimli bir ideal için $k[x_1, \dots, x_n]/I$'nın uzunluğu)
Girdi: $k[x_1, \dots, x_n]$'nin bir $I$ has idealini üreten tek terimlilerin üs vektörleri. Çıktı: $\ell(k[x_1, \dots, x_n]/I)$ ya da bunun sonsuz olduğu yanıtı.

1. Her $i$ için, $x_i^{b_i}$ üreteçler arasında olacak biçimde en küçük $b_i$'yi bulun. Bir $x_i$'nin böyle bir kuvveti yoksa uzunluk sonsuzdur.
2. Bütün $i$'ler için $a_i < b_i$ olan ve hiçbir üretecin bölmediği $x^a$ tek terimlilerini sayın.
:::

```go file=examples/A7/artinian/artinian.go region=length
bound := make([]int, n) // x_i^bound[i] is the least power of x_i in I
for _, g := range gens {
    for i := 0; i < n; i++ {
        pure := g[i] > 0
        for j := 0; j < n; j++ {
            pure = pure && (j == i || g[j] == 0)
        }
        if pure && (bound[i] == 0 || g[i] < bound[i]) {
            bound[i] = g[i]
        }
    }
}
total := 1
for _, b := range bound {
    if b == 0 {
        return 0, false // no power of this variable lies in I
    }
    total *= b
}
count := 0
m := make([]int, n)
for c := 0; c < total; c++ { // every monomial with m[i] < bound[i]
    for i, r := 0, c; i < n; i++ {
        m[i], r = r%bound[i], r/bound[i]
    }
    standard := true
    for _, g := range gens {
        divides := true
        for i := 0; i < n; i++ {
            divides = divides && g[i] <= m[i]
        }
        standard = standard && !divides
    }
    if standard {
        count++
    }
}
```

Bu sayı bir uzunluktur, çünkü halka yereldir ve kalan sınıfı cismi $k$'dir. Her $x_i$'nin $I$ içinde bir kuvveti olduğunda biricik asal $(x_1, \dots, x_n)$'dir ve aşağıdaki @prop:nart-finite-algebra, $\ell = \dim_k$ verir. Testler $(x^2, xy, y^3)$ için $4$, $(x, y)^2$ için $3$ ve $(x^3, y^4)$ için $12$ bulur. $(x^2, xy)$ için, gömülü noktalı doğruda olduğu gibi, sonsuz uzunluk bildirirler.

## Bir cisim üzerinde sonlu cebirler

::: proposition prop:nart-finite-algebra (Bir cisim üzerinde sonlu cebirler)
$A$, bir $k$ cismi üzerinde sonlu boyutlu bir $k$-cebiri olsun. O zaman $A$ Artin halkasıdır ve maksimal idealleri $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ olmak üzere
$$ \dim_k A = \sum_{i = 1}^{r} \ell(A_{\mathfrak{m}_i}) \, [A/\mathfrak{m}_i : k] . $$ {#eq:nart-finite-algebra}
Özel olarak $r \le \dim_k A$ olur.
:::

::: lean prop:nart-finite-algebra
:::

Birinci iddia A4, @prop:noeth-artinian-examples önermesidir. Formül için, @thm:nart-structure $A$'yı, kalan sınıfı cisimleri $A/\mathfrak{m}_i$ olan $A_{\mathfrak{m}_i}$ yerel halkalarına ayırır. $A_{\mathfrak{m}_i}$'nin bir bileşim serisinin, her biri $A/\mathfrak{m}_i$'nin bir kopyası olan $\ell(A_{\mathfrak{m}_i})$ çarpanı vardır. Ayrıntılar @exr:nart-finite-algebra alıştırmasındadır.

$\mathbb{Q}[x]/(x^4 - 1)$ için formül $4 = 1 \cdot 1 + 1 \cdot 1 + 1 \cdot 2$ olur. @ex:nart-spec-eight örneğindeki halka için $8 = 3 \cdot 1 + 1 \cdot 1 + 2 \cdot 2$ olur. Bunlar @fig:nart-spec-artinian içindeki uzunluklardır.

Son sonuç, bölümün koşullarını yan yana koyar (@fig:nart-map).

::: corollary cor:nart-discrete (Artin halkaları ve spektrumları)
Bir $A$ Noether halkası için aşağıdakiler denktir.

1. $A$ bir Artin halkasıdır.
2. $A$'nın sonlu sayıda asal ideali vardır ve bunların hepsi maksimaldir.
3. $\operatorname{Spec} A$ sonlu ve ayrıktır.
:::

::: proof
@prop:nart-primes-maximal ve @prop:nart-finite-maximal gereğince 1. madde 2. maddeyi verir. @cor:nart-artinian-radical sonrasındaki argüman gereğince 2. madde 3. maddeyi verir. 3. madde geçerliyse her $\mathfrak{p}$ noktası kapalıdır, dolayısıyla @eq:prsp-closure-point gereğince $V(\mathfrak{p}) = \{\mathfrak{p}\}$ olur. Hiçbir asal $\mathfrak{p}$'yi kesin olarak içermez, dolayısıyla $\mathfrak{p}$ maksimaldir. O zaman @thm:nart-akizuki 1. maddeyi verir.
:::

::: lean cor:nart-discrete
:::

::: figure fig:nart-map {fig=a7-nart-map width=0.95}
Bölümün koşulları. Akizuki teoremi gereğince bir Artin halkası, boyutu $0$ olan bir Noether halkasıyla aynı şeydir. @lem:nart-chain-length ile bu, sonlu uzunluklu bir halkadır ve yapı teoremi gereğince yerel Artin halkalarının sonlu bir çarpımıdır.
:::

Noether koşulu olmadan 3. madde 1. maddeyi vermez: $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$'nin spektrumu tek bir noktadan oluşur. Spektrum nilpotentleri de görmez; onları yerel halkaların uzunlukları ölçer.

::: check chk:nart-local
1. $A = k[x, y]/(x^2, y^2)$ için $\ell(A)$'yı ve $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$'lerin boyutlarını bulun.
2. $\mathbb{F}_2[x, y]/(x, y)^2$'nin kaç ideali vardır?
3. Boyutu $3$ olan bir $\mathbb{Q}$-cebirinin, kalan sınıfı cismi $\mathbb{Q}(\sqrt[3]{2})$ olan bir maksimal ideali vardır. Bu halka ne olabilir?
:::
