---
title: İki değişkenli normal dağılım
source: content/P1-probability/07-joint-distributions/07-jd-bivariate-normal.md
source_hash: "b6a77628"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1886'da Francis Galton, 928 yetişkin çocuğun ve ebeveynlerinin boylarının tablosunu yayımladı [@galton1886]. Tablonun eşit sayılı hücrelerinden çizgiler geçirdi ve bunlar aynı merkezli elipslerdi. Uzun boylu ebeveynlerin çocukları ortalama olarak uzundu, ama kendileri kadar uzun değildi. Bu tür tabloların arkasındaki ortak dağılım, iki değişkenli normal dağılımdır. Marjinalleri normaldir ve bağımlılığını tek bir korelasyon belirler.

## Yoğunluk

Önce kısa bir hesap. $-1 < \rho < 1$ için $y$'ye göre tam kareye tamamlama şunu verir:
$$ x^2 - 2\rho xy + y^2 = (1 - \rho^2) x^2 + (y - \rho x)^2 . $$ {#eq:jd-complete-square}

::: definition def:bivariate-normal (İki değişkenli normal dağılım)
$-1 < \rho < 1$ olsun. Bir $(X, Y)$ rastgele vektörünün ortak yoğunluğu aşağıdaki fonksiyonsa $(X, Y)$'nin korelasyonu $\rho$ olan standart **iki değişkenli normal dağılım**ı (bivariate normal distribution) vardır denir:
$$ f_\rho(x, y) = \frac{1}{2\pi\sqrt{1 - \rho^2}} \exp\Big( -\frac{x^2 - 2\rho xy + y^2}{2(1 - \rho^2)} \Big) . $$
Daha genel olarak, $\mu_1, \mu_2 \in \mathbb{R}$ ve $\sigma_1, \sigma_2 > 0$ için $(\mu_1 + \sigma_1 X, \ \mu_2 + \sigma_2 Y)$ vektörü; ortalamaları $\mu_1, \mu_2$, standart sapmaları $\sigma_1, \sigma_2$ ve korelasyonu $\rho$ olan iki değişkenli normal dağılıma sahiptir.
:::

$\rho = 0$ için yoğunluk, $\varphi(t) = e^{-t^2/2} / \sqrt{2\pi}$ standart normal yoğunluğuyla $\varphi(x) \varphi(y)$'dir: bu, @fig:jd-joint-density-surface içindeki ok atışıdır. Sonraki önerme “korelasyon” sözcüğünü haklı çıkarır.

::: proposition prop:jd-bivariate-normal (İki değişkenli normal dağılımın özellikleri)
$-1 < \rho < 1$ ve $s = \sqrt{1 - \rho^2}$ olsun.

1. $f_\rho(x, y) = \varphi(x) \cdot \frac1s \varphi\big(\frac{y - \rho x}{s}\big)$ ve $f_\rho$ bir ortak yoğunluktur.
2. $(X, Y)$ rastgele vektörü $f_\rho$ yoğunluğuna sahipse, $X$ ve $Y$ standart normaldir ve $\operatorname{Cov}(X, Y) = \rho(X, Y) = \rho$ olur.
3. $Z_1$ ve $Z_2$ bağımsız ve standart normal ise, $(Z_1, \ \rho Z_1 + s Z_2)$ vektörü $f_\rho$ yoğunluğuna sahiptir.
:::

::: proof
1. @eq:jd-complete-square ifadesini $2s^2 = 2(1 - \rho^2)$ ile bölün: $f_\rho$'nun üssü $-\frac{x^2}{2} - \frac{(y - \rho x)^2}{2s^2}$ olur. $\frac{1}{2\pi s}$ sabiti $\frac{1}{\sqrt{2\pi}} \cdot \frac{1}{s\sqrt{2\pi}}$'dir. Bu, çarpımı verir. Sabit bir $x$ için $w = (y - \rho x)/s$ dönüşümü $\int \frac1s \varphi(\frac{y - \rho x}{s}) \, dy = \int \varphi(w) \, dw = 1$ sonucunu verir.

3. $Y' = \rho Z_1 + s Z_2$ olsun. Sabit bir $z$ için $w = (v - \rho z)/s$ ile $\mathbb{P}(\rho z + s Z_2 \le y) = \int_{-\infty}^{(y - \rho z)/s} \varphi(w) \, dw = \int_{-\infty}^{y} \frac1s \varphi(\frac{v - \rho z}{s}) \, dv$ olur. $Z_2$'den bağımsız olan ve $\varphi$ yoğunluğuna sahip $Z_1$'in $z \le x$ değerleri üzerinden integral alın; madde 1 gereğince şu bulunur:
$$ \mathbb{P}(Z_1 \le x, \ Y' \le y) = \int_{-\infty}^{x} \varphi(z) \int_{-\infty}^{y} \frac1s \varphi\Big(\frac{v - \rho z}{s}\Big) dv \, dz = \int_{-\infty}^{x} \int_{-\infty}^{y} f_\rho(z, v) \, dv \, dz , $$
Demek ki $f_\rho$, $(Z_1, Y')$ için bir ortak yoğunluktur ve özellikle madde 1 tamamlanmıştır.

2. Madde 1 ve @prop:jd-marginal-density gereğince $f_X(x) = \varphi(x) \int \frac1s \varphi(\frac{y - \rho x}{s}) \, dy = \varphi(x)$ bulunur. Yoğunluk $x$ ve $y$ bakımından simetriktir, bu yüzden $f_Y = \varphi$ de olur. Madde 3 ve @thm:jd-joint-cdf-determines gereğince $(X, Y)$, $(Z_1, \rho Z_1 + s Z_2)$ ile aynı dağılıma sahiptir ve kovaryanslar yalnızca ortak dağılıma bağlıdır. Böylece @prop:jd-covariance-rules gereğince $\operatorname{Cov}(X, Y) = \rho \operatorname{Var}(Z_1) + s \operatorname{Cov}(Z_1, Z_2) = \rho$ olur. İki varyans da 1'dir, bu yüzden korelasyon da $\rho$'dur.
:::

::: lean prop:jd-bivariate-normal
:::

Madde 3, bir bilgisayarın iki değişkenli normal çiftleri nasıl ürettiğini gösterir: iki bağımsız normal sayı, sonra tek bir doğrusal adım. Madde 2'den ve kovaryans kurallarından, @def:bivariate-normal içindeki genel dağılımın marjinalleri $\mathcal{N}(\mu_1, \sigma_1^2)$ ve $\mathcal{N}(\mu_2, \sigma_2^2)$'dir ve korelasyonu $\rho$'dur.

## Korelasyonsuz, bağımsız demektir

Çoğu çift için $\rho = 0$ bağımsızlığı gerektirmez (@fig:jd-zero-correlation-dependent). İki değişkenli normal dağılımda gerektirir.

::: theorem thm:jd-bivariate-normal-independence (İki değişkenli normal dağılımda bağımsızlık)
$(X, Y)$, $\rho$ korelasyonlu iki değişkenli normal dağılıma sahip olsun. O zaman $X$ ve $Y$ ancak ve ancak $\rho = 0$ olduğunda bağımsızdır.
:::

::: proof
$X$ ve $Y$ bağımsızsa, @prop:jd-covariance-rules gereğince korelasyonsuzdur, yani $\rho = 0$. Tersine, $\rho = 0$ için standart yoğunluk $\varphi(x) \varphi(y)$ çarpımıdır, bu yüzden standart çift @thm:independence-product-density gereğince bağımsızdır. Genel çift $(\mu_1 + \sigma_1 X, \mu_2 + \sigma_2 Y)$ de o zaman @prop:jd-functions-independent gereğince bağımsızdır.
:::

Önermenin 3. maddesi ayrıca, standart iki değişkenli normal bir çiftin her $aX + bY$ doğrusal bileşiminin normal olduğunu gösterir. Gerçekten de $aX + bY$, $(a + b\rho) Z_1 + b s Z_2$ ile aynı dağılıma sahiptir. Bu, iki bağımsız normal değişkenin toplamıdır ve @ex:jd-normal-sum gereğince normaldir. Varyansı $(a + b\rho)^2 + b^2 s^2 = a^2 + 2ab\rho + b^2$'dir, tıpkı @thm:variance-of-sum sonucunun öngördüğü gibi.

::: example ex:jd-heights (Çözümlü bir örnek: ebeveynlerin ve çocukların boyları)
Bir babanın boyunu $X$ ve yetişkin oğlunun boyunu $Y$ santimetre olarak, ortalamaları $\mu_1 = \mu_2 = 175$, standart sapmaları $\sigma_1 = \sigma_2 = 7$ ve korelasyonu $\rho = 0.5$ olan iki değişkenli normal bir çift olarak modelleyin. Sayılar örnek içindir. Oğlun babadan uzun olma olasılığı nedir? $Y - X$ farkı çiftin doğrusal bir bileşimidir, bu yüzden normaldir. Ortalaması 0'dır ve varyansı şudur:
$$ \operatorname{Var}(Y - X) = 49 + 49 - 2 \cdot 0.5 \cdot 49 = 49 . $$
Böylece $Y - X \sim \mathcal{N}(0, 49)$ ve $\mathbb{P}(Y > X) = \frac12$'dir. Oğlun 7 cm'den fazla uzun olma olasılığı $\mathbb{P}(Y - X > 7) = 1 - \Phi(1) \approx 0.16$'dır. $\rho = 0.9$ için varyans $9.8$ olurdu ve bu olasılık $1 - \Phi(2.24) \approx 0.013$ olurdu.
:::

## Seviye eğrileri

$f_\rho$ yoğunluğu, $x^2 - 2\rho xy + y^2 = c$ eğrileri üzerinde sabittir. $\pi/4$ açısıyla döndürülmüş $u = (x + y)/\sqrt2$ ve $v = (y - x)/\sqrt2$ koordinatlarında kısa bir hesap şunu verir:
$$ x^2 - 2\rho xy + y^2 = (1 - \rho) u^2 + (1 + \rho) v^2 . $$
Demek ki seviye eğrileri, eksenleri $y = x$ ve $y = -x$ köşegenleri üzerinde olan elipslerdir. Yarı eksenleri $y = x$ boyunca $\sqrt{c / (1 - \rho)}$ ve $y = -x$ boyunca $\sqrt{c / (1 + \rho)}$'dir. $\rho > 0$ için elipsler $y = x$ boyunca, $\rho < 0$ için $y = -x$ boyunca uzundur ve $\rho = 0$ için çemberdir. Bunlar Galton'un elipsleridir. @fig:jd-bivariate-normal-contours içindeki resim üç durumu gösteriyor.

::: figure fig:jd-bivariate-normal-contours {fig=p1-bivariate-normal-contours width=1}
$\rho = -0.6$, $\rho = 0$ ve $\rho = 0.8$ için standart iki değişkenli normal yoğunluğun seviye eğrileri. Eğriler $0.25$, $0.5$, $0.75$ ve $0.95$ olasılıklarını çevreler. Kesikli çizgi, elipslerin dikey teğetlere sahip olduğu noktalardan geçen $y = \rho x$ doğrusudur.
:::

$x^2 - 2\rho xy + y^2 \le (1 - \rho^2) c$ elipsinin içindeki olasılık $1 - e^{-c/2}$'dir ve her $\rho$ için aynıdır. @exr:jd-ellipse-probability bunu kutupsal koordinatlarla ispatlar. Örneğin $0.5$ olasılığı için $c = 2 \log 2 \approx 1.39$ olur.

Kesikli çizgi, Galton'un regresyon doğrusudur. @prop:jd-bivariate-normal önermesinin 1. maddesindeki $\frac1s \varphi(\frac{y - \rho x}{s})$ çarpanında, verilen bir $x$ için $Y$'nin değerleri $\rho x$ etrafında toplanır. Bölüm 8, $\rho x$'in $X = x$ verildiğinde $Y$'nin en iyi tahmini olduğunu gösterir. $0 < \rho < 1$ için bu değer ortalamaya $x$'ten daha yakındır: bu, Galton'un ortalamaya dönüşüdür.

::: pitfall pit:jd-normal-marginals (Normal marjinaller yetmez)
İki normal değişken, iki değişkenli normal bir çift oluşturmak zorunda değildir. $X$ standart normal olsun, $S$ her biri $\frac12$ olasılıkla $\pm 1$ değerini alsın ve $X$'ten bağımsız olsun, $Y = SX$ olsun. O zaman $Y$ standart normaldir ve $\operatorname{Cov}(X, Y) = \mathbb{E}[S] \, \mathbb{E}[X^2] = 0$'dır. Ama $|Y| = |X|$ olduğundan $X$ ve $Y$ bağımlıdır ve $X + Y$, $\frac12$ olasılıkla 0'dır, bu yüzden normal değildir. @thm:jd-bivariate-normal-independence teoremi, iki marjinalin değil, ortak dağılımın iki değişkenli normal olmasını ister.
:::

::: check chk:jd-bivariate-normal
1. $(X, Y)$, $\rho = 0.6$ ile standart iki değişkenli normal olsun. $\Phi$ tablosuyla $\operatorname{Var}(X + Y)$ ve $\mathbb{P}(X + Y > 2)$ değerlerini bulun.
2. $a$'nın hangi değeri için $X$ ve $Y - aX$ korelasyonsuzdur? O zaman bağımsız mıdırlar?
3. $\rho = -0.3$ için seviye elipsleri hangi yöne bakar ve yarı eksenlerinin oranı nedir?
:::
