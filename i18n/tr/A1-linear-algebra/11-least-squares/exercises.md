---
title: Alıştırmalar
source: content/A1-linear-algebra/11-least-squares/exercises.md
source_hash: "522fc351"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lsq-normal-small {level=1}
Normal denklemleri yazın, en küçük kareler çözümü $\hat{\mathbf{x}}$'i ve artığı $\mathbf{r}$'yi bulun ve $A^{\mathsf T}\mathbf{r} = \mathbf{0}$ olduğunu kontrol edin.

1. $A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{bmatrix}$ ve $\mathbf{b} = (1, 2, 4)$.
2. $A = \begin{bmatrix} 1 & 2 \\ 1 & 0 \\ 1 & 1 \\ 1 & 3 \end{bmatrix}$ ve $\mathbf{b} = (3, 1, 2, 5)$.
3. $A$, tek sütunu $(1, 2, 2)$ olan matristir ve $\mathbf{b} = (3, 0, 3)$.
:::

::: exercise exr:lsq-regression-points {level=1}
Noktaların $y = \hat c + \hat d\,t$ regresyon doğrusunu @eq:lsq-regression-line formülleriyle ve artıkların karelerinin toplamını bulun.

1. $(1, 1)$, $(2, 3)$ ve $(3, 4)$.
2. $(-1, 0)$, $(0, 1)$, $(1, 3)$ ve $(2, 4)$.
3. $(0, 5)$, $(1, 3)$, $(2, 2)$, $(3, 0)$ ve $(4, 0)$.
:::

::: exercise exr:lsq-is-solution {level=1}
$A$'nın sütunları $(1, 1, 1)$ ve $(0, 1, 2)$ olsun ve $\mathbf{b} = (0, 3, 3)$ olsun. $\mathbf{x} = (1, 1)$, $\mathbf{x} = (\tfrac12, \tfrac32)$ ve $\mathbf{x} = (0, 2)$ vektörlerinden hangisinin en küçük kareler çözümü olduğuna, normal denklemleri çözmeden karar verin. $A^{\mathsf T}(\mathbf{b} - A\mathbf{x}) = \mathbf{0}$ testini kullanın.
:::

::: exercise exr:lsq-through-origin {level=1}
Hooke yasasına göre, ağırlık asılmamış bir yayın boyunun durgun boyunu aşan kısmı 0'dır. Bu yüzden $t$ ağırlığı için uzama $y = d\,t$ olur. Bu modeli $(1, 0.9)$, $(2, 2.1)$, $(3, 2.9)$ ve $(4, 4.2)$ verilerine @ex:lsq-through-origin ile uydurun. Sonra $y = c + d\,t$ modelini de uydurun ve artıkların karelerinin iki toplamını karşılaştırın. Hangisi daha küçüktür ve neden böyle olmak zorundadır?
:::

::: exercise exr:lsq-parabola {level=2}
$(-1, 2)$, $(0, 0)$, $(1, 1)$ ve $(2, 4)$ noktalarına $y = c_0 + c_1 t + c_2 t^2$ parabolünü uydurun. $A$, $A^{\mathsf T}A$ ve $A^{\mathsf T}\mathbf{y}$ matrislerini yazın, normal denklemleri çözün ve artıkların karelerinin toplamını bulun. Bu toplam, aynı noktaların regresyon doğrusu için bulunan toplamdan neden daha küçüktür?
:::

::: exercise exr:lsq-projection-matrix {level=2}
$A$'nın sütunları $(1, 1, 1)$ ve $(0, 1, 2)$ olsun.

1. $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ matrisini hesaplayın ve $P^2 = P$ ile $P^{\mathsf T} = P$ olduğunu kontrol edin.
2. $I - P$ matrisini hesaplayın ve bunun $(1, -2, 1)$ vektöründen geçen doğru üzerine izdüşüm matrisi olduğunu gösterin. Bu doğru neden $C(A)^{\perp}$'dir?
3. $\mathbf{b} = (0, 3, 3)$ için $A\hat{\mathbf{x}}$ uydurmasını ve artığı bulmak için $P$'yi kullanın.
:::

::: exercise exr:lsq-weighted {level=2}
Ağırlıklı en küçük karelerde $i$. denklemin bir $w_i > 0$ ağırlığı vardır ve $\hat{\mathbf{x}}$, $\sum_i w_i r_i^2$ toplamını en küçük yapar. $W$, ağırlıkların köşegen matrisi olsun.

1. $i$. denklemi $\sqrt{w_i}$ ile çarpın ve yeni sistemin sıradan en küçük kareler çözümünün $\sum w_i r_i^2$ toplamını en küçük yaptığını gösterin. Buradan ağırlıklı normal denklemleri çıkarın: $A^{\mathsf T}WA\hat{\mathbf{x}} = A^{\mathsf T}W\mathbf{b}$.
2. $x = 5.1$, $x = 4.9$, $x = 5.3$ denklemlerinin ağırlıklı en küçük kareler çözümünü $1$, $1$ ve $2$ ağırlıklarıyla bulun.
3. @pit:lsq-scaling içindeki sonucu ağırlıklarla açıklayın: $2x = 6$ denklemi $x = 3$ denklemine hangi ağırlığı verir?
:::

