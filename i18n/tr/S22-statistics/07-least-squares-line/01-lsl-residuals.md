---
title: "Artıklar"
source: content/S22-statistics/07-least-squares-line/01-lsl-residuals.md
source_hash: "d1b5c9e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = a + bx$ doğrusu her $x$ için bir değer verir. Verinin bir $(x_i, y_i)$ noktası için doğru, $\hat{y}_i = a + b x_i$ tahmin değerini verir. Bu değer “y şapka” diye okunur. Nokta doğrunun üstünde, doğrunun üzerinde ya da doğrunun altında olur. Sapmayı $y$ yönünde ölçeriz, çünkü doğru $y$'yi tahmin etmek için kurulur.

## Artıklar ve kareleri

::: definition def:lsl-residual (Artık ve artık kareler toplamı)
$(x_1, y_1), \dots, (x_n, y_n)$ değer çiftleri ve $y = a + bx$ bir doğru olsun. $i$ noktası için **artık** şu sayıdır:
$$ e_i = y_i - \hat{y}_i = y_i - (a + b x_i) . $$
Doğrunun **artık kareler toplamı** $\sum_{i=1}^{n} e_i^2$ sayısıdır.
:::

S14'te artığa noktanın hatası demiştik. Doğrunun üstündeki bir noktanın artığı pozitif, altındaki bir noktanın artığı negatiftir. @fig:lsl-opening içinde artıklar düşey doğru parçalarıdır.

Neden kareler? S14'te artıkların toplamının, ancak ve ancak doğru ortalamalar noktasından geçtiğinde 0 olduğunu ispatladık (@prop:trd-means). Yani $(\bar{x}, \bar{y})$ noktasından geçen her doğrunun toplamı 0'dır; yatık olanların da dik olanların da. Artıkların toplamı bunların arasında seçim yapamaz. Kareler hiçbir zaman negatif değildir, bu yüzden bir pozitif ve bir negatif artık birbirini götüremez. Kareler büyük sapmaları küçüklerden daha çok cezalandırır ve tam kareye tamamlama ile yapabileceğimiz bir cebire götürür.

::: example ex:lsl-residuals (İki doğrunun artıkları)
@ex:crr-study örneğindeki beş öğrenciyi alın: çalışma saatleri $x = 1, 2, 3, 4, 5$ ve puanlar $y = 50, 55, 65, 60, 70$.

$y = 50 + 4x$ doğrusu için tahmin değerleri 54, 58, 62, 66, 70'tir. Artıklar $-4, -3, 3, -6, 0$ ve artık kareler toplamı $16 + 9 + 9 + 36 + 0 = 70$'tir.

$y = 46.5 + 4.5x$ doğrusu için tahmin değerleri 51, 55.5, 60, 64.5, 69'dur. Artıklar $-1, -0.5, 5, -4.5, 1$ ve artık kareler toplamı $1 + 0.25 + 25 + 20.25 + 1 = 47.5$'tir. İkinci doğru veriye daha iyi uyar. Kısım 2, hiçbir doğrunun 47.5'ten daha iyisini yapamayacağını gösterir.
:::

## En iyi sabit

En basit doğrularla, yani $y = c$ yatay doğrularıyla başlarız. Bunlar, $x$ ne olursa olsun her nokta için aynı $c$ değerini tahmin eder. Hangi $c$ en iyisidir?

::: proposition prop:lsl-constant (Ortalama en iyi sabittir)
$y_1, \dots, y_n$ listesinin ortalaması $\bar{y}$ ve standart sapması $\sigma_y$ olsun. Her $c$ sayısı için şu eşitlik geçerlidir:
$$ \sum_{i=1}^{n} (y_i - c)^2 = n\sigma_y^2 + n(\bar{y} - c)^2 . $$
Bu yüzden kareler toplamı ancak ve ancak $c = \bar{y}$ olduğunda en küçüktür ve en küçük değeri $n\sigma_y^2$'dir.
:::

