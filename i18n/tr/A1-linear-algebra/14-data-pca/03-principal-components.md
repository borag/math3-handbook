---
title: Temel bileşenler
source: content/A1-linear-algebra/14-data-pca/03-principal-components.md
source_hash: "ff55deff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir özellik, $\mathbb{R}^d$ içinde bir doğrultudur, yani birim matrisin bir sütunudur. Her $\mathbf{w}$ birim vektörü, eski özelliklerin bir bileşimi olan yeni bir özellik verir: $i$. örnek $(\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}$ sayısını alır. Bu sayı, merkezlenmiş noktanın $\mathbf{w}$ doğrusu üzerindeki izdüşümünün işaretli uzunluğudur. İris verisinde $\mathbf{w} = (0, 0, 1, 1)/\sqrt2$, taç yaprak uzunluğunu ve taç yaprak genişliğini tek bir sayıda, bir tür taç yaprak büyüklüğünde birleştirir.

$N$ yeni sayı, $X_c\mathbf{w}$ vektörünü oluşturur. Elemanlarının toplamı 0'dır, çünkü $\mathbf{1}^{\mathsf T}X_c\mathbf{w} = 0$. Bu yüzden ortalamaları 0'dır ve @eq:pca-variance gereğince varyansları şudur:
$$ \frac{\lVert X_c\mathbf{w} \rVert^2}{N - 1} = \mathbf{w}^{\mathsf T}S\mathbf{w} . $$ {#eq:pca-variance-direction}
Bu, @thm:covariance-psd ispatındaki sayıdır. $S$'nin kuadratik formu, verinin her doğrultu boyunca varyansını verir. Beş nokta için ve $\mathbf{w} = (\cos\theta, \sin\theta)$ alınırsa,
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = 5\cos^2\theta + 8\cos\theta\sin\theta + 5\sin^2\theta = 5 + 4\sin 2\theta . $$
En büyük değeri olan 9'a $\theta = 45°$ iken, en küçük değeri olan 1'e $\theta = 135°$ iken ulaşır. @fig:variance-direction bunu çizer.

::: figure fig:variance-direction {fig=a1-variance-direction width=0.85}
(a) Merkezlenmiş beş nokta ve her $\mathbf{w} = (\cos\theta, \sin\theta)$ doğrultusu için, $\pm\mathbf{w}$ yönlerinde orijinden $\mathbf{w}^{\mathsf T}S\mathbf{w}/3$ uzaklıkta bir nokta. Eğri yer fıstığı biçimindedir. Orijinden en çok $(1, 1)$ doğrultusunda uzaklaşır; orada varyans 9'dur. En az $(-1, 1)$ doğrultusunda uzaklaşır; orada varyans 1'dir. (b) $5 + 4\sin 2\theta$ varyansı, $\theta$'ya göre, $0°$ ile $180°$ arasında.
:::

En büyük varyanslı doğrultu, noktaların en çok birbirinden ayrıldığı doğrultudur. Onu bulmak için birim vektörler üzerinde $\mathbf{w}^{\mathsf T}S\mathbf{w}$ ifadesini maksimize edin. Bu, Bölüm 12'deki Rayleigh problemidir ve @thm:rayleigh onu çözer: maksimum, $S$'nin en büyük özdeğeridir ve bir özvektörde elde edilir. Diğer özvektörler aynı problemi yan koşullarla çözer.

::: theorem thm:pca-variance (Bir doğrultu boyunca varyans)
$S$, bir veri matrisinin kovaryans matrisi olsun; özdeğerleri $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d \ge 0$ ve ortonormal özvektörleri $\mathbf{w}_1, \dots, \mathbf{w}_d$ olsun. Verinin bir $\mathbf{w}$ birim vektörü boyunca varyansı $\mathbf{w}^{\mathsf T}S\mathbf{w}$ sayısıdır ve

1. bütün birim vektörler üzerindeki en büyük değeri $\lambda_1$'dir; bu değere $\mathbf{w} = \mathbf{w}_1$ iken ulaşılır;
2. $k = 2, \dots, d$ için, $\mathbf{w}_1, \dots, \mathbf{w}_{k-1}$ vektörlerine dik birim vektörler üzerindeki en büyük değeri $\lambda_k$'dir; bu değere $\mathbf{w} = \mathbf{w}_k$ iken ulaşılır.
:::

::: proof
İlk cümle @eq:pca-variance-direction ile aynıdır. @thm:covariance-psd ve spektral teorem gereğince özdeğerler gerçektir ve en az 0'dır; ayrıca $W = [\mathbf{w}_1 \cdots \mathbf{w}_d]$ ortogonal matrisi ile $S = W\Lambda W^{\mathsf T}$ olur. $\mathbf{y} = W^{\mathsf T}\mathbf{w}$ alalım; yani $y_j = \mathbf{w}_j \cdot \mathbf{w}$. @cor:principal-axes gereğince,
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \lambda_1y_1^2 + \dots + \lambda_dy_d^2 , $$
ve $W^{\mathsf T}$ uzunlukları koruduğu için $y_1^2 + \dots + y_d^2 = \lVert \mathbf{w} \rVert^2 = 1$ olur. $\mathbf{w}$, $\mathbf{w}_1, \dots, \mathbf{w}_{k-1}$ vektörlerine dik ise $y_1 = \dots = y_{k-1} = 0$ olur ve
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \lambda_ky_k^2 + \dots + \lambda_dy_d^2 \le \lambda_k(y_k^2 + \dots + y_d^2) = \lambda_k . $$
$\mathbf{w} = \mathbf{w}_k$ iken $\mathbf{y}$ vektörü $\mathbf{e}_k$'dir ve değer $\lambda_k$'dir. $k = 1$ için yan koşul yoktur ve bu, 1. maddedir.
:::

::: lean thm:pca-variance
:::

::: definition def:principal-direction (Temel doğrultular)
$S$, bir veri matrisinin kovaryans matrisi olsun; özdeğerleri $\lambda_1 \ge \dots \ge \lambda_d$ ve ortonormal özvektörleri $\mathbf{w}_1, \dots, \mathbf{w}_d$ olsun. $\mathbf{w}_k$ vektörü verinin $k$. **temel doğrultu**sudur (principal direction) ve $\lambda_k$ bu doğrultu boyunca varyanstır.
:::

::: lean def:principal-direction
:::

Birçok kitap $\mathbf{w}_k$ vektörüne $k$. temel bileşen der. Bazıları bu adı bir sonraki tanımdaki yeni özelliğe verir; bu nedenle biz bu addan kaçınırız. Özdeğerler farklı olduğunda her $\mathbf{w}_k$, işareti farkıyla tektir. İki özdeğer eşit olduğunda, özuzaylarının herhangi bir ortonormal tabanı işe yarar ve doğrultular tek değildir.

::: definition def:principal-score (Skorlar)
$\mathbf{w}_1, \dots, \mathbf{w}_d$, ortalaması $\mathbf{m}$ olan bir $X$ veri matrisinin temel doğrultuları olsun. $i$. örneğin $k$. doğrultudaki **skor**u (score) $z_{ik} = (\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}_k$ sayısıdır. $k$. doğrultudaki skorların vektörü $\mathbf{z}_k = X_c\mathbf{w}_k$, bütün skorların matrisi ise $Z = X_cW$ olur.
:::

::: lean def:principal-score
:::

Skorlar, merkezlenmiş noktaların $\mathbf{w}_1, \dots, \mathbf{w}_d$ ortonormal tabanındaki koordinatlarıdır. $W$ ortogonal olduğu için $X_c = ZW^{\mathsf T}$ olur ve her merkezlenmiş nokta $\mathbf{x}_i - \mathbf{m} = z_{i1}\mathbf{w}_1 + \dots + z_{id}\mathbf{w}_d$ biçimindedir. Yeni eksenlerin bir özelliği daha vardır: iki farklı eksendeki skorların kovaryansı 0'dır. Gerçekten, skor sütunlarının toplamı 0'dır ve kovaryans matrisleri
$$ \frac{1}{N - 1}Z^{\mathsf T}Z = W^{\mathsf T}\Bigl(\frac{1}{N - 1}X_c^{\mathsf T}X_c\Bigr)W = W^{\mathsf T}SW = \Lambda . $$ {#eq:pca-scores-uncorrelated}
Eski eksenlerde özellikler birbiriyle örtüşür: bir çiçeğin taç yaprak uzunluğu ve çanak yaprak uzunluğu kısmen aynı hikâyeyi anlatır. Yeni eksenlerde hiçbir skor, başka bir skorun doğrusal bir parçasını taşımaz. @exr:pca-uncorrelated, özdeğerler farklı olduğunda bu özelliğin yalnızca temel doğrultularda bulunduğunu gösterir.

::: example ex:pca-five-directions
Beş nokta için $S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$ matrisinin özdeğerleri 9 ve 1'dir; $\mathbf{w}_1 = (1, 1)/\sqrt2$ ve $\mathbf{w}_2 = (-1, 1)/\sqrt2$ olur. $X_c$ matrisinin satırları $(-3, -3)$, $(-1, -1)$, $(0, 0)$, $(1, 3)$, $(3, 1)$ olduğundan
$$ \mathbf{z}_1 = \tfrac{1}{\sqrt2}(-6, -2, 0, 4, 4), \qquad \mathbf{z}_2 = \tfrac{1}{\sqrt2}(0, 0, 0, 2, -2) . $$
Kontrol: $\lVert \mathbf{z}_1 \rVert^2/4 = 72/8 = 9$ ve $\lVert \mathbf{z}_2 \rVert^2/4 = 8/8 = 1$, yani iki özdeğer; ayrıca $\mathbf{z}_1 \cdot \mathbf{z}_2 = 0$.
:::

@fig:projection-scores skorları uzunluk olarak gösterir. $z_{i1}$ skoru, ortalamadan, $i$ noktasından $\mathbf{w}_1$ doğrusuna inen dikmenin ayağına olan işaretli uzaklıktır. İkinci skor $z_{i2}$, bu dikmenin işaretli uzunluğudur. Pisagor teoremine göre $z_{i1}^2 + z_{i2}^2 = \lVert \mathbf{x}_i - \mathbf{m} \rVert^2$ olur. Bu ayırma @sec:best-subspace kısmında yeniden karşımıza çıkar.

::: figure fig:projection-scores {fig=a1-projection-scores width=0.7}
Merkezlenmiş beş nokta ve $\mathbf{w}_1 = (1, 1)/\sqrt2$ doğrusu. Her nokta, doğru üzerindeki izdüşümüne bağlanmıştır. İzdüşümler, birinci skorlar olan $-3\sqrt2$, $-\sqrt2$, $0$, $2\sqrt2$, $2\sqrt2$ konumlarındadır ve bağlayan doğru parçalarının uzunlukları, ikinci skorların büyüklükleri olan $0$, $0$, $0$, $\sqrt2$, $\sqrt2$ sayılarıdır.
:::

## Her doğrultu ne kadarını açıklar

$W$ ortogonal olduğu için $\operatorname{tr}\Lambda = \operatorname{tr}(W^{\mathsf T}SW) = \operatorname{tr} S$ olur (@exr:pca-trace). Yani özdeğerlerin toplamı toplam varyansa eşittir: yeni eksenler aynı toplamı kendi aralarında, azalan paylarla paylaşır.

::: definition def:explained-variance (Açıklanan varyans)
$\lambda_1 \ge \dots \ge \lambda_d$, $\operatorname{tr} S > 0$ olan $S$ kovaryans matrisinin özdeğerleri olsun. $k$. doğrultunun **açıklanan varyans**ı (explained variance) $\lambda_k$'dir ve toplamdaki payı $\lambda_k/(\lambda_1 + \dots + \lambda_d)$ sayısıdır. İlk $k$ doğrultu $(\lambda_1 + \dots + \lambda_k)/\operatorname{tr} S$ payını açıklar.
:::

::: lean def:explained-variance
:::

Beş nokta için ilk doğrultu toplam varyansın $9/10 = \%90$'ını açıklar. Her noktayı $\mathbf{w}_1$ doğrusu üzerindeki izdüşümüyle değiştirirseniz, her nokta için iki sayı yerine bir sayı tutarsınız ve varyansın $\%90$'ını korursunuz. Çok boyutlu veriler çoğunlukla aynı biçimde davranır: birkaç doğrultu varyansın büyük kısmını açıklar ve bu doğrultulardaki skorlar her örneğin kısa bir özetidir. Yaygın bir kural, payı belirlenen bir düzeye, örneğin $\%90$'a ya da $\%95$'e ulaşan en küçük $k$ değerini tutar. Başka bir kural payları $k$'ye göre çizer ve eğrinin düzleştiği yerde durur. @sec:iris ikisini de uygular.

::: pitfall pit:pca-sign
Bir program $\mathbf{w}_k$ yerine $-\mathbf{w}_k$ verebilir; o zaman $k$. doğrultudaki bütün skorların işareti değişir. İki cevap da doğrudur. İki programın çıktısını ya da bir programın verinin iki sürümü üzerindeki çıktısını karşılaştırıyorsanız, önce işaretler için bir kural belirleyin. Bu bölümün Go paketi her $\mathbf{w}_k$ vektörünün en büyük elemanını pozitif yapar.
:::

::: check chk:pca-principal
1. Bir kovaryans matrisi $\begin{bmatrix} 3 & 0 \\ 0 & 7 \end{bmatrix}$ olsun. Temel doğrultuları, bu doğrultular boyunca varyansları ve birincinin payını verin.
2. Beş nokta için $\mathbf{w} = (1, 0)$ ve $\mathbf{w} = (3, 4)/5$ doğrultuları boyunca varyansı bulun ve 9 ile karşılaştırın.
3. $3 \times 3$ boyutlu bir kovaryans matrisinin özdeğerleri 5, 3 ve 2'dir. İlk iki doğrultu hangi payı açıklar?
:::
