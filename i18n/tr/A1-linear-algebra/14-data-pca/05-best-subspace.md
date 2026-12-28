---
title: En iyi alt uzay
source: content/A1-linear-algebra/14-data-pca/05-best-subspace.md
source_hash: "2682da05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1901'de Karl Pearson bir geometri sorusu sordu: verilen bir nokta bulutuna en yakın doğru hangisidir [@pearson1901]? Yakınlığı, noktalardan doğruya inen dik uzaklıkların karelerinin toplamıyla ölçtü. Aynı soru bir düzlem için ya da herhangi bir $k$ boyutlu alt uzay için de anlamlıdır. Cevabı, ilk $k$ temel doğrultunun germesidir ve ispatı Bölüm 13'teki Eckart-Young teoremidir.

Merkezlenmiş $\mathbf{y}_i = \mathbf{x}_i - \mathbf{m}$ noktalarını, yani $X_c$ matrisinin satırlarını ve $\mathbb{R}^d$ içinde $k$ boyutlu bir $V$ alt uzayını alın. $d \times k$ boyutlu $Q$ matrisinin sütunları $V$'nin bir ortonormal tabanı olsun. @prop:orth-projection-formula gereğince $\mathbf{y}$'nin $V$ üzerine izdüşümü $QQ^{\mathsf T}\mathbf{y}$'dir ve @thm:best-approximation gereğince bu, $V$'nin $\mathbf{y}$'ye en yakın noktasıdır. Pisagor teoremine göre
$$ \operatorname{dist}(\mathbf{y}, V)^2 = \lVert \mathbf{y} - QQ^{\mathsf T}\mathbf{y} \rVert^2 = \lVert \mathbf{y} \rVert^2 - \lVert Q^{\mathsf T}\mathbf{y} \rVert^2 . $$ {#eq:pca-distance}
$X_cQQ^{\mathsf T}$ matrisinin $i$. satırı $(QQ^{\mathsf T}\mathbf{y}_i)^{\mathsf T}$'dir. Bu yüzden bütün noktaların uzaklık karelerinin toplamı bir Frobenius normudur:
$$ \sum_{i=1}^{N} \operatorname{dist}(\mathbf{y}_i, V)^2 = \lVert X_c - X_cQQ^{\mathsf T} \rVert_F^2 . $$ {#eq:pca-distance-sum}

::: theorem thm:best-subspace (En iyi alt uzay)
$X_c$, $N \times d$ boyutlu bir veri matrisinin merkezlenmiş verisi olsun; temel doğrultuları $\mathbf{w}_1, \dots, \mathbf{w}_d$ ve varyansları $\lambda_1 \ge \dots \ge \lambda_d$ olsun. $1 \le k \le d$ olsun. $\mathbb{R}^d$ içindeki $k$ boyutlu bütün $V$ alt uzayları arasında, $X_c$'nin satırlarından $V$'ye olan uzaklıkların kareleri toplamı en küçük değerini $V_k = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$ için alır. En küçük toplam şudur:
$$ (N - 1)(\lambda_{k+1} + \dots + \lambda_d) = \sigma_{k+1}^2 + \sigma_{k+2}^2 + \dots . $$ {#eq:pca-best-sum}
:::

::: proof
@thm:pca-svd içindeki gibi $X_c = U\Sigma W^{\mathsf T}$ olsun ve rankı $r$ olsun. $k$ boyutlu her $V$ için $B = X_cQQ^{\mathsf T}$ matrisinin rankı en çok $k$'dir, çünkü $QQ^{\mathsf T}$ matrisinin rankı $k$'dir. $k < r$ ise @thm:eckart-young teoreminin Frobenius kısmından şu elde edilir:
$$ \lVert X_c - B \rVert_F^2 \ge \sigma_{k+1}^2 + \dots + \sigma_r^2 . $$
$V = V_k$ için $Q = W_k = [\mathbf{w}_1 \cdots \mathbf{w}_k]$ alın. O zaman @thm:pca-svd teoreminin 3. maddesine göre $X_cW_k = [\sigma_1\mathbf{u}_1 \cdots \sigma_k\mathbf{u}_k]$ olur. Dolayısıyla $B = \sigma_1\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{w}_k^{\mathsf T}$, $X_c$'nin kesilmiş tekil değer ayrışımıdır ve sınıra ulaşılır. $k \ge r$ ise bu $B$ matrisi $X_c$'nin kendisidir ve toplam, olabilecek en küçük değer olan 0'dır. @eq:pca-distance-sum gereğince uzaklık karelerinin toplamı $\lVert X_c - B \rVert_F^2$'dir ve @thm:pca-svd teoreminin 2. maddesine göre $\sigma_j^2 = (N - 1)\lambda_j$'dir.
:::

::: lean thm:best-subspace
:::

İspat, izdüşümün veriye ne yaptığını gösterir. Her merkezlenmiş noktayı, $k$ skoruyla yazılmış $V_k$ üzerindeki izdüşümüyle değiştirin. Sonuç $X_cW_kW_k^{\mathsf T}$ matrisidir; bu, $X_c$'ye rankı $k$ olan en iyi yaklaşımdır. Bu matris $\lambda_1 + \dots + \lambda_k$ varyansını korur ve @eq:pca-distance gereğince kaybettiği varyans tam olarak geri kalanıdır. Uzaklıkların küçük olması ile korunan varyansın büyük olması, iki yönden görülen aynı hedeftir.

Teorem, orijinden geçen alt uzayları ve merkezlenmiş veriyi ele alır. Genel konumdaki bir doğru ya da düzlem, $\mathbf{c} + V$ biçiminde bir afin alt uzaydır. Sıradaki sonuç, en iyisinin ortalamadan geçtiğini gösterir; yani merkezleme hiçbir şey kaybettirmez.

::: proposition prop:pca-through-mean (En iyi afin alt uzay ortalamadan geçer)
$V$, $\mathbb{R}^d$ içinde bir alt uzay ve $\mathbf{c}$ bir nokta olsun. $\mathbf{x}_1, \dots, \mathbf{x}_N$ noktalarının $\mathbf{c} + V$ afin alt uzayına uzaklık kareleri toplamı, $\mathbf{m} + V$'ye uzaklık kareleri toplamından küçük değildir. Eşitlik yalnızca $\mathbf{m}$ noktası $\mathbf{c} + V$ içinde olduğunda sağlanır.
:::

::: proof
$P$, $V^{\perp}$ üzerine izdüşüm olsun. $\mathbf{x}$'ten $\mathbf{c} + V$'ye uzaklık $\lVert P(\mathbf{x} - \mathbf{c}) \rVert$'dir. $\mathbf{x}_i - \mathbf{c} = (\mathbf{x}_i - \mathbf{m}) + (\mathbf{m} - \mathbf{c})$ yazın. O zaman
$$ \sum_i \lVert P(\mathbf{x}_i - \mathbf{c}) \rVert^2 = \sum_i \lVert P(\mathbf{x}_i - \mathbf{m}) \rVert^2 + 2\Bigl(P\sum_i (\mathbf{x}_i - \mathbf{m})\Bigr) \cdot P(\mathbf{m} - \mathbf{c}) + N\lVert P(\mathbf{m} - \mathbf{c}) \rVert^2 . $$
Ortadaki terim 0'dır, çünkü $\sum_i (\mathbf{x}_i - \mathbf{m}) = \mathbf{0}$. Son terim en az 0'dır ve yalnızca $\mathbf{m} - \mathbf{c}$ vektörü $V$ içinde olduğunda, yani $\mathbf{m}$ noktası $\mathbf{c} + V$ içinde olduğunda 0'dır.
:::

::: lean prop:pca-through-mean
:::

Demek ki $k$ boyutlu en iyi afin alt uzay $\mathbf{m} + V_k$'dir. $k = 0$ için bu, yalnızca $\mathbf{m}$ noktasından oluşur: @ex:lsq-mean içinde sayılar için bulunduğu gibi, ortalama, kareler toplamı bakımından veriye en yakın noktadır.

## En iyi doğru ve regresyon doğrusu

Beş nokta için en iyi doğru $\mathbf{m} + t\mathbf{w}_1$ doğrusudur; bu, $(4, 5)$ noktasından geçen ve eğimi 1 olan $y = x + 1$ doğrusudur. @eq:pca-best-sum gereğince uzaklık karelerinin toplamı $(5 - 1)\lambda_2 = 4$'tür. @ex:pca-five-directions bunu doğrular: ikinci skorlar $0, 0, 0, \sqrt2, -\sqrt2$'dir ve kareleri toplamı 4 eder.

Bölüm 11'deki regresyon doğrusu farklı bir doğrudur. @eq:lsq-regression-line gereğince eğimi $s_{12}/s_1^2 = 4/5 = 0.8$'dir ve o da ortalamadan geçer. Dikey farkların kareleri toplamını en küçük yapar: bu toplam regresyon doğrusu için 7.2, PCA'nın en iyi doğrusu için 8'dir. Her dikey fark, dik uzaklığın $\sqrt{1 + 0.8^2}$ katıdır; bu yüzden regresyon doğrusuna olan dik uzaklıkların kareleri toplamı $7.2/1.64 \approx 4.39$ olur ve 4'ten büyüktür. Her doğru kendi ölçütünde kazanır. @fig:best-line ikisini ve ayrıca $x$'in $y$ üzerine, eğimi $5/4$ olan regresyon doğrusunu gösterir.

::: figure fig:best-line {fig=a1-best-line width=0.95}
(a) Beş nokta ve PCA'nın en iyi doğrusu $y = x + 1$, dik uzaklıklarla birlikte; karelerinin toplamı 4'tür. (b) $y$'nin $x$ üzerine regresyon doğrusu $y = 0.8x + 1.8$, dikey farklarla birlikte; karelerinin toplamı 7.2'dir. Kesikli doğru, $x$'in $y$ üzerine regresyon doğrusudur ve eğimi $1.25$'tir. Üç doğru da $(4, 5)$ ortalamasından geçer ve PCA doğrusu iki regresyon doğrusunun arasında kalır.
:::

İki doğru arasındaki seçim, hatalar hakkında bir seçimdir. Regresyon, $x$'in tam olarak bilindiğini ve hataların $y$'de olduğunu varsayar; @pit:lsq-vertical bu konuda uyarır. $x$ ile $y$'nin rollerinin yerini değiştirirseniz başka bir doğru elde edersiniz. PCA doğrusu iki koordinata aynı biçimde davranır ve rollerin yerini değiştirdiğinizde değişmez. İki koordinat da aynı büyüklükte hata taşıyorsa ve hiçbiri ötekinin nedeni değilse uygun seçim budur. Koordinatların birimleri karşılaştırılabilir değilse yanlış bir seçimdir, çünkü birim değişimi doğruyu döndürür (@pit:pca-units). @exr:pca-regression-slopes, PCA eğiminin her zaman iki regresyon doğrusunun eğimleri arasında kaldığını gösterir.

::: check chk:pca-best-subspace
1. $\mathbb{R}^3$ içinde 21 örneklik bir veri kümesinin temel doğrultuları boyunca varyansları 6, 2 ve 0.5'tir. Merkezlenmiş noktalardan en iyi doğruya ve en iyi düzleme olan uzaklık karelerinin toplamını bulun.
2. 1\. sorudaki üçüncü varyansın 0.5 yerine 0 olduğunu varsayın. En iyi düzlem üzerindeki izdüşümlerin merkezlenmiş noktaların kendileri olduğunu gösterin.
3. Beş nokta için, ortalamadan geçen ve doğrultusu $(1, 0)$ olan doğruya uzaklık karelerinin toplamını bulun ve 4 ile karşılaştırın.
:::
