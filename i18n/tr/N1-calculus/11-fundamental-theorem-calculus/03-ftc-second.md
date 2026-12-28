---
title: Ters türevler ve ikinci biçim
source: content/N1-calculus/11-fundamental-theorem-calculus/03-ftc-second.md
source_hash: "7e48adff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci biçim, türevi verilmiş olan bir fonksiyon üretir. Bu tür fonksiyonların bir adı vardır.

::: definition def:antiderivative (Ters türev)
$f$, bir $I$ aralığında tanımlı bir fonksiyon olsun. $I$ üzerindeki bir $G$ fonksiyonu $I$ üzerinde türevlenebilirse ve her $x \in I$ için $G'(x) = f(x)$ ise, $G$'ye $f$'nin $I$ üzerinde bir **ters türev**i (antiderivative) denir. $I$ bir uç nokta içeriyorsa, oradaki türev, @def:differentiable-on içindeki gibi tek yönlüdür.
:::

::: lean def:antiderivative
:::

Örneğin $x^3/3$ ve $x^3/3 + 7$, kuvvet kuralına (@prop:power-rule) göre $x^2$ fonksiyonunun $\mathbb{R}$ üzerinde ters türevleridir. Birinci biçim, her sürekli fonksiyonun ters türevlerini verir.

::: corollary cor:ftc-antiderivative-exists (Sürekli fonksiyonların ters türevi vardır)
$[a, b]$ üzerinde sürekli her $f$ fonksiyonunun $[a, b]$ üzerinde bir ters türevi vardır: integral fonksiyonu $F(x) = \int_a^x f$.
:::

::: proof
Bu, @cor:ftc-continuous sonucudur.
:::

::: lean cor:ftc-antiderivative-exists
:::

## İki ters türev bir sabit kadar farklıdır

$G$, $f$ fonksiyonunun bir ters türeviyse her $C$ sabiti için $G + C$ de bir ters türevdir, çünkü sabitin türevi 0'dır. @fig:ftc-antiderivative-family böyle bir aile gösteriyor. Bir aralıkta başka ters türev yoktur.

::: figure fig:ftc-antiderivative-family {fig=n1-antiderivative-family width=0.8}
$f(x) = x^2 - 1$ fonksiyonunun $[-2, 2]$ üzerindeki $F(x) + C$ ters türevleri; $F(x) = x^3/3 - x$ ve $C = -1, -0.5, 0, 0.5, 1$. Her eğri, $F$'nin düşey bir kaydırmasıdır. $x_0 = 1.5$ noktasında beş teğet paraleldir ve eğimleri $f(1.5) = 1.25$'tir.
:::

::: proposition prop:antiderivatives-differ-by-constant (Ters türevler bir sabit kadar farklıdır)
$G$ ve $H$, bir $I$ aralığında aynı $f$ fonksiyonunun ters türevleri olsun. O zaman öyle bir $C$ sabiti vardır ki her $x \in I$ için $G(x) = H(x) + C$ olur.
:::

::: proof
$D = G - H$ olsun. O zaman $D$, $I$ üzerinde türevlenebilirdir ve $D' = f - f = 0$ olur (@thm:derivative-rules). $x < y$, $I$ içinde iki nokta olsun. Türevlenebilir bir fonksiyon sürekli olduğu için (@thm:differentiable-continuous) $D$, $[x, y]$ üzerinde süreklidir; bir uç noktadaki tek yönlü durumun ispatı aynıdır. Ayrıca $D$, $(x, y)$ üzerinde türevlenebilirdir. Ortalama değer teoremi (@thm:mean-value), $(x, y)$ içinde şunu sağlayan bir $c$ noktası verir:
$$ D(y) - D(x) = D'(c) (y - x) = 0 . $$
Demek ki $D$, $I$ içindeki bütün noktalarda aynı $C$ değerini alır. Bu, $D$ fonksiyonu için @prop:zero-derivative-constant önermesidir.
:::

::: lean prop:antiderivatives-differ-by-constant
:::

::: pitfall pit:ftc-not-an-interval
Önerme bir aralık ister. $x < 0$ için $D(x) = 0$ ve $x > 0$ için $D(x) = 1$ olan fonksiyonun, tanım kümesi $\mathbb{R} \setminus \{0\}$ içindeki her noktada türevi 0'dır ama fonksiyon sabit değildir. Yani tanım kümesinde bir boşluk varsa iki ters türev, boşluğun bir yanında bir sabit kadar, öbür yanında başka bir sabit kadar farklı olabilir. $\mathbb{R} \setminus \{0\}$ üzerinde $1/x^2$ için, $x < 0$ iken $-1/x + C_1$, $x > 0$ iken $-1/x + C_2$ olan her fonksiyon bir ters türevdir.
:::

