---
title: "Kuvvetler, çarpmaya göre ters ve karekök"
source: content/S24-precalculus/01-twelve-functions/01-twf-powers.md
source_hash: "2f253110"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap on iki fonksiyona **temel fonksiyon** der: $x$, $x^2$, $x^3$, $\frac{1}{x}$, $\sqrt{x}$, $e^x$, $\ln x$, $\sin x$, $\cos x$, $|x|$, $\lfloor x \rfloor$ ve @sec:twf-exp-log kısmındaki lojistik fonksiyon. Temel fonksiyon bu on ikisinden biridir. Bölüm 2, bunlardan toplamlar, çarpımlar, bölümler ve bileşkelerle yeni fonksiyonlar kurar. Bu kısım ilk beşini ele alır: üç kuvvet, çarpmaya göre ters ve karekök.

## Üç kuvvet

$x$ fonksiyonu özdeşlik fonksiyonudur: her sayıyı değiştirmeden geri verir. Grafiği, orijinden geçen ve eğimi 1 olan doğrudur. $x^2$ fonksiyonunun grafiği S15'teki paraboldür ve tepe noktası orijindedir. $x^3$ fonksiyonunun grafiği sol alttan sağ üste doğru yükselir, orijinden geçerken yassılaşır, sonra yeniden yükselir. @fig:twf-powers üçünü aynı eksenlerde çiziyor.

Üçü de her gerçek sayı için tanımlıdır. $x$ ve $x^3$ fonksiyonlarının görüntü kümesi bütün gerçek sayılardır. $x^2$ fonksiyonunun görüntü kümesi $y \ge 0$ sayılarının kümesidir, çünkü bir kare hiçbir zaman negatif olmaz ve her $y \ge 0$, $\sqrt{y}$ sayısının karesidir. Üçünün de tek bir sıfırı vardır: $x = 0$.

S17'den hatırlayın: tanım kümesindeki her $x$ için $f(-x) = f(x)$ ise $f$ çifttir, $f(-x) = -f(x)$ ise tektir. Çift fonksiyonun grafiği $y$ eksenine göre simetriktir. Tek fonksiyonun grafiği, orijin etrafındaki yarım dönüşle kendine gider.

::: example ex:twf-parity (Çift ve tek kuvvetler)
$(-x)^2 = x^2$ olduğundan $x^2$ çift fonksiyondur. $(-x)^3 = -x^3$ ve $-x = -(x)$ olduğundan $x^3$ ve $x$ tek fonksiyonlardır. @fig:twf-powers içinde parabolün $(1, 1)$ ve $(-1, 1)$ noktaları $y$ eksenine göre birbirinin yansımasıdır. Kübik fonksiyonun $(1, 1)$ ve $(-1, -1)$ noktaları ise yarım dönüşle birbirine gider.
:::

::: figure fig:twf-powers {fig=s24-twf-powers width=0.95}
$x$, $x^2$ ve $x^3$ fonksiyonlarının grafikleri. Üçü de $(0, 0)$ ve $(1, 1)$ noktalarından geçer. Sağda daha yakından bir görünüm: 0 ile 1 arasında kübik en altta, doğru en üstte yer alır. 1'den sonra sıra tersine döner.
:::

## Hangi kuvvet daha büyük?

$x^3$, $x^2$'den büyük müdür? Bu $x$'e bağlıdır. $x = 2$ için $8 > 4$ buluruz, ama $x = \frac{1}{2}$ için $\frac{1}{8} < \frac{1}{4}$ buluruz. @fig:twf-powers içindeki sağ kısım kuralı gösteriyor.

::: proposition prop:twf-order (Kuvvetlerin sıralanışı)
$0 < x < 1$ ise $x^3 < x^2 < x$ olur. $x > 1$ ise $x < x^2 < x^3$ olur.
:::

::: proof
$0 < x < 1$ olsun. $x < 1$ eşitsizliğini pozitif $x$ sayısıyla çarpın. Bu $x^2 < x$ verir. $x < 1$ eşitsizliğini pozitif $x^2$ sayısıyla çarpın. Bu $x^3 < x^2$ verir. Demek ki $x^3 < x^2 < x$ olur.

$x > 1$ olsun. $x > 1$ eşitsizliğini $x > 0$ ile ve $x^2 > 0$ ile çarpın. Bu $x^2 > x$ ve $x^3 > x^2$ verir, yani $x < x^2 < x^3$ olur.
:::

Aynı ispat, daha yüksek kuvvetlerin, yani $x^4$, $x^5$ ve devamının da bu örüntüyü sürdürdüğünü gösterir. 0 ile 1 arasında her kuvvet bir öncekinden küçüktür, 1'den sonra her kuvvet bir öncekinden büyüktür. 0 yakınında yüksek bir kuvvetin grafiği neredeyse yataydır, 1'den sonra neredeyse düşeydir.

## Çarpmaya göre ters

$\frac{1}{x}$ fonksiyonu her $x \neq 0$ için tanımlıdır. @fig:twf-reciprocal içindeki grafiğinin iki kolu vardır: biri birinci bölgede, biri üçüncü bölgede. Küçük pozitif $x$ için $\frac{1}{x}$ değeri büyüktür, büyük $x$ için küçüktür. Bu yüzden grafik $x = 0$ yakınında $y$ eksenine, uzakta ise $x$ eksenine yaklaşır. İki eksen, S17'deki gibi grafiğin asimptotlarıdır.

