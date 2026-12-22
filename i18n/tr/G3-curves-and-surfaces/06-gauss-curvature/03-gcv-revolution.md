---
title: Dönel yüzeyler
source: content/G3-curves-and-surfaces/06-gauss-curvature/03-gcv-revolution.md
source_hash: "1f1609ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönel yüzeyde eğrilikler her paralel boyunca sabittir, bu yüzden tek değişkenli fonksiyonlardır. Profil yay uzunluğuyla parametrelendiğinde Gauss eğriliğinin kısa bir formülü vardır ve yüzey üzerindeki integrali kapalı biçimde hesaplanabilir.

## Dönel yüzeyin Gauss eğriliği

::: proposition prop:gcv-revolution (Dönel yüzeyin eğrilikleri)
$(\varphi(v), \psi(v))$, $\varphi > 0$ ve $\varphi'^2 + \psi'^2 = 1$ olan bir profil eğrisi olsun ve $\mathbf{x}(u, v) = (\varphi(v)\cos u, \ \varphi(v)\sin u, \ \psi(v))$ olsun; harita normali alınsın. O zaman
$$ K = -\frac{\varphi''}{\varphi} , \qquad H = \frac{1}{2}\Big( \varphi''\psi' - \varphi'\psi'' - \frac{\psi'}{\varphi} \Big) . $$ {#eq:gcv-revolution}
:::

::: proof
@ex:gmap-revolution ile $E = \varphi^2$, $F = 0$, $G = 1$, $e = -\varphi\psi'$, $f = 0$ ve $g = \varphi''\psi' - \varphi'\psi''$ olur. @eq:gcv-formulas ile
$$ K = \frac{eg}{EG} = -\frac{\varphi''\psi'^2 - \varphi'\psi'\psi''}{\varphi} . $$
$\varphi'^2 + \psi'^2 = 1$ eşitliğinin türevi $\varphi'\varphi'' + \psi'\psi'' = 0$ verir, bu yüzden $-\varphi'\psi'\psi'' = \varphi'^2\varphi''$ olur. O zaman pay $\varphi''(\psi'^2 + \varphi'^2) = \varphi''$ olur. $H$ için formül $(eG + gE)/(2EG)$'dir.
:::

Gauss eğriliği yalnızca $\varphi$'ye bağlıdır ve $\varphi$, birinci temel formdaki $E = \varphi^2$, $F = 0$, $G = 1$ içinde yer alan tek fonksiyondur. Bölüm 7 bunun bir rastlantı olmadığını gösterir. Profilin eksene doğru büküldüğü yerde $\varphi'' < 0$ ve $K > 0$ olur; eksenden uzağa büküldüğü yerde $K < 0$ olur.

::: example ex:gcv-revolution-examples (Küreler, silindirler ve koniler)
1. $r$ yarıçaplı kürenin profili $\varphi(v) = r\cos(v/r)$, $\psi(v) = r\sin(v/r)$ olup birim hızlıdır. O zaman $\varphi'' = -\varphi/r^2$ ve $K = 1/r^2$ olur.
2. Silindirde $\varphi = r$ ve yarı açısı $\alpha$ olan koni için $\varphi(v) = v\sin\alpha$, $\psi(v) = v\cos\alpha$ olur. İkisinde de $\varphi'' = 0$ olduğundan $K = 0$ olur.
:::

@fig:gcv-revolution-profiles içindeki resim, bir bel ve bir şişkinlik içeren bir profili ve onun çizdiği yüzeyi gösterir.

::: figure fig:gcv-revolution-profiles {fig=g3-gcv-revolution-profiles width=0.8}
Solda: yay uzunluğuyla verilen $\varphi(s) = 1.2 + 0.5\sin s$, $-\pi \le s \le \pi$ profili ve eksen. Sağda: $K = 0.5\sin s/(1.2 + 0.5\sin s)$ olan dönel yüzey. Şişkinlikte ($0 < s < \pi$) profil eksene doğru bükülür ve $K > 0$ olur; belde ($-\pi < s < 0$) eksenden uzağa bükülür ve $K < 0$ olur.
:::

## Toplam eğrilik

::: definition def:gcv-total-curvature (Toplam eğrilik)
@def:ffm-area içindeki gibi, $R = \mathbf{x}(Q)$ bir haritada yer alan bir bölge olsun. Bu bölge için şu integrale **toplam eğrilik** (total curvature) denir:
$$ \iint_R K \, dA = \iint_Q K\,\sqrt{EG - F^2} \, du \, dv . $$
Tek bir haritanın içinde kalmayan bir bölgeyi ve kompakt bir yüzeyi, eğriler boyunca, her biri bir haritanın içinde kalan parçalara keseriz ve parçaların integrallerini toplarız.
:::

::: lean def:gcv-total-curvature
:::

İntegrali alınan ifade, $K$ ile @eq:ffm-area içindeki alan elemanının çarpımıdır, bu yüzden toplam eğrilik, alanda olduğu gibi, haritaya ya da kesime bağlı değildir. @prop:gcv-revolution içindeki yüzey için $a \le v \le b$ aralığında alan elemanı $\varphi\,du\,dv$'dir ve
$$ \iint K \, dA = \int_0^{2\pi} \!\! \int_a^b -\frac{\varphi''}{\varphi}\,\varphi \, dv \, du = -2\pi \big( \varphi'(b) - \varphi'(a) \big) . $$ {#eq:gcv-revolution-total}
Birim küre için $[-\pi/2, \pi/2]$ üzerinde $\varphi(v) = \cos v$ olur ve toplam eğrilik $-2\pi(-1 - 1) = 4\pi$ çıkar. Toplam eğrilik yalnızca profilin iki ucundaki eğime bağlıdır.

::: proposition prop:gcv-torus-total (Simidin toplam eğriliği)
@eq:gmap-torus içindeki simitte, $\cos v > 0$ olan dış yarının toplam eğriliği $4\pi$, $\cos v < 0$ olan iç yarının toplam eğriliği $-4\pi$ ve bütün simidin toplam eğriliği $0$'dır.
:::

::: proof
@eq:gmap-torus ile $\sqrt{EG - F^2} = R(A + R\cos v)$ olur ve @eq:gcv-torus ile $K\sqrt{EG - F^2} = \cos v$ çıkar. Harita simidi, alanı $0$ olan iki çember dışında örter. Dış yarı $\int_0^{2\pi}\!\int_{-\pi/2}^{\pi/2} \cos v \, dv\,du = 2\pi \cdot 2 = 4\pi$ verir ve iç yarı $2\pi\int_{\pi/2}^{3\pi/2} \cos v\,dv = -4\pi$ verir.
:::

@fig:gcv-torus içindeki resim iki yarıyı ve $\cos v$ yoğunluğunu gösterir. Simidin toplam eğriliği $A$'ya ya da $R$'ye bağlı değildir, kürenin toplam eğriliği de yarıçapa bağlı değildir. Bölüm 10, her kompakt yüzeyin toplam eğriliğinin, yalnızca topolojisine bağlı bir tam sayının $2\pi$ katı olduğunu ispatlar: küre için $2$, simit için $0$.

::: figure fig:gcv-torus {fig=g3-gcv-torus width=1.0}
Solda: $A = 2$ ve $R = 0.8$ olan simit; dış yarı ($K > 0$) ve iç yarı ($K < 0$) iki renkle gösterilmiştir. Sağda: $v$'nin fonksiyonu olarak $K$ (düz çizgi) ve $K\,dA$ yoğunluğu $\cos v$ (gölgeli). Eksenin üstündeki ve altındaki gölgeli alanlar eşittir, bu yüzden toplam eğrilik $0$'dır.
:::

::: check chk:gcv-revolution
1. Birim kürenin $v_0$ enleminin üstündeki kalotunun toplam eğriliğini bulmak için @eq:gcv-revolution-total formülünü kullanın ve sonucu @ex:ffm-cap içindeki alanıyla karşılaştırın.
2. @fig:gcv-revolution-profiles içindeki yüzeyde $K$ en büyük değerini nerede alır ve bu değer nedir?
:::