## İkinci biçim

İkinci biçim, bir integrali herhangi bir ters türevden hesaplar. İntegral fonksiyonuna ihtiyaç duymaz ve $f$ fonksiyonunun sürekli olmasını gerektirmez.

::: theorem thm:ftc-second (Analizin temel teoremi, ikinci biçim)
$G$, $[a, b]$ üzerinde türevlenebilir olsun ve türevi $G'$, $[a, b]$ üzerinde integrallenebilir olsun. O zaman
$$ \int_a^b G'(x) \, dx = G(b) - G(a) . $$ {#eq:ftc-second}
:::

::: proof
$P = \{x_0, \dots, x_n\}$, $[a, b]$ aralığının bir bölüntüsü olsun. Her $[x_{k-1}, x_k]$ parçasında $G$ süreklidir ve $(x_{k-1}, x_k)$ üzerinde türevlenebilirdir. Ortalama değer teoremine (@thm:mean-value) göre $(x_{k-1}, x_k)$ içinde şunu sağlayan bir $c_k$ noktası vardır:
$$ G(x_k) - G(x_{k-1}) = G'(c_k) \, \Delta x_k . $$
$G'(c_k)$ değeri, $G'$ fonksiyonunun o parçadaki infimumu $m_k$ ile supremumu $M_k$ arasındadır. $\Delta x_k > 0$ ile çarpar ve $k$ üzerinden toplarız. Ortadaki toplam teleskopiktir:
$$ L(G', P) \le \sum_{k=1}^{n} \big( G(x_k) - G(x_{k-1}) \big) = G(b) - G(a) \le U(G', P) . $$
Demek ki $G(b) - G(a)$ sayısı, her $P$ bölüntüsü için $G'$ fonksiyonunun alt toplamı ile üst toplamı arasındadır. $G'$ integrallenebilir olduğundan, bu özelliğe sahip tek sayı onun integralidir (@def:riemann-integral). Böylece $\int_a^b G' = G(b) - G(a)$ olur.
:::

::: lean thm:ftc-second
:::

İspat, toplamların limitini kullanmaz. Her bölüntü için ortalama değer teoremi her parçada bir etiket seçer, öyle ki Riemann toplamı (@def:riemann-sum) tam olarak $G(b) - G(a)$ olur. $G(b) - G(a)$ farkı küçük değişimlerin toplamıdır ve her küçük değişim bir eğim çarpı bir genişliktir.

Şöyle yazarız:
$$ [G]_a^b = G(b) - G(a) . $$
Sürekli bir integrand için ikinci biçim, sonraki açıklamanın gösterdiği gibi birinci biçimden de çıkar.

::: remark rem:ftc-second-from-first
$f$, $[a, b]$ üzerinde sürekli olsun ve $G$, $f$ fonksiyonunun $[a, b]$ üzerinde bir ters türevi olsun. İntegral fonksiyonu $F$ de bir ters türevdir (@cor:ftc-antiderivative-exists), bu yüzden @prop:antiderivatives-differ-by-constant önermesine göre $G = F + C$ olur. O zaman
$$ [G]_a^b = \big( F(b) + C \big) - \big( F(a) + C \big) = F(b) - F(a) = \int_a^b f . $$
Bu ispat $f$ fonksiyonunun sürekli olmasını ister. @thm:ftc-second teoreminin ispatı yalnızca $G'$ fonksiyonunun integrallenebilir olmasını ister.
:::

## İntegral hesaplamak

İkinci biçim, bir integralin hesabını bir ters türev arayışına dönüştürür.

::: example ex:ftc-powers (Kuvvetler)
Her $n \ge 0$ tam sayısı için kuvvet kuralı (@prop:power-rule) $(x^{n+1})' = (n + 1) x^n$ verir. Yani $x^{n+1}/(n+1)$, $x^n$ fonksiyonunun $\mathbb{R}$ üzerinde bir ters türevidir ve bütün gerçek $a$ ve $b$ için
$$ \int_a^b x^n \, dx = \frac{b^{n+1} - a^{n+1}}{n + 1} . $$
$n = 1$ ve $n = 2$ için bu, @exr:ri-integral-x alıştırmasıdır; tanımı kullandığınızda o alıştırma karelerin toplamlarını ister. Doğrusallıkla birlikte her polinomun bir polinom ters türevi vardır. @fig:ri-riemann-sum-tags içindeki $f(x) = 0.6 + 1.2x - 0.35x^2$ fonksiyonunun $[0, 3]$ üzerindeki integrali şudur:
$$ \int_0^3 f = \Big[ 0.6x + 0.6x^2 - \frac{0.35}{3} x^3 \Big]_0^3 = 1.8 + 5.4 - 3.15 = 4.05 . $$
:::

