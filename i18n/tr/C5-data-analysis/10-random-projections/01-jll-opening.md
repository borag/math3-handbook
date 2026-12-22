---
title: "Bin piksel daha az sayıya"
source: content/C5-data-analysis/10-random-projections/01-jll-opening.md
source_hash: "d1c20913"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1 rakamları, 4'e 4 piksellik her blok için bir tane olmak üzere 64 sayım olarak kullandı. Bu bölüm bit eşlemlerin kendilerini kullanır: her pikseli 0 ya da 1 olan 1024 piksellik 1797 satır. İki bit eşlem $x$ ve $y$ için $\lVert x - y \rVert^2$ uzaklık karesi, farklı oldukları piksellerin sayısıdır. 1613706 bit eşlem çiftinin tümü üzerinde bu sayı 20 ile 492 arasındadır.

Bölüm 7'deki k-ortalamalar, Bölüm 9'daki benzerlik çizgeleri ve Bölüm 5'teki en yakın komşularla sınıflandırma bütün bu uzaklıkları gerektirir. Her biri 1024 çarpmaya mal olur. Uzaklıkları koruyan ve $k$ koordinata giden bir dönüşüm her birinin maliyetini $k$'ye indirirdi.

## Rastgele dönüşümler

::: definition def:jll-random-projection (Rastgele izdüşüm)
$k$ ve $d$ pozitif tam sayılar, $G$ ise $kd$ elemanı bağımsız standart normal rastgele değişkenler olan bir $k \times d$ matris olsun. $f(x) = Gx/\sqrt{k}$ ile verilen $f : \mathbb{R}^d \to \mathbb{R}^k$ doğrusal dönüşümüne Gauss türünde bir **rastgele izdüşüm** (random projection) denir. $G$'nin elemanları, her biri $\frac12$ olasılıkla $+1$ ya da $-1$ olan bağımsız işaretlerse $f$'ye işaret izdüşümü denir.
:::

::: lean def:jll-random-projection
:::

Ad eskidir ve kesin değildir: $f$, A1'deki anlamda bir izdüşüm değildir.

@sec:jll-norm kısmı, $Gx$'in her elemanının beklenen değeri 0 ve varyansı $\lVert x \rVert^2$ olan bir normal değişken olduğunu gösterir. Dolayısıyla $\operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2$'dir. $f(x) - f(y) = f(x - y)$ olduğundan $f$ her uzaklık karesini ortalamada korur. Soru, bir oranın ve birçok oranın en kötüsünün ortalamadan ne kadar uzaklaşabileceğidir.

::: algorithm alg:jll-gaussian (Gauss türünde rastgele izdüşüm)
1. elemanları bağımsız standart normal olan bir $k \times d$ matris $G$ çekin
2. $i = 1, \dots, n$ için: $z_i \leftarrow G x_i / \sqrt{k}$
3. $z_1, \dots, z_n$ noktalarını döndürün
:::

Satır 2 $nkd$ çarpmaya mal olur; ondan sonra bütün uzaklık kareleri $n^2 d / 2$ yerine yaklaşık $n^2 k / 2$ çarpmaya mal olur. `Gaussian` fonksiyonu $G$'yi Bölüm 7'nin rastgele sayı üreteciyle çeker. `Project` fonksiyonu $1/\sqrt{k}$ çarpanını dışarıda bırakır.

```go file=examples/C5/sketch/sketch.go region=jll-gaussian
// Gaussian returns a k by d matrix of independent standard normal numbers, drawn row by row.
func Gaussian(r *cluster.Rng, k, d int) [][]float64 {
    G := make([][]float64, k)
    for i := range G {
        G[i] = make([]float64, d)
        for j := range G[i] {
            G[i][j] = r.Normal()
        }
    }
    return G
}

// Project returns the rows of X G^T, the images G x of the points x without the factor 1/sqrt(k).
func Project(X, G [][]float64) [][]float64 {
    Z := make([][]float64, len(X))
    for i, x := range X {
        Z[i] = make([]float64, len(G))
        for r, g := range G {
            s := 0.0
            for j, v := range x {
                s += g[j] * v
            }
            Z[i][r] = s
        }
    }
    return Z
}
```

## Uzaklıklar ne kadar oynar

