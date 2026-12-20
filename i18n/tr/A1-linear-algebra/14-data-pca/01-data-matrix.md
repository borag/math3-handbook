---
title: Veri bir matris olarak
source: content/A1-linear-algebra/14-data-pca/01-data-matrix.md
source_hash: "bef529f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde bir veri kümesi bir tablodur. Her satır bir nesneyi, yani bir [örnek]{.idx} tanımlar; her sütun ise ölçülen bir niceliği, yani bir [özellik]{.idx} verir. İşte iris tablosundan üç satır, her türün ilk çiçeği:

| çiçek | çanak yaprak uzunluğu | çanak yaprak genişliği | taç yaprak uzunluğu | taç yaprak genişliği | tür |
| --- | --- | --- | --- | --- | --- |
| 1 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 51 | 7.0 | 3.2 | 4.7 | 1.4 | versicolor |
| 101 | 6.3 | 3.3 | 6.0 | 2.5 | virginica |

Bir satırın dört sayısı $\mathbb{R}^4$ içinde bir $\mathbf{x}_i$ vektörünü, yani dört boyutlu bir uzayda bir noktayı oluşturur. 150 nokta bir bulut oluşturur ve @fig:pca-opening bu bulutun iki özelliğin düzlemindeki gölgesini gösterir. Tür bir etikettir, sayı değildir ve PCA onu kullanmaz.

$N$ örnek ve $d$ özellik olduğunda **veri matrisi** (data matrix), $i$. satırı $\mathbf{x}_i^{\mathsf T}$ olan $N \times d$ boyutlu $X$ matrisidir. Yani $x_{ij}$ elemanı, $i$. örneğin $j$. özelliğidir. İris verisi için $N = 150$ ve $d = 4$. PCA uygulamalarında $N$ çoğu zaman $d$'den çok büyüktür, ama her zaman değil: $64 \times 64$ piksellik 100 resimden oluşan bir kümede $N = 100$ ve $d = 4096$.

## Merkezleme

Verinin [ortalama]{.idx}sı $\mathbf{m} = (\mathbf{x}_1 + \dots + \mathbf{x}_N)/N$ noktasıdır. Bu noktanın $m_j$ elemanı, $j$. sütunun ortalamasıdır. İris verisi için
$$ \mathbf{m} = (5.843,\ 3.057,\ 3.758,\ 1.199) . $$
PCA, ortalamanın nerede olduğunu değil, noktaların ortalamanın çevresinde nasıl yayıldığını inceler. Bu yüzden ilk adım ortalamayı orijine taşır.