::: example ex:ftc-roots (Kökler ve negatif kuvvetler)
1. $x > 0$ için @cor:der-rational-power sonucu $\big( \tfrac23 x^{3/2} \big)' = x^{1/2}$ verir. Böylece
$$ \int_1^4 \sqrt{x} \, dx = \Big[ \tfrac23 x^{3/2} \Big]_1^4 = \tfrac23 (8 - 1) = \tfrac{14}{3} . $$
2. $[0, 1]$ üzerinde $G(x) = \tfrac23 x^{3/2}$ fonksiyonunun 0'da bir sağ türevi de vardır:
$$ \lim_{h \to 0^+} \frac{G(h) - G(0)}{h} = \lim_{h \to 0^+} \tfrac23 h^{1/2} = 0 = \sqrt{0} . $$
Yani $G$, $\sqrt{x}$ fonksiyonunun $[0, 1]$ üzerinde bir ters türevidir ve $\int_0^1 \sqrt{x} \, dx = \tfrac23$ olur. Bölüm 10 bu değeri bir projede kullandı.
3. $[1, 2]$ üzerinde $(-1/x)' = 1/x^2$ olduğundan $\int_1^2 dx/x^2 = \big[ -1/x \big]_1^2 = -\tfrac12 + 1 = \tfrac12$ bulunur.
:::

::: pitfall pit:ftc-unbounded
Şu hesap yanlıştır:
$$ \int_{-1}^{1} \frac{dx}{x^2} = \Big[ -\frac1x \Big]_{-1}^{1} = -1 - 1 = -2 $$
İntegrand pozitiftir, bu yüzden sıralama özelliğine (@thm:integral-properties) göre negatif bir değer imkânsızdır. $1/x^2$ fonksiyonu 0'da tanımlı değildir ve 0 civarında sınırsızdır, bu yüzden $[-1, 1]$ üzerinde integrallenebilir değildir ve $-1/x$, $[-1, 1]$ üzerinde bir ters türev değildir. İkinci biçimi kullanmadan önce $G$ fonksiyonunun bütün kapalı aralıkta türevlenebilir olduğunu kontrol edin. Bölüm 12 bu integrale has olmayan integral olarak bir anlam verir ve onun sonsuz olduğunu gösterir.
:::

İkinci biçim sürekli bir türev gerektirmez. Bölüm 7, $x \ne 0$ için $G(x) = x^2 \sin(1/x)$ ve $G(0) = 0$ olan fonksiyonu inceledi (@exr:der-x2-sin). Türevi şudur:
$$ G'(x) = 2x \sin(1/x) - \cos(1/x) \quad (x \ne 0) , \qquad G'(0) = 0 , $$
burada $\sin$ ve $\cos$ Bölüm 16'daki fonksiyonlardır. $[-1, 1]$ üzerinde türev 3 ile sınırlıdır ve 0 dışında süreklidir, bu yüzden integrallenebilirdir (@exr:ri-finitely-many-discontinuities). İkinci biçim $\int_{-1}^1 G' = G(1) - G(-1) = 2 \sin 1$ verir. $G'$ fonksiyonu 0'da sürekli olmadığından birinci biçim orada hiçbir bilgi vermez.

::: remark rem:ftc-hypotheses
$G'$ fonksiyonunun integrallenebilir olduğu varsayımı atılamaz. Bir türev kapalı bir aralıkta sınırsız olabilir (@exr:ftc-needs-integrable) ve o zaman integrallenebilir değildir. Volterra 1881'de, $[0, 1]$ üzerinde türevi sınırlı olan, ama bu türevi integrallenebilir olmayan bir $G$ fonksiyonu buldu (@exr:ftc-volterra). Böyle bir $G$ için @eq:ftc-second eşitliğinin sol tarafı, Bölüm 10'daki anlamda bir anlam taşımaz. Ölçü ve integrasyon cildindeki Lebesgue integrali ikinci problemi ortadan kaldırır, birinciyi kaldırmaz.
:::

::: check chk:ftc-second
1. $\int_0^2 (3x^2 - 4x + 1) \, dx$ ve $\int_1^9 \frac{dx}{\sqrt{x}}$ integrallerini hesaplayın.
2. $f(x) = 2x$ fonksiyonunun $\mathbb{R}$ üzerindeki bütün ters türevlerini ve $G(1) = 5$ olan ters türevi bulun.
3. $\int_{-1}^1 x^{-1/3} \, dx$ için $\tfrac32 x^{2/3}$ ters türeviyle ikinci biçimi neden kullanamazsınız?
:::
