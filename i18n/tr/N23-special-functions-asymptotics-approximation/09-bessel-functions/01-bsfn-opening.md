---
title: Bir davul ve bir yıldız
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/01-bsfn-opening.md
source_hash: "bd7e26ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir davulun tonları

Yarıçapı 1 olan yuvarlak bir davul modlar hâlinde titreşir. N4 bunları değişkenlerine ayırma yöntemiyle buldu (@sec:frob-bessel-zeros). $(n, k)$ modunda zarın biçimi şudur:
$$ J_n(j_{n,k} \, r) \cos n\theta , \qquad n \ge 0 , \; k \ge 1 , $$
burada $j_{n,k}$, $J_n$ [[bessel-function|Bessel fonksiyonunun]] $k$ numaralı pozitif sıfırıdır ve frekans, $j_{n,k}$'nin sabit bir katıdır. @fig:bsfn-drum ilk altı modu gösteriyor.

Bir telin frekansları en düşük frekansın $1, 2, 3, \dots$ katıdır ve biz bir ton duyarız. Davulda ikinci frekansın birinciye oranı
$$ \frac{j_{1,1}}{j_{0,1}} = \frac{3.8317059702}{2.4048255577} = 1.5933405057 , $$
ve bu, küçük sayılarla yazılan bir kesre yakın değildir. Bütün üst seslerin oranları böyledir. Demek ki bir davulun sesi, $J_n$'nin sıfırları üzerine bir sorudur. Sıfırlar nerededir? $n$ büyürse nasıl hareket ederler? Bir bilgisayarda sıfırların listesi yoksa, $j_{0,1000}$ ne kadar büyüktür?

## Bir yıldızın görüntüsü

Bir yıldız o kadar uzaktır ki ışığı bir teleskoba düzlem dalga olarak ulaşır. Görüntü yine de bir nokta değildir. Işık, yarıçapı $a$ olan yuvarlak bir açıklıktan geçer ve açıklığın her noktası bütün yönlere bir dalga yollar. Eksenle $\alpha$ açısı yapan bir yönde bu dalgalar farklı fazlarla varır ve toplamları, bir çarpan farkıyla, şudur:
$$ A = \int_{y_1^2 + y_2^2 \le a^2} e^{-2\pi i y_1 (\sin \alpha)/\lambda} \, dy_1 \, dy_2 , $$
burada $\lambda$ dalga boyudur. Göz, $|A|^2$ şiddetini görür.

