---
title: "Doğru veriye ne kadar iyi uyuyor?"
source: content/S22-statistics/07-least-squares-line/04-lsl-fit.md
source_hash: "5c761fa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sigma_x > 0$ olan her çift listesinin bir en küçük kareler doğrusu vardır; yuvarlak bir nokta bulutunun ya da bir parabol üzerindeki noktaların bile. Bu yüzden doğrunun veriye ne kadar iyi uyduğunu söylemenin yollarına ihtiyacımız var. Bu kısım artıkların büyüklüğünü ölçer ve örüntülerine bakar.

## En iyi doğrunun artıkları

::: theorem thm:lsl-residuals (En küçük kareler doğrusunun artıkları)
$\sigma_x > 0$ ve $\sigma_y > 0$ olan çiftlerin en küçük kareler doğrusunun artıkları $e_1, \dots, e_n$ olsun. O zaman:

1. artıkların toplamı 0'dır, yani ortalamaları 0'dır;
2. $\sum_{i=1}^{n} (x_i - \bar{x}) e_i = 0$;
3. $e_i^2$ değerlerinin ortalaması $\sigma_y^2 (1 - r^2)$'dir, bu yüzden artıkların standart sapması $\sigma_e = \sigma_y \sqrt{1 - r^2}$'dir.
:::

::: proof
@sec:lsl-line kısmında gördüğümüz gibi, $b = r\frac{\sigma_y}{\sigma_x}$ olmak üzere $e_i = (y_i - \bar{y}) - b(x_i - \bar{x})$ olur.

1. $y$'nin ve $x$'in sapmalarının toplamı 0'dır, bu yüzden $\sum e_i = 0 - b \cdot 0 = 0$.

2. @prop:sig-add, @prop:sig-factor ve @prop:crr-formula gereğince şu eşitlik geçerlidir:
$$ \sum (x_i - \bar{x}) e_i = \sum (x_i - \bar{x})(y_i - \bar{y}) - b \sum (x_i - \bar{x})^2 = n r \sigma_x \sigma_y - r\frac{\sigma_y}{\sigma_x} \cdot n\sigma_x^2 = 0 . $$

3. @thm:lsl-line gereğince $\sum e_i^2 = n\sigma_y^2(1 - r^2)$ olur. Bunu $n$'ye bölün. 1. madde gereğince artıkların ortalaması 0'dır, bu yüzden karelerinin ortalaması onların varyansıdır.
:::

Teoremin 2. maddesi, artıkların $x$ ile doğrusal bir ilişkisi olmadığını söyler: $\sigma_e > 0$ ise @prop:crr-formula gereğince artıkların $x$ ile korelasyonu 0'dır. Doğru, bütün doğrusal eğilimi almıştır. Geriye kalanda eğilim yoktur.

Teoremin 3. maddesi, tipik bir sapmanın büyüklüğünü verir. İçecekler için $\sigma_e = 27.97 \sqrt{1 - 0.9662^2} = 7.2$ içecektir. Beş öğrenci için $\sigma_e = 5\sqrt{2} \cdot \sqrt{0.19} = 3.08$ puandır.

## Varyansın payı

::: definition def:lsl-r2 (Belirlilik katsayısı)
En küçük kareler doğrusunun **belirlilik katsayısı** şu sayıdır:
$$ 1 - \frac{\text{doğrunun artık kareler toplamı}}{\text{yatay doğrunun artık kareler toplamı, } y = \bar{y}} . $$
:::

$y = \bar{y}$ doğrusu, $x$'i kullanmayan en iyi doğrudur ve artık kareler toplamı $n\sigma_y^2$'dir (@prop:lsl-constant). En küçük kareler doğrusunun artık kareler toplamı $n\sigma_y^2(1 - r^2)$'dir. Bu yüzden belirlilik katsayısı şudur:
$$ 1 - \frac{n\sigma_y^2 (1 - r^2)}{n\sigma_y^2} = r^2 . $$
Bu, doğrunun $x$ ile açıkladığı $y$ varyansının payıdır. $1 - r^2$ ise artıklarda kalan paydır.

::: proposition prop:lsl-split (Varyans ikiye ayrılır)
En küçük kareler doğrusunun $\hat{y}_i$ tahmin değerlerinin ortalaması $\bar{y}$, varyansı $r^2 \sigma_y^2$'dir. Bu yüzden varyans, tahminlerin varyansı ile artıkların varyansının toplamıdır:
$$ \sigma_y^2 = r^2 \sigma_y^2 + \sigma_y^2 (1 - r^2) , $$
yani tahminlerin varyansı artı artıkların varyansı.
:::

