---
title: Sadık ve tam funktörler
source: content/F6-category-theory/02-functors/03-fnt-full-faithful.md
source_hash: "767ef4c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F \colon \mathcal{C} \to \mathcal{D}$ funktörü, her $X$ ve $Y$ nesne çifti için hom-kümelerinin bir dönüşümünü verir:
$$ \mathcal{C}(X, Y) \to \mathcal{D}(F(X), F(Y)) , \qquad f \mapsto F(f) . $$
Bir funktör iki morfizmayı tek morfizmaya göndererek morfizma kaybedebilir. Görüntü nesneler arasındaki morfizmaların yalnızca bir kısmına ulaşarak da bazılarını kaçırabilir. Her nesne çifti için bir tane olan bu hom-kümesi dönüşümleri ikisini de ölçer.

## Tanımlar

::: definition def:fnt-full-faithful (Sadık, tam ve tam sadık)
$F \colon \mathcal{C} \to \mathcal{D}$ funktörüne

1. her $\mathcal{C}(X, Y) \to \mathcal{D}(F(X), F(Y))$ dönüşümü birebir ise **sadık funktör** (faithful functor);
2. bu dönüşümlerin her biri örten ise **tam funktör** (full functor);
3. bu dönüşümlerin her biri birebir örten ise **tam sadık funktör** (fully faithful functor) denir.
:::

::: lean def:fnt-full-faithful
:::

Koşullar hom-kümelerinin dönüşümleri üzerindedir ve her seferinde tek bir nesne çiftine bakılır. Sadık bir funktör iki farklı nesneyi tek bir nesneye gönderebilir. Tam bir funktör de nesneleri kaçırabilir. Bu yüzden sadık bir funktörün, $\mathcal{C}$'nin bütün morfizmaları üzerinde birebir olması gerekmez.

::: example ex:fnt-full-faithful (Sadık ve tam)
1. $\mathsf{Grp} \to \mathsf{Set}$, $\mathsf{Ring} \to \mathsf{Set}$ ve $\mathsf{Top} \to \mathsf{Set}$ unutkan funktörleri sadıktır: uçları aynı ve alttaki dönüşümleri aynı olan iki homomorfizma ya da iki sürekli dönüşüm eşittir. Bu funktörler tam değildir. $0$ ile $1$'in yerlerini değiştiren $\mathbb{Z}/2 \to \mathbb{Z}/2$ dönüşümü bir homomorfizma değildir. Aşikâr topolojili $\{0, 1\}$'den ayrık topolojili $\{0, 1\}$'e giden birim dönüşüm sürekli değildir.
2. $\mathsf{Ab} \to \mathsf{Grp}$ içerme funktörü tam sadıktır. Değişmeli gruplar arasındaki bir homomorfizma $\mathsf{Ab}$'nin bir morfizmasıdır, çünkü $\mathsf{Ab}$ tam alt kategoridir. Her tam alt kategorinin içerme funktörü tam sadıktır.
3. $\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$ sadık değildir. $[0, 1]$'in birim dönüşümü ile değeri $0$ olan sabit dönüşüm, $[0, 1] \to [0, 1]$ olarak farklı iki dönüşümdür. Aralığın tek bir yol bileşeni vardır, bu yüzden ikisi de tek noktalı bir kümenin birim dönüşümüne gider.
4. $\mathsf{Set} \to \mathsf{Vect}_K$ serbest funktörü sadıktır ama tam değildir. Tabanların farklı dönüşümleri farklı doğrusal dönüşümler verir. Ancak boş olmayan bir $S$ kümesi için $K^{(S)} \to K^{(S)}$ sıfır dönüşümü bir görüntü değildir, çünkü kümeler arasındaki bir dönüşümün görüntüsü her taban vektörünü bir taban vektörüne gönderir.
:::

Örneğin ilk maddesinin bir adı vardır, çünkü birçok kategori böyle bir funktörle birlikte gelir.

::: definition def:fnt-concrete (Somut kategori)
Bir $\mathcal{C}$ kategorisi ile bir $U \colon \mathcal{C} \to \mathsf{Set}$ sadık funktöründen oluşan ikiliye **somut kategori** (concrete category) denir.
:::

::: lean def:fnt-concrete
:::

