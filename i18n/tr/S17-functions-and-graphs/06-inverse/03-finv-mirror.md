---
title: "Ters fonksiyonun grafiği"
source: content/S17-functions-and-graphs/06-inverse/03-finv-mirror.md
source_hash: "a9333dfb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ters fonksiyon girdilerle çıktıları değiştirir. Grafikte ise her noktanın iki koordinatını değiştirir. Bu kısımda bu değişimin $y = x$ doğrusuna göre bir yansıma olduğunu görüyoruz ve bunu, formül kullanmadan $f^{-1}$ fonksiyonunun grafiğini çizmek için kullanıyoruz.

## Koordinatları değiştirmek

::: proposition prop:finv-swap (Ters fonksiyonun noktaları)
$f$ birebir olsun. $(a, b)$ noktası ancak ve ancak $(b, a)$ noktası $f^{-1}$ fonksiyonunun grafiği üzerindeyse $f$ fonksiyonunun grafiği üzerindedir.
:::

::: proof
$(a, b)$ noktası, ancak ve ancak $a$, $f$ fonksiyonunun tanım kümesindeyse ve $f(a) = b$ ise $f$ fonksiyonunun grafiği üzerindedir. @def:finv-inverse gereğince bu da ancak ve ancak $b$, $f^{-1}$ fonksiyonunun tanım kümesindeyse ve $f^{-1}(b) = a$ ise, yani $(b, a)$ noktası $f^{-1}$ fonksiyonunun grafiği üzerindeyse doğrudur.
:::

Örneğin $f(x) = 2x + 3$ için $f(1) = 5$ olduğundan $(1, 5)$ noktası grafiğinin üzerindedir. O hâlde $(5, 1)$ noktası $f^{-1}(x) = \frac{x - 3}{2}$ fonksiyonunun grafiği üzerindedir ve gerçekten $\frac{5 - 3}{2} = 1$ olur.

Bir $P$ noktasının bir $\ell$ doğrusuna göre yansıması, $\ell$ doğrusunun $PP'$ doğru parçasının orta dikmesi olduğu $P'$ noktasıdır. $P$ noktası $\ell$ üzerindeyse $P' = P$ olur. Bölüm 2'de eksenlere göre yansımalar kullanıldı. Bu yansımalarda $(a, b)$ noktası $(a, -b)$ ya da $(-a, b)$ noktasına gider. Şimdi $y = x$ doğrusuna (birinci açıortay doğrusuna) göre yansımaya ihtiyacımız var.

::: theorem thm:finv-mirror (y = x doğrusuna göre yansıma)
$(a, b)$ noktasının $y = x$ doğrusuna göre yansıması $(b, a)$ noktasıdır. Yani $f^{-1}$ fonksiyonunun grafiği, $f$ fonksiyonunun grafiğinin $y = x$ doğrusuna göre yansımasıdır.
:::

::: proof
$a = b$ ise nokta doğru üzerindedir ve $(b, a) = (a, b)$ noktası kendi yansımasıdır. $a \ne b$ olsun. $(a, b)$ noktasından $(b, a)$ noktasına giden doğru parçasının orta noktası $\left(\frac{a + b}{2}, \frac{a + b}{2}\right)$ noktasıdır ve $y = x$ doğrusu üzerindedir. Doğru parçasının eğimi $\frac{a - b}{b - a} = -1$, $y = x$ doğrusunun eğimi ise 1'dir. Eğimlerin çarpımı $-1$ olduğundan doğru parçası doğruya diktir (S14, Bölüm 5). Demek ki $y = x$ doğrusu doğru parçasının orta dikmesidir ve $(b, a)$, $(a, b)$ noktasının yansımasıdır. Teoremin ikinci cümlesi @prop:finv-swap sonucundan çıkar.
:::

@fig:finv-mirror, $y = 2x + 3$ ve $y = \frac{x - 3}{2}$ doğrularını gösteriyor. $(1, 5)$ ile $(5, 1)$ noktaları birbirinin yansımasıdır. $(-1, 1)$ ile $(1, -1)$ noktaları da öyledir. İki doğru, yansıma doğrusu üzerindeki $(-3, -3)$ noktasında kesişir.

::: figure fig:finv-mirror {fig=s17-finv-mirror width=0.7}
$f(x) = 2x + 3$ (düz çizgi) ve $f^{-1}(x) = \frac{x - 3}{2}$ (kesikli çizgi) fonksiyonlarının grafikleri, $y = x$ doğrusuna (noktalı çizgi) göre birbirinin yansımasıdır. $(1, 5)$ noktası $(5, 1)$ noktasına gider ve ortak nokta $(-3, -3)$ yansıma doğrusu üzerindedir.
:::

$f^{-1}$ fonksiyonunun grafiğini çizmek için $f$ fonksiyonunun grafiğinden birkaç $(a, b)$ noktası işaretleyin, koordinatlarını değiştirin ve yeni noktaları aynı sırayla birleştirin. $f$ grafiğinin dik bir bölümü, $f^{-1}$ grafiğinde yatık bir bölüm olur. Eğimi $m \ne 0$ olan bir doğru, eğimi $\frac1m$ olan bir doğruya dönüşür: @fig:finv-mirror içinde eğimler 2 ve $\frac12$'dir.

