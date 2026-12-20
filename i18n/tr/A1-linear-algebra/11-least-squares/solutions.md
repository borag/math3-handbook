---
title: Çözümler
source: content/A1-linear-algebra/11-least-squares/solutions.md
source_hash: "092c1bc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inconsistent-systems
1. Ortalama $3$'tür. Hatalar $-2$, $-1$ ve $3$'tür, bu yüzden en küçük toplam $4 + 1 + 9 = 14$'tür.
2. $(0, 0)$ noktası $c = 0$ verir, $(1, 1)$ noktası da bu durumda $d = 1$ verir. $(2, 1)$ noktası $c + 2d = 1$ ister, ama $c + 2d = 2$ olur.
3. O zaman $A^{\mathsf T}\mathbf{b} = \mathbf{0}$ ve $\mathbf{p} = \mathbf{0}$ olur. En küçük kareler çözümleri $A\mathbf{x} = \mathbf{0}$ olan $\mathbf{x}$ vektörleridir, yani sıfır uzayı $N(A)$'dır ve $\mathbf{x} = \mathbf{0}$ bunlardan biridir.
:::

::: answer chk:normal-equations
1. $A$ matrisinin satırları $(1, 0)$, $(0, 1)$ ve $(1, 1)$'dir ve $\mathbf{b} = (1, 1, 0)$'dır. Normal denklemler $2x_1 + x_2 = 1$ ve $x_1 + 2x_2 = 1$'dir, bu yüzden $\hat{\mathbf{x}} = (\tfrac13, \tfrac13)$ olur.
2. @prop:transpose-product gereğince $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}(A^{\mathsf T})^{\mathsf T} = A^{\mathsf T}A$.
3. Çözümler $\hat{\mathbf{x}} + N(A)$ kümesini oluşturur ve @thm:rank-nullity gereğince $\dim N(A) = 3 - 2 = 1$'dir. Yani $\mathbb{R}^3$ içinde bir doğru oluştururlar.
4. $A^{\mathsf T}A = \begin{bmatrix} 4 & 2 \\ 2 & 2 \end{bmatrix}$ matrisinin determinantı $4$'tür, bu yüzden alan $2$'dir.
:::