Somut bir kategoride $X$'ten $Y$'ye giden morfizmalar, $U$ aracılığıyla, $U(X)$'ten $U(Y)$'ye giden dönüşümlerin bir kısmıdır. Bu, Bölüm 1'deki “yapılı kümeler” ifadesini kesinleştirir (@ex:cat-concrete). @exr:cat-freyd-outline alıştırmasının madde 2'sindeki yapıya göre her küçük kategori somuttur. Freyd, noktalı uzayların homotopi kategorisinin somut olmadığını ispatlamıştır [@freyd1970].

## Matrisler ve vektör uzayları

Bölüm 1'deki $\mathrm{Mat}_K$ kategorisinin nesneleri $n \ge 0$ sayılarıdır. Morfizmaları da $n$'den $m$'ye giden, $K$ üzerindeki $m \times n$ matrislerdir (@def:cat-matrices). Bir matris sütun vektörlerine etki eder ve bu etki $\mathsf{Vect}_K$ kategorisine giden bir funktördür.

::: proposition prop:fnt-mat-vect (Matrisler doğrusal dönüşümlerdir)
$n$'yi $K^n$'ye, $m \times n$ boyutlu bir $A$ matrisini de $K^n$'den $K^m$'ye giden $x \mapsto Ax$ doğrusal dönüşümüne gönderen kural, tam sadık bir $\mathrm{Mat}_K \to \mathsf{Vect}_K$ funktörüdür.
:::

::: proof
Birim matris birim dönüşümü verir ve $(BA)x = B(Ax)$ olur, bu yüzden kural bir funktördür. Bir $T \colon K^n \to K^m$ doğrusal dönüşümü, tek bir $A$ matrisi için $x \mapsto Ax$ biçimindedir: sütunları $T(e_1), \dots, T(e_n)$ olan matris (A1, @thm:matrix-of-map; ispatı her $K$ cismi üzerinde geçerlidir). Böylece hom-kümelerinin her dönüşümü birebir örtendir.
:::

::: lean prop:fnt-mat-vect
:::

Bu funktör kategorilerin bir izomorfizması değildir. Derecesi $n$'den küçük polinomlar gibi, boyutu $n$ olup $K^n$ olmayan bir uzay hiçbir nesnenin görüntüsü değildir. Ama sonlu boyutlu her uzay bir görüntüye izomorftur ve Bölüm 3 bunun $\mathrm{Mat}_K$ ile sonlu boyutlu uzayları denk yapmaya yettiğini gösterir.

## Hom-kümelerini saymak

Sonlu kategoriler için tanım, her nesne çiftinde yapılan bir testtir: $x \to y$ morfizmalarının görüntülerini toplayın ve bunların sayısını $x \to y$ ile $F(x) \to F(y)$ morfizmalarının sayılarıyla karşılaştırın.

::: algorithm alg:fnt-full-faithful (Bir funktör sadık mı? Tam mı?)
1. $\mathcal{C}$'nin her $x, y$ nesne çifti için
2. | $I$, $f \colon x \to y$ için $F(f)$ morfizmalarının kümesi olsun
3. | $x \to y$ olan iki morfizmanın görüntüsü aynıysa, $F$ sadık değildir
4. | $I$'nın eleman sayısı $\mathcal{D}(F(x), F(y))$'nin eleman sayısından azsa, $F$ tam değildir
:::

::: lean alg:fnt-full-faithful
:::

```go file=examples/F6/functors/functors.go region=faithful
for x := 0; x < C.Objects; x++ {
    for y := 0; y < C.Objects; y++ {
        image := map[int]bool{}
        for _, f := range C.Hom(x, y) {
            if image[F.Mor[f]] {
                faithful = false // two morphisms x → y with the same image
            }
            image[F.Mor[f]] = true
        }
        if len(image) < len(D.Hom(F.Ob[x], F.Ob[y])) {
            full = false // a morphism F(x) → F(y) that is not an image
        }
    }
}
```

`TestFullFaithful` testi iki küçük durumu kontrol eder. İki paralel oku da $0 \to 1$ okuna gönderen, paralel çiftten $\mathsf{2}$'ye giden funktör tamdır ama sadık değildir. Oku iki paralel oktan birine gönderen, $\mathsf{2}$'den paralel çifte giden funktör ise sadıktır ama tam değildir.

::: check chk:fnt-full-faithful
1. $\mathsf{Ring} \to \mathsf{Ab}$ unutkan funktörü sadık mıdır? Tam mıdır?
2. İki ön sıralamanın kategorileri arasındaki bir funktör her zaman sadıktır. Neden?
3. $\mathsf{Grp} \to \mathsf{Ab}$ değişmelileştirme funktörü sadık mıdır?
:::
