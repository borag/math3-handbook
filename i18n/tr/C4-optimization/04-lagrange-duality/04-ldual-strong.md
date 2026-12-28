---
title: Güçlü dualite
source: content/C4-optimization/04-lagrange-duality/04-ldual-strong.md
source_hash: "2858468a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$d^* = p^*$ olduğunda problemde **güçlü dualite** (strong duality) vardır: fiyatlardan gelen en iyi alt sınır optimal değere eşittir. Zayıf dualite her problem için geçerlidir, güçlü dualite ise değildir. Bu kısım güçlü dualiteyi bir Slater noktası olan dışbükey problemler için ispatlar ve geçersiz olduğu iki örnek verir.

## Resim

@thm:kkt-convex-slater ispatına yeniden bakın. İspat, $(u, t)$ ikililerinin uzayında şu küme ile çalışıyordu:
$$ \mathcal{G} = \{ (u, t) \in \mathbb{R}^m \times \mathbb{R} : g(x) \le u \text{ ve } f(x) \le t \text{ olacak biçimde bir } x \} . $$
Tek bir kısıt için $\lambda \ge 0$ fiyatı, eğimi $-\lambda$ olan $t + \lambda u = c$ doğrularını verir. $q(\lambda) = \inf_x ( f(x) + \lambda g(x) )$ değeri, $\mathcal{G}$ kümesinin doğrunun üstünde ya da üzerinde kaldığı en büyük $c$ sayısıdır; yani $q(\lambda)$, böyle doğruların en yükseğinin $u = 0$ eksenini kestiği yüksekliktir. Dual problem, eksenle en yüksekte kesişen doğruyu arar. $p^*$ primal değeri, $\mathcal{G}$ kümesinin eksen üzerindeki en alçak noktasıdır. Güçlü dualite, bir doğrunun ya da bir doğru dizisinin $(0, p^*)$ noktasına kadar çıktığını söyler.

$\mathcal{G}$ dışbükey olduğunda destek hiperdüzlemi teoremi, $(0, p^*)$ sınır noktasından geçen ve $\mathcal{G}$ kümesinin tamamını üstünde bırakan bir doğru verir. Tek tehlike, $-\lambda$ eğimi olmayan düşey bir doğrudur. Slater koşulu eksenin kesin olarak solunda $\mathcal{G}$ kümesinin bir noktasını verir, bu yüzden $(0, p^*)$ noktasından geçen ve $\mathcal{G}$ kümesini sağında bırakan düşey bir doğru olamaz. Bu, @thm:kkt-convex-slater ispatıydı ve sonucu güçlü dualitedir.

## Teorem

::: theorem thm:ldual-strong-duality (Dışbükey problemler için güçlü dualite) {lean="none: Mathlib has no strong duality theorem for convex programs"}
$f, g_1, \dots, g_m \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey olsun. Eşitlik kısıtları $p \times n$ boyutlu bir $A$ matrisi için $Ax = b$ olsun ve $A \bar x = b$ eşitliğini sağlayan bir $\bar x$ için her $i$ için $g_i(\bar x) < 0$ olsun. $p^*$ sonlu ise $d^* = p^*$ olur ve dual problemin bir optimal ikilisi vardır.
:::

::: proof
İspat, @thm:kkt-convex-slater ispatının dört adımından oluşur, şimdi denklemlerle birlikte.