::: proof
Burada $\hat{y}_i = \bar{y} + b(x_i - \bar{x})$'dir. $x$'in sapmalarının toplamı 0'dır, bu yüzden $\hat{y}_i$ değerlerinin ortalaması $\bar{y}$'dir. Sapmaları $b(x_i - \bar{x})$ olduğundan, @prop:sig-factor gereğince varyansları $b^2 \sigma_x^2 = r^2 \frac{\sigma_y^2}{\sigma_x^2} \sigma_x^2 = r^2 \sigma_y^2$'dir. @thm:lsl-residuals gereğince artıkların varyansı $\sigma_y^2 (1 - r^2)$'dir. İkisinin toplamı $\sigma_y^2$ eder.
:::

::: example ex:lsl-r2 (İçecekler için pay)
İçecekler için $r^2 = 0.9662^2 = 0.934$'tür. Sıcaklık, satışların varyansının yaklaşık %93'ünü açıklar. Artık kareler toplamı 623.6'dır. $y = \bar{y}$ doğrusu için bu değer $12\sigma_y^2 = 9390.7$'dir. @ex:lsl-tests örneğindeki iki sınav için $r^2 = 0.37$'dir: birinci sınav, ikinci sınavın varyansının yalnızca yaklaşık üçte birini açıklar.
:::

::: pitfall pit:lsl-r2 ($0 < r < 1$ ise $r^2$, $r$'den küçüktür)
0.5'lik bir korelasyon yarım gibi gelir ama varyansın yalnızca $0.5^2 = \%25$'ini açıklar. Artıkların standart sapması $\sigma_y$'nin $\sqrt{1 - 0.25} = 0.87$ katıdır. Yani 0.5'lik bir korelasyon, bir tahminin tipik hatasını yalnızca %13 küçültür.
:::

## Artık grafikleri

$r^2$ ve $\sigma_e$ sayıları artıkların ne kadar büyük olduğunu söyler. Bir doğrunun doğru biçim olup olmadığını söylemezler. Bunun için artıkları çizeriz.

::: definition def:lsl-residual-plot (Artık grafiği)
Bir doğrunun **artık grafiği**, $(x_i, e_i)$ noktalarının saçılım grafiğidir: her $x$ değeri, kendi noktasının artığıyla birlikte çizilir.
:::

@thm:lsl-residuals gereğince en küçük kareler doğrusunun artıklarının ortalaması 0'dır ve $x$ ile doğrusal bir ilişkileri yoktur. Doğrusal biçim uygunsa artık grafiği 0 çevresinde örüntüsüz bir banttır. Artık grafiğindeki bir eğri, genişleyen bir yelpaze ya da uzakta tek bir nokta bir uyarıdır. @fig:lsl-residuals iyi bir grafiği ve kötü bir grafiği gösterir.

::: figure fig:lsl-residuals {fig=s22-lsl-residuals width=1}
Anscombe'un [@anscombe1973] I ve II kümelerinin, ortak $y = 3 + 0.5x$ doğrularına göre artık grafikleri. I. kümede örüntü yoktur. II. kümenin artıkları bir kemer çizer, bu yüzden II. kümeye bir eğri doğrudan daha iyi uyar.
:::

::: example ex:lsl-anscombe (Doğrusu aynı olan iki küme)
@fig:crr-anscombe içindeki I ve II kümelerinin en küçük kareler doğrusu aynıdır: $y = 3 + 0.5x$. $r^2 = 0.816^2 = 0.67$ değeri de aynıdır. @fig:lsl-residuals bunların artık grafiklerini gösterir. I. kümede artıklar her $x$ için 0'ın altında ve üstünde dağılır. II. kümede iki uçta negatif, ortada pozitiftir. Doğrunun hataları düzenli bir biçim gösterir, bu yüzden II. küme için doğrusal biçim yanlıştır.
:::

::: check chk:lsl-fit
Bazı çiftlerin en küçük kareler doğrusunda $r = -0.8$ ve $\sigma_y = 15$'tir. (a) Doğru, $y$ varyansının hangi payını açıklar? (b) Artıkların standart sapmasını bulun. (c) Artık grafiği bir yelpaze gösteriyor: küçük $x$ için küçük artıklar, büyük $x$ için büyük artıklar. Bu ne söylüyor?
:::
