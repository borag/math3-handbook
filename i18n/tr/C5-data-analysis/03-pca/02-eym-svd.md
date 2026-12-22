---
title: "Tekil değer ayrışımıyla temel bileşenler"
source: content/C5-data-analysis/03-pca/02-eym-svd.md
source_hash: "80c05a90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X \in \mathbb{R}^{n \times p}$'nin ortalaması $\bar x$ ve rankı $r$ olan merkezlenmiş verisi $X_c = X - \mathbf{1} \bar x^{\mathsf T}$ olsun. İndirgenmiş tekil değer ayrışımını $X_c = U \Sigma V^{\mathsf T}$ olarak yazın; burada $U \in \mathbb{R}^{n \times r}$ ve $V \in \mathbb{R}^{p \times r}$'nin sütunları ortonormaldir ve $\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_r)$, $\sigma_1 \ge \dots \ge \sigma_r > 0$'dır. O zaman
$$ S = \frac{1}{n - 1} X_c^{\mathsf T} X_c = V \, \frac{\Sigma^2}{n - 1} \, V^{\mathsf T} , \qquad \lambda_j = \frac{\sigma_j^2}{n - 1} , $$ {#eq:eym-s-from-svd}
olur ve $\lambda_{r+1}, \dots, \lambda_p$ özdeğerleri 0'dır. Bu, @thm:pca-svd teoremidir. $U$ ve $V$'nin ilk $k$ sütunu için $U_k$ ve $V_k$, ayrıca $\Sigma_k = \operatorname{diag}(\sigma_1, \dots, \sigma_k)$ yazarız.

## Skorlar, yükler ve yeniden oluşturma

::: definition def:eym-scores (Yükler ve skorlar)
$X_c = U \Sigma V^{\mathsf T}$, merkezlenmiş verinin indirgenmiş tekil değer ayrışımı olsun. $V$'nin $v_j$ sütununa $j$ bileşeninin **yük** (loading) vektörü, onun $v_{lj}$ elemanına $l$ değişkeninin $j$ bileşeni üzerindeki yükü denir. $i$. satırın $j$ bileşeni üzerindeki skoru $z_{ij} = (x_i - \bar x)^{\mathsf T} v_j$'dir. İlk $k$ bileşen üzerindeki skorlar şu $n \times k$ matrisini oluşturur:
$$ X_c V_k = U_k \Sigma_k . $$ {#eq:eym-scores}
$i$. satırın $k$ bileşenden yeniden oluşturulması $\hat x_i = \bar x + V_k V_k^{\mathsf T} (x_i - \bar x)$'tir.
:::

::: lean def:eym-scores
:::

Yük vektörleri A1'in temel doğrultularıdır. Yük sözcüğü, $v_{lj}$'nin $l$ değişkeninin $j$ bileşeninde ne kadar ağır bastığını söylediğini vurgular. Bazı kitaplar yükleri $\sqrt{\lambda_j}$ ile ölçekler; @sec:eym-beyond bu ölçeklemeyle biplotta karşılaşır. $\sigma_j$'ler birbirinden farklı olduğunda her $v_j$ yalnızca işareti farkıyla belirlidir. Bir program işareti, örneğin mutlak değeri en büyük olan elemanı pozitif yaparak sabitler ve sonra $u_j$'yi de onunla birlikte çevirir.

@fig:eym-mean-loadings, rakamların yüklerini görüntü olarak çizer. Birinci yük, alt orta bölgenin solunda koyu, orta sütunların üstünde ve altında ve sağ üstte açıktır. Birinci skoru yüksek olan bir görüntüde, bir dördün ya da bir altının çizgisinin bulunduğu yerde mürekkep vardır. Dörtlerin ortalama birinci skoru 22.3, altılarınki 16.2, birlerinki ise 5.4'tür. İkinci yük, ortadaki iki sütunda koyu bir düşey çubuktur ve sağ altta açıktır. Yüksek bir ikinci skor, çizgileri ortadan aşağı inen yedilere (ortalama 15.8) ve birlere (12.7) aittir. Sonraki yükler daha ince desenler gösterir ve daha az varyans tutar.

::: figure fig:eym-mean-loadings {fig=c5-eym-mean-loadings width=0.95}
Rakamların ortalaması $\bar x$ (solda) ve ilk altı yükü $v_1, \dots, v_6$; her biri 8'e 8 piksellik bir görüntü olarak çizilmiştir. Ortalama beyazdan (0) siyaha (16), bir yük ise beyazdan ($-0.4$) gri (0) üzerinden siyaha ($0.4$) gider. Altı bileşenin varyansları 179.01, 163.72, 141.79, 101.10, 69.51 ve 59.11'dir.
:::

::: proposition prop:eym-reconstruction-error (Yeniden oluşturmanın hatası)
$1 \le k < r$ olsun ve $A_k$, $A = X_c$'nin $k$ ranklı kesik tekil değer ayrışımı olsun (@eq:svdc-ak). O zaman $X_c V_k V_k^{\mathsf T} = A_k$ ve
$$ \sum_{i=1}^{n} \lVert x_i - \hat x_i \rVert^2 = \lVert X_c - A_k \rVert_F^2 = \sum_{j > k} \sigma_j^2 = (n - 1) \sum_{j > k} \lambda_j . $$ {#eq:eym-reconstruction-error}
:::

::: proof
$V^{\mathsf T} V_k$, üstünde birim matris, altında sıfırlar bulunan $r \times k$ boyutlu matris olduğundan $X_c V_k = U \Sigma V^{\mathsf T} V_k = U_k \Sigma_k$ olur. Dolayısıyla $X_c V_k V_k^{\mathsf T} = U_k \Sigma_k V_k^{\mathsf T} = A_k$'dir. $X_c - X_c V_k V_k^{\mathsf T}$'nin $i$. satırı $\bigl( (x_i - \bar x) - V_k V_k^{\mathsf T} (x_i - \bar x) \bigr)^{\mathsf T} = (x_i - \hat x_i)^{\mathsf T}$'dir. Demek ki soldaki toplam $\lVert X_c - A_k \rVert_F^2$'dir. Şimdi $X_c - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$, tekil değerleri $\sigma_{k+1}, \dots, \sigma_r$ olan bir tekil değer ayrışımıdır ve @thm:norm-sigma $\sum_{j > k} \sigma_j^2$ verir. Son biçim @eq:eym-s-from-svd eşitliğidir.
:::

::: lean prop:eym-reconstruction-error
:::

Bu, izdüşümün yerine yeniden oluşturmanın konduğu hâliyle, yine @thm:best-subspace teoremidir. Bütün verinin bağıl hatası $\lVert X_c - A_k \rVert_F / \lVert X_c \rVert_F$'dir. Bunun karesi, varyansın ilk $k$ bileşenin tutmadığı payıdır.

@fig:eym-reconstruction bir sıfırı yeniden kurar. Birinci skoru $-1.26$'dır; bu, ikinci skoru $-21.27$'nin yanında küçüktür. Bu yüzden bir bileşen neredeyse ortalama rakamı geri verir, iki bileşen ise halkayı şimdiden çizer. 20 bileşenle hata, ortalamadan uzaklığın dörtte biridir.

::: figure fig:eym-reconstruction {fig=c5-eym-reconstruction width=0.95}
Rakamların ilk görüntüsü olan bir sıfır (solda) ve $k = 1, 2, 5, 10$ ve 20 bileşenden $\hat x$ yeniden oluşturmaları. $\lVert x - \hat x \rVert / \lVert x - \bar x \rVert$ bağıl hataları 1.00, 0.74, 0.48, 0.38 ve 0.26'dır. Görüntünün ilk iki skoru $-1.26$ ve $-21.27$'dir.
:::

## Program neden tekil değer ayrışımını kullanır

$S$'nin özdeğerleri ile $X_c$'nin tekil değer ayrışımı, kesin aritmetikte aynı bileşenleri verir. Kayan noktada ise farklıdırlar. Geriye doğru kararlı bir tekil değer ayrışımı her $\sigma_j$'yi yaklaşık $u \sigma_1$ mutlak hatasıyla bulur; burada $u$ birim yuvarlamadır (@thm:svdc-perturbation). Dolayısıyla $\lambda_j$, $u \sigma_1 / \sigma_j$ bağıl hatasıyla çıkar. $S$'yi oluşturmak için elemanlarını yaklaşık $u \lVert S \rVert_2 = u \lambda_1$ hatalarıyla yuvarlarız. O zaman kusursuz bir özdeğer programı bile $\lambda_j$'yi ancak $u \lambda_1 / \lambda_j = u (\sigma_1 / \sigma_j)^2$ bağıl hatasıyla bulur.

$S$'yi oluşturmak oranın karesini alır. $\sigma_1 / \sigma_j = 10^6$ ve $u \approx 10^{-16}$ ile tekil değer ayrışımı $\lambda_j$'yi yaklaşık 10 basamak doğrulukla, $S$ üzerinden giden yol ise yaklaşık 4 basamak doğrulukla verir. İndirgenmiş tekil değer ayrışımının maliyeti $O(np \min(n, p))$ işlemdir; bu, $n \ge p$ olduğunda $S$'yi oluşturmakla aynı mertebededir. Bu yüzden program $S$'yi hiç oluşturmaz.

::: algorithm alg:eym-pca (İndirgenmiş tekil değer ayrışımıyla temel bileşenler)
1. $\bar x \leftarrow$ $X$'in sütun ortalamaları
2. $X_c \leftarrow X - \mathbf{1} \bar x^{\mathsf T}$
3. $X_c = U \Sigma V^{\mathsf T}$ indirgenmiş tekil değer ayrışımını iki köşegenleştirme ve Golub-Reinsch algoritmasıyla hesaplayın (@alg:svdc-bidiagonalize, @alg:svdc-golub-reinsch)
4. $j = 1, \dots, r$ için:
5. | $v_j$'nin mutlak değeri en büyük elemanı negatifse: $v_j \leftarrow -v_j$ ve $u_j \leftarrow -u_j$
6. her $j$ için $\lambda_j \leftarrow \sigma_j^2 / (n - 1)$
7. $\bar x$'i, $V$'yi, $\lambda_j$'leri ve $U_k \Sigma_k$ skorlarını döndürün
:::

`pca` paketinin `PCA` fonksiyonu 1-6. satırları yapar. `examples/C3/svd` paketinin, C3 Bölüm 5'in programı olan `svd.SVD` fonksiyonunu çağırır.

```go file=examples/C5/pca/pca.go region=eym-pca
Xc, m := Centre(X)
U, sigma, V, _, err := svd.SVD(Xc)
if err != nil {
    return nil, err
}
for j := range sigma {
    big := 0
    for i := 1; i < V.Rows; i++ {
        if math.Abs(V.At(i, j)) > math.Abs(V.At(big, j)) {
            big = i
        }
    }
    if V.At(big, j) < 0 {
        for i := 0; i < V.Rows; i++ {
            V.Set(i, j, -V.At(i, j))
        }
        for i := 0; i < U.Rows; i++ {
            U.Set(i, j, -U.At(i, j))
        }
    }
}
lam := make([]float64, len(sigma))
for j, s := range sigma {
    lam[j] = s * s / float64(X.Rows-1)
}
```

`TestIrisEigenvalues` testi onu `bezdekIris.data` dosyasındaki 150 iris çiçeği üzerinde çalıştırır [@fisher1936; @anderson1935; @bezdek1999]. 4.2282, 0.2427, 0.0782 ve 0.0238 özdeğerlerini bulur. Birinci bileşen varyansın $\%92.46$'sını tutar ve @exr:eym-iris-share bunu kontrol etmenizi ister.

## Satırdan çok değişken

Bir gen ifadesi çalışmasında $n = 100$ örnek ve $p = 20\,000$ gen olabilir. O zaman $S$'nin mertebesi 20 000'dir, verinin rankı ise en çok 99'dur. Satırlar aynı bilgiyi taşıyan küçük bir matris verir: bu ciltteki Bölüm 1'den, merkezlenmiş satırların Gram matrisi.

::: proposition prop:eym-gram-trick (Merkezlenmiş satırların Gram matrisi)
$G = X_c X_c^{\mathsf T} \in \mathbb{R}^{n \times n}$ olsun. O zaman $G = U \Sigma^2 U^{\mathsf T}$'dir, dolayısıyla $G$'nin sıfırdan farklı özdeğerleri, $u_1, \dots, u_r$ özvektörleriyle, $\sigma_1^2, \dots, \sigma_r^2$'dir. $j \le r$ için yükler ve skorlar şunlardır:
$$ v_j = \frac{1}{\sigma_j} X_c^{\mathsf T} u_j , \qquad X_c v_j = \sigma_j u_j . $$ {#eq:eym-gram-trick}
$G$'yi ve özdeğerlerini oluşturmanın maliyeti $O(n^2 p + n^3)$ işlemdir; $S$ için ise $O(n p^2 + p^3)$'tür.
:::

::: lean prop:eym-gram-trick
:::

İspat, indirgenmiş tekil değer ayrışımını çarparak açar (@exr:eym-gram-trick). Genler için özdeğer probleminin mertebesi 20 000 yerine 100'dür. Önerme, maliyetinin düşündürdüğünden daha önemlidir. Skorlar veriye yalnızca merkezlenmiş satırların iç çarpımları yoluyla bağlıdır. @sec:eym-mds bunu, yalnızca uzaklıkları bilinen noktaları yerleştirmek için kullanır.

## Varyasyonel biçim

A1 temel doğrultuları birer birer buldu. A2'nin ve C3'ün iki sonucu $k$ tanesinin hepsini birden verir. $R_S(v) = v^{\mathsf T} S v / v^{\mathsf T} v$ Rayleigh bölümü, $v \ne 0$'ın doğrusu boyunca varyanstır. Courant ve Fischer teoremi (@thm:man-courant-fischer) şunu söyler:
$$ \lambda_k = \max_{\dim \mathcal{V} = k} \; \min_{v \in \mathcal{V}, \, v \ne 0} R_S(v) . $$ {#eq:eym-courant-fischer}
Demek ki $\lambda_k$, boyutu $k$ olan uygun bir alt uzayın her doğrusunun sahip olacağı garanti edilebilen en büyük varyanstır. Buna ulaşan alt uzay $V_k$'nin gerdiği uzaydır.

Varyansların toplamının da bir maksimum biçimi vardır. Ky Fan, simetrik bir $S$ ve $1 \le k \le p$ için şunu ispatladı [@fan1951]:
$$ \max \bigl\{ \operatorname{tr}(W^{\mathsf T} S W) : W \in \mathbb{R}^{p \times k}, \; W^{\mathsf T} W = I_k \bigr\} = \lambda_1 + \dots + \lambda_k , $$ {#eq:eym-trace-max}
ve maksimuma $W = V_k$'de ulaşılır. $\operatorname{tr}(W^{\mathsf T} S W) = \lVert X_c W \rVert_F^2 / (n - 1)$ izi, $W$'nin gerdiği uzay üzerindeki izdüşümlerin varyansıdır. Pisagor teoremi gereğince $\lVert X_c \rVert_F^2$, bu izdüşüm parçası ile gerilen uzaya olan uzaklıkların karelerinin toplamıdır. Demek ki @eq:eym-trace-max, @thm:best-subspace teoreminin başka bir biçimidir.

::: check chk:eym-svd
1. $n = 10$ satırlı merkezlenmiş bir veri matrisinin tekil değerleri 6, 3 ve 0'dır. $S$'nin özdeğerlerini ve birinci bileşenin payını bulun.
2. Bir program $v_j$'nin işaretini değiştiriyor. Neden $u_j$'nin işaretini de değiştirmelidir?
3. Verinin $n = 50$ satırı ve $p = 10\,000$ sütunu vardır. @prop:eym-gram-trick önermesinin yolu, mertebesi kaç olan hangi matrisi köşegenleştirir?
:::
