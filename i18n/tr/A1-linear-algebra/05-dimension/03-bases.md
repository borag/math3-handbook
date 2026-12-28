---
title: Tabanlar
source: content/A1-linear-algebra/05-dimension/03-bases.md
source_hash: "c7d1894c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geren bir liste uzayın her vektörüne ulaşır. Doğrusal bağımsız bir listede fazladan vektör yoktur. İki özelliği de taşıyan liste bir tabandır ve tüm uzayı anlatan en küçük listedir.

::: definition def:basis (Taban)
Bir $V$ vektör uzayının **taban**ı (basis), $V$'nin vektörlerinden oluşan, doğrusal bağımsız olan ve $V$'yi geren bir $\mathbf{v}_1, \dots, \mathbf{v}_n$ listesidir.
:::

Vektörlerin sırası tanım için önemli değildir, ama tabanı bir liste olarak tutarız, çünkü @sec:coordinate-vectors kısmındaki koordinatlar sıraya bağlıdır. Yalnızca sıfır vektöründen oluşan $\{\mathbf{0}\}$ uzayının tabanı boş listedir: boş liste bağımsızdır ve germesi $\{\mathbf{0}\}$'dır.

::: definition def:standard-basis (Standart taban)
$\mathbb{R}^n$'nin **standart taban**ı (standard basis), $\mathbf{e}_1, \dots, \mathbf{e}_n$ listesidir. Burada $\mathbf{e}_i$ vektörünün $i$. yerinde 1, öbür yerlerinde 0 vardır.
:::

::: lean def:standard-basis
:::

$\mathbf{e}_i$ vektörleri $I_n$ birim matrisinin sütunlarıdır. $x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n$ bileşimi $(x_1, \dots, x_n)$ vektörüdür. Bu yüzden bileşim yalnızca bütün $x_i$ sayıları 0 olduğunda $\mathbf{0}$ olur ve $\mathbb{R}^n$'nin her vektörü böyle bir bileşimdir. Demek ki liste bir tabandır. Aynısı her $\mathbb{F}$ cismi üzerinde $\mathbb{F}^n$ için de geçerlidir.

