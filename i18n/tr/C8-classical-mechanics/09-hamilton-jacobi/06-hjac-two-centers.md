---
title: "İki sabit merkez"
source: content/C8-classical-mechanics/09-hamilton-jacobi/06-hjac-two-centers.md
source_hash: "4a4a9c6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemdeki bir noktayı iki sabit merkez çeker. Noktanın açısal momentumu sabit değildir, ama problem yine de integrallerle çözülür. Doğru koordinatlar, odakları merkezler olan elipsler ve hiperbollerdir [@arnold1989, §47], [@jacobi1866, Ders 29].

## Eliptik koordinatlar

::: definition def:hjac-elliptic-coordinates (Eliptik koordinatlar)
$c > 0$ olsun. Düzlemdeki bir noktanın, $\xi > 0$ ve $\eta$, $2\pi$ modülünde olmak üzere, $(\xi, \eta)$ **eliptik koordinatlar**ı (elliptic coordinates) şöyle verilir:
$$ x = c\cosh\xi\cos\eta , \qquad y = c\sinh\xi\sin\eta . $$ {#eq:hjac-elliptic}
:::

::: lean def:hjac-elliptic-coordinates
:::

$\xi = \text{sabit}$ eğrileri, odakları $(\pm c, 0)$ olan elipsler, $\eta = \text{sabit}$ eğrileri ise aynı odaklı hiperbollerin yaylarıdır. $r_1$ ve $r_2$, $(-c, 0)$'dan ve $(c, 0)$'dan uzaklıklar olsun. O zaman, kare alarak kontrol edilebileceği gibi,
$$ r_1 = c(\cosh\xi + \cos\eta) , \qquad r_2 = c(\cosh\xi - \cos\eta) , $$ {#eq:hjac-elliptic-distances}
@eq:hjac-elliptic formülleri $\xi > 0$'ı, merkezler arasındaki doğru parçası çıkarılmış düzlem üzerine birebir götürür. $\xi = 0$'da bozulurlar: $\eta$ ve $-\eta$ doğru parçasının aynı noktasını verir.

## Değişkenlere ayırma

Kütle $1$ olsun ve $k_1, k_2 > 0$, $(-c, 0)$ ve $(c, 0)$ merkezlerinin şiddetleri olsun.

::: proposition prop:hjac-two-centers (İki sabit merkez)
$H = \frac12(p_x^2 + p_y^2) - k_1/r_1 - k_2/r_2$ olsun.

1. Eliptik koordinatlarda, merkezler arasındaki doğru parçasının dışında,
$$ H = \frac{p_\xi^2 + p_\eta^2 - 2c(k_1 + k_2)\cosh\xi + 2c(k_1 - k_2)\cos\eta}{2c^2(\cosh^2\xi - \cos^2\eta)} . $$ {#eq:hjac-two-centers-h}
2. Hamilton-Jacobi denklemi değişkenlerine ayrılır. $E$ ve $F$ parametreleriyle momentumlar şunlardır:
$$ \tfrac12p_\xi^2 = Ec^2\cosh^2\xi + c(k_1 + k_2)\cosh\xi - F , \qquad \tfrac12p_\eta^2 = F - c(k_1 - k_2)\cos\eta - Ec^2\cos^2\eta . $$ {#eq:hjac-two-centers-momenta}
3. $F$ parametresi şu fonksiyonun değeridir:
$$ F = \tfrac12\bigl( (xp_y - yp_x)^2 + c^2p_x^2 \bigr) + cx\Bigl( \frac{k_1}{r_1} - \frac{k_2}{r_2} \Bigr) , $$ {#eq:hjac-two-centers-f}
bu fonksiyon, bir merkeze çarpmayan her hareket boyunca sabittir.
:::

::: lean prop:hjac-two-centers
:::

Bunu @exr:hjac-two-centers alıştırmasında, @prop:hjac-separation önermesinin 2. durumuyla ispatlarsınız. @eq:hjac-two-centers-f formülü doğru parçası üzerinde de, uçları dışında, pürüzsüzdür. Demek ki nokta doğru parçasını kestiğinde $F$ sabit kalır.

## Hareket bölgeleri

@eq:hjac-two-centers-momenta içindeki iki sağ taraf da en az $0$ olmalıdır. Demek ki hareket bölgesini eş odaklı elipsler ve hiperboller sınırlar. $E < 0$ olsun. Birinci sağ taraf, $\cosh\xi$'ye göre, başkatsayısı $Ec^2 < 0$ olan bir ikinci dereceden polinomdur. Demek ki $\cosh\xi$ sınırlı kalır ve hiçbir hareket sonsuza gitmez.

::: example ex:hjac-two-centers (İki yörünge)
$c = 1$, $k_1 = 0.2$ ve $k_2 = 1$ olsun. @fig:hjac-two-centers iki hareket gösteriyor.

(a) $(2, 0)$'dan $(0.4, 0.8)$ hız vektörüyle başlayın. O zaman $E = -2/3$ ve $F = -0.506667$'dir. @eq:hjac-two-centers-momenta gereğince $\cosh\xi \le 2.152996$ ve $\cos\eta \ge 0.458301$'dir. Demek ki cisim bir elipsin içinde ve bir hiperbolün bir kolunun bir yanında kalır.

(b) $(2.2, 0)$'dan $(0, 1.1)$ hız vektörüyle başlayın. O zaman $E = -0.290833$ ve $F = 1.232367$'dir. $\eta$ için sağ taraf her zaman pozitiftir ve $1.926074 \le \cosh\xi \le 2.2$'dir. Cisim, eş odaklı iki elips arasında iki merkezin de etrafında dolanır.

Runge-Kutta çözümleri boyunca, $t = 20$ ve $t = 40$'a kadar, $E$ ve $F$'nin hesaplanan değerleri $10^{-8}$ duyarlıkla sabit kalır.
:::

::: figure fig:hjac-two-centers {fig=c8-hjac-two-centers width=1.0}
Şiddetleri $0.2$ ve $1$ olan $(\pm1, 0)$ merkezlerinin etrafında iki hareket. (a) Hareket elipsin içinde ve hiperbolün sağında kalır (ikisi de kesikli). (b) Hareket eş odaklı iki elipsin (kesikli) arasında kalır.
:::

## Parabolik koordinatlar

Bir odak sonsuza giderse elipsler ve hiperboller parabol olur. Koordinatlar şunlardır:
$$ x = \tfrac12(\sigma^2 - \tau^2) , \qquad y = \sigma\tau , \qquad r = \tfrac12(\sigma^2 + \tau^2) . $$ {#eq:hjac-parabolic}
Bunlarda, düzgün bir alandaki Kepler problemi, $U = -k/r + bx$, değişkenlerine ayrılır (@exr:hjac-parabolic). @fig:hjac-parabolic bir yörünge gösteriyor. Alan elipsi turdan tura değiştirir, ama cisim, odağı $0$ olan iki parabolün içinde kalır.

::: figure fig:hjac-parabolic {fig=c8-hjac-parabolic width=0.6}
$k = 1$ ve $b = 0.03$ olan bir birim kütle, $(1, 0)$'dan $(0.2, 1.05)$ hız vektörüyle, $t = 25$'e kadar. İnce eğriler $\sigma = \text{sabit}$ ve $\tau = \text{sabit}$ parabolleridir. Kesikli olanlar, $\sigma = 1.444627$ ve $\tau = 1.770447$, hareket bölgesini sınırlar.
:::

::: check chk:hjac-two-centers
1. $k_1 = k_2$ ile $(0, y)$'de durgun olan bir nokta için ve $x > c$ ile $x$ ekseni boyunca hareket eden bir nokta için $F$'yi bulun.
2. $k_1 = k_2 = 0$ için @eq:hjac-two-centers-h ve @eq:hjac-two-centers-f nedir?
3. @ex:hjac-two-centers (b) içinde cisim merkezler arasındaki doğru parçasını neden kesemez?
:::
