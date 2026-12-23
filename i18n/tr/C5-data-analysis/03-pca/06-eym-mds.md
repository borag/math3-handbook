---
title: "Klasik çok boyutlu ölçekleme"
source: content/C5-data-analysis/03-pca/06-eym-mds.md
source_hash: "fcfde2fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazen veri noktalar değil uzaklıklardır: şehirler arasındaki yolculuk süreleri ya da insanların renk çiftleri arasında bildirdiği benzemezlikler. O zaman görev, $n$ tane $y_1, \dots, y_n$ noktasını $\mathbb{R}^k$ içine, uzaklıkları verilenlere uyacak biçimde yerleştirmektir. Bu ciltteki Bölüm 1, noktaların uzaklıklarının karelerinin merkezlenmiş noktaların Gram matrisini belirlediğini gösterdi. Bu kısım bu gözlemi bir yönteme dönüştürür ve yöntemin optimal olduğunu ispatlar.

$D$, köşegeni sıfır ve elemanları $d_{ij} \ge 0$ olan simetrik bir $n \times n$ matris olsun; elemanlarını benzemezliklerin kareleri olarak okuruz. Bir $\mathbb{R}^k$ içinde $d_{ij} = \lVert y_i - y_j \rVert^2$ eşitliğini bütün $i, j$ için sağlayan $y_1, \dots, y_n$ noktaları varsa $D$ bir Öklid uzaklık matrisidir. $J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$ merkezleme matrisi olsun; o zaman $J \mathbf{1} = 0$'dır ve $J y$, $y$ eksi onun ortalamasıdır.

## Çift merkezleme

::: definition def:eym-double-centring (Çift merkezleme)
Simetrik bir $n \times n$ matris $D$'nin **çift merkezleme**si (double centring) $B = -\frac12 J D J$ matrisidir.
:::

::: lean def:eym-double-centring
:::