$x_1, \dots, x_n$ noktaları ve bir $f$ dönüşümü için, $x_i \ne x_j$ olduğunda, $\lVert f(x_i) - f(x_j) \rVert^2$'nin $\lVert x_i - x_j \rVert^2$'ye oranı $r_{ij}$ olsun. $f$'nin bozulması, $\lvert r_{ij} - 1 \rvert$ sayılarının en büyüğüdür. Bozulmanın en çok $\varepsilon$ olması şu demektir:
$$ (1 - \varepsilon) \lVert x_i - x_j \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2 \le (1 + \varepsilon) \lVert x_i - x_j \rVert^2 \quad \text{şu değerlerin her biri için: } i, j . $$ {#eq:jll-keep}

@fig:jll-opening içinde, $k = 10$ için, 2000 oran 0.071 ile 3.201 arasında değişir. @fig:jll-distortion ise 1613706 çiftin tümünü ve kırk $k$ değerini kullanır.

::: figure fig:jll-distortion {fig=c5-jll-distortion width=1}
Bit eşlemlerin 1613706 çiftin tümü üzerindeki bozulması, $k$'ye karşı, logaritmik ölçekte. Çizgiler bir Gauss matrisinin (sürekli çizgi, tohum 10) ve bir işaret matrisinin (kesikli ve noktalı çizgi, tohum 11) ilk $k$ satırını kullanır. Kesikli eğri, @thm:jll-lemma teoreminin $k$ satır için verdiği $\varepsilon$'dur. Noktalı çizgi 0.5 bozulmasını, düşey çizgi $k = 360$'ı gösterir.
:::

$k = 10$ için Gauss matrisinin bozulması 2.729'dur. $k = 360$ için bütün oranlar 0.677 ile 1.388 arasındadır, yani bozulma 0.388'dir; işaret matrisi 0.360 verir. @sec:jll-lemma kısmı, 360 satırın pozitif bir olasılıkla 0.5 bozulmasını verdiğini gösterir. İki çekiliş de lemmanın kesikli eğrisinin altında kalır.

Gauss çekilişi $k = 310$'dan, işaret çekilişi ise $k = 230$'dan itibaren her oranı 0.5 ile 1.5 arasında tutar.

## Rastgele bir dönüşüme karşı temel bileşenler

Bölüm 3, $\mathbb{R}^k$'ye giden başka bir dönüşüm verir: ilk $k$ temel doğrultu üzerindeki skorlar (@def:eym-scores, @alg:eym-pca). Bu dönüşüm ortalamayı çıkarır ve ortogonal olarak izdüşürür, bu yüzden her oran en çok 1'dir. @fig:jll-pca-vs-random içindeki resim iki dönüşümü karşılaştırır.

::: figure fig:jll-pca-vs-random {fig=c5-jll-pca-vs-random width=1}
Bütün bit eşlem çiftleri üzerinde en küçük ve en büyük oran, $k$'ye karşı. Sürekli çizgiler ilk $k$ temel doğrultu üzerindeki skorları, kesikli çizgiler @fig:jll-distortion içindeki Gauss matrisinin ilk $k$ satırını kullanır.
:::

$k = 40$ için temel bileşen skorlarının oranları 0.112 ile 0.888 arasındadır ve ilk 40 doğrultu varyansın 0.748'lik payını tutar. Gauss dönüşümü 0.295 ile 2.425 arasında oranlar verir. $k = 360$ için temel bileşen skorları 0.673 ile 0.982 arasında oranlar verir; Gauss dönüşümünde bu sınırlar 0.677 ile 1.388'dir. Demek ki temel bileşenler bit eşlemlerin uzaklıklarını daha iyi korur.

Rastgele dönüşüm veri gelmeden önce çekilir, bu yüzden yeni bir nokta aynı $G$'yi kullanır. @sec:jll-lemma kısmındaki garantisi, herhangi bir boyuttaki $n$ noktadan oluşan her küme için geçerlidir. Bit eşlemler düşük boyutlu bir alt uzaya yakındır; temel bileşenler bu alt uzayı bulur, rastgele dönüşüm ise onu kullanmaz.

::: check chk:jll-opening
1. $\lVert x - y \rVert^2$ neden $x$ ve $y$ bit eşlemlerinin farklı olduğu piksellerin sayısıdır?
2. Bir doğrusal dönüşüm her vektörün uzunluğunun karesini ortalamada koruyor. Neden her uzaklığın karesini de ortalamada korur?
3. Temel bileşen skorlarının her oranı neden en çok 1'dir ve ortalamanın çıkarılması oranları neden değiştirmez?
:::