1. *Daha az denklem.* $A$ matrisinin satırları bağımlıysa, geri kalanlar bağımsız olana kadar satırları birer birer atın. $A \bar x = b$ tutarlı olduğu için olurlu küme değişmez. Küçük problemin bir dual ikilisi, atılan satırlara $0$ fiyatı verilerek tam problemin dual ikilisi olur ve $q$ değeri aynı kalır. Bu yüzden $A$ matrisinin satırlarının bağımsız olduğunu varsayın.
2. *Ayırma.* Bir $x$ için $g(x) \le u$, $Ax - b = v$ ve $f(x) \le t$ olan $(u, v, t)$ üçlülerinin kümesi $\mathcal{G}$ dışbükeydir, çünkü $g_i$ ve $f$ dışbükeydir ve $Ax - b$ afindir. Bu küme, $s < p^*$ için $(0, 0, s)$ noktalarının dışbükey kümesiyle kesişmez. @prop:cvxs-disjoint-separation gereğince şu koşulu sağlayan bir $(\lambda, \nu, \mu) \ne 0$ vardır:
$$ \langle \lambda, u \rangle + \langle \nu, v \rangle + \mu t \ge \mu p^* \quad \text{şu noktaların her biri için: } (u, v, t) \in \mathcal{G} , $$
ve bu eşitsizlik, @thm:kkt-convex-slater ispatının 2. adımındaki gibi $s \to p^*$ alınarak elde edilir. $\mathcal{G}$ kümesi her noktasıyla birlikte $u$ ve $t$ değerleri daha büyük olan bütün noktaları da içerdiğinden ayrıca $\lambda \ge 0$ ve $\mu \ge 0$'dır.
3. *Düşey değil.* $\mu = 0$ olsun. $\bar x$ noktası $(g(\bar x), 0, f(\bar x)) \in \mathcal{G}$ verir, dolayısıyla $\langle \lambda, g(\bar x) \rangle \ge 0$ olur. $\lambda \ge 0$ ve $g(\bar x) < 0$ olduğundan bu, $\lambda = 0$ olmasını zorunlu kılar. O zaman her $x$ için $\langle \nu, Ax - b \rangle \ge 0$ olur. $x$'in alttan sınırlı bir afin fonksiyonu sabittir. Bu yüzden $A^{\mathsf T} \nu = 0$ olur ve $A$ matrisinin satırları bağımsız olduğundan $\nu = 0$ çıkar. Bu, $(\lambda, \nu, \mu) \ne 0$ ile çelişir. Demek ki $\mu > 0$'dır.
4. *Bir dual optimal ikili.* $\lambda^* = \lambda / \mu \ge 0$ ve $\nu^* = \nu / \mu$ olsun. Her $x$, $\mathcal{G}$ kümesinin $(g(x), Ax - b, f(x))$ noktasını verir, dolayısıyla $\mathcal{L}(x, \lambda^*, \nu^*) \ge p^*$ olur. Buradan $q(\lambda^*, \nu^*) \ge p^*$ çıkar. Zayıf dualite gereğince $q(\lambda^*, \nu^*) \le d^* \le p^*$'dır, dolayısıyla üçü de eşittir ve $(\lambda^*, \nu^*)$ dual optimaldir.
:::

Bu, bu kitabın dönüm noktasının ikinci yarısıdır. Bir Slater noktası olan dışbükey problemlerde primalin minimumu dualin maksimumuna eşittir. Bölüm 3'teki çarpanlar dualin çözümleridir ve onların yerine dual çözülebilir. Afin eşitsizlik kısıtlarında $g_i(\bar x) < 0$ kesin eşitsizliği gerekmez: bir olurlu nokta yeterlidir [@boyd2004, Kısım 5.2.3]. Özellikle, değeri sonlu olan bir doğrusal programda her zaman güçlü dualite vardır; Bölüm 5 bunu simpleks yöntemiyle ispatlar.

## Sıfır boşluk olarak KKT koşulları

Güçlü dualite varsa optimal ikililer, Bölüm 3'teki KKT noktalarıdır. Sonraki önermenin 1. maddesi, fonksiyonları türevlenebilir olan her problem için, dışbükey olsun olmasın geçerlidir. Madde 2 dışbükeylik gerektirir.

::: proposition prop:ldual-kkt-gap (KKT koşulları ve boşluk)
$f$, $g_i$ ve $h_j$, $\mathbb{R}^n$ üzerinde türevlenebilir olsun.

1. $x^*$ primal optimal, $(\lambda^*, \nu^*)$ dual optimal ve $p^* = d^*$ ise $x^*$, $(\lambda^*, \nu^*)$ çarpanlarıyla bir KKT noktasıdır.
2. Problem dışbükey ise ve $x^*$, $(\lambda^*, \nu^*)$ çarpanlarıyla bir KKT noktası ise $x^*$ primal optimaldir, $(\lambda^*, \nu^*)$ dual optimaldir ve $p^* = d^*$ olur.
:::

::: proof
Madde 1 için şu zincir bir eşitliktir:
$$ f(x^*) = q(\lambda^*, \nu^*) \le \mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*) + \sum_i \lambda^*_i g_i(x^*) \le f(x^*) $$
Dolayısıyla $\sum_i \lambda^*_i g_i(x^*) = 0$ olur. Bu, terim terim tamamlayıcı gevşekliği verir ve $x^*$, $\mathcal{L}(\cdot, \lambda^*, \nu^*)$ fonksiyonunu $\mathbb{R}^n$ üzerinde minimize eder. Fermat kuralı gereğince gradyanı $x^*$ noktasında $0$'dır. Olurluluk ve $\lambda^* \ge 0$ varsayımdan gelir. Madde 2 için: @thm:kkt-sufficient ispatı, $x^*$ noktasının $\mathcal{L}(\cdot, \lambda^*, \nu^*)$ fonksiyonunu $f(x^*)$ değeriyle minimize ettiğini göstermişti. Böylece $q(\lambda^*, \nu^*) = f(x^*)$ olur ve @cor:ldual-certificate ispatı tamamlar.
:::

