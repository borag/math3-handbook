---
title: Alıştırmalar
source: content/A1-linear-algebra/14-data-pca/exercises.md
source_hash: "c5d0c6d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pca-covariance-small {level=1}
$(1, 1)$, $(2, 3)$, $(3, 2)$ noktalarını alın.

1. Ortalamayı, merkezlenmiş veri $X_c$'yi ve kovaryans matrisi $S$'yi bulun.
2. Temel doğrultuları, bu doğrultular boyunca varyansları ve birincinin payını bulun.
3. $\mathbf{z}_1$ ve $\mathbf{z}_2$ skorlarını bulun ve $\mathbf{z}_1 \cdot \mathbf{z}_2 = 0$ olduğunu kontrol edin.
:::

::: exercise exr:pca-centring {level=1}
$X = \begin{bmatrix} 2 & 10 \\ 4 & 14 \\ 6 & 12 \\ 8 & 16 \end{bmatrix}$ olsun.

1. $\mathbf{m}$ ve $X_c$'yi bulun ve $X_c$'nin sütunlarının toplamının 0 olduğunu kontrol edin.
2. $I - \frac14\mathbf{1}\mathbf{1}^{\mathsf T}$ merkezleme matrisini açık olarak yazın ve bu matrisin $X$'i $X_c$'ye, $X_c$'yi de kendisine götürdüğünü kontrol edin.
3. İki özelliğin varyanslarını ve kovaryans matrisini bulun.
:::

::: exercise exr:pca-two-by-two {level=1}
Her kovaryans matrisi için temel doğrultuları, bu doğrultular boyunca varyansları ve birinci doğrultunun payını bulun.

1. $\begin{bmatrix} 4 & 0 \\ 0 & 9 \end{bmatrix}$
2. $\begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$
3. $\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}$
:::

::: exercise exr:pca-correlation {level=1}
1. @ex:pca-five-points içindeki beş noktanın korelasyon matrisini bulun.
2. $(1, 2)$, $(2, 4)$, $(3, 6)$ noktalarının ve $(1, 3)$, $(2, 2)$, $(3, 1)$ noktalarının korelasyonunu bulun.
3. İki özelliğin korelasyonunun, bunlardan birini santimetre yerine milimetre ile ölçtüğünüzde değişmediğini gösterin.
:::

::: exercise exr:pca-units {level=1}
Her $j$ için bir veri matrisinin $j$. özelliğini $c_j > 0$ sayısıyla çarpın. Böylece yeni veri, $D = \operatorname{diag}(c_1, \dots, c_d)$ olmak üzere $XD$ olur.

1. Yeni kovaryans matrisinin $DSD$ olduğunu gösterin. Varyanslar ve kovaryanslar nasıl değişir?
2. Beş noktanın ilk koordinatını mm, ikincisini cm ile ölçün: $D = \operatorname{diag}(10, 1)$. Yeni $S$'yi, onun birinci temel doğrultusunu ve bu doğrultunun payını bulun.
:::

::: exercise exr:pca-read-shares {level=1}
Dört özelliği olan bir veri kümesinin kovaryans matrisinin özdeğerleri $6$, $3$, $0.6$ ve $0.4$'tür.

1. Toplam varyansı ve her doğrultunun payını bulun.
2. Varyansın $\%90$'ı için kaç doğrultu tutarsınız? $\%95$'i için?
3. Son özdeğerin $0.4$ yerine 0 olduğunu düşünün. Bu, veri hakkında ne söylerdi?
:::

::: exercise exr:pca-plane-cloud {level=2 compute=true}
$\mathbb{R}^3$ içinde $(5, 7, 5)$, $(1, 5, 9)$, $(1, -1, -3)$, $(-3, -3, 1)$ noktalarını alın.

1. Ortalamayı ve $X_c$'yi bulun ve $X_c^{\mathsf T}X_c = \begin{bmatrix} 32 & 40 & 16 \\ 40 & 68 & 56 \\ 16 & 56 & 80 \end{bmatrix}$ olduğunu gösterin.
2. $(2, -2, 1)$ vektörünün $X_c$'nin sıfır uzayında olduğunu gösterin. Dört noktayı hangi düzlem içerir?
3. $(1, 2, 2)$ ve $(2, 1, -2)$ vektörlerinin $X_c^{\mathsf T}X_c$'nin özvektörleri olduğunu kontrol edin. Temel doğrultuları, varyansları ve skorları verin.
4. Go paketinin `PCA` fonksiyonunu dört nokta üzerinde çalıştırın ve sonuçları karşılaştırın.
:::

::: exercise exr:pca-standardized {level=2}
İki özelliğin varyansları 100 ve 1, kovaryansı 6'dır.

