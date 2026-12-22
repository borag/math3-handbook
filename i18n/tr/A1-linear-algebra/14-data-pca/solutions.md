---
title: Çözümler
source: content/A1-linear-algebra/14-data-pca/solutions.md
source_hash: "373cb927"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pca-data-matrix
1. Ortalama $(4, 2)$'dir ve $X_c$ matrisinin satırları $(-2, -2)$, $(0, -1)$, $(2, 3)$'tür. Sütunların toplamı $-2 + 0 + 2 = 0$ ve $-2 - 1 + 3 = 0$'dır.
2. $s_1^2 = (4 + 0 + 4)/2 = 4$ ve $s_2^2 = (4 + 1 + 9)/2 = 7$.
3. Milimetre cinsinden bir uzunluk, santimetre cinsinden uzunluğun 10 katıdır, bu yüzden varyans $100 \cdot 4 = 400\ \text{mm}^2$ olur.
:::

::: answer chk:pca-covariance
1. $X_c^{\mathsf T}X_c = \begin{bmatrix} 8 & 10 \\ 10 & 14 \end{bmatrix}$, dolayısıyla $S = \begin{bmatrix} 4 & 5 \\ 5 & 7 \end{bmatrix}$. Korelasyon $5/(2\sqrt7) \approx 0.945$'tir.
2. Hayır. @thm:covariance-psd gereğince $N \ge d + 1 = 4$ olmalıdır.
3. Korelasyon $-1$ ile $1$ arasındadır, bu yüzden $|s_{12}| \le s_1s_2 = 2 \cdot 3 = 6$. Kovaryans $-6$ ile $6$ arasındadır ve iki uç da bir doğru üzerindeki noktalar için gerçekleşir.
:::

::: answer chk:pca-principal
1. $\mathbf{w}_1 = (0, 1)$ ve varyansı 7, $\mathbf{w}_2 = (1, 0)$ ve varyansı 3'tür. Birincisi $7/10 = \%70$'ini açıklar.
2. $(1, 0)$ boyunca varyans $s_1^2 = 5$'tir. $(3, 4)/5$ boyunca varyans $(5 \cdot 9 + 8 \cdot 12 + 5 \cdot 16)/25 = 221/25 = 8.84$'tür. İkisi de 9'dan küçüktür, @thm:pca-variance içinde söylendiği gibi.
3. $(5 + 3)/10 = \%80$.
:::

::: answer chk:pca-svd
1. $N - 1 = 10$, bu yüzden varyanslar $100/10 = 10$, $25/10 = 2.5$ ve $0$'dır. Toplam varyans $12.5$'tir.
2. En çok $\min(N - 1, d) = 2$.
3. $6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T}$ matrisinin 4. satırı $6 \cdot \frac{2}{3\sqrt2} \cdot \frac{1}{\sqrt2}(1, 1) = (2, 2)$, $2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$ matrisinin 4. satırı $2 \cdot \frac{1}{\sqrt2} \cdot \frac{1}{\sqrt2}(-1, 1) = (-1, 1)$'dir. Toplam $(1, 3)$ olur.
:::

::: answer chk:pca-best-subspace
1. Burada $N - 1 = 20$. En iyi doğrunun toplamı $20(2 + 0.5) = 50$, en iyi düzlemin toplamı $20 \cdot 0.5 = 10$'dur.
2. $\mathbf{w}_3$ üzerindeki skorların varyansı 0 ve ortalaması 0'dır, bu yüzden hepsi 0'dır. Merkezlenmiş her nokta $z_{i1}\mathbf{w}_1 + z_{i2}\mathbf{w}_2$ biçimindedir, yani düzlemin bir noktasıdır ve izdüşüm onu yerinden oynatmaz.
3. Bu doğruya uzaklık $|y_i - 5|$'tir, dolayısıyla toplam $9 + 1 + 0 + 9 + 1 = 20$ olur. Bu, $(N - 1)\,\mathbf{e}_2^{\mathsf T}S\mathbf{e}_2 = 4 \cdot 5$'tir ve en küçük toplam olan 4'ün beş katıdır.
:::

