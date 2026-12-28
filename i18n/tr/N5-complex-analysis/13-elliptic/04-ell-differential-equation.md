---
title: Diferansiyel denklem
source: content/N5-complex-analysis/13-elliptic/04-ell-differential-equation.md
source_hash: "be802a39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\wp$ ve $\wp'$ fonksiyonları birbirinden bağımsız değildir. $\wp'$ fonksiyonunun karesi, $\wp$ cinsinden üçüncü dereceden bir polinomdur ve her eliptik fonksiyon bu ikisinin rasyonel bir ifadesidir. Bu olgular, eliptik fonksiyonların analizini üçüncü dereceden tek bir denklemin cebirine dönüştürür.

## Denklem

$g_2 = 60 G_4$ ve $g_3 = 140 G_6$ yazarız. Burada @def:ell-eisenstein içindeki Eisenstein serileri kullanılır. Bu iki sayı kafesin *değişmezleri*dir. Kafes önemli olduğunda bunları $g_2(\Lambda)$ ve $g_3(\Lambda)$ diye yazarız.

::: theorem thm:ell-differential-equation (℘'nin diferansiyel denklemi)
Her $z \notin \Lambda$ için şu eşitlik geçerlidir:
$$ \wp'(z)^2 = 4 \wp(z)^3 - g_2 \wp(z) - g_3 . $$ {#eq:ell-differential-equation}
:::

::: proof
@eq:ell-wp-laurent gereğince $0$ yakınında şu açılımlar geçerlidir:
$$ \wp(z) = z^{-2} + 3 G_4 z^2 + 5 G_6 z^4 + O(z^6) , \qquad \wp'(z) = -2 z^{-3} + 6 G_4 z + 20 G_6 z^3 + O(z^5) . $$
Bu serilerin karesini ve küpünü alırız ve $z^0$ terimine kadar olan terimleri tutarız:
$$ \wp'(z)^2 = 4 z^{-6} - 24 G_4 z^{-2} - 80 G_6 + O(z^2) , \qquad \wp(z)^3 = z^{-6} + 9 G_4 z^{-2} + 15 G_6 + O(z^2) . $$
Böylece şu eşitlik elde edilir:
$$ \wp'(z)^2 - 4 \wp(z)^3 = -60 G_4 z^{-2} - 140 G_6 + O(z^2) = -g_2 \wp(z) - g_3 + O(z^2) , $$
çünkü $g_2 \wp(z) = 60 G_4 z^{-2} + O(z^2)$ olur. $F = \wp'^2 - 4\wp^3 + g_2 \wp + g_3$ fonksiyonu eliptiktir ve olası tek kutupları kafes noktalarıdır. $0$ noktasında $O(z^2)$ olduğundan tekil nokta kaldırılabilir ve $F(0) = 0$ olur. Periyodiklik nedeniyle aynısı her kafes noktasında geçerlidir. @thm:ell-liouville-constant gereğince $F$ sabittir ve sabit $F(0) = 0$'dır.
:::

::: lean thm:ell-differential-equation
:::

Aynı yöntem başka bağıntılar da verir. @eq:ell-differential-equation denkleminin türevini alın ve sıfır fonksiyonu olmayan $2\wp'$ ile bölün:
$$ \wp'' = 6 \wp^2 - \frac{g_2}{2} . $$ {#eq:ell-wp-second}
@eq:ell-wp-second içinde katsayıları karşılaştırmak, $k \ge 4$ için bütün $G_{2k}$ değerlerini $G_4$ ve $G_6$ cinsinden polinomlar olarak verir. @exr:ell-g8 alıştırmasında $G_8 = \frac37 G_4^2$ bulunuyor.

Denklem, sayısal çalışmalar için bir kontroldür. @alg:ell-wp algoritması $\wp$, $\wp'$, $g_2$ ve $g_3$ değerlerini kesilmiş toplamlarla hesaplar ve @exr:ell-wp-compute alıştırması bu değerlerle @eq:ell-differential-equation denklemini sınar.

## Üç kök

::: proposition prop:ell-distinct-roots (Yarım periyotlar) {lean="none: this library has only that the derivative is zero at the half periods, not that the three values are distinct"}
$e_1 = \wp(\frac{\omega_1}{2})$, $e_2 = \wp(\frac{\omega_1 + \omega_2}{2})$ ve $e_3 = \wp(\frac{\omega_2}{2})$ olsun. O zaman $\wp'$ fonksiyonunun üç yarım periyotta basit sıfırları vardır ve bir temel paralelkenarda başka sıfırı yoktur. $e_1, e_2, e_3$ sayıları birbirinden farklıdır ve şu eşitlik geçerlidir:
$$ 4x^3 - g_2 x - g_3 = 4 (x - e_1)(x - e_2)(x - e_3) . $$ {#eq:ell-roots}
Dolayısıyla $e_1 + e_2 + e_3 = 0$ olur ve $\Delta = g_2^3 - 27 g_3^2$ diskriminantı $0$ değildir.
:::

::: proof
$u$ bir yarım periyot olsun, yani $2u \in \Lambda$ ve $u \notin \Lambda$. O zaman $-u \equiv u$ olur ve $\wp'$ eliptik tek fonksiyon olduğundan $\wp'(u) = \wp'(-u) = -\wp'(u)$ elde edilir. Yani $\wp'(u) = 0$. Üç yarım periyot birbirine denk değildir. $\wp'$ fonksiyonunun mertebesi $3$ olduğundan, @thm:ell-zeros-poles gereğince bir temel paralelkenarda tam üç sıfırı vardır. Dolayısıyla bunlar bütün sıfırlarıdır ve her biri basittir.

$\wp - e_1$ fonksiyonu $\frac{\omega_1}{2}$ noktasında sıfır olur ve türevi $\wp'$ de öyle. Yani $\frac{\omega_1}{2}$ en az $2$ mertebeden bir sıfırdır. $\wp - e_1$ fonksiyonunun mertebesi $2$ olduğundan, @thm:ell-zeros-poles gereğince bir temel paralelkenarda başka sıfırı yoktur. Özellikle $\wp(\frac{\omega_1 + \omega_2}{2}) \ne e_1$ ve $\wp(\frac{\omega_2}{2}) \ne e_1$ olur. Aynı akıl yürütme $e_2$ için de uygulanırsa $e_2 \ne e_3$ görülür.

@eq:ell-differential-equation gereğince her $e_j$, $4x^3 - g_2 x - g_3$ polinomunun bir köküdür, çünkü $\wp'$ yarım periyotlarda sıfırdır. Birbirinden farklı üç kökü $e_1, e_2, e_3$ olan ve baş katsayısı $4$ olan üçüncü dereceden bir polinom, @eq:ell-roots biçimindedir. $x^2$ katsayısı $0$'dır, yani $e_1 + e_2 + e_3 = 0$. Pozitif bir çarpan farkıyla, bu polinomun diskriminantı $\Delta$'dır ve kökler farklı olduğundan $0$ değildir.
:::

$\bar\Lambda = \Lambda$ olan bir kafes için, örneğin $\omega_1 > 0$ ve $\omega_2 \in i \mathbb{R}$ olmak üzere $\mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ dikdörtgen kafesi için, $g_2$ ve $g_3$ değişmezleri gerçektir. @fig:ell-wp-real içindeki resimde üç kök $e_1 > e_2 > e_3$ biçimindedir ve $e_1$, $\wp$ fonksiyonunun gerçek eksen üzerindeki en küçük değeridir.

## Her eliptik fonksiyon ℘'den gelir

::: theorem thm:ell-rational-in-wp (Eliptik fonksiyonlar ℘ ve ℘′ cinsinden rasyoneldir) {lean="none: needs the zeros and poles of the Weierstrass function with their orders; the proof is long"}
$\Lambda$ için her eliptik $f$ fonksiyonu, $R_1$ ve $R_2$ rasyonel fonksiyonlar olmak üzere şu biçimde yazılabilir:
$$ f = R_1(\wp) + \wp' \, R_2(\wp) $$ {#eq:ell-rational-in-wp}
$f$ çift ise $f = R_1(\wp)$ olur.
:::

::: proof
$f(z) = \frac{f(z) + f(-z)}{2} + \frac{f(z) - f(-z)}{2}$ yazın. Birinci kısım çift fonksiyondur. İkinci kısım tek fonksiyondur ve yine tek fonksiyon olan $\wp'$ ile bölümü çift fonksiyondur. Dolayısıyla sıfır fonksiyonu olmayan her çift $f$ eliptik fonksiyonunun $\wp$ fonksiyonunun rasyonel bir fonksiyonu olduğunu göstermek yeterlidir.

$f$ fonksiyonunun kafes noktası olmayan sıfırlarına ve kutuplarına bakın. $a$ noktasındaki bir sıfırın mertebesini ya da bir kutbun mertebesinin eksilisini $\operatorname{ord}_a f$ ile yazın. $f$ çift olduğundan $\operatorname{ord}_{-a} f = \operatorname{ord}_a f$ olur. $a$ bir yarım periyot ise $f(a + u) = f(-a - u) = f(a - u)$ olur, yani $u \mapsto f(a + u)$ çift fonksiyondur ve $\operatorname{ord}_a f$ çift sayıdır.

Şimdi çarpanları bir araya getirin. Bir temel paralelkenarda, yarım periyot olmayan ve birbirine denk olmayan sıfır ya da kutup $\{ a, -a \}$ çiftlerinin her birinden bir $a$ noktası alın. Ona $(\wp - \wp(a))^{\operatorname{ord}_a f}$ çarpanını verin. $\operatorname{ord}_u f \ne 0$ olan her yarım periyot $u$ için $(\wp - \wp(u))^{\operatorname{ord}_u f / 2}$ çarpanını alın. $g$, bütün bu çarpanların çarpımı olsun. Yarım periyot olmayan $a$ için $\wp - \wp(a)$ fonksiyonunun, birbirine denk olmayan $a$ ve $-a$ noktalarında basit sıfırları vardır. Bir yarım periyot $u$ için $u$ noktasında çift katlı bir sıfırı vardır. Her iki durumda da tek kutupları kafes noktalarıdır.

Böylece $f/g$ eliptiktir ve sıfırları ile kutupları yalnızca kafes noktaları olabilir. Sabit olmasaydı $0$ noktasında bir kutbu olurdu ve @thm:ell-zeros-poles gereğince temel paralelkenarda bir sıfırı da olurdu. Bu sıfırın da $0$ noktasında olması gerekirdi ki bu imkânsızdır. Yani $f/g$ bir $c$ sabitidir ve $f = c \, g$, $\wp$ fonksiyonunun rasyonel bir fonksiyonudur.
:::

İspat yapıcıdır: yalnızca $f$ fonksiyonunun sıfırlarına ve kutuplarına ihtiyaç duyar. Örneğin $\wp(2z)$ çift ve eliptiktir, dolayısıyla $\wp(z)$ fonksiyonunun rasyonel bir fonksiyonudur; bu fonksiyon @exr:ell-duplication alıştırmasında bulunuyor. Tek fonksiyon olan $\wp'(z)^{-1}$, $\wp' \cdot \frac{1}{\wp'^2} = \wp' \cdot \frac{1}{4\wp^3 - g_2\wp - g_3}$ değerine eşittir ve bu, $R_1 = 0$ olan @eq:ell-rational-in-wp biçimidir.

::: check chk:ell-differential-equation
$\mathbb{Z} + \mathbb{Z} i$ kare kafesi için $e_2 = 0$ ve $e_3 = -e_1$ bulmuştuk. (a) $g_2$ ve $g_3$ değerlerini $e_1$ cinsinden ifade edin. (b) @fig:ell-wp-real içindeki $e_1 \approx 6.8752$ ile $g_2$ değerini hesaplayın. (c) $\frac12$ yarım periyodunda $\wp''$ kaçtır?
:::