Fonksiyon hiçbir zaman 0 değerini almaz, çünkü $\frac{1}{x} = 0$ denkleminin çözümü yoktur. Her $y \neq 0$, $x = \frac{1}{y}$ noktasındaki değerdir. Böylece görüntü kümesi bütün $y \neq 0$ sayılarıdır ve $\frac{1}{x}$ fonksiyonunun sıfırı yoktur.

::: figure fig:twf-reciprocal {fig=s24-twf-reciprocal width=0.6}
$y = \frac{1}{x}$ fonksiyonunun grafiği. Eksenler onun asimptotlarıdır. $(2, \frac{1}{2})$ ve $(-2, -\frac{1}{2})$ noktaları fonksiyonun tek fonksiyon olduğunu gösterir. $(2, \frac{1}{2})$ ve $(\frac{1}{2}, 2)$ noktaları kesikli $y = x$ doğrusuna göre birbirinin yansımasıdır.
:::

$\frac{1}{-x} = -\frac{1}{x}$ olduğundan $\frac{1}{x}$ tek fonksiyondur. Grafiğinin ikinci bir simetrisi daha vardır. $y = \frac{1}{x}$ denklemi $xy = 1$ der, $x = \frac{1}{y}$ denklemi de öyle. Bu yüzden bir $(a, b)$ noktası grafikte ancak ve ancak $(b, a)$ da grafikteyse bulunur. $(a, b) \mapsto (b, a)$ dönüşümü $y = x$ doğrusuna göre yansımadır, yani grafik bu doğruya göre kendi yansımasıdır. S17'nin diliyle, $\frac{1}{x}$ kendisinin ters fonksiyonudur.

::: pitfall pit:twf-decreasing-pieces (Yalnızca her kolda azalan)
$\frac{1}{x}$ fonksiyonu $x > 0$ aralığında azalır: $0 < a < b$ ise $\frac{1}{a} > \frac{1}{b}$ olur. $x < 0$ aralığında da azalır. Ama bütün tanım kümesinde azalan değildir. Örneğin $-1 < 1$ ve $\frac{1}{-1} = -1 < 1 = \frac{1}{1}$. $x = 0$ noktasındaki sıçrama grafiği çok aşağıdan çok yukarıya taşır. Bir fonksiyonun arttığını ya da azaldığını söylerken her zaman aralığı belirtin.
:::

## Karekök

$\sqrt{x}$ karekökü $x \ge 0$ için tanımlıdır. $y^2 = x$ olan $y \ge 0$ sayısıdır. Yani $x \ge 0$ sayılarında kare almanın ters işlemidir: tanım kümesi $x \ge 0$ ile kısıtlanmış $x^2$ fonksiyonunun ters fonksiyonudur. S17'ye göre bir ters fonksiyonun grafiği, fonksiyonun grafiğinin $y = x$ doğrusuna göre yansımasıdır. @fig:twf-root-mirror iki grafiği gösteriyor.

::: figure fig:twf-root-mirror {fig=s24-twf-root-mirror width=0.5}
$y = x^2$ grafiğinin sağ yarısı ile $y = \sqrt{x}$ grafiği, $y = x$ doğrusuna göre birbirinin yansımasıdır. $(1.5, 2.25)$ noktasından $(2.25, 1.5)$ noktasına çizilen doğru parçasını ayna ortasından dik açıyla keser.
:::

Karekök ne çifttir ne de tek. Bu iki özellik de $x$ ve $-x$ noktalarındaki değerleri karşılaştırır ve $x > 0$ için $-x$ sayısı tanım kümesinde değildir. Çift ya da tek fonksiyonun tanım kümesi 0'a göre simetrik olmalıdır.

::: example ex:twf-root-larger (1'in altında kök sayıdan büyüktür)
$\sqrt{x}$ ile $x$'i karşılaştırın. $x = 0.25$ için $\sqrt{0.25} = 0.5 > 0.25$ buluruz. $x = 4$ için $\sqrt{4} = 2 < 4$ buluruz. Genel olarak $y = \sqrt{x}$ olsun. $0 < x < 1$ ise $0 < y < 1$ olur ve @prop:twf-order gereğince $y^2 < y$, yani $x < \sqrt{x}$ olur. $x > 1$ ise $y > 1$ ve $y^2 > y$, yani $x > \sqrt{x}$ olur. @fig:twf-root-mirror içinde kök eğrisi 0 ile 1 arasında $y = x$ doğrusunun üstünde, 1'den sonra altında kalır.
:::

Kök sınırsız büyür ama yavaş büyür. 10 değerine ulaşmak için $x = 100$, 1000 değerine ulaşmak için $x = 1\,000\,000$ gerekir.

::: check chk:twf-powers
1. $x = 0.3$ ve $x = 3$ için $x^4$, $x$ ve $x^3$ sayılarını sıralayın.
2. $x^3 = x$ olan bütün $x$ sayılarını bulun. Cevabınızı @fig:twf-powers içindeki resimle kontrol edin.
3. $\frac{1}{x^2}$ çift mi, tek mi, yoksa ikisi de değil mi? Tanım kümesini ve görüntü kümesini yazın.
4. Hangi $x$ için $\sqrt{x} > x$ olur?
:::
