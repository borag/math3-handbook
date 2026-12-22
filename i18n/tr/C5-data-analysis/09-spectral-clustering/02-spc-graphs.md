---
title: "Benzerlik çizgeleri"
source: content/C5-data-analysis/09-spectral-clustering/02-spc-graphs.md
source_hash: "66a9cec7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Spektral kümeleme bir çizge üzerinde çalışır. Veri $\mathbb{R}^p$ içindeki $x_1, \dots, x_n$ noktaları olduğunda ilk adım, ayrıtları benzer noktaları birleştiren bir çizge kurmaktır. Bu kısım yaygın üç çizgeyi ve sonraki kısımların gerektirdiği nicelikleri verir.

## Ağırlıklar, dereceler ve hacimler

::: definition def:spc-similarity-graph (Benzerlik çizgesi)
$V = \{1, \dots, n\}$ köşeleri üzerinde $w_{ij} \ge 0$ ve $w_{ii} = 0$ olan simetrik bir $W = (w_{ij})$ matrisine **benzerlik çizgesi** (similarity graph) denir. $w_{ij} > 0$ olduğunda $i$ ve $j$ köşelerini $w_{ij}$ ağırlıklı bir ayrıt birleştirir. $i$'nin derecesi $d_i = \sum_j w_{ij}$'dir ve $D = \operatorname{diag}(d_1, \dots, d_n)$'dir. $A, B \subseteq V$ kümeleri için
$$ w(A, B) = \sum_{i \in A} \sum_{j \in B} w_{ij}, \qquad \operatorname{vol} A = \sum_{i \in A} d_i = w(A, V) . $$
:::

::: lean def:spc-similarity-graph
:::

Ağırlıksız bir çizge $w_{ij} \in \{0, 1\}$ durumudur; o zaman $W$ komşuluk matrisi, $d_i$ de komşuların sayısıdır. Hacim, bir kümenin büyüklüğünü köşeleriyle değil, ayrıtlarıyla ölçer. $\operatorname{vol} V = \sum_i d_i$, ayrıtların toplam ağırlığının iki katıdır ve $w(A, A)$, $A$'nın içindeki her ayrıtı iki kez sayar. $\bar A = V \setminus A$ tümleyeni için $\operatorname{vol} A = w(A, A) + w(A, \bar A)$'dır. $w(A, \bar A)$ ağırlığı, $A$ ile $\bar A$ arasındaki kesimdir. Ayrıtı olmayan bir köşenin hiçbir grupta yeri olmadığından her $i$ için $d_i > 0$ olduğunu varsayarız.

Bölüm, uzaklıkları ağırlıklara dönüştürmenin üç yolunu kullanır. Her biri bir ölçek gerektirir ve hiçbir kural ölçeği belirlemez.

1. $\varepsilon$-komşuluk çizgesi, $\lVert x_i - x_j \rVert \le \varepsilon$ olduğunda $i$ ile $j$'yi 1 ağırlığıyla birleştirir.
2. $k$-en yakın komşu çizgesi, $j$ $i$'nin en yakın $k$ noktası arasındaysa ya da $i$ $j$'nin en yakın $k$ noktası arasındaysa $i$ ile $j$'yi 1 ağırlığıyla birleştirir. Karşılıklı $k$-en yakın komşu çizgesi ikisini birden ister.
3. Gauss çizgesi bütün çiftleri $w_{ij} = \exp(-\lVert x_i - x_j \rVert^2 / (2 \sigma^2))$ ağırlığıyla birleştirir.

“$j$, $i$'nin en yakın $k$ noktası arasındadır” bağıntısı simetrik değildir; “ya da” kuralı $k$-en yakın komşu çizgesini simetrik yapar. Bu çizgede her köşenin derecesi en az $k$'dir, dolayısıyla yalıtılmış köşe yoktur. Gauss çizgesinin $n(n - 1)/2$ ayrıtı vardır, ama uzak çiftlerin ağırlıkları çok küçüktür. Yaygın seçim, birimleri farklı olduğunda değişkenleri standartlaştırdıktan sonra, Öklid uzaklığıdır (@sec:dmx-scaling).

::: algorithm alg:spc-graph (k-en yakın komşu çizgesi)
1. $i = 1, \dots, n$ için: $N_i \leftarrow$ $\lVert x_i - x_j \rVert$'si en küçük olan $k$ tane $j \ne i$ indisi; eşitlikte küçük indis alınır
2. her $i$ ve her $j \in N_i$ için:
3. | çizge karşılıklıysa ve $i \notin N_j$ ise: $j$'yi atlayın
4. | $w_{ij} \leftarrow 1$, $w_{ji} \leftarrow 1$
5. $W$'yi döndürün
:::

1\. satırın maliyeti uzaklıklar için $O(n^2 p)$, sıralamalar için $O(n^2 \log n)$ işlemdir. Düşük boyutta bir k-d ağacı komşuları daha hızlı bulur, ama rakamlarda $p = 64$'tür ve orada ağaçların yararı azdır. `spectral` paketinin `KNN` fonksiyonu çizgeyi komşu listeleri olarak saklar, dolayısıyla sonraki adımların maliyeti $W$ ile her çarpım için $O(nk)$'dir.