::: proof
$y_i - c = (y_i - \bar{y}) + (\bar{y} - c)$ yazın ve karesini alın:
$$ (y_i - c)^2 = (y_i - \bar{y})^2 + 2(\bar{y} - c)(y_i - \bar{y}) + (\bar{y} - c)^2 . $$
Bu eşitliği $i$ üzerinden toplayın ve @prop:sig-add, @prop:sig-factor ve @prop:sig-constant önermelerini kullanın. $\sigma_y$'nin tanımı gereğince ilk terimlerin toplamı $n\sigma_y^2$ olur. Ortadaki terimlerin toplamı $2(\bar{y} - c) \sum (y_i - \bar{y}) = 0$ olur, çünkü ortalamadan sapmaların toplamı 0'dır (@prop:zsc-mean-sd). Son terim her $i$ için aynıdır, bu yüzden toplamı $n(\bar{y} - c)^2$ olur.

Birinci terim olan $n\sigma_y^2$, $c$'ye bağlı değildir. İkinci terim en az 0'dır ve ancak ve ancak $c = \bar{y}$ ise 0'dır. Bu, @prop:cs-least önermesinin $c$ değişkeni, $h = \bar{y}$ tepe noktası ve $k = n\sigma_y^2$ ile kullanılmasıdır.
:::

::: example ex:lsl-constant (Yine puanlar)
Beş puanın ortalaması 60'tır ve sapmaları $-10, -5, 5, 0, 10$'dur. Bunların kareleri toplamı 250 eder, yani $5\sigma_y^2 = 250$. @prop:lsl-constant gereğince $y = c$ doğrusunun artık kareler toplamı $250 + 5(c - 60)^2$'dir. $c = 55$ için bu değer $250 + 125 = 375$'tir. @fig:lsl-constant parabolü gösteriyor.
:::

::: figure fig:lsl-constant {fig=s22-lsl-constant width=1}
(a) Beş puan, $y = 60$ yatay doğrusu ve artıkları. (b) $y = c$ doğrusunun artık kareler toplamı $250 + 5(c - 60)^2$'dir ve en küçük değerini ortalama olan $c = 60$ için alır.
:::

Önerme, ortalamayı kullanmak için yeni bir neden verir: kareler anlamında bir listeyi en iyi tahmin eden tek değer odur. Varyansı da yeni bir biçimde okumamızı sağlar: $\sigma_y^2$ varyansı, en iyi sabitin artıklarının karelerinin ortalamasıdır. $y = \bar{y}$ doğrusu $x$'i hiç kullanmaz, bu yüzden onu karşılaştırma ölçütü olarak kullanırız. $x$'i kullanan bir doğru $n\sigma_y^2$ değerinden daha iyisini yapmalıdır.

::: pitfall pit:lsl-horizontal (Artıklar düşeydir)
Artık, noktadan doğruya olan düşey uzaklıktır, en kısa uzaklık değildir. En kısa uzaklık doğruya dik açıyla uzanır. Düşey uzaklıklarla elde edilen doğru, $y$'yi $x$'ten tahmin etmek için en iyi doğrudur. Kısım 5, $x$'i $y$'den tahmin etmenin başka bir doğru gerektirdiğini gösterir.
:::

::: remark rem:lsl-median
Kareler yerine $|y_i - c|$ mutlak değerlerini toplarsak en iyi sabit ortalama değil, listenin ortancasıdır. @exr:lsl-median alıştırması bunu kısa bir liste için kontrol eder. Kareler cebirle daha kolay işlenir ve ortalamaya götürür.
:::

::: check chk:lsl-residuals
$(0, 1)$, $(1, 3)$, $(2, 2)$, $(3, 6)$ noktaları ve $y = 1 + x$ doğrusu için artıkları ve artık kareler toplamını bulun. Sonra en iyi yatay doğruyu ve onun artık kareler toplamını bulun.
:::