::: exercise exr:lsq-qr-hand {level=2}
$A$'nın sütunları $(1, 2, 2)$ ve $(3, 0, 3)$ olsun ve $\mathbf{b} = (1, 1, 1)$ olsun.

1. $A = QR$ ayrışımını Gram-Schmidt yöntemiyle bulun.
2. $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ denklemini çözün ve cevabı normal denklemlerle kontrol edin.
3. Hata karelerinin en küçük toplamını $\lVert \mathbf{b} \rVert^2 - \lVert Q^{\mathsf T}\mathbf{b} \rVert^2$ olarak bulun ve bu formülü @eq:lsq-qr-split ile açıklayın.
:::

::: exercise exr:lsq-exponential {level=2}
Bir nicelik $y = C e^{kt}$ gibi büyüyor. Veriler $(0, 2)$, $(1, 3)$ ve $(2, 7)$.

1. Logaritma alarak $\ln y = \ln C + k\,t$ doğrusal modelini elde edin ve onu bir regresyon doğrusuyla uydurun. $C$ ve $k$ değerlerini üç anlamlı basamakla verin.
2. 1\. maddenin uydurması $y$'nin değil, $\ln y$'nin hatalarını küçültür. Bu uydurmanın $y$'nin küçük değerlerine, $y$'nin kendisini uydurmanın vereceğinden neden daha fazla ağırlık verdiğini açıklayın.
:::

::: exercise exr:lsq-fourier-small {level=2}
$N = 6$ alın ve $t_k = k\pi/3$ noktalarındaki $\mathbf{f} = (3, 1, 1, 1, 1, 1)$ örneklerini düşünün.

1. Ayrık Fourier katsayılarını bulun: $a_0$, $a_1$, $b_1$, $a_2$ ve $b_2$.
2. 1\. dereceden ve 2. dereceden en iyi trigonometrik polinomların hata karelerinin toplamını @thm:lsq-best-trigonometric ile bulun.
3. $\mathbf{f}$'nin 2. dereceden sonra kalan kısmı $\mathbf{c}_3 = (1, -1, 1, -1, 1, -1)$ vektörünün bir katıdır. Katı bulun ve $\mathbf{c}_3$ katsayısının neden $\frac{2}{N}\mathbf{f} \cdot \mathbf{c}_3$ değil, $\frac{1}{N}\mathbf{f} \cdot \mathbf{c}_3$ olduğunu @pit:lsq-aliasing ile açıklayın.
:::

::: exercise exr:lsq-gram-volume {level=2}
$\mathbb{R}^4$ içinde ayrıtları $(1, 0, 0, 1)$, $(0, 1, 0, 1)$ ve $(0, 0, 1, 1)$ olan paralelotopun 3 boyutlu hacmini @prop:lsq-gram-determinant ile bulun. Sonra ilk iki ayrıtın oluşturduğu yüzün alanını bulun ve $\lVert \mathbf{a}_1 \rVert^2\lVert \mathbf{a}_2 \rVert^2 - (\mathbf{a}_1 \cdot \mathbf{a}_2)^2$ formülüyle kontrol edin.
:::

::: exercise exr:lsq-condition-diagonal {level=2}
$A$'nın sütunları $(2, 0, 0)$ ve $(0, \tfrac12, 0)$ olsun.

1. $\sigma_{\max}$, $\sigma_{\min}$ ve $\kappa(A)$ değerlerini bulun.
2. $\mathbf{b} = (2, 0, 1)$ için $\hat{\mathbf{x}}$ ve $\mathbf{p}$ vektörlerini bulun. $\delta\mathbf{b} = (0, 0.01, 0)$ için $\delta\hat{\mathbf{x}}$ vektörünü bulun ve @eq:lsq-sensitivity bağıntısının eşitlikle sağlandığını gösterin.
3. Sütunları ortogonal ve hepsi aynı uzunlukta olan bir matrisin $\kappa(A) = 1$ olduğunu gösterin.
:::

::: exercise exr:lsq-normal-proof {level=3 lean=true}
@thm:normal-equations teoremini @prop:lsq-projection olmadan ispatlayın. $\mathbf{r} = \mathbf{b} - A\hat{\mathbf{x}}$ olsun ve $\mathbb{R}^n$ içindeki her $\mathbf{y}$ için $\lVert \mathbf{b} - A(\hat{\mathbf{x}} + \mathbf{y}) \rVert^2$ ifadesini açın. $\hat{\mathbf{x}}$'in ancak ve ancak $A^{\mathsf T}\mathbf{r} = \mathbf{0}$ ise bir en küçük kareler çözümü olduğunu gösterin.
:::

::: exercise exr:lsq-ata-proof {level=3 lean=true}
@thm:ata-invertible teoremini ayrıntılı olarak ispatlayın.