::: answer chk:fitting
1. $\bar t = 1$ ve $\bar y = \tfrac23$'tür. Toplamlar $\sum (t_i - \bar t)(y_i - \bar y) = \tfrac23 + 0 + \tfrac13 = 1$ ve $\sum (t_i - \bar t)^2 = 2$'dir, bu yüzden $\hat d = \tfrac12$, $\hat c = \tfrac16$ olur ve doğru $y = \tfrac16 + \tfrac12 t$'dir.
2. İlk normal denklem artıkların toplamının 0 olduğunu söyler. $m$'ye bölünce $\bar y - \hat c - \hat d\,\bar t = 0$ elde edilir.
3. Satırlar $(1, t_i, t_i^2)$ biçimindedir: $(1, -1, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ ve $(1, 2, 4)$.
4. $(2x_i, 2y_i, 1)$ satırları ve $x_i^2 + y_i^2$ sağ tarafları $c = 0$, $4a + c = 4$, $4b + c = 4$ ve $4a + 4b + c = 8$ verir. Bu sistemin kesin çözümü $a = b = 1$ ve $c = 0$'dır: dört nokta merkezi $(1, 1)$ ve yarıçapı $\sqrt2$ olan çemberin üzerindedir.
:::

::: answer chk:least-squares-qr
1. $Q^{\mathsf T}\mathbf{b} = \tfrac12(1 + 0 + 1 + 2, 1 - 0 + 1 - 2) = (2, 0)$. $2x_1 + x_2 = 2$, $x_2 = 0$ sisteminde geriye doğru yerine koyma $\hat{\mathbf{x}} = (1, 0)$ verir.
2. $\lVert \mathbf{c}_2 \rVert^2$ hataların karelerinin toplamının en küçük değeridir ve $\mathbf{b}$, $C(A)$ içindeyse $0$'dır. Yani $\mathbf{c}_2 = \mathbf{0}$.
3. $1$'in yanında çift duyarlıklı sayılar $2^{-52} \approx 2.2 \cdot 10^{-16}$ aralıkla dizilir. $1 + 10^{-16}$ sayısı $1$'in yarım aralıktan daha az üstündedir, bu yüzden $1$'e yuvarlanır. $1 + 10^{-8}$ sayısı ise $1$'in milyonlarca aralık üstündedir.
:::

::: answer chk:approximation
1. $\mathbf{c}_0 = (1, 1, 1, 1)$, $\mathbf{c}_1 = (1, 0, -1, 0)$ ve $\mathbf{s}_1 = (0, 1, 0, -1)$'dir. Üç iç çarpım $1 - 1 = 0$, $1 - 1 = 0$ ve $0$'dır.
2. $a_0 = \tfrac14(1 + 2 + 3 + 2) = 2$, $a_1 = \tfrac24(1 - 3) = -1$ ve $b_1 = \tfrac24(2 - 2) = 0$.
3. Vektörler ortogonaldir, bu yüzden her birinin katsayısı $(\mathbf{f} \cdot \mathbf{v})/(\mathbf{v} \cdot \mathbf{v})$'dir ve diğer vektörlere bağlı değildir.
:::

::: answer chk:conditioning
1. $\lVert A\mathbf{x} \rVert^2 = 4x_1^2 + 0.0001x_2^2$, bu yüzden $\sigma_{\max} = 2$, $\sigma_{\min} = 0.01$ ve $\kappa(A) = 200$'dür.
2. $\mathbf{b}$, $C(A)$'ya ortogonal olduğunda, yani $A^{\mathsf T}\mathbf{b} = \mathbf{0}$ olduğunda. Sütunlar doğrusal bağımsızsa o zaman $\hat{\mathbf{x}} = \mathbf{0}$ olur ve bağıl sınır hiçbir şey söylemez.
3. QR 16 basamaktan yaklaşık 6'sını kaybeder ve yaklaşık 10'unu korur. Normal denklemler yaklaşık 12 basamak kaybeder ve yaklaşık 4 basamak korur.
:::

## Alıştırmalar

::: solution exr:lsq-normal-small
1. $A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ve $A^{\mathsf T}\mathbf{b} = (5, 6)$'dır, bu yüzden $\hat{\mathbf{x}} = (\tfrac43, \tfrac73)$ ve $\mathbf{r} = (-\tfrac13, -\tfrac13, \tfrac13)$ olur. Kontrol: iki kez $-\tfrac13 + \tfrac13 = 0$.
2. $A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}$ ve $A^{\mathsf T}\mathbf{b} = (11, 23)$'tür, bu yüzden $\hat{\mathbf{x}} = (\tfrac45, \tfrac{13}{10})$ ve $\mathbf{r} = (-0.4, 0.2, -0.1, 0.3)$ olur. Kontrol: elemanların toplamı 0'dır ve $2(-0.4) + 0 - 0.1 + 3(0.3) = 0$.
3. $A^{\mathsf T}A = 9$ ve $A^{\mathsf T}\mathbf{b} = 9$'dur, bu yüzden $\hat x = 1$ ve $\mathbf{r} = (2, -2, 1)$ olur. Kontrol: $2 - 4 + 2 = 0$.
:::

