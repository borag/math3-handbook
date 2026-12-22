---
title: Bir resmi sıkıştırmak
source: content/A1-linear-algebra/13-svd/07-image-compression.md
source_hash: "ce5f6888"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$m \times n$ piksellik gri bir resim, 0 (siyah) ile 255 (beyaz) arasındaki sayılardan oluşan $m \times n$ boyutlu bir matristir. Bu kısım böyle bir resmi tekil değer ayrışımıyla sıkıştırır ve Eckart ile Young teoreminin vaat ettiğini ölçer.

Deneme resmi, çizgili bir tarlanın üzerinde bir ev, bir ağaç ve güneşten oluşan $128 \times 128$ boyutunda bir çizimdir. Bir formülle üretilir, böylece onu hiçbir şey indirmeden yeniden kurabilirsiniz. Satırlar yukarıdan aşağıya doğru gider ve $i$ ile $j$ 0'dan başlayarak sayar. Gökyüzü aşağıya doğru koyulaşır, tarla yumuşak bir tepe gibi yükselir ve sonraki her kural öncekilerin üzerine boyar:

```go file=examples/A1/svd/svd_test.go region=pixel
v := 150 + 70*i/90 // sky
if (i-26)*(i-26)+(j-98)*(j-98) <= 13*13 {
    v = 250 // sun
}
if h := 88 - j*(127-j)/512; i >= h { // field
    v = 70 + (i-h)/2
    if (i/3)%2 == 0 {
        v += 18
    }
}
if 60 <= i && i < 100 && 14 <= j && j < 56 {
    v = 205 // wall
}
if 34 <= i && i < 60 && abs(2*j-69) <= 2*(i-34)+4 {
    v = 55 // roof
}
if 76 <= i && i < 100 && 28 <= j && j < 38 {
    v = 35 // door
}
if 68 <= i && i < 80 && 42 <= j && j < 51 {
    v = 120 // window
}
if 74 <= i && i < 104 && 98 <= j && j < 104 {
    v = 45 // trunk
}
if (i-62)*(i-62)+(j-101)*(j-101) <= 17*17 { // crown
    v = 75
    if (i*7+j*3)%5 == 0 {
        v += 30
    }
}
return float64(v)
```

Paket resmi `testdata/picture.pgm` dosyasında, ikili PGM biçiminde saklar. Bir PGM dosyası, kısa bir metin başlığından (`P5`, genişlik, yükseklik ve en büyük değer 255) ve ardından satır satır her piksel için bir bayttan oluşur. `compress.go` içindeki `ReadPGM` ve `WritePGM` fonksiyonları onu okur ve yazar. Birçok resim görüntüleyici de onu gösterir.

Rankı $k$ olan yaklaşım, @thm:eckart-young içindeki $A_k$ kısmi toplamıdır. Bunun için yalnızca $U$ ile $V$ matrislerinin ilk $k$ sütunu ve ilk $k$ tekil değer gerekir:

```go file=examples/A1/svd/compress.go region=compress
m, n := len(u), len(v)
b := zeros(m, n)
for t := 0; t < k && t < len(sigma); t++ {
    for i := 0; i < m; i++ { // add σ_t u_t v_t^T, one row at a time
        c := sigma[t] * u[i][t]
        for j := 0; j < n; j++ {
            b[i][j] += c * v[j][t]
        }
    }
}
return b
```

Test, resmin tekil değer ayrışımını, $k = 1, 5, 20, 50$ için yaklaşımları ve bunların her iki normdaki hatalarını hesaplar. Ayrıca @thm:eckart-young teoreminin spektral kısmını da kontrol eder: ikinci bir tekil değer ayrışımı ile hesaplanan $A - A_k$ matrisinin spektral normu $\sigma_{k+1}$'e eşit olmalıdır.

```go file=examples/A1/svd/svd_test.go region=picture
u, sigma, v, sweeps := SVD(a)
rank := 0
for _, s := range sigma {
    if s > 1e-10*sigma[0] {
        rank++
    }
}
total := 0.0 // the squared Frobenius norm of a
for _, s := range sigma {
    total += s * s
}
t.Logf("%d sweeps, rank %d, sigma1 = %.1f", sweeps, rank, sigma[0])
for _, k := range []int{1, 5, 20, 50} {
    b := Compress(u, sigma, v, k)
    e := zeros(128, 128) // the error a - b
    frob := 0.0
    for i := range a {
        for j := range a[i] {
            e[i][j] = a[i][j] - b[i][j]
            frob += e[i][j] * e[i][j]
        }
    }
    _, se, _, _ := SVD(e) // se[0] is the spectral norm of the error
    t.Logf("k = %2d: spectral %.4f, Frobenius %.4f, numbers stored %5d",
        k, se[0]/sigma[0], math.Sqrt(frob/total), k*(128+128+1))
    // Eckart-Young: the spectral error is sigma_{k+1}.
    if !near(se[0], sigma[k], 1e-9*sigma[0]) {
        t.Fatalf("k = %d: error %g, sigma_{k+1} = %g", k, se[0], sigma[k])
    }
}
```