::: lean prop:ldual-kkt-gap
:::

Demek ki bir Slater noktası olan dışbükey ve türevlenebilir bir problem için aynı şeyi söylemenin üç yolu vardır. $x^*$ noktası ve $(\lambda^*, \nu^*)$ ikilisi KKT koşullarını sağlar. Lagrange fonksiyonunun bir eyer noktasını oluştururlar. Primal ve dual problemi boşluk olmadan çözerler. Bölüm 9 ve 10, bu üçünün her biri üzerine yöntemler kurar.

## Boşluğun pozitif olduğu durumlar

Dışbükeylik ya da bir Slater noktası olmadan boşluk pozitif olabilir.

::: proposition prop:ldual-positive-gap (Pozitif boşluklu iki problem)
1. $\mathbb{R}$ üzerinde “$x \le 0$ kısıtıyla $(x^2 - 1)^2 - 2x$ fonksiyonunu minimize edin” problemi için $p^* = 1$ ve $d^* = 0$'dır.
2. $D = \{ (x, y) : y > 0 \}$ üzerinde “$x^2 / y \le 0$ kısıtıyla $e^{-x}$ fonksiyonunu minimize edin” problemi dışbükeydir ve $p^* = 1$, $d^* = 0$'dır.
:::

::: proof
1. $f'(x) = 4x^3 - 4x - 2$ türevi $x \le 0$ için negatiftir, çünkü orada $4x(x^2 - 1) \le \frac{8}{3\sqrt3} < 2$ olur. Bu yüzden $f$, $(-\infty, 0]$ üzerinde azalır ve $p^* = f(0) = 1$ olur. Dual için şu sağlanır:
$$ q(\lambda) = \inf_x \big( (x^2 - 1)^2 + (\lambda - 2) x \big) \le \min \big( \lambda - 2, \ 2 - \lambda \big) = -\lvert \lambda - 2 \rvert , $$
burada eşitsizlik $x = 1$ ve $x = -1$ alınarak elde edilir. $\lambda = 2$ için $(x^2 - 1)^2$ fonksiyonunun infimumu $0$'dır. Bu yüzden $d^* = q(2) = 0$ olur.
2. $x^2 / y$ fonksiyonu, $x^2$'nin perspektifi olarak $D$ üzerinde dışbükeydir (@prop:cvxf-perspective). Olurlu bir noktada $x = 0$ olur, dolayısıyla $p^* = e^0 = 1$ olur. $\lambda \ge 0$ için $x = t$ ve $y = t^3$ alın ve $t \to \infty$ olsun. O zaman $e^{-t} + \lambda / t \to 0$ olur ve Lagrange fonksiyonu pozitiftir, dolayısıyla $q(\lambda) = 0$ ve $d^* = 0$ olur.
:::

::: lean prop:ldual-positive-gap
:::

@fig:ldual-gap içindeki resim birinci problemi gösterir. $\mathcal{G}$ kümesi, burada $(x, f(x))$ ikililerinin kümesi, dışbükey değildir ve en iyi doğru ona eksenin iki yanındaki iki noktada değer. İkinci problemde $\mathcal{G}$ kümesi dışbükeydir ama tanım kümesinin hiçbir noktasında $x^2 / y < 0$ değildir. $\mathcal{G}$ kümesi eksenin soluna uzanmaz ve ayıran doğru düşeydir.

::: figure fig:ldual-gap {fig=c4-ldual-gap width=0.75}
$-1.6 \le x \le 1.6$ için $(u, t) = (x, (x^2 - 1)^2 - 2x)$ ikililerinin eğrisi. $u \le 0$ olurlu kısmı vurguludur. Eğrinin eksen üzerindeki en alçak noktası $(0, 1) = (0, p^*)$'dır. Kesikli $t = -2u$ doğrusu eğriye $u = -1$ ve $u = 1$ noktalarında değer ve ekseni $d^* = 0$ noktasında keser. Boşluk $1$'dir.
:::

::: check chk:ldual-strong
“$x^2 \le 0$ kısıtıyla $x$'i minimize edin” problemi için $\lambda > 0$ iken $q(\lambda)$ değerini hesaplayın ve $d^*$ değerini bulun. Boşluk pozitif midir? Dual optimal bir $\lambda$ var mıdır?
:::