::: solution exr:lsq-regression-points
1. $\bar t = 2$, $\bar y = \tfrac83$, $\hat d = 3/2$ ve $\hat c = -\tfrac13$'tür. Doğru $y = -\tfrac13 + \tfrac32 t$'dir, artıklar $-\tfrac16$, $\tfrac13$, $-\tfrac16$ ve kareler toplamı $\tfrac16$'dır.
2. $\bar t = 0.5$, $\bar y = 2$, $\hat d = 7/5 = 1.4$ ve $\hat c = 1.3$'tür. Doğru $y = 1.3 + 1.4t$'dir, artıklar $0.1$, $-0.3$, $0.3$, $-0.1$ ve kareler toplamı $0.2$'dir.
3. $\bar t = 2$, $\bar y = 2$, $\hat d = -13/10 = -1.3$ ve $\hat c = 4.6$'dır. Doğru $y = 4.6 - 1.3t$'dir, artıklar $0.4$, $-0.3$, $0$, $-0.7$, $0.6$ ve kareler toplamı $1.1$'dir.
:::

::: solution exr:lsq-is-solution
$A^{\mathsf T}\mathbf{r}$ vektörünün elemanları $r_1 + r_2 + r_3$ ve $r_2 + 2r_3$'tür.

1. $\mathbf{x} = (1, 1)$: $\mathbf{r} = (-1, 1, 0)$ ve $A^{\mathsf T}\mathbf{r} = (0, 1)$. En küçük kareler çözümü değildir.
2. $\mathbf{x} = (\tfrac12, \tfrac32)$: $\mathbf{r} = (-\tfrac12, 1, -\tfrac12)$ ve $A^{\mathsf T}\mathbf{r} = (0, 0)$. En küçük kareler çözümüdür ve sütunlar doğrusal bağımsız olduğu için tek çözümdür.
3. $\mathbf{x} = (0, 2)$: $\mathbf{r} = (0, 1, -1)$ ve $A^{\mathsf T}\mathbf{r} = (0, -1)$. En küçük kareler çözümü değildir.
:::

::: solution exr:lsq-through-origin
$\mathbf{t} \cdot \mathbf{y} = 0.9 + 4.2 + 8.7 + 16.8 = 30.6$ ve $\mathbf{t} \cdot \mathbf{t} = 30$'dur, bu yüzden $\hat d = 1.02$ olur. Artıklar $-0.12$, $0.06$, $-0.16$ ve $0.12$'dir, kareler toplamı $0.058$'dir. Tam regresyon doğrusu $y = -0.15 + 1.07t$'dir, artıklar $-0.02$, $0.11$, $-0.16$, $0.07$ ve kareler toplamı $0.043$'tür. Orijinden geçen doğrular bütün doğrular arasında yer aldığı için tam uydurma hiçbir zaman daha kötü değildir: daha geniş bir küme üzerinde en küçüğü arar.
:::

::: solution exr:lsq-parabola
$A$ matrisinin satırları $(1, -1, 1)$, $(1, 0, 0)$, $(1, 1, 1)$ ve $(1, 2, 4)$'tür ve
$$ A^{\mathsf T}A = \begin{bmatrix} 4 & 2 & 6 \\ 2 & 6 & 8 \\ 6 & 8 & 18 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{y} = \begin{bmatrix} 7 \\ 7 \\ 19 \end{bmatrix} . $$
Çözüm $(c_0, c_1, c_2) = (\tfrac{3}{20}, -\tfrac{11}{20}, \tfrac54)$'tür. Artıklar $\tfrac{1}{20}$, $-\tfrac{3}{20}$, $\tfrac{3}{20}$ ve $-\tfrac{1}{20}$'dir, kareler toplamı $\tfrac{1}{20}$'dir. $y = 1.4 + 0.7t$ regresyon doğrusunun toplamı $6.3$'tür. Doğru, $c_2 = 0$ olan bir paraboldür, bu yüzden en iyi parabol en az onun kadar iyidir.
:::

