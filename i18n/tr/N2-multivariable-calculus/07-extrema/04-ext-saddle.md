---
title: Eyer noktaları ve dejenere durumlar
source: content/N2-multivariable-calculus/07-extrema/04-ext-saddle.md
source_hash: "6ef0ef53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ekstremum olmayan kritik noktanın kendine ait bir adı vardır. Ad, binek eyerinin biçiminden gelir: eyer önde ve arkada yükselir, iki yana doğru alçalır.

::: definition def:saddle-point (Eyer noktası)
$U \subseteq \mathbb{R}^n$ açık olsun ve $\mathbf{a}$, $f \colon U \to \mathbb{R}$ fonksiyonunun bir kritik noktası olsun. $f$ fonksiyonunun $\mathbf{a}$ noktasında yerel ekstremumu yoksa $\mathbf{a}$ noktasına $f$ fonksiyonunun bir **eyer noktası** (saddle point) denir. Yani $\mathbf{a}$ çevresindeki her yuvar, $f(\mathbf{x}) < f(\mathbf{a}) < f(\mathbf{y})$ olacak biçimde $\mathbf{x}$ ve $\mathbf{y}$ noktalarını içerir.
:::

::: lean def:saddle-point
:::

::: example ex:ext-saddle (Standart eyer)
$f(x, y) = x^2 - y^2$ olsun. Gradyanı $(2x, -2y)$ yalnızca orijinde sıfırdır. $x$ ekseni boyunca $f(x, 0) = x^2$ fonksiyonunun 0'da minimumu vardır, $y$ ekseni boyunca $f(0, y) = -y^2$ fonksiyonunun ise 0'da maksimumu vardır. Dolayısıyla orijin, @fig:ext-saddle içindeki resimde görüldüğü gibi bir eyer noktasıdır. $\operatorname{diag}(2, -2)$ Hesse matrisi belirsizdir ve @thm:second-derivative-test-rn teoreminin 3. maddesi de aynı şeyi söyler. $f = 0$ düzey kümesi, $y = \pm x$ doğru çiftidir. Bu doğrular düzlemi, $f$ fonksiyonunun sırayla pozitif ve negatif olduğu dört bölgeye ayırır.
:::

::: figure fig:ext-saddle {fig=n2-saddle width=0.6}
$z = x^2 - y^2$ eyeri. $x$ ekseni boyunca grafik, yukarı doğru açılan $z = x^2$ parabolünü izler. $y$ ekseni boyunca ise aşağı doğru açılan $z = -y^2$ parabolünü izler.
:::

@thm:second-derivative-test-rn gereğince, Hesse matrisi belirsiz olan bir kritik nokta eyer noktasıdır. Tersi doğru değildir. Bir eyer noktasının Hesse matrisi yarı tanımlı olabilir ve bu durumda @sec:ext-second-test kısmındaki test bir şey söylemez. $\det H_f(\mathbf{a}) = 0$ olan böyle bir kritik noktaya dejenere denir.

## Dejenere kritik noktalar

Dejenere bir kritik noktada üçüncü ya da dördüncü mertebeden terimler belirleyicidir. Aşağıdaki örneklerin hepsi orijindedir ve her fonksiyonun orijinde gradyanı $\mathbf{0}$'dır.

::: example ex:ext-same-hessian (Hesse matrisleri aynı olan üç fonksiyon)
Şu fonksiyonları alın:
$$ x^2 + y^4, \qquad x^2 - y^4, \qquad x^2 + y^3 $$
Bunların hepsinin orijinde Hesse matrisi $\operatorname{diag}(2, 0)$'dır. Birincisi orijin dışında pozitiftir, bu yüzden orada kesin minimumu vardır. İkincisi $y$ ekseninde $-y^4 < 0$, $x$ ekseninde $x^2 > 0$ olur, bu yüzden orijin bir eyer noktasıdır. Üçüncüsü $y$ ekseninde $y^3$ olur ve bu iki işareti de alır, bu yüzden orijin yine bir eyer noktasıdır. İkinci türevler bu üç durumu birbirinden ayıramaz.
:::

Hesse matrisi sıfır bile olabilir. O zaman orijinde $x^4 + y^4$ fonksiyonunun kesin minimumu, $-x^4 - y^4$ fonksiyonunun kesin maksimumu vardır, $x^4 - y^4$ fonksiyonunun ise eyer noktası vardır.

