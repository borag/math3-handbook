---
title: Yazabileceğiniz küçük kategoriler
source: content/F6-category-theory/01-categories/03-cat-small.md
source_hash: "c85ee9e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:cat-definition içindeki kategorilerde, belli türden her dönüşüm için bir morfizma vardır. Bu yüzden nesneleri yapılı kümelerdir. Bu kısım bakışı tersine çevirir. Tek bir grup, tek bir kısmi sıralama ya da tek bir cisim bir kategori verir. Bu kategorilerde nesnelerin elemanları olması gerekmez ve morfizmalar dönüşüm olmak zorunda değildir. Bu kategoriler baştan sona yazılabilecek kadar küçüktür ve bütün kitabın test örnekleridir.

## Monoidler ve gruplar

Monoid, terslerin istenmediği bir gruptur. Tanımı burada sabitliyoruz.

::: definition def:cat-monoid (Monoid)
Birleşmeli bir $M \times M \to M$ çarpımı ve her $m \in M$ için $1 m = m = m 1$ koşulunu sağlayan bir $1 \in M$ elemanı bulunan bir $M$ kümesine **monoid** denir. Bir $\varphi \colon M \to N$ monoid homomorfizması $\varphi(mn) = \varphi(m) \varphi(n)$ ve $\varphi(1) = 1$ koşullarını sağlar.
:::

::: lean def:cat-monoid
:::

$(\mathbb{N}, +, 0)$ ve $(\mathbb{Z}, \cdot, 1)$ monoid örnekleridir. Başka örnekler şunlardır: bir alfabe üzerindeki kelimeler (birleştirme işlemiyle ve $1$ olarak boş kelimeyle), bir kümenin $X \to X$ dönüşümleri (bileşke işlemiyle) ve bir cisim üzerindeki $n \times n$ matrisler (matris çarpımıyla). Her grup bir monoiddir.

Monoid, tek nesneli bir kategoridir. İki tanımı karşılaştırın. Tek nesnesi $*$ olan bir kategorinin tek bir hom-kümesi $\mathcal{C}(*, *)$ vardır, herhangi iki morfizmasının bileşkesi alınabilir, bileşke birleşmelidir ve $1_*$ bir birimdir. Bu bir monoiddir. Tersine, bir monoid bu yolla bir kategori verir.

::: example ex:cat-monoid-category (Bir monoidin kategorisi)
$M$ bir monoid olsun. $\mathsf{B}M$ kategorisinin tek nesnesi $*$, hom-kümesi $\mathsf{B}M(*, *) = M$, bileşkesi $g \circ f = gf$ ve birimi $1_* = 1$ olur. Kategori aksiyomları, monoid aksiyomlarının kendisidir. Örneğin:

1. $\mathsf{B}(\mathbb{N}, +)$ kategorisinde her $n \in \mathbb{N}$ için bir $n$ morfizması vardır ve $m \circ n = m + n$ olur.
2. $\mathsf{B}(\mathbb{Z}/3)$ kategorisinin üç morfizması vardır ve @fig:cat-monoid içinde çizilmiştir.
3. Bir $X$ kümesi için $X \to X$ dönüşümleri $\mathsf{Set}(X, X)$ monoidini oluşturur. Bunun kategorisi $\mathsf{B}\,\mathsf{Set}(X, X)$, $\mathsf{Set}$ kategorisinin $X$ nesnesini ve onun kendisine giden morfizmalarını tutar, geri kalan her şeyi unutur.
:::

::: figure fig:cat-monoid {fig=f6-cat-monoid width=0.8}
$\mathbb{Z}/3$ grubu, tek nesneli bir kategori olarak. Solda: $*$ nesnesi ve her eleman için bir ilmek; $0$ ilmeği birimdir. Sağda: bileşke tablosu; $g$ satırı ile $f$ sütunundaki eleman $g \circ f = g + f$ değeridir. Program, tabloda birleşme ve birim kurallarını ve her ilmeğin bir tersi olduğunu kontrol eder.
:::

$\mathsf{B}M$ kategorisinde nesne hiçbir bilgi taşımaz, oklar ise elemanlardır. Monoidler arasındaki bir $M \to N$ homomorfizması, kategorileri arasında bileşkeyi ve birimleri koruyan bir dönüşümdür. Bölüm 2 böyle bir dönüşüme funktör der.

`fincat` paketi, $0, \dots, n - 1$ elemanlı bir monoidin tablosundan $\mathsf{B}M$ kategorisini kurar. İş @alg:cat-check içinde yapılır: tablo, ancak ve ancak bir monoid ise bir kategoridir.