::: answer chk:pca-iris
1. $\%1.7 + \%0.5 = \%2.2$ ya da $(0.0782 + 0.0238)/4.573 \approx \%2.2$.
2. Özdeğerlerin toplamı izdir. Standartlaştırılmış her özelliğin varyansı 1'dir, bu yüzden $R$ matrisinin izi $1 + 1 + 1 + 1 = 4$'tür.
3. On iki noktanın ortalaması $\mathbf{0}$'dır, çünkü tam bir turda $\cos 30k°$ ve $\sin 30k°$ toplamları 0'dır. $\sum\cos^2 30k°$ ve $\sum\sin^2 30k°$ toplamları eşittir ve toplamları 12'dir, bu yüzden her biri 6'dır. $\sum\cos 30k°\sin 30k° = \frac12\sum\sin 60k°$ toplamı 0'dır. Böylece $X_c^{\mathsf T}X_c = 6I$ ve $S = \frac{6}{11}I$ olur.
:::

## Alıştırmalar

::: solution exr:pca-covariance-small
1. $\mathbf{m} = (2, 2)$. $X_c$ matrisinin satırları $(-1, -1)$, $(0, 1)$, $(1, 0)$'dır, bu yüzden $X_c^{\mathsf T}X_c = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ve $S = \begin{bmatrix} 1 & 0.5 \\ 0.5 & 1 \end{bmatrix}$.
2. $\mathbf{w}_1 = (1, 1)/\sqrt2$ ve varyansı $1.5$, $\mathbf{w}_2 = (-1, 1)/\sqrt2$ ve varyansı $0.5$'tir. Birincisi $1.5/2 = \%75$'ini açıklar.
3. $\mathbf{z}_1 = X_c\mathbf{w}_1 = (-2, 1, 1)/\sqrt2$ ve $\mathbf{z}_2 = (0, 1, -1)/\sqrt2$. İç çarpımları $(0 + 1 - 1)/2 = 0$'dır.
:::

::: solution exr:pca-centring
1. $\mathbf{m} = (5, 13)$ ve $X_c$ matrisinin satırları $(-3, -3)$, $(-1, 1)$, $(1, -1)$, $(3, 3)$'tür. İki sütunun toplamı da 0'dır.
2. Merkezleme matrisinin köşegeninde $\frac34$, diğer yerlerde $-\frac14$ vardır. $X$ ile çarpımın 1. satırı $\frac34(2, 10) - \frac14(4 + 6 + 8, 14 + 12 + 16) = (1.5 - 4.5, 7.5 - 10.5) = (-3, -3)$'tür, diğer satırlar da aynı biçimde bulunur. $X_c$'ye uygulandığında sütun ortalamalarını çıkarır ve bunlar 0'dır, bu yüzden hiçbir şeyi değiştirmez.
3. $X_c$ matrisinin iki sütununun da uzunluğunun karesi 20'dir, bu yüzden iki varyans da $20/3$'tür. Kovaryans $(9 - 1 - 1 + 9)/3 = 16/3$'tür ve $S = \frac13\begin{bmatrix} 20 & 16 \\ 16 & 20 \end{bmatrix}$.
:::

::: solution exr:pca-two-by-two
1. $\mathbf{w}_1 = (0, 1)$ ve varyansı 9, $\mathbf{w}_2 = (1, 0)$ ve varyansı 4'tür. Pay $9/13 \approx \%69$'dur. Büyük varyans, ikinci özellik olmasına rağmen ilk sıradadır.
2. Karakteristik polinom $\lambda^2 - 7\lambda + 6$'dır ve kökleri 6 ile 1'dir. O hâlde $\mathbf{w}_1 = (2, 1)/\sqrt5$ ve $\mathbf{w}_2 = (-1, 2)/\sqrt5$, pay ise $6/7 \approx \%86$'dır.
3. Her birim vektör, özdeğeri 2 olan bir özvektördür. Her ortonormal ikili işe yarar ve birincinin payı $\%50$'dir.
:::

