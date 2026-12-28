---
title: "Ridge regresyonu"
source: content/C5-data-analysis/04-ridge-lasso/02-rgl-ridge.md
source_hash: "1e54515a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ridge regresyonu, katsayıların uzunluğunun karesine bir ceza ekler. Bu kısım onu P2'den hatırlatır, temel doğrultular boyunca ne kadar küçülttüğünü ölçer ve etkin parametre sayısını sayar.

## Kestirici

$\lambda > 0$ olsun. @def:ols-ridge içindeki ridge kestiricisi, $\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2$ ifadesinin tek minimum noktasıdır:
$$ \hat\beta_\lambda = (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} y . $$ {#eq:rgl-ridge}
$X^{\mathsf T} X + \lambda I$ matrisi pozitif tanımlıdır, bu yüzden ters matris her $X$ için vardır. @pit:ols-ridge-scale içinde önerildiği gibi, standartlaştırılmış katsayılara ceza uygular ve $\bar y$ sabit terimini cezanın dışında bırakırız. C3'te aynı problem, $\lambda^2 \lVert x \rVert^2$ cezalı [[tikhonov-regularization|Tikhonov düzenlileştirmesi]]dir; dolayısıyla bu bölümdeki $\lambda$ ağırlığı, @thm:svdc-filter içindeki $\lambda^2$'dir.

Uyum değerleri $X \hat\beta_\lambda = H_\lambda y$'dir; buradaki ridge şapka matrisi şudur:
$$ H_\lambda = X (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} . $$ {#eq:rgl-hat}
$\lambda = 0$ için bu, en küçük karelerin [[hat-matrix|şapka matrisi]], yani $X$'in sütun uzayı üzerine ortogonal izdüşümdür.

## Temel doğrultular boyunca küçültme

$X = U D V^{\mathsf T}$ indirgenmiş bir tekil değer ayrışımı olsun; tekil değerler $d_1 \ge \dots \ge d_p > 0$, $U$'nun sütunları $u_j$, $V$'nin sütunları $v_j$ olsun. $X$'in sütunlarının ortalaması 0'dır; bu yüzden $v_j$'ler eğitim şaraplarının temel doğrultularıdır ve $X v_j = d_j u_j$ onların temel skorlarıdır (@def:eym-scores). @prop:ols-ridge-svd gereğince
$$ X \hat\beta_\lambda = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} \, u_j u_j^{\mathsf T} y . $$ {#eq:rgl-ridge-svd}
En küçük kareler, $y$'nin her temel skor boyunca olan $u_j u_j^{\mathsf T} y$ bileşenini bütünüyle tutar. Ridge regresyonu onu $d_j^2 / (d_j^2 + \lambda)$ küçültme çarpanıyla çarpar. Çarpan, $d_j^2$'nin $\lambda$'ya göre büyük olduğu yerde 1'e, küçük olduğu yerde 0'a yakındır.

Şaraplarda $d_1^2 = 3707$ ve $d_{11}^2 = 71.9$'dur, dolayısıyla $X$'in koşul sayısı 7.18'dir. @fig:rgl-shrink içindeki resim üç ağırlık için çarpanları çizer. @sec:rgl-choose kısmının seçtiği $\lambda = 224$ ağırlığında çarpan, birinci doğrultudaki 0.943'ten son doğrultudaki 0.243'e iner.

::: figure fig:rgl-shrink {fig=c5-rgl-shrink width=0.8}
Ridge regresyonunun eğitim şaraplarındaki $d_j^2/(d_j^2 + \lambda)$ küçültme çarpanları; $j = 1, \dots, 11$ temel doğrultuları üzerinde, $\lambda = 100$, 224 ve 1000 için.
:::

$j$ temel skorunun varyansı $d_j^2/n$'dir, yani son doğrultular şarapların en az değiştiği doğrultulardır. Orada veri $y$ hakkında en az şey söyler ve en küçük kareler uyumunda gürültü en fazladır. Ridge regresyonu en az bu doğrultulara güvenir.

## Etkin serbestlik derecesi

Bağımsız $p$ sütunlu en küçük kareler $p$ parametre uydurur ve şapka matrisinin izi $p$'dir. Ridge regresyonu aynı $p$ katsayıyı uydurur, ama ceza onları geri tutar. İz, bunlardan etkin olarak kaç tanesinin uydurulduğunu sayar.

::: definition def:rgl-effective-df (Etkin serbestlik derecesi)
$\lambda \ge 0$ ağırlıklı ridge regresyonu için $\operatorname{df}(\lambda) = \operatorname{tr} H_\lambda$ sayısına **etkin serbestlik derecesi** (effective degrees of freedom) denir.
:::

::: lean def:rgl-effective-df
:::

::: theorem thm:rgl-effective-df (Ridge regresyonunun serbestlik derecesi)
$X$'in rankı $p$ olsun. O zaman
$$ \operatorname{df}(\lambda) = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} . $$ {#eq:rgl-df}
Dolayısıyla $\operatorname{df}(0) = p$ olur, $\operatorname{df}$ fonksiyonu $[0, \infty)$ üzerinde kesin azalandır ve $\lambda \to \infty$ iken $\operatorname{df}(\lambda) \to 0$ olur.
:::

::: proof
$X = UDV^{\mathsf T}$ ve $V^{\mathsf T} V = V V^{\mathsf T} = I$ eşitliklerinden $X^{\mathsf T} X + \lambda I = V (D^2 + \lambda I) V^{\mathsf T}$ elde ederiz. Bunun tersi $V (D^2 + \lambda I)^{-1} V^{\mathsf T}$'dir, dolayısıyla
$$ H_\lambda = U D V^{\mathsf T} V (D^2 + \lambda I)^{-1} V^{\mathsf T} V D U^{\mathsf T} = U \operatorname{diag}\Big( \frac{d_j^2}{d_j^2 + \lambda} \Big) U^{\mathsf T} . $$
İz, $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ eşitliğini sağlar ve $U^{\mathsf T} U = I$'dır. Bu yüzden $\operatorname{tr} H_\lambda$, köşegen matrisin izidir; bu da @eq:rgl-df eşitliğidir. $d_j > 0$ olduğundan $\lambda = 0$ için her terim 1'dir. Her terim $\lambda$'ya göre kesin azalandır ve 0'a yakınsar, dolayısıyla toplam da öyledir.
:::

::: lean thm:rgl-effective-df
:::

Demek ki $\lambda$ ağırlığı modeli, $p$ parametreli en küçük karelerden hiç parametresi olmayan sabit $\bar y$ öngörüsüne taşır. @fig:rgl-ridge-path içindeki resim, ridge katsayılarını $\lambda$ yerine $\operatorname{df}(\lambda)$'ya karşı çizer. Bu ölçek $\lambda$'nın birimlerine bağlı değildir. Şaraplarda $\operatorname{df}(100) = 9.24$, $\operatorname{df}(224) = 8.07$ ve $\operatorname{df}(1000) = 4.99$'dur.

::: figure fig:rgl-ridge-path {fig=c5-rgl-ridge-path width=0.85}
Eğitim şaraplarının ridge katsayıları, etkin serbestlik derecesine karşı. Sağ uç en küçük karelerdir, sol uç $b = 0$'dır. Beş ölçüm renklidir: alkol, uçucu asitlik, sülfatlar, yoğunluk ve sabit asitlik. Kesikli çizgi $\lambda = 224$'ü gösterir.
:::

Her katsayının 0'a doğru hareket ettiği doğru değildir. $\lambda = 224$ için alkol 0.317'den 0.247'ye iner, ama yoğunluk $-0.011$'den $-0.058$'e, sabit asitlik ise 0.026'dan 0.049'a gider. Ridge regresyonu uyumu temel doğrultular boyunca küçültür ve bir katsayı bunların hepsi üzerinden bir toplamdır. Korelasyonlu sütunlar benzer katsayılar almaya eğilimlidir.

## Yanlılık, varyans ve bir önsel

Küçültme bir yanlılığa mal olur ve karşılığında daha küçük bir varyans sağlar. @thm:ols-ridge-mse gereğince, her gerçek $\beta$ için bir $\lambda > 0$ en küçük karelerden daha küçük bir toplam hata kareler ortalaması verir. En iyi ağırlık, bilmediğimiz $\beta$ ve $\sigma^2$'ye bağlıdır.

Kestiricinin iki başka yorumu işe yarar. Birincisi cezanın yerine bir yuvar, ikincisi bir [[prior-distribution|önsel dağılım]] koyar.

::: proposition prop:rgl-ridge-prior (Ridge regresyonunun iki yorumu) {lean="none: this library has only the reading with a ball, not the one with a normal prior"}
$\lambda > 0$ olsun.

1. $t = \lVert \hat\beta_\lambda \rVert$ olsun. O zaman $\hat\beta_\lambda$, $\lVert b \rVert \le t$ yuvarı üzerinde $\lVert y - Xb \rVert^2$ ifadesini minimize eder.
2. $\varepsilon \sim N(0, \sigma^2 I)$ olmak üzere $y = X\beta + \varepsilon$ olsun ve $\beta$'ya $N(0, \tau^2 I)$ önselini verin. O zaman $\beta$'nın [[posterior-distribution|sonsalı]] normaldir ve $\lambda = \sigma^2 / \tau^2$ olmak üzere beklenen değeri de modu da $\hat\beta_\lambda$'dır.
:::

::: proof
1. $\lVert b \rVert \le t$ olsun ve $\lVert y - Xb \rVert^2 < \lVert y - X\hat\beta_\lambda \rVert^2$ olduğunu varsayalım. O zaman şu eşitsizlik geçerlidir:
$$ \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2 < \lVert y - X\hat\beta_\lambda \rVert^2 + \lambda t^2 , $$
ve sağ taraf, cezalı amaç fonksiyonunun $\hat\beta_\lambda$ noktasındaki değeridir. Bu, $\hat\beta_\lambda$'nın minimum noktası olmasıyla çelişir.

2. Sonsal yoğunluk, olabilirlik ile önselin çarpımıyla orantılıdır. Logaritması, bir sabit farkıyla, şudur:
$$ -\frac{1}{2\sigma^2} \lVert y - Xb \rVert^2 - \frac{1}{2\tau^2} \lVert b \rVert^2 = -\frac{1}{2\sigma^2} \Big( \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2 \Big) . $$
Parantezi açın: $b^{\mathsf T} (X^{\mathsf T} X + \lambda I) b - 2 b^{\mathsf T} X^{\mathsf T} y + \lVert y \rVert^2$ olur. $M = X^{\mathsf T} X + \lambda I$ ile kareye tamamlayın. Parantez, $(b - \hat\beta_\lambda)^{\mathsf T} M (b - \hat\beta_\lambda)$ ile $b$ içermeyen bir terimin toplamıdır. Dolayısıyla sonsal $N(\hat\beta_\lambda, \sigma^2 M^{-1})$'dir. Normal bir yoğunluğun beklenen değeri, yoğunluğun maksimum noktasındadır.
:::

Büyük bir $\tau^2$ önsel varyansı, katsayıların küçük olduğuna zayıf bir inanç demektir ve küçük bir $\lambda$ verir. @exr:rgl-prior-lasso lassoyu veren önseli bulur.

## Yolu hesaplamak

@prop:ols-ridge-svd gereğince tek bir tekil değer ayrışımı, kestiriciyi bütün ağırlıklar için birden verir.

::: algorithm alg:rgl-ridge (Tekil değer ayrışımıyla ridge yolu)
Girdi: rankı $p$ olan standartlaştırılmış $n \times p$ boyutlu $X$ matrisi, merkezlenmiş $y$ yanıtı ve $\lambda_1, \dots, \lambda_m \ge 0$ ağırlıkları.
1. $X = U D V^{\mathsf T}$ indirgenmiş tekil değer ayrışımını hesaplayın (@thm:svd)
2. $c \leftarrow U^{\mathsf T} y$
3. $k = 1, \dots, m$ için:
4. | $\hat\beta_{\lambda_k} \leftarrow V w$; burada $w_j = d_j c_j / (d_j^2 + \lambda_k)$
5. | $\operatorname{df}(\lambda_k) \leftarrow \sum_j d_j^2 / (d_j^2 + \lambda_k)$
6. katsayıları ve serbestlik derecelerini döndürün
:::

Tekil değer ayrışımının maliyeti $O(np^2)$ işlemdir; ondan sonra her ağırlık $O(p^2)$ işleme mal olur. `examples/C5/shrink/ridge.go` içindeki `Ridge` tipi $D$, $V$ ve $c$'yi saklar; `Coef`, `Shrink` ve `DF` yöntemleri katsayıları, çarpanları ve serbestlik derecesini döndürür.

::: check chk:rgl-ridge
1. $X^{\mathsf T} X = n I$ olduğunda $H_\lambda$ ve $\operatorname{df}(\lambda)$ nedir?
2. Şaraplarda, $\lambda = 224$ ağırlıklı ridge regresyonu en çok hangi temel doğrultuyu küçültür ve hangi çarpanla?
3. Sonsal yorumunda, $\sigma^2$ gürültü varyansı iki katına çıkarsa $\lambda$'ya ne olur?
:::