::: algorithm alg:cat-monoid (Sonlu bir monoidin kategorisi)
1. bir nesne yapın ve $M$'nin her $a$ elemanı için nesneden kendisine giden bir $a$ morfizması yapın
2. birimi $M$'nin $e$ birimi olarak alın
3. $g \circ f$ bileşkesini tablodaki $g f$ çarpımı olarak alın
4. aksiyomları, tablonun bir monoid olduğunu kontrol eden @alg:cat-check algoritmasıyla kontrol edin
:::

::: lean alg:cat-monoid
:::

```go file=examples/F6/fincat/fincat.go region=monoid
n := len(table)
c := &Cat{Objects: 1, Id: []int{e}, Src: make([]int, n), Tgt: make([]int, n), Comp: make([][]int, n)}
for g := 0; g < n; g++ {
    c.Comp[g] = append([]int{}, table[g]...)
}
```

Bu kontrolle paket monoidleri de sayar. `Monoids` fonksiyonu, $0$ birim olmak üzere $\{0, \dots, n - 1\}$ üzerindeki her tabloyu dener, birleşmeli olanları tutar ve diğer elemanların yeniden adlandırılması altında her sınıftan bir tablo tutar. $1$, $2$ ve $3$ mertebesinde sırasıyla $1$, $2$ ve $7$ monoid bulur. $2$ mertebesindeki iki monoid, $\mathbb{Z}/2$ grubu ve çarpma altında $\{1, 0\}$ monoididir.

## Ön sıralamalar

İkinci tür küçük kategoride iki nesne arasında en çok bir ok vardır.

::: definition def:cat-preorder (Ön sıralama)
Bir $P$ kümesi üzerinde **ön sıralama** (preorder), yansımalı ve geçişken bir $\le$ bağıntısıdır. Kısmi sıralama, ayrıca ters simetrik olan bir ön sıralamadır (F1).
:::

::: lean def:cat-preorder
:::

$\mathbb{Z}$ üzerindeki “böler” bağıntısı bir ön sıralamadır ama kısmi sıralama değildir, çünkü $2$ sayısı $-2$ sayısını böler ve $-2$ sayısı $2$ sayısını böler. $\mathbb{C}$ üzerindeki $|x| \le |y|$ bağıntısı başka bir örnektir.

::: example ex:cat-preorder-category (Bir ön sıralamanın kategorisi)
$(P, \le)$ bir ön sıralama olsun. Kategorisinin nesneleri $P$'nin elemanlarıdır ve $x \to y$ morfizması ancak ve ancak $x \le y$ ise vardır. $x \le y$ ile $y \le z$ bileşkesi $x \le z$ olur ve geçişkenlik sayesinde vardır. $x$'in birimi $x \le x$ olur ve yansımalılık sayesinde vardır. İki nesne arasında en çok bir morfizma bulunduğundan, uçları aynı olan herhangi iki morfizma eşittir. Bu yüzden aksiyomlar sağlanır.
:::

Örneğin son cümlesi bir adı hak ediyor. İki nesne arasında en çok bir morfizması olan kategoriye *ince* denir.

::: proposition prop:cat-thin (İnce kategoriler ön sıralamalardır)
$\mathcal{C}$, nesneleri bir $P$ kümesi oluşturan ince bir kategori olsun. $\mathcal{C}(X, Y)$ boş değilse $X \le Y$ yazalım. O zaman $\le$, $P$ üzerinde bir ön sıralamadır ve $\mathcal{C}$ bu ön sıralamanın kategorisidir.
:::

::: proof
$1_X$ birimi $X \le X$ verir. $X \le Y$ ve $Y \le Z$ ise bir $X \to Y$ morfizması ile bir $Y \to Z$ morfizmasının bileşkesi bir $X \to Z$ morfizmasıdır, yani $X \le Z$ olur. $\mathcal{C}$ ince olduğundan, $X \le Y$ olan her çift için bir $X \to Y$ morfizması vardır, diğer çiftler için yoktur. Bu, ön sıralamanın kategorisidir.
:::

::: lean prop:cat-thin
:::

İnce bir kategoride her diyagram değişmelidir, çünkü uçları aynı olan iki yolun bileşkelerinin uçları da aynıdır. Bu yüzden bir kısmi sıralamadaki diyagramlar yalnızca hangi okların var olduğunu söyler. @fig:cat-opening içindeki (d) panelinde yalnızca varlığın önemli olmasının nedeni budur.