::: solution exr:pca-correlation
1. $r_{12} = 4/\sqrt{5 \cdot 5} = 0.8$, bu yüzden matris $\begin{bmatrix} 1 & 0.8 \\ 0.8 & 1 \end{bmatrix}$'dir.
2. Birinci küme için merkezlenmiş sütunlar $(-1, 0, 1)$ ve $(-2, 0, 2)$'dir ve $r = 4/\sqrt{2 \cdot 8} = 1$. İkincisi için $(-1, 0, 1)$ ve $(1, 0, -1)$'dir ve $r = -1$. İki küme de bir doğru üzerindedir.
3. $s_{12}$ kovaryansı ve $s_1$ standart sapması 10 katına çıkar ve çarpanlar $s_{12}/(s_1s_2)$ içinde sadeleşir.
:::

::: solution exr:pca-units
1. Yeni merkezlenmiş veri $X_cD$'dir, bu yüzden yeni kovaryans matrisi $DX_c^{\mathsf T}X_cD/(N - 1) = DSD$ olur. $(j, k)$ elemanı $c_jc_ks_{jk}$'dir: $j$. özelliğin varyansı $c_j^2$ ile, $j$. ve $k$. özelliklerin kovaryansı $c_jc_k$ ile çarpılır.
2. $DSD = \begin{bmatrix} 500 & 40 \\ 40 & 5 \end{bmatrix}$ ve özdeğerleri $(505 \pm \sqrt{251425})/2$, yaklaşık $503.2$ ve $1.79$'dur. Birinci doğrultu yaklaşık $(0.997, 0.080)$'dır, birinci eksenle $4.6°$ açı yapar ve varyansın $\%99.6$'sını açıklar. Birim değişikliği birinci doğrultuyu $45°$'den neredeyse birinci eksenin üzerine döndürmüştür.
:::

::: solution exr:pca-read-shares
1. Toplam $10$'dur ve paylar $\%60$, $\%30$, $\%6$ ve $\%4$'tür.
2. İki doğrultu $\%90$ verir. Üç doğrultu $\%96$ verir, bu yüzden $\%95$ için üç doğrultu gerekir.
3. Özvektörü $\mathbf{w}_4$ olan bir 0 özdeğeri, $\mathbf{w}_4$ üzerindeki bütün skorların 0 olması demektir: her nokta $\mathbf{w}_4 \cdot (\mathbf{x}_i - \mathbf{m}) = 0$ koşulunu sağlar. Veri $\mathbb{R}^4$ içinde bir hiperdüzlemdedir ve özelliklerin bir bileşimi sabittir.
:::

::: solution exr:pca-plane-cloud
1. $\mathbf{m} = (1, 2, 3)$ ve $X_c$ matrisinin satırları $(4, 5, 2)$, $(0, 3, 6)$, $(0, -3, -6)$, $(-4, -5, -2)$'dir. Örneğin $X_c^{\mathsf T}X_c$ matrisinin $(1, 2)$ elemanı $20 + 0 + 0 + 20 = 40$'tır.
2. $X_c(2, -2, 1) = (8 - 10 + 2, 0 - 6 + 6, 0 + 6 - 6, -8 + 10 - 2) = \mathbf{0}$. Yani $2x - 2y + z$ dört noktada da aynı değeri alır, ortalamadaki değer $2 - 4 + 3 = 1$'dir. Düzlem $2x - 2y + z = 1$'dir.
3. $X_c^{\mathsf T}X_c(1, 2, 2) = (144, 288, 288)$ ve $X_c^{\mathsf T}X_c(2, 1, -2) = (72, 36, -72)$, bu yüzden özdeğerler 144 ve 36'dır, üçüncüsü 0'dır. $N - 1 = 3$ ile: $\mathbf{w}_1 = (1, 2, 2)/3$ ve varyansı 48, $\mathbf{w}_2 = (2, 1, -2)/3$ ve varyansı 12, $\mathbf{w}_3 = (2, -2, 1)/3$ ve varyansı 0'dır. Skorlar $\mathbf{z}_1 = (6, 6, -6, -6)$, $\mathbf{z}_2 = (3, -3, 3, -3)$ ve $\mathbf{z}_3 = \mathbf{0}$'dır.
4. Paketin `TestPlaneCloud` testi bunu yapar. Program 48 ve 12 varyanslarını ve yuvarlama hataları büyüklüğünde bir üçüncü sayıyı verir, doğrultular da yuvarlama hataları farkıyla aynıdır.
:::