```go file=examples/C5/spectral/graph.go region=spc-graph
nb := Nearest(X, k) // the k nearest of each point, ties to the smaller index
set := make([]map[int]bool, len(X))
for i := range set {
    set[i] = map[int]bool{}
}
for i := range nb {
    for _, j := range nb[i] {
        if mutual && !contains(nb[j], i) {
            continue
        }
        set[i][j], set[j][i] = true, true
    }
}
```

## Aynı noktalar üzerinde üç çizge

@fig:spc-graphs, üç çizgeyi 60 simüle nokta üzerinde çizer. Noktalar iç içe geçmiş iki yarım çemberin, yani hilallerin, yakınındadır: $t$ $[0, \pi)$ üzerinde düzgün dağılmış olmak üzere, 30 nokta $(\cos t, \sin t)$'de, 30 nokta $(1 - \cos t, 0.5 - \sin t)$'dedir. Sonra her koordinata standart sapması 0.08 olan normal gürültü eklenir. Tohum 20261901'dir.

::: figure fig:spc-graphs {fig=c5-spc-graphs width=0.95}
Her hilalde 30 tane olmak üzere aynı 60 simüle nokta (tohum 20261901) üzerinde üç benzerlik çizgesi. Solda: $\varepsilon = 0.3$ ile $\varepsilon$-komşuluk çizgesinin 134 ayrıtı ve 4 bağlantılı bileşeni vardır. Ortada: 5-en yakın komşu çizgesinin 175 ayrıtı vardır ve 2 bileşeni iki hilaldir. Sağda: $\sigma = 0.1$ ile Gauss çizgesi; ağırlığı 0.01'in üstünde olan 137 ayrıt, ağırlık büyüdükçe daha koyu çizilmiştir. En büyük derecesi 4.2270'tir.
:::

$\varepsilon$-çizgesinin bütün noktalar için tek bir yarıçapı vardır, hilallerin yoğunluğu ise değişir. $\varepsilon = 0.2$ ile 81 ayrıtı ve 16 bileşeni vardır, bunların 6'sı yalıtılmış noktadır. $\varepsilon = 0.4$ ile 180 ayrıtı ve hâlâ 3 bileşeni vardır. $k$-en yakın komşu çizgesi yoğunluğa uyum sağlar. $k = 3$ ile 109 ayrıtı ve 4 bileşeni vardır, $k = 5$ ile 2 bileşeni hilallerdir ve $k = 8$ ile 275 ayrıtla bağlantılıdır. Karşılıklı çizge daha seyrektir: $k = 5$ ile 125 ayrıtı ve 5 bileşeni vardır.

Bileşenleri gerçek gruplar olan bir çizge, @sec:spc-algorithm kısmının ideal durumudur. Bir grubu parçalara bölen bir çizge, gruplar arasında az sayıda ayrıtı olan bağlantılı bir çizgeden kötüdür. Spektrum her parçayı kendi başına bir grup olarak görür (@thm:laplacian-components). Bu yüzden ölçeği her grup bağlantılı olacak kadar büyük seçeriz ve bölümün geri kalanı “arada az sayıda ayrıt” sözünü kesinleştirir.

## Halkalar ve rakamlar

@fig:kmc-rings içindeki iki halkanın her birinde, yarıçapları 1 ve 3 olan çemberler üzerinde, standart sapması 0.1 olan gürültüyle 150 simüle nokta vardır. 10-en yakın komşu çizgelerinin 1674 ayrıtı ve iki bağlantılı bileşeni vardır; bunlar iki halkadır. Halkaları birleştiren hiçbir ayrıt yoktur: farklı halkalardaki herhangi iki noktanın uzaklığı en az 1.4506'dır, her noktanın onuncu en yakın komşusu ise ona en çok 1.0872 uzaklıktadır.

Rakamlar veri kümesinde el yazısı rakamların 1797 görüntüsü vardır; her biri 0 ile 16 arasında 8'e 8'lik bir gri düzeyi ızgarasıdır, dolayısıyla $p = 64$'tür [@alpaydin1998]. On rakamın her birinin 174 ile 183 arasında görüntüsü vardır. Ham gri düzeyleri üzerindeki 10-en yakın komşu çizgesinin $12\,339$ ayrıtı vardır ve çizge bağlantılıdır. Demek ki hiçbir bileşen sınıfları vermez ve spektrum, ayrıtlarla birleşik olan grupları bulmak zorundadır. @sec:spc-algorithm kısmı bu çizgeyi kümeler.

::: check chk:spc-graphs
1. $\sum_i d_i = \operatorname{vol} V = 2 \sum_{i < j} w_{ij}$ olduğunu gösterin.
2. $k$-en yakın komşu çizgesinin her köşesinin derecesi neden en az $k$'dir, karşılıklı çizgenin bir köşesinin derecesi ise neden 0 olabilir?
3. Gauss çizgesinde $\sigma \to 0$ ve $\sigma \to \infty$ iken $W$'ye ne olur?
:::