::: example ex:bases (Bölüm 4'ün uzaylarının tabanları)
1. $1, x, \dots, x^n$ tek terimlileri $\mathcal{P}_n$'nin tabanıdır. $\mathcal{P}_n$'nin tanımı gereğince onu gerer ve @ex:independent-polynomials bunların bağımsız olduğunu gösterir.
2. $(i, j)$ yerinde 1, öbür yerlerde 0 olan $mn$ tane $E_{ij}$ matrisi $\mathbb{R}^{m \times n}$'nin tabanıdır. $\sum c_{ij}E_{ij}$ bileşimi, elemanları $c_{ij}$ olan matristir.
3. $\mathbb{R}^3$ içindeki $x + y + z = 0$ düzlemi, $\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$ matrisinin sıfır uzayıdır. Temel çözümleri $(-1, 1, 0)$ ve $(-1, 0, 1)$ düzlemin tabanıdır.
4. Tersinir bir matrisin $(1, 2)$ ve $(3, 4)$ sütunları $\mathbb{R}^2$'nin tabanıdır. $(1, 0)$ ve $(1, 1)$ de öyledir. Bir uzayın birçok tabanı vardır.
:::

Örnek 3, genel bir olgunun özel bir durumudur. $A\mathbf{x} = \mathbf{0}$ denkleminin temel çözümleri, @sec:homogeneous kısmında gösterildiği gibi $N(A)$'yı gerer. Bunlar aynı zamanda bağımsızdır: $x_j$ serbest değişkeninin temel çözümünün $j$. yerinde 1, öbür serbest değişkenlerin yerlerinde 0 vardır. Bu yüzden temel çözümlerin bir bileşiminde $x_j$ yerinde, $x_j$'nin temel çözümünün ağırlığı bulunur ve bileşim yalnızca bütün ağırlıklar 0 olduğunda $\mathbf{0}$ olur. Demek ki temel çözümler $N(A)$'nın tabanıdır.

Tanımın iki yarısı, $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ bileşimleri hakkında farklı şeyler söyler. Germe, her vektörün böyle bir bileşim olduğunu söyler. Bağımsızlık, bileşimin tek olduğunu söyler.

::: proposition prop:unique-combination (Her vektör için tek bir bileşim)
$\mathbf{v}_1, \dots, \mathbf{v}_n$ listesi ancak ve ancak $V$'nin her $\mathbf{x}$ vektörü tek bir $c_1, \dots, c_n$ ağırlık listesi için $\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ bileşimi olduğunda $V$'nin bir tabanıdır.
:::

::: proof
Liste bir taban olsun. Liste $V$'yi gerdiği için her $\mathbf{x}$ bir bileşimdir. $\mathbf{x} = \sum c_i\mathbf{v}_i = \sum d_i\mathbf{v}_i$ ise çıkarma $\sum (c_i - d_i)\mathbf{v}_i = \mathbf{0}$ verir ve bağımsızlık her $i$ için $c_i = d_i$ verir. Tersine, her $\mathbf{x}$ tek bir biçimde bir bileşimse liste $V$'yi gerer. $\mathbf{x} = \mathbf{0}$ için tek biçim aşikâr bileşimdir, bu yüzden liste bağımsızdır.
:::

::: lean prop:unique-combination
:::

## Sonlu tabanlı uzaylar

Sonlu ve geren bir listesi bulunmayan vektör uzayları da vardır. Bütün polinomların $\mathcal{P}$ uzayının böyle bir listesi yoktur: @ex:exchange-uses örneğinin 3. maddesi, hiçbir $n$ polinomun $\mathcal{P}$'yi germediğini gösterdi. Sonlu ve geren bir listesi olan uzayların bir adı vardır.

::: definition def:finite-dimensional (Sonlu boyutlu uzay)
Sonlu bir vektör listesi $V$'yi geriyorsa $V$ vektör uzayına **sonlu boyutlu** (finite-dimensional) denir. Aksi hâlde $V$ sonsuz boyutludur.
:::

::: lean def:finite-dimensional
:::

$\mathbb{R}^n$, $\mathcal{P}_n$ ve $\mathbb{R}^{m \times n}$ uzayları sonlu boyutludur. $\mathcal{P}$ ve $\mathcal{F}(\mathbb{R})$ uzayları sonsuz boyutludur. $\mathcal{F}(\mathbb{R})$ için, $n$ fonksiyonun onu gerdiğini varsayın. $1, x, \dots, x^n$ biçimindeki $n + 1$ tek terimli, bu $n$ fonksiyonun germesinde yer alan bağımsız fonksiyonlardır ve bu, değişim lemmasıyla çelişir. Bu kitap hemen her zaman sonlu boyutlu uzaylarda çalışır. Sonraki teorem her birine iki yolla bir taban verir.

::: theorem thm:basis-exists (Tabanlar vardır)
$V$ sonlu boyutlu bir vektör uzayı olsun.

1. $V$'yi geren her sonlu liste, $V$'nin bir tabanını içerir.
2. $V$'nin vektörlerinden oluşan her doğrusal bağımsız liste, $V$'nin bir tabanına tamamlanabilir.
:::

::: proof
1\. madde için $\mathbf{w}_1, \dots, \mathbf{w}_n$ listesi $V$'yi gersin. Listeyi sırayla gezin. $\mathbf{w}_j$ kendinden önce tutulan vektörlerin germesinde değilse tutun, içindeyse atın. Her adımda tutulan vektörler @prop:add-vector gereğince bağımsızdır. Atılan vektör tutulan vektörlerin bir bileşimidir, bu yüzden @eq:span-extra gereğince tutulan vektörler, şimdiye kadar görülen bütün vektörlerle aynı uzayı gerer. Sonunda tutulan vektörler bağımsızdır ve $V$'yi gerer.

2\. madde için $\mathbf{u}_1, \dots, \mathbf{u}_m$ bağımsız olsun ve $\mathbf{w}_1, \dots, \mathbf{w}_n$ listesi $V$'yi gersin. $\mathbf{u}_1, \dots, \mathbf{u}_m, \mathbf{w}_1, \dots, \mathbf{w}_n$ listesi $V$'yi gerer. Buna 1. maddenin yöntemini uygulayın. @prop:independence-criterion gereğince hiçbir $\mathbf{u}_j$, $\mathbf{u}_1, \dots, \mathbf{u}_{j-1}$ vektörlerinin germesinde değildir, bu yüzden bütün $\mathbf{u}_j$ vektörleri tutulur. Sonuç, $\mathbf{u}_1, \dots, \mathbf{u}_m$ ile başlayan bir tabandır.
:::

::: lean thm:basis-exists
:::

Değişim lemması bağımsız listeleri sınırlar: $n$ vektör $V$'yi gerdiğinde $V$'deki her bağımsız listenin en çok $n$ vektörü vardır. Buradan, sonlu boyutlu bir uzayın her alt uzayının sonlu boyutlu olduğu çıkar. Bunu görmek için $W$ alt uzayındaki bağımsız bir listeye, germesinin dışında $W$'nin bir vektörü kaldıkça böyle bir vektör ekleyin. @prop:add-vector gereğince liste bağımsız kalır ve değişim lemması gereğince bu süreç en çok $n$ adımdan sonra, $W$'yi geren bir listeyle durur.

## Yok etme ile tabanlar

$\mathbb{R}^m$ içinde @thm:basis-exists teoreminin ispatı bir hesaba dönüşür. $\mathbf{w}_1, \dots, \mathbf{w}_n$ vektörlerini bir $A$ matrisinin sütunları olarak yazın. O zaman $\mathbf{w}_j$ vektörlerinin germesi $C(A)$ sütun uzayıdır ve “$\mathbf{w}_j$, kendinden önceki sütunların germesinde mi?” sorusunun cevabı $A$'nın basamak biçimindedir.

::: algorithm alg:pivot-columns-basis (Bir sütun uzayının tabanı)
1. $A$'yı indirgenmiş basamak biçimi $R$'ye indirgeyin
2. $j_1 < \dots < j_r$, $R$'nin pivot sütunları olsun
3. $A$'nın $j_1, \dots, j_r$ sütunlarını döndürün
:::

Algoritma $A$'nın sütunlarını döndürür, $R$'nin değil. Satır işlemleri sütun uzayını değiştirir ama @thm:row-operations-preserve gereğince sıfır uzayını değiştirmez. $N(A) = N(R)$ içindeki bir $\mathbf{c}$ vektörü, aynı ağırlıklarla hem $A$'nın hem $R$'nin sütunları arasındaki bir bağımlılıktır. Yani $A$'nın sütunları arasındaki bağımlılıklar, $R$'nin sütunları arasındaki bağımlılıklarla aynıdır. $R$'de pivot sütunlar birbirinden farklı standart vektörlerdir, bu yüzden bağımsızdır ve öbür her sütun, solundaki pivot sütunların bir bileşimidir. Aynısı $A$'nın sütunları için de geçerlidir, bu yüzden $A$'nın pivot sütunları $C(A)$'nın tabanıdır. Bu, ispatın 1. maddesindeki yöntemdir ve bütün adımlar tek bir yok etme ile yapılmıştır.

@ex:four-columns-independence içindeki matris için pivot sütunlar 1 ve 3'tür. Böylece $(1, 2, 1)$ ve $(0, 1, 2)$, sütun uzayının, yani $\mathbb{R}^3$ içindeki bir düzlemin tabanıdır. Go fonksiyonu `PivotColumns`, pivotları bulmak için @sec:row-reduction kısmındaki `RREF` fonksiyonunu kullanır, sonra $A$'nın bu sütunlarını kopyalar.

```go file=examples/A1/rref/basis.go region=pivotcols
_, pivots := RREF(a, tol) // only the places of the pivots are needed
basis := make([][]float64, len(pivots))
for k, j := range pivots {
    col := make([]float64, len(a))
    for i := range a {
        col[i] = a[i][j] // column j of a itself, not of rref(a)
    }
    basis[k] = col
}
return pivots, basis
```

Teoremin 2. maddesi de aynı biçimde bir hesaba dönüşür. Bağımsız vektörleri öne, standart tabanı onların arkasına koyun ve pivot sütunları tutun.

::: algorithm alg:extend-basis (Bir tabana tamamlama)
1. $A$, sütunları $\mathbf{u}_1, \dots, \mathbf{u}_k, \mathbf{e}_1, \dots, \mathbf{e}_m$ olan $m \times (k + m)$ matrisi olsun
2. $A$'nın, @alg:pivot-columns-basis ile bulunan pivot sütunlarını döndürün
:::

$\mathbf{e}_i$ vektörleri $\mathbb{R}^m$'yi gerdiği için $A$'nın sütunları da $\mathbb{R}^m$'yi gerer, bu yüzden pivot sütunlar $\mathbb{R}^m$'nin tabanıdır. $\mathbf{u}_j$ vektörleri bağımsızdır, bu yüzden hiçbiri solundaki sütunların bir bileşimi değildir ve her biri bir pivot sütundur.

```go file=examples/A1/rref/basis.go region=extend
k := len(vs)
a := make(Matrix, m) // the columns v_1, ..., v_k, e_1, ..., e_m
for i := 0; i < m; i++ {
    a[i] = make([]float64, k+m)
    for j, v := range vs {
        a[i][j] = v[i]
    }
    a[i][k+i] = 1
}
_, basis := PivotColumns(a, tol)
return basis
```

::: example ex:extend-run ($\mathbb{R}^3$'ün iki vektörünü bir tabana tamamlamak)
$\mathbf{u}_1 = (1, 1, 0)$ ve $\mathbf{u}_2 = (0, 1, 1)$ vektörlerini $\mathbb{R}^3$'ün bir tabanına tamamlayın. Sütunları $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ olan matris üzerinde yok etme şunu verir:
$$ \begin{bmatrix} 1 & 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & 0 & 1 & -1 \\ 0 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & -1 & 1 \end{bmatrix} . $$
Pivot sütunlar 1, 2 ve 3'tür, bu yüzden taban $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_1$'dir. @ex:exchange-run içindeki değişim ise $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_3$ vermişti. İkisi de $\mathbf{u}_1, \mathbf{u}_2$ listesini tamamlayan $\mathbb{R}^3$ tabanlarıdır.
:::

Bu kitabın Lean kütüphanesi bir tabanı metindeki gibi tanımlar: geren, bağımsız bir `v : Fin n → V` listesi. Böyle her listenin bir Mathlib `Basis` nesnesi verdiğini gösterir. @prop:unique-combination önermesini bu listeler için ispatlar. @thm:basis-exists teoremini, Mathlib aracılığıyla, herhangi bir vektör uzayındaki vektör kümeleri için ispatlar: geren her küme, bağımsız ve geren bir küme içerir ve her bağımsız küme böyle bir kümenin içinde yer alır.

::: lean def:basis
:::

::: check chk:bases
1. $(1, 2)$, $(2, 4)$ listesi $\mathbb{R}^2$'nin tabanı mı? $(1, 2)$, $(2, 1)$, $(1, 1)$ listesi taban mı?
2. $\mathbb{R}^3$ içindeki $x - 2y + z = 0$ düzleminin bir tabanını bulun.
3. Gerçek sayıların bütün $(a_1, a_2, \dots)$ dizilerinin uzayı sonlu boyutlu mudur?
:::