::: solution exr:lsq-projection-matrix
1. $A^{\mathsf T}A = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}$ ve $(A^{\mathsf T}A)^{-1} = \tfrac16\begin{bmatrix} 5 & -3 \\ -3 & 3 \end{bmatrix}$'dir, bu yüzden
$$ P = \frac16\begin{bmatrix} 5 & 2 & -1 \\ 2 & 2 & 2 \\ -1 & 2 & 5 \end{bmatrix} . $$
Matris simetriktir ve çarpma işlemi yapılınca $P^2 = P$ bulunur.
2. $I - P = \tfrac16\begin{bmatrix} 1 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 1 \end{bmatrix} = \mathbf{u}\mathbf{u}^{\mathsf T}/(\mathbf{u}^{\mathsf T}\mathbf{u})$, burada $\mathbf{u} = (1, -2, 1)$'dir. $\mathbf{u}$ vektörü iki sütuna da ortogonaldir ve $C(A)^{\perp}$ uzayının boyutu $3 - 2 = 1$'dir, bu yüzden bu uzay $\mathbf{u}$'dan geçen doğrudur.
3. $P\mathbf{b} = (\tfrac12, 2, \tfrac72)$ ve $(I - P)\mathbf{b} = (-\tfrac12, 1, -\tfrac12)$'dir, @exr:lsq-is-solution içindeki gibi.
:::

::: solution exr:lsq-weighted
1. Yeni sistemin matrisi $W^{1/2}A$, sağ tarafı $W^{1/2}\mathbf{b}$'dir. Burada $W^{1/2}$, elemanları $\sqrt{w_i}$ olan köşegen matristir. Bu sistemin artığının elemanları $\sqrt{w_i}\,r_i$'dir ve uzunluğunun karesi $\sum w_i r_i^2$'dir. Normal denklemleri $(W^{1/2}A)^{\mathsf T}W^{1/2}A\hat{\mathbf{x}} = (W^{1/2}A)^{\mathsf T}W^{1/2}\mathbf{b}$'dir, yani $A^{\mathsf T}WA\hat{\mathbf{x}} = A^{\mathsf T}W\mathbf{b}$.
2. Ağırlıklı ortalama $(5.1 + 4.9 + 2 \cdot 5.3)/4 = 5.15$'tir.
3. $2x = 6$ denkleminin artığı $2(3 - x)$'tir ve karesi $4(3 - x)^2$'dir. Yani bu, ağırlığı 4 olan $x = 3$ denklemidir ve ağırlıklı ortalama $(1 \cdot 1 + 4 \cdot 3)/5 = 2.6$'dır.
:::

::: solution exr:lsq-qr-hand
1. $r_{11} = 3$ ve $\mathbf{q}_1 = \tfrac13(1, 2, 2)$'dir. Sonra $r_{12} = \mathbf{q}_1 \cdot (3, 0, 3) = 3$, $\mathbf{v}_2 = (3, 0, 3) - (1, 2, 2) = (2, -2, 1)$, $r_{22} = 3$ ve $\mathbf{q}_2 = \tfrac13(2, -2, 1)$ bulunur.
2. $Q^{\mathsf T}\mathbf{b} = (\tfrac53, \tfrac13)$'tür. Sonra $3x_2 = \tfrac13$ denkleminden $x_2 = \tfrac19$, $3x_1 + 3x_2 = \tfrac53$ denkleminden $x_1 = \tfrac49$ bulunur. $9x_1 + 9x_2 = 5$, $9x_1 + 18x_2 = 6$ normal denklemleri de aynısını verir.
3. $3 - \tfrac{25}{9} - \tfrac19 = \tfrac19$. Tam ortogonal $Q$ ile $\lVert Q^{\mathsf T}\mathbf{b} \rVert^2 = \lVert \mathbf{b} \rVert^2$ olur, bu yüzden $\lVert \mathbf{c}_2 \rVert^2 = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{c}_1 \rVert^2$ elde edilir. Kontrol: $\mathbf{r} = (\tfrac29, \tfrac19, -\tfrac29)$ için $\lVert \mathbf{r} \rVert^2 = \tfrac19$.
:::