$r_i = \frac1n \sum_l d_{il}$, $D$'nin satır ortalamaları ve $m = \frac{1}{n^2} \sum_{i, l} d_{il}$ onun ortalaması olsun. $J D J$'yi çarparak açmak şunu verir:
$$ b_{ij} = -\tfrac12 \bigl( d_{ij} - r_i - r_j + m \bigr) . $$ {#eq:eym-double-centre}
Demek ki çift merkezleme satır ve sütun ortalamalarını çıkarır ve ortalamayı geri ekler. $B \mathbf{1} = -\frac12 J D J \mathbf{1} = 0$ olduğundan $B$'nin her satırının ve her sütununun toplamı 0'dır. Böylece $B$'nin her zaman, $\mathbf{1}$ özvektörüyle, 0 özdeğeri vardır.

::: theorem thm:eym-torgerson (Torgerson ve Schoenberg)
$D$, köşegeni sıfır olan simetrik bir $n \times n$ matris ve $B = -\frac12 J D J$ olsun. O zaman $D$ ancak ve ancak $B$ pozitif yarı tanımlı ise bir Öklid uzaklık matrisidir. Bu durumda, $\mathbb{R}^k$ içinde böyle noktaların bulunduğu en küçük $k$, $\operatorname{rank} B$'dir. Özdeğerler azalan sırada olmak üzere $B = Q \Lambda Q^{\mathsf T}$ ve $r = \operatorname{rank} B$ ise $Y = Q_r \Lambda_r^{1/2}$'nin satırları böyle noktalardır.
:::

::: proof
$n \times k$ boyutlu bir $Y$ matrisinin $y_i^{\mathsf T}$ satırları için $d_{ij} = \lVert y_i - y_j \rVert^2$ olsun ve $c_i = \lVert y_i \rVert^2$ olsun. O zaman $d_{ij} = c_i + c_j - 2 y_i^{\mathsf T} y_j$, dolayısıyla $D = c \mathbf{1}^{\mathsf T} + \mathbf{1} c^{\mathsf T} - 2 Y Y^{\mathsf T}$ olur. $J \mathbf{1} = 0$ olduğundan $J D J = -2 J Y Y^{\mathsf T} J$ elde ederiz ve $B = (JY)(JY)^{\mathsf T}$ pozitif yarı tanımlıdır. Rankı en çok $k$'dir, dolayısıyla $k \ge \operatorname{rank} B$ olur.

Tersine, $B$ pozitif yarı tanımlı ve $Y = Q_r \Lambda_r^{1/2}$ olsun. O zaman $Y Y^{\mathsf T} = Q_r \Lambda_r Q_r^{\mathsf T} = B$, dolayısıyla $y_i^{\mathsf T} y_j = b_{ij}$ olur. @eq:eym-double-centre gereğince, $d_{ii} = d_{jj} = 0$ ile,
$$ \lVert y_i - y_j \rVert^2 = b_{ii} + b_{jj} - 2 b_{ij} = -\tfrac12 \bigl( (-2 r_i + m) + (-2 r_j + m) - 2 (d_{ij} - r_i - r_j + m) \bigr) = d_{ij} . $$
Demek ki $Y$'nin satırları, $\mathbb{R}^r$ içinde, uzaklıklarının kareleri $D$ olan noktalardır.
:::

::: lean thm:eym-torgerson
:::

W. Torgerson yöntemi 1952'de verdi [@torgerson1952]. Ölçüt daha eskidir: I. Schoenberg onu 1935'te ispatladı [@schoenberg1935], G. Young ve A. Householder 1938'de $B$ ile ifade etti [@younghouseholder1938]. Teorem, uygulaması kolay bir test verir. $B$'nin özdeğerlerini hesaplayın ve negatif olanları arayın.

## En iyi yerleştirme

$D$ Öklid uzaklık matrisi olmadığında ya da az boyut istediğimizde en büyük özdeğerleri tutarız.

::: definition def:eym-classical-mds (Klasik çok boyutlu ölçekleme)
$D$, köşegeni sıfır olan simetrik bir $n \times n$ matris ve $\lambda_1 \ge \dots \ge \lambda_n$ ve $\lambda_k > 0$ olmak üzere $B = -\frac12 J D J = Q \Lambda Q^{\mathsf T}$ olsun. $k$ boyutunda **klasik çok boyutlu ölçekleme** (classical multidimensional scaling), $i$ nesnesini şu matrisin $i$. satırına yerleştirir:
$$ Y_k = Q_k \Lambda_k^{1/2} \in \mathbb{R}^{n \times k} . $$ {#eq:eym-mds}
:::

::: lean def:eym-classical-mds
:::

Yönteme klasik ölçekleme ya da klasik MDS de denir. Optimal olması, @thm:eym-mirsky-approximation teoreminin $B$ matrisi için bir durumudur.

::: theorem thm:eym-mds-optimal (Klasik ölçekleme optimaldir) {lean="none: Mathlib has no Eckart-Young theorem for the best approximation of low rank in the Frobenius norm, on which classical scaling rests"}
@def:eym-classical-mds tanımının koşullarında, rankı en çok $k$ olan bütün simetrik pozitif yarı tanımlı $n \times n$ matrisler $G$ arasında $\lVert B - G \rVert_F$'yi en küçük yapan matris $G = Y_k Y_k^{\mathsf T}$'dir ve
$$ \min_G \lVert B - G \rVert_F^2 = \sum_{j > k} \lambda_j^2 . $$ {#eq:eym-mds-optimal}
$D$, bir $X$ veri matrisinin satırlarının uzaklıklarının karelerini tutuyorsa $B = X_c X_c^{\mathsf T}$'dir ve $Y_k$, $U_k \Sigma_k = X_c V_k$ temel skorlarını verir. $\sigma_1 > \dots > \sigma_k > \sigma_{k+1}$ ise ikisi, sütunların işaretleri farkıyla aynıdır.
:::

::: proof
$B_+ = \sum_{\lambda_j > 0} \lambda_j q_j q_j^{\mathsf T}$ ve $B_- = \sum_{\lambda_j < 0} (-\lambda_j) q_j q_j^{\mathsf T}$ ile $B = B_+ - B_-$ olarak ayırın. İkisi de pozitif yarı tanımlıdır ve $\operatorname{tr}(B_+ B_-) = 0$'dır. Rankı en çok $k$ olan pozitif yarı tanımlı $G$ için
$$ \lVert B - G \rVert_F^2 = \lVert B_+ - G \rVert_F^2 + \lVert B_- \rVert_F^2 + 2 \operatorname{tr}(G B_-) \ge \lVert B_+ - G \rVert_F^2 + \lVert B_- \rVert_F^2 , $$
olur, çünkü $\operatorname{tr}(G B_-) = \operatorname{tr}(B_-^{1/2} G B_-^{1/2}) \ge 0$'dır. $B_+$'nın tekil değerleri onun pozitif özdeğerleridir. Frobenius normunda @thm:eym-mirsky-approximation gereğince $\lVert B_+ - G \rVert_F^2 \ge \sum_{j > k, \, \lambda_j > 0} \lambda_j^2$ olur. $\lambda_k > 0$ olduğundan negatif olan her $\lambda_j$ için $j > k$'dir, dolayısıyla iki sınırın toplamı $\sum_{j > k} \lambda_j^2$'dir. $G = Y_k Y_k^{\mathsf T} = Q_k \Lambda_k Q_k^{\mathsf T}$ için $B - G = \sum_{j > k} \lambda_j q_j q_j^{\mathsf T}$'dir ve bu, sınıra ulaşır.

$D$, $X$'in satırlarından geliyorsa @thm:eym-torgerson ispatının birinci bölümü $B = (JX)(JX)^{\mathsf T} = X_c X_c^{\mathsf T} = U \Sigma^2 U^{\mathsf T}$ verir. Dolayısıyla $\lambda_j = \sigma_j^2$'dir. $\sigma_1 > \dots > \sigma_k > \sigma_{k+1}$ ise $j \le k$ olan her $\lambda_j$ özdeğeri basittir, dolayısıyla $q_j = \pm u_j$ olur. O zaman bu işaretler farkıyla $Y_k = U_k \Sigma_k$'dir ve bu, @eq:eym-scores gereğince $X_c V_k$'dir.
:::

Demek ki temel bileşenler ve klasik ölçekleme, iki yandan bakılan tek bir yöntemdir. Temel bileşenler $p \times p$ boyutlu $X_c^{\mathsf T} X_c$ matrisinden, klasik ölçekleme ise @prop:eym-gram-trick önermesindeki gibi $n \times n$ boyutlu $X_c X_c^{\mathsf T}$ matrisinden başlar. J. Gower bu bağlantıyı 1966'da kurdu ve sonuca temel koordinatlar adını verdi [@gower1966].

## Algoritma

::: algorithm alg:eym-mds (Klasik ölçekleme)
1. her $i$ için $r_i \leftarrow \frac1n \sum_l d_{il}$, ve $m \leftarrow \frac1n \sum_i r_i$
2. bütün $i, j$ için $b_{ij} \leftarrow -\frac12 (d_{ij} - r_i - r_j + m)$
3. $B = Q \Lambda Q^{\mathsf T}$'yi devirli Jacobi yöntemiyle hesaplayın (@alg:jacobi-eigen)
4. özdeğerleri, özvektörleriyle birlikte, azalan sırada sıralayın
5. $\lambda_k \le 0$ ise: bir hatayla durun
6. $\lambda_j$'leri ve $j$. sütunu $\sqrt{\lambda_j} \, q_j$ olan $Y_k$'yi döndürün
:::

1-2. satırların maliyeti $O(n^2)$ işlem, Jacobi yönteminin her taramasının maliyeti $O(n^3)$'tür. `pca` paketinin `MDS` fonksiyonu, `examples/C1/eigen` paketinin `JacobiEig` fonksiyonunu çağırır.

```go file=examples/C5/pca/pca.go region=eym-mds
B := DoubleCentre(D)
l, V, _ := eigen.JacobiEig(B, 1e-15)
idx := make([]int, len(l))
for i := range idx {
    idx[i] = i
}
sort.Slice(idx, func(a, b int) bool { return l[idx[a]] > l[idx[b]] })
lam = make([]float64, len(l))
for i, j := range idx {
    lam[i] = l[j]
}
if k > 0 && lam[k-1] <= 0 {
    return lam, nil, ErrNegative
}
Y = make([][]float64, len(B))
for i := range Y {
    Y[i] = make([]float64, k)
    for j := 0; j < k; j++ {
        Y[i][j] = math.Sqrt(lam[j]) * V[i][idx[j]]
    }
}
```

`TestMDSRecovers` testi $\mathbb{R}^3$'ün 12 rastgele noktasını uzaklıklarının karelerinden yerleştirir. $\lambda_4 = 0$'ı $10^{-10} \lambda_1$ hatayla bulur ve yeni noktaların uzaklıkları eskileriyle $10^{-10}$ hatayla aynıdır.

## Yirmi şehir

`cities.csv` dosyası, altı kıtadaki 20 büyük şehri GeoNames'ten [@geonames] alınan enlem ve boylamlarıyla listeler. Yarıçapı 6371 km olan bir küre üzerinde büyük çember uzaklıklarını, yani yüzey üzerindeki en kısa yolların uzunluklarını hesaplarız ve $D$'yi elde etmek için karelerini alırız. $D$ bir Öklid uzaklık matrisi midir?

Değildir. $B$ matrisinin 10 pozitif özdeğeri, 9 negatif özdeğeri ve $\mathbf{1}$ için sıfır özdeğeri vardır. @thm:eym-torgerson gereğince hiçbir $\mathbb{R}^k$ içindeki noktalar bu uzaklıklara sahip değildir. En büyük iki özdeğer pozitif olanların toplamının $\%75.07$'sini, en büyük üç özdeğer $\%95.42$'sini tutar. `TestCities` testi işaretleri ve $\%75.07$'lik payı kontrol eder.

@fig:eym-cities, $Y_2$ yerleşimini çizer. Kıtalar yerlerinde görünür, ama harita uzaklıkları bozar. Düzlem bir küreyi içine alamaz, bu yüzden yöntem bazı çiftleri sıkıştırır, bazılarını gerer. Londra ve Lagos Dünya üzerinde birbirinden 5020 km, haritada ise yalnızca 668 km uzaktır. Aralarında 2156 km olan Sydney ve Auckland birbirinden 3575 km uzağa düşer. Sağ panelde çiftlerin çoğu eşitlik doğrusunun yakınındadır, sıkıştırılanlar ise onun çok altına düşer.

::: figure fig:eym-cities {fig=c5-eym-cities width=0.95}
20 şehrin, yarıçapı 6371 km olan bir küre üzerindeki büyük çember uzaklıklarının karelerinden klasik ölçeklemesi. Solda: düzlemdeki $Y_2$ yerleşimi, adlarla birlikte. Sağda: 190 uzaklığın düzlemdeki değeri, büyük çember uzaklığına karşı, eşitlik doğrusuyla birlikte. Aralarında 5020 km olan Londra ve Lagos birbirinden 668 km uzağa düşer. Aralarında 2156 km olan Sydney ve Auckland birbirinden 3575 km uzağa düşer.
:::

Kiriş uzaklıkları, yani şehirler arasında Dünya'nın içinden geçen doğru parçaları, farklı davranır. Bunlar $\mathbb{R}^3$ içindeki noktaların uzaklıklarıdır. Dolayısıyla $B$'nin rankı 3'tür ve 3 boyutta klasik ölçekleme uzaklıkları $10^{-9}$ km hatayla geri verir.

::: check chk:eym-mds
1. $D = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'ın $B$ çift merkezlemesini ve klasik ölçeklemenin 1 boyutta verdiği iki noktayı bulun.
2. $B$'nin neden her zaman 0 özdeğeri vardır?
3. $D$, $\mathbb{R}^5$'in 100 noktasının uzaklıklarının karelerini tutuyor. $B$'nin olabilecek en büyük rankı nedir?
:::