::: solution exr:pca-standardized
1. $r = 6/(10 \cdot 1) = 0.6$ ve standartlaştırılmış verinin kovaryans matrisi $\begin{bmatrix} 1 & 0.6 \\ 0.6 & 1 \end{bmatrix}$'dir.
2. Ham veri: özdeğerler $(101 \pm \sqrt{9945})/2$, yaklaşık $100.36$ ve $0.64$'tür. Birinci doğrultu yaklaşık $(0.998, 0.060)$'tır, neredeyse yalnızca birinci özelliktir ve payı $\%99.4$'tür. Standartlaştırılmış veri: özdeğerler $1.6$ ve $0.4$'tür, birinci doğrultu $(1, 1)/\sqrt2$'dir ve payı $\%80$'dir.
3. Bir kütle ile bir uzunluk için birimler karşılaştırılamaz ve ham sonuç yalnızca gramların küçük birimler olduğunu söyler. Standartlaştırılmış sonucu bildirin. Santimetre cinsinden iki uzunluk için ham sonuç anlamlıdır: birinci özelliğin standart sapması ikincininkinin 10 katıdır ve PCA da bunu söyler.
:::

::: solution exr:pca-scores-svd
1. $Z = U\Sigma$, yani $\mathbf{z}_k = \sigma_k\mathbf{u}_k$. $\mathbf{u}_k$ vektörleri ortonormaldir, bu yüzden $\mathbf{z}_k$ vektörleri ortogonaldir ve $\lVert \mathbf{z}_k \rVert = \sigma_k$. Elemanların toplamı $\mathbf{1}^{\mathsf T}X_c\mathbf{w}_k = 0$'dır, çünkü $\mathbf{1}^{\mathsf T}X_c = \mathbf{0}^{\mathsf T}$.
2. $\sigma_k^2 = 2\lambda_k$, bu yüzden $\sigma_1 = \sqrt3$ ve $\sigma_2 = 1$. Sonra $\mathbf{u}_1 = \mathbf{z}_1/\sqrt3 = (-2, 1, 1)/\sqrt6$ ve $\mathbf{u}_2 = \mathbf{z}_2 = (0, 1, -1)/\sqrt2$.
:::

::: solution exr:pca-two-points
1. $\mathbf{m} = (\mathbf{p} + \mathbf{q})/2$, bu yüzden $X_c$ matrisinin satırları $\mathbf{a} = (\mathbf{p} - \mathbf{q})/2$ olmak üzere $\mathbf{a}^{\mathsf T}$ ve $-\mathbf{a}^{\mathsf T}$'dir. O zaman $X_c^{\mathsf T}X_c = 2\mathbf{a}\mathbf{a}^{\mathsf T}$ ve $N - 1 = 1$ ile $S = 2\mathbf{a}\mathbf{a}^{\mathsf T} = \frac12(\mathbf{p} - \mathbf{q})(\mathbf{p} - \mathbf{q})^{\mathsf T}$.
2. $S$ matrisinin rankı birdir. Pozitif özdeğerli özvektörü $\mathbf{w}_1 = (\mathbf{p} - \mathbf{q})/\lVert \mathbf{p} - \mathbf{q} \rVert$'dur ve $S\mathbf{w}_1 = \frac12\lVert \mathbf{p} - \mathbf{q} \rVert^2\mathbf{w}_1$. Varyans $\frac12\lVert \mathbf{p} - \mathbf{q} \rVert^2$'dir.
3. $\mathbf{m} + t\mathbf{w}_1$ doğrusu, yani $\mathbf{p}$ ve $\mathbf{q}$ noktalarından geçen doğru. Uzaklıkların kareleri toplamı 0'dır.
:::