::: example ex:cat-divisors (12'nin bölenleri)
$12$ sayısının $1, 2, 3, 4, 6, 12$ bölenleri, bölünebilirlik sıralamasıyla $6$ nesneli bir kategori oluşturur. $d$ sayısının $e$ sayısını böldüğü her çift için bir $d \to e$ morfizması vardır. Bunları hedefe göre sayın: $e$ nesnesine gelen morfizma sayısı $e$'nin bölen sayısı kadardır, bu da $1 + 2 + 2 + 3 + 4 + 6 = 18$ morfizma verir. Bunların $6$ tanesi birim, $7$ tanesi Hasse diyagramının ayrıtları ve $5$ tanesi iki ya da daha fazla ayrıtın bileşkesidir (@fig:cat-divisors).
:::

::: figure fig:cat-divisors {fig=f6-cat-divisors width=0.5}
Bölünebilirlik altında $12$'nin bölenleri, bir kategori olarak. Düz oklar Hasse diyagramının $7$ ayrıtıdır, soluk kesikli oklar bir düzeyi atlayan $5$ bileşkedir. $6$ birim çizilmemiştir. Program okları bölünebilirlikten bulur ve $6$, $18$, $7$ ve $5$ sayılarını kontrol eder.
:::

Önceki kitaplardan iki ön sıralama daha aynı biçimde birer kategoridir.

1. Bir $X$ topolojik uzayının açık kümeleri, kapsama ile sıralandığında bir $\mathcal{O}(X)$ kategorisi oluşturur. $U \to V$ morfizması ancak ve ancak $U \subseteq V$ ise vardır.
2. $S_3$'ün alt grupları, kapsama ile sıralandığında $6$ nesneli bir kategori oluşturur: aşikâr grup, $2$ mertebesindeki üç alt grup, $A_3$ grubu ve $S_3$. Kaynağa göre sayılırsa $6 + 6 + 2 + 1 = 15$ morfizması vardır.

Paket, sonlu bir ön sıralamanın kategorisini bağıntıdan kurar ve yansımalılık ya da geçişkenlik bozulursa bunu bildirir.

::: algorithm alg:cat-poset (Sonlu bir ön sıralamanın kategorisi)
1. $x \le y$ olan her $(x, y)$ ikilisi için $x$'ten $y$'ye bir morfizma yapın
2. her $x$ için birimi $x \le x$ morfizması olarak alın ya da $\le$ yansımalı değilse bunu bildirin
3. $x \le y$ ve $y \le z$ olan her morfizma çifti için
4. | bileşkeyi $x \le z$ morfizması olarak alın ya da $\le$ geçişken değilse bunu bildirin
:::

::: lean alg:cat-poset
:::

```go file=examples/F6/fincat/fincat.go region=poset
c := &Cat{Objects: n, Id: make([]int, n)}
index := map[[2]int]int{}
for x := 0; x < n; x++ {
    for y := 0; y < n; y++ {
        if leq(x, y) {
            index[[2]int{x, y}] = len(c.Src)
            c.Src = append(c.Src, x)
            c.Tgt = append(c.Tgt, y)
            c.Names = append(c.Names, fmt.Sprintf("%d≤%d", x, y))
        }
    }
}
for x := 0; x < n; x++ {
    i, ok := index[[2]int{x, x}]
    if !ok {
        return nil, fmt.Errorf("fincat: the relation is not reflexive at %d", x)
    }
    c.Id[x] = i
}
m := len(c.Src)
c.Comp = make([][]int, m)
for g := 0; g < m; g++ {
    c.Comp[g] = make([]int, m)
    for f := 0; f < m; f++ {
        c.Comp[g][f] = None
        if c.Tgt[f] == c.Src[g] {
            h, ok := index[[2]int{c.Src[f], c.Tgt[g]}]
            if !ok {
                return nil, fmt.Errorf("fincat: the relation is not transitive at %d, %d, %d", c.Src[f], c.Tgt[f], c.Tgt[g])
            }
            c.Comp[g][f] = h
        }
    }
}
```

`TestDivisorsOf12` testi bunu $12$'nin bölenleri üzerinde çalıştırır ve $6$ nesne ile $18$ morfizma bulur.

## Matrisler

Üçüncü örnek, vektör uzayları kaldırılmış doğrusal cebirdir.

::: definition def:cat-matrices (Matrisler kategorisi)
$K$ bir cisim olsun. $\mathrm{Mat}_K$ **matrisler kategorisi** (category of matrices), nesneleri $0, 1, 2, \dots$ doğal sayıları olan kategoridir. Bir $A \colon m \to n$ morfizması, $K$ üzerinde $n \times m$ boyutlu bir matristir. $A \colon m \to n$ ile $B \colon n \to p$ morfizmalarının bileşkesi $BA$ çarpımıdır ve $n$ nesnesinin birimi $I_n$ birim matrisidir.
:::

::: lean def:cat-matrices
:::

Aksiyomlar, matris çarpımının birleşmeliliği ve $I_n A = A = A I_m$ eşitliğidir (A1). Boyutların sırası, bir $A \colon m \to n$ matrisi $K^m \to K^n$ sütunları üzerinde etki edecek biçimde seçilmiştir ve $B \circ A$ bileşkesi bu sırayla $BA$ çarpımıdır. Her boyutta $0$ satırlı ya da $0$ sütunlu tek bir matris vardır: boş matris. Bu yüzden $0$ nesnesinden her nesneye ve her nesneden $0$ nesnesine tek bir morfizma gider. $\mathrm{Mat}_K$ kategorisinde nesneler uzay değil sayıdır, morfizmalar da dönüşüm değil sayı tablolarıdır. Bölüm 3, $\mathrm{Mat}_K$ ile $K$ üzerindeki sonlu boyutlu uzaylar kategorisinin, kategorilerin görebildiği her özellikte aynı olduğunu gösterir.

## Ayrık ve sonlu kategoriler

Monoidin öbür ucunda, olabildiğince az morfizması olan bir kategori vardır.

::: definition def:cat-discrete (Ayrık kategori)
Tek morfizmaları birimler olan kategoriye **ayrık kategori** (discrete category) denir. Her $S$ kümesi, nesneleri $S$ olan ve hom-kümeleri $x$'ten $x$'e $\{1_x\}$, $x$'ten $y \neq x$'e $\varnothing$ olan ayrık kategoriyi verir.
:::

::: lean def:cat-discrete
:::

Ayrık kategori, eşitlik ön sıralamasının kategorisidir. En küçük örneklerin adları vardır ve @fig:cat-finite bunları çizer.

::: example ex:cat-finite (Dört sonlu kategori)
1. $\mathsf{1}$: bir nesne ve onun birimi. Tek nesneli ayrık kategoridir ve aynı zamanda tek elemanlı monoidin $\mathsf{B}$ kategorisidir.
2. $\mathsf{2}$: $0$ ve $1$ nesneleri ve birimlerden başka bir $0 \to 1$ morfizması. $0 < 1$ sıralamasının kategorisidir ve $3$ morfizması vardır.
3. $\mathsf{3}$: $0 < 1 < 2$ sıralamasının kategorisi. $3$ birimi, $a \colon 0 \to 1$ ve $b \colon 1 \to 2$ morfizmaları ve bunların $b \circ a \colon 0 \to 2$ bileşkesi vardır, yani $6$ morfizması vardır.
4. Paralel çift: $0$ ve $1$ nesneleri, iki birim ve iki $u, v \colon 0 \to 1$ morfizması. $4$ morfizması vardır ve ince değildir.
:::

::: figure fig:cat-finite {fig=f6-cat-finite width=0.95}
$\mathsf{1}$, $\mathsf{2}$, $\mathsf{3}$ kategorileri ve paralel çift. Birimler çizilmemiştir. $\mathsf{3}$ içinde kıvrık ok $b \circ a$ bileşkesidir. Program okları bileşke altında kapatır, birimleri ekler ve $1$, $3$, $6$ ve $4$ morfizma sayar.
:::

Bu kategoriler önemsenmeyecek kadar küçük görünür ama birer şekil olurlar. Bir $\mathcal{C}$ kategorisinin bir morfizması, $\mathcal{C}$ içindeki bir $\mathsf{2}$ resmiyle aynı şeydir ve uçları aynı olan bir morfizma çifti, paralel çiftin bir resmidir. Bölüm 5 limitleri, bu tür şekiller üzerindeki limitler olarak tanımlar.

::: pitfall pit:cat-draw-the-composites (Bir resim kategorinin tamamı değildir)
Bir kategorinin çizimi bazı okları gösterir, gerisini bileşkeye bırakır. $\mathsf{3}$ kategorisinin yalnızca $a$ ve $b$ ile çizimi, $b \circ a$ bileşkesinin var olduğunu söyler ve o da $\mathsf{3}$'ün bir morfizmasıdır. Morfizmaları sayarken birimleri ve her bileşkeyi ekleyin. Bir monoidin nesnesinde çizilen bir ilmek, onun bütün kuvvetlerini üretir. $\mathsf{B}(\mathbb{N}, +)$ kategorisinde tek $1$ ilmeği bütün $n$ morfizmalarını verir.
:::

::: check chk:cat-small
1. $8$'in bölenlerinin kategorisinin kaç morfizması vardır?
2. $\mathrm{Mat}_{\mathbb{R}}$ kategorisinde $2$ nesnesinden $0$ nesnesine kaç morfizma vardır ve $3 \times 2$ boyutlu bir matrisin kaynağı ve hedefi nedir?
3. $x \le y$ ve $y \le x$ olan iki elemanlı bir ön sıralamanın kategorisi $\mathsf{2}$ ile aynı mıdır?
4. $\mathsf{B}(\{1, 0\}, \cdot)$ kategorisinin bileşke tablosunu yazın.
:::
