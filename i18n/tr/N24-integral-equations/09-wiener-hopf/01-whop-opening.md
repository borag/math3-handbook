---
title: Uzak ucu olmayan bir yarı doğru
source: content/N24-integral-equations/09-wiener-hopf/01-whop-opening.md
source_hash: "7b96c48b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir parçacık doğrunun $x > 0$ olan bir noktasından yola çıkıyor. Ziyaret ettiği her noktada $\frac14$ olasılıkla duruyor. Aksi hâlde $\frac12 e^{-|t|}$ yoğunluklu rastgele bir $t$ uzaklığı kadar sola ya da sağa sıçrıyor. $x < 0$ olan bir noktaya düşen parçacık kaybolur. $u(x)$, parçacığın ziyaret ettiği $\ge 0$ noktalarının ortalama sayısı olsun ve başlangıç birincisi sayılsın. İlk sıçramadan sonra sayım yeni noktadan yeniden başlar, dolayısıyla
$$ u(x) = 1 + \lambda \int_0^\infty e^{-|x - y|} \, u(y) \, dy , \qquad x > 0 , $$ {#eq:whop-opening}
ve burada $\lambda = \frac34 \cdot \frac12 = \frac38$'dir. Bu denklemi her gerçek $\lambda$ için inceliyoruz. Bu, çekirdeği yalnızca $x - y$'ye bağlı olan bir integral denklemidir, ama aralığın yalnızca bir ucu vardır.

::: example ex:whop-opening (λ = 3/8 için çözüm)
$x = 0$'da $u(x) = 4 - 2e^{-x/2}$'yi deneyelim. Sol taraf 2'dir. Sağ taraf şudur:
$$ 1 + \tfrac38 \int_0^\infty e^{-y} \big( 4 - 2e^{-y/2} \big) \, dy = 1 + \tfrac38 \Big( 4 - \frac{2}{3/2} \Big) = 1 + \tfrac38 \cdot \tfrac83 = 2 . $$
Fonksiyon denklemi başka her $x$'te de sağlar (@exr:whop-check-solution). Değerlerinden bazıları buradadır.

| $x$ | 0 | 1 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- | --- |
| $u(x)$ | 2 | 2.7869 | 3.2642 | 3.7293 | 3.9634 |

Kenar olmasaydı parçacık hiçbir zaman bir uçta kaybolmazdı. $\big( \frac34 \big)^{n-1}$ olasılıkla $n$ ya da daha çok nokta ziyaret eder, dolayısıyla ortalama sayı $\frac{1}{1 - 3/4} = 4$'tür. Bu, bütün doğru üzerindeki denklemin sabit çözümüdür, çünkü $\int_{-\infty}^\infty e^{-|x-y|} \, dy = 2$ ve $4 = 1 + \frac38 \cdot 2 \cdot 4$'tür.
:::

Kenardan uzakta $u$, bütün doğru için olan 4 değerine yakındır. Kenarda bunun yarısıdır. Fark $2e^{-x/2}$'dir, dolayısıyla 2 uzunluğu boyunca $e$'de birine iner (@fig:whop-edge). $e^{-|x-y|}$ çekirdeğinin uzunluğu 1 olduğu hâlde kenar yaklaşık 2'lik bir uzunluk boyunca hissedilir.

## Türevli bir denklem

Bu çekirdek için bütün çözümleri elle bulabiliriz. $u$ sınırlı olsun ve şunu koyalım:
$$ v(x) = \int_0^\infty e^{-|x-y|} \, u(y) \, dy = e^{-x} \int_0^x e^y \, u(y) \, dy + e^x \int_x^\infty e^{-y} \, u(y) \, dy . $$
$u$ sürekliyse iki kez türev almak $v'' = v - 2u$ verir. Kenarda $v'(0) = v(0)$'dır, çünkü ikisi de $\int_0^\infty e^{-y} u(y) \, dy$'dir. @eq:whop-opening denkleminin bir çözümü $u = 1 + \lambda v$'dir, dolayısıyla süreklidir ve şunu sağlar:
$$ u'' = (1 - 2\lambda) \, u - 1 , \qquad u'(0) = u(0) - 1 . $$ {#eq:whop-opening-ode}
Tersine, $u$, @eq:whop-opening-ode probleminin sınırlı bir çözümü ve $w = u - 1 - \lambda v$ olsun. O zaman $w'' = (1 - 2\lambda)u - 1 - \lambda v + 2\lambda u = w$ ve $w'(0) = w(0)$'dır. Demek ki $w$, $e^x$'in bir katıdır. $w$ sınırlı olduğundan $w = 0$'dır ve $u$ integral denklemini çözer.

*$\lambda < \frac12$ durumu.* $b = \sqrt{1 - 2\lambda}$ ile diferansiyel denklemin sınırlı çözümleri $\frac{1}{b^2} + Ce^{-bx}$'tir. 0'daki koşul $-bC = \frac{1}{b^2} + C - 1$'dir. Demek ki tam olarak bir sınırlı çözüm vardır:
$$ u(x) = \frac{1}{b^2} - \Big( \frac{1}{b^2} - \frac1b \Big) e^{-bx} , \qquad u(0) = \frac1b , \quad u(\infty) = \frac{1}{b^2} . $$ {#eq:whop-opening-solution}
$\lambda = \frac38$ için $b = \frac12$'dir.

*$\lambda = \frac12$ durumu.* Parçacık hiç durmaz. Bütün doğru üzerinde ziyaretlerin ortalama sayısı sonsuzdur. Yarı doğru üzerinde diferansiyel denklemin çözümleri $-\frac{x^2}{2} + ax + a + 1$'dir ve hiçbiri sınırlı değildir. 1 terimi olmayan denklemin, büyüyen $1 + x$ çözümü vardır.

*$\lambda > \frac12$ durumu.* $\beta = \sqrt{2\lambda - 1}$ ile, 1 terimi olmayan denklemin şu sınırlı çözümü vardır:
$$ u(x) = \sin \beta x + \beta \cos \beta x , $$ {#eq:whop-opening-wave}
çünkü $u'(0) = \beta = u(0)$ ve $u'' = -\beta^2 u$'dur. Demek ki @eq:whop-opening denkleminin sınırlı bir çözümü hiçbir zaman tek türlü değildir.

## Açıklanacak üç sayı

$\lambda = \frac38$ için çözümü üç sayı betimler: 4 limiti, kenardaki 2 değeri ve üstel fonksiyonun $\frac12$ hızı. Onları bir diferansiyel denklemle bulduk ve bu yalnızca $e^{-|x|}$ gibi çekirdekler için işe yarar. Bu bölüm limiti ve kenardaki değeri başka integrallenebilir $k(x - y)$ çekirdekleri için de, hızları ise çekirdek üstel fonksiyonların bir toplamı olduğunda bulur. Üç sayının hepsi bir fonksiyondan, *sembol*den gelir:
$$ \sigma(\omega) = 1 - \int_{-\infty}^\infty k(x) \, e^{i\omega x} \, dx , \qquad \omega \in \mathbb{R} . $$
$k(x) = \frac38 e^{-|x|}$ için bu $\sigma(\omega) = \frac{\omega^2 + 1/4}{\omega^2 + 1}$'dir. Limit $\frac{1}{\sigma(0)} = 4$'tür ve bu, bütün doğruya ait bir olgudur. $\sigma$'nın sıfırları $\pm \frac i2$'dir ve $\frac12$ hızını verirler. Kenardaki değer $\frac{1}{\sqrt{\sigma(0)}} = 2$'dir. Bu son kuralı tahmin etmek kolay değildir. $\int |k| \, dx < 1$ koşulunu sağlayan, gerçek değerli ve çift fonksiyon olan her çekirdek için geçerlidir ve bunu @prop:whop-constant ispatlar.

Üç durum sembolde de görülür. $\lambda < \frac12$ için sembol gerçek doğru üzerinde pozitiftir. $\lambda = \frac12$ için $\omega = 0$'da 0'dır; $\lambda > \frac12$ için ise $\omega = \pm\beta$'da 0'dır ve bu, @eq:whop-opening-wave dalgasının frekansıdır.

::: check chk:whop-opening
1. Parçacık şimdi her noktada $\frac19$ olasılıkla dursun. $\lambda$, $u(0)$ ve $u(\infty)$'u bulun.
2. Hangi $\lambda < 0$ için $u$'nun kenardaki değeri $u(\infty)$ limitinin 3 katına eşittir?
3. $\lambda = \frac12$ için $1 + x$ neden @eq:whop-opening denkleminin 1 terimi olmayan biçiminin bir çözümüdür?
:::