::: solution exr:pca-best-line-small
1. $\mathbf{m} = (1.5, 1.5)$ ve $X_c$ matrisinin satırları $(-1.5, -1.5)$, $(-0.5, 0.5)$, $(0.5, -0.5)$, $(1.5, 1.5)$'tir. Böylece $X_c^{\mathsf T}X_c = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$, özdeğerleri 9 ve 1, $\mathbf{w}_1 = (1, 1)/\sqrt2$'dir. Varyanslar 3 ve $\frac13$'tür. En iyi doğru $y = x$'tir ve @eq:pca-best-sum gereğince uzaklıkların kareleri toplamı $(N - 1)\lambda_2 = 3 \cdot \frac13 = 1$'dir.
2. Eğim $4/5 = 0.8$'dir, bu yüzden regresyon doğrusu $y = 1.5 + 0.8(x - 1.5) = 0.3 + 0.8x$'tir. Farklar $-0.3$, $0.9$, $-0.9$, $0.3$'tür ve kareleri toplamı $1.8$'dir.
3. $y = x$ doğrusuna dikey farklar $0, 1, -1, 0$'dır ve kareleri toplamı 2'dir, yani 1.8'den büyüktür. Regresyon doğrusuna dik uzaklıkların kareleri toplamı $1.8/1.64 \approx 1.10$'dur, yani 1'den büyüktür.
:::

::: solution exr:pca-reconstruct
1. $z_{i1}\mathbf{w}_1$ çarpımları $(-3, -3)$, $(-1, -1)$, $(0, 0)$, $(2, 2)$, $(2, 2)$'dir. Ortalama eklenince yeni noktalar $(1, 2)$, $(3, 4)$, $(4, 5)$, $(6, 7)$, $(6, 7)$ olur.
2. Dördüncü nokta $(5, 8)$'den $(6, 7)$'ye, beşinci nokta $(7, 6)$'dan $(6, 7)$'ye kayar ve her biri için uzaklığın karesi 2'dir. Toplam 4'tür, bu da $(N - 1)\lambda_2 = 4 \cdot 1$'dir.
3. İlk üç nokta kımıldamaz. İkinci skorları 0'dır: en iyi doğru olan $y = x + 1$ üzerindedirler.
:::

::: solution exr:pca-covariance-psd
1. @thm:covariance-psd teoremine bakın: $S^{\mathsf T} = S$ ve $\mathbf{w}^{\mathsf T}S\mathbf{w} = \lVert X_c\mathbf{w} \rVert^2/(N - 1) \ge 0$.
2. Pozitif yarı tanımlı bir matris, ancak ve ancak pozitif tanımlıysa tersinirdir, çünkü ikisi de 0'ın özdeğer olmadığı anlamına gelir. Teoreme göre bu, $X_c$ matrisinin sıfır uzayı $\{\mathbf{0}\}$ olduğunda, yani $\operatorname{rank} X_c = d$ olduğunda geçerlidir. Rank en çok $N - 1$'dir, çünkü sütunlar toplamı 0 olan vektörlerin alt uzayındadır. $N \le d$ ise $\operatorname{rank} X_c \le N - 1 < d$ olur ve $S$ tekildir.
3. $S\mathbf{w} = \mathbf{0}$ ise $\lVert X_c\mathbf{w} \rVert^2 = (N - 1)\mathbf{w}^{\mathsf T}S\mathbf{w} = 0$, yani $X_c\mathbf{w} = \mathbf{0}$. Elemanları $(\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}$'dir, bu yüzden her nokta hiperdüzlemdedir. Tersine, bu elemanların hepsi 0 ise $X_c\mathbf{w} = \mathbf{0}$ ve $S\mathbf{w} = X_c^{\mathsf T}X_c\mathbf{w}/(N - 1) = \mathbf{0}$ olur.
:::