::: solution exr:lsq-exponential
1. $t = 0, 1, 2$ için $\ln 2 = 0.693$, $\ln 3 = 1.099$ ve $\ln 7 = 1.946$ verileri $\hat k = (1.946 - 0.693)/2 = 0.626$ ve $\ln C = 1.246 - 0.626 = 0.620$ verir, bu yüzden $C = 1.86$ ve $y \approx 1.86\,e^{0.626t}$ olur.
2. Küçük bir $\delta y$ değişimi $\ln y$ değerini yaklaşık $\delta y / y$ kadar değiştirir. Bu yüzden $y$ küçükken $y$'deki belli büyüklükte bir hata $\ln y$ içinde daha çok sayılır. Logaritmik uydurma, $y$ için ağırlıkları $1/y_i^2$ olan ağırlıklı bir uydurmaya yakındır.
:::

::: solution exr:lsq-fourier-small
1. $\cos t_k = 1, \tfrac12, -\tfrac12, -1, -\tfrac12, \tfrac12$ ve $\cos 2t_k = 1, -\tfrac12, -\tfrac12, 1, -\tfrac12, -\tfrac12$ ile: $a_0 = \tfrac86 = \tfrac43$, $a_1 = \tfrac26(3 - 1) = \tfrac23$ ve $a_2 = \tfrac26(3 - 1) = \tfrac23$. Sinüsler $b_1 = b_2 = 0$ verir, çünkü $f(t_k)$ ve $f(t_{6-k})$ örnekleri eşittir ve oradaki sinüsler zıt işaretlidir.
2. $\lVert \mathbf{f} \rVert^2 = 14$ ve $6a_0^2 = \tfrac{32}{3}$'tür. 1. derece: $14 - \tfrac{32}{3} - 3 \cdot \tfrac49 = 2$. 2. derece: $2 - \tfrac43 = \tfrac23$.
3. Geriye kalan $\tfrac13\mathbf{c}_3$'tür: $t_0$ noktasında uydurulan değer $\tfrac43 + \tfrac23 + \tfrac23 = \tfrac83$ ve $3 - \tfrac83 = \tfrac13$ olur ve işaretler değişerek böyle sürer. Katsayı $(\mathbf{f} \cdot \mathbf{c}_3)/(\mathbf{c}_3 \cdot \mathbf{c}_3) = \tfrac26$'dır ve $\mathbf{c}_3 \cdot \mathbf{c}_3 = N$'dir, $N/2$ değildir, çünkü her örnekte $\cos^2(3t_k) = 1$'dir.
:::

::: solution exr:lsq-gram-volume
$A^{\mathsf T}A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$ matrisinin determinantı $2 \cdot 3 - 1 \cdot 1 + 1 \cdot (-1) = 4$'tür, bu yüzden hacim $2$'dir. Yüz için $2 \cdot 2 - 1^2 = 3$ olur ve alan $\sqrt3$'tür.
:::

::: solution exr:lsq-condition-diagonal
1. $\lVert A\mathbf{x} \rVert^2 = 4x_1^2 + \tfrac14 x_2^2$, bu yüzden $\sigma_{\max} = 2$, $\sigma_{\min} = \tfrac12$ ve $\kappa(A) = 4$'tür.
2. $\hat{\mathbf{x}} = (1, 0)$ ve $\mathbf{p} = (2, 0, 0)$'dır. Değişim $\delta\hat{\mathbf{x}} = (0, 0.02)$ verir. @eq:lsq-sensitivity eşitsizliğinin sol tarafı $0.02$, sağ tarafı $4 \cdot 0.01/2 = 0.02$'dir.
3. Sütunlar ortogonal ve hepsinin uzunluğu $L$ ise $\lVert A\mathbf{x} \rVert^2 = \sum_j x_j^2 L^2 = L^2\lVert \mathbf{x} \rVert^2$ olur, bu yüzden her uzatma oranı $L$'dir ve $\kappa(A) = L/L = 1$.
:::