1. Korelasyonu ve standartlaştırılmış verinin kovaryans matrisini bulun.
2. Ham veri ve standartlaştırılmış veri için birinci temel doğrultuyu ve onun payını bulun.
3. Birinci özellik gram cinsinden bir kütle, ikincisi metre cinsinden bir uzunluksa hangi cevabı verirsiniz? İkisi de santimetre cinsinden uzunluksa?
:::

::: exercise exr:pca-scores-svd {level=2}
$X_c = U\Sigma W^{\mathsf T}$, merkezlenmiş verinin bir ince tekil değer ayrışımı olsun.

1. $\mathbf{z}_1, \dots, \mathbf{z}_d$ skor vektörlerinin ortogonal olduğunu, $\lVert \mathbf{z}_k \rVert = \sigma_k$ olduğunu ve her $\mathbf{z}_k$'nin elemanlarının toplamının 0 olduğunu gösterin.
2. @exr:pca-covariance-small içindeki üç nokta için $\sigma_1$, $\sigma_2$, $\mathbf{u}_1$ ve $\mathbf{u}_2$'yi bulun.
:::

::: exercise exr:pca-two-points {level=2}
Veri, $\mathbb{R}^d$ içindeki iki $\mathbf{p} \ne \mathbf{q}$ noktasından oluşsun.

1. $X_c$'yi bulun ve $S = \frac12(\mathbf{p} - \mathbf{q})(\mathbf{p} - \mathbf{q})^{\mathsf T}$ olduğunu gösterin.
2. Pozitif varyanslı temel doğrultuyu ve bu varyansı bulun.
3. @thm:best-subspace ve @prop:pca-through-mean içindeki en iyi doğru nedir?
:::

::: exercise exr:pca-best-line-small {level=2}
$(0, 0)$, $(1, 2)$, $(2, 1)$, $(3, 3)$ noktalarını alın.

1. PCA'nın en iyi doğrusunu ve ona olan uzaklıkların kareleri toplamını bulun.
2. $y$'nin $x$ üzerine regresyon doğrusunu ve dikey farkların kareleri toplamını bulun.
3. PCA doğrusuna olan dikey farkların kareleri toplamını ve regresyon doğrusuna olan dik uzaklıkların kareleri toplamını bulun.
:::

::: exercise exr:pca-reconstruct {level=2}
@ex:pca-five-points içindeki beş nokta için tek bir doğrultu tutun.

1. Her merkezlenmiş noktayı $z_{i1}\mathbf{w}_1$ ile değiştirin, ortalamayı geri ekleyin ve beş yeni noktayı yazın.
2. Eski ve yeni noktalar arasındaki uzaklıkların kareleri toplamını bulun ve bunu @eq:pca-best-sum ile karşılaştırın.
3. Hangi eski noktalar yerinden oynamaz? Neden?
:::

::: exercise exr:pca-covariance-psd {level=3 lean=true}
$X$, kovaryans matrisi $S$ olan $N \times d$ boyutlu bir veri matrisi olsun.

1. $S$'nin simetrik ve pozitif yarı tanımlı olduğunu ispatlayın.
2. $S$'nin ancak ve ancak $\operatorname{rank} X_c = d$ ise tersinir olduğunu ve $N \le d$ iken $S$'nin tekil olduğunu ispatlayın.
3. $\mathbf{w} \ne \mathbf{0}$ için $S\mathbf{w} = \mathbf{0}$ eşitliğinin ancak ve ancak bütün noktalar $\{\mathbf{x} : \mathbf{w} \cdot (\mathbf{x} - \mathbf{m}) = 0\}$ afin hiperdüzleminde olduğunda sağlandığını ispatlayın.
:::

::: exercise exr:pca-trace {level=3 lean=true}
1. Toplam varyansın $\operatorname{tr} S = \lVert X_c \rVert_F^2/(N - 1) = \lambda_1 + \dots + \lambda_d$ eşitliğini sağladığını ispatlayın.
2. $Q$, $d \times d$ boyutlu bir ortogonal matris olsun. $XQ$ verisinin satırları $Q^{\mathsf T}\mathbf{x}_i$'dir: yeni ortonormal eksenlerde aynı noktalar. Kovaryans matrisinin $Q^{\mathsf T}SQ$ olduğunu ve toplam varyansının $\operatorname{tr} S$ olduğunu ispatlayın.
:::

::: exercise exr:pca-regression-slopes {level=3}
İki özelliğin kovaryans matrisi $S = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ ve $b > 0$ olsun.