::: solution exr:pca-trace
1. $X_c^{\mathsf T}X_c$ matrisinin $j$. köşegen elemanı, $X_c$ matrisinin $j$. sütununun uzunluğunun karesidir. $j$ üzerinden toplam, bütün elemanların kareleri toplamıdır, yani $\lVert X_c \rVert_F^2$. Bölüm 8'e göre iz aynı zamanda özdeğerlerin toplamıdır.
2. $Q^{\mathsf T}\mathbf{x}_i$ satırlarının ortalaması $Q^{\mathsf T}\mathbf{m}$'dir, bu yüzden merkezlenmiş veri $X_cQ$'dur. Kovaryans matrisi $Q^{\mathsf T}X_c^{\mathsf T}X_cQ/(N - 1) = Q^{\mathsf T}SQ$'dur. O zaman $\operatorname{tr}(Q^{\mathsf T}SQ) = \operatorname{tr}(SQQ^{\mathsf T}) = \operatorname{tr} S$ olur, çünkü $\operatorname{tr}(AB) = \operatorname{tr}(BA)$.
:::

::: solution exr:pca-regression-slopes
1. $(1, \mu)$ doğrultusu bir özvektördür: $a + b\mu = \lambda$ ve $b + c\mu = \lambda\mu$. Birinci denklemi $\mu$ ile çarpın ve ikinciyi çıkarın: $a\mu + b\mu^2 - b - c\mu = 0$. Birinci doğrultuda $\lambda = \lambda_1 > a$'dır, çünkü $\lambda_1 \ge \mathbf{e}_1^{\mathsf T}S\mathbf{e}_1 = a$ ve eşitlik yalnızca $b = 0$ için olur. Yani $\mu = (\lambda_1 - a)/b > 0$, pozitif köktür.
2. $f(\mu) = b\mu^2 + (a - c)\mu - b$ olsun. O zaman $f(b/a) = b(b^2 - ac)/a^2 \le 0$ ve $f(c/b) = (ac - b^2)/b \ge 0$'dır, çünkü Cauchy-Schwarz eşitsizliğine göre $b^2 \le ac$. $f$ grafiği kolları yukarı açılan ve $f(0) = -b < 0$ olan bir paraboldür, bu yüzden pozitif kökü $b/a$ ile $c/b$ arasındadır.
3. Üçü ancak ve ancak $b^2 = ac$ olduğunda, yani korelasyon 1 olduğunda ve noktalar bir doğru üzerinde bulunduğunda eşittir.
:::

::: solution exr:pca-uncorrelated
1. Yeni özelliklerin kovaryans matrisi $Q^{\mathsf T}SQ$'dur. Özellikler korelasyonsuzsa bu, bir $D$ köşegen matrisidir. O zaman $SQ = QD$ ve $j$. sütun $S\mathbf{q}_j = d_j\mathbf{q}_j$ eşitliğini verir.
2. Özdeğerler farklıysa her özuzay bir doğrudur, bu yüzden her birim özvektör bir $k$ için $\pm\mathbf{w}_k$'dir. $\mathbf{q}_j$ vektörleri $d$ tane farklı birim özvektördür, yani bir sırayla $\pm\mathbf{w}_k$ vektörleridir.
3. @fig:pca-fails içindeki çember üzerindeki on iki nokta için $S = \frac{6}{11}I$ olur. Her ortonormal eksen ikilisi korelasyonsuz özellikler verir, örneğin $30°$ ve $120°$ eksenleri. Bir program ise $\mathbf{e}_1$ ve $\mathbf{e}_2$ döndürebilir.
:::