::: definition def:centred-data (Merkezlenmiş veri)
$X$, satırları $\mathbf{x}_1^{\mathsf T}, \dots, \mathbf{x}_N^{\mathsf T}$ ve ortalaması $\mathbf{m}$ olan $N \times d$ boyutlu bir veri matrisi olsun. $i$. satırı $(\mathbf{x}_i - \mathbf{m})^{\mathsf T}$ olan $N \times d$ boyutlu $X_c$ matrisine **merkezlenmiş veri** (centred data) denir. Matris biçiminde,
$$ X_c = X - \mathbf{1}\mathbf{m}^{\mathsf T} , $$ {#eq:pca-centre}
burada $\mathbf{1}$, $\mathbb{R}^N$ içinde bütün elemanları 1 olan vektördür.
:::

::: lean def:centred-data
:::

$X_c$'nin her sütununun toplamı 0'dır, çünkü ortalamadan sapmaların toplamı 0'dır. Sembollerle, $\mathbf{1}^{\mathsf T}X_c = \mathbf{0}^{\mathsf T}$.

::: example ex:pca-five-points (Beş nokta)
Bölüm boyunca düzlemdeki $(1, 2)$, $(3, 4)$, $(4, 5)$, $(5, 8)$, $(7, 6)$ noktalarını kullanacağız. Ortalamaları $\mathbf{m} = (20/5, 25/5) = (4, 5)$ ve
$$ X = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 4 & 5 \\ 5 & 8 \\ 7 & 6 \end{bmatrix}, \qquad X_c = \begin{bmatrix} -3 & -3 \\ -1 & -1 \\ 0 & 0 \\ 1 & 3 \\ 3 & 1 \end{bmatrix} . $$
$X_c$'nin her sütununun toplamı 0'dır. Üçüncü nokta ortalamadır, bu yüzden orijine gider.
:::

@fig:centring, iris verisinin iki özelliğin düzleminde merkezlenmesini gösterir. Bulut yer değiştirir ama biçimi değişmez.

::: figure fig:centring {fig=a1-centring width=0.95}
(a) Taç yaprak uzunluğu ve çanak yaprak uzunluğu (cm) ile 150 çiçek ve içi boş bir nokta olarak ortalama noktaları $(3.758, 5.843)$. (b) Aynı çiçekler merkezlendikten sonra: ortalama orijindedir ve bulutun biçimi aynıdır.
:::

Merkezleme bir izdüşümdür. $X$'in her $\mathbf{c}$ sütunundan, ortalaması çarpı $\mathbf{1}$ çıkarılır ve $\mathbf{c}$'nin ortalaması $(\mathbf{1} \cdot \mathbf{c})/N$'dir. Yani yeni sütun $\mathbf{c} - \frac{\mathbf{1} \cdot \mathbf{c}}{\mathbf{1} \cdot \mathbf{1}}\mathbf{1}$ olur; bu, $\mathbf{c}$'nin $\mathbf{1}$'e dik olan kısmıdır. @prop:orth-projection-matrix içindeki izdüşüm matrisiyle,
$$ X_c = \Bigl(I - \tfrac1N\mathbf{1}\mathbf{1}^{\mathsf T}\Bigr)X . $$
Parantez içindeki matris [merkezleme matrisi]{.idx}dir. Bu matris $\mathbb{R}^N$'yi toplamı 0 olan vektörlerin alt uzayı üzerine izdüşürür, bu yüzden iki kez merkezlemek bir kez merkezlemekle aynı sonucu verir.

Go'da `examples/A1/pca` paketinin `Centre` fonksiyonu, satırlar üzerinde iki geçişte ortalamayı ve merkezlenmiş veriyi hesaplar:

```go file=examples/A1/pca/pca.go region=centre
n, d := len(x), len(x[0])
mean = make([]float64, d)
for _, row := range x {
    for j, v := range row {
        mean[j] += v
    }
}
for j := range mean {
    mean[j] /= float64(n)
}
xc = make(Matrix, n)
for i, row := range x {
    xc[i] = make([]float64, d)
    for j, v := range row {
        xc[i][j] = v - mean[j]
    }
}
return mean, xc
```

## Yayılım ve ölçekleme

Bir özelliğin yayılımı onun varyansıdır. $j$. sütunun [varyans]{.idx}ı
$$ s_j^2 = \frac{1}{N - 1}\sum_{i=1}^{N} (x_{ij} - m_j)^2 = \frac{\lVert \text{sütun } j \text{, } X_c \rVert^2}{N - 1} , $$ {#eq:pca-variance}
ve bunun karekökü olan $s_j$ [standart sapma]{.idx}dır. Beş nokta için $X_c$'nin iki sütununun da uzunluğunun karesi $9 + 1 + 0 + 1 + 9 = 20$'dir, bu yüzden $s_1^2 = s_2^2 = 20/4 = 5$. Dört iris özelliğinin standart sapmaları $0.828$, $0.436$, $1.765$ ve $0.762$ cm'dir. En çok değişen, taç yaprak uzunluğudur.

$N$ yerine $N - 1$'e bölmenin istatistikte bir nedeni vardır. $x_{ij} - m_j$ sapmaları aynı verinin ortalamasından ölçülür ve bu ortalama onlara, anakütlenin gerçek merkezinden biraz daha yakındır. $N - 1$'e bölmek bunu ortalama olarak düzeltir. Doğrusal cebir için bu çarpan önem taşımaz: bütün varyansları aynı sayıyla ölçekler ve hiçbir doğrultuyu değiştirmez.

Varyans birime bağlıdır. Bir uzunluk milimetre cinsinden yazıldığında, santimetre cinsinden değerinin 10 katı büyüklükte olur ve varyansı 100 katına çıkar. Özelliklerin birimleri farklıysa ya da birimlerin büyüklükleri farklıysa, çoğu zaman veriye [standartlaştırma]{.idx} uygularız: $X_c$'nin her sütununu kendi standart sapmasına böleriz. Standartlaştırılmış verinin her sütununun ortalaması 0, varyansı 1'dir ve birimi yoktur. @sec:iris bu seçimin PCA sonucunu ne kadar değiştirdiğini gösterir.

::: pitfall pit:pca-units
PCA sonucu özelliklerin birimlerine bağlıdır. Bir sütun gram, başka bir sütun kilogram cinsindeyse, birincinin varyansı ikincinin $10^6$ katıdır ve PCA birinci özelliğin en önemli olduğunu bildirir. PCA'yı çalıştırmadan önce birimlerin karşılaştırılabilir olup olmadığına karar verin. Değilse, veriyi standartlaştırın.
:::

::: check chk:pca-data-matrix
1. $(2, 0)$, $(4, 1)$, $(6, 5)$ verisini merkezleyin ve $X_c$'nin her sütununun toplamının 0 olduğunu kontrol edin.
2. Bu üç noktanın iki özelliğinin varyanslarını bulun.
3. Bir özelliğin varyansı $4\ \text{cm}^2$. Milimetre cinsinden varyansı nedir?
:::