1. PCA'nın en iyi doğrusunun eğimi $\mu$'nün $b\mu^2 + (a - c)\mu - b = 0$ denklemini çözdüğünü gösterin.
2. $b/a \le \mu \le c/b$ olduğunu gösterin: eğim, $y$'nin $x$ üzerine regresyon doğrusunun eğimi ile $x$'in $y$ üzerine regresyon doğrusunun aynı düzlemdeki eğimi arasındadır.
3. Üç eğim ne zaman eşittir?
:::

::: exercise exr:pca-uncorrelated {level=3}
$Q = [\mathbf{q}_1 \cdots \mathbf{q}_d]$ bir ortogonal matris olsun ve $X_c\mathbf{q}_1, \dots, X_c\mathbf{q}_d$ yeni özelliklerinin korelasyonsuz olduğunu varsayın.

1. Her $\mathbf{q}_j$'nin $S$'nin bir özvektörü olduğunu ispatlayın.
2. $S$'nin özdeğerleri farklıysa $\mathbf{q}_j$'lerin, işaret ve sıra farkı dışında, temel doğrultular olduğunu ispatlayın.
3. Özdeğerlerin eşit olduğu ve korelasyonsuz özelliklerin bir programın döndürdüğü eksenlerden gelmediği bir örnek verin.
:::

::: exercise exr:pca-eigenfaces {level=4 compute=true source=turk1991}
Turk ve Pentland PCA'yı yüz resimlerine uyguladı. Her resim $X$'in bir satırıdır ve her piksel için bir özellik vardır, bu yüzden $d$, $N$'den çok daha büyüktür.

1. $\mathbf{u}$, $N \times N$ boyutlu $X_cX_c^{\mathsf T}$ matrisinin $\mu > 0$ özdeğerli bir birim özvektörü olsun. $\mathbf{w} = X_c^{\mathsf T}\mathbf{u}/\sqrt{\mu}$ vektörünün, $X_c^{\mathsf T}X_c$'nin aynı özdeğerli bir birim özvektörü olduğunu gösterin. $d \gg N$ iken bu yol neden daha ucuzdur?
2. Go'da $32 \times 32$ piksellik $N = 40$ resim yapın: $i$. resim $a_iF + b_iG + E_i$ olsun. Burada $F$ parlak bir disk, $G$ yatay bir çubuk, $a_i$ ve $b_i$ rastgele sayılar, $E_i$ küçük rastgele gürültüdür. `PCA`'yı çalıştırın. Kaç varyans öne çıkıyor? $\mathbf{w}_1$ ve $\mathbf{w}_2$'yi resim olarak çizin.
3. Turk ve Pentland'ın bir yüzü ilk doğrultulardaki skorlarla nasıl tanıdığını okuyun ve yöntemi bir paragrafta anlatın.
:::

::: exercise exr:pca-history {level=4 source=pearson1901}
Pearson'ın makalesini [@pearson1901] ve Hotelling'in makalesinin [@hotelling1933] ilk kısımlarını okuyun.

1. Pearson, $\mathbb{R}^3$ içinde en iyi doğruyu ve en iyi düzlemi bir elipsoidin eksenlerinden buldu. Bu bölümün hangi matrisi bu elipsoidi verir? @thm:best-subspace ile en iyi düzlemin $\mathbf{w}_3$'e dik olduğunu gösterin.
2. Hotelling, değişkenlerin en büyük varyanslı bileşimini aradı. @eq:pca-distance ile iki problemin neden aynı cevabı verdiğini açıklayın.
3. Hotelling korelasyonlarla, Pearson koordinatların kendisiyle çalıştı. Farkın ne zaman önem taşıdığını @sec:iris yardımıyla açıklayın.
:::

## Konuşalım

- Beş nokta ve bir çizimle, en büyük varyanslı doğrultunun ve noktalara en yakın doğrunun neden aynı olduğunu bir arkadaşınıza açıklayın. Sonra arkadaşınızın regresyon doğrusunun neden farklı bir doğru olduğunu açıklamasını isteyin.
- Bildiğiniz bir veri kümesi alın, örneğin bir sınıfın birkaç dersteki notları. Birinci temel doğrultuyu hesaplamadan önce tahmin edin. Bu doğrultunun skoru ne anlama gelirdi?
- PCA'dan önce ne zaman standartlaştıracağınızı, ne zaman standartlaştırmayacağınızı tartışın. Standartlaştırmanın önemli bir şeyi gizlediği bir örnek bulun.
- Küçük bir proje: on kişinin boylarını ve kulaç uzunluklarını toplayın, Go ile `PCA`'yı çalıştırın ve en iyi doğruyu regresyon doğrusuyla karşılaştırın. Boydan kulaç uzunluğunu tahmin etmek için hangi doğruyu kullanırdınız?