::: example ex:ext-monkey-saddle (Maymun eyeri)
$f(x, y) = x^3 - 3xy^2$ olsun. Gradyanı $(3x^2 - 3y^2, \ -6xy)$ yalnızca orijinde sıfırdır ve bütün ikinci kısmi türevleri orada sıfırdır. $x = r\cos\theta$ ve $y = r\sin\theta$ kutupsal koordinatlarında
$$ f = r^3 (\cos^3\theta - 3\cos\theta\sin^2\theta) = r^3 \cos 3\theta . $$
$\cos 3\theta$ ifadesinin işareti çember boyunca altı kez değişir: $\theta = 30°, 90°, 150°, 210°, 270°$ ve $330°$ değerlerinde. Dolayısıyla grafiğin orijin çevresinde üç tepesi ve üç vadisi vardır ve orijin bir eyer noktasıdır. Bir binicinin bacakları için iki vadi gerekir, bir maymunun kuyruğu için üçüncü bir vadi gerekir: ad buradan gelir. @fig:ext-monkey-saddle içindeki resim grafiği ve bölgeleri gösterir.
:::

::: figure fig:ext-monkey-saddle {fig=n2-monkey-saddle width=0.9}
$x^3 - 3xy^2 = r^3 \cos 3\theta$ maymun eyeri. (a) Birim daire üzerindeki grafik; üç sırt ve üç vadi vardır. (b) $f$ fonksiyonunun işaretleri: orijinden geçen $30°$, $90°$ ve $150°$ doğruları düzlemi altı bölgeye ayırır ve $f$ taralı bölgelerde pozitiftir.
:::

## Doğrular yetmez

Bir kritik noktanın kesin yerel minimum olduğunu göstermek için, noktadan geçen her doğruyu kontrol etmek akla yatkın görünür. $f$ fonksiyonunun $\mathbf{a}$ noktasından geçen her doğru boyunca $\mathbf{a}$ noktasında kesin minimumu varsa, $f$ fonksiyonunun $\mathbf{a}$ noktasında kesin yerel minimumu olmak zorunda mıdır? Peano'nun bir örneği cevabın hayır olduğunu gösterir.

::: example ex:ext-peano (Her doğruda minimum var, ama minimum yok)
Şu fonksiyonu alın:
$$ f(x, y) = (y - x^2)(y - 2x^2) = y^2 - 3x^2 y + 2x^4 . $$
Gradyan $(-6xy + 8x^3, \ 2y - 3x^2)$ orijinde sıfırdır ve $H_f(\mathbf{0}) = \operatorname{diag}(0, 2)$'dir, bu yüzden orijin dejenere bir kritik noktadır. $m \ne 0$ için $y = mx$ doğrusu üzerinde şu olur:
$$ f(t, mt) = t^2 (m - t)(m - 2t) , $$
Bu ifade $0 < |t| < |m|/2$ için pozitiftir. $x$ ekseninde $f = 2x^4$, $y$ ekseninde $f = y^2$ olur. Dolayısıyla orijinden geçen her doğru üzerinde $f$ fonksiyonunun orijinde kesin yerel minimumu vardır. Ama $y = x^2$ ve $y = 2x^2$ parabollerinin arasındaki $y = \tfrac32 x^2$ parabolü üzerinde ise şu olur:
$$ f\big(x, \tfrac32 x^2\big) = \tfrac12 x^2 \cdot \big(-\tfrac12 x^2\big) = -\tfrac14 x^4 < 0 . $$
Böylece orijin çevresindeki her yuvar $f < 0 = f(\mathbf{0})$ olan noktalar içerir ve orijin bir eyer noktasıdır.
:::

::: pitfall pit:ext-lines-not-enough
$\mathbf{a}$ noktasından geçen her doğru üzerinde kesin minimum olması, $\mathbf{a}$ noktasında yerel minimum olduğunu vermez. @ex:ext-peano örneğinde, $y = mx$ doğrusu üzerinde $f > 0$ olan aralığın uzunluğu $|m|$'dir ve doğru $x$ eksenine doğru döndükçe sıfıra küçülür. Bütün doğrular için geçerli olan tek bir yuvar yoktur. Hesse matrisi pozitif tanımlı olduğunda @lem:ext-definite-bound, yöne bağlı olmayan düzgün bir sınır verir ve @thm:second-derivative-test-rn teoreminin geçerli olmasının nedeni budur.
:::

Bir yerel minimum yine de Hesse matrisinin pozitif yarı tanımlı olmasını gerektirir (@exr:ext-hessian-necessary). Hesse matrisi belirsizse, nokta dejenere olsa bile @thm:second-derivative-test-rn teoreminin 3. maddesi gereğince bir eyer noktasıdır. Bu yüzden zor durum, tanımlı olmayan bir yarı tanımlı Hesse matrisidir.

::: check chk:ext-saddle
1. Orijinin $x^4 - y^4$ fonksiyonunun bir eyer noktası olduğunu gösterin.
2. Orijinin $x^3 + y^2$ fonksiyonunun bir eyer noktası olduğunu gösterin. Orada Hesse matrisi nedir?
:::
