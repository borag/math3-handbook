---
title: "Bir döngüsel koordinatla indirgeme"
source: content/C8-classical-mechanics/05-symmetry-noether/06-symn-routh.md
source_hash: "4f4210c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'de merkezî alan, $r > 0$ yarı doğrusu üzerinde, etkin potansiyelli bir problem oldu. Bu adımın genel biçimi Routh'un adını taşır. Bir döngüsel koordinatın momentumunu biliyorsanız koordinatı Lagranjiyenden çıkarabilirsiniz [@marsdenratiu1999, Bölüm 8; @landau1976, §41].

## Routh fonksiyonu

$q^1$, bir haritada $L$'nin bir döngüsel koordinatı olsun ve geri kalanlar için $\bar{q} = (q^2, \dots, q^n)$ ve $\bar{v} = (v^2, \dots, v^n)$ yazın. Bir $c$ değerini sabitleyin ve $p_1 = c$ olan hareketlere bakın.
$$ \frac{\partial L}{\partial v^1}(\bar{q}, v^1, \bar{v}, t) = c $$ {#eq:symn-level}
denkleminin $v^1$'i vermesi gerekir. Bunun için $\partial^2L/\partial(v^1)^2 \ne 0$ olduğunu varsayıyoruz. O zaman [[implicit-function|kapalı fonksiyon teoremi]] (@thm:implicit-function) gereğince, @eq:symn-level denkleminin, çözümlerinin her birinin yakınında, tek bir pürüzsüz $v^1 = \psi(\bar{q}, \bar{v}, t)$ çözümü vardır. Doğal bir sistem için $\partial^2L/\partial(v^1)^2 = g_{11} > 0$'dır, denklem $v^1$'e göre doğrusaldır ve $\psi$ her yerde tanımlıdır.

::: definition def:symn-routhian (Routh fonksiyonu)
$q^1$ döngüsel olsun ve $v^1 = \psi(\bar{q}, \bar{v}, t)$, @eq:symn-level denklemini çözsün.
$$ R(\bar{q}, \bar{v}, t) = L(\bar{q}, \psi, \bar{v}, t) - c\,\psi $$ {#eq:symn-routhian}
fonksiyonuna $L$'nin $p_1 = c$ düzeyindeki **Routh fonksiyonu** (Routh's function) denir. Ona Routhian da denir.
:::

::: lean def:symn-routhian
:::

::: proposition prop:symn-routh (Routh indirgemesi)
$q^1$ döngüsel, $\partial^2L/\partial(v^1)^2 \ne 0$ ve $R$, $p_1 = c$ düzeyindeki Routh fonksiyonu olsun.

1. $p_1 = c$ ve $v^1 = \psi$ olan her hareket boyunca $\bar{q}(t)$ koordinatları $R$'nin Lagrange denklemlerini sağlar.
2. Tersine, $\bar{q}(t)$, $R$'nin Lagrange denklemlerini sağlasın ve $q^1(t) = q^1_0 + \int_{t_0}^t \psi(\bar{q}, \bar{q}', \tau)\,d\tau$ olsun. O zaman $(q^1(t), \bar{q}(t))$, $L$'nin $p_1 = c$ olan bir hareketidir.
:::