1. $N(A^{\mathsf T}A) = N(A)$ olduğunu gösterin.
2. @thm:rank-nullity ile $\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$ sonucunu çıkarın.
3. $C(A^{\mathsf T}A) = C(A^{\mathsf T})$ olduğunu ve bu yüzden $A^{\mathsf T}\mathbf{b}$ vektörünün her zaman $A^{\mathsf T}A$'nın sütun uzayında bulunduğunu gösterin. Bunun, normal denklemlerin her zaman bir çözümü olduğuna dair ikinci bir ispat verdiğini açıklayın.
:::

::: exercise exr:lsq-mean-minimizes {level=3}
$b_1, \dots, b_m$, ortalaması $\bar b$ olan sayılar olsun.

1. Her $x$ sayısı için $\sum_i (b_i - x)^2 = \sum_i (b_i - \bar b)^2 + m(x - \bar b)^2$ olduğunu ispatlayın ve ortalamanın $x = b_1, \dots, x = b_m$ denklemlerinin tek en küçük kareler çözümü olduğunu çıkarın.
2. Bunun, $\mathbb{R}^m$ içinde $\mathbf{1} = (1, \dots, 1)$ vektöründen geçen doğru için @thm:best-approximation teoremi olduğunu gösterin.
3. @def:regression-line içindeki regresyon doğrusunun, $\bar t = 0$ olduğunda $\hat c = \bar y$ olduğunu gösterin ve $t$'yi $\bar t = 0$ olacak biçimde kaydırmanın $A$'nın sütunlarını neden ortogonal yaptığını açıklayın.
:::

::: exercise exr:lsq-residual-fit {level=3}
$\hat{\mathbf{x}}$, $A\mathbf{x} = \mathbf{b}$ denkleminin bir en küçük kareler çözümü olsun; uydurması $\mathbf{p} = A\hat{\mathbf{x}}$, artığı $\mathbf{r}$ olsun.

1. $\mathbf{r} \cdot \mathbf{p} = 0$ ve $\lVert \mathbf{b} \rVert^2 = \lVert \mathbf{p} \rVert^2 + \lVert \mathbf{r} \rVert^2$ olduğunu ispatlayın.
2. $\mathbf{1}$ vektörü $C(A)$ içinde olduğunda, örneğin modelde bir sabit terim bulunduğunda, artıkların toplamının 0 olduğunu ispatlayın.
3. Artıklarının toplamı 0 olmayan bir $y = d\,t$ uydurması örneği verin.
:::

::: exercise exr:lsq-history {level=4 source=stigler1981}
[@stigler1981] kaynağındaki en küçük karelerin keşfi anlatısını okuyun.

1. Legendre ve Gauss yöntem için farklı gerekçeler verdi. Her gerekçeyi, mümkün olduğunca bu bölümün diliyle, birkaç cümleyle anlatın.
2. Gauss, bir niceliğin birkaç ölçümünün ortalamasının onun en olası değeri olduğu varsayımından hata için normal yasayı türetti. @ex:lsq-mean örneğinin bu akıl yürütmeye nasıl oturduğunu açıklayın.
3. Stigler'in, Gauss'un yöntemi 1805'ten önce kullandığı iddiası için hangi kanıtları tarttığını ve ne sonuca vardığını açıklayın.
:::

::: exercise exr:lsq-outlier {level=4 compute=true source=huber1981}
$t_i = 0, 1, \dots, 9$ noktalarını ve $y_i = 1 + 2t_i$ değerlerini alın, her $y_i$'ye küçük bir hata ekleyin. Sonra $y_9$'a $20$ ekleyin; bu, bir hatalı okumadır.

1. Regresyon doğrusunu hatalı okumayla ve hatalı okuma olmadan uydurun ve doğrunun ne kadar kaydığına bakın.
2. $\sum |r_i|$ toplamını en küçük yapan en küçük mutlak sapmalar yöntemiyle bir doğru uydurun. En iyi doğrulardan birinin veri noktalarından ikisinden geçtiği gerçeğini kullanın: bütün ikilileri deneyin. 1. maddeyle karşılaştırın.
3. Farkı @ex:lsq-other-measures ile açıklayın: bir nokta her uydurmayı ne kadar kaydırabilir? [@huber1981] buna aykırı değerlere duyarlılık der ve ikisinin arasında kalan kestirimler kurar.
:::

## Konuşalım

- Birkaç ölçümün ortalamasının en küçük karelerde neden en iyi tek değer olduğunu bir arkadaşınıza açıklayın. @fig:residuals-squares içindeki, artıkların üzerine çizilen kareler resmini kullanın.
- Artıkların karelerinin toplamı daha küçük olan bir uydurmanın hangi durumda daha kötü bir model olduğunu bir arkadaşınızla tartışın. @fig:polyfit-degrees içindeki resmi kullanın ve yeni bir noktanın tahminini düşünün.
- Hataların mutlak değerlerini değil de karelerini almanın, en iyi uydurma için neden doğrusal denklemler verdiğini açıklayın.
- Küçük bir proje: birbiriyle ilişkili olduğunu düşündüğünüz on sayı çifti toplayın. Örneğin gün ışığı saatleri ile tarih, ya da tanıdığınız kişilerin boyu ile kulaç uzunluğu olabilir. @alg:polyfit ile bir doğru uydurun, artıkları çizin ve doğrunun iyi bir model olup olmadığına karar verin.