::: example ex:finv-cube-graph (Küpkök)
$y = \sqrt[3]{x}$ fonksiyonunun grafiği, @fig:finv-cube içindeki gibi $y = x^3$ fonksiyonunun grafiğinin yansımasıdır. Küp fonksiyonunun $(2, 8)$ ve $\left(\frac12, \frac18\right)$ noktaları, küpkök fonksiyonunun $(8, 2)$ ve $\left(\frac18, \frac12\right)$ noktalarını verir. Orijin yakınında küp fonksiyonu yatıktır, bu yüzden küpkök orada diktir. Grafikler, $x^3 = x$ olan $(-1, -1)$, $(0, 0)$ ve $(1, 1)$ noktalarında kesişir.
:::

::: figure fig:finv-cube {fig=s17-finv-cube width=0.6}
$y = x^3$ (düz çizgi) ve $y = \sqrt[3]{x}$ (kesikli çizgi) fonksiyonlarının grafikleri, $y = x$ doğrusuna (noktalı çizgi) göre birbirinin yansımasıdır. $(-1, -1)$, $(0, 0)$ ve $(1, 1)$ noktalarında kesişirler.
:::

## Yansımanın koruduğu özellikler

Yansıma bazı özellikleri $f$ fonksiyonundan $f^{-1}$ fonksiyonuna taşır.

::: proposition prop:finv-increasing (Artan bir fonksiyonun tersi)
$f$ artan ise $f^{-1}$ artandır. $f$ azalan ise $f^{-1}$ azalandır.
:::

::: proof
$f$ artan olsun ve $y_1 < y_2$ değerleri $f^{-1}$ fonksiyonunun tanım kümesinde olsun. $x_1 = f^{-1}(y_1)$ ve $x_2 = f^{-1}(y_2)$ alın, yani $f(x_1) = y_1$ ve $f(x_2) = y_2$ olur. $x_1 \ge x_2$ ise $f(x_1) \ge f(x_2)$ olur: $x_1 = x_2$ için değerler eşittir, $x_1 > x_2$ için fonksiyon artar. Bu, $y_1 \ge y_2$ sonucunu verir ve bu yanlıştır. Demek ki $x_1 < x_2$. Azalan fonksiyonlar için ispat, değerler arasındaki eşitsizliklerin yönü ters çevrilerek aynı biçimde yapılır.
:::

@fig:finv-mirror ve @fig:finv-cube içindeki $f$ ve $f^{-1}$ grafikleri yalnızca $y = x$ doğrusu üzerinde kesişir. Artan fonksiyonlar için bu her zaman böyledir.

::: proposition prop:finv-meet (Grafiklerin kesiştiği yer)
$f$ artan olsun. O zaman ancak ve ancak $f(a) = a$ ise $f(a) = f^{-1}(a)$ olur. Yani $f$ ve $f^{-1}$ fonksiyonlarının grafikleri yalnızca $y = x$ doğrusunun noktalarında kesişir.
:::

::: proof
$f(a) = a$ ise @def:finv-inverse uyarınca $f^{-1}(a) = a$ olur, yani $f(a) = f^{-1}(a)$. Tersine, $f(a) = f^{-1}(a) = b$ olsun. O zaman $f(b) = a$ olur. $a < b$ ise $f$ artan olduğundan $f(a) < f(b)$ olur, yani $b < a$ çıkar ve bu yanlıştır. $b < a$ ise $f(b) < f(a)$ olur, yani $a < b$ çıkar ve bu da yanlıştır. Demek ki $a = b$ ve $f(a) = a$.
:::

Yani artan bir $f$ için $f(x) = f^{-1}(x)$ denklemi, daha kolay olan $f(x) = x$ denklemiyle aynıdır. Bunlar Bölüm 5'teki sabit noktalardır.

::: pitfall pit:finv-meet-off (Azalan fonksiyonlar doğrunun dışında da kesişebilir)
@prop:finv-meet artan bir fonksiyon ister. $f(x) = -x^3$ olsun. Bu fonksiyon azalandır ve $f^{-1}(x) = -\sqrt[3]{x}$ olur. Burada $f(1) = -1$ ve $f^{-1}(1) = -1$ olduğundan grafikler $y = x$ doğrusu üzerinde olmayan $(1, -1)$ noktasında kesişir. Aynı biçimde $(-1, 1)$ noktasında ve ayrıca doğru üzerindeki $(0, 0)$ noktasında da kesişirler. @fig:finv-meet üç ortak noktayı gösteriyor.
:::

::: figure fig:finv-meet {fig=s17-finv-meet width=0.6}
$y = -x^3$ (düz çizgi) ve $y = -\sqrt[3]{x}$ (kesikli çizgi) fonksiyonlarının grafikleri $(-1, 1)$, $(0, 0)$ ve $(1, -1)$ noktalarında kesişir. Bu noktalardan ikisi $y = x$ doğrusunun (noktalı çizgi) dışındadır.
:::

::: check chk:finv-mirror
1. $(0, 2)$, $(1, 3)$ ve $(3, 11)$ noktaları birebir bir $f$ fonksiyonunun grafiği üzerindedir. $f^{-1}$ fonksiyonunun grafiğinden üç nokta yazın.
2. $f$ fonksiyonunun grafiği, $(0, -2)$ noktasından geçen ve eğimi 4 olan doğrudur. $f^{-1}$ fonksiyonunun grafiğinin eğimini ve bir noktasını bulun, ayrıca $f^{-1}$ için bir formül yazın.
3. $f(x) = x^3 + x - 8$ olsun. $f^{-1}$ için formül kullanmadan, $f$ ve $f^{-1}$ grafiklerinin kesiştiği noktayı bulun.
:::