::: hint exr:lsq-normal-proof
Açılım $\lVert \mathbf{r} - A\mathbf{y} \rVert^2 = \lVert \mathbf{r} \rVert^2 - 2\,\mathbf{y} \cdot A^{\mathsf T}\mathbf{r} + \lVert A\mathbf{y} \rVert^2$'dir. $A^{\mathsf T}\mathbf{r} = \mathbf{0}$ ise ortadaki terim yok olur. Değilse küçük bir $s > 0$ ile $\mathbf{y} = s\,A^{\mathsf T}\mathbf{r}$ alın: ortadaki terim $-2s\lVert A^{\mathsf T}\mathbf{r} \rVert^2$ olur ve sonuncusu $s^2$ çarpı bir sabittir.
:::

::: hint exr:lsq-ata-proof
1. @thm:ata-invertible ispatına bakın: $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ eşitliği $\lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = 0$ verir.
2. İki matrisin de $n$ sütunu vardır.
3. $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}(A\mathbf{x})$ olduğu için $C(A^{\mathsf T}A) \subseteq C(A^{\mathsf T})$'dır. İkisinin de boyutu, 2. kısım ve $\operatorname{rank} A^{\mathsf T} = \operatorname{rank} A$ gereğince $\operatorname{rank} A$'dır.
:::

::: hint exr:lsq-mean-minimizes
1. $b_i - x = (b_i - \bar b) - (x - \bar b)$ yazın ve $\sum (b_i - \bar b) = 0$ eşitliğini kullanın.
2. $\mathbf{b}$ vektörünün $\mathbf{1}$'den geçen doğru üzerindeki izdüşümü $\frac{\mathbf{b} \cdot \mathbf{1}}{\mathbf{1} \cdot \mathbf{1}}\mathbf{1} = \bar b\,\mathbf{1}$'dir.
3. $\bar t = 0$ ile $\mathbf{1} \cdot \mathbf{t} = m\bar t = 0$ olur ve $A^{\mathsf T}A$ köşegendir.
:::

::: hint exr:lsq-residual-fit
1. $\mathbf{p}$, $C(A)$ içinde ve $\mathbf{r}$, $C(A)^{\perp}$ içindedir. Sonra Pisagor teoremini kullanın.
2. $\mathbf{1}$, $C(A)$ içindeyse $\mathbf{1} \cdot \mathbf{r} = 0$ olur.
3. $(1, 1)$ ve $(2, 1)$ noktalarını deneyin: eğim $\tfrac35$'tir.
:::

::: hint exr:lsq-history
1. Legendre: hataları dengeleyen ve bir bilinmeyen için ortalamayı veren basit bir kural. Gauss: hatalar normal yasaya uyduğunda en olası değerler.
2. Gauss hangi hata yasasının ortalamayı en olası değer yaptığını sordu ve normal yasayı buldu. Bu yasayla en olası değerler, yoğunluğun üssü gereğince $\sum r_i^2$ toplamını en küçük yapar.
3. Stigler'in Gauss'un defterleri, mektupları ve diğer gökbilimcilerin raporları üzerine tartışmasına bakın.
:::

::: hint exr:lsq-outlier
1. @eq:lsq-regression-line gereğince hatalı okuma eğimi $20(t_9 - \bar t)/\sum (t_i - \bar t)^2 = 20 \cdot 4.5/82.5 \approx 1.1$ kadar kaydırır.
2. 45 ikili vardır. Bunların en iyisi $y_9$ değişince pek kımıldamaz, çünkü iki iyi noktadan geçebilir ve $|r_9|$ bedelini yalnızca bir kez öder.
3. En küçük karelerde tek bir noktanın etkisi hatasıyla birlikte sınırsız büyür. En küçük mutlak sapmalarda ise sınırlıdır.
:::