::: proof
$y$, $a \ge 2$ olmak üzere $q^a$, $v^a$ değişkenlerinden biri olsun. Zincir kuralı gereğince $v^1 = \psi$'de
$$ \frac{\partial R}{\partial y} = \frac{\partial L}{\partial y} + \Bigl( \frac{\partial L}{\partial v^1} - c \Bigr)\frac{\partial\psi}{\partial y} = \frac{\partial L}{\partial y} $$ {#eq:symn-routh-derivative}
çünkü orada parantez $0$'dır. Demek ki $(q^1)' = \psi$ olan bir eğri boyunca $R$'nin $q^a$ için denklemleri, $L$'nin $q^a$ için denklemleridir. Bu, 1. maddedir. 2. maddede eğri için $(q^1)' = \psi$'dir, dolayısıyla eğri $a \ge 2$ için $L$'nin denklemlerini sağlar. $q^1$ için denklem $\frac{d}{dt}p_1 = 0$'dır ve $p_1 = c$ olduğundan sağlanır.
:::

::: lean prop:symn-routh
:::

Serbestlik derecesi $n$ olan bir sistem, serbestlik derecesi $n - 1$ olan bir sistem oldu. Sonunda tek bir integral, çıkarılan koordinatı verir.

::: pitfall pit:symn-routh-sign (Önce $cv^1$'i çıkarın)
$v^1 = \psi$'yi $L$'ye koyup sonucu bir Lagranjiyen olarak kullanmak yanlıştır. Merkezî alan için bu, $\frac12mr'^2 + \frac{c^2}{2mr^2} - U$ verir. Onun denkleminde merkezkaç kuvvetinin işareti yanlıştır.
:::

## Doğal sistemler

$g_{ij}$ ve $U$, $q^1$'den bağımsız olmak üzere $L = \frac12\sum g_{ij}v^iv^j - U$ olsun. $a \ge 2$ için $g_{1a} = 0$ ise $p_1 = g_{11}v^1$, $\psi = c/g_{11}$'dir ve
$$ R = \frac12\sum_{a, b \ge 2} g_{ab}v^av^b - U_{\mathrm{eff}}(\bar{q}) , \qquad U_{\mathrm{eff}} = U + \frac{c^2}{2g_{11}} . $$ {#eq:symn-amended}
Demek ki indirgenmiş sistem, potansiyel enerjisinde yeni bir kısımla, yine doğaldır. Bir $g_{1a} \ne 0$ ise, $\beta = \sum_a g_{1a}v^a$ ile, aynı hesap şunu verir:
$$ R = \frac12\sum_{a, b \ge 2} \Bigl( g_{ab} - \frac{g_{1a}g_{1b}}{g_{11}} \Bigr)v^av^b + \frac{c\beta}{g_{11}} - U - \frac{c^2}{2g_{11}} . $$ {#eq:symn-routh-general}
$c\beta/g_{11}$ terimi, @eq:lagm-charge-l içindeki manyetik terim gibi, hızlara göre doğrusaldır.

::: example ex:symn-central (Merkezî alan)
@eq:symn-polar için döngüsel koordinat, $g_{11} = mr^2$ ve $c = M$ ile, $\theta$'dır. Demek ki
$$ R = \tfrac12mr'^2 - \Bigl( U(r) + \frac{M^2}{2mr^2} \Bigr) . $$
Bu, @def:nwtn-effective-potential tanımının [[effective-potential|etkin potansiyeli]]dir. $R$'nin Lagrange denklemi @eq:nwtn-radial denklemidir ve $\theta' = \psi = M/(mr^2)$'dir.
:::

## Küresel sarkaç

@eq:lagm-spherical-l Lagranjiyeninin döngüsel koordinatı $\varphi$'dir; $g_{11} = m\ell^2\sin^2\theta$'dır ve karma terim yoktur. Momentumu $p_\varphi = m\ell^2\sin^2\theta\,\varphi' = M_z$'dir. $M_z = c$ düzeyinde @eq:symn-amended şunu verir:
$$ R = \tfrac12m\ell^2\theta'^2 - U_{\mathrm{eff}}(\theta) , \qquad U_{\mathrm{eff}}(\theta) = \frac{c^2}{2m\ell^2\sin^2\theta} - mg\ell\cos\theta . $$ {#eq:symn-spherical-r}
Demek ki uzaydaki sarkaç, $0 < \theta < \pi$ aralığında bir noktadır. $c \ne 0$ için potansiyel her iki uçta da $+\infty$'a büyür. $E$ enerjili bir hareket $U_{\mathrm{eff}} \le E$ olan yerde kalır, dolayısıyla haritanın bozulduğu kutuplara hiçbir zaman ulaşmaz.

::: pitfall pit:symn-poles (Sıfır düşey açısal momentum)
$c = 0$ için her iki duvar da yoktur. Sarkacın topu düşey bir düzlemde kalır. En alçak ya da en yüksek noktadan geçerken $\varphi$, $\pi$ kadar sıçrar. İndirgeme yalnızca iki geçiş arasında geçerlidir. Hareketin tamamı için, negatif olabilen, düzlem sarkacının açısını kullanın.
:::

::: example ex:symn-spherical (Yana doğru fırlatılan bir sarkaç)
$m = \ell = g = 1$ olsun. Sarkacın topunu merkezin yüksekliğinde, $\theta = \pi/2$'de tutun ve yatay olarak $1$ hızıyla fırlatın. O zaman $c = 1$ ve $E = \frac12$'dir. $\theta$'nın dönüş noktaları $U_{\mathrm{eff}}(\theta) = \frac12$'yi sağlar. $z = \cos\theta$ ile bu şudur:
$$ (1 + 2z)(1 - z^2) = 1 , \qquad z\,(2 - z - 2z^2) = 0 . $$
$(-1, 1)$'deki kökler $z = 0$ ve $z = \frac14(\sqrt{17} - 1) = 0.780776$'dır. Demek ki $\theta$, @fig:symn-reduced içinde görüldüğü gibi, $38.67$ derece ile $90$ derece arasında hareket eder. Sayısal integrasyonla, $\theta$'nın bir salınımı, aşağı ve yeniden yukarı, $3.4731$ zaman birimi sürer. Bu sürede $\varphi$, $279.5$ derece büyür. Demek ki @fig:symn-spherical-pendulum içindeki yol bir salınımdan sonra kapanmaz.
:::

::: figure fig:symn-reduced {fig=c8-symn-reduced width=0.85}
Küresel sarkacın $m = \ell = g = 1$ ve $c = 1$ için etkin potansiyeli. @ex:symn-spherical örneğindeki hareketin enerjisi $\frac12$'dir ve hareket, iki dönüş noktası arasındaki boyalı bantta kalır.
:::

::: figure fig:symn-spherical-pendulum {fig=c8-symn-spherical-pendulum width=0.6}
@ex:symn-spherical örneğindeki hareketin, $\theta$'nın beş salınımı için, üstten görünüşü. Nokta başlangıçtır. Yol, merkezin yüksekliğinde değdiği birim çember ile yarıçapı $\sin 38.67^\circ$ olan iç çember arasında kalır.
:::

::: check chk:symn-routh
1. $m = \ell = g = 1$ ise @eq:symn-spherical-r içindeki $U_{\mathrm{eff}}$'in minimumu hangi $c$ için $\theta = 60$ derecededir?
2. $L = \frac12(v^1)^2 + v^1v^2 + (v^2)^2 - U(q^2)$ olsun. $p_1 = c$ düzeyindeki $R$'yi ve $q^2$ için Lagrange denklemini hesaplayın.
3. Yöntem $L = q^2v^1 + \frac12(v^2)^2$ için neden bozulur?
:::