$x = \frac{2\pi a}{\lambda} \sin \alpha$ koyarız ve $y = a r (\cos \theta, \sin \theta)$ kutupsal koordinatlarını kullanırız:
$$ A = a^2 \int_0^1 r \int_0^{2\pi} e^{-i x r \cos \theta} \, d\theta \, dr . $$
Üstel fonksiyonun serisinde $\cos \theta$'nın üssü tek sayı olan kuvvetlerinin integrali 0'dır. Üssü çift sayı olan kuvvetler için N1, $\int_0^{2\pi} \cos^{2m} \theta \, d\theta = 2\pi \, \frac{(2m)!}{4^m (m!)^2}$ verir (@eq:tech-wallis-integrals). Seri $\theta$'ya göre düzgün yakınsar, dolayısıyla
$$ \int_0^{2\pi} e^{-is \cos \theta} \, d\theta = 2\pi \sum_{m=0}^{\infty} \frac{(-1)^m}{(m!)^2} \Big( \frac s2 \Big)^{2m} = 2\pi \, J_0(s) . $$
$(s J_1(s))' = s J_0(s)$ eşitliğinden (@eq:frob-bessel-derivative) $\int_0^1 r J_0(xr) \, dr = J_1(x)/x$ elde ederiz. Sonuç şudur:
$$ A = 2\pi a^2 \, \frac{J_1(x)}{x} , \qquad \frac{|A|^2}{|A(0)|^2} = \Big( \frac{2 J_1(x)}{x} \Big)^2 , $$ {#eq:bsfn-star}
çünkü $x \to 0$ iken $J_1(x)/x \to \frac12$'dir. Yıldız, çevresinde soluk halkalar olan parlak bir disktir ve @fig:bsfn-star şiddeti gösteriyor. Halkaların arasında ışık, $J_1$'in sıfırlarında 0'dır.

::: figure fig:bsfn-star {fig=n23-bsfn-star width=0.9}
Bir yıldızın görüntüsündeki $(2J_1(x)/x)^2$ şiddeti, logaritmik ölçekte, $0 \le x \le 20$ için. Şiddet, $J_1$'in $3.8317$, $7.0156$, $10.1735$, $\dots$ sıfırlarında 0'dır ve bunlar karanlık halkalardır (kesikli). İlk iki parlak halkanın yükseklikleri $0.0175$ ve $0.0042$'dir.
:::

::: example ex:bsfn-star (İlk karanlık halka)
İlk karanlık halka $x = j_{1,1} = 3.8317059702 = 1.2196698913 \, \pi$'dedir. $D = 2a$ açıklığın çapı ise $x = \frac{\pi D}{\lambda} \sin \alpha$'dır ve halkanın açısı şöyledir:
$$ \sin \alpha = 1.2196698913 \, \frac{\lambda}{D} . $$
$D = 10$ cm olan bir ayna ve $\lambda = 550$ nm olan ışık için açı $6.708 \cdot 10^{-6}$'dır, bu da $1.38$ yay saniyesidir. Birbirine bundan çok daha yakın olan iki yıldız tek bir yıldız gibi görünür.

Işığın ne kadarı ilk karanlık halkanın içindedir? $J_0' = -J_1$ ve $J_1' = J_0 - J_1/x$ (@eq:frob-bessel-derivative) ile
$$ \frac{d}{dx} \big( J_0(x)^2 + J_1(x)^2 \big) = -\frac2x \, J_1(x)^2 . $$ {#eq:bsfn-energy-derivative}
Parametresi $x$ olan çemberin içindeki ışık $\int_0^x \big( \frac{2 J_1(t)}{t} \big)^2 t \, dt = 4 \int_0^x \frac{J_1(t)^2}{t} \, dt = 2 \big( 1 - J_0(x)^2 - J_1(x)^2 \big)$ ile orantılıdır. @sec:bsfn-hankel kısmı gereğince $x \to \infty$ iken iki fonksiyon da 0'a yakınsar. Demek ki ışığın içerideki kısmı şudur:
$$ 1 - J_0(x)^2 - J_1(x)^2 , $$ {#eq:bsfn-energy}
ve $x = j_{1,1}$'de bu, $1 - J_0(j_{1,1})^2 = 0.837785$'tir. Işığın $\%83.7785$'i diskin içindedir.
:::

## Seri büyük x için yardımcı olmaz

$J_0$'ın serisi bütün $x$'ler için yakınsar. Terimlerinin modülleri $(x/2)^{2m}/(m!)^2$'dir ve $x = 50$ için en büyük terim ($m = 25$ için, $m = 24$ için de) $3.3 \cdot 10^{19}$'dur. Toplam $J_0(50) = 0.0558123277$'dir. 16 basamaklı bir bilgisayar $10^{19}$ büyüklüğündeki sayıları $10^3$ büyüklüğünde hatalarla toplar. Bizim denememizde $655.29$ döndürdü ve hiçbir basamak doğru değildir.

| $x$ | en büyük terim | $J_0(x)$ | 16 basamakla toplam |
| --- | --- | --- | --- |
| 10 | $6.8 \cdot 10^2$ | $-0.2459357644513$ | $-0.2459357644514$ |
| 20 | $7.6 \cdot 10^6$ | $0.16702466434$ | $0.16702466426$ |
| 30 | $1.1 \cdot 10^{11}$ | $-0.086368$ | $-0.086380$ |
| 50 | $3.3 \cdot 10^{19}$ | $0.055812$ | $655.29$ |

Seri, 0 noktası için yapılmıştır. Büyük $x$ için $\infty$ noktası için yapılmış bir formül gerekir ve bu formül dalgaları göstermelidir: $J_0$ salınır ve yavaşça azalır. N4 böyle bir formülü ispatsız ifade etti (@eq:frob-bessel-asymptotic).

Bu bölüm ispatları verir. Önce [[bessel-equation|Bessel denkleminin]] ikinci bir çözümüne ve karmaşık $\nu$ ve $z$ için $J_\nu$ fonksiyonlarına gereksinimimiz var. Sonra $J_\nu$ için integraller, $e^{iz}/\sqrt z$ ve $e^{-iz}/\sqrt z$ gibi davranan bir çözüm çiftine götürür. Bunlardan büyük $z$ için davranışı, sıfırları ve bir disk üzerindeki bir fonksiyonun davulun modlarına açılımını elde ederiz. En sonunda bütün bunların nasıl hesaplanacağını söyleriz.

::: check chk:bsfn-opening
1. Bir yıldızın görüntüsündeki şiddetin ilk parlak halka üzerinde bir maksimumu vardır. $x > 0$ için maksimumların $J_2$'nin sıfırlarında olduğunu gösterin.
2. Aynası $2.4$ m olan bir teleskop $\lambda = 500$ nm olan ışığa bakıyor. İlk karanlık halkanın açısı kaç yay saniyesidir? Bir radyan $206\,265$ saniyedir.
3. $J_0(j_{1,2}) = 0.300116$ değerinden, ışığın ikinci karanlık halkanın içindeki kısmını bulmak için @eq:bsfn-energy ifadesini kullanın.
:::
