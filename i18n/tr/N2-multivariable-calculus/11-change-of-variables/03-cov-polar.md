---
title: Kutupsal koordinatlar
source: content/N2-multivariable-calculus/11-change-of-variables/03-cov-polar.md
source_hash: "8933e8c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diskler, halkalar, daire dilimleri ve kenarları yuvarlak olan diğer bölgeler, kutupsal koordinatlarda dikdörtgendir. Değişken değiştirme teoremi, bu bölgeler üzerindeki integralleri $r$ ve $\theta$ cinsinden ardışık integrallere çevirir ve fazladan bir $r$ çarpanı getirir.

## Kutupsal koordinatlarda integraller

::: theorem thm:polar-integral (Kutupsal koordinatlarda integraller) {lean="none: Mathlib has the integral in polar coordinates over the whole plane, but not over a region bounded by two polar graphs"}
$\alpha < \beta \le \alpha + 2\pi$ olsun, $g, h \colon [\alpha, \beta] \to \mathbb{R}$ fonksiyonları $0 \le g \le h$ koşuluyla sürekli olsun ve $E$ şu küme olsun:
$$ E = \{ (r\cos\theta, \, r\sin\theta) : \alpha \le \theta \le \beta, \ g(\theta) \le r \le h(\theta) \} . $$
O zaman $E$ üzerinde sürekli olan her $f$ fonksiyonu için şu eşitlik geçerlidir:
$$ \iint_E f \, dA = \int_\alpha^\beta \Big( \int_{g(\theta)}^{h(\theta)} f(r\cos\theta, \, r\sin\theta) \, r \, dr \Big) d\theta . $$ {#eq:cov-polar}
:::

::: proof
$D = \{ (r, \theta) : \alpha \le \theta \le \beta, \ g(\theta) \le r \le h(\theta) \}$ olsun. Bu, Bölüm 10'daki ikinci türden bir bölgedir ve $\theta$, $y$'nin yerini alır. $D$ kompakt ve Jordan ölçülebilirdir. Aynı formülle bütün $\mathbb{R}^2$ üzerinde tanımlanan kutupsal dönüşüm $\mathbf{P}$, $D$'yi $E$ üzerine gönderir. $D$'nin iç noktalarında $\alpha < \theta < \beta$ ve $r > g(\theta) \ge 0$ olur. Bu noktalarda Jacobi determinantı $r$, 0'dan farklıdır ve $\mathbf{P}$ orada birebirdir. $r, r' > 0$ için $\mathbf{P}(r, \theta) = \mathbf{P}(r', \theta')$ olsun. O zaman orijine uzaklık olarak $r = r'$ bulunur. Ayrıca $\theta - \theta'$, mutlak değerce $2\pi$'den küçük olan bir $2\pi$ katıdır, dolayısıyla $\theta = \theta'$ olur. @cor:cov-boundary ve $D$ üzerinde Fubini teoremi (@thm:fubini-region) şunu verir:
$$ \iint_E f \, dA = \iint_D f(r\cos\theta, \, r\sin\theta) \, r \, dr \, d\theta = \int_\alpha^\beta \int_{g(\theta)}^{h(\theta)} f(r\cos\theta, \, r\sin\theta) \, r \, dr \, d\theta . $$
:::

Kısaca: $dA = r \, dr \, d\theta$. Bu bölümün başındaki @fig:cov-polar-area-element, çarpanın nereden geldiğini gösteriyor. $r = \text{sabit}$ ve $\theta = \text{sabit}$ çizgileri düzlemi küçük kutupsal dikdörtgenlere böler. Bunlardan birinin yarıçap yönündeki kenarı $\Delta r$, çember boyunca kenarı $r \, \Delta\theta$ olur, dolayısıyla alanı yaklaşık $r \, \Delta r \, \Delta\theta$'dır. Tam alan $\frac12 \big( (r + \Delta r)^2 - r^2 \big) \Delta\theta = (r + \frac12 \Delta r) \, \Delta r \, \Delta\theta$ olur.

::: example ex:cov-disc (Diskler ve halkalar)
Orijin merkezli, yarıçapı $R$ olan $D_R$ diski için $g = 0$, $h = R$ ve $[\alpha, \beta] = [0, 2\pi]$ alın. Alanı şudur:
$$ \iint_{D_R} dA = \int_0^{2\pi} \int_0^R r \, dr \, d\theta = 2\pi \cdot \frac{R^2}{2} = \pi R^2 . $$
$e^{-x^2 - y^2} = e^{-r^2}$ fonksiyonu yalnızca $r$'ye bağlıdır ve $r e^{-r^2}$ fonksiyonunun ters türevi $-\frac12 e^{-r^2}$'dir, dolayısıyla şunu buluruz:
$$ \iint_{D_R} e^{-x^2 - y^2} \, dA = 2\pi \int_0^R r e^{-r^2} \, dr = \pi \big( 1 - e^{-R^2} \big) . $$ {#eq:cov-gauss-disc}
Kartezyen koordinatlarda iç integral $\int e^{-y^2} \, dy$ için temel fonksiyonlarla yazılmış bir formül yoktur. Kutupsal koordinatlarda $r$ çarpanı integrali kolaylaştırır.
:::

::: example ex:cov-cardioid (Bir kardioit)
$r \le 1 + \cos\theta$, $-\pi \le \theta \le \pi$ ile verilen kardioidin alanı şudur:
$$ \int_{-\pi}^{\pi} \int_0^{1 + \cos\theta} r \, dr \, d\theta = \frac12 \int_{-\pi}^{\pi} (1 + 2\cos\theta + \cos^2\theta) \, d\theta = \frac12 (2\pi + 0 + \pi) = \frac{3\pi}{2} . $$
:::

::: example ex:cov-paraboloid (Bir paraboloidin altında)
$z = 0$ düzlemi ile $z = 4 - x^2 - y^2$ paraboloidi arasındaki cisim $D_2$ diskinin üzerinde yer alır. Hacmi şudur:
$$ \iint_{D_2} (4 - x^2 - y^2) \, dA = \int_0^{2\pi} \int_0^2 (4 - r^2) \, r \, dr \, d\theta = 2\pi \Big( 8 - 4 \Big) = 8\pi . $$
:::

::: pitfall pit:cov-forgot-r
En sık yapılan hata $r$ çarpanını unutmaktır. Bu çarpan olmazsa $D_R$ diskinin “alanı” $\int_0^{2\pi} \int_0^R dr \, d\theta = 2\pi R$ çıkardı ve bu bir uzunluktur. Birimler hızlı bir test sağlar: bir alan $R^2$ gibi ölçeklenmelidir.
:::

## Gauss integrali yeniden

N1, $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ eşitliğini integral işareti altında türev alarak ispatladı (@thm:gaussian-integral). @ex:mult-gaussian ise bunun, $e^{-x^2 - y^2}$ fonksiyonunun bütün düzlem üzerindeki integrali için $\pi$ verdiğini gösterdi. Kutupsal koordinatlar bu akıl yürütmeyi tersine çevirir ve hiçbir hileye ihtiyaç duymayan bir ispat verir.

::: proposition prop:gaussian-integral-polar (Kutupsal koordinatlarla Gauss integrali)
$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi} . $$
:::

::: proof
$I(a) = \int_{-a}^a e^{-x^2} \, dx$ olsun. @ex:mult-product gereğince $e^{-x^2 - y^2} = e^{-x^2} e^{-y^2}$ fonksiyonunun $Q_a = [-a, a]^2$ karesi üzerindeki integrali $I(a)^2$'dir. $D_a$ diski $Q_a$ içinde, $Q_a$ ise $D_{a\sqrt2}$ içinde yer alır. İntegrand pozitiftir, dolayısıyla @eq:cov-gauss-disc şunu verir:
$$ \pi \big( 1 - e^{-a^2} \big) \le I(a)^2 \le \pi \big( 1 - e^{-2a^2} \big) . $$
$a \to \infty$ iken iki sınır da $\pi$'ye yakınsar. Yani $I(a)^2 \to \pi$ olur ve $I(a) > 0$ olduğundan $I(a) \to \sqrt\pi$ bulunur. $e^{-x^2}$ fonksiyonunun $[0, \infty)$ üzerindeki integrali, integrand pozitif olduğu ve $[0, a]$ üzerindeki integraller $\sqrt\pi / 2$ ile sınırlı kaldığı için has olmayan integral olarak vardır. Dolayısıyla has olmayan integral, $I(a)$'nın limiti olan $\sqrt\pi$'ye eşittir.
:::

::: lean prop:gaussian-integral-polar
:::

@fig:cov-gaussian-polar, $z = e^{-x^2 - y^2}$ çan yüzeyini gösteriyor. Bu bir dönel yüzeydir, bu yüzden altındaki cismi $z$ ekseni etrafında ince halkalara kesmek doğaldır. $r$ yarıçapındaki halkanın alanı yaklaşık $2\pi r \, \Delta r$, yüksekliği $e^{-r^2}$'dir ve $r$ çarpanı, $r e^{-r^2}$ ifadesini integrallemeyi kolaylaştıran şeydir.

::: figure fig:cov-gaussian-polar {fig=n2-gaussian-polar width=0.6}
$[-2, 2]^2$ karesi üzerinde $z = e^{-x^2 - y^2}$ çan yüzeyi ve üzerinde $r = 0.5, 1, 1.5$ çemberleri. Bütün yüzeyin altındaki hacim $\pi$'dir. Yarıçapı $R$ olan diskin üzerindeki hacim $\pi(1 - e^{-R^2})$'dir, dolayısıyla yarıçapı 2 olan disk bunun $\%98$'ini zaten içerir.
:::

## İntegrallenebilir tekil noktalar

Bölüm 10, $(x^2 + y^2)^{-p/2} = r^{-p}$ fonksiyonunun orijin yakınındaki integralinin ne zaman sonlu olduğunu belirleme sözü vermişti. Fonksiyon her $\varepsilon \le r \le 1$ halkasında süreklidir ve @eq:cov-polar gereğince şu eşitlik geçerlidir:
$$ \iint_{\varepsilon \le r \le 1} \frac{dA}{r^p} = 2\pi \int_\varepsilon^1 r^{1 - p} \, dr = \begin{cases} \dfrac{2\pi}{2 - p} \big( 1 - \varepsilon^{2 - p} \big), & p \ne 2, \\[2mm] 2\pi \ln(1/\varepsilon), & p = 2 . \end{cases} $$
$\varepsilon \to 0$ iken limit, $p < 2$ olduğunda $2\pi/(2 - p)$'dir, $p \ge 2$ olduğunda ise sonsuzdur. Yani $r^{-1}$ düzlemin orijini yakınında integrallenebilirdir ama $r^{-2}$ değildir. Tek değişkende sınır $p = 1$'dir: alan elemanının $r$ çarpanı sınırı bir yukarı kaydırır. Üç değişkende çarpan $\rho^2$'dir ve @sec:cov-spherical sınırın $p = 3$ olduğunu gösterir.

::: check chk:cov-polar
1. $\iint_{D_2} (x^2 + y^2) \, dA$ integralini hesaplayın.
2. $r = \cos 2\theta$, $-\pi/4 \le \theta \le \pi/4$ gül eğrisinin bir yaprağının alanını bulun.
3. Birim diskin üst yarısı üzerinde $\iint y \, dA$ integralini kutupsal koordinatlarda hesaplayın ve @ex:mult-half-disc ile karşılaştırın.
:::