Program 13 tarama yapar ve rankı 66 olarak bulur: resimde gökyüzünde ve çizgilerde çok sayıda tekrarlanan satır ve sütun vardır, bu yüzden rankı tam rankın altındadır. En büyük tekil değer $\sigma_1 = 18710.6$'dır ve $\lVert A \rVert_F = 19429.1$'e yakındır, çünkü ilk parça ortalama parlaklığı taşır: $\sigma_1^2$, $\lVert A \rVert_F^2$'nin $\%93$'üdür. Çıktı aşağıdadır; $A_k$, $k(m + n + 1)$ sayı olarak saklanır:

| $k$ | spektral hata $\sigma_{k+1}/\sigma_1$ | Frobenius hatası | saklanan sayılar | $128^2$'nin payı |
|---|---|---|---|---|
| 1 | 0.1628 | 0.2694 | 257 | $\%1.6$ |
| 5 | 0.0534 | 0.1053 | 1285 | $\%7.8$ |
| 20 | 0.0129 | 0.0421 | 5140 | $\%31.4$ |
| 50 | 0.0034 | 0.0069 | 12850 | $\%78.4$ |

@fig:compression-ranks içindeki resim, yaklaşımları gösteriyor. $k = 1$ için yalnızca satırların ve sütunların parlaklık örüntüsü kalır; bu, tek bir $\mathbf{u}_1\mathbf{v}_1^{\mathsf T}$ çarpımından oluşan bir toplamdır. $k = 5$ için ev ve güneş görünür; kenarları boyunca hata çizgileri vardır. $k = 20$ için resim aslına yakındır. Geriye kalan hata güneşin ve ağacın yuvarlak kenarlarında durur, çünkü birkaç satır ve sütun bunları iyi anlatamaz. Çizimden önce tüm elemanlar, @pit:low-rank-entries gereğince 0 ile 255 aralığına kırpılır.

::: figure fig:compression-ranks {fig=a1-compression-ranks width=1.0}
Deneme resmi (solda) ve rankı $k = 1, 5, 20, 50$ olan en iyi $A_k$ yaklaşımları. Bağıl spektral hatalar $0.163$, $0.053$, $0.013$ ve $0.003$'tür. Rankı 20 olan bir resim 16384 sayı yerine 5140 sayı saklar.
:::

Resimler neden iyi sıkışır? @fig:singular-value-decay içindeki resim, resmin tekil değerlerini rastgele gri değerlerden oluşan $128 \times 128$ boyutunda bir matrisin tekil değerleriyle karşılaştırır. Resmin tekil değerleri düşmeyi sürdürür: $\sigma_{21}$, $\sigma_1$'in $\%1.3$'üdür, çünkü bir resmin komşu satırları birbirine benzer. Gürültüde ise $\sigma_2$, ortalama griyi taşıyan $\sigma_1$'in yaklaşık $\%10$'udur ve ondan sonra değerler yavaş düşer: $\sigma_{51}$ hâlâ $\sigma_2$'nin yarısıdır. Gürültüyü küçük bir parça kümesi anlatamaz, bu yüzden düşük rankta hiçbir yaklaşım onun için iyi değildir.

::: figure fig:singular-value-decay {fig=a1-singular-value-decay width=0.7}
Deneme resmi ve 0 ile 255 arasında rastgele değerlerden oluşan $128 \times 128$ boyutunda bir matris (gürültü olarak etiketli) için logaritmik ölçekte $\sigma_k/\sigma_1$ tekil değerleri. Resmin rankı 66'dır, bu yüzden eğrisi orada durur. Gürültünün rankı tamdır ve değerleri yavaş azalır.
:::

::: remark rem:jpeg
JPEG biçimi tekil değer ayrışımını kullanmaz. Resmi $8 \times 8$ piksellik bloklara keser ve her bloğu, Fourier analizi cildinin konusu olan, sabit bir kosinüs tabanında yazar. Sabit bir tabanı saklamak gerekmez, oysa tekil değer ayrışımının $\mathbf{u}_i$ ve $\mathbf{v}_i$ vektörleri resimle birlikte saklanmalıdır. Tekil değer ayrışımı tek bir matris için en iyi tabanı verir; bir sonraki bölümde olduğu gibi verilerin sabit bir yapısı olmadığında tercih edilen araç odur.
:::

Büyük matrislerde tek bir tekil değer ayrışımı bile pahalıdır, yaklaşık $mn^2$ işlem gerektirir. Rastgele yöntemler ilk $k$ tekil değeri ve vektörü yaklaşık $mnk$ işlemle bulur. $A$'yı birkaç rastgele vektörle çarparlar ve çarpımlar çoğunlukla ilk sol tekil vektörlerin gerdiği uzayda yer alır [@halko2011]. @exr:svd-randomized bunu paketin `Randomized` fonksiyonuyla dener.

::: check chk:svd-picture
1. $128 \times 128$ boyutunda bir resmin rankı tamdır, yani 128'dir. $A_{10}$ kaç sayı saklar ve bu, resmin kaçta kaçıdır?
2. Bir resim her satırda aynıdır. Rankı kaçtır ve $A_1$ ne kadar iyidir?
3. Gri değerlerinin hepsi 35 ile 250 arasında olan bir resim için $\sigma_1$ neden $\lVert A \rVert_F$'nin büyük kısmını taşır?
:::
