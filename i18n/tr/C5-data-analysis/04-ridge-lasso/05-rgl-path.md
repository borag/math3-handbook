---
title: "Lasso yolu"
source: content/C5-data-analysis/04-ridge-lasso/05-rgl-path.md
source_hash: "e032b941"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lambda$ büyük bir değerden 0'a inerken lasso $b = 0$'dan en küçük karelere gider. Bu kısım, bunu doğru parçaları boyunca yaptığını ispatlar ve parçaları kesin olarak hesaplar.

::: definition def:rgl-path (Düzenlileştirme yolu)
@eq:rgl-lasso fonksiyonunun her $\lambda > 0$ için tek bir $\hat\beta_\lambda$ minimum noktası olduğunu varsayalım. $(0, \infty)$ üzerindeki $\lambda \mapsto \hat\beta_\lambda$ dönüşümüne lassonun **düzenlileştirme yolu** (regularization path) ya da lasso yolu denir.
:::

::: lean def:rgl-path
:::

## Başlangıç ve uyum

::: proposition prop:rgl-lambda-max (İşe yarayan en büyük ağırlık)
$0$ vektörü @eq:rgl-lasso fonksiyonunu ancak ve ancak şu koşul sağlanıyorsa minimize eder:
$$ \lambda \ge \lambda_{\max} = \frac{1}{n} \lVert X^{\mathsf T} y \rVert_\infty . $$ {#eq:rgl-lambda-max}
:::

::: proof
$\hat b = 0$ için artık $y$'dir ve her katsayı 0'dır. Bu yüzden @eq:rgl-kkt, her $j$ için $\lvert x_j^{\mathsf T} y \rvert / n \le \lambda$ olmasını ister; bu da @eq:rgl-lambda-max koşuludur. Bu, @eq:rgl-lasso ölçeklemesinden sonra @prop:prox-lasso-zero önermesidir.
:::

::: lean prop:rgl-lambda-max
:::

Standartlaştırılmış sütunlar için $x_j^{\mathsf T} y / n$, $j$ ölçümünün kaliteyle kovaryansıdır. Şaraplarda $\lambda_{\max} = 0.394$'tür ve bu, alkolün kovaryansıdır. Onu $-0.318$ ile uçucu asitlik izler.

$X$'in sütunları satırlarından çoksa lassonun birçok minimum noktası olabilir. Bunların uyumları aynıdır.

::: proposition prop:rgl-fit-unique (Uyum tektir)
$\lambda > 0$ olsun. @eq:rgl-lasso fonksiyonunun bütün minimum noktalarının $X \hat b$ uyum değerleri ve 1-normu aynıdır. Dolayısıyla $X^{\mathsf T} (y - X\hat b)/n$ vektörü ve $E = \{ j : \lvert x_j^{\mathsf T} (y - X\hat b) \rvert / n = \lambda \}$ kümesi hepsi için aynıdır.
:::

::: proof
$\hat b$ ve $\tilde b$, en küçük değeri $m$ olan minimum noktaları olsun ve $X\hat b \ne X\tilde b$ olduğunu varsayalım. $u \mapsto \lVert y - u \rVert^2$ fonksiyonu kesin dışbükey, $\lVert \cdot \rVert_1$ ise dışbükeydir. Bu yüzden $c = (\hat b + \tilde b)/2$ orta noktasında şu eşitsizlik geçerli olur:
$$ F(c) < \frac12 F(\hat b) + \frac12 F(\tilde b) = m , $$
ama bu olanaksızdır. Demek ki $X\hat b = X\tilde b$'dir, iki kuadratik kısım eşittir ve $F(\hat b) = F(\tilde b)$ eşitliği $\lVert \hat b \rVert_1 = \lVert \tilde b \rVert_1$ verir. Artık aynıdır, dolayısıyla kovaryanslar ve $E$ de aynıdır.
:::

::: lean prop:rgl-fit-unique
:::

@eq:rgl-kkt gereğince her minimum noktasının sıfırdan farklı her katsayısının indisi $E$ içindedir. Katsayıların kendileri farklı olabilir: iki eşit sütun varsa bir katsayının bu ikisi arasında aynı işaretlerle her bölüştürülmesi aynı $F$'yi verir. R. J. Tibshirani, sütunlar genel konumda olduğunda minimum noktasının tek olduğunu gösterdi; $X$'in elemanlarının dağılımı sürekli olduğunda bu, 1 olasılıkla geçerlidir [@tibshirani2013]. $X$'in rankı $p$ ise, şaraplarda olduğu gibi, teklik $F$'nin kesin dışbükeyliğinden bellidir.

## Doğru parçaları

::: theorem thm:rgl-path-linear (Yol parçalı doğrusaldır) {lean="none: this library has only that the path is zero for large λ, not that it is piecewise linear"}
@eq:rgl-lasso fonksiyonunun her $\lambda > 0$ için tek bir $\hat\beta_\lambda$ minimum noktası olduğunu varsayalım. O zaman sonlu sayıda $0 < \lambda_K < \dots < \lambda_1 = \lambda_{\max}$ düğümü vardır; öyle ki $\lambda \mapsto \hat\beta_\lambda$, ardışık düğümler arasındaki her aralıkta ve $(0, \lambda_K]$ üzerinde afindir ve $\lambda \ge \lambda_{\max}$ için $\hat\beta_\lambda = 0$'dır. Yol süreklidir.
:::

::: proof
$X_A$ sütunları doğrusal bağımsız olan bir $A$ indis kümesi ve $s \in \{-1, 1\}^A$ işaretleri sabitleyin. $\lambda > 0$ için $b(\lambda)$, $A$'nın dışında 0, $A$ üzerinde ise
$$ b_A(\lambda) = (X_A^{\mathsf T} X_A)^{-1} \big( X_A^{\mathsf T} y - n\lambda s \big) $$ {#eq:rgl-piece}
olsun. Bu, $\lambda$'ya göre afindir; $r(\lambda) = y - X_A b_A(\lambda)$ artığı da öyledir. Kuruluş gereği $X_A^{\mathsf T} r(\lambda)/n = \lambda s$'dir. Bu yüzden @eq:rgl-kkt gereğince $b(\lambda)$ vektörü, ancak ve ancak $j \in A$ için $s_j b_j(\lambda) \ge 0$ ve $k \notin A$ için $\lvert x_k^{\mathsf T} r(\lambda) \rvert / n \le \lambda$ ise minimum noktasıdır. Bunlar $\lambda$'nın afin fonksiyonları arasında sonlu sayıda eşitsizliktir. Dolayısıyla bunların sağlandığı $\lambda > 0$ değerlerinin $\Lambda(A, s)$ kümesi, $(0, \infty)$ içinde kapalı bir aralıktır ve bu aralıkta $\hat\beta_\lambda = b(\lambda)$ afindir.

Her $\lambda > 0$ bir $\Lambda(A, s)$ içindedir. $A$ olarak $\hat\beta_\lambda$'nın desteğini, $s$ olarak onun işaretlerini alın. $A$ üzerinde bir $c \ne 0$ için $X_A c = 0$ olduğunu varsayalım. Küçük $\lvert t \rvert$ için $\hat\beta_\lambda + tc$ vektörünün uyumu ve işaretleri aynıdır, 1-normu ise $\lVert \hat\beta_\lambda \rVert_1 + t s^{\mathsf T} c$'dir. Minimum olma koşulu $s^{\mathsf T} c = 0$ olmasını zorunlu kılar ve o zaman bu vektörlerin hepsi minimum noktasıdır; bu, teklikle çelişir. Demek ki $X_A$'nın sütunları bağımsızdır.

En çok $3^p$ tane $(A, s)$ ikilisi vardır ve bunların aralıkları $(0, \infty)$'u örter. Düğümler, bu aralıkların sonlu sayıdaki uç noktaları olsun. Ardışık düğümler arasındaki bir aralığın içinde hiçbir uç nokta yoktur; bu yüzden onunla kesişen her $\Lambda(A, s)$ onu içerir ve yol orada afindir. Bir $\kappa$ düğümünde, düğümün sağındaki aralık kapalı bir $\Lambda(A, s)$'nin içindedir ve bu küme o zaman $\kappa$'yı da içerir; dolayısıyla yol sağdan süreklidir. Aynısı soldan da geçerlidir. Son iddia @prop:rgl-lambda-max önermesidir.
:::

Aktif kümesi $A$ ve işaretleri $s$ olan bir parçada, @eq:rgl-piece gereğince katsayılar $\lambda$ büyürken $-n (X_A^{\mathsf T} X_A)^{-1} s$ eğimiyle hareket eder. Bir katsayı 0'a ulaştığında ya da $A$'nın dışındaki bir kovaryans $\pm\lambda$'ya ulaştığında bir düğüm gelir.

## En küçük açı regresyonu

İspat, yolun nasıl izleneceğini söyler. $\lambda_{\max}$'ta, $b = 0$ ve kovaryansı mutlak değerce en büyük olan sütundan oluşan aktif küme ile başlayın. Bir sonraki olaya kadar geçerli parça boyunca ilerleyin, $A$ ile $s$'yi güncelleyin ve yineleyin. Bu, B. Efron, T. Hastie, I. Johnstone ve R. Tibshirani'nin lasso değişikliğiyle **en küçük açı regresyonu**dur (least angle regression, LARS) [@efron2004]. Her parça boyunca bütün aktif kovaryanslar $\pm\lambda$'ya eşit kalır, bu yüzden uyum aktif sütunlarla eşit açılar yaparak hareket eder.

::: algorithm alg:rgl-lars (Lasso için en küçük açı regresyonu)
Girdi: $n \ge p$ ve rankı $p$ olan $X$, $y$ yanıtı.
1. $c \leftarrow X^{\mathsf T} y / n$, $\lambda \leftarrow \lVert c \rVert_\infty$, $b \leftarrow 0$, $\lvert c_j \rvert = \lambda$ olan bir $j$ için $A \leftarrow \{ j \}$ ve $s_j \leftarrow \operatorname{sign} c_j$
2. $\lambda > 0$ olduğu sürece:
3. | $d_A \leftarrow (X_A^{\mathsf T} X_A / n)^{-1} s$ ve $a \leftarrow X^{\mathsf T} X_A d_A / n$
4. | her $k \notin A$ için: $\gamma_k$ adımı, varsa, $c_k - \gamma a_k = \pm(\lambda - \gamma)$ olan en küçük $\gamma \in (0, \lambda]$'dır
5. | her $j \in A$ için: $\gamma_j$ adımı, $(0, \lambda]$ içindeyse $-b_j/d_j$'dir
6. | $\gamma \leftarrow$ bu adımların ve $\lambda$'nın en küçüğü
7. | $b_A \leftarrow b_A + \gamma d_A$, $c \leftarrow c - \gamma a$ ve $\lambda \leftarrow \lambda - \gamma$
8. | satır 4'teki bir $\gamma_k$ adımı $\gamma$'ya eşitse: $s_k \leftarrow \operatorname{sign} c_k$ ile $k$'yi $A$'ya ekleyin
9. | satır 5'teki bir $\gamma_j$ adımı $\gamma$'ya eşitse: $j$'yi $A$'dan çıkarın
10. $\lambda$ düğümlerini ve bu düğümlerdeki $b$ vektörlerini döndürün
:::

Satır 3 parçanın yönünü verir: @eq:rgl-piece gereğince $b_A$, $\lambda$'nın her bir birimlik düşüşünde $d_A$ kadar hareket eder. Satır 9 lasso değişikliğidir. O olmadan LARS, giren her değişkeni tutar ve farklı bir yol verir. `examples/C5/shrink/lars.go` içindeki `Lars` yöntemi satır 3'teki sistemi bir LU ayrışımıyla çözer ve her parça, bu çözüme ek olarak $O(np)$ işleme mal olur.

## Şarapların yolu

@fig:rgl-lasso-path içindeki resim şarapların yolunu çizer. Alkol $\lambda_{\max} = 0.394$'te, uçucu asitlik 0.298'de, sülfatlar 0.1492'de girer. Ardından toplam kükürt dioksit 0.0745'te, klorürler 0.0717'de, sabit asitlik 0.0624'te ve pH 0.0571'de girer. Sabit asitlik 0.0418'de çıkar. Serbest kükürt dioksit 0.01435'te, sitrik asit 0.0113'te ve kalıntı şeker 0.00859'da girer. Sabit asitlik 0.00675'te yeniden girer; en son, 0.00148'de yoğunluk girer. $\lambda = 0$'da yol en küçük karelerde biter.

::: figure fig:rgl-lasso-path {fig=c5-rgl-lasso-path width=0.9}
Eğitim şaraplarının lasso yolu: on bir katsayı, $\lambda_{\max} = 0.394$'ten $\lambda_{\max}/1000$'e kadar $\lambda$'ya karşı, sağa doğru azalan logaritmik bir ölçekte. Renkler @fig:rgl-ridge-path ile aynıdır. Kesikli çizgi $\lambda = 0.0298$'i gösterir.
:::

Sabit asitliğin çıkışı ve dönüşü, lassonun değişkenleri sabit bir sırayla eklemediğini gösterir. Sabit asitlik klorürlerden sonra girer, sonra da pH girer. Sabit asitliğin pH ile güçlü bir negatif korelasyonu vardır. pH'nin katsayısı büyüdükçe pH, sabit asitliğin açıkladığının bir kısmını açıklar ve sabit asitliğin artıkla kovaryansı $\lambda$'nın altına düşer. @sec:rgl-coordinate kısmındaki sıcak başlangıçlı koordinat inişi, her düğümde LARS ile en çok $10^{-8}$ farkla uyuşur.

::: check chk:rgl-path
1. Standartlaştırılmış sütunlarda $\lambda_{\max}$, ölçümlerin kaliteyle korelasyonları hakkında bize ne söyler?
2. $X$'in iki eşit sütunu varken ve $\lambda < \lambda_{\max}$ iken lassonun iki farklı minimum noktasını verin.
3. $\lambda = 0.05$ için şarapların kaç katsayısı sıfırdan farklıdır ve bunlar hangileridir?
:::