::: solution exr:pca-eigenfaces
1. $X_c^{\mathsf T}X_c\mathbf{w} = X_c^{\mathsf T}(X_cX_c^{\mathsf T}\mathbf{u})/\sqrt{\mu} = \mu X_c^{\mathsf T}\mathbf{u}/\sqrt{\mu} = \mu\mathbf{w}$ ve $\lVert \mathbf{w} \rVert^2 = \mathbf{u}^{\mathsf T}X_cX_c^{\mathsf T}\mathbf{u}/\mu = 1$. $N \times N$ matrisin $d^2$ yerine $N^2$ elemanı ve $d$ yerine $N$ özvektörü vardır. Bu, tekil değer ayrışımının $\mathbf{w}_k = X_c^{\mathsf T}\mathbf{u}_k/\sigma_k$ bağıntısıdır.
2. Merkezlenmiş resimler, merkezlenmiş $F$ ve $G$ resimlerinin bileşimlerine yakındır, bu yüzden iki varyans öne çıkar, diğerleri gürültü düzeyindedir. İlk iki doğrultu, resim olarak çizildiğinde disk ile çubuğun bileşimleridir ve gerdikleri uzay bu ikisinin gerdiği uzaya yakındır.
3. Bir yüz merkezlenir ve ilk $k$ doğrultu üzerindeki skorlarıyla, yani kısa bir vektörle değiştirilir. Yeni bir resim, saklanan skorları en yakın olan kişi olarak tanınır. Resim doğrultuların gerdiği uzaydan uzaksa bir yüz değildir [@turk1991].
:::

::: solution exr:pca-history
1. Elipsoit, @sec:covariance kısmındaki $\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$ kovaryans elipsoididir ya da onun bir katıdır ve merkezi ortalamadır. Eksenleri $\mathbf{w}_1$, $\mathbf{w}_2$, $\mathbf{w}_3$ boyuncadır. @thm:best-subspace ile $k = 2$ için, ortalamadan geçen en iyi düzlemi $\mathbf{w}_1$ ve $\mathbf{w}_2$ gerer, bu yüzden düzlem en kısa eksen olan $\mathbf{w}_3$'e diktir.
2. @eq:pca-distance gereğince, bir $\mathbf{w}$ birim vektörü için $\mathbf{w}$ doğrusuna uzaklıkların kareleri toplamı $\lVert X_c \rVert_F^2 - \lVert X_c\mathbf{w} \rVert^2$'dir. İlk terim $\mathbf{w}$'ye bağlı değildir, bu yüzden en küçük uzaklık toplamı ve en büyük varyans $\lVert X_c\mathbf{w} \rVert^2/(N - 1)$ aynı $\mathbf{w}$ için gerçekleşir.
3. Korelasyonlar, standartlaştırılmış verinin kovaryanslarıdır. Özelliklerin birimleri ya da varyansları farklı büyüklüklerdeyse iki cevap birbirinden ayrılır, ham ve standartlaştırılmış iris sonuçlarının gösterdiği gibi.
:::

## İpuçları

::: hint exr:pca-covariance-psd
3\. madde için, $\mathbf{w}^{\mathsf T}S\mathbf{w} = 0$ olması $X_c\mathbf{w} = \mathbf{0}$ sonucunu verir ve $X_c\mathbf{w}$ vektörünün elemanları $\mathbf{w} \cdot (\mathbf{x}_i - \mathbf{m})$ sayılarıdır.
:::

::: hint exr:pca-trace
2\. madde için önce merkezleyin: yeni satırların ortalaması $Q^{\mathsf T}\mathbf{m}$'dir. Sonra $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ eşitliğini kullanın.
:::

::: hint exr:pca-regression-slopes
$S(1, \mu) = \lambda(1, \mu)$ özvektör denklemini iki denklem olarak yazın ve $\lambda$'yı yok edin. 2. madde için ikinci dereceden ifadeyi $b/a$ ve $c/b$ noktalarında hesaplayın.
:::

::: hint exr:pca-uncorrelated
Korelasyonsuz özellikler, $Q^{\mathsf T}SQ$ matrisinin köşegen olması demektir. Soldan $Q$ ile çarpın.
:::

::: hint exr:pca-eigenfaces
$X_cX_c^{\mathsf T}\mathbf{u} = \mu\mathbf{u}$ eşitliğini soldan $X_c^{\mathsf T}$ ile çarpın.
:::

::: hint exr:pca-history
En yakın doğru problemini en büyük varyans problemiyle, noktalar üzerinden toplanan @eq:pca-distance aracılığıyla karşılaştırın.
:::
